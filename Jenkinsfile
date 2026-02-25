pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/sidhusiddharth756-cmyk/ansible-webserver-project.git'
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                sh 'ansible-playbook webserver.yml -i inventory'
            }
        }

   }
}
