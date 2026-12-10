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

        stage('deployment'){
            steps{
                bat'''
                docker stop parameter-cont 2>NUL || echo container not running 

                docker rm parameter-cont 2>NUL || echo container does not exist
                docker run -d --name jenkins-parameter-container -p 8085:5000 %IMAGE_NAME%:%IMAGE_TAG%
                '''

            }
        }


    }

    
}