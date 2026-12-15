# Deployment Guide

## ☁️ Cloud Providers

### 🟢 Oracle Cloud Free Tier (Recommended)

**Specs:**
- 4 ARM cores (Ampere A1)
- 24GB RAM
- 200GB storage
- **GRATIS selamanya**

**Steps:**

1. **Daftar Oracle Cloud:**
   - https://www.oracle.com/cloud/free/
   - Butuh credit card (tidak dipotong)

2. **Create VM Instance:**
   ```bash
   # Instance shape: VM.Standard.A1.Flex
   # OCPU: 4
   # Memory: 24GB
   # Image: Ubuntu 22.04
   # Boot volume: 200GB
   ```

3. **Keep Android ports private (important):**
   - Do not create public ingress rules for ports 5555 (ADB), 6080 (VNC), or 8000 (Web).
   - Keep SSH (port 22) restricted to your own IP where possible.
   - For remote browser access, use an SSH tunnel or a properly configured VPN.

4. **Connect via SSH:**
   ```bash
   ssh -i ssh-key.key ubuntu@[YOUR_IP]
   ```

5. **Install Docker:**
   ```bash
   sudo apt update
   sudo apt install -y docker.io docker-compose-v2
   sudo usermod -aG docker $USER
   newgrp docker
   ```

6. **Deploy Cloud Phone:**
   ```bash
   git clone https://github.com/0xN404T/cloud-phone.git
   cd cloud-phone
   cp .env.example .env
   # Edit .env and set unique, long values for AUTH_PASSWORD and WEB_PASSWORD
   docker compose up -d
   ```

7. **Access safely from your computer:**
   - Do not publish ports 8000, 5555, or 6080 to the public Internet.
   - Create an SSH tunnel from your computer:
     ```bash
     ssh -L 8000:127.0.0.1:8000 -L 6080:127.0.0.1:6080 ubuntu@[YOUR_IP]
     ```
   - Open http://127.0.0.1:8000 in your browser while the SSH session stays open.
   - Keep ADB private; it is not exposed on the host.
