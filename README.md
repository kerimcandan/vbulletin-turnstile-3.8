# Cloudflare Turnstile for vBulletin 3.8

Adds Cloudflare **Turnstile** as a Human Verification method for **vBulletin 3.8.x**.

**Doküman & Blog yazısı:**  
https://kerimcandan.com/cloudflare-turnstile-vbulletin-3-8-x-integration/

## Installation
1. **Backup** your forum.
2. Upload the contents of `upload/` to your vBulletin root (will place `includes/class_humanverify_turnstile.php`).
3. In **AdminCP → Products & Plugins → Manage Products → Add/Import Product**, import `product/product-turnstile_vb3.xml`.
4. Go to **Settings → Human Verification Options** and select **Cloudflare Turnstile**.
5. Go to **Settings → Turnstile Settings** and enter your **Site Key** and **Secret Key** from Cloudflare.
6. Test on registration, lost password, contact-us, etc.

## Server file layout
- Repo → `upload/includes/class_humanverify_turnstile.php`  
  Server → `/var/www/clients/client2/web3/web/forum/includes/class_humanverify_turnstile.php`

- Repo → `product/product-turnstile_vb3.xml`  
  Server (optional local copy) → `/var/www/clients/client2/web3/web/forum/includes/xml/product-turnstile_vb3.xml`

## Notes
- Verification endpoint: `https://challenges.cloudflare.com/turnstile/v0/siteverify`
- Expected POST field: `cf-turnstile-response`
- Works with vB 3.8.x human verification flow.
- No keys are stored in the repo.

## License
MIT (see LICENSE)
