# Vercel Deployment Skill

## Configuration

### vercel.json for Next.js
```json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "installCommand": "npm install",
  "devCommand": "npm run dev",
  "outputDirectory": ".next"
}
```

### Branch to Preview URL Mapping
Vercel automatically creates preview deployments for every branch push.
- Format: `projectname-git-branchname.vercel.app`
- Example: `klyonlabs-site-git-feature-hero.vercel.app`
- Main branch deploys to production URL

### Environment Variables
Set environment variables per environment in the Vercel dashboard:
- **Development**: Used during `vercel dev`
- **Preview**: Used for all non-production deployments (branch pushes, PRs)
- **Production**: Used only for the production deployment (main branch)

To set variables:
1. Go to Project Settings → Environment Variables
2. Add variable name and value
3. Select which environments it applies to
4. Sensitive values (API keys) are encrypted at rest

### Custom Domain Setup
1. Go to Project Settings → Domains
2. Add `klyonlabs.com` as the production domain
3. Vercel will provide DNS instructions
4. If using Cloudflare, point CNAME to `cname.vercel-dns.com`

### CLI Commands
- `vercel env pull .env.local` — sync environment variables locally
- `vercel dev` — run development server with Vercel environment
- `vercel deploy` — manual preview deployment
- `vercel deploy --prod` — manual production deployment
- `vercel logs` — view deployment logs

### GitHub Integration
1. Go to vercel.com → Add New Project
2. Import repository from GitHub
3. Vercel auto-detects Next.js framework
4. Every push triggers a deployment automatically
5. PRs get comment with preview URL
