pipeline {
    agent any

    environment {
        APP_NAME = 'ERP-System'
        DB_URL = 'postgresql://user:pass@localhost:5432/erp_db'
    }

    stages {
        stage('Сборка') {
            steps {
                echo "Сборка проекта ${APP_NAME}..."
                echo "Номер сборки: ${env.BUILD_NUMBER}"
                sh 'ls -lh'
            }
        }

        stage('Тестирование') {
            steps {
                echo "Запуск модульных и интеграционных тестов..."
            }
        }

        stage('Деплой на стейджинг') {
            steps {
                echo "Выдача прав на выполнение скриптов..."
                sh 'chmod u+x deploy smoke-tests'
                sh './deploy staging'
                sh './smoke-tests'
            }
        }

        stage('Проверка работоспособности') {
            steps {
                input message: 'Тесты на стейджинге пройдены. Отправить сборку на продакшн?', ok: 'Подтвердить деплой'
            }
        }

        stage('Деплой на продакшн') {
            steps {
                sh './deploy prod'
            }
        }
    }

    post {
        always {
            script {
                node {
                    echo "Выполнение конвейера завершено."
                }
            }
        }
        success {
            script {
                node {
                    echo "Сборка №${env.BUILD_NUMBER} прошла успешно!"
                }
            }
        }
        failure {
            script {
                node {
                    echo "Ошибка при выполнении сборки №${env.BUILD_NUMBER}!"
                }
            }
        }
        cleanup {
            script {
                node {
                    cleanWs()
                }
            }
        }
    }
}
