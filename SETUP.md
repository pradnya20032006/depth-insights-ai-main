# WaveTalk Setup Guide

## Quick Start

The application is now running with placeholder values. To get full functionality, follow these steps:

### 1. Set up Supabase (Required for Authentication)

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Once your project is created, go to **Settings** → **API**
3. Copy your **Project URL** and **anon public** key

### 2. Configure Environment Variables

#### Frontend (.env file in root directory):
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key_here
VITE_API_URL=http://localhost:5001/api
```

#### Backend (backend/.env file):
```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_ANON_KEY=your_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
JWT_SECRET=your_jwt_secret_key_here_make_it_long_and_secure
PORT=5001
NODE_ENV=development
FRONTEND_URL=http://localhost:8082
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### 3. Set up Database

1. In your Supabase dashboard, go to **SQL Editor**
2. Copy and paste the contents of `backend/database/schema.sql`
3. Click **Run** to create the database tables

### 4. Restart Servers

After updating the environment variables:

```bash
# Stop current servers (Ctrl+C in terminals)
# Then restart:

# Backend
cd backend
npm run dev

# Frontend (in new terminal)
npm run dev
```

## Current Status

✅ **Backend**: Running on http://localhost:5001
✅ **Frontend**: Running on http://localhost:8082
⚠️ **Authentication**: Using placeholder values (needs Supabase setup)

## Testing

- **Health Check**: http://localhost:5001/health
- **Frontend**: http://localhost:8082
- **API Documentation**: http://localhost:5001

## Troubleshooting

- If you see "Missing Supabase environment variables" warnings, that's normal until you configure them
- The app will work with placeholder values but authentication won't function
- Check the browser console for any errors
- Make sure both servers are running on the correct ports

## Next Steps

Once Supabase is configured:
1. Test user registration and login
2. Try the chat functionality
3. Explore the ARGO data features
4. Customize the UI and add more features

Happy coding! 🌊

