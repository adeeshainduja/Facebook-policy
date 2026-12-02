# Mali Creation — Marketing Agent policy website

Standalone static website. Last reviewed: 2 December 2026. No build, dependencies, JavaScript, forms, cookies or analytics code. Uses Mali Creation's plum #7A1F5D, gold #F4C95D and a text wordmark; no invented graphic logo.

## Files
- index.html — app overview and policy links
- privacy-policy.html — data, permissions, AI, storage, retention and security
- data-deletion.html — manual request and Facebook revocation instructions
- terms-of-service.html — authorization and usage terms
- style.css — responsive shared styling
- README.md — deployment and evidence notes

Open index.html in a browser for a local preview. All site links/styles are relative so a GitHub project-site path works.

## Deploy free with GitHub Pages
1. Create a NEW public GitHub repository named mali-creation-policy in your account. GitHub Free supports Pages for public repositories.
2. Upload only these six files to its root and commit to main. Do not upload the Facebook MCP folder. Review the public files before committing.
3. Open repository Settings → Pages. Under Build and deployment choose Deploy from a branch, then main and /(root), and Save.
4. Wait for the Pages deployment to finish; use Visit site in Settings → Pages to obtain the actual base URL. Enable Enforce HTTPS when available.
5. Open all policy pages without signing in, including on a phone. Check contact links and ensure HTTPS is working.
6. In the Meta app dashboard, use the actual published privacy URL for Privacy Policy URL, terms URL for Terms of Service URL, and the data-deletion URL wherever Meta offers a user-data deletion instructions URL. This page is NOT a deletion callback endpoint. If your app configuration requires a callback, this static site cannot implement it; do not claim it does.
7. Use the homepage as the website URL where applicable. Review any separate Meta review requirements; these pages do not guarantee approval.

Expected URL pattern (USERNAME is a placeholder, not a deployed address):
- https://USERNAME.github.io/mali-creation-policy/
- https://USERNAME.github.io/mali-creation-policy/privacy-policy.html
- https://USERNAME.github.io/mali-creation-policy/data-deletion.html
- https://USERNAME.github.io/mali-creation-policy/terms-of-service.html

No GitHub repository has been created and no site has been deployed by this task.

Official deployment guide:
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Evidence and owner responsibilities
Policy statements were checked against the existing MCP configuration, Graph API client, campaign database schema, service, server tools, local content/design generators and marketing guidelines. No backend source, database, logs or credentials are included in this website.

Observed implementation:
- Local environment credentials; Graph API v27.0; Page identity, token metadata, posts and publication/scheduling.
- SQLite campaign and activity history, local images and optional JSON reports; MCP responses can enter assistant history.
- No implemented retention purge, user login, application encryption at rest, deletion endpoint or automated deletion callback.
- Local template generators are distinct from the surrounding Codex/ChatGPT/native AI workflow.
- Current token scopes were observed in the read-only audit; scopes are not evidence that every permitted API feature is used.
- Immediate publishing uses duplicate/concurrency and Asia/Colombo daily safeguards; scheduling coverage is not overstated.

The owner must actually monitor the published contact channels and manually handle verified requests. No fixed response/deletion deadline, automatic third-party erasure, zero AI retention, no-training guarantee or security certification is promised. Review provider account settings and operating practices when they change, then update the policy date and text. This website cannot enforce deletion or retention practices in the backend.

## Public content boundary
Never upload .env files, access tokens, secrets, campaign databases, private logs, assistant transcripts or backend source. The six named files are the entire deployment allowlist. Do not copy the parent project tree or use a recursive upload from it.
"# Facebook-policy" 
