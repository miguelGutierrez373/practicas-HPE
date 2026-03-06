
pipeline {

    agent any

    // ----------------------------------------------------------
    //  TRIGGERS
    // ----------------------------------------------------------
    triggers {
        pollSCM('H/60 * * * *')   // Revisa cambios cada hora
    }

    // ----------------------------------------------------------
    //  HERRAMIENTAS
    // ----------------------------------------------------------
    tools {
        jdk    'jdk17'
        maven  'maven'
        nodejs 'node16'
    }

    // ----------------------------------------------------------
    //  VARIABLES DE ENTORNO
    // ----------------------------------------------------------
    environment {
        // Nexus
        NEXUS_URL           = 'http://repositorio-nexus:8081'
        NEXUS_REGISTRY_HOST = 'repositorio-nexus:5000'
        NEXUS_REGISTRY_URL  = 'http://repositorio-nexus:5000'

        // Imagen Docker
        IMAGE_NAME = 'its-app'
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        VERSION    = "${env.BUILD_NUMBER}"

        // Artefactos
        BACKEND_ARTIFACT_ID  = 'its-app-backend'
        FRONTEND_ARTIFACT_ID = 'its-app-frontend'

        // SonarQube
        SONAR_SCANNER_HOME = tool name: 'SonarQube', type: 'hudson.plugins.sonar.SonarRunnerInstallation'
        PATH               = "${env.SONAR_SCANNER_HOME}/bin:${env.PATH}"

        // Navegador para tests de Angular
        CHROME_BIN = '/usr/bin/chromium-browser'
    }

    // ==========================================================
    //  STAGES
    // ==========================================================
    stages {

        // ------------------------------------------------------
        //  1. CHECKOUT
        // ------------------------------------------------------
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // ------------------------------------------------------
        //  2. DETECCIÓN DE RAMA
        // ------------------------------------------------------
        stage('Detect Branch') {
            steps {
                script {
                    def raw = env.BRANCH_NAME
                        ?: env.GIT_BRANCH
                        ?: sh(script: 'git rev-parse --abbrev-ref HEAD', returnStdout: true).trim()

                    env.DEPLOY_BRANCH = raw.replaceAll(/.*\//, '')
                    echo "Detectada Rama: ${env.DEPLOY_BRANCH}"
                }
            }
        }

        // ------------------------------------------------------
        //  3. LECTURA DEL POM
        // ------------------------------------------------------
        stage('Leer POM') {
            steps {
                script {
                    def pom = readMavenPom file: 'Back-End/pom.xml'

                    env.POM_GROUP_ID    = pom.groupId
                    env.POM_ARTIFACT_ID = pom.artifactId
                    env.POM_VERSION     = pom.version

                    echo "→ groupId:    ${env.POM_GROUP_ID}"
                    echo "→ artifactId: ${env.POM_ARTIFACT_ID}"
                    echo "→ version:    ${env.POM_VERSION}"
                }
            }
        }

        // ------------------------------------------------------
        //  4. LINT  (paralelo)
        // ------------------------------------------------------
        stage('Lint') {
            parallel {

                stage('Backend Lint') {
                    steps {
                        dir('Back-End') {
                            // Checkstyle y PMD — no falla el build
                            sh 'mvn clean compile checkstyle:checkstyle pmd:pmd -DskipTests'
                        }
                    }
                }

                stage('Frontend Lint') {
                    steps {
                        dir('Front-End') {
                            sh 'npm ci --legacy-peer-deps'
                            sh 'npx ng lint --format json | tee reports/tslint-report.json || true'
                        }
                    }
                }

            }
        }

        // ------------------------------------------------------
        //  5. BUILD & TEST  (paralelo)
        // ------------------------------------------------------
        stage('Build & Test') {
            parallel {

                stage('Backend → Build & Test') {
                    steps {
                        dir('Back-End') {
                            sh 'mvn clean verify'
                            junit 'target/surefire-reports/*.xml'
                        }
                    }
                }

                stage('Frontend → Build & Test') {
                    steps {
                        dir('Front-End') {
                            sh 'npm run test:ci'
                        }
                    }
                }

            }
        }

        // ------------------------------------------------------
        //  6. ANÁLISIS SONARQUBE
        // ------------------------------------------------------
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
            }
        }

        // ------------------------------------------------------
        //  7. QUALITY GATE
        // ------------------------------------------------------
        stage('Quality Gate') {
            steps {
                timeout(time: 30, unit: 'SECONDS') {
                    script {
                        def qg = waitForQualityGate()
                        if (qg.status != 'OK') {
                            error "Pipeline abortado: Quality Gate fallida con estado '${qg.status}'"
                        }
                    }
                }
            }
        }

        // ------------------------------------------------------
        //  8. PACKAGE & DEPLOY TO NEXUS  (paralelo)
        // ------------------------------------------------------
        stage('Package & Deploy to Nexus') {
            parallel {

                stage('Backend → Package & Deploy') {
                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId:    'nexus-maven-creds',
                                usernameVariable: 'NEXUS_USER',
                                passwordVariable: 'NEXUS_PASS'
                            )
                        ]) {
                            dir('Back-End') {
                                sh 'mvn deploy -DskipTests'
                            }
                        }
                    }
                }

                stage('Frontend → Build & Deploy') {
                    steps {
                        dir('Front-End') {
                            sh 'npm run build:prod'
                            sh "zip -r ../${FRONTEND_ARTIFACT_ID}-${env.POM_VERSION}-${VERSION}.zip dist"
                        }
                        script {
                            def zipFile   = "${FRONTEND_ARTIFACT_ID}-${env.POM_VERSION}-${VERSION}.zip"
                            def targetUrl = "${NEXUS_URL}/repository/raw-angular-dist/${zipFile}"

                            echo "→ Subiendo artefacto frontend: ${zipFile}"

                            httpRequest(
                                authentication:         'nexus-maven-creds',
                                httpMode:               'PUT',
                                url:                    targetUrl,
                                uploadFile:             zipFile,
                                wrapAsMultipart:        false,
                                contentType:            'APPLICATION_OCTETSTREAM',
                                consoleLogResponseBody: true
                            )
                        }
                    }
                }

            }
        }

        // ------------------------------------------------------
        //  9. DOCKER → BUILD & PUSH
        // ------------------------------------------------------
        stage('Docker → Build & Push') {
            steps {
                script {
                    def isSnapshot = env.POM_VERSION.endsWith('-SNAPSHOT')
                    def repoType   = isSnapshot ? 'maven-snapshots' : 'maven-releases'

                    echo "→ Versión ${env.POM_VERSION} → repositorio: ${repoType}"

                    // Ruta base en Nexus
                    def groupPath = env.POM_GROUP_ID.replaceAll('\\.', '/')
                    def basePath  = "${groupPath}/${env.POM_ARTIFACT_ID}/${env.POM_VERSION}"

                    // ── Resolución del nombre del JAR ──────────────────────
                    def jarFileName

                    if (isSnapshot) {
                        // Descarga maven-metadata.xml para obtener el timestamp exacto
                        httpRequest(
                            httpMode:           'GET',
                            url:                "${NEXUS_URL}/repository/${repoType}/${basePath}/maven-metadata.xml",
                            authentication:     'nexus-maven-creds',
                            validResponseCodes: '200',
                            outputFile:         'tmp/maven-metadata.xml'
                        )
                        echo "→ maven-metadata.xml descargado"

                        def snapshotValue = sh(
                            script: """
                                grep -A1 '<extension>jar</extension>' tmp/maven-metadata.xml \\
                                | grep '<value>' \\
                                | sed -E 's/.*<value>(.*)<\\/value>.*/\\1/'
                            """,
                            returnStdout: true
                        ).trim()

                        echo "→ snapshotValue: ${snapshotValue}"
                        jarFileName = "${env.POM_ARTIFACT_ID}-${snapshotValue}.jar"

                    } else {
                        jarFileName = "${env.POM_ARTIFACT_ID}-${env.POM_VERSION}.jar"
                    }

                    // ── Descarga del JAR ───────────────────────────────────
                    def jarUrl = "${NEXUS_URL}/repository/${repoType}/${basePath}/${jarFileName}"
                    echo "→ Descargando JAR: ${jarUrl}"

                    httpRequest(
                        httpMode:           'GET',
                        url:                jarUrl,
                        authentication:     'nexus-maven-creds',
                        validResponseCodes: '200',
                        outputFile:         'tmp/issuetracking.jar'
                    )
                    echo "→ Backend descargado en tmp/issuetracking.jar"

                    // ── Descarga y descompresión del Frontend ──────────────
                    sh 'mkdir -p tmp/frontend'

                    def feZipName = "${FRONTEND_ARTIFACT_ID}-${env.POM_VERSION}-${VERSION}.zip"
                    def feUrl     = "${NEXUS_URL}/repository/raw-angular-dist/${feZipName}"
                    echo "→ Descargando Frontend: ${feUrl}"

                    httpRequest(
                        httpMode:           'GET',
                        url:                feUrl,
                        authentication:     'nexus-maven-creds',
                        validResponseCodes: '200',
                        outputFile:         "tmp/${feZipName}"
                    )
                    sh "unzip -o tmp/${feZipName} -d tmp/frontend"
                    echo "→ Frontend descomprimido en tmp/frontend"

                    // ── Build & Push de imágenes Docker ───────────────────
                    docker.withRegistry("${NEXUS_REGISTRY_URL}", 'nexus-docker-creds') {

                        def backendImage  = "${NEXUS_REGISTRY_HOST}/${IMAGE_NAME}-backend:${IMAGE_TAG}"
                        def frontendImage = "${NEXUS_REGISTRY_HOST}/${IMAGE_NAME}-frontend:${IMAGE_TAG}"

                        echo "→ Building Docker image: ${backendImage}"
                        docker.build(backendImage, "-f deployment/docker/backend.Dockerfile tmp/").push()

                        echo "→ Building Docker image: ${frontendImage}"
                        sh 'cp deployment/docker/frontend/nginx.conf tmp/nginx.conf'
                        docker.build(frontendImage, "-f deployment/docker/frontend.Dockerfile tmp/").push()
                    }
                }
            }
        }

        // ------------------------------------------------------
        //  10. DEPLOY TO STAGING  (solo rama master)
        // ------------------------------------------------------
        stage('Deploy to Staging') {
            when {
                expression { env.DEPLOY_BRANCH == 'master' }
            }
            steps {
                sh """
                    docker pull ${NEXUS_REGISTRY_HOST}/${IMAGE_NAME}-backend:${IMAGE_TAG}
                    docker pull ${NEXUS_REGISTRY_HOST}/${IMAGE_NAME}-frontend:${IMAGE_TAG}
                """
                dir('deployment/docker') {
                    sh """
                        docker-compose -f docker-compose.staging.yml down
                        docker-compose -f docker-compose.staging.yml up -d --force-recreate
                    """
                }
            }
        }

    } // end stages

    // ==========================================================
    //  POST-ACTIONS
    // ==========================================================
    post {
        aborted { echo 'KO ✗  Pipeline ABORTADA — revise el log de ejecución.' }
        failure  { echo 'KO ✗  Pipeline FALLIDA  — revise el log de ejecución.' }
        success  { echo 'OK ✓  Pipeline completada correctamente.' }
        always   { deleteDir() }
    }

} // end pipeline
