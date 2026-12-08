# Clinch Platform Configuration Form

A standalone landing-page form styled to the Clinch brand (clinchsa.co.za). It copies the questions from the monday.com "Clinch Platform Configuration Form" and posts each submission as JSON to a Pabbly Connect webhook.

## Files
- `index.html`: the whole page (HTML, CSS and JS), no build step
- `assets/`: Clinch logo and favicons

## Hosting
Upload the folder to any static host (cPanel, Netlify, Vercel, GitHub Pages, S3 and so on) and open `index.html`.
The webhook URL is the `WEBHOOK_URL` constant near the top of the `<script>` block.

## Payload sent to Pabbly (`POST`, `application/json`)
| Key | Notes |
|---|---|
| `reference` | Unique ref shown to the user, e.g. `CLN-261208-A54D52CF` |
| `form_name`, `submitted_at` | ISO 8601 UTC timestamp |
| `company_name`, `contact_name`, `contact_email`, `website` | Email is lower-cased; `https://` is added to the website if missing |
| `sales_display_name`, `sales_phone`, `sales_phone_as_entered` | Phone in E.164 format, e.g. `+27215550123` |
| `support_display_name`, `support_phone`, `support_phone_as_entered` | Must be different from the sales number |
| `whatsapp_numbers_in_use` | Quick pick: Sales number only / Support number only / Both numbers / Neither number |
| `whatsapp_usage_details`, `whatsapp_usage` | Free text, and the quick pick joined with the free text |
| `logo_file_name`, `logo_mime_type`, `logo_width`, `logo_height`, `logo_size_bytes` | Logo metadata |
| `logo_base64` | Logo file as base64 (no `data:` prefix). Raster images over 1024 px are scaled down first |
| `consent`, `page_url`, `referrer`, `utm_source`, `utm_medium`, `utm_campaign`, `user_agent` | Tracking fields |

In Pabbly you can turn `logo_base64` back into a file (for example with the Pabbly File Upload or Code step) and attach it to the monday item.
