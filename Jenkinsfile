pipeline {
    agent { label "vinod" }

    triggers {
        githubPush()
    }

    stages {
        stage("Code") {
            steps {
                git url: "https://github.com/Spsolankar/django-notes-app.git",
                    branch: "main"
            }
        }

        stage("Build") {
            steps {
                sh "docker build -t notes-app:latest ."
            }
        }

        stage("Push to DockerHub") {
            steps {
                echo "Push Docker image"
            }
        }

        stage("Deploy") {
            steps {
                sh "docker compose up -d"
            }
        }
    }
}
