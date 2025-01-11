# Setup Guide

## Prerequisites
- Node.js (v14 or higher)
- npm
- Git
- Supabase account
- GitHub account (for deployment)

## Local Development Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/vinceiswara/imagejoke.git
   cd imagejoke
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment files:
   - Create `.env.development` for local development
   - Create `.env` for production
   Both files should contain:
   ```
   REACT_APP_SUPABASE_URL=your_supabase_url
   REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
   REACT_APP_BASE_URL=your_url
   ```

4. Start development server:
   ```bash
   npm start
   ```

## Deployment
1. Update version:
   ```bash
   npm version patch
   ```

2. Deploy to GitHub Pages:
   ```bash
   npm run deploy
   ```

## Environment Configuration
- Development URL: http://localhost:3000
- Production URL: https://vinceiswara.github.io/imagejoke/