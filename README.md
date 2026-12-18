# myapp: Jenkins build & deploy pipeline

A NodeJS 24 / Express app on port 4444. Pipeline stages: **Install → Test → Package → Deploy** (target and docker in parallel) **→ Kubernetes → Smoke test**.

- **target**: systemd service in `/opt/myapp`
- **docker**: image built and run on the `docker` VM
- **kubernetes**: the image built from the `Dockerfile` is copied from the docker VM into the cluster's containerd (`ctr import`), then run as a `Deployment` + `NodePort Service` (`app: myapp`)

## Setup (in the playground)

1. Install Node 24 on the Jenkins VM and on `target`:
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash - && sudo apt-get install -y nodejs
   ```
2. Give the `jenkins` user SSH access to the VMs:
   ```bash
   sudo -u jenkins ssh-keygen -t ed25519 -N '' -f /var/lib/jenkins/.ssh/id_ed25519
   sudo cat /var/lib/jenkins/.ssh/id_ed25519.pub   # add to ~/.ssh/authorized_keys on each VM
   ```
3. If your VM names or user differ, edit `TARGET`, `DOCKER` and `K8S` at the top of the `Jenkinsfile`.
4. In Jenkins: New Item → Pipeline → *Pipeline script from SCM* → this repo → `Jenkinsfile`.
