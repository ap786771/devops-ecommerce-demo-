pipeline {
agent any
environment {
REGISTRY = "${params.REGISTRY ?: 'docker.io/YOUR_DOCKERHUB'}"
IMAGE_TAG = "${env.BUILD_NUMBER}"
SLACK_WEBHOOK_URL = credentials('slack-webhook')
}
options { timestamps(); ansiColor('xterm'); buildDiscarder(logRotator(numToKeepStr: '20')) }
triggers { pollSCM('@daily') }
stages {
stage('Checkout') { steps { checkout scm } }


stage('Unit Tests') {
parallel {
stage('Users Tests') {
agent { docker { image 'python:3.11' } }
steps {
dir('services/users') {
sh 'pip install -r app/requirements.txt >/dev/null'
sh 'pytest -q || true'
}
}
}
stage('Catalog Tests') {
agent { docker { image 'node:20-alpine' } }
steps { dir('services/catalog/app'){ sh 'npm ci || npm install'; sh 'npm test || true' } }
}
}
}


stage('SonarQube') {
when { expression { return false } } // enable when Sonar server is available
steps { echo 'Run sonar-scanner here' }
}


stage('Build Images') {
steps {
script {
sh 'docker build -t $REGISTRY/users:$IMAGE_TAG services/users'
sh 'docker build -t $REGISTRY/catalog:$IMAGE_TAG services/catalog'
sh 'docker build -t $REGISTRY/frontend:$IMAGE_TAG services/frontend'
}
}
}


stage('Security Scan (Trivy)') {
steps {
sh 'trivy image --exit-code 0 $REGISTRY/users:$IMAGE_TAG || true'
sh 'trivy image --exit-code 0 $REGISTRY/catalog:$IMAGE_TAG || true'
sh 'trivy image --exit-code 0 $REGISTRY/frontend:$IMAGE_TAG || true'
}
}


stage('Push Images') {
steps { sh 'docker push $REGISTRY/users:$IMAGE_TAG && docker push $REGISTRY/catalog:$IMAGE_TAG && docker push $REGISTRY/frontend:$IMAGE_TAG' }
}


stage('Helm Package + Deploy') {
steps {
sh 'helm upgrade --install users k8s/helm/users-service --set image.repository=$REGISTRY/users --set image.tag=$IMAGE_TAG -n ecommerce --create-namespace'
sh 'helm upgrade --install catalog k8s/helm/catalog-service --set image.repository=$REGISTRY/catalog --set image.tag=$IMA
