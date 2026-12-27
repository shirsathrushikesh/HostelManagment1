pipeline {
    tools {
        maven 'Maven'
    }

    agent {
        label 'Slave'
    }

    stages {

        stage('Fetch Code from GitHub') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/shirsathrushikesh/HostelManagment1.git'
            }
        }

        stage('Build the Code') {
            steps {
                sh 'mvn clean package'
            }
        }

    }

    post {

        success {
            echo 'Build Successful! WAR file generated.'
        }

        failure {
            echo 'Build Failed! Check Console Output.'
        }

    }

}
