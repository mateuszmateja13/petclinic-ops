pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Pobranie kodu z gałęzi main repozytorium Petclinic
                git branch: 'main',
                    url: 'https://github.com/spring-projects/spring-petclinic.git'
            }
        }

        stage('Build') {
            steps {
                // Kompilacja i budowa JAR-a przez Maven Wrapper
                bat '.\\mvnw.cmd clean package'
            }
        }

        stage('Test') {
            steps {
                // Uruchomienie testów jednostkowych
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    // Publikuje raport z wynikami testu JUnit
                    junit 'target\\surefire-reports\\*.xml'
                }
            }
        }
            }
        }
