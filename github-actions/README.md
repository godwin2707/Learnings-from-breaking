# github-actions-ssh-deploy

My first GitHub Actions workflow: it deploys a Node.js backend to my own server over SSH. It failed at first because I did not realize that every step runs on GitHub's runner, not on my server.

## What is GitHub Actions?

GitHub's built-in automation tool for CI/CD. You write a workflow file, and GitHub runs it on its own machine (a "runner") whenever you push code. It can test, build, and deploy an app without doing it by hand.

## What I built

- A workflow that triggers on every push to `main`.
- It runs on `ubuntu-latest` and connects to my server with SSH.
- On the server it installs git and Node.js, clones (or pulls) the repo, then runs `npm install` and `npm run build`.
- The SSH key, server IP, and server user are stored as repository secrets: `SSH_PRIVATE_KEY`, `SERVER_IP`, `SERVER_USER`.

## What I tried first (broken)

```yaml
- name: SSH into server
  run: ssh user@ip

- name: Install git
  run: sudo apt install -y git

- name: Git clone
  run: git clone https://github.com/your-username/your-repo.git

- name: Install node
  run: sudo apt install -y nodejs
```

The job hung on the SSH step and never reached the steps after it.

## The working workflow

```yaml
name: Deploy to Server

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Set up SSH key
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ secrets.SERVER_IP }} >> ~/.ssh/known_hosts

      - name: Deploy on server
        run: |
          ssh ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }} << 'EOF'
            set -e
            sudo apt update
            sudo apt install -y git curl

            # Install Node.js 20
            curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
            sudo apt install -y nodejs

            # Clone the repo (or pull if it already exists)
            if [ -d ~/my-app ]; then
              cd ~/my-app && git pull origin main
            else
              git clone https://github.com/your-username/your-repo.git ~/my-app
              cd ~/my-app
            fi

            npm install
            npm run build
          EOF
```

## What broke along the way

1. **Each `- name:` step starts a brand-new shell on the runner.** `ssh user@ip` on its own step opened an interactive session on GitHub's `ubuntu-latest` machine and waited for input, so the job hung.
2. **The next steps never reached my server.** Install git, Git clone, and Install node were separate steps, so they ran on the GitHub runner, not on my server. An SSH connection does not carry over from one step to the next.
3. **The fix is one SSH block.** All remote commands go inside a single `ssh ... << 'EOF'` block, so they run in one connection on the server.

## Things to remember when running it

- Add `SSH_PRIVATE_KEY`, `SERVER_IP`, and `SERVER_USER` under Settings > Secrets and variables > Actions.
- `set -e` stops the script at the first failed command instead of continuing silently.
- The quoted `'EOF'` stops variables from expanding on the runner, so they are expanded on the server instead.
- Keep the closing `EOF` at the same indentation as the `ssh` line.
- The server user needs passwordless `sudo`, otherwise `sudo apt install` waits for a password and hangs.

## Lessons

- Every step in a GitHub Action runs in its own shell on the runner, not on your server.
- To run commands on a server, send them all inside a single SSH block.
- Before running any command in CI/CD, ask where it is actually running.
