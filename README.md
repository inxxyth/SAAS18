# Neuronote - AI-Powered Study Platform

A modern, AI-powered study platform that helps students learn more effectively with flashcards, study plans, quizzes, and an AI assistant.

## 🚀 Features

- **StudyKit Manager**: Upload PDFs, paste text, or add YouTube links
- **AI Flashcard Generator**: Automatically create flashcards from your content
- **Smart Study Planner**: AI-generated study schedules tailored to your exams
- **Interactive Quizzes**: Test your knowledge with AI-generated questions
- **AI Study Assistant**: Get instant help with your studies
- **Subscription Management**: Free, Plus, and Pro tiers with usage limits

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Supabase
- **Database**: PostgreSQL (Supabase)
- **Authentication**: Supabase Auth
- **AI**: OpenRouter API (Claude, GPT models)
- **Payments**: Gumroad
- **Deployment**: Vercel

## 📋 Prerequisites

- Node.js 18+ and npm
- Supabase account
- OpenRouter API account
- Gumroad account (for payments)

## 🔧 Setup Instructions

### 1. Clone the Repository

\`\`\`bash
git clone <your-repo-url>
cd neuronote
npm install
\`\`\`

### 2. Environment Variables

Copy `.env.example` to `.env.local` and fill in your values:

\`\`\`bash
cp .env.example .env.local
\`\`\`

Required environment variables:

\`\`\`env
# Supabase (Required)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# OpenRouter AI (Required for AI features)
OPENROUTER_API_KEY=sk-or-v1-your-api-key

# Gumroad (Optional - for payments)
GUMROAD_API_KEY=your-gumroad-api-key

# Next.js
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
\`\`\`

### 3. Supabase Setup

1. Create a new Supabase project
2. Go to SQL Editor in your Supabase dashboard
3. Run the complete setup script: `scripts/00-complete-setup.sql`
4. Enable Google OAuth in Authentication > Providers (optional)
5. Configure email templates in Authentication > Email Templates

### 4. OpenRouter Setup

1. Sign up at [OpenRouter.ai](https://openrouter.ai/)
2. Get your API key from the dashboard
3. Add credits to your account for AI features

### 5. Gumroad Setup (Optional)

1. Create products in Gumroad for Plus and Pro plans
2. Get your API key from Gumroad settings
3. Update product IDs in `lib/gumroad.ts`

### 6. Run Development Server

\`\`\`bash
npm run dev
\`\`\`

Visit `http://localhost:3000` to see the application.

## 🚀 Deployment

### Deploy to Vercel

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Environment Variables for Production

Set these in your Vercel dashboard:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `OPENROUTER_API_KEY`
- `GUMROAD_API_KEY`
- `NEXTAUTH_SECRET`

## 📁 Project Structure

\`\`\`
neuronote/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   ├── dashboard/         # Dashboard pages
│   └── globals.css        # Global styles
├── components/            # React components
│   ├── dashboard/         # Dashboard-specific components
│   ├── ui/               # UI components
│   └── providers.tsx      # Context providers
├── lib/                   # Utility libraries
│   ├── supabase.ts       # Supabase client
│   ├── openrouter.ts     # AI API client
│   └── gumroad.ts        # Payment integration
├── scripts/               # Database scripts
└── public/               # Static assets
\`\`\`

## 🔒 Security Features

- Row Level Security (RLS) enabled on all tables
- User data isolation
- Secure file uploads
- API rate limiting
- Input validation and sanitization

## 📊 Usage Limits

### Free Plan
- 10 flashcards per week
- 3 quizzes per week
- 1 study plan per month
- Basic AI chat

### Plus Plan ($9.99/month)
- 25 flashcards per week
- 7 quizzes per week
- 3 study plans per month
- 2 mock exams per month

### Pro Plan ($19.99/month)
- Unlimited everything
- Priority support
- Advanced features

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check Supabase URL and keys
   - Ensure RLS policies are set up correctly

2. **AI Features Not Working**
   - Verify OpenRouter API key
   - Check API credits/usage

3. **File Upload Issues**
   - Check Supabase storage bucket configuration
   - Verify file size limits (10MB max)

4. **Authentication Problems**
   - Check Supabase auth configuration
   - Verify redirect URLs

### Getting Help

- Check the console for error messages
- Review Supabase logs
- Test API endpoints individually
- Use the test login page at `/test-login`

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support, email support@neuronote.app or create an issue in the repository.
\`\`\`

Create a package.json with all required dependencies:
