# drewsinfosec-site

A simple static cybersecurity portfolio site for **drewsinfosec.com**.

This site is the public landing page for my cybersecurity learning, homelab documentation, teaching work, and hands-on security projects.

## Live Site

* https://drewsinfosec.com
* https://www.drewsinfosec.com

## Purpose

The goal of this project is to build a lightweight, professional portfolio site that I can grow over time as I document:

* Cybersecurity labs
* Homelab projects
* Linux and networking practice
* Cloudflare and DNS configuration
* Teaching resources
* Security writeups
* Portfolio-ready project summaries

This is intentionally simple. Version 0.1 is just a static HTML site that actually ships.

## Tech Stack

* HTML
* CSS
* GitHub
* Cloudflare Pages
* Cloudflare DNS

No framework. No build system. No unnecessary complexity.

## Current Features

* Single-page static portfolio
* Responsive layout
* Cybersecurity-focused introduction
* Current focus areas
* Skills list
* Featured project placeholders
* Custom domain through Cloudflare

## Deployment

This site is deployed with **Cloudflare Pages** from a GitHub repository.

Deployment flow:

```text
local edit → git commit → git push → Cloudflare Pages deploy → drewsinfosec.com update
```

Cloudflare Pages is connected to the `main` branch of this repository.

## Project Structure

```text
drewsinfosec-site/
├── index.html
└── README.md
```

## Future Improvements

Planned next steps:

* Add a dedicated Homelab project page
* Add a Cowrie honeypot lab writeup
* Add a Jellyfin/Tailscale project writeup
* Add screenshots and diagrams
* Add a cybersecurity resume/about section
* Add teaching and curriculum project examples
* Set up email routing for the custom domain

## Notes

This project is part of my larger cybersecurity learning and homelab journey. The goal is not to build the fanciest site possible. The goal is to document real work, publish it clearly, and improve it over time.
