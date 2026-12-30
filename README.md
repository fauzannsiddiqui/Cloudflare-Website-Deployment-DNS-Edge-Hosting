# Cloudflare Pages — Static Website Deployment & Automated CI/CD

## Live Website

**Website:** https://fauzannsiddiqui.pages.dev

## Project Overview

This project demonstrates the deployment of a static HTML, CSS, and JavaScript website using Cloudflare Pages with GitHub integration.

The GitHub repository is connected to Cloudflare Pages, allowing changes pushed to the repository to trigger automatic builds and deployments. This keeps the hosted website updated without requiring manual deployment for every change.

The project also uses Cloudflare's automatically provided HTTPS and global content delivery infrastructure.

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Push changes| B[GitHub Repository]
    B -->|Automatic deployment trigger| C[Cloudflare Pages]
    C --> D[Build and Deploy]
    D --> E[Live Website]
    E --> F[HTTPS]
    E --> G[Cloudflare CDN]
```

## Technologies Used

- HTML
- CSS
- JavaScript
- Git and GitHub
- Cloudflare Pages
- HTTPS

## Implementation

- Prepared a static website using HTML, CSS, and JavaScript.
- Created and maintained the website source in a GitHub repository.
- Connected the GitHub repository to Cloudflare Pages.
- Configured the website deployment through Cloudflare Pages.
- Used the free `pages.dev` subdomain.
- Enabled automatic deployments through GitHub integration.
- Verified that pushing repository changes updates the hosted website.
- Used the HTTPS connection automatically provided by Cloudflare Pages.

## Automated Deployment Workflow

The deployment process works as follows:

1. Make changes to the website source files.
2. Push the changes to the connected GitHub repository.
3. Cloudflare Pages detects the repository update.
4. Cloudflare automatically builds and deploys the updated website.
5. The updated website becomes available at the live URL.

This provides an automated CI/CD workflow through Cloudflare Pages Git integration.

## Hosting and HTTPS

The website is hosted on Cloudflare Pages and accessible through its free `pages.dev` subdomain.

HTTPS is automatically provided by Cloudflare Pages, so a manually configured SSL certificate was not required.

Cloudflare's built-in content delivery infrastructure is used to serve the website.

## DNS and Caching Scope

- Used the default Cloudflare Pages subdomain.
- No custom domain or manually configured DNS records were required.
- No custom caching rules were configured.
- The project uses the platform's built-in content delivery and caching capabilities.

## Testing and Verification

- Verified that the live website loads successfully.
- Confirmed HTTPS accessibility.
- Tested the GitHub-connected deployment workflow.
- Verified that pushing website changes triggers an updated deployment.
- Checked the deployed website after updates.

## Source Website & Attribution

The website template used in this project was obtained from the following open-source repository:

**Original Repository:** https://github.com/AnilSeervi/DevFolio

**Original Author:** Anil Seervi

The original website design and template development were not my contributions. I used the existing template as the website source and focused on its hosting and deployment infrastructure.

My contributions included:

- Connecting the website repository to Cloudflare Pages.
- Configuring GitHub integration for automatic deployments.
- Deploying the static website using Cloudflare Pages.
- Publishing the website through a free `pages.dev` subdomain.
- Verifying automatic deployments after GitHub updates.
- Verifying HTTPS accessibility.

The original project is licensed under the MIT License. The original license and copyright notice should be retained when redistributing its source code.

## Project Scope and Limitations

- Static website deployment only.
- No backend application or database infrastructure.
- No custom domain configuration.
- No manually configured DNS records or custom caching rules.
- Uses Cloudflare Pages Git integration rather than a separately configured GitHub Actions pipeline.

## Skills Demonstrated

Static Website Hosting, Cloudflare Pages, Git, GitHub Integration, Automated Deployment, CI/CD Fundamentals, HTTPS, CDN Fundamentals, Website Deployment.

**Project Type:** Personal Infrastructure and Deployment Project
