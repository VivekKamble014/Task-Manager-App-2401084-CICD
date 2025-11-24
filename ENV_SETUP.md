# Environment Variables Setup Guide

## Quick Start

1. **Copy the example file:**
   ```bash
   cp .env.example .env
   ```

2. **Update the values in `.env`** according to your environment

3. **Generate a secure JWT secret:**
   ```bash
   # Using OpenSSL
   openssl rand -base64 32
   
   # Or using Node.js
   node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
   ```

## Required Environment Variables

### `MONGODB_URI` (Required)
MongoDB connection string. Examples:

- **Local MongoDB:**
  ```
  MONGODB_URI=mongodb://localhost:27017/taskmanager
  ```

- **MongoDB with Authentication:**
  ```
  MONGODB_URI=mongodb://username:password@localhost:27017/taskmanager?authSource=admin
  ```

- **MongoDB Atlas (Cloud):**
  ```
  MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/taskmanager?retryWrites=true&w=majority
  ```

- **Docker Compose:**
  ```
  MONGODB_URI=mongodb://mongodb:27017/taskmanager
  ```

### `JWT_SECRET` (Required)
Secret key for JWT token signing. **MUST be changed in production!**

- Minimum recommended length: 32 characters
- Use a strong, random string
- Never commit this to version control
- Use different secrets for different environments

**Generate a secure secret:**
```bash
openssl rand -base64 32
```

### `NODE_ENV` (Optional)
Application environment. Defaults to `development`.

- `development` - Development mode with detailed logging
- `production` - Production mode with optimizations
- `test` - Test environment

## Optional Environment Variables

### `PORT` (Optional)
Server port. Defaults to `3000`.

```
PORT=3000
```

### `HOSTNAME` (Optional)
Server hostname. Defaults to `0.0.0.0`.

```
HOSTNAME=0.0.0.0
```

### `NEXT_PUBLIC_APP_URL` (Optional)
Base URL of your application (for production).

```
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

## Environment-Specific Examples

### Development
```env
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=dev-secret-key-minimum-32-characters-long
```

### Production
```env
NODE_ENV=production
PORT=3000
HOSTNAME=0.0.0.0
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/taskmanager?retryWrites=true&w=majority
JWT_SECRET=<generate-strong-secret-using-openssl>
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

### Docker Compose
```env
NODE_ENV=production
MONGODB_URI=mongodb://mongodb:27017/taskmanager
JWT_SECRET=<generate-strong-secret-using-openssl>
```

## Security Best Practices

1. **Never commit `.env` files** to version control
2. **Use strong, unique secrets** for each environment
3. **Rotate secrets regularly** in production
4. **Use environment-specific values** (dev, staging, prod)
5. **Store production secrets** in secure secret management systems
6. **Limit access** to production environment variables

## Troubleshooting

### MongoDB Connection Issues
- Verify MongoDB is running: `mongosh` or `mongo`
- Check connection string format
- Verify network connectivity
- Check firewall settings

### JWT Authentication Issues
- Ensure `JWT_SECRET` is set and not empty
- Verify secret is the same across all instances
- Check token expiration settings

### Port Already in Use
- Change `PORT` in `.env` file
- Or stop the process using port 3000

## Need Help?

Refer to the main [README.md](./README.md) for more information about the application setup.

