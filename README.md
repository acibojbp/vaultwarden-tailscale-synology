# Vaultwarden with Tailscale on Synology NAS

Self-hosting your password manager gives you full control over your data. [Vaultwarden](https://github.com/dani-garcia/vaultwarden) is a lightweight, open-source Bitwarden alternative, but it requires HTTPS to run securely. Using Tailscale, we can serve HTTPS without exposing your NAS to the internet, allowing safe remote access from any device.

_**Disclaimer:** This guide provides a reference for setting up Vaultwarden on a Synology NAS with Tailscale. It is **not** a complete step-by-step tutorial and assumes you are familiar with containers and managing your Tailnet. Securing and backing up the instance, as well as any actions or changes made to your Tailnet, are the user’s responsibility. Any data loss, misconfigurations, or issues are not the author’s liability._

## Step 1: Prepare the Tailscale Node and Project

### Generate a Tailscale Auth Key

Create a Tailnet node (the Tailscale container) to serve HTTPS for Vaultwarden.

1. Log in to the Tailscale admin console.
2. Go to **Settings** → **Personal Settings** → **Keys**.
3. Generate a new Auth Key.

This Auth Key will later be used to authenticate the **Tailscale container node** created in **Synology Container Manager** and add it to your Tailnet.

### Create Folder Structure

Next, create the required folder structure for this project:

```
/volume1/docker/vaultwarden/
/volume1/docker/vaultwarden/data/
/volume1/docker/vaultwarden/tailscale/
```

These directories will store the Vaultwarden data and the persistent state for the Tailscale container.

###  Create the Vaultwarden Project

Create a **new project** in Synology Container Manager and use the following `docker-compose` configuration:

```yaml
---
services:
  ts-vaultwarden:
    image: tailscale/tailscale:latest
    container_name: ts-vaultwarden
    environment:
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_HOSTNAME=vaultwarden
      - TS_AUTHKEY=tskey-auth-xxxxxxxx
    volumes:
      - /volume1/docker/vaultwarden/tailscale:/var/lib/tailscale
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    restart: unless-stopped
```

In the `TS_AUTHKEY` environment variable, replace `tskey-auth-xxxxxxxx` with the Auth Key generated in the previous step.

Once the container is running, log in to your Tailscale **admin console** and confirm that the new node appears in your Tailnet. Disable **key expiry** for this node to prevent it from losing access in the future.

> Note: The value set in `TS_HOSTNAME` is the name that will appear for this node in your Tailnet.

## Step 2: Enable MagicDNS and Configure Tailscale Serve

Go to your **Tailscale Admin Console**.

1. Navigate to **DNS Settings**.  
2. Enable **MagicDNS**.  
3. Enable **HTTPS Certificates**.

This allows Tailscale to automatically generate and manage HTTPS certificates for your node.

### Configure Tailscale Serve

SSH into your Synology NAS and enter the Tailscale container:

```bash
sudo docker exec -it ts-vaultwarden sh
```

Once inside the container, check the current serve status:

```bash
tailscale serve status
```

You should see: `No serve config`

Now start Tailscale Serve in the background:

```bash
tailscale serve --bg 80
```

> Note: The container serves HTTP on port 80, but Tailscale automatically provides HTTPS via your Tailnet domain.
> 
> Read more about [Tailscale serve](https://tailscale.com/docs/features/tailscale-serve).

After running this command, you should see something similar to:

```bash
Available within your tailnet:

https://vaultwarden.(your-tailnet).ts.net/
|-- proxy http://127.0.0.1:80

Serve started and running in the background.
To disable the proxy, run: tailscale serve --https=443 off
```

This configures Tailscale to serve HTTPS for Vaultwarden by proxying traffic to `http://127.0.0.1:80`.

You can now securely access Vaultwarden over HTTPS using your Tailnet domain.

## Step 3: Add Vaultwarden Service

Now that Tailscale Serve is configured and HTTPS is working, we can add **Vaultwarden** to the same project.

Update your project `docker-compose` file to include the Vaultwarden service:

```yaml
---
services:
  ts-vaultwarden:
    image: tailscale/tailscale:latest
    container_name: ts-vaultwarden
    environment:
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_HOSTNAME=vaultwarden
      - TS_AUTHKEY=tskey-auth-xxxxxxxx
    volumes:
      - /volume1/docker/vaultwarden/tailscale:/var/lib/tailscale
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    restart: unless-stopped

  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    environment:
      ADMIN_TOKEN: yourTempAdminToken
    network_mode: service:ts-vaultwarden
    depends_on:
      - ts-vaultwarden
    restart: unless-stopped
    volumes:
      - /volume1/docker/vaultwarden/data:/data
```

You can set a **temporary `ADMIN_TOKEN`** for initial access to the admin panel. We will replace this with a more secure hashed token shortly.

---

### Generate a Secure Admin Token

SSH into your Synology NAS and run:

```bash
sudo docker exec -it vaultwarden /vaultwarden hash
```

You will be prompted to enter a password.  
After entering it, Vaultwarden will output an **Argon2 hashed password**. Copy this value.

---

### Replace the Temporary Admin Token

1. Access the Vaultwarden admin panel at: `https://vaultwarden.(your-tailnet).ts.net/admin`
2. Log in using the **temporary `ADMIN_TOKEN`** set in the environment variable earlier.
3. Go to **General Settings**.
4. Replace the existing Admin Token with the **Argon2 hash** generated via SSH.
5. Save the changes.

---

### Remove Temporary Environment Variables

At this stage, both the temporary `ADMIN_TOKEN` and the `TS_AUTHKEY` are no longer required.

- The `ADMIN_TOKEN` has been replaced with the Argon2 hash inside the Vaultwarden admin settings.
- The Tailscale node has already authenticated with your Tailnet, so `TS_AUTHKEY` is no longer needed.

Stop the project, remove these two environment variables from your `docker-compose` file, and then start the project again.

## Step 4: Harden Vaultwarden & Finalize Setup

Access the Vaultwarden web app via your Tailnet domain: `https://vaultwarden.(your-tailnet).ts.net/`

1. **Initial Sign-ups**  
   - By default, sign-ups are allowed.  
   - Create all the accounts you need.  

> Note: You do **not** need to provide a legitimate email address since this setup is local, and SMTP is not used.

2. **Harden the Instance**

After creating the necessary accounts, go to the **Admin Panel** and update these settings:

**General Settings**:  
- **Allow Sends**: Unchecked  
- **Allow New Signups**: Unchecked  
- **Allow Invitations**: Unchecked  

**SMTP Settings**:  
- **Enabled**: Unchecked  

This locks down the Vaultwarden instance, preventing new accounts, invitations, or emails from being sent. 

Keep your Vaultwarden container up to date to receive security patches.

## Step 5: Access Vaultwarden

You can now use Vaultwarden through the official **Bitwarden apps** or browser extensions. In this example, we’ll use the **browser extension**.

On the login page of the extension:

1. On **Accessing: bitwarden.com**, select **Self-Hosted** and enter your Vaultwarden Tailnet domain as the **Server URL**: `https://vaultwarden.(your-tailnet).ts.net/`
2. Log in using the **email account** you created. Ensure your device is **connected to Tailscale** to access synced passwords and save new logins.

> [!IMPORTANT]  
> - You can access passwords already synced locally without Tailscale; however, to save new logins or sync passwords across devices, Tailscale must be active.
> - Ensure the **Bitwarden client is secured** on all devices; use biometrics, strong PINs, or other hardening features where available.

## Step 6: Backups

You can use any backup method you prefer. Regularly back up these folders, test restores, and consider storing copies offsite or in cloud storage.

- The Vaultwarden data folder: `/volume1/docker/vaultwarden/data/`
- (Optional) The Tailscale folder: `/volume1/docker/vaultwarden/tailscale/` to preserve node state
- The `docker-compose.yml` file for your project configuration
