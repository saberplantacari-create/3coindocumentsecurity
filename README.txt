3CDS Cloudflare Pages static website
===================================

Package contents
- index.html: responsive landing page
- token-profile.html: shareable token ID-card page
- token-profile.md: editable profile source
- styles.css / script.js: visual effects and interactions
- assets/3cds-logo.png: circular 256x256 PNG logo (53,963 bytes)

Target project URL: https://3coindocumentsecurity.pages.dev/
Project identifier: 3CDS
Supplied public key: GBDQCUV5SQPGOHLG7HDF4WZBJBXZDJ2GTMCGRGSEMTXRJFGMH4OI3CDS
Primary CTA: https://stellarterm.com/account/

Deploy to Cloudflare Pages
1. Open Cloudflare Dashboard > Workers & Pages.
2. Choose Create application / Pages / Direct Upload (Drag and drop).
3. Use project name: 3coindocumentsecurity.
4. Upload this ZIP file and select Deploy site.
5. If the project already exists, create a new deployment for that Pages project.

The archive contains a top-level index.html and can be uploaded directly using the Pages dashboard ZIP drag-and-drop flow. The resulting *.pages.dev hostname depends on the Pages project name being available and correctly configured. This package does not deploy itself or change DNS/account settings.

Font
Space Grotesk is loaded from Google Fonts (SIL Open Font License). An internet connection is needed for the hosted font; system fallbacks are provided.

Important
The public key and 3CDS identifier are user-supplied and have not been independently authenticated. The site does not query live Stellar data. It does not promise that a buyer owns or controls tokens. Ownership/control depends on the actual ledger state and the buyer's control of the receiving account. Verify before transacting.
