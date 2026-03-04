# Basketball Referee Feedback System

An anonymous feedback system for basketball referees. Public users can submit feedback anonymously, while authorized administrators can view all feedback along with key identifiers (referee name, age group, and game date).

## Features

- **Anonymous Public Feedback**: Anyone can submit feedback without identification
- **Key Identifiers**: Feedback is linked to a specific referee name, age group, and game date
- **Multiple Rating Factors**: Rate referees on 5 key factors:
  - Consistency
  - Fairness
  - Communication
  - Positioning
  - Game Control
- **Admin Dashboard**: Authorized users can view all feedback and statistics
- **Serverless**: Deploys to Firebase or Netlify - no backend server required!

## Rating Scale

Each factor is rated from 1-5:
- 1 = Poor
- 2 = Fair
- 3 = Good
- 4 = Very Good
- 5 = Excellent

## Quick Deploy (Firebase or Netlify)

### Option 1: Netlify (Easiest - Free)

1. Create a free account at https://netlify.com
2. Drag and drop this project folder to Netlify
3. Your site is live instantly!

**Or from GitHub:**
1. Push code to GitHub
2. Connect GitHub to Netlify
3. Deploy automatically

### Option 2: Firebase Hosting (Free)

1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize: `firebase init hosting`
4. Select this project folder
5. Configure as single-page app: `Yes`
6. Deploy: `firebase deploy`

Your site will be live at `https://your-project.web.app`

## Firebase Setup Required

After deploying, you need to set up a free Firebase Firestore database:

1. Go to https://console.firebase.google.com
2. Create a new project
3. Enable Firestore Database:
   - Go to "Firestore Database" in the left menu
   - Click "Create Database"
   - Start in **Test Mode** (allows read/write for 30 days)
   - Choose a location near you
4. Get your configuration:
   - Go to Project Settings (gear icon)
   - Scroll to "Your apps" and click the web icon `</>`
   - Register app (give it a name)
   - Copy the `firebaseConfig` object
5. Enter this config in your deployed site:
   - Open your deployed site
   - Enter the config values (API Key, Project ID, etc.)
   - Click "Save Configuration"

## Local Development

### Prerequisites
- A modern web browser
- Text editor (VS Code recommended)

### Running Locally

Simply open `firebase.html` in your browser:
```bash
# Using Python
python -m http.server 8000
# Then open http://localhost:8000/firebase.html

# Or just open the file directly in browser
open firebase.html
```

### Firebase Local Emulator (Optional)

To test with local Firebase:
```bash
firebase init emulators
firebase emulators:start
```

## Admin Access

- **URL**: `admin.html` (or `/admin.html`)
- **Default Credentials**:
  - Username: `admin`
  - Password: `refereeadmin2024`

**Important**: Change the admin password in `admin.html` for production!

## Privacy Note

- Feedback is **anonymous to the public** - no personal information is collected from submitters
- **Authorized administrators** can view:
  - Referee's full name
  - Age group (U12, U14, U16, etc.)
  - Game date
  - All ratings and comments
- This design allows tracking feedback to specific games while maintaining transparency

## Project Structure

```
.
├── firebase.html      # Main feedback form (use this for deployment)
├── admin.html         # Admin dashboard & login
├── _redirects        # Netlify redirect rules
├── render.yaml       # Render.com config (alternative backend)
├── Procfile          # Heroku config (alternative backend)
├── requirements.txt  # Python dependencies (for Flask version)
├── templates/        # Flask templates (alternative backend)
├── app.py           # Flask backend (alternative)
└── README.md        # This file
```

## Alternative: Flask Backend (Requires Server)

If you prefer a traditional backend instead of Firebase:

1. Use the `app.py` and `templates/` folder
2. Deploy to Render.com, Railway, or Heroku
3. See the Flask section in deployment docs

## License

MIT License
