# Course Selling Website - Vercel Deployment Guide

## Prerequisites
1. Vercel account (free)
2. MongoDB Atlas account (free tier available)
3. Cloudinary account (free tier available)
4. GitHub account

## Step 1: Prepare Your Repository
1. Push your code to GitHub
2. Make sure all files are committed

## Step 2: Set Up Environment Variables in Vercel
1. Go to your Vercel dashboard
2. Create a new project from your GitHub repository
3. In the project settings, add these environment variables:

### Required Environment Variables:
```
PORT=3000
FRONTEND_URL=https://your-vercel-domain.vercel.app
MONGO_URI=mongodb+srv://your-username:your-password@your-cluster.mongodb.net/your-database?retryWrites=true&w=majority
cloud_name=your_cloudinary_cloud_name
api_key=your_cloudinary_api_key
api_secret=your_cloudinary_api_secret
JWT_USER_PASSWORD=your_jwt_user_secret
JWT_ADMIN_PASSWORD=your_jwt_admin_secret
NODE_ENV=production
```

## Step 3: Deploy to Vercel
1. Connect your GitHub repository to Vercel
2. Vercel will automatically detect the configuration
3. Deploy the project

## Step 4: Test Your Deployment
1. Check if the frontend loads correctly
2. Test API endpoints
3. Verify database connections
4. Test file uploads to Cloudinary

## Troubleshooting
- If you get CORS errors, check your FRONTEND_URL environment variable
- If database connection fails, verify your MONGO_URI
- If file uploads fail, check your Cloudinary credentials

## Local Development
```bash
# Install dependencies
npm run install:all

# Run both frontend and backend
npm run dev

# Run only backend
npm run dev:backend

# Run only frontend
npm run dev:frontend
```
