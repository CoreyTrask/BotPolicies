---
title: Terms of Service
---
> **Last Updated:** 23 December 2026

# Bunker Defence - Terms of Service

## 1. Introduction
Welcome to **Bunker Defence** ("the Bot"). By inviting, configuring, or interacting with the Bot within any Discord server, you agree to be bound by these Terms of Service. If you do not agree to these terms, please do not invite or use the Bot.

## 2. Applicable Law
These Terms of Service shall be governed by and construed in accordance with the laws of the United Kingdom. Any disputes arising under or in connection with these terms shall be subject to the exclusive jurisdiction of the UK courts.

## 3. Service Description & Automated Moderation
Bunker Defence is an automated cybersecurity and moderation utility designed to protect Discord communities from phishing links, malicious attachments, image-based scams (via local Optical Character Recognition, perceptual hashing, and QR code inspection), forwarded scams, and coordinated spam raids.

By deploying the Bot in your server, you acknowledge and authorise the Bot to:
- Inspect message text, message edits (including embed unfurls), forwarded message snapshots, embeds, Components V2 media, and attachments in non-exempt channels.
- Automatically delete messages that meet or exceed the configured threat confidence threshold (unless the server is configured in **Dry-Run (`log_only`)** mode, in which case the Bot logs incidents and posts alerts without taking moderation action).
- Automatically apply temporary timeouts, strip assignable roles, kick, or ban accounts (including compromised moderator accounts positioned below the Bot's role hierarchy, unless an administrator explicitly enables staff immunity via `ignore_moderators` or exempts their role via `/bunker exempt_role`) when high-risk threat thresholds are reached, and delete compromised webhooks.
- Back up a removed member's assignable server roles and send an automated account-recovery Direct Message (where enabled) so their roles can be restored automatically upon rejoining or manually via `/bunker restore`.

## 4. Acceptable Use, Custom Blocks & Anti-Sabotage
Server Administrators and Moderators may add custom blocks to their server via `/bunker add` or the `🛡️ Report Scam to Bot` message menu, remove them anytime via `/bunker remove`, and allow specific websites or override global blocks locally for their server via `/bunker allow`. Local allow-list overrides apply only to that server and do not affect the global network.

- **Prohibited Behaviour:** You agree not to misuse the Bot. Prohibited actions include attempting to exploit, reverse-engineer, overload, or disrupt the Bot's OCR or detection engine; intentionally submitting benign words, safe websites, or spam patterns to disrupt local or global block lists; repeatedly abusing the `Mark False Positive` feature to weaken global blocks; or using the Bot in violation of Discord's Terms of Service or Community Guidelines.
- **Automated Anti-Sabotage & Server Blacklisting:** To protect the integrity of the global network, the Bot tracks rejected rule proposals and rapid false-positive button abuse. Servers that repeatedly submit irrelevant or malicious blocks or attempt to sabotage global protections will automatically have their global voting privileges revoked (`UNTRUSTED`) or be permanently blacklisted (`BLACKLISTED`), resulting in the Bot purging the server's contributed rules, leaving the server immediately, and refusing future re-invitations.

## 5. Age Requirements
By using the Bot, you confirm that you meet the minimum age of digital consent in your country (e.g., 13+ in the UK) as required by Discord's Terms of Service. We do not knowingly collect data from individuals under this age.

## 6. Availability, False Positives & Modifications
The Bot is provided on an "as is" and "as available" basis without warranties of any kind.
- While the Bot uses multi-signal corroboration to minimise false flags, no automated security system is infallible. Neither the Bot nor its developers guarantee that every malicious message will be intercepted or that legitimate messages will never be flagged.
- Server Administrators are responsible for configuring appropriate alert channels and enforcement modes (`/bunker setup`, including optional Dry-Run testing), channel/category exemptions (`/bunker exempt`), trusted role exemptions (`/bunker exempt_role`), local allow-list overrides (`/bunker allow`), and bot permissions/role hierarchy (checkable via `/bunker status`), as well as reviewing alerts and saved role backups (`/bunker backups`, `/bunker restore`).
- We reserve the right to update threat signatures, modify features, or suspend the Bot at any time without prior notice.

## 7. Limitation of Liability
To the fullest extent permitted by applicable UK law, the developers and maintainers of the Bot shall not be liable for any direct, indirect, incidental, consequential, or punitive damages arising out of your use of or inability to use the Bot, including but not limited to damages resulting from missed scam payloads, false-positive moderation actions, or loss of server roles.

## 8. Changes to Terms
We may update these Terms of Service from time to time. Continued use of the Bot after any changes constitutes your acceptance of the revised Terms.
## 9. Contact
If you have any questions or concerns regarding these Terms of Service, please contact the bot administrator (Discord: `corey.t`).
