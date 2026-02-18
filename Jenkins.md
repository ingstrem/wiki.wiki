https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BA%D0%B0-jenkins

Настройка включает в себя следующие этапы:

Подключение вашего репозитория к Jenkins (настройка пайплайнов). Подробности смотрите в [официальной документации Jenkins](https://www.jenkins.io/doc/book/pipeline/).
Подключение [адаптера Test IT](https://docs.testit.software/user-guide/integrations/automation-adapter.html) или [Test IT CLI](https://docs.testit.software/user-guide/integrations/cli.html)
[Настройка Jenkins](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BA%D0%B0-jenkins)
[Настройка вебхука в Test IT](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BA%D0%B0-%D0%B2%D0%B5%D0%B1%D1%85%D1%83%D0%BA%D0%B0-%D0%B2-test-it)
[Проверка интеграции (запуск автотестов)](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
[Настройка Jenkins](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BA%D0%B0-jenkins)
[Создание параметров](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2)
Войдите в Jenkins.
Перейдите в Settings → General.
Добавьте новые параметры с наименованиями следующих переменных окружения:
TEST_RUN_ID
PRIVATE_TOKEN
URL
[Получение токена авторизации](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%BA%D0%B5%D0%BD%D0%B0-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8)
Перейдите в Профиль → Статус.
Скопируйте содержимое поля Jenkins User ID.
Перейдите в Профиль → Настроить.
Скопируйте API Token.
Закодируйте строку JENKINS_USER_ID:API_TOKEN методом Base64. Получившаяся строка — ваш токен авторизации Jenkins.
[Настройка вебхука в Test IT](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BA%D0%B0-%D0%B2%D0%B5%D0%B1%D1%85%D1%83%D0%BA%D0%B0-%D0%B2-test-it)
Откройте проект.
В навигационном меню слева нажмите Вебхуки.
Нажмите Создать.
Укажите название вебхука и выберите тип события — Запуск автотестов.
В поле URL вставьте строку http://{DOMAIN}/job/{ITEM_NAME}/buildWithParameters, где DOMAIN это адрес вашей системы Jenkins, а ITEM_NAME — наименование Jenkins Item. Убедитесь, что тип передаваемого запроса выставлен как POST.
В шаге Параметры URL установите следующие передаваемые параметры:
Ключ: testRunId, Значение: $TEST_RUN_ID.
Ключ: testProjectId, Значение: $PROJECT_ID.
В шаге Заголовки HTTP установите следующий параметр:
Ключ: Authorization, Значение: Basic {AUTHORIZATION_TOKEN}, где AUTHORIZATION_TOKEN — токен авторизации, сгенерированный на этапе [настройки Jenkins](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#poluchenie-tokena-avtorizacii).
В шаге Тело HTTP в поле Тип запроса выберите Не отправлять контекст.
Нажмите Сохранить.
[Проверка интеграции](https://docs.testit.software/user-guide/work-with-projects/set-up-webhooks/set-ip-ci-in-jenkins-using-webhooks.html#%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
Запустите автотесты в Jenkins.
Перейдите к логам, нажав Посмотреть журнал.

## Jenkinsfile

В качестве альтернативы, вы можете вывести список всех переменных окружения, выполнив printenvкоманду оболочки.

```
pipeline {
    agent any

    stages {
        stage("Env Variables") {
            steps {
                sh "printenv"
            }
        }
    }
}
```

```
stage('Production') {
    steps {
        // Уведомляем Jira о старте деплоя
        jiraSendDeploymentInfo(
            environmentId: 'us-prod-1',
            environmentName: 'us-prod-1',
            environmentType: 'production',
            serviceIds: ['<YOUR-SERVICE-ID>'],
            site: '<YOUR-SITE>.atlassian.net',
            state: 'in_progress'
        )
        sh 'echo Deploy to Production starting...'
    }
    post {
        success {
            echo 'Deployment successful'
            // Отправляем уведомление в Jira о завершении успешного деплоя
            jiraSendDeploymentInfo(
                environmentId: 'us-prod-1',
                environmentName: 'us-prod-1',
                environmentType: 'production',
                serviceIds: ['<YOUR-SERVICE-ID>'],
                site: '<YOUR-SITE>.atlassian.net',
                state: 'successful'
            )
        }
        failure {
            echo 'Deployment failed'
            // Сообщаем Jira о неудачном деплое
            jiraSendDeploymentInfo(
                environmentId: 'us-prod-1',
                environmentName: 'us-prod-1',
                environmentType: 'production',
                serviceIds: ['<YOUR-SERVICE-ID>'],
                site: '<YOUR-SITE>.atlassian.net',
                state: 'failed'
            )
        }
    }
}
```