<p align="center">
  <a href="https://rayxopanel.com">
    <img src="https://rayxopanel.com/og.png" alt="RAYXO — Webhosting Manager" width="640">
  </a>
</p>

<p align="center">
  <b>A free, open-source hosting panel for VPS owners and web hosting providers.</b><br>
  Panel hosting gratis &amp; open source untuk VPS dan penyedia web hosting.
</p>

<p align="center">
  <a href="https://rayxopanel.com">Website</a> ·
  <a href="https://rayxopanel.com/en/docs/">Docs</a> ·
  <a href="https://rayxopanel.com/docs/">Dokumentasi</a> ·
  <a href="https://rayxopanel.com/en/changelog/">Changelog</a> ·
  <a href="https://rayxopanel.com/en/download/">Downloads</a> ·
  <a href="https://github.com/fianbiasa/rayxo/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://github.com/fianbiasa/rayxo/releases/latest"><img src="https://img.shields.io/github/v/release/fianbiasa/rayxo?include_prereleases&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 24.04 LTS">
  <img src="https://img.shields.io/badge/arch-amd64_%7C_arm64-555" alt="amd64 and arm64">
  <img src="https://img.shields.io/badge/status-stable-2ea44f" alt="Stable">
</p>

---

RAYXO manages domains, SSL, PHP, databases, email, DNS, FTP, SSH and cron jobs on your own Ubuntu server, with a reseller level and no license fees. It installs with a single command.

| Feature | What you get |
| --- | --- |
| 🌐 **Domains & redirects** | Subdomains, aliases, pointers, 301/302 redirects. Nginx in front of Apache, so `.htaccess` keeps working. |
| 🐘 **Multi-PHP** | PHP 7.4 to 8.5 per domain, each site with its own PHP-FPM pool. The admin installs, updates and removes PHP versions and adds extensions, such as Memcached, MongoDB or IMAP, from the panel. |
| 🟢 **Node.js apps** | Run a domain as a Node.js app (Node 22), such as Next.js, Nuxt or Express, as a service of the account with Nginx in front. |
| 🐍 **Python apps** | Run a domain as a Python app, such as Flask, Django or FastAPI, from its own virtualenv as a service of the account with Nginx in front. |
| 🔁 **Background processes** | Keep a command running, such as a Laravel queue worker, Horizon or Reverb: it starts again when it stops and when the server restarts. Reverb answers at the website's own address and SSL certificate. |
| 📝 **WordPress** | Install WordPress in one click and look after it from the panel: core, plugin and theme updates, admin passwords, maintenance mode and removal, also for sites moved over from cPanel or DirectAdmin. Try changes on a staging copy and push them live, and let sites update themselves at night. |
| 🧱 **Laravel apps** | Install Laravel on any domain with Composer, as the account's own user, with a SQLite or MySQL database of its own; the domain shows the app right away. |
| 🧭 **Nginx rules** | Per website, in a form that is tested before use: response headers, paths such as `/api` answered by another app of the account, static folders, and an app's upload and time limits. Admins can add Nginx and Apache lines of their own to one website. |
| 🚀 **Git deploy** | Deploy a website from a Git repository on demand or on every push through a webhook (GitHub, GitLab, Gitea, Forgejo, Bitbucket), with a deploy key for private repositories, a post-deploy command such as `composer install`, and the domain's Node.js or Python app restarted. |
| 🔒 **Automatic SSL** | Let's Encrypt issued and renewed for you, including wildcards and `mail.<domain>`, or bring your own certificate. |
| 🗄️ **Databases** | MariaDB with one-click phpMyAdmin, import and export, table repair, and remote access per IP, plus PostgreSQL databases (backed up and moved with their roles) and a private Redis instance per account. |
| 📧 **Email hosting** | Mailboxes, forwarders, catch-all, automatic replies, filters and a spam filter per mailbox, with Roundcube webmail. DKIM, SPF and DMARC set up for you: 10/10 on mail-tester. |
| 🔎 **Email delivery** | What became of every email in the last 30 days: delivered, still being tried, or refused, with the reason in plain words. For customers, resellers and admins. |
| 🧭 **DNS server** | PowerDNS zones from a template (resellers can have their own), a record editor for customers, and wildcard SSL through DNS. DNSSEC per domain, and a check whether public resolvers already have a record. Optional DNS cluster: separate DNS servers, installed with the same script, answer for the domains of all your RAYXO servers, also while one of them is down. |
| 📁 **FTP, SFTP & file manager** | FTPS locked to one folder, SFTP without a shell, and a file manager in the browser. |
| 📦 **Plans & quotas** | Disk and inode quotas, per-plan limits (domains, databases, email accounts and more), bulk suspend and plan changes for hosting providers. |
| 👥 **Resellers** | Reseller plans with overselling and per-account resource caps; resellers make their own plans and accounts, log in as a customer, and use their own brand, nameservers and sign-in domain. |
| 📊 **Bandwidth & limits** | Bandwidth counted from the server's logs, 30-day graphs of bandwidth, disk, CPU and memory, monthly limits, plus CPU, memory and process limits per account (cgroups) for PHP, Node.js and Python apps, background processes, Redis, cron jobs and SSH. |
| ⚙️ **Per-website settings** | Error pages, password-protected folders, hotlink protection, MIME types, CGI, proc_open for Laravel and Composer, per-site limits, logs and GoAccess visitor reports. |
| 🔑 **SSH & REST API** | SSH in a jail with SSH keys, Git and Composer, the same shell in the browser through the panel's Terminal page, and a REST API with login keys. |
| 🔔 **Alerts & tickets** | Email and Telegram alerts, support tickets with attachments and messages to customers. |
| 💾 **Backups** | Customers back up and restore their own accounts, scheduled backups of every account with copies to SFTP, FTP/FTPS or S3, deleted accounts brought back with their DNS records, FTP accounts, SSH keys and website settings, and a backup of the panel itself, with the websites' SSL certificates, to restore on a new server. |
| 🚚 **Moving in** | Move accounts from another RAYXO server with their DNS records, FTP accounts, SSH keys and website settings, or import cPanel and DirectAdmin backups with their domains, databases, email and cron jobs. |
| 🧾 **WHMCS module** | Create, suspend, terminate and change plans and passwords from WHMCS, single sign-on for customers, disk and bandwidth sync, and matching of accounts already on the server. |
| 🧰 **Admin tools** | Extra IP addresses, a process monitor, every account's login history, a configuration editor that tests and rolls back, config-drift detection, one-click panel updates, and the ionCube Loader. |
| 🌏 **Two languages** | The whole panel in Indonesian and English: each user picks their own language, the admin sets the server's default, and emails and alerts follow each reader's language. |
| 🛡️ **Security** | Every hosting account is its own Linux user, and the web panel never runs as root. Sign in with 2FA or a passkey; a brute-force monitor (fail2ban, WordPress sign-ins too), CrowdSec with its shared blocklist, a firewall you manage from the panel, ModSecurity with the OWASP Core Rule Set, the ClamAV antivirus with a quarantine, a nightly malware check of the websites with Maldet's signatures, and a weekly Lynis audit of the server. |

## Install

On a fresh Ubuntu 24.04 LTS server, as root:

```bash
wget https://rayxopanel.com/setup.sh
sudo bash setup.sh --admin-email you@yourdomain.com
```

Then open `https://your-hostname:2222`. See the [installation guide](https://rayxopanel.com/en/docs/installation/) for DNS and firewall requirements.

## Source code

Development happens in **[fianbiasa/rayxo](https://github.com/fianbiasa/rayxo)**. Issues, pull requests and releases all live there.

📬 [hi@rayxopanel.com](mailto:hi@rayxopanel.com)

