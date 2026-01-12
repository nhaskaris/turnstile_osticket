# Turnstile-osTicket

Turnstile-osTicket is a lightweight plugin that integrates Cloudflare Turnstile (a CAPTCHA alternative) into osTicket forms to help reduce spam and automated submissions.

## Features
- Adds Cloudflare Turnstile verification to ticket submission and user-facing forms

## Tested with
- osTicket 1.18.2
- PHP 8.3+

## Installation
1. Copy the plugin files into your osTicket installation (for example, create `include/plugins/turnstile` and place the files there).
2. Enable the plugin in the osTicket admin panel (Admin -> Manage -> Plugins).
3. Set the keys taken from Cloudflare for your domain/subdomain
4. Whitelist Cloudflare's domain for Turnstile to work. You will need to edit two files:

   - In `include/client/header.inc.php`, find the `Content-Security-Policy` header and modify it to look like this:
     ```php
     header(
         "Content-Security-Policy: " .
         "frame-ancestors " . $cfg->getAllowIframes() . "; " .
         "img-src 'self' data:; " .
         "script-src 'self' " .
             "https://challenges.cloudflare.com " .
             "'unsafe-inline'; " .
         "frame-src " .
             "https://challenges.cloudflare.com; " .
         "object-src 'none'"
     );
     ```

   - In `include/staff/header.inc.php`, do the same and modify the `Content-Security-Policy` header:
     ```php
     header(
         "Content-Security-Policy: " .
         "frame-ancestors " . $cfg->getAllowIframes() . "; " .
         "img-src 'self' data:; " .
         "script-src 'self' " .
             "https://challenges.cloudflare.com " .
             "'unsafe-inline'; " .
         "frame-src " .
             "https://challenges.cloudflare.com; " .
         "object-src 'none'"
     );
     ```

## Inspiration
- This plugin was inspired by the work in the osTicket Google reCAPTCHA integration: https://github.com/DavidMarquezF/osTicket-google-recaptcha.git

## Contributing
- Contributions, issues, and suggestions are welcome. Please open an issue or a pull request