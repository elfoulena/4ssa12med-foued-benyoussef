pipeline {
    agent any
    environment {
        IMAGE = 'elfou306/studentmang-app'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', credentialsId: 'github-creds',
                    url: 'https://github.com/elfoulena/4ssa12foued.git'
            }
        }
        stage('Maven Clean & Compile') {
            steps { dir('backend') { sh './mvnw clean compile' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh './mvnw test' } }
        }
        stage('Package') {
            steps { dir('backend') { sh './mvnw package -DskipTests' } }
        }
        stage('SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN -Dsonar.projectKey=gestion-projets'
                    }
                }
            }
        }
        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .'
                }
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                    sh 'docker push $IMAGE:latest'
                }
            }
        }
    }
    post {
        success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
    }
}
