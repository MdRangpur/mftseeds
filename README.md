# MFT Seeds India Pvt Ltd

Static migration of the original Hostinger website.

## Stack
- Cloudflare Pages for static hosting
- Supabase for public product/gallery/team data and contact messages
- GitHub for source control

## Pages
Home, About, Products, Gallery, Contract Farming and Privacy.

## Security
Only the Supabase publishable key is used in browser code. Never put a Supabase service-role key in this repository.

The former PHP login, favorites and admin endpoints are not included in the static migration. They must be rebuilt with Supabase Auth and tested RLS policies before being exposed.

## Original media
The original media files remain in the Hostinger backup and are included in the separately prepared website archive. Copy the archive's root image files and uploads directory into the repository before the final public deployment.
