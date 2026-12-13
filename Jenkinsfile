pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_USERNAME = 'shankarmurugaiyan'
    }

    stages {

        // ==========================================
        // STAGE 1: CHECKOUT SOURCE CODE
        // ==========================================
        stage('Checkout') {
            steps {
                echo '=== STAGE: Checking out project code from Git repository ==='
                script {
                    def scmVars = checkout scm
                    env.IMAGE_TAG = scmVars.GIT_COMMIT
                }
                echo "Resolved IMAGE_TAG (Git SHA): ${env.IMAGE_TAG}"
            }
        }

        // ==========================================
        // STAGE 2: VALIDATE RUNTIME DEPENDENCIES
        // ==========================================
        stage('Check Docker') {
            steps {
                echo '=== STAGE: Verifying Docker CLI installation ==='
                bat 'docker --version'
            }
        }

        // ==========================================
        // STAGE 3: DOCKER HUB AUTHENTICATION
        // ==========================================
        stage('Login to Docker Hub') {
            steps {
                echo '=== STAGE: Authenticating with Docker Hub ==='
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        <nul set /p="%DH_TOKEN%" | docker login -u %DH_USER% --password-stdin
                        if %ERRORLEVEL% neq 0 (
                            echo [ERROR] Docker authentication failed.
                            exit /b %ERRORLEVEL%
                        )
                        echo [SUCCESS] Docker Hub login successful!
                    '''
                }
            }
        }

        // ==========================================
        // STAGE 4: BUILD & PUSH IMAGES (DB, BACKEND, FRONTEND)
        // ==========================================
        stage('Build and Push Images') {
            steps {
                echo '=== STAGE: Building and pushing Database, Backend, and Frontend images ==='
                bat '''
                    @echo off

                    echo --- Building & Pushing Database Image ---
                    docker build -f ./database/Dockerfile -t %DOCKER_USERNAME%/maxx-toystore-database:%IMAGE_TAG% -t %DOCKER_USERNAME%/maxx-toystore-database:latest ./database
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-database:%IMAGE_TAG%
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-database:latest
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%

                    echo --- Building & Pushing Backend Image ---
                    docker build -f ./backend/Dockerfile -t %DOCKER_USERNAME%/maxx-toystore-backend:%IMAGE_TAG% -t %DOCKER_USERNAME%/maxx-toystore-backend:latest ./backend
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-backend:%IMAGE_TAG%
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-backend:latest
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%

                    echo --- Building & Pushing Frontend Image ---
                    docker build -f ./frontend/Dockerfile -t %DOCKER_USERNAME%/maxx-toystore-frontend:%IMAGE_TAG% -t %DOCKER_USERNAME%/maxx-toystore-frontend:latest ./frontend
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-frontend:%IMAGE_TAG%
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                    docker push %DOCKER_USERNAME%/maxx-toystore-frontend:latest
                    if %ERRORLEVEL% neq 0 exit /b %ERRORLEVEL%
                '''
            }
        }

        // ==========================================
        // STAGE 5: DEPLOY TO EC2 VIA SSH
        // ==========================================
        stage('Deploy to EC2') {
            steps {
                echo '=== STAGE: Deploying containers to EC2 via SSH ==='
                withCredentials([
                    usernamePassword(credentialsId: 'dockerhub-cred', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD'),
                    string(credentialsId: 'ec2-host', variable: 'EC2_HOST'),
                    string(credentialsId: 'ec2-user', variable: 'EC2_USER'),
                    file(credentialsId: 'ec2-ssh-key', variable: 'EC2_SSH_KEY'),
                    string(credentialsId: 'mysql-root-password', variable: 'MYSQL_ROOT_PASSWORD')
                ]) {
                    script {
                        // Write Linux-formatted (LF) deploy script to avoid Windows CRLF issues on EC2
                        writeFile file: 'deploy.sh', text: '''#!/usr/bin/env bash
set -eu

echo "=== Step 1: Check Docker ==="
if ! command -v docker >/dev/null 2>&1; then
  sudo apt-get update
  sudo apt-get install -y docker.io
  sudo systemctl enable --now docker
fi

echo "=== Step 2: Login to Docker Hub ==="
printf '%s' "$DOCKER_PASSWORD" |
  sudo docker login \
    --username "$DOCKER_USERNAME" \
    --password-stdin

echo "=== Step 3: Create Network and Persistent Volume ==="
sudo docker network inspect maxx-toystore-network >/dev/null 2>&1 ||
  sudo docker network create maxx-toystore-network

sudo docker volume create mysql_data >/dev/null

echo "=== Step 4: Pull Images ==="
sudo docker pull "$DOCKER_USERNAME/maxx-toystore-database:$IMAGE_TAG"
sudo docker pull "$DOCKER_USERNAME/maxx-toystore-backend:$IMAGE_TAG"
sudo docker pull "$DOCKER_USERNAME/maxx-toystore-frontend:$IMAGE_TAG"

echo "=== Step 5: Start MySQL if Not Already Created ==="
if ! sudo docker container inspect toystore-data >/dev/null 2>&1; then
  sudo docker run -d \
    --name toystore-data \
    --network maxx-toystore-network \
    --restart unless-stopped \
    --network-alias database \
    -e MYSQL_ROOT_PASSWORD="$MYSQL_ROOT_PASSWORD" \
    -e MYSQL_DATABASE=maxx_toy_shop \
    -v mysql_data:/var/lib/mysql \
    "$DOCKER_USERNAME/maxx-toystore-database:$IMAGE_TAG"
else
  echo "Existing database container found; preserving it."
  sudo docker start toystore-data >/dev/null 2>&1 || true
  sudo docker network connect maxx-toystore-network toystore-data 2>/dev/null || true
fi

echo "=== Step 6: Wait for MySQL ==="
DB_READY=0
for i in $(seq 1 60); do
  if sudo docker exec toystore-data sh -c \
    'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" --silent' \
    >/dev/null 2>&1; then
    DB_READY=1
    break
  fi
  echo "Waiting for MySQL ($i/60)..."
  sleep 5
done

if [ "$DB_READY" -ne 1 ]; then
  echo "MySQL did not become ready. Check its logs."
  sudo docker logs --tail 100 toystore-data
  exit 1
fi

echo "=== Step 7: Recreate Backend ==="
sudo docker rm -f toystore-back >/dev/null 2>&1 || true

sudo docker run -d \
  --name toystore-back \
  --network maxx-toystore-network \
  --network-alias backend \
  --restart unless-stopped \
  -e SPRING_DATASOURCE_URL='jdbc:mysql://database:3306/maxx_toy_shop?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata' \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD="$MYSQL_ROOT_PASSWORD" \
  "$DOCKER_USERNAME/maxx-toystore-backend:$IMAGE_TAG"

echo "=== Step 8: Recreate Frontend ==="
sudo docker rm -f toystore-front >/dev/null 2>&1 || true

sudo docker run -d \
  --name toystore-front \
  --network maxx-toystore-network \
  --restart unless-stopped \
  -p 80:80 \
  "$DOCKER_USERNAME/maxx-toystore-frontend:$IMAGE_TAG"

echo "=== Step 9: Show Deployment Status ==="
sudo docker ps

echo "Deployment commands completed."
'''
                    }

                    bat '''
                        @echo off
                        ssh -i "%EC2_SSH_KEY%" -o StrictHostKeyChecking=no %EC2_USER%@%EC2_HOST% "DOCKER_USERNAME='%DOCKER_USERNAME%' DOCKER_PASSWORD='%DOCKER_PASSWORD%' IMAGE_TAG='%IMAGE_TAG%' MYSQL_ROOT_PASSWORD='%MYSQL_ROOT_PASSWORD%' bash -s" < deploy.sh
                        if %ERRORLEVEL% neq 0 (
                            echo [ERROR] EC2 deployment failed.
                            exit /b %ERRORLEVEL%
                        )
                    '''
                }
            }
        }
    }

    // ==========================================
    // POST-BUILD ACTIONS
    // ==========================================
    post {
        always {
            echo '=== POST ACTION: Cleaning up session and temporary files ==='
            bat returnStatus: true, script: 'docker logout'
            bat returnStatus: true, script: 'if exist deploy.sh del /f /q deploy.sh'
        }
        success {
            echo '=== STATUS: Pipeline executed successfully! All containers deployed to EC2. ==='
        }
        failure {
            echo '=== STATUS: Pipeline failed! Review the console output logs above for details. ==='
        }
    }
}
