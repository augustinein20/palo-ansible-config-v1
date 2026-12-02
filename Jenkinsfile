pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible.cfg"
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/augustinein20/palo-ansible-config-v1.git',
                    branch: 'main'
                )
            }
        }

        stage('Apply US-FW-1 Security & NAT Rules') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'panos-us-creds',
                    usernameVariable: 'PANOS_USERNAME',
                    passwordVariable: 'PANOS_PASSWORD'
                )]) {
                    sh '''
                        ansible-playbook -i environment/us/inventory/hosts.ini environment/us/us-fw-1.yaml \
                          -e "@environment/us/variables/us-fw-1/us-fw-1.yml" \
                          -e "panos_username=${PANOS_USERNAME}" \
                          -e "panos_password=${PANOS_PASSWORD}"
                    '''
                }
            }
        }

        stage('Commit US-FW-1 Configuration') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'panos-us-creds',
                    usernameVariable: 'PANOS_USERNAME',
                    passwordVariable: 'PANOS_PASSWORD'
                )]) {
                    sh '''
                        ansible-playbook -i environment/us/inventory/hosts.ini environment/us/commit/commit.yml \
                          -e "@environment/us/variables/us-fw-1/us-fw-1.yml" \
                          -e "panos_username=${PANOS_USERNAME}" \
                          -e "panos_password=${PANOS_PASSWORD}"
                    '''
                }
            }
        }

        stage('Validate US-FW-1 Configuration') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'panos-us-creds',
                    usernameVariable: 'PANOS_USERNAME',
                    passwordVariable: 'PANOS_PASSWORD'
                )]) {
                    sh '''
                        ansible-playbook -i environment/us/inventory/hosts.ini environment/us/validation/validation.yml \
                          -e "@environment/us/variables/us-fw-1/us-fw-1.yml" \
                          -e "panos_username=${PANOS_USERNAME}" \
                          -e "panos_password=${PANOS_PASSWORD}"
                    '''
                }
            }
        }
    }
}