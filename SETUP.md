# Setup Guide

## Quick Start

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Set Up Environment Variables**
   
   Create a `.env` file in the root directory with the following:
   ```env
   MONGODB_URI=mongodb://localhost:27017/taskmanager
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   NODE_ENV=development
   ```

3. **Start MongoDB**
   
   Option 1: Using Docker Compose (includes MongoDB)
   ```bash
   docker-compose up -d
   ```
   
   Option 2: Install MongoDB locally
   - Download from [MongoDB website](https://www.mongodb.com/try/download/community)
   - Start MongoDB service

4. **Run Development Server**
   ```bash
   npm run dev
   ```

5. **Open Browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Docker Setup

### Build and Run with Docker Compose
```bash
docker-compose up --build
```

This will start both MongoDB and the application.

### Build Docker Image Only
```bash
docker build -t task-manager-app .
```

### Run Docker Container
```bash
docker run -d \
  --name task-manager-app \
  -p 3000:3000 \
  -e MONGODB_URI=mongodb://your-mongodb-host:27017/taskmanager \
  -e JWT_SECRET=your-jwt-secret \
  task-manager-app
```

## Production Deployment

1. Set `NODE_ENV=production` in your `.env` file
2. Build the application:
   ```bash
   npm run build
   ```
3. Start the production server:
   ```bash
   npm start
   ```

## Jenkins CI/CD

1. Configure Jenkins with Node.js tool
2. Set up credentials for Nexus (if using)
3. Update Jenkinsfile with your server details:
   - `NEXUS_REGISTRY`: Your Nexus registry URL
   - Update deployment paths as needed
4. Create a Jenkins pipeline job pointing to this repository
5. The pipeline will automatically:
   - Checkout code
   - Install dependencies
   - Run linter
   - Build Docker image
   - Push to registry (on main branch)
   - Deploy to server (on main branch)

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running
- Check `MONGODB_URI` in `.env` file
- Verify MongoDB is accessible from your application

### Port Already in Use
- Change the port in `package.json` scripts or use `-p` flag with Docker

### Build Errors
- Clear `.next` folder: `rm -rf .next`
- Reinstall dependencies: `rm -rf node_modules && npm install`

