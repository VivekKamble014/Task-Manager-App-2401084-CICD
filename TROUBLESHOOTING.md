# Troubleshooting Guide

## Common Issues and Solutions

### 1. Webpack Module Not Found Error

**Error:**
```
Error: Cannot find module './276.js'
```

**Solution:**
```bash
# Clear Next.js cache
rm -rf .next

# Clear npm cache
npm cache clean --force

# Restart dev server
npm run dev
```

**Root Cause:** Corrupted build cache or webpack chunks

---

### 2. MongoDB Connection Error

**Error:**
```
MongooseError: connect ECONNREFUSED
```

**Solutions:**
1. **Check MongoDB is running:**
   ```bash
   # Using Docker
   docker-compose up -d mongodb
   
   # Or check local MongoDB
   mongosh
   ```

2. **Verify MONGODB_URI in .env:**
   ```env
   MONGODB_URI=mongodb://localhost:27017/taskmanager
   ```

3. **Check network connectivity:**
   ```bash
   telnet localhost 27017
   ```

---

### 3. JWT Secret Error

**Error:**
```
JWT_SECRET is not defined
```

**Solution:**
1. Create `.env` file:
   ```bash
   cp .env.example .env
   ```

2. Set JWT_SECRET:
   ```env
   JWT_SECRET=your-secret-key-minimum-32-characters
   ```

3. Generate secure secret:
   ```bash
   openssl rand -base64 32
   ```

---

### 4. Build Fails in Docker

**Error:**
```
Module not found during Docker build
```

**Solution:**
1. Check `.dockerignore` - ensure necessary files aren't excluded
2. Verify all dependencies in `package.json`
3. Rebuild without cache:
   ```bash
   docker build --no-cache -t task-manager-app .
   ```

---

### 5. Port Already in Use

**Error:**
```
Port 3000 is already in use
```

**Solution:**
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 npm run dev
```

---

### 6. Environment Variables Not Loading

**Issue:** Environment variables not accessible

**Solution:**
1. Ensure `.env` file exists in root directory
2. Restart dev server after changing `.env`
3. For production, set variables in Docker:
   ```bash
   docker run -e MONGODB_URI=... -e JWT_SECRET=...
   ```

---

### 7. Next.js Standalone Output Issues

**Error:** Build fails with standalone output

**Solution:**
- For development: Keep `output: 'standalone'` commented in `next.config.js`
- For production Docker: Set `STANDALONE=true` environment variable during build

---

### 8. Framer Motion Errors

**Error:** Animation not working

**Solution:**
```bash
# Reinstall framer-motion
npm uninstall framer-motion
npm install framer-motion@latest
```

---

### 9. Tailwind CSS Not Working

**Issue:** Styles not applying

**Solution:**
1. Check `tailwind.config.js` content paths
2. Verify `globals.css` imports Tailwind
3. Restart dev server

---

### 10. Health Check Fails

**Error:** `/api/health` returns 503

**Solutions:**
1. Check MongoDB connection
2. Verify environment variables
3. Check application logs:
   ```bash
   docker logs task-manager-app
   ```

---

## Quick Fixes

### Complete Reset
```bash
# Stop all processes
pkill -f "next dev"

# Clean everything
rm -rf .next node_modules package-lock.json

# Reinstall
npm install

# Rebuild
npm run build
```

### Docker Reset
```bash
# Stop and remove containers
docker-compose down

# Remove volumes (careful - deletes data)
docker-compose down -v

# Rebuild
docker-compose build --no-cache
docker-compose up -d
```

---

## Still Having Issues?

1. Check application logs
2. Verify all environment variables
3. Ensure MongoDB is accessible
4. Review error messages carefully
5. Check DEPLOYMENT.md for setup instructions

---

**For more help:** Review the main README.md and DEPLOYMENT.md files.


