@Library('Shared') _
pipeline {
    agent { label "vinod" }

    stages {
        stage("Hello"){
            steps{
                script{
                    hello()
                }
            }
        }
        stage("Code") {
            steps {
              script{
                clonecode(
                    "https://github.com/Spsolankar/django-notes-app.git", 
                    "main"
                    )
              }
            }
        }
         stage("Build") {
            steps {
                 script{
                docker_build("notes-app","latest","trainwithshubham")
                 }
            }
        }

        stage("Push to DockerHub") {
            steps {
               script {
                   docker_push("notes_app","latest","solankars")
               }
            }
        }

        stage("Deploy") {
            steps {
                echo "Deploying the application"
                sh "docker compose up -d"
            }
        }
    }
}
