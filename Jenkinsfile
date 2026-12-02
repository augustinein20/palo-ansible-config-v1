
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(
            daysToKeepStr: '30',
            numToKeepStr: '20'
        ))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible.cfg"
        PYTHONWARNINGS = "ignore::ansible._internal._ssh._ssh_agent.CryptographyDeprecationWarning"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "Repository checkout successful"
                    git log -1 --oneline
                    echo "Workspace: $WORKSPACE"
                '''
            }
        }

        stage('Verify US-FW-1 Variables') {
            steps {
                sh '''
                    echo "Checking required files"

                    test -f environment/us/inventory/hosts.ini
                    test -f environment/us/us-fw-1.yaml
                    test -f environment/us/variables/us-fw-1/us-fw-1.yml
                    test -f environment/us/commit/commit.yml
                    test -f environment/us/validation/validation.yml

                    echo "All required files are present"
                '''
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
                        ansible-playbook \
                          -i environment/us/inventory/hosts.ini \
                          environment/us/us-fw-1.yaml \
                          -e @environment/us/variables/us-fw-1/us-fw-1.yml \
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
                        ansible-playbook \
                          -i environment/us/inventory/hosts.ini \
                          environment/us/commit/commit.yml \
                          -e @environment/us/variables/us-fw-1/us-fw-1.yml \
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
                        ansible-playbook \
                          -i environment/us/inventory/hosts.ini \
                          environment/us/validation/validation.yml \
                          -e @environment/us/variables/us-fw-1/us-fw-1.yml \
                          -e "panos_username=${PANOS_USERNAME}" \
                          -e "panos_password=${PANOS_PASSWORD}"
                    '''
                }
            }
        }
    }
}
