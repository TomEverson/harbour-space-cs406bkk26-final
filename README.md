# myapp: Jenkins build & deploy pipeline (CS406 final exam)

The NodeJS 24 / Express app listens on port 4444. The [Jenkinsfile](Jenkinsfile) runs these stages:

1. **Checkout**: gets the repo from SCM
2. **Install**: `npm ci`
3. **Unit tests**: `node --test`
4. **Package**: makes `myapp.tgz` (code + node_modules + Dockerfile + unit file) and archives it
5. **Deploy**, three stages in parallel:
   - **Target**: installs the app in `/opt/myapp` as the `myapp` systemd service
   - **Docker**: builds the image on the `docker` VM and runs the container on `-p 4444:4444`
   - **Kubernetes**: `Deployment` + `NodePort Service` (selector `app: myapp`), with `rollout status` to wait for it
6. **Smoke tests**: curls every deployment

The Kubernetes stage needs no image registry. `index.js` and the package files go into a ConfigMap, and an initContainer runs `npm ci` (the pods need internet access for this).

## One-time playground setup

Run these in the playground terminal.

**1. Node 24 on the Jenkins VM** (needed for the Install and Unit tests stages):
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x -o nodesource_setup.sh
sudo -E bash nodesource_setup.sh && sudo apt-get install -y nodejs
```

**2. Let the `jenkins` user SSH to the other VMs** (change the host names if your playground uses different ones):
```bash
sudo -u jenkins ssh-keygen -t ed25519 -N '' -f /var/lib/jenkins/.ssh/id_ed25519
sudo cat /var/lib/jenkins/.ssh/id_ed25519.pub
# add that public key to ~laborant/.ssh/authorized_keys on target, docker and the k8s host
# then check:
sudo -u jenkins ssh -o StrictHostKeyChecking=no laborant@target true
```

**3. Check that the remote user can run** `sudo` without a password (target), `docker` (docker VM) and `kubectl` (k8s host).

**4. Create the job:** New Item → *Pipeline* → *Pipeline script from SCM* → Git → this repo's URL, branch `main`, script path `Jenkinsfile`. Then **Build with Parameters** and set `TARGET_HOST`, `DOCKER_VM`, `K8S_HOST` and `SSH_USER` to match the playground.

## Local run
```bash
npm ci && node --test && node index.js   # http://localhost:4444
```
