# GitHub Repository Setup Instructions

This project is configured to be deployed as a separate GitHub Pages site with the custom domain `2025bakingday.mitchleonard.com`.

## Step 1: Create a New GitHub Repository

1. Go to [GitHub](https://github.com/new) and create a new repository
2. Name it something like `2025-Christmas-Baking-Day` or `Project-Christmas-Baking-Day`
3. **Do NOT** initialize with README, .gitignore, or license (this project already has these)
4. Click "Create repository"

## Step 2: Disconnect from Old Repository and Connect to New One

Run these commands in the project directory:

```bash
cd /Users/mitchellleonard/Documents/GitHub/Project-Christmas-Baking-Day

# Remove the old remote
git remote remove origin

# Add your new repository as the remote (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Verify the remote
git remote -v
```

## Step 3: Stage and Commit All Changes

```bash
# Stage all changes (including domain updates and deleted images)
git add .

# Commit the changes
git commit -m "Configure for separate deployment with 2025bakingday.mitchleonard.com subdomain

- Update CNAME to 2025bakingday.mitchleonard.com
- Update all Open Graph and Twitter meta tags to new domain
- Remove images 4 and 5 from gallery"
```

## Step 4: Push to New Repository

```bash
# Push to the new repository
git push -u origin main
```

If you get an error about the branch name, try:
```bash
git push -u origin main:main
```

## Step 5: Enable GitHub Pages

1. Go to your new repository on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**

## Step 6: Configure Custom Domain

1. In the same **Pages** settings page, under **Custom domain**
2. Enter: `2025bakingday.mitchleonard.com`
3. Click **Save**
4. GitHub will automatically create/update the CNAME file (which we already have configured)

## Step 7: Configure DNS

Add a CNAME record in your DNS provider:

- **Type**: CNAME
- **Name**: `2025bakingday` (or `2025bakingday.mitchleonard.com` depending on your DNS provider)
- **Value**: `YOUR_USERNAME.github.io` (replace with your GitHub username)

**Note**: DNS propagation can take up to 24-48 hours, but usually happens within a few minutes to an hour.

## Step 8: Verify SSL Certificate

GitHub will automatically provision an SSL certificate for your custom domain. This usually happens within a few minutes after DNS is configured. You can check the status in the **Pages** settings.

## Verification

Once everything is set up:
- Visit `https://2025bakingday.mitchleonard.com` to see your site
- Check that the Open Graph preview works when sharing the link
- Verify all images load correctly

## Troubleshooting

- **DNS not working?** Wait a bit longer, or check your DNS provider's documentation
- **SSL certificate pending?** This is normal and usually resolves within 10-15 minutes
- **404 error?** Make sure GitHub Pages is enabled and the branch is set to `main`
- **Old domain still showing?** Clear your browser cache or try an incognito window

