pipeline {

    agent any

    parameters {
        string(
            name: 'GIT_BRANCH',
            defaultValue: 'main',
            description: 'Enter Git Branch Name'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Enter Application Version'
        )
    }

    environment {
        BUILD_DIR = "target"
        ARTIFACT_NAME = "webapp-${APP_VERSION}.jar"
        REPO_URL = "https://github.com/username/project.git"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: "${params.GIT_BRANCH}",
                    url: "${env.REPO_URL}"
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Code Quality Check') {
            steps {
                sh 'mvn checkstyle:check'
            }
        }

        stage('Artifact Packaging') {
            steps {
                sh 'mvn package'
                sh "cp ${BUILD_DIR}/*.jar ${BUILD_DIR}/${ARTIFACT_NAME}"
            }
        }
    }

    post {
        success {
            echo "Build Successful"
            echo "Artifact: ${ARTIFACT_NAME}"
        }

        failure {
            echo "Build Failed"
        }

        always {
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
    }
}