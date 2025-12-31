# kindmatterfoundation

Starter static site for Kind Matter Foundation. Pages: index, about, programs, Vietnam, Syria, donate (Donorbox embed), team, contact (Netlify Forms), privacy, terms, blog placeholder.

## Deploy to Netlify
1. Create a Netlify site and connect this repository.
2. For a plain static site (no build), leave the build command blank and set the publish directory to `/`.
3. After first deploy, note the assigned Netlify subdomain (e.g. mysite-12345.netlify.app) and use it when creating DNS records.

## Cloudflare DNS (copy/paste after you have the Netlify subdomain)
- Add A records for the root (@): 75.2.60.5 and 99.83.190.102 (Proxy = DNS only)
- Add a CNAME for www pointing to the Netlify subdomain (Proxy = DNS only)

## Logo
The site references the logo at the public Google Drive link provided by the owner. Replace `/assets/logo.*` with checked-in files if you want the logo in the repo.

## Notes
- This is a quick starter using Tailwind CDN. For production and better performance, switch to a proper Tailwind build process.
