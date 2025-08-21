# n8n Multi-User Server: Complete Installation Guide

This guide provides a step-by-step plan for setting up a dedicated server with individual, containerized n8n instances for each member of your team. Each user will get their own secure subdomain.

**Our Architecture:**

* **Server:** A single AWS Lightsail instance (4GB RAM).
* **Management:** CloudPanel to easily manage sites, subdomains, and reverse proxies.
* **User Setup:** Each user gets a `username.yourdomain.com` subdomain.
* **n8n Installation:** Each subdomain will be proxied to a dedicated, isolated Docker container.

---

## Part 1: Server & CloudPanel Setup

### Step 1: Launch Your AWS Lightsail Instance

1. Navigate to the **AWS Lightsail console**.
2. Click **Create instance**.
3. Choose a region (e.g., `us-east-1` - N. Virginia).
4. Pick a platform: **Linux/Unix**.
5. Select a blueprint: **OS Only** -> **Ubuntu 22.04 LTS**.
6. Choose your instance plan: Select the **$20/month plan (4 GB RAM, 2 vCPU, 80 GB SSD)**.
7. Give your instance a unique name (e.g., `n8n-team-server`) and click **Create instance**.
8. Once created, go to the **Networking** tab for your instance and create a **Static IP**. Attach it to your instance and note this IP address.

### Step 2: Point Your Domain to the Server

1. Go to your domain registrar's DNS settings for the domain you'll be using (e.g., `mycompany.com`).
2. Create two "A" records:
    * One for the root domain: `mycompany.com` -> points to your Static IP.
    * One for wildcards: `*.mycompany.com` -> points to your Static IP. This allows you to create `user1.mycompany.com`, `user2.mycompany.com`, etc., without adding new DNS records each time.

### Step 3: Install CloudPanel & Docker

1. Connect to your Lightsail instance using SSH.
2. First, update your server:

    ```bash
    sudo apt update && sudo apt upgrade -y
    ```

3. Install CloudPanel using the official installer script.

    ```bash
    curl -sS https://installer.cloudpanel.io/ce/v2/install.sh -o install.sh; \
    echo "e94622a386125337992a5494295825313d790403565408304499175513515082 install.sh" | \
    sha256sum -c && sudo bash install.sh
    ```

4. Once CloudPanel is installed, install Docker and Docker Compose:

    ```bash
    sudo apt-get install -y docker.io docker-compose
    sudo systemctl start docker
    sudo systemctl enable docker
    ```

    > **Note:** For newer systems, you may want to install the latest Docker Compose v2:
>
    > ```bash
    > sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    > sudo chmod +x /usr/local/bin/docker-compose
    > ```

5. Access CloudPanel at `https://<your-static-ip>:8443`, create your admin user, and log in.

---

## Part 2: Creating Individual User Instances (Repeatable Recipe)

Follow this entire section for **each user** you are onboarding. It's highly recommended to keep a simple spreadsheet to track which user is assigned which subdomain and which port number.

### Step 4: Add a User Site in CloudPanel

1. In CloudPanel, go to **Sites** -> **+ Add Site**. Choose Generic PHP Site.
2. Choose **Create a Generic Site**.
3. Fill in the details for the user:
    * **Domain Name:** `user-name.yourdomain.com` (e.g., `sarah.mycompany.com`)
    * **Site User:** Create a new user with the same name (e.g., `sarah`).
    * **PHP Version:** Choose the latest available (it won't be used, but is required).
4. Click **Create**.

### Step 5: Deploy the n8n Docker Container

1. Connect to your server via SSH.
2. Navigate to the home directory for the user you just created in CloudPanel:

    ```bash
    cd /home/user-name/   # e.g., cd /home/sarah/
    ```

3. Create a `docker-compose.yml` file for this user:

    ```bash
    nano docker-compose.yml
    ```

4. Paste the following configuration inside. **This is the most critical step.**

    > **IMPORTANT:** Use the **official n8n Docker registry** image and assign unique ports for each user.

    ```yml
    services:
      n8n:
        # CRITICAL: Use the official n8n Docker registry (NOT n8nio/n8n)
        image: docker.n8n.io/n8nio/n8n
        restart: always
        # IMPORTANT: Assign a UNIQUE port for each user.
        # Format is HOST_PORT:CONTAINER_PORT. CONTAINER_PORT is always 5678.
        # Example for 'sarah': "127.0.0.1:5681:5678"
        # Example for 'mike': "127.0.0.1:5682:5678"
        ports:
          - "127.0.0.1:5681:5678" # <-- CHANGE THIS HOST PORT FOR EACH USER
        environment:
          - N8N_HOST=sarah.mycompany.com # <-- CHANGE THIS
          - N8N_PORT=5678
          - N8N_PROTOCOL=https
          - NODE_ENV=production
          - WEBHOOK_URL=https://sarah.mycompany.com/ # <-- CHANGE THIS
          - GENERIC_TIMEZONE=UTC # Set your preferred timezone
          # IMPORTANT: Create a unique, random, long string for this key (no quotes needed)
          - N8N_ENCRYPTION_KEY=CHANGE_THIS_TO_A_VERY_LONG_RANDOM_SECRET_KEY_FOR_USER
          # Fix deprecation warnings
          - N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
          - N8N_RUNNERS_ENABLED=true
        volumes:
          - user_storage:/home/node/.n8n

    # Use Docker-managed volumes for better permission handling
    volumes:
      user_storage:
        external: true
    ```

5. **Create the external volume before starting the container:**

    ```bash
    # Create a unique volume name for each user
    sudo docker volume create sarah_storage  # Change 'sarah' to user name
    ```

6. Save the docker-compose.yml file (`CTRL+X`, `Y`, `Enter`).

7. Start the n8n container in the background:

    ```bash
    sudo docker-compose up -d
    ```

    > **Troubleshooting:** If you get "Command 'start' not found" errors, ensure you're using the official `docker.n8n.io/n8nio/n8n` image, not `n8nio/n8n`.

### Step 6: Link Subdomain to Container via Reverse Proxy

This step tells CloudPanel how to direct traffic from `sarah.mycompany.com` to Sarah's container.

1. In CloudPanel, go to **Sites** and click **Manage** for the user's site.
2. From the left menu, select **Reverse Proxy** and click **+ Add Reverse Proxy**.
3. In the **URL** field, enter the local address and **unique port** you assigned to this user's container:
    * **URL:** `http://127.0.0.1:5681`  # <-- Use the same port you set in docker-compose.yml

4. **Configure the reverse proxy with proper headers for n8n:**

    Replace the default CloudPanel Vhost configuration with the following complete configuration:

    ```nginx
    location ~* ^.+\.(css|js|jpg|jpeg|gif|png|ico|gz|svg|svgz|ttf|otf|woff|woff2|eot|mp4|ogg|ogv|webm|webp|zip|swf|map|mjs)$ {
      auth_basic off;  # Disable basic auth for static files
      try_files $uri @n8n_proxy;
      add_header Access-Control-Allow-Origin "*";
      expires max;
      access_log off;
    }
    
    location @n8n_proxy {
      proxy_pass http://127.0.0.1:5681;  # Match your container port
      proxy_set_header Host $host;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location / {
      # Change the port to match the one in your docker-compose.yml file
      proxy_pass http://127.0.0.1:5681;  # Match your container port
      proxy_set_header Host $host;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }
    ```

    > **Important:** Make sure to update the port numbers (5681 in this example) to match each user's unique port from their docker-compose.yml file.

### Step 7: Authentication Setup

1. In CloudPanel, ensure **Basic Auth is disabled** for the site.
2. Let n8n handle authentication through its own user management system.
3. Users will create their owner account on first visit to their subdomain.

---

## Troubleshooting Common Issues

### "Command 'start' not found" Error

* **Cause:** Using wrong Docker image (`n8nio/n8n` instead of `docker.n8n.io/n8nio/n8n`)

* **Solution:** Update docker-compose.yml to use the official registry image

### Permission Denied Errors

* **Cause:** File permission conflicts between host and container

* **Solution:** Use Docker-managed volumes with `external: true` instead of bind mounts

### Blank Page or 404 Errors

* **Cause:** NGINX serving static files instead of proxying to n8n

* **Solution:** Remove static file location blocks that conflict with the reverse proxy

### Basic Auth Loop

* **Cause:** NGINX basic auth conflicting with n8n's authentication

* **Solution:** Disable CloudPanel basic auth and use n8n's built-in authentication

### Static File Serving Issues

* **Cause:** NGINX trying to serve n8n's JavaScript assets as static files

* **Solution:** Use the complete Vhost configuration with proper static file handling and fallback to proxy

---

## Maintenance Tips

1. **Backup Volumes:** Regularly backup Docker volumes:

   ```bash
   docker run --rm -v user_storage:/source -v $(pwd):/backup alpine tar czf /backup/user-backup.tar.gz -C /source .
   ```

2. **Update n8n:** Pull latest images and restart containers:

   ```bash
   docker-compose pull
   docker-compose down
   docker-compose up -d
   ```

3. **Monitor Resources:** Keep track of memory and disk usage as you add more users.

4. **Volume Management:** List all volumes with `docker volume ls` and clean up unused ones periodically.

---

**That's it!** Each user instance is now isolated, secure, and fully functional. Users can navigate to their subdomain and set up their n8n account with their own workflows and credentials. Simply repeat **Part 2 (Steps 4-7)** for each new user, using unique subdomains, ports, and volume names.
