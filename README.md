# DILT-Consults-Ltd

Transforming Business through Intelligent Technology

See the full draft in [BUSINESS_PLAN.md](BUSINESS_PLAN.md).

The site uses a design adapted from the Boxup template by [HTML Codex](https://htmlcodex.com). The original template and its license are in [Boxup](Boxup/); its attribution must remain in the site footer.

The homepage uses locally hosted illustrations. The enquiry form stores submissions in `server/data/enquiries.json` by default; set `DATA_DIR` to a persistent, access-controlled directory in production. Set `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, and `NOTIFY_TO` (and optionally `SMTP_PORT`) to enable email notifications.

The assessment CTA requests a follow-up through the enquiry form; it is not a live scheduling integration. Client stories, testimonials, credentials, team profiles, legal policies, and a booking link should only be published after their details are supplied and verified.
