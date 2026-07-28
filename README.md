# Ansible

A set of Ansible playbooks for practicing configuration management and automation — installing software, hardening hosts, and enforcing AWS settings without logging into machines by hand.

## What's in this repo

"first-playbook.yaml"  Installs and configures **Apache HTTPD** on target hosts: installs `apache2`, copies a custom `index.html` into `/var/www/html` with the right owner/permissions, then restarts the service 

"Ansibl-Error-Handling/main.yaml"  Demonstrates **error handling** in Ansible — updates `openssh`/`openssl` with `ignore_errors`, checks whether Docker is already installed, and conditionally installs `docker.io` only `when` that check fails 

"s3-versioning-enforce.yaml/s3_playbook.yaml"  Runs against **AWS (localhost)** rather than remote servers — lists all S3 buckets in the account and enforces **versioning** on every bucket it finds 


##  How it works, step by step

### "first-playbook.yaml"
1. Targets `all` hosts in the inventory, escalating privileges with `become: true`.
2. Installs `apache2` via the `apt` module.
3. Copies a local `index.html` to `/var/www/html` on the remote host, setting owner/group to `root` and permissions to `0644`.
4. Restarts the `apache2` service so the new page is served.

### "Ansibl-Error-Handling/main.yaml"
1. Attempts to update `openssh` and `openssl` to their latest versions, looping over both packages. `ignore_errors: yes` means the playbook keeps running even if a package fails to update.
2. Runs `docker --version` and registers the result. Since Docker may not exist yet, this step also uses `ignore_errors: yes`.
3. Prints the captured output for visibility (`debug` module).
4. Installs `docker.io` **only if** the version check failed — i.e. only when Docker isn't already present. This is a simple example of conditional (`when`) execution based on a previous task's result.

### "s3-versioning-enforce.yaml/s3_playbook.yaml"
1. Runs locally (`hosts: localhost`) — this playbook talks to the **AWS API**, not a remote server.
2. Lists every S3 bucket in the connected AWS account using the `amazon.aws.s3_bucket_info` module.
3. Loops over each returned bucket and enables **versioning** on it via `amazon.aws.s3_bucket`.

## ⚙️ Requirements

- Ansible installed on the control machine
  
- SSH access to target hosts (for the first two playbooks) — see `Ansibl-Error-Handling/inventory.ini` for the inventory format
  
- For the S3 playbook: AWS credentials configured, plus the `amazon.aws` collection (`ansible-galaxy collection install amazon.aws`)

## How to run

# Server playbooks (edit the inventory file with your own hosts first)
ansible-playbook -i inventory.ini first-playbook.yaml
ansible-playbook -i Ansibl-Error-Handling/inventory.ini Ansibl-Error-Handling/main.yaml

# AWS playbook (runs against localhost, uses your AWS credentials)
ansible-playbook s3-versioning-enforce.yaml/s3_playbook.yaml

## Status

🚧 Learning project — each folder is a self-contained exercise in a different Ansible concept (basic provisioning, error handling, AWS automation).
