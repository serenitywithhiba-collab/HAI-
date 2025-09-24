Lab Hibalogique — HAI Frontend (Postgres + Prisma)
--------------------------------------------------
This Next.js app includes:
- PDF generation with QR verification uploaded to S3
- Postgres metadata store via Prisma
- OTP-based clinician signature which uploads signed PDF to S3
- Signed GET URLs for downloading images and reports

ENV vars (set in Vercel):
- DATABASE_URL (Postgres connection string)
- S3_BUCKET, AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY
- NEXT_PUBLIC_APP_URL
- SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SIGNATURE_FROM
- OPTIONAL: NEXT_PUBLIC_S3_DOMAIN (for direct GETs)

Deployment notes:
1. npm install
2. npx prisma generate
3. npx prisma migrate deploy (or use prisma db push for dev)
4. npm run build
