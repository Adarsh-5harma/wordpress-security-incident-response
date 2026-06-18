# WordPress Security Incident Response Case Study

*A real-world malware remediation and root-cause investigation on a live WordPress news site I built and maintain.*

## Overview

I built and maintain a Nepali-language news platform on WordPress for a media client — including a fully custom responsive header/navigation system, Nepali Bikram Sambat (BS) date/time integration, and a slide-out mobile navigation drawer, layered on top of WordPress, Elementor, and a typical plugin stack.

Four months after delivery — just after an agreed 3-month free maintenance window ended — the site was compromised. This documents the investigation, the actual root cause (not just the visible symptoms), and the two-pass remediation it took to actually close the hole.

## Engineering Approach

**Why WordPress.** WordPress was the right tool for this brief, not the default one. The client's editorial team needed to publish daily without a developer in the loop, the budget and timeline ruled out a custom CMS build, and the existing plugin ecosystem covered the required features (forms, SEO, ads, Nepali calendar support) faster than building them from scratch would have. The tradeoff is real — a larger, less controlled attack surface than a from-scratch stack — which is exactly what this incident surfaced, and exactly why ongoing maintenance matters more for a CMS-based site than it would for custom code.

**Engagement structure.** The project followed a standard build-then-support lifecycle: delivery, a 3-month complimentary support window, then a planned access checkup once that window closed. That checkup is what surfaced the compromise — and what turned a one-time build into an ongoing maintenance relationship, formalized with a CIA-triad-based assessment and a tiered retainer proposal.

## Stack

- WordPress core + Elementor page builder
- cPanel/WHM shared hosting
- 30+ active plugins (WPForms, SureForms, SureRank, Code Snippets, Optimole, Advanced Ads, among others)
- Custom CSS/JS delivered via the Code Snippets plugin for the Nepali date/time widgets

## What the initial scan found

- 7 malicious files
- 2 backdoor files, including one disguised as a "connector" script
- 7 rogue/fake plugins installed under random or spoofed names (e.g. four-letter gibberish slugs, a fake "wordpress-site-editor" clone)
- 17 flagged vulnerabilities across the install

## First remediation pass

- Full site and database backup before touching anything
- Deleted the known backdoor files and the 7 fake plugins
- Restored WordPress core files from a clean source
- Rotated all WordPress, cPanel, and database passwords

## The catch: it came back

Re-checking the file system after the cleanup was marked complete showed one of the backdoor files had reappeared — last modified roughly an hour after the "completed" cleanup had finished. That timing is the signature of a live, undiscovered persistence mechanism, not a one-off infection. Two other details confirmed it wasn't a clean bill of health: `wp-admin` and `wp-includes` had been left world-writable (permission `0777`), and several core file sizes were noticeably larger than a stock install.

## Root cause

The site had a File Manager plugin (`wp-file-manager`) installed and exposed directly in the WordPress admin sidebar. That plugin has a well-documented history: CVE-2020-25213, a maximum-severity (CVSS 10.0) unauthenticated remote code execution flaw. The bundled elFinder library shipped with an example "connector" file given a `.php` extension and no access control, letting anyone upload arbitrary PHP straight into the plugin's directory without logging in. The backdoor naming convention found on this site matched that exact exploit pattern. Combined with 30+ active plugins and 35 pending updates at the time of the incident, this gave a wide and very plausible entry point.

## Second remediation pass

- Removed the vulnerable File Manager plugin entirely — redundant anyway, given direct cPanel file access
- Reset `wp-admin` / `wp-includes` permissions back to `0755`
- Audited every active Code Snippets entry against the site's own front-end code to confirm legitimacy (all attributable, none were attacker-planted)
- Performed a second full password rotation, including WordPress secret key/salt regeneration
- Began reducing the overall plugin count and clearing the update backlog

## Lessons

A single cleanup pass treats the symptom. Confirming there's no reinfection and tracing the actual entry point — not just removing what a scanner flagged — is what actually closes the door. The method that found it generalizes past WordPress: treat anomalies as signals, not noise. A file's modification timestamp landing an hour after a "completed" cleanup, or a core file's size sitting outside its expected range, are both just data points that don't fit the expected model. Forming a hypothesis from that and verifying it against an external source (a public CVE database, in this case) is the same root-cause loop used in debugging any system, security incidents included.

This incident is also what moved the client conversation from a one-time fix to an ongoing maintenance retainer, structured around the CIA triad (confidentiality / integrity / availability) to map findings directly to risk.

## Skills demonstrated

- WordPress security incident response and malware remediation
- Root-cause vulnerability research (CVE analysis, file-system forensics, timeline reconstruction)
- cPanel/server administration
- Custom WordPress front-end development (Elementor, Code Snippets, custom CSS/JS, localization for Nepali calendar systems)
