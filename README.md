# AaraDesk Landing Page

This repository contains the static AaraDesk landing page. Pushes to `main`
deploy `index.html` to Hostinger `public_html` through GitHub Actions.

## GitHub Actions FTP secrets

In the GitHub repository, open **Settings -> Secrets and variables ->
Actions -> Repository secrets** and add:

| Secret | Value |
| --- | --- |
| `FTP_SERVER` | `145.79.210.214` |
| `FTP_USERNAME` | `u973938263.aaradesk.com` |
| `FTP_PASSWORD` | Your FTP account password |

Do not commit the FTP password or place it in `index.html`.

After configuring the secrets, push to `main` or run **Deploy landing page to
Hostinger** manually from the Actions tab.