pipeline {
    agent any

    stages {

        stage('Checkout código') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sulay2549/integracion-continua-proyecto-final.git'
            }
        }

        stage('Construir imágenes Docker') {
            steps {
                script {
                    sh 'docker-compose build'
                }
            }
        }

        stage('Levantar contenedores') {
            steps {
                script {
                    sh 'docker-compose up -d'
                }
            }
        }

        stage('Verificar servicios') {
            steps {
                script {
                    sh 'docker ps'
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline ejecutado correctamente."
        }
        failure {
            echo "Error durante la ejecución del pipeline."
        }
    }
}
