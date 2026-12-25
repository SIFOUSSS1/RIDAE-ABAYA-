# RIDAE ABAYA — Render deployment

This project is a Node.js web service (not a static site).

## Deploy
1. Push this folder to a GitHub repository.
2. In Render, choose **New + → Blueprint** and connect the repository.
3. Render reads `render.yaml`. The Blueprint uses the Frankfurt region and a Starter web service with a 1 GB persistent disk.
4. Set the prompted `ADMIN_PASSWORD` secret in Render. Use a unique password of at least 10 characters.
5. Deploy. The store opens at the Render URL; the admin page is at `/admin`.

## Persistence
`DATA_DIR` and `UPLOAD_DIR` point to `/var/data`, which is the attached persistent disk.
On the first boot, existing bundled `data/admin-data.json` and `uploads/` files are copied to that disk if it is empty. Later deploys keep the disk data.

## Secrets
The supplied `.env` file was intentionally excluded. Configure secrets in Render → service → Environment.
Optional Meta variables (`META_PIXEL_ID`, `META_CAPI_ACCESS_TOKEN`) can be added there if needed.

## Important
- Persistent disks require a paid Render service. Do not switch this Blueprint to the free plan if you need orders, admin changes, or uploaded images to survive restarts/deploys.
- Back up store data regularly using the admin backup feature.
