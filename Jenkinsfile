pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    environment {
        IMAGE_LOCAL  = 'backend-app:latest'
        IMAGE_REMOTE = 'chayma123456/backend-app:latest'
        NETWORK      = 'app-network'
        DB_NAME      = 'test_db'
        DB_ROOT_PWD  = 'root'
    }

    stages {

        stage('Checkout Git') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t ${IMAGE_LOCAL} .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'registry-credentials',
                        usernameVariable: 'REG_USER',
                        passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
                        docker tag ${IMAGE_LOCAL} ${IMAGE_REMOTE}
                        docker push ${IMAGE_REMOTE}
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create ${NETWORK} || true
                    docker rm -f mysql || true
                    docker run -d --name mysql \
                        --network ${NETWORK} \
                        -e MYSQL_ROOT_PASSWORD=${DB_ROOT_PWD} \
                        -e MYSQL_DATABASE=${DB_NAME} \
                        -v mysql_data:/var/lib/mysql \
                        -p 3306:3306 \
                        mysql:8.0
                    echo "Attente du démarrage de MySQL..."
                    sleep 40
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull ${IMAGE_REMOTE}
                    docker run -d --name backend-app \
                        --network ${NETWORK} \
                        -p 8085:8080 \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/${DB_NAME}?createDatabaseIfNotExist=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=${DB_ROOT_PWD} \
                        ${IMAGE_REMOTE}
                '''
            }
        }

        stage('Vérification du déploiement') {
            steps {
                sh '''
                    sleep 30
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}