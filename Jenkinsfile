
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'QA', 'PROD'],
            description: 'Select deployment environment'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Enter application version'
        )

        string(
            name: 'APP_NAME',
            defaultValue: 'HostelManagementSystem',
            description: 'Enter application name'
        )
    }

    stages {

        stage('Display Project Parameters') {
            steps {
                echo "Environment: ${params.ENVIRONMENT}"
                echo "Application Version: ${params.APP_VERSION}"
                echo "Application Name: ${params.APP_NAME}"
            }
        }

        stage('Fetch Code from GitHub') {
            steps {
                echo 'Source code checkout is handled by Pipeline SCM'
            }
        }

        stage('Build Application') {
            steps {
                echo "Building ${params.APP_NAME}"
                echo "Version: ${params.APP_VERSION}"

                sh 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'Hostel Management System Build Successful!'
        }

        failure {
            echo 'Build Failed! Check Console Output.'
        }
    }
}
