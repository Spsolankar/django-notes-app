@Library('Shared')_
pipeline{
    agent { label 'dev-server'}
    
    stages{
        stage("Code clone"){
            steps{
                sh "whoami"
            clone("https://github.com/Spsolankar/django-notes-app.git","main")
            }
        }
        stage("Code Build"){
            steps{
            dockerbuild("notes-app","latest")
            }
        }
       stage("Push to DockerHub") {
            steps {
                echo "Pushing image to DockerHub"

                withCredentials([usernamePassword(
                    credentialsId: 'dockerHubCred',
                    usernameVariable: 'dockerHubUser',
                    passwordVariable: 'dockerHubPass'
                )]) {
                    sh '''
                        echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin
                        docker image tag notes-app:latest "$dockerHubUser/notes-app:latest"
                        docker push "$dockerHubUser/notes-app:latest"
                    '''
                }
            }
        }
                   
        stage("Deploy"){
            steps{
                deploy()
            }
        }
        
    }
}
