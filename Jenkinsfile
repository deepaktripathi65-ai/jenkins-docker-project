pipeline {
    agent any 

        stages {
            stage ('Chekout') {
                steps {
                    git branch: 'main', url: 'https://github.com/deepaktripathi65-ai/jenkins-docker-project.git'
                }
            }

            stage ('Build') {
                steps {
                    sh 'docker build -t devops-website:v1 .'
                }
            }

            stage ('Deploy') {
                steps {
                    sh 'docker run -d  --name devops-web -p 8081:80 devops-website:v1'
                }
            }

                    stage('Test') {
            steps {
                sh 'curl -f http://localhost:8081'

        }


    }
}
}
