# pass.davidorban.com — The Anatomy of a Pass

Landing page and canonical download for **The Anatomy of a Pass**, an eight-page series on
close to a hundred investor rejection letters and what came back from the founders.

- **Live:** https://pass.davidorban.com
- **PDF:** https://pass.davidorban.com/The-Anatomy-of-a-Pass.pdf
- **Essay (canonical):** https://davidorban.com/2026/08/the-anatomy-of-a-pass/

## Why this repo exists

The PDF needs a durable, speakable URL. The WordPress media path
(`/wp-content/uploads/2026/08/…`) is month-stamped and breaks whenever the file is re-uploaded,
and this document has already gone through several revisions. This URL stays constant while the
file behind it changes, so every link ever shared keeps resolving to the current version.

## Rules

- **This page never carries the essay text.** davidorban.com is canonical; `index.html` declares
  `<link rel="canonical">` pointing at the blog post. Duplicating the prose here would split search
  ranking between the two.
- **To publish a corrected PDF:** replace `The-Anatomy-of-a-Pass.pdf`, commit, push. The URL does
  not change and nobody's link breaks.
- **DNS is a DNS-only CNAME** to `davidorban.github.io` in Cloudflare. Never proxy it (orange
  cloud), or GitHub's Let's Encrypt certificate issuance and HTTPS enforcement break. All five
  sibling subdomains follow the same rule.
- Source of the pages themselves: `~/Desktop/rejection-email-jpg/` (Pillow pipeline, re-runnable).

## De-identification

Founders are quoted anonymously by default and named only with written permission. The consent
key is held in the Dex vault at `06-Resources/Writing/Anatomy-of-a-Pass/permissions-roster.md`
and is never published. Audit: `consent-audit-2026-08-06.md`.
