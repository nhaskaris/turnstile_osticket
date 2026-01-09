

# Turnstile-osTicket

Turnstile-osTicket is a lightweight plugin that integrates Cloudflare Turnstile (a CAPTCHA alternative) into osTicket forms to help reduce spam and automated submissions.

## Features
- Adds Cloudflare Turnstile verification to ticket submission and user-facing forms

## Tested with
- osTicket 1.18.2
- PHP 8.3+

## Installation
1. Copy the plugin files into your osTicket installation (for example, create `include/plugins/turnstile` and place the files there).
3. Enable the plugin in the osTicket admin panel (Admin -> Manage -> Plugins).
4. Set the keys taken from Cloudflare for your domain/subdomain

## Inspiration
- This plugin was inspired by the work in the osTicket Google reCAPTCHA integration: https://github.com/DavidMarquezF/osTicket-google-recaptcha.git

## Contributing
- Contributions, issues, and suggestions are welcome. Please open an issue or a pull request..

