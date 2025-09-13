# WaveTalk - AI-Powered Oceanographic Data Analysis

WaveTalk is an intelligent platform that transforms complex ARGO oceanographic data into accessible insights through conversational AI. Explore marine science data, analyze ocean patterns, and discover climate insights through natural language interactions.

## 🌊 Features

- **AI-Powered Chat**: Natural language conversations about oceanographic data
- **ARGO Data Integration**: Access to global ARGO float network data
- **User Authentication**: Secure signup and signin with Supabase
- **Real-time Analysis**: Interactive ocean data exploration
- **Modern UI**: Beautiful, responsive interface with dark/light themes
- **Protected Routes**: Secure access to chat functionality

## 🚀 Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development
- **Tailwind CSS** for styling
- **shadcn/ui** for components
- **React Router** for navigation
- **Supabase** for authentication

### Backend
- **Node.js** with Express
- **TypeScript** for type safety
- **Supabase** for database and auth
- **PostgreSQL** for data storage
- **Rate limiting** and security middleware

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Supabase account

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd depth-insights-ai-main
```

### 2. Frontend Setup

```bash
# Install dependencies
npm install

# Copy environment variables
cp env.example .env

# Update .env with your Supabase credentials
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_URL=http://localhost:5000/api
```

### 3. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Copy environment variables
cp env.example .env

# Update .env with your Supabase credentials
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
JWT_SECRET=your_jwt_secret_key_here
```

### 4. Database Setup

1. Create a new Supabase project at [supabase.com](https://supabase.com)
2. Go to the SQL Editor in your Supabase dashboard
3. Run the SQL schema from `backend/database/schema.sql`

### 5. Run the Application

#### Start the Backend Server
```bash
cd backend
npm run dev
```

#### Start the Frontend (in a new terminal)
```bash
npm run dev
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:5001

## 📁 Project Structure

```
depth-insights-ai-main/
├── src/                    # Frontend source code
│   ├── components/         # React components
│   ├── pages/             # Page components
│   ├── contexts/          # React contexts (Auth)
│   ├── lib/               # Utilities and configs
│   └── hooks/             # Custom hooks
├── backend/               # Backend API
│   ├── src/
│   │   ├── routes/        # API routes
│   │   ├── middleware/    # Express middleware
│   │   ├── config/        # Configuration files
│   │   └── types/         # TypeScript types
│   └── database/          # Database schema
└── public/                # Static assets
```

## 🔐 Authentication

The application uses Supabase for authentication:

- **Sign Up**: Create new accounts with email verification
- **Sign In**: Secure login with email/password
- **Protected Routes**: Chat functionality requires authentication
- **Session Management**: Automatic token refresh

## 🌊 ARGO Data Integration

WaveTalk integrates with the ARGO global float network:

- **4,000+ Autonomous Floats**: Real-time ocean data collection
- **Multi-parameter Data**: Temperature, salinity, pressure profiles
- **Global Coverage**: Worldwide ocean monitoring
- **AI Analysis**: Intelligent data interpretation

## 🚀 Deployment

### Frontend (Vercel/Netlify)
1. Connect your repository
2. Set environment variables
3. Deploy

### Backend (Railway/Heroku)
1. Connect your repository
2. Set environment variables
3. Deploy

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the documentation in `/backend/README.md`

## 🔮 Future Enhancements

- Real ARGO API integration
- Advanced data visualization
- Machine learning models
- Mobile app development
- Collaborative features
