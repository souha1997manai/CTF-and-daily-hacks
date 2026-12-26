# Daily Hack #18: Leak the App Admin Token

> **Platform:** HackerDNA  
> **Category:** Web & API Security  
> **Difficulty:** 3/4   
<img width="1067" height="792" alt="image" src="https://github.com/user-attachments/assets/d8c84ba7-8fef-4600-8c83-41df19cc0bbe" />


## Scenario
We have shell access on the host `app01` as the unprivileged `nginx` user, starting in the application directory `/opt/acme/app`. My goal is to locate and retrieve the application's admin token.

## Context
Modern applications commonly avoid hardcoding sensitive credentials directly inside their source code or main configuration files. Instead, they often load secrets at runtime from external environment files or secret management systems. Yet, if file permissions or deployment pipelines are misconfigured, a low-privileged user with local access (such as a compromised web server user) can still follow the trail and read those secrets.

## Understanding the mission
From the mission briefing:
- The admin token is **not** stored directly in the app configuration.
- It is loaded at runtime from an **environment file** somewhere on disk.
- We need to inspect the application files in `/opt/acme/app`, trace the path to the environment file, and extract the value of `ADMIN_TOKEN`.

## Analysis
inspecting the directory contents and configuration file:
1. **`config.py`** is world-readable (`-rw-r--r--`).
2. Inside `config.py`, the code defines:
   ```python
   SECRET_ENV_PATH = '/etc/acme/secret.env'
   ADMIN_TOKEN = os.environ.get('ADMIN_TOKEN')  # populated from SECRET_ENV_PATH

The comment confirms that the environment file is shipped by the deploy pipeline and loaded by systemd via EnvironmentFile= for the acme-app service.
Because /etc/acme/secret.env is readable by the nginx user, there is no permission boundary protecting the application's runtime secrets from a compromised web-tier account.

## Solving 
# Step 1: enumerate the Application Directory

List all files (including the hidden ones) in /opt/acme/app:       "ls -la"

Output:
(bash)

drwxr-xr-x 2 root root 4096 Jun 13 2026 .

drwxr-xr-x 3 root root 4096 Jun 13 2026 ..

-rw-r--r-- 1 root root   84 Jun 13 2026 app.py

-rw-r--r-- 1 root root  340 Jun 13 2026 config.py

-rw-r--r-- 1 root root   30 Jun 13 2026 requirements.txt

-rw-r--r-- 1 root root   86 Jun 13 2026 wsgi.py

# Step 2: Inspect the Configuration File

Read config.py to see how the application handles configuration and secrets:          "cat config.py"

Key findings:
(in Python)

App settings for the Acme admin API

DEBUG = False

DB_HOST = '10.0.0.21'

DB_NAME = 'acme'

Admin token is NOT stored here. It is loaded at runtime from the

environment file shipped by the deploy pipeline.

SECRET_ENV_PATH = '/etc/acme/secret.env'

ADMIN_TOKEN = os.environ.get('ADMIN_TOKEN')  # populated from SECRET_ENV_PATH


# Step 3: Read the Environment File

Follow the path discovered in config.py and inspect /etc/acme/secret.env:          "cat /etc/acme/secret.env"

Output:

Loaded by systemd EnvironmentFile= for the acme-app service

DB_PASSWORD=acme_db_ro_2026

ADMIN_TOKEN=#################                 **That's our token!!!**

SESSION_SIGNING_KEY=k9d2f7a1

## Notes & Security Takeaways

Separation of secrets from code is not enough on its own: Moving credentials out of config.py into a .env file only prevents accidental commits to version control—it does not protect against local read access if file permissions are too permissive.

Least Privilege & File Permissions: Environment files containing secrets (like /etc/acme/secret.env) should be owned by root (or the dedicated app service account) with strict permissions (chmod 600 or chmod 640), ensuring other users like nginx cannot read them.

Use a Dedicated Secrets Manager: In production, sensitive tokens (ADMIN_TOKEN, DB_PASSWORD, SESSION_SIGNING_KEY) are better managed via dedicated secret stores (HashiCorp Vault, AWS Secrets Manager, or systemd LoadCredential=) rather than plaintext .env files on disk.

Assume Breach / Blast Radius: Because secret.env also contained the database password and session signing key, a single misconfigured file exposed multiple critical layers of the application simultaneously.

## What I've Learned

This was an opportunity for me to practice how to systematically trace secret references from application source/config files to runtime environment files on Linux.

-systemd services often use EnvironmentFile= to inject secrets into an application's environment at startup.

-How simple file-permission misconfigurations allow lateral privilege escalation/secret exfiltration from a low-privileged web user (nginx) !

-The importance of combining externalized secrets with strict OS-level access controls (chown/chmod).
