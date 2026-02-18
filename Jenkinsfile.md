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