pipeline {

    agent any

    // ==========================================
    // MAVEN CONFIGURATION
    // ==========================================

    tools {
        maven 'maven'
    }

    // ==========================================
    // PIPELINE OPTIONS
    // ==========================================

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)

        buildDiscarder(
            logRotator(
                numToKeepStr: '10',
                artifactNumToKeepStr: '5'
            )
        )

        timeout(time: 30, unit: 'MINUTES')
    }

    // ==========================================
    // AUTOMATIC BUILD TRIGGER
    // ==========================================

    triggers {
        pollSCM('H/5 * * * *')
    }

    // ==========================================
    // ENVIRONMENT VARIABLES
    // ==========================================

    environment {

        DOCKER_IMAGE = 'janardhan543/docker-test'

        APP_IMAGE_TAG = "ubuntu-${BUILD_NUMBER}"

        DEPLOY_DIR = '/opt/employee-management'

        COMPOSE_PROJECT_NAME = 'employee-management'

        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'

        APP_URL = 'http://localhost:8083'

        PROMETHEUS_URL = 'http://localhost:9090'

        GRAFANA_URL = 'http://localhost:3000'
    }

    stages {

        // ==========================================
        // STAGE 1: CHECKOUT SOURCE CODE
        // ==========================================

        stage('Checkout Source Code') {

            steps {

                echo 'Checking out source code from GitHub...'

                checkout scm

                sh '''
                    git log -1 --oneline
                    git branch --show-current
                '''
            }
        }

        // ==========================================
        // STAGE 2: VERIFY ENVIRONMENT
        // ==========================================

        stage('Verify Environment') {

            steps {

                echo 'Verifying required tools...'

                sh '''
                    java -version
                    mvn -version
                    docker version
                    docker compose version

                    echo "Checking deployment directory..."

                    test -d "$DEPLOY_DIR"
                    test -w "$DEPLOY_DIR"
                    test -r "$DEPLOY_DIR/.env"

                    echo "Checking configuration files..."

                    test -f Dockerfile
                    test -f docker-compose.yml
                    test -f monitoring/prometheus/prometheus.yml

                    test -f monitoring/grafana/provisioning/datasources/datasource.yml
                '''
            }
        }

        // ==========================================
        // STAGE 3: MAVEN BUILD AND TEST
        // ==========================================

        stage('Maven Build and Test') {

            steps {

                echo 'Building and testing Spring Boot application...'

                sh '''
                    mvn clean verify -B --no-transfer-progress
                '''
            }

            post {

                always {

                    junit(
                        testResults: 'target/surefire-reports/*.xml',
                        allowEmptyResults: true
                    )
                }

                success {

                    archiveArtifacts(
                        artifacts: 'target/*.jar',
                        fingerprint: true
                    )
                }
            }
        }

        // ==========================================
        // STAGE 4: BUILD DOCKER IMAGE
        // ==========================================

        stage('Build Docker Image') {

            steps {

                echo "Building Docker image: ${DOCKER_IMAGE}:${APP_IMAGE_TAG}"

                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$APP_IMAGE_TAG" \
                        -t "$DOCKER_IMAGE:latest" \
                        .
                '''
            }
        }

        // ==========================================
        // STAGE 5: PUSH IMAGE TO DOCKER HUB
        // ==========================================

        stage('Push Docker Image') {

            steps {

                withCredentials([

                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )

                ]) {

                    sh '''
                        set +x

                        export DOCKER_CONFIG="$(mktemp -d)"

                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" \
                            --password-stdin

                        docker push "$DOCKER_IMAGE:$APP_IMAGE_TAG"

                        docker push "$DOCKER_IMAGE:latest"

                        docker logout
                    '''
                }
            }
        }

        // ==========================================
        // STAGE 6: PREPARE DEPLOYMENT FILES
        // ==========================================

        stage('Prepare Deployment') {

            steps {

                echo 'Copying Docker Compose and monitoring configurations...'

                sh '''
                    mkdir -p "$DEPLOY_DIR/monitoring"

                    cp docker-compose.yml "$DEPLOY_DIR/"

                    cp -r monitoring/. "$DEPLOY_DIR/monitoring/"

                    cd "$DEPLOY_DIR"

                    docker compose config --quiet

                    echo "Deployment configuration validated."
                '''
            }
        }

        // ==========================================
        // STAGE 7: DEPLOY APPLICATION
        // ==========================================

        stage('Deploy Application') {

            steps {

                echo 'Deploying application to AWS EC2...'

                sh '''
                    cd "$DEPLOY_DIR"

                    docker compose pull

                    docker compose up -d --remove-orphans

                    # Reload monitoring configuration files
                    docker compose restart prometheus grafana

                    docker compose ps
                '''
            }
        }

        // ==========================================
        // STAGE 8: VERIFY APPLICATION HEALTH
        // ==========================================

        stage('Verify Application Health') {

            steps {

                echo 'Waiting for Spring Boot application...'

                sh '''
                    for attempt in $(seq 1 30)
                    do
                        if curl -fsS --max-time 5 \
                            "$APP_URL/actuator/health" > /dev/null
                        then
                            echo "Application is healthy."
                            curl -fsS "$APP_URL/actuator/health"
                            exit 0
                        fi

                        echo "Waiting for application: attempt $attempt/30"

                        sleep 5
                    done

                    echo "Application health check failed."

                    exit 1
                '''
            }
        }

        // ==========================================
        // STAGE 9: VERIFY MONITORING
        // ==========================================

        stage('Verify Monitoring') {

            steps {

                echo 'Verifying Prometheus and Grafana...'

                sh '''
                    echo "Checking Spring Boot metrics..."

                    curl -fsS --max-time 10 \
                        "$APP_URL/actuator/prometheus" \
                        -o /dev/null

                    echo "Checking Prometheus and Grafana..."

                    for attempt in $(seq 1 30)
                    do
                        if curl -fsS --max-time 5 \
                            "$PROMETHEUS_URL/-/ready" > /dev/null \
                        && curl -fsS --max-time 5 \
                            "$GRAFANA_URL/api/health" > /dev/null \
                        && curl -fsSG --max-time 5 \
                            "$PROMETHEUS_URL/api/v1/query" \
                            --data-urlencode \
                            'query=up{job="employee-management-system"} == 1' \
                            | python3 -c 'import sys,json; d=json.load(sys.stdin); sys.exit(0 if d["data"]["result"] else 1)'
                        then
                            echo "Prometheus is collecting application metrics."
                            echo "Grafana is healthy."
                            exit 0
                        fi

                        echo "Waiting for monitoring: attempt $attempt/30"

                        sleep 5
                    done

                    echo "Monitoring verification failed."

                    exit 1
                '''
            }
        }

        // ==========================================
        // STAGE 10: SAVE DEPLOYED IMAGE TAG
        // ==========================================

        stage('Save Deployment Version') {

            steps {

                sh '''
                    cd "$DEPLOY_DIR"

                    if grep -q '^APP_IMAGE_TAG=' .env
                    then
                        sed -i "s/^APP_IMAGE_TAG=.*/APP_IMAGE_TAG=$APP_IMAGE_TAG/" .env
                    else
                        printf '\\nAPP_IMAGE_TAG=%s\\n' "$APP_IMAGE_TAG" >> .env
                    fi

                    chmod 600 .env

                    echo "Successfully deployed image tag: $APP_IMAGE_TAG"
                '''
            }
        }
    }

    // ==========================================
    // POST BUILD ACTIONS
    // ==========================================

    post {

        success {

            echo """
            ==========================================
            DEPLOYMENT SUCCESSFUL
            ==========================================

            Application : Employee Management System
            Build       : ${BUILD_NUMBER}
            Docker Image: ${DOCKER_IMAGE}:${APP_IMAGE_TAG}

            Application : ${APP_URL}
            Swagger     : ${APP_URL}/swagger-ui/index.html
            Health      : ${APP_URL}/actuator/health
            Prometheus  : ${PROMETHEUS_URL}
            Grafana     : ${GRAFANA_URL}

            ==========================================
            """
        }

        failure {

            echo 'Deployment failed. Checking container logs...'

            sh '''
                if [ -f "$DEPLOY_DIR/docker-compose.yml" ]
                then
                    cd "$DEPLOY_DIR"

                    docker compose ps || true

                    docker compose logs --tail=100 \
                        employee-app mysql prometheus grafana || true
                fi
            '''
        }

        always {

            echo 'Cleaning unused Docker images...'

            sh '''
                docker image prune -f \
                    --filter "until=168h" || true
            '''

            echo "Pipeline completed: Build ${BUILD_NUMBER}"
        }
    }
}