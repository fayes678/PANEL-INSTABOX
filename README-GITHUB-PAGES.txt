INSTABOX DUAL CONTROL - GITHUB PAGES FRONTEND

DEPLOYMENT TARGET: https://fayes678.github.io/PANEL-INSTABOX/
REPOSITORY: fayes678/PANEL-INSTABOX

UPLOAD THESE FILES TO THE ROOT OF YOUR PAGES PUBLISHING BRANCH:
- index.html
- .nojekyll

This package intentionally excludes server.js, .env, Firebase service-account JSON,
FCM device tokens, and all private credentials.

IMPORTANT ARCHITECTURE:
GitHub Pages hosts static HTML only. It does not run the Node.js controller
or the InstaBox CLI. Keep server.js on a trusted machine where InstaBox CLI
is installed and authenticated. That controller must be reachable from this
Pages site through HTTPS and must require a strong CONTROL_API_KEY.

After Pages is published:
1. Open the Pages URL.
2. In the panel's Controller HTTPS URL field, enter the HTTPS URL of the
   separately hosted controller.
3. Enter the controller API key in the panel at runtime. Do not commit it.
4. Save the connection and test status refresh.

On the controller host, set CORS_ALLOWED_ORIGINS to the exact site ORIGIN
(scheme + hostname only; no path), for example:
CORS_ALLOWED_ORIGINS=https://fayes678.github.io

If using a custom domain, use its HTTPS origin instead.

Do not publish .env, Firebase service-account files, tokens, or API keys.
The control panel is not fully functional until the controller is deployed
securely and can access the InstaBox API.

The full public panel URL is https://fayes678.github.io/PANEL-INSTABOX/.
The origin above intentionally omits the repository path.
