pipeline{
    agent any
    parameters{
        string(
            name: 'IMAGE_TAG',
            defaultValue:'v1',
            description:'Enter docker image tag ?'
        )
    }
    environment{
        IMAGE_NAME='jenkins-paramter'
    }
    stages{
        stage('build docker image'){
            steps{
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('stop existing container'){
            steps{
                bat 'docker stop parameter-container'
                bat 'docker rm parameter-container'
            }
        }


        stage ('container run'){
            steps{
                bat 'docker run -d --name parameter-cont -p 8085:5000 %IMAGE_NAME%:%IMAGE_TAG%'
            }
        }

    }
}