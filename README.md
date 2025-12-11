# Paul's Portfolio

A modern, responsive personal portfolio website featuring Home, About, Contact, and Photos pages.

## Features

- 🏠 **Home Page** - Welcome section with hero content and feature highlights
- 👤 **About Page** - Personal information and interests
- 📧 **Contact Page** - Contact information and message form
- 📸 **Photos Page** - Photo gallery showcase

## Technologies Used

- HTML5
- CSS3 (with modern features like Grid and Flexbox)
- Vanilla JavaScript
- Responsive Design

## Getting Started

### Viewing Locally

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

### Customizing

1. **Update Personal Information**: Edit the content in each HTML file
2. **Add Your Photos**: Replace the placeholder images in `photos.html` with your actual photos
3. **Update Contact Info**: Modify the contact information in `contact.html`
4. **Change Colors**: Update the CSS variables in `styles.css` (look for `:root` at the top)

## How to Push to GitHub

Follow these steps to publish your portfolio on GitHub:

### Step 1: Create a GitHub Account (if you don't have one)

1. Go to [github.com](https://github.com)
2. Sign up for a free account
3. Verify your email address

### Step 2: Create a New Repository

1. Click the **"+"** icon in the top right corner
2. Select **"New repository"**
3. Name your repository (e.g., `portfolio` or `paul-portfolio`)
4. Make it **Public** (required for GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license (we already have files)
6. Click **"Create repository"**

### Step 3: Initialize Git in Your Project

Open your terminal/command prompt in your project folder and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create your first commit
git commit -m "Initial commit: Portfolio website"
```

### Step 4: Connect to GitHub

```bash
# Add your GitHub repository as remote (replace YOUR_USERNAME and YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Rename your branch to main (if needed)
git branch -M main

# Push your code to GitHub
git push -u origin main
```

**Note**: You'll be prompted for your GitHub username and password (or personal access token).

### Step 5: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **"Settings"** (top menu)
3. Scroll down to **"Pages"** in the left sidebar
4. Under **"Source"**, select **"Deploy from a branch"**
5. Choose **"main"** branch and **"/ (root)"** folder
6. Click **"Save"**

### Step 6: Access Your Live Site

After a few minutes, your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME
```

For example: `https://johndoe.github.io/portfolio`

## Updating Your Portfolio

Whenever you make changes:

```bash
# Add your changes
git add .

# Commit with a message
git commit -m "Updated about page"

# Push to GitHub
git push
```

Your GitHub Pages site will automatically update (may take a few minutes).

## Custom Domain (Optional)

If you want to use your own domain (e.g., `paul.com`):

1. In your repository Settings → Pages
2. Enter your custom domain
3. Follow GitHub's instructions to configure DNS

## Tips

- **Keep it updated**: Regularly update your portfolio with new projects and photos
- **Test locally**: Always test your changes locally before pushing
- **Use meaningful commit messages**: Describe what you changed
- **Add a favicon**: Create a `favicon.ico` file for a custom browser icon

## Troubleshooting

**Problem**: GitHub Pages not showing my site
- **Solution**: Make sure your repository is set to Public, and you've selected the correct branch in Pages settings

**Problem**: Changes not appearing
- **Solution**: Wait a few minutes for GitHub Pages to rebuild, or clear your browser cache

**Problem**: Git push asking for password
- **Solution**: Use a Personal Access Token instead of your password. Go to GitHub Settings → Developer settings → Personal access tokens

## License

This project is open source and available for personal use.

---

Made with ❤️ by Paul

