This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Production deployment (match-infra)

The corporate website now runs on Kubernetes at `match-infra`, not Vercel.
The public hosts are `https://matchchemical.co` and `https://www.matchchemical.co`.

- Runtime: **Node.js 24 LTS**, **Next.js 16.5.0** (standalone Docker image).
- GitOps source of truth: [`sws-gitops/apps/matchchemical-web`](https://github.com/poom-ytthpch/sws-gitops/tree/main/apps/matchchemical-web).
- Argo CD: `matchchemical-web-in-cluster`; dedicated namespace `tenant-matchchemical-web`.
- Public NGINX ingress and cert-manager `letsencrypt-http01` issue/renew TLS for both domains.
- Cloudflare DDNS manages the A records to match-infra; preserve the other existing domains.
- **Deploy and rollback runbook:** [Corporate website migration](https://github.com/poom-ytthpch/sws-gitops/blob/main/docs/matchchemical-web-prd-migration-20261203.md).

For future releases, run `npm ci`, `npm run lint`, `npm run build`, and `npm audit --omit=dev`, publish a pinned `linux/amd64` image and update only the GitOps Deployment image digest. Do not modify SWS Backend, Client, or Devices.
