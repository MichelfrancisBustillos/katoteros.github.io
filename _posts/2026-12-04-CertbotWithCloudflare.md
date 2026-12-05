---
title: Enabling CertBot w/ Cloudflare
categories: [Guides]
tags: [certbot, cloudflare, dns, letsencrypt, https]
---

1. Install Certbot and Cloudflare plugin
    ```bash
    sudo apt update
    sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc -y
    sudo python3 -m venv /opt/certbot/
    sudo /opt/certbot/bin/pip install --upgrade pip
    sudo /opt/certbot/bin/pip install certbot certbot-dns-cloudflare
    sudo ln -s /opt/certbot/bin/certbot /usr/local/bin/certbot
    sudo certbot certificates
    ```

2. Create a Cloudflare API token
   - Go to your Cloudflare dashboard and navigate to "My Profile" > "API Tokens" > "Create Token".
   - Use the "Edit zone DNS" template and select the zone you want to manage.

3. Create a Cloudflare credentials file
   - Create a file at `/etc/letsencrypt/cloudflare.ini` with the following content:
     ```text
     # Cloudflare API token used by Certbot
     dns_cloudflare_api_token = YOUR_CLOUDFLARE_API_TOKEN
     ```

4. Secure the credentials file
   ```bash
   sudo chmod 600 /etc/letsencrypt/cloudflare.ini
   ```

5. Obtain a certificate using Certbot with Cloudflare DNS plugin
   ```bash
    sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials /etc/letsencrypt/cloudflare.ini -d yourdomain.com
    ```

6. Mount the certificate into docker-compose.yml
   - Update your `docker-compose.yml` to mount the certificate files:
     ```yaml
     services:
       your_service:
         volumes:
           - /etc/letsencrypt/:/etc/letsencrypt/:ro
     ```