pipeline {
    agent any

    parameters {
        string(
            name: 'USERNAME',
            defaultValue: 'Manish',
            description: 'Enter username'
        )

        string(
            name: 'URL',
            defaultValue: 'https://www.google.com',
            description: 'Enter website URL'
        )
    }

    stages {
        stage('User Details') {
            steps {
                echo "Welcome ${params.USERNAME}"
                echo "Website URL: ${params.URL}"
            }
        }
    }
}
