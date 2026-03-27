# StarCasualty CRM

Agency visit notes CRM for StarCasualty marketing professionals.

**Live:** https://starcrm.vercel.app

## Deploying to Vercel

```bash
# First time only — authenticate with Vercel
vercel login

# Deploy to production
vercel --yes --prod
```

The `--yes` flag auto-confirms project settings (no framework, output directory is `.`). On first deploy, Vercel creates a `.vercel/` directory to link the project.
