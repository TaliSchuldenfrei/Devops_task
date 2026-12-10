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

	stage('Update Dev Environment') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds',
                                 usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
                    sh '''
                      git config user.name "jenkins"
                      git config user.email "jenkins@users.noreply.github.com"
                      git checkout -B main
                      sed -i "s/^  tag: .*/  tag: \\"$TAG\\"/" environments/dev/values.yaml
                      git add environments/dev/values.yaml
                      git commit -m "Update dev image to $TAG" || echo "No changes"
                      git push https://$GH_USER:$GH_TOKEN@github.com/TaliSchuldenfrei/Devops_task.git HEAD:main
                    '''
                }
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
    }
}
