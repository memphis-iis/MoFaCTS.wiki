# Getting Started: Installation Guide

**Last Updated:** 2025-01-12 | **For:** Administrators & Developers | **Version:** Meteor 3.3.2+

---

## 🎯 Choose Your Installation Type

MoFaCTS supports multiple deployment scenarios. Choose the option that best fits your needs:

### 🖥️ Local Development
**For:** Developers, testing, content creation

- Install on your local machine
- Fast iteration and debugging
- No public access needed
- **→ [Local Install Guide](Local-Install)**

### 🌐 Production Server
**For:** Hosting live content for students

- Deploy to a cloud server (AWS, DigitalOcean, etc.)
- Public access via domain name
- SSL/HTTPS support
- **→ [Remote Install Guide](Remote-Install)**

### 🔧 Build from Source
**For:** Developers modifying MoFaCTS code

- Custom modifications to source code
- Build Docker images
- Push to Docker Hub
- **→ [Build Guide](Building-Mofacts-using-Docker-Compose)**

---

## 📊 Deployment Comparison

| Feature | Local Development | Production Server |
|---------|-------------------|-------------------|
| **Purpose** | Testing & Development | Live student access |
| **Access** | localhost only | Public internet |
| **Setup Time** | 15-30 minutes | 30-60 minutes |
| **Cost** | $0 (uses your computer) | $282-957/year ([see cost analysis](MoFaCTS-Implementation-Cost-analysis)) |
| **RAM Required** | 3GB (Mini) / 64GB (Full) | 3GB (Mini) / 64GB (Full) |
| **Storage** | 40GB | 40GB |
| **SSL/HTTPS** | Not needed | Required for production |
| **Suitable for** | 1-5 users | Unlimited users |

---

## 📋 MoFaCTS Versions

MoFaCTS comes in two flavors:

### MoFaCTS-Mini
- **RAM:** 3GB minimum
- **Features:** Core learning platform
- **Use case:** Most classrooms and small deployments
- ✅ **Recommended for most users**

### MoFaCTS-Full
- **RAM:** 64GB minimum
- **Features:** Core platform + ML-powered authoring tools
- **Use case:** Advanced research, large-scale content generation
- 💰 **Higher resource requirements**

> 💡 **Tip:** Start with MoFaCTS-Mini unless you specifically need the ML authoring features.

---

## 🛠️ Prerequisites

### Software Requirements (All Installations)
- **Docker** - [Install Docker](https://docs.docker.com/get-docker/)
- **Docker Compose** - [Install Docker Compose](https://docs.docker.com/compose/install/)

### Additional Requirements by Type

**Local Development:**
- Vagrant (optional, recommended)
- VirtualBox (if using Vagrant)
- Git

**Production Server:**
- Linux server (Ubuntu 18.04+ recommended, see [Ubuntu 24.04 upgrade guide](https://github.com/memphis-iis/mofacts/blob/main/docs_dev/UBUNTU-24.04-UPGRADE-GUIDE.md))
- Domain name (for SSL)
- Apache or Nginx (for reverse proxy)

**Build from Source:**
- Docker Hub account
- Node.js 22.x
- Meteor 3.3.2+

---

## ⚡ Quick Start Options

### Option 1: Local Development (Fastest)

```bash
# Clone the deployment repo
git clone https://github.com/memphis-iis/mofacts-docker.git
cd mofacts-docker

# Edit settings
nano /mofactsAssets/settings.json

# Start with Vagrant (recommended)
vagrant up && vagrant ssh

# OR start with Docker directly
docker-compose up -d

# Access at: http://localhost:3000
```

**→ [Full Local Install Guide](Local-Install)**

### Option 2: Production Server

```bash
# On your server
mkdir /mofactsAssets
cd /mofactsAssets

# Create settings.json
nano settings.json

# Pull deployment files
git clone https://github.com/memphis-iis/mofacts-docker.git
cd mofacts-docker

# Start services
docker-compose up -d

# Configure Apache/Nginx reverse proxy
# Set up SSL with Let's Encrypt
```

**→ [Full Remote Install Guide](Remote-Install)**

### Option 3: Build Custom Version

```bash
# Clone main repo
git clone https://github.com/memphis-iis/mofacts.git
cd mofacts/mofacts/.deploy

# Login to Docker Hub
docker login

# Edit docker-compose.yaml with your Docker Hub username

# Build images
docker-compose build

# Push to Docker Hub
docker-compose push
```

**→ [Full Build Guide](Building-Mofacts-using-Docker-Compose)**

---

## 🔒 Initial Configuration

All installations require a `settings.json` file. Create `/mofactsAssets/settings.json`:

```json
{
  "adminEmail": "your-email@example.com",
  "adminPassword": "your-secure-password",
  "rootURL": "http://localhost:3000",
  "assetPath": "/mofactsAssets"
}
```

> ⚠️ **Security:** Change the admin password immediately after first login!

---

## ✅ Verification

After installation, verify MoFaCTS is running:

1. **Check Docker containers:**
   ```bash
   docker ps
   ```
   You should see containers for:
   - `mofacts` (main application)
   - `mongodb` (database)
   - `mofacts-syllables` (for TTS features)

2. **Check logs:**
   ```bash
   docker logs mofacts --tail 50
   ```
   Look for: `App running at: http://localhost:3000`

3. **Access the application:**
   - Open your browser
   - Navigate to `http://localhost:3000` (local) or your domain (production)
   - You should see the MoFaCTS login page

4. **Login as admin:**
   - Use the credentials from your `settings.json`
   - Verify you can access Admin Controls

---

## 🆘 Troubleshooting

### Container Won't Start
```bash
# Check logs
docker logs mofacts

# Common issues:
# - Port 3000 already in use → Change port in docker-compose.yaml
# - Memory limit too low → Increase Docker memory allocation
# - Missing settings.json → Create the file as shown above
```

### Can't Connect to Database
```bash
# Restart MongoDB container
docker restart mongodb

# Check MongoDB logs
docker logs mongodb
```

### "Cannot find module" Errors
```bash
# Rebuild without cache
docker-compose build --no-cache
docker-compose up -d
```

### 502 Bad Gateway (Production)
- Check Apache/Nginx configuration
- Verify reverse proxy is pointing to port 3000
- Check firewall rules

---

## 📚 Next Steps

After installation:

1. **Configure your instance:**
   - [Admin Reference](Admin-Reference) - Administrative features
   - Set up SSL/HTTPS (production only)
   - Configure backups

2. **Create content:**
   - [Quick Start: Content Creation](Quick-Start-Content-Creation)
   - Upload your first TDF package

3. **Invite users:**
   - [User Administration](Admin-Reference#user-admin)
   - Create teacher and student accounts

4. **Monitor performance:**
   - Check server resources
   - Review [Cost Analysis](MoFaCTS-Implementation-Cost-analysis)

---

## 📚 See Also

- **[Local Install](Local-Install)** - Detailed local development setup
- **[Remote Install](Remote-Install)** - Detailed production server setup
- **[Building from Source](Building-Mofacts-using-Docker-Compose)** - Custom builds
- **[Admin Reference](Admin-Reference)** - Administrative functions
- **[Cost Analysis](MoFaCTS-Implementation-Cost-analysis)** - Budget planning
- **[GitHub Repository](https://github.com/memphis-iis/mofacts)** - Source code
- **[FAQ](FAQ)** - Common questions

---

## 💡 Best Practices

✅ **DO:**
- Use MoFaCTS-Mini for most deployments
- Start with local development before production
- Keep Docker images updated
- Configure regular database backups
- Use SSL/HTTPS in production
- Monitor server resources

❌ **DON'T:**
- Deploy to production without testing locally first
- Use default passwords in production
- Allocate less than 3GB RAM
- Skip database backups
- Expose port 3000 directly (use reverse proxy)

---

**Need Help?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
