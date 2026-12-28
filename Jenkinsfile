// Job Jenkins : GP-Pipeline (CI/CD) - projet final GestionDesProjets
pipeline {
    agent any
    environment {
        BACKEND_IMAGE  = "gp-backend"
        FRONTEND_IMAGE = "gp-frontend"
        IMAGE_TAG      = "${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Safa2025/DevOps-AppGestionDesProjets.git'
            }
        }
        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Test Backend') {
            steps {
                // contextLoads() a besoin d'un MySQL : conteneur temporaire dedie, supprime a la fin
                sh '''
                    docker rm -f gp-mysql-test 2>/dev/null || true
                    docker run -d --name gp-mysql-test -p 3307:3306 -e MYSQL_ROOT_PASSWORD=test -e MYSQL_DATABASE=test_db mysql:8.0
                    for i in $(seq 1 40); do docker exec gp-mysql-test mysqladmin ping -h 127.0.0.1 -ptest --silent && break; sleep 5; done
                    sleep 10
                '''
                dir('backend') {
                    sh 'mvn test -Dspring.datasource.url=jdbc:mysql://localhost:3307/test_db -Dspring.datasource.username=root -Dspring.datasource.password=test'
                }
            }
            post {
                always { sh 'docker rm -f gp-mysql-test || true' }
            }
        }        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t $DOCKER_USER/$BACKEND_IMAGE:$IMAGE_TAG backend
                        docker build -t $DOCKER_USER/$FRONTEND_IMAGE:$IMAGE_TAG frontend
                        docker tag $DOCKER_USER/$BACKEND_IMAGE:$IMAGE_TAG  $DOCKER_USER/$BACKEND_IMAGE:latest
                        docker tag $DOCKER_USER/$FRONTEND_IMAGE:$IMAGE_TAG $DOCKER_USER/$FRONTEND_IMAGE:latest
                        docker push $DOCKER_USER/$BACKEND_IMAGE:$IMAGE_TAG
                        docker push $DOCKER_USER/$BACKEND_IMAGE:latest
                        docker push $DOCKER_USER/$FRONTEND_IMAGE:$IMAGE_TAG
                        docker push $DOCKER_USER/$FRONTEND_IMAGE:latest
                    '''
                }
            }
        }
        stage('Deploy (Docker Compose)') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS'),
                                 string(credentialsId: 'gp-mysql-root-password', variable: 'GP_MYSQL_ROOT_PASSWORD')]) {
                    sh '''
                        export TAG=$IMAGE_TAG
                        docker compose -p gp up -d
                        docker compose -p gp ps
                    '''
                }
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }
    }
}