pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout GitHub Code') {
            steps {
                checkout scm
            }
        }

        stage('Check Java and Maven') {
            steps {
                script {
                    def brewPrefix = sh(
                        script: '/opt/homebrew/bin/brew --prefix 2>/dev/null || /usr/local/bin/brew --prefix',
                        returnStdout: true
                    ).trim()
                    env.JAVA_HOME = "${brewPrefix}/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    env.PATH = "${env.JAVA_HOME}/bin:${brewPrefix}/bin:${env.PATH}"
                }
                sh 'java -version && mvn -version'
            }
        }

        stage('Execute Selenium Tests') {
            steps {
                sh 'mvn -B clean test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
