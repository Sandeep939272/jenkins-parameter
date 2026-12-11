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


        stage('volume creation'){
            steps{
                bat'docker volume create flask-data'
            }
        }

        stage('deployment'){
            steps{
                bat'''
                docker stop jenkins-parameter-container2 2>NUL || echo container not running 

                docker rm jenkins-parameter-container2 2>NUL || echo container does not exist
                docker run -d --name jenkins-parameter-container4 -v flask-data:/data -p 8085:5000 %IMAGE_NAME%:%IMAGE_TAG%
                '''

            }
        }


        stage ('verify volume persistance') {
            steps{
                bat 'docker exec jenkins-parameter-container4 cat  /data/message.txt'
            }
        }


    }

    
}