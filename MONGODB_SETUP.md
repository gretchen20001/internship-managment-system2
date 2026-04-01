# MongoDB Setup Guide

This guide will help you set up MongoDB for the Internship Management System.

## Option 1: Local MongoDB Installation

### Windows

1. **Download MongoDB Community Server**
   - Visit: https://www.mongodb.com/try/download/community
   - Download the Windows installer
   - Run the installer and follow the setup wizard
   - Choose "Complete" installation
   - Install MongoDB as a Windows Service (recommended)

2. **Verify Installation**
   - MongoDB should be running automatically
   - You can verify by opening Command Prompt and running:
     ```bash
     mongod --version
     ```

3. **Create Environment File**
   - Create a `.env.local` file in the root directory
   - Add the following:
     ```
     MONGODB_URI=mongodb://localhost:27017/internship-management
     JWT_SECRET=your-secret-key-change-in-production
     ```

### macOS

1. **Install using Homebrew**
   ```bash
   brew tap mongodb/brew
   brew install mongodb-community
   ```

2. **Start MongoDB**
   ```bash
   brew services start mongodb-community
   ```

3. **Create Environment File**
   - Create a `.env.local` file in the root directory
   - Add the same content as Windows

### Linux

1. **Install MongoDB**
   ```bash
   # Ubuntu/Debian
   sudo apt-get install -y mongodb

   # Or use MongoDB's official repository
   wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -
   echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
   sudo apt-get update
   sudo apt-get install -y mongodb-org
   ```

2. **Start MongoDB**
   ```bash
   sudo systemctl start mongod
   sudo systemctl enable mongod
   ```

3. **Create Environment File**
   - Same as above

## Option 2: MongoDB Atlas (Cloud - Recommended for Production)

1. **Create MongoDB Atlas Account**
   - Visit: https://www.mongodb.com/cloud/atlas
   - Sign up for a free account

2. **Create a Cluster**
   - Click "Build a Database"
   - Choose the free tier (M0)
   - Select a cloud provider and region
   - Click "Create Cluster"

3. **Set Up Database Access**
   - Go to "Database Access" in the left sidebar
   - Click "Add New Database User"
   - Choose "Password" authentication
   - Create a username and password (save these!)
   - Set user privileges to "Atlas admin" or "Read and write to any database"

4. **Configure Network Access**
   - Go to "Network Access" in the left sidebar
   - Click "Add IP Address"
   - For development, click "Allow Access from Anywhere" (0.0.0.0/0)
   - For production, add only your server's IP address

5. **Get Connection String**
   - Go to "Database" in the left sidebar
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database user password
   - Replace `<dbname>` with `internship-management`

6. **Update Environment File**
   - Update `.env.local`:
     ```
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/internship-management
     JWT_SECRET=your-secret-key-change-in-production
     ```

## Seeding the Database

After setting up MongoDB, you can seed the database with initial data:

```bash
npm run seed
```

This will create:
- Default users (student, supervisor, company, admin)
- Sample internship positions

**Default Login Credentials:**
- Student: `student@gmail.com` / `student`
- Supervisor: `supervisor@gmail.com` / `supervisor`
- Company: `company@gmail.com` / `company`
- Admin: `admin@gmail.com` / `admin`

## Verifying Connection

1. Start your Next.js development server:
   ```bash
   npm run dev
   ```

2. Check the console - you should see:
   ```
   ✅ MongoDB connected
   ```

3. Try making an API request to verify everything works:
   ```bash
   # Login
   curl -X POST http://localhost:3000/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"student@gmail.com","password":"student","role":"student"}'
   ```

## Troubleshooting

### Connection Issues

1. **"MongoNetworkError"**
   - Check if MongoDB is running: `mongod --version`
   - Verify your connection string in `.env.local`
   - For Atlas, check Network Access settings

2. **"Authentication failed"**
   - Verify username and password in connection string
   - Check database user permissions in Atlas

3. **"Database not found"**
   - MongoDB will create the database automatically on first write
   - Run `npm run seed` to create initial data

### Port Already in Use

If port 27017 is already in use:
- Find and stop the conflicting process
- Or change MongoDB port in `mongod.conf`
- Update `MONGODB_URI` accordingly

## Production Considerations

1. **Use Environment Variables**
   - Never commit `.env.local` to version control
   - Use your hosting platform's environment variable settings
   - Use a strong, random `JWT_SECRET`

2. **Database Indexes**
   - Consider adding indexes for frequently queried fields
   - Example: email field in User model (already unique)

3. **Connection Pooling**
   - The current setup uses connection caching
   - For high-traffic apps, consider connection pooling

4. **Backup Strategy**
   - Set up regular backups for production databases
   - MongoDB Atlas provides automatic backups on paid plans

## Next Steps

- [ ] Set up MongoDB (local or Atlas)
- [ ] Create `.env.local` file with connection string
- [ ] Run `npm run seed` to populate initial data
- [ ] Test API endpoints
- [ ] Update frontend to use API endpoints
