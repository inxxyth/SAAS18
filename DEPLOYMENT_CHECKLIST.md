# Neuronote Deployment Checklist

## Pre-Deployment Setup

### 1. Environment Setup
- [ ] Copy `.env.example` to `.env.local`
- [ ] Fill in all required environment variables
- [ ] Test locally with `npm run dev`

### 2. Supabase Configuration
- [ ] Create new Supabase project
- [ ] Run `scripts/00-complete-setup.sql` in SQL Editor
- [ ] Verify all tables are created
- [ ] Test authentication (signup/login)
- [ ] Configure email templates (optional)
- [ ] Set up Google OAuth (optional)

### 3. OpenRouter API Setup
- [ ] Create OpenRouter account
- [ ] Get API key
- [ ] Add credits to account
- [ ] Test AI features locally

### 4. Gumroad Setup (Optional)
- [ ] Create Gumroad account
- [ ] Set up Plus and Pro products
- [ ] Get API key
- [ ] Update product IDs in code
- [ ] Test payment flow

## Deployment Steps

### 1. Code Preparation
- [ ] Run `npm run build` locally
- [ ] Fix any build errors
- [ ] Run `npm run lint`
- [ ] Test all features locally

### 2. Vercel Deployment
- [ ] Push code to GitHub
- [ ] Connect repository to Vercel
- [ ] Add all environment variables
- [ ] Deploy and test

### 3. Post-Deployment Testing
- [ ] Test user registration
- [ ] Test login/logout
- [ ] Test file uploads
- [ ] Test AI features (flashcards, chat, etc.)
- [ ] Test subscription flow
- [ ] Test all dashboard pages
- [ ] Test mobile responsiveness

## Production Configuration

### Environment Variables (Vercel)
\`\`\`
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
OPENROUTER_API_KEY=sk-or-v1-your-api-key
GUMROAD_API_KEY=your-gumroad-api-key
NEXTAUTH_SECRET=your-production-secret
NEXTAUTH_URL=https://your-domain.vercel.app
\`\`\`

### Supabase Production Settings
- [ ] Update site URL in Authentication settings
- [ ] Configure custom SMTP (optional)
- [ ] Set up proper CORS settings
- [ ] Review RLS policies
- [ ] Set up database backups

### Security Checklist
- [ ] All API keys are secure
- [ ] RLS is enabled on all tables
- [ ] File upload limits are set
- [ ] Rate limiting is configured
- [ ] HTTPS is enforced

## Monitoring & Maintenance

### Analytics Setup
- [ ] Set up Vercel Analytics
- [ ] Monitor API usage
- [ ] Track user engagement
- [ ] Monitor error rates

### Regular Maintenance
- [ ] Monitor Supabase usage
- [ ] Check OpenRouter credits
- [ ] Review user feedback
- [ ] Update dependencies regularly
- [ ] Backup database regularly

## Troubleshooting

### Common Issues
1. **Build Failures**
   - Check TypeScript errors
   - Verify all imports
   - Check environment variables

2. **Database Issues**
   - Verify RLS policies
   - Check table permissions
   - Test queries in Supabase

3. **AI Features Not Working**
   - Check OpenRouter API key
   - Verify API credits
   - Test API endpoints

4. **Authentication Issues**
   - Check Supabase auth settings
   - Verify redirect URLs
   - Test OAuth providers

### Support Resources
- Supabase Documentation
- Next.js Documentation
- Vercel Documentation
- OpenRouter API Documentation

## Success Criteria
- [ ] Users can register and login
- [ ] All AI features work correctly
- [ ] File uploads work properly
- [ ] Subscription system functions
- [ ] Mobile app is responsive
- [ ] Performance is acceptable
- [ ] No critical errors in logs

## Go-Live
- [ ] Final testing complete
- [ ] All team members notified
- [ ] Documentation updated
- [ ] Support channels ready
- [ ] Monitoring in place

🎉 **Deployment Complete!**
