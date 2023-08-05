pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'yasasriumap/demo-app'
        DOCKER_TAG = "${BUILD_NUMBER}"
        KUBE_NAMESPACE = 'default'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('app') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Unit Tests') {
            steps {
                dir('app') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit 'app/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('app') {
                    sh 'mvn sonar:sonar -Dsonar.host.url=$SONAR_URL -Dsonar.login=$SONAR_TOKEN'
                }
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}", "-f docker/Dockerfile .")
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub-creds') {
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push()
                        docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push('latest')
                    }
                }
            }
        }

        stage('Deploy to Dev') {
            steps {
                sh """
                    kubectl set image deployment/demo-app \
                        demo-app=${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -n ${KUBE_NAMESPACE} --record
                    kubectl rollout status deployment/demo-app -n ${KUBE_NAMESPACE}
                """
            }
        }

        stage('Deploy to Prod') {
            when { branch 'main' }
            input { message 'Deploy to Production?' }
            steps {
                sh """
                    kubectl set image deployment/demo-app \
                        demo-app=${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -n production --record
                    kubectl rollout status deployment/demo-app -n production
                """
            }
        }
    }

    post {
        success { echo 'Pipeline completed successfully' }
        failure { echo 'Pipeline failed' }
    }
}
