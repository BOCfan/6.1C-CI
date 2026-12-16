pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo "Build number: ${env.BUILD_NUMBER}"
                echo "Git commit: ${env.GIT_COMMIT}"
                echo 'Build and package the Python application.'
                echo 'Tool: Python Build (build)'
            }
        }
        
        stage('Unit and Integration Tests') {
            steps {
                echo 'Test individual components and their interactions.'
                echo 'Tool: pytest'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Analyse code quality and maintainability.'
                echo 'Tool: SonarCloud'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Scan application dependencies for known vulnerabilities.'
                echo 'Tool: pip-audit'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploy the application to a staging environment.'
                echo 'Tools: Docker and AWS EC2'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Validate application functionality in a production-like environment.'
                echo 'Tool: pytest'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Deploy the validated application to production.'
                echo 'Tools: Docker and AWS EC2'
            }
        }
    }
}