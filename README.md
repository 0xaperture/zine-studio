# Zine Studio by 0xAperture — v2.20.3
A browser-based creative tool for designing, printing and sharing photographic zines.

This package contains the accepted v2.20.3 application with deployment-only enhancements: an updated Help paragraph, an on-site folding guide and rights/privacy page, and metadata. The editor, page layout, export logic and embedded branding are inherited from the accepted release. The application JavaScript is byte-for-byte identical. Browser smoke testing could not be completed because the local Chromium executable was unavailable; perform the hosted release checklist before launch.

## Publish on GitHub Pages
1. Extract the ZIP to a folder. Review LICENSE.txt, DISCLAIMER.md, PRIVACY.md and legal.html before publication. The proposed usage terms and disclaimer need the owner's approval.
2. Create a new repository under the 0xaperture organization (suggested name: `zine-studio`). Do not upload this package to the existing documentation-only `zine-studio-public` showcase.
3. Upload the **contents** of the extracted folder to the root of the new repository's main branch, including the hidden `.nojekyll` file, index.html, legal.html and docs folder. GitHub Free organization Pages generally requires a public repository; a private source repository requires an eligible paid plan. Do not include unrelated development source, credentials or private data.
4. In Settings → Pages, select **Deploy from a branch**, **main**, **/(root)** and Save. Wait for deployment to succeed and use the URL reported by GitHub.
5. Confirm the live application works and that the browser loads the folding guide and legal page. Expected URL if using the suggested repository with default Pages hosting: https://0xaperture.github.io/zine-studio/
6. Perform the acceptance checklist in docs/RELEASE_CHECKLIST.md before announcing. Then replace the 0xAperture landing page's Zine Studio placeholder with the verified live address.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Quickstart
- Open the site in a full browser. On mobile use Chrome, Edge or Samsung Internet, rather than a preview inside a file manager or attachment viewer.
- Choose a format and enter a title. Add photos, edit your zine, and save your project locally as JSON.
- Run the Publish preflight, then export a reader PDF, print PDF, images, digital zine or use browser print.
- Save backups; project files can include embedded photos. Read the [folding guide](docs/Folding_Guide.pdf) and print a proof at actual size.

## Updating the site
Keep the last accepted HTML and deployment ZIP offline. For new releases repeat the security/rights review, static checks and acceptance tests. Replace site files on a branch and merge into main only after review. Use a Git tag such as v2.20.3 and retain a rollback copy. GitHub Pages serves the selected publishing branch.

## Important disclosure
Browser-delivered HTML, CSS and JavaScript are visible to visitors, regardless of repository visibility. This package does not offer source concealment. No publication or repository creation has been performed. The existing documentation-only showcase is not modified.

See [copyright and usage](LICENSE.txt), [third-party notices](THIRD_PARTY_NOTICES.txt), [privacy](PRIVACY.md), [disclaimer](DISCLAIMER.md), [release history](CHANGELOG.md), and [public release checklist](docs/RELEASE_CHECKLIST.md).
