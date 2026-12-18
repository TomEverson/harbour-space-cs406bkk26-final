// Multi-stage build & deploy pipeline for the NodeJS "myapp".
// Stages: Checkout -> Install -> Unit tests -> Package -> Deploy (target | docker | k8s, in parallel) -> Smoke tests
pipeline {
    agent any

    parameters {
        string(name: 'SSH_USER',    defaultValue: 'laborant', description: 'SSH user on the remote VMs')
        string(name: 'TARGET_HOST', defaultValue: 'target',   description: 'VM that runs the app as a systemd service')
        string(name: 'DOCKER_VM',   defaultValue: 'docker',   description: 'VM that runs the app in Docker')
        string(name: 'K8S_HOST',    defaultValue: 'k8s',      description: 'VM where kubectl is configured for the cluster')
    }

    environment {
        APP      = 'myapp'
        PORT     = '4444'
        SSH_OPTS = '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                sh 'node --version && npm --version'
                sh 'npm ci'
            }
        }

        stage('Unit tests') {
            steps {
                sh 'node --test'
            }
        }

        stage('Package') {
            steps {
                sh '''
                    rm -f ${APP}.tgz
                    tar czf ${APP}.tgz index.js package.json package-lock.json node_modules Dockerfile deploy/myapp.service
                '''
                archiveArtifacts artifacts: "${APP}.tgz", fingerprint: true
            }
        }

        stage('Deploy') {
            parallel {
                stage('Target (systemd)') {
                    steps {
                        sh '''
                            R="${SSH_USER}@${TARGET_HOST}"
                            scp ${SSH_OPTS} ${APP}.tgz "$R:/tmp/${APP}.tgz"
                            ssh ${SSH_OPTS} "$R" 'bash -s' <<REMOTE
set -euo pipefail
if ! command -v node >/dev/null || ! node --version | grep -q '^v24'; then
  curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/nodesource_setup.sh
  sudo -E bash /tmp/nodesource_setup.sh
  sudo apt-get install -y nodejs
fi
sudo mkdir -p /opt/${APP}
sudo tar xzf /tmp/${APP}.tgz -C /opt/${APP}
sudo cp /opt/${APP}/deploy/myapp.service /etc/systemd/system/${APP}.service
sudo systemctl daemon-reload
sudo systemctl enable ${APP}
sudo systemctl restart ${APP}
sleep 2
systemctl is-active ${APP}
REMOTE
                        '''
                    }
                }

                stage('Docker') {
                    steps {
                        sh '''
                            R="${SSH_USER}@${DOCKER_VM}"
                            scp ${SSH_OPTS} ${APP}.tgz "$R:/tmp/${APP}.tgz"
                            ssh ${SSH_OPTS} "$R" 'bash -s' <<REMOTE
set -euo pipefail
rm -rf /tmp/${APP}-build && mkdir -p /tmp/${APP}-build
tar xzf /tmp/${APP}.tgz -C /tmp/${APP}-build
docker build -t ${APP}:${BUILD_NUMBER} -t ${APP}:latest /tmp/${APP}-build
docker rm -f ${APP} >/dev/null 2>&1 || true
docker run -d --name ${APP} --restart unless-stopped -p ${PORT}:${PORT} ${APP}:${BUILD_NUMBER}
docker ps --filter name=${APP}
REMOTE
                        '''
                    }
                }

                stage('Kubernetes') {
                    steps {
                        sh '''
                            R="${SSH_USER}@${K8S_HOST}"
                            ssh ${SSH_OPTS} "$R" "rm -rf /tmp/${APP}-k8s && mkdir -p /tmp/${APP}-k8s"
                            scp ${SSH_OPTS} index.js package.json package-lock.json k8s/myapp.yaml "$R:/tmp/${APP}-k8s/"
                            ssh ${SSH_OPTS} "$R" 'bash -s' <<REMOTE
set -euo pipefail
cd /tmp/${APP}-k8s
kubectl create configmap ${APP}-code \
  --from-file=index.js --from-file=package.json --from-file=package-lock.json \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f myapp.yaml
kubectl rollout restart deployment/${APP}
kubectl rollout status deployment/${APP} --timeout=180s
kubectl get deploy,svc,pods -l app=${APP} -o wide
REMOTE
                        '''
                    }
                }
            }
        }

        stage('Smoke tests') {
            steps {
                sh '''
                    curl -fsS --retry 5 --retry-connrefused --retry-delay 2 http://${TARGET_HOST}:${PORT}/ && echo
                    curl -fsS --retry 5 --retry-connrefused --retry-delay 2 http://${DOCKER_VM}:${PORT}/ && echo
                    ssh ${SSH_OPTS} ${SSH_USER}@${K8S_HOST} \
                      "kubectl run ${APP}-smoke --rm -i --restart=Never --image=curlimages/curl -- -fsS http://${APP}:${PORT}/"
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f ${APP}.tgz || true'
        }
    }
}
