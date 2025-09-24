# GitHub Contribution Chart Name Generator

A simple web app that creates commits in your GitHub repository to display custom text in your contribution chart.

## 🎯 Project Overview

Minimalistic web application where users connect their GitHub account and enter a name/text they want displayed in their contribution chart. The app handles everything automatically.

## ✨ User Flow

1. **Connect GitHub** - OAuth authentication
2. **Enter Text** - Type the name you want displayed
3. **Generate** - App creates the pattern automatically
4. **Done** - Check your GitHub profile contribution chart

## 🏗️ Simple Architecture

### Frontend (Single Page)
- **GitHub OAuth Button** - Connect account
- **Text Input Field** - Enter desired text
- **Generate Button** - Start the process
- **Progress/Success Message** - Show completion

### Backend API
- **POST /auth/github** - Handle OAuth flow
- **POST /generate** - Create commit pattern
- **Core Engine** - Text-to-commits conversion

### Tech Stack
- **Frontend**: Vanilla HTML/CSS/JS (or React/Vue for simplicity)
- **Backend**: Node.js + Express
- **GitHub API**: Octokit for repository operations
- **Deployment**: Vercel/Netlify (frontend) + Railway/Heroku (backend)

## 🚀 Implementation Plan

### Phase 1: MVP Web App
- [ ] Basic HTML page with GitHub OAuth
- [ ] Text input form
- [ ] Backend API for GitHub integration
- [ ] Core text-to-commits algorithm

### Phase 2: Polish
- [ ] Clean UI/UX
- [ ] Error handling
- [ ] Preview functionality
- [ ] Deploy to production

## 📝 Simple User Journey

1. User visits website
2. Clicks "Connect GitHub"
3. Authorizes the app
4. Types desired text (e.g., "JOHN")
5. Clicks "Generate"
6. App creates commits in background
7. User sees success message
8. Checks GitHub profile - text appears in contribution chart

## 🔧 Technical Details

### How It Works
1. **OAuth**: User grants permission to access their GitHub account
2. **Repository**: App creates/uses a dedicated repo (e.g., "contribution-art")
3. **Pattern Generation**: Converts text to 7×5 pixel grid per character
4. **Commit Creation**: Makes commits on specific past dates to form the pattern
5. **Result**: Text appears in the GitHub contribution chart heatmap

### File Structure
```
github-name-generator/
├── frontend/
│   ├── index.html         # Single page app
│   ├── style.css          # Minimal styling
│   └── app.js            # Frontend logic
├── backend/
│   ├── server.js         # Express server
│   ├── github-auth.js    # OAuth handling
│   ├── pattern-generator.js # Text to commits
│   └── font-data.js      # Character templates
└── package.json
```

### Environment Variables
```
GITHUB_CLIENT_ID=your_oauth_app_id
GITHUB_CLIENT_SECRET=your_oauth_app_secret
GITHUB_REDIRECT_URI=your_callback_url
```

## 🚀 Quick Start

1. **Setup GitHub OAuth App**
   - Go to GitHub Settings → Developer Settings → OAuth Apps
   - Create new app with callback URL

2. **Deploy Backend**
   - Deploy to Railway/Heroku
   - Set environment variables

3. **Deploy Frontend**
   - Deploy to Vercel/Netlify
   - Update API endpoint

4. **Test**
   - Visit your app URL
   - Connect GitHub and try it out!

---

**Note**: Creates commits in a dedicated repository to avoid affecting your main projects.