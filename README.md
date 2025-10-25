# Amazing Calculator App

A beautiful, modern calculator application built with HTML, CSS, and JavaScript.

## Features

- ✅ All basic mathematical operations (addition, subtraction, multiplication, division)
- ✅ Beautiful gradient UI with smooth animations
- ✅ Responsive design that works on all devices
- ✅ Keyboard support for quick calculations
- ✅ Number formatting with commas for better readability
- ✅ Error handling (prevents division by zero)
- ✅ Delete and Clear All functionality

## How to Use

1. Open `index.html` in your web browser
2. Click buttons or use your keyboard to perform calculations
3. Use AC (All Clear) to reset the calculator
4. Use DEL to delete the last entered digit

## Keyboard Shortcuts

- **Numbers**: 0-9
- **Decimal**: . (period)
- **Add**: + (plus)
- **Subtract**: - (minus)
- **Multiply**: * (asterisk)
- **Divide**: / (forward slash)
- **Equals**: Enter or =
- **Clear**: Escape
- **Delete**: Backspace

## File Structure

- `index.html` - HTML structure
- `style.css` - Styling and animations
- `script.js` - Calculator functionality
- `server.js` - Express server for deployment
- `package.json` - Dependencies and scripts
- `render.yaml` - Render deployment configuration

## Deploy to Render

### Prerequisites
- A GitHub account
- A Render account (sign up at [render.com](https://render.com))

### Step-by-Step Deployment Instructions

#### Step 1: Push Your Code to GitHub

1. **Initialize Git Repository** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Calculator app"
   ```

2. **Create a New Repository on GitHub**:
   - Go to [github.com](https://github.com)
   - Click the "+" icon → "New repository"
   - Name it `amazing-calculator` (or any name you prefer)
   - Don't initialize with README, .gitignore, or license
   - Click "Create repository"

3. **Push Your Code**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/amazing-calculator.git
   git branch -M main
   git push -u origin main
   ```
   (Replace `YOUR_USERNAME` with your GitHub username)

#### Step 2: Deploy on Render

1. **Sign in to Render**:
   - Go to [render.com](https://render.com)
   - Sign in with your GitHub account

2. **Create a New Web Service**:
   - Click "New +" → "Web Service"
   - Click "Connect GitHub" if not already connected
   - Select your repository (`amazing-calculator`)

3. **Configure the Service**:
   - **Name**: `amazing-calculator` (or any name)
   - **Region**: Choose closest to you
   - **Branch**: `main`
   - **Root Directory**: Leave empty
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Select "Free"

4. **Deploy**:
   - Click "Create Web Service"
   - Render will automatically build and deploy your app
   - Wait for deployment to complete (usually 2-3 minutes)

5. **Access Your App**:
   - Once deployed, you'll get a URL like: `https://amazing-calculator.onrender.com`
   - Your calculator is now live! 🎉

#### Alternative: Using render.yaml (Simpler Method)

If you already have `render.yaml` in your repo:

1. Go to Render Dashboard
2. Click "New +" → "Blueprint"
3. Connect your GitHub repository
4. Render will automatically detect `render.yaml` and configure everything
5. Click "Apply"

### Updating Your Deployment

Any time you push changes to your GitHub repository:

```bash
git add .
git commit -m "Update calculator"
git push
```

Render will automatically rebuild and redeploy your app!

### Troubleshooting

- **Build fails**: Check that `package.json` is committed
- **404 errors**: Ensure `server.js` is properly serving static files
- **App won't start**: Check Render logs in the dashboard

Enjoy your amazing calculator! 🎉

