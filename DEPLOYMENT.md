# Deploying Astro to Render + Vercel

This guide shows how to deploy Astro so people can test it from their phones.

## Part 1: Deploy Backend to Render

### 1. Push code to GitHub

First, create a GitHub repo for your project:

```powershell
cd c:\Users\famil\OneDrive\Desktop\Astra
git init
git add .
git commit -m "Initial Astro commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/astro.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Create a Render account

- Go to [render.com](https://render.com)
- Sign up with GitHub (easier)
- Click "New" → "Web Service"
- Select your GitHub repo
- Settings:
  - **Name**: `astro-backend`
  - **Root Directory**: `backend`
  - **Build Command**: `pip install -r requirements.txt`
  - **Start Command**: `gunicorn main:app`
  - **Environment Variables**: Add `OPENAI_API_KEY` with your key
- Click "Create Web Service"

Render will build and deploy automatically. You'll get a URL like:
```
https://astro-backend.onrender.com
```

### 3. Test the backend

Open your browser and go to:
```
https://astro-backend.onrender.com/ask
```

You should get a 405 error (expected, it's a POST endpoint). Good sign!

## Part 2: Update Frontend

### Ollama (optional local LLM)

If you prefer running a local LLM instead of OpenAI, install Ollama on your machine and pull `llama3`:

1. Install Ollama: follow instructions at https://ollama.com

2. Pull the `llama3` model (if available) or follow Ollama docs:

```powershell
ollama pull llama3
```

3. When `ollama` is available on the PATH, the Astro backend will automatically use it if `OPENAI_API_KEY` is not set. You can also set `OLLAMA_MODEL` environment variable to a different model name.

Note: Ollama is only required for local offline LLM usage. When deploying to cloud (Render) it's simpler to use `OPENAI_API_KEY`.


### 1. Add Render backend URL to frontend

Edit [frontend/app.js](frontend/app.js) and change:

```javascript
// OLD:
fetch('http://localhost:5000/ask', {

// NEW (replace with your Render URL):
fetch('https://astro-backend.onrender.com/ask', {
```

### 2. Commit changes

```powershell
git add frontend/app.js
git commit -m "Update backend URL for deployment"
git push
```

## Part 3: Deploy Frontend to Vercel

### 1. Create a Vercel account

- Go to [vercel.com](https://vercel.com)
- Sign up with GitHub
- Click "New Project"
- Select your GitHub repo
- Settings:
  - **Framework Preset**: Other
  - **Root Directory**: `frontend` (important!)
  - **Build Command**: (leave empty)
  - **Output Directory**: `frontend`
- Click "Deploy"

Vercel will deploy automatically. You'll get a URL like:
```
https://astro-app.vercel.app
```

### 2. Test on phone

Open the link on your phone:
```
https://astro-app.vercel.app
```

- Try typing commands in the command box
* Test the command box or ensure the backend URL is reachable
- Try voice recognition (may work on Android, less on iOS)

### 3. Install as PWA (app-like)

- **iPhone**: Tap Share → Add to Home Screen
- **Android**: Menu (3 dots) → Install app

## Troubleshooting

**Backend returns 500 error:**
- Check your `OPENAIN_API_KEY` is set in Render environment variables
- Check the Render logs: click your service → Logs tab

**Frontend says "Cannot reach backend":**
- Make sure you updated the URL in `app.js` correctly
- Check the backend URL is accessible from your phone's browser

**Voice not working on phone:**
- Chrome on Android: usually works
- Safari on iPhone: limited support
- Use the command box instead

**CORS errors:**
- The backend already has CORS enabled (`flask-cors`)
- If you see CORS errors, the backend URL may be wrong

## Next steps

- Share the Vercel URL with people to test
- Monitor API usage on OpenAI console
- Set up billing alerts to avoid surprise charges

## Costs

- **Render free tier**: 750 hours/month (includes cold starts)
- **Vercel free tier**: 100GB bandwidth/month
- **OpenAI**: $0.50–$5/month depending on usage (set spending limits in dashboard)

Both are free unless you exceed limits.
