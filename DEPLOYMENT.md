# Deployment Guide - Task Manager App

## 🚀 CI/CD Deployment with Jenkins

This guide will help you deploy the Task Manager App using Jenkins CI/CD pipeline on your college server.

## Prerequisites

1. **Jenkins Server** installed and running
2. **Docker** installed on Jenkins server
3. **Node.js** configured in Jenkins Global Tool Configuration
4. **MongoDB** running (either locally or in Docker)
5. **Nexus Repository** (optional, for Docker image storage)

## 📋 Setup Steps

### 1. Jenkins Configuration

#### Install Required Plugins
- Docker Pipeline
- Credentials Binding
- Git

#### Configure Node.js
1. Go to **Jenkins** → **Manage Jenkins** → **Global Tool Configuration**
2. Add Node.js installation
3. Name: `nodejs`
4. Version: `18.x` or higher

#### Configure Credentials

Create the following credentials in Jenkins:

1. **Nexus Credentials** (if using Nexus):
   - ID: `nexus-credentials`
   - Type: Username with password
   - Username: Your Nexus username
   - Password: Your Nexus password

2. **MongoDB URI**:
   - ID: `mongodb-uri`
   - Type: Secret text
   - Secret: `mongodb://your-mongodb-host:27017/taskmanager`

3. **JWT Secret**:
   - ID: `jwt-secret`
   - Type: Secret text
   - Secret: Generate using `openssl rand -base64 32`

### 2. Update Jenkinsfile

Edit the `Jenkinsfile` and update these values:

```groovy
NEXUS_REGISTRY = 'your-server-ip:8082'  // Your Nexus registry URL
DEPLOY_DIR = '/opt/task-manager'        // Deployment directory
```

### 3. Create Jenkins Pipeline

1. Go to **Jenkins** → **New Item**
2. Select **Pipeline**
3. Name: `task-manager-app`
4. Configure:
   - **Pipeline** → **Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: Your Git repository URL
   - **Branch**: `main` or `master`
   - **Script Path**: `Jenkinsfile`

### 4. Environment Variables

Set these environment variables in Jenkins (Manage Jenkins → Configure System → Global properties):

- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: JWT secret key (generate a strong one)

Or use Jenkins Credentials (recommended).

## 🐳 Docker Deployment

### Manual Deployment

1. **Build the image:**
   ```bash
   docker build -t task-manager-app:latest .
   ```

2. **Run with docker-compose:**
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

3. **Or run manually:**
   ```bash
   docker run -d \
     --name task-manager-app \
     -p 3000:3000 \
     -e MONGODB_URI=mongodb://mongodb:27017/taskmanager \
     -e JWT_SECRET=your-jwt-secret \
     --restart unless-stopped \
     task-manager-app:latest
   ```

### Health Check

The application includes a health check endpoint:
```bash
curl http://localhost:3000/api/health
```

## 📝 Production Checklist

- [ ] MongoDB is running and accessible
- [ ] Environment variables are set correctly
- [ ] JWT_SECRET is strong and secure
- [ ] Docker images are built successfully
- [ ] Health check endpoint responds correctly
- [ ] Application is accessible on port 3000
- [ ] Firewall rules allow traffic on port 3000
- [ ] SSL/TLS certificate configured (if using HTTPS)
- [ ] Backup strategy for MongoDB data
- [ ] Monitoring and logging configured

## 🔧 Troubleshooting

### Build Fails
- Check Node.js version (should be 18+)
- Verify all dependencies are in package.json
- Check for syntax errors in code

### Docker Build Fails
- Ensure Dockerfile is correct
- Check if all required files are present
- Verify .dockerignore is not excluding necessary files

### Deployment Fails
- Check MongoDB connection
- Verify environment variables are set
- Check Docker logs: `docker logs task-manager-app`
- Verify port 3000 is not in use

### Health Check Fails
- Check if application started successfully
- Verify MongoDB connection
- Check application logs

## 📊 Monitoring

### View Logs
```bash
# Application logs
docker logs task-manager-app

# MongoDB logs
docker logs task-manager-mongodb

# Follow logs
docker logs -f task-manager-app
```

### Check Status
```bash
# Container status
docker ps

# Health check
curl http://localhost:3000/api/health
```

## 🔒 Security Best Practices

1. **Use strong JWT secrets** (minimum 32 characters)
2. **Keep MongoDB secure** (use authentication if possible)
3. **Use HTTPS** in production
4. **Regularly update dependencies**
5. **Monitor application logs**
6. **Backup MongoDB regularly**
7. **Use non-root user in Docker** (already configured)

## 📞 Support

For issues or questions:
- Check application logs
- Review Jenkins build logs
- Verify environment variables
- Check MongoDB connectivity

## 🎯 Quick Start

1. Clone repository
2. Configure Jenkins pipeline
3. Set up credentials
4. Update Jenkinsfile with server details
5. Run pipeline
6. Access application at `http://your-server-ip:3000`

---

**Developed by:** Vivek Kamble  
**Class:** MCA Div A  
**Roll No:** 2401084

