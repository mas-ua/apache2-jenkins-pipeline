pipeline {
    agent any

    environment {
        TARGET_HOST = '172.17.0.1'
    }

    stages {
        stage('Check SSH Connection') {
            steps {
                sh "ssh -i /var/jenkins_home/.ssh/id_rsa -o StrictHostKeyChecking=no root@${TARGET_HOST} 'uname -a'"
            }
        }

        stage('Install & Start Apache2') {
            steps {
                sh """
                    ssh -i /var/jenkins_home/.ssh/id_rsa -o StrictHostKeyChecking=no root@${TARGET_HOST} '
                        if command -v apt-get >/dev/null 2>&1; then
                            apt-get update -y && apt-get install -y apache2 && systemctl enable --now apache2
                        elif command -v yum >/dev/null 2>&1; then
                            yum install -y httpd && systemctl enable --now httpd
                        fi
                    '
                """
            }
        }

        stage('Verify Apache2') {
            steps {
                sh "ssh -i /var/jenkins_home/.ssh/id_rsa -o StrictHostKeyChecking=no root@${TARGET_HOST} 'systemctl is-active apache2 || systemctl is-active httpd'"
            }
        }

        stage('Generate & Check 4xx/5xx Logs') {
            steps {
                sh """
                    ssh -i /var/jenkins_home/.ssh/id_rsa -o StrictHostKeyChecking=no root@${TARGET_HOST} '
                        # Генерируем ошибку 404 (4xx)
                        curl -s -o /dev/null http://localhost/fake-error-404

                        # Генерируем ошибку 500 (5xx)
                        sed -i "/<Directory \\/var\\/www\\/>/,/<\\/Directory>/ s/AllowOverride None/AllowOverride All/" /etc/apache2/apache2.conf
                        systemctl reload apache2
                        echo "InvalidDirective" > /var/www/html/.htaccess
                        curl -s -o /dev/null http://localhost/
                        rm -f /var/www/html/.htaccess

                        # Читаем лог и выводим только ошибки 4xx и 5xx
                        echo "=== Found 4xx and 5xx errors in Apache logs ==="
                        grep -E "\\" [45][0-9]{2} " /var/log/apache2/access.log
                    '
                """
            }
        }
    }
}
