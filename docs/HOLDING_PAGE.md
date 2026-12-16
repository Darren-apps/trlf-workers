# Temporary holding page structure

This branch prepares a static, dependency-free announcement only. It is not the full law firm website.

- `public/index.html`: holding page with accessible telephone and email links.
- `public/css/styles.css`: responsive styling.
- `public/images/website-under-construction.png`: exact approved landscape announcement, reused from the original repository file.
- `public/robots.txt`: preview crawler block.

The four files already in the repository root are preserved. The root index is currently empty; this branch keeps it unchanged pending hosting configuration review. The source image at the root is retained as a backup.

## Preview and deployment

The intended static asset directory is `public/`. Verify the Cloudflare project type, build output directory, preview exposure and automatic deployment settings before connecting or merging. The preview HTML has noindex/nofollow and robots.txt blocks crawlers; these are not access controls and must be reviewed before public-domain deployment. The final site requires its own approved SEO, accessibility, security and deployment review.

No JavaScript, dependencies, secrets, analytics, form collection, backend, or DNS changes are included.

Rollback: leave main unchanged, or discard this setup branch if not accepted. No production release is authorized by this structure.
