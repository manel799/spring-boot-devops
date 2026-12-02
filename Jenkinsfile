pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    environment {
        DOCKER_CREDS = credentials('registry-credentials')
        REGISTRY     = 'localhost:5000'
        NETWORK      = 'devops-net'
        APP_PORT     = '8082'
        DB_NAME      = 'devopsdb'
    }

    stages {
        stage('Checkout Git') {
            steps { checkout scm }
        }

        stage('Build & Test Maven') {
            steps { sh 'mvn clean package' }
            post { always { junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' } }
        }

        stage('Docker Build') {
            steps { sh 'docker build -t backend-app:latest .' }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKER_CREDS_PSW" | docker login "$REGISTRY" -u "$DOCKER_CREDS_USR" --password-stdin
                    docker tag backend-app:latest $REGISTRY/backend-app:latest
                    docker push $REGISTRY/backend-app:latest
                    docker logout "$REGISTRY"
                '''
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create $NETWORK || true
                    if [ "$(docker ps -q -f name=^mysql$)" ]; then
                        echo "mysql tourne déjà"
                    elif [ "$(docker ps -aq -f name=^mysql$)" ]; then
                        docker start mysql
                    else
                        docker run -d --name mysql --network $NETWORK \
                          -e MYSQL_ROOT_PASSWORD=root \
                          -e MYSQL_DATABASE=$DB_NAME \
                          -v mysql-data:/var/lib/mysql \
                          mysql:8.0
                    fi
                    for i in $(seq 1 60); do
                        docker exec mysql mysql -h 127.0.0.1 -uroot -proot -e "SELECT 1" && break
                        echo "attente MySQL ($i)..."; sleep 5
                    done
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    echo "$DOCKER_CREDS_PSW" | docker login "$REGISTRY" -u "$DOCKER_CREDS_USR" --password-stdin
                    docker pull $REGISTRY/backend-app:latest
                    docker logout "$REGISTRY"
                    docker run -d --name backend-app --network $NETWORK \
                      --restart unless-stopped -p $APP_PORT:$APP_PORT \
                      -e "SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/$DB_NAME?useSSL=false&allowPublicKeyRetrieval=true" \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=root \
                      $REGISTRY/backend-app:latest
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        docker logs backend-app 2>&1 | grep -q "Started" && break
                        sleep 5
                    done
                    docker ps
                    docker logs backend-app
                    docker logs backend-app 2>&1 | grep -q "Started"
                '''
            }
        }
    }
}
