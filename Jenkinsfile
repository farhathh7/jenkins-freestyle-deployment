pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code downloaded from GitHub'
            }
        }

        stage('Deploy') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'Web-Server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: '**',
                                    remoteDirectory: 'deployment',
                                    execCommand: 'sudo cp -r /home/ec2-user/deployment/. /var/www/html/ && sudo systemctl reload httpd'
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }

    }
}