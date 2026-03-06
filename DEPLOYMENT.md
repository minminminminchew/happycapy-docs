# Deployment Guide

This guide covers how to deploy your HappyCapy documentation to various platforms.

## Quick Start

### Local Development

```bash
# Install Mintlify CLI
npm i -g mintlify

# Start dev server
mintlify dev
```

Open http://localhost:3000 to preview your docs.

## Deployment Options

### 1. Mintlify Cloud (Recommended)

**Easiest option** - Automatic deployments with zero configuration.

#### Steps:

1. **Sign Up**
   - Go to https://mintlify.com
   - Sign up with GitHub

2. **Connect Repository**
   - Create a new project
   - Select your GitHub repository
   - Choose the branch (usually `main`)
   - Set root directory (if docs are in subfolder)

3. **Deploy**
   - Mintlify automatically deploys on every push
   - Get a custom subdomain: `your-docs.mintlify.app`
   - Optional: Add custom domain

#### Features:
- Automatic deployments
- Built-in CDN
- SSL certificates
- Analytics dashboard
- Preview deployments for PRs
- Free tier available

### 2. Vercel

**Great for static sites** - Fast global CDN.

#### Steps:

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

Or connect via Vercel Dashboard:
1. Import project from GitHub
2. Framework: **Other**
3. Build command: `mintlify build`
4. Output directory: `_site`
5. Deploy

**vercel.json** (optional):
```json
{
  "buildCommand": "mintlify build",
  "outputDirectory": "_site"
}
```

### 3. Netlify

**Simple and reliable** - Good for static docs.

#### Steps:

1. Connect repository via Netlify dashboard
2. Configure build settings:
   - Build command: `mintlify build`
   - Publish directory: `_site`
3. Deploy

**netlify.toml**:
```toml
[build]
  command = "mintlify build"
  publish = "_site"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### 4. GitHub Pages

**Free hosting** - Directly from your GitHub repo.

#### Steps:

1. **Create GitHub Actions workflow** (`.github/workflows/deploy.yml`):

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install Mintlify
        run: npm i -g mintlify

      - name: Build
        run: mintlify build

      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./_site
```

2. **Enable GitHub Pages**:
   - Repository Settings → Pages
   - Source: Deploy from branch
   - Branch: `gh-pages`
   - Save

3. **Access**: `https://your-username.github.io/your-repo/`

### 5. AWS Amplify

**AWS ecosystem** - Good if already using AWS.

#### Steps:

1. Connect repository via Amplify Console
2. Build settings:
```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm install -g mintlify
    build:
      commands:
        - mintlify build
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
```
3. Deploy

### 6. Docker (Self-Hosted)

**Full control** - Host anywhere that supports Docker.

**Dockerfile**:
```dockerfile
FROM node:18-alpine

WORKDIR /docs

# Install Mintlify
RUN npm install -g mintlify

# Copy docs
COPY . .

# Build
RUN mintlify build

# Serve with simple HTTP server
RUN npm install -g http-server

EXPOSE 8080

CMD ["http-server", "_site", "-p", "8080"]
```

**Build and run**:
```bash
docker build -t happycapy-docs .
docker run -p 8080:8080 happycapy-docs
```

## Custom Domain

### Mintlify Cloud

1. Go to project settings
2. Add custom domain
3. Update DNS records:
   - Type: `CNAME`
   - Name: `docs` (or `@` for root)
   - Value: `cname.mintlify.com`

### Other Platforms

Follow the platform's custom domain instructions:
- **Vercel**: Project Settings → Domains
- **Netlify**: Site Settings → Domain Management
- **GitHub Pages**: Repository Settings → Pages → Custom domain

## Environment Variables

If your docs need environment variables:

### Mintlify Cloud
Add in project settings dashboard

### Vercel
```bash
vercel env add VARIABLE_NAME
```

### Netlify
Add in Site Settings → Build & Deploy → Environment

## Build Optimization

### Speed Up Builds

**Cache dependencies**:
```yaml
# GitHub Actions
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

**Use specific Node version**:
```bash
# .nvmrc file
18
```

### Reduce Bundle Size

- Optimize images before adding
- Use MDX for dynamic content sparingly
- Lazy load heavy components

## Continuous Deployment

### GitHub Actions (General Purpose)

```yaml
name: Deploy Docs

on:
  push:
    branches: [ main ]
    paths:
      - 'docs/**'
      - 'mint.json'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install and Build
        run: |
          npm i -g mintlify
          mintlify build

      - name: Deploy
        run: |
          # Your deployment command
          # Example: vercel --prod --token ${{ secrets.VERCEL_TOKEN }}
```

## Monitoring

### Analytics

**Mintlify Cloud**: Built-in analytics dashboard

**Google Analytics**:
Add to `mint.json`:
```json
{
  "analytics": {
    "ga4": {
      "measurementId": "G-XXXXXXXXXX"
    }
  }
}
```

### Uptime Monitoring

Use services like:
- UptimeRobot
- Pingdom
- StatusCake

## Troubleshooting

### Build Fails

**Check Node version**:
```bash
node --version  # Should be 16+
```

**Clear cache**:
```bash
rm -rf node_modules .mintlify
npm i -g mintlify
```

### Broken Links

**Test locally**:
```bash
mintlify dev
# Click through all navigation
```

**Automated checking**:
```bash
npm install -g broken-link-checker
blc http://localhost:3000 -ro
```

### Slow Builds

- Check for large images (compress them)
- Review custom components
- Reduce number of pages if extremely large

## Security

### Best Practices

- Keep dependencies updated
- Use environment variables for secrets
- Enable HTTPS (automatic with most platforms)
- Set proper CORS headers if needed
- Review access permissions

### Content Security

- Don't commit sensitive data
- Review PRs for security issues
- Use `.gitignore` for sensitive files

## Backup & Recovery

### Backup Strategy

1. **Version control**: GitHub is your primary backup
2. **Regular exports**: Download built site periodically
3. **Database**: If using dynamic features, backup any databases

### Recovery

If deployment fails:
1. Check deployment logs
2. Revert to last working commit
3. Rebuild from scratch if needed

## Support

- **Mintlify Docs**: https://mintlify.com/docs
- **Mintlify Discord**: Join their community
- **Platform Support**: Check your hosting platform's docs

## Checklist

Before deploying to production:

- [ ] Test all pages locally
- [ ] Check all links work
- [ ] Verify images load correctly
- [ ] Test on mobile devices
- [ ] Set up custom domain (if applicable)
- [ ] Configure analytics
- [ ] Set up monitoring
- [ ] Enable HTTPS
- [ ] Test search functionality
- [ ] Review SEO metadata

---

**Happy Documenting!** 📚
