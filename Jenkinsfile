pipeline {
    agent {
        docker {
            image 'sonya1337/my-jenkins-agent:latest'
            args '-v /var/run/docker.sock:/var/run/docker.sock --network=jenkins_net'
            label 'docker-agent'
        }
    }

    environment {
        APP_NAME = 'app'
        CANARY_APP_NAME = 'app-canary'
        DOCKER_HUB_USER = 'sonya1337'
        GIT_REPO = 'https://github.com/sonya1337-27/crudapp.git'
        BACKEND_IMAGE_NAME = 'crudback'
        DATABASE_IMAGE_NAME = 'crudmysql'
        MANAGER_IP = '192.168.0.1'
        DOCKER_CREDENTIALS = credentials('docker-hub-credentials')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build images') {
            steps {
                sh """
                    docker build -t ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:${BUILD_NUMBER} -f php.Dockerfile .
                    docker build -t ${DOCKER_HUB_USER}/${DATABASE_IMAGE_NAME}:${BUILD_NUMBER} -f mysql.Dockerfile .
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh """
                    echo ${DOCKER_CREDENTIALS_PSW} | docker login -u ${DOCKER_CREDENTIALS_USR} --password-stdin
                    docker push ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:${BUILD_NUMBER}
                    docker push ${DOCKER_HUB_USER}/${DATABASE_IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Deploy canary') {
            steps {
                sh """
                    export DOCKER_HUB_USER=${DOCKER_HUB_USER}
                    export BUILD_NUMBER=${BUILD_NUMBER}
                    docker stack deploy -c docker-compose_canary.yaml ${CANARY_APP_NAME}
                """
            }
        }

        stage('Canary tests') {
            steps {
                sh """
                    sleep 15
                    for i in \$(seq 1 10); do
                        curl -sf http://${MANAGER_IP}:8081/ > /dev/null || {
                            echo "Canary test failed on attempt \$i"
                            docker stack rm ${CANARY_APP_NAME}
                            exit 1
                        }
                    done
                    echo "All 10 canary requests passed"
                """
            }
        }

        stage('Rolling update main stack') {
            steps {
                sh """
                    export DOCKER_HUB_USER=${DOCKER_HUB_USER}
                    export BUILD_NUMBER=${BUILD_NUMBER}
                    docker stack deploy -c docker-compose.yaml ${APP_NAME}
                    docker service update --image ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:${BUILD_NUMBER} ${APP_NAME}_web-server
                """
            }
        }

        stage('Final check') {
            steps {
                sh """
                    sleep 10
                    curl -sf http://${MANAGER_IP}:8080/ > /dev/null && echo "Main app is up on 8080"
                    docker service ps --no-trunc ${APP_NAME}_web-server
                    docker stack rm ${CANARY_APP_NAME}
                """
            }
        }
    }

    post {
        failure {
            sh """
                docker stack rm ${CANARY_APP_NAME} || true
                echo "Build failed – canary removed, main stack untouched"
            """
        }
    }
}
