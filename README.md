# Ubuntu Server Hardening

Lab 6 for CNIT 27100 (Cybersecurity Fundamentals II) at Purdue, Fall 2026.

We were provided with a poorly configured Ubuntu 22.04 server. It was running Apache, PHP, SSH and an FTP server, had additional users that shouldn't have been there, and had no firewall. I tested the server using Nmap, Nikto and Lynis from a Kali VM and then hardened it. I then re-tested it to make sure my changes were effective.

## Results

| | Before | After |
|---|---|---|
| Lynis hardening index | 57 | 72 |
| Nikto findings | 10 | 3 |
| Open TCP ports | 21, 22, 80 | 22, 80 |
| Firewall | Off | UFW on |
| User accounts | 4 | 2 |
| Outdated packages | 41 | 0 |

Of the 3 Nikto findings left after hardening, 1 was a false positive (see Issues below), 1 related to HSTS, which doesn't apply because the server is accessed over HTTP, and 1 was a low-risk note about which HTTP methods are allowed.

Lynis before:

![Lynis before](screenshots/lynis-before.png)

Lynis after:

![Lynis after](screenshots/lynis-after.png)

## Actions taken

- Applied 41 updates and enabled automatic updates
- Removed 2 unauthorised users. One had sudo rights and the other had no password. As SSH permitted blank passwords, anybody could have logged in to that account
- Locked the root account and implemented a password policy (minimum 12 characters, must contain upper and lower case letters, a number and a special character, and expires after 90 days)
- Uninstalled vsftpd, as well as telnet, ftp and netcat
- Masked CUPS and avahi
- Hid the Apache version, disabled TRACE and ETags, and added security headers
- Disabled PHP functions such as exec and system so that a web shell cannot execute commands
- Installed MySQL and configured it to only accept connections from localhost
- Disabled SSH logins for root and for blank passwords, and limited SSH login attempts to 3
- Configured UFW to only allow traffic through ports 22 and 80
- Set up fail2ban to block an IP address for an hour after 3 unsuccessful SSH login attempts
- Installed AIDE to check daily for changes to server files

## Issues

I chose to mask CUPS and avahi rather than uninstall them. Uninstalling them would remove any packages that rely on them, for example the Ubuntu desktop package. Masking stops the services from running without removing anything, and they can easily be unmasked if they are needed in the future.

My password configuration had `dcredit = 1`. A positive value only gives bonus credit for passwords containing numbers, which meant passwords without numbers were still accepted. To make a number required, I changed it to `dcredit = -1`.

Initially, the server's network would not come up. This was because the netplan file said `render:` rather than `renderer:`. Once I corrected this, I assigned the server a static IP address.

As sshd uses the first value it reads for each setting, I put my SSH hardening settings in a file called `00-hardening.conf` so they would be read before any other settings.

Even after my hardening work, Nikto continued to report that the X-Content-Type-Options header was missing. I used curl to request a page that doesn't exist and confirmed that the header was in fact present, so the Nikto finding was a false positive:

![Security headers](screenshots/security-headers.png)

## What I learned

Some of the key issues with this server could not have been found simply by using it, for example the account with a blank password and the unnecessary FTP server. Testing the server from another computer let me see it from an attacker's perspective, and running Lynis and Nikto both before and after hardening allowed me to measure the impact of my changes.

I also realised that scanner results should not automatically be trusted. The Nmap vulners script reported many CVEs for OpenSSH and Apache, but in reality most of these were false positives. This is because Ubuntu applies security fixes to older versions of programs without changing their version number, so the scanner thinks they are still vulnerable.

## What I'd do next

- Set up HTTPS
- Only allow SSH logins with keys
- Install rkhunter
- Put a password on GRUB

## Tools

Ubuntu 22.04, Kali Linux, Nmap, Nikto, Lynis, UFW, fail2ban, AIDE, OpenSSH, Apache, PHP, MySQL
