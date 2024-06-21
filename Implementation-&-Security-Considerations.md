# Home Assistant

How does this work?
- Mini S12 Beelink Server uses Procmox as the hypervisor (Installation Documents)
- Home Assistant is run as a VM (Installation Documents)
- Home Assistant is exposed externally using Cloudflare (Installation Documents)

GUI / Dashboards
- iOS Applications for our phones (non-admin) 
- This helps with GPS tracking for some automations
- Hosted URL which we access via a Fire tablet internally
- Fire tablet runs on own account on the local network (non-admin)

# Security Considerations
- Enable Advanced Mode
- Admin account with local network only login
- Personal accounts for phone and GPS tracking
- MFA enabled for all accounts
- Backups to Google Drive
- Advanced SSH & Web Terminal 
- Modified DNS Server to point to 8.8.8.8

# Cloudflare
- To ensure that we are able to access the Home Assistant using a secure tunnel, I created a Cloudflare tunnel.
- I followed this [guide](https://www.youtube.com/watch?v=xXAwT9N-7Hw) when setting this up. 
