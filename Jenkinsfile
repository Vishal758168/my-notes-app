@Library('Shared')_
pipeline{
    agent { label 'dev-server'}
    
    stages{
        stage("Code clone"){
            steps{
                sh "whoami"
            clone("https://github.com/elite-SR/my-notes-app.git","main")
            }
        }
        stage("Code_Build"){
            steps{
            dockerbuild("notes-app","latest")
            }
        }
        stage("Push_to_DockerHub"){
            steps{
                dockerpush("dockerHubCreds","notes-app","latest")
            }
        }
        stage("Deploy"){
            steps{
                deploy()
            }
        }
        
    }
}
