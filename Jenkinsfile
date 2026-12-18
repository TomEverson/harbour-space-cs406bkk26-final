pipeline {
    agent any
    environment {
        SSH    = 'ssh -o StrictHostKeyChecking=no'
        SCP    = 'scp -o StrictHostKeyChecking=no'
        TARGET = 'laborant@target'
        DOCKER = 'laborant@docker'
        K8S    = 'laborant@kubernetes'
    }
    stages {
        stage('Install') { steps { sh 'npm ci' } }
        stage('Test')    { steps { sh 'node --test' } }
        stage('Package') {
            steps {
                sh 'tar czf app.tgz index.js package*.json node_modules Dockerfile deploy'
                archiveArtifacts 'app.tgz'
            }
        }
        stage('Deploy') {
            parallel {
                stage('Target') {
                    steps {
                        sh '''
                            $SCP app.tgz $TARGET:/tmp/
                            $SSH $TARGET "command -v node || (curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash - && sudo apt-get install -y nodejs)"
                            $SSH $TARGET "sudo mkdir -p /opt/myapp && sudo tar xzf /tmp/app.tgz -C /opt/myapp &&
                              sudo cp /opt/myapp/deploy/myapp.service /etc/systemd/system/ &&
                              sudo systemctl daemon-reload && sudo systemctl enable myapp && sudo systemctl reset-failed myapp && sudo systemctl restart myapp &&
                              sleep 3 && systemctl is-active myapp"
                        '''
                    }
                }
                stage('Docker') {
                    steps {
                        sh '''
                            $SCP app.tgz $DOCKER:/tmp/
                            $SSH $DOCKER "rm -rf /tmp/app && mkdir /tmp/app && tar xzf /tmp/app.tgz -C /tmp/app &&
                              docker build -t myapp /tmp/app && (docker rm -f myapp || true) &&
                              docker run -d --name myapp --restart always -p 4444:4444 myapp"
                        '''
                    }
                }
            }
        }
        stage('Kubernetes') {
            steps {
                sh '''
                    $SSH $DOCKER "docker save myapp:latest" | $SSH $K8S "if command -v k3s >/dev/null; then sudo k3s ctr images import -; else sudo ctr -n k8s.io images import -; fi"
                    $SCP k8s/myapp.yaml $K8S:/tmp/
                    $SSH $K8S "kubectl apply -f /tmp/myapp.yaml && kubectl rollout restart deploy/myapp &&
                      kubectl rollout status deploy/myapp --timeout=180s"
                '''
            }
        }
        stage('Smoke test') {
            steps {
                sh 'curl -fsS --retry 5 --retry-connrefused http://target:4444 && curl -fsS --retry 5 --retry-connrefused http://docker:4444 && curl -fsS --retry 5 --retry-connrefused http://kubernetes:30444'
            }
        }
    }
}
