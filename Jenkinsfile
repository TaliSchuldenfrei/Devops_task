pipeline {
    agent any
    options { skipDefaultCheckout() }

    environment {
        IMAGE = "talischuldenfrei/hello-world"
        TAG   = "v${BUILD_NUMBER}"
    }

    stages {
        stage('Clone') {
            steps { checkout scm }
        }

        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE:$TAG .' }
        }

        stage('Tag') {
            steps { sh 'docker tag $IMAGE:$TAG $IMAGE:latest' }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image \
                    --severity HIGH,CRITICAL --exit-code 0 --no-progress \
                    $IMAGE:$TAG
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push $IMAGE:$TAG
                      docker push $IMAGE:latest
                    '''
                }
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
    }
}
