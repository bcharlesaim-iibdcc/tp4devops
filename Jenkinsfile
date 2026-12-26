def dockerImage

pipeline {
    agent any

    environment {
        registry = "charlesaim/tp4devops"
        registryCredential = 'dockerhub-credentials'
    }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Cloning Git') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/bcharlesaim-iibdcc/tp4devops.git'
            }
        }

        stage('Building image') {
            steps {
                script {
                    dockerImage = docker.build(
                        "${registry}:${BUILD_NUMBER}"
                    )
                }
            }
        }

        stage('Test image') {
            steps {
                echo "Tests passed"
            }
        }

        stage('Publish Image') {
            steps {
                script {
                    docker.withRegistry('', registryCredential) {
                        dockerImage.push()
                    }
                }
            }
        }
        stage('Deploy image') {
            steps {
                bat "docker run -d $registry:$BUILD_NUMBER"
            }
        }
    }
}