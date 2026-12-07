# Digital Newspaper Script

News Pro is a complete news publishing, membership and subscription platform built with PHP 8.3, Laravel 13, Livewire 4, Alpine.js, Tailwind CSS 4 and MySQL/MariaDB, sold with full source code by Coderobotics. It gives a newsroom one self-hosted system for publishing stories, running a paywall, selling subscriptions and selling advertising. Editors and writers use a TipTap rich-text editor with autosave and revision history, a writer-to-editor review workflow, scheduling, embargoes, live blogs, photo galleries, video and sponsored stories. Each article can be public, registration-only, metered, subscriber-only or preview. Subscription plans support monthly, yearly and one-time or donation billing, with free trials, promo codes and tax, through Stripe, PayPal, Razorpay and manual bank transfer. The advertising module offers nine ad positions with page, section and device targeting, plus paid online ad booking priced per day, per week, CPM, CPC or by package. Advertisers get invoices and their own dashboard, and rejected bookings are refunded automatically. Other features include role-based staff permissions, reader accounts, comment moderation, newsletters with optional Mailchimp sync, web push, Google sign-in, PWA support, SEO tools with a Google News sitemap, and Broadcast and Newspaper site styles. It suits digital publishers, local news outlets, magazines and agencies, and installs through a web installer or the command line.

<img src="https://www.coderobotics.com/frontend/assets/icon/laravel_digital_newspaper_php_script.jpg">

News Pro is a complete news publishing, membership and subscription platform built with Laravel 13, Livewire 4, Alpine.js and Tailwind CSS 4. It gives a newsroom everything it needs to publish stories, run a paywall, sell subscriptions and sell advertising from one self-hosted codebase. Publishers, digital magazines and independent newsrooms use it to manage a writer-to-editor workflow and earn money through Stripe, PayPal, Razorpay or bank transfer. It installs through a web installer on shared hosting or cPanel, or from the command line on a VPS.

News Pro – Laravel News Publishing, Membership, Paywall & Advertising Platform. Running a digital newsroom usually means paying for several separate services: one for publishing, one for the paywall, one for subscriptions and one for ad sales, with monthly fees for each. News Pro puts all of that in one self-hosted Laravel application. Your team writes, reviews and schedules stories in a rich-text editor. Readers hit a metered or subscriber-only paywall, subscribe through Stripe, PayPal, Razorpay or bank transfer, and advertisers book and pay for ad space online. Every reader, every payment and every ad booking stays on your own server, under your own brand.

What You Get
 
Newsroom Editor – TipTap rich-text editor with images, embeds, callouts, autosave and revision history.
Editorial Workflow – Writer ? editor review, edit locking, internal notes, assignments and a publishing checklist.
Story Formats & Scheduling – Scheduling, embargoes, public corrections, live blogs, photo galleries, video and sponsored stories.
Flexible Paywall – Per-article access: public, free registration, metered (X free articles per period), subscriber-only or preview.
Subscription Plans – Monthly, yearly and one-time/donation plans with free trials, promo codes and tax.
Multiple Payment Gateways – Stripe, PayPal, Razorpay and manual bank transfer, with verified webhooks that are processed only once, even when a gateway sends them twice.
Subscriber Self-Service – Cancel, resume, change plan (Stripe) and download receipts. Also includes grace periods, refunds, offline payments and complimentary subscriptions.
Advertising Manager – 9 built-in ad positions with targeting by page type, section and device, plus impression and click statistics.
Paid Ad Booking – Advertisers book and pay online (per day, per week, CPM, CPC or packages). Staff approve or reject, rejected bookings are refunded automatically, and advertisers get invoices and their own dashboard.
Reader Accounts – Profile, bookmarks, followed topics and authors, notifications, data export and account deletion.
Community & Engagement – Comments with moderation, likes, reporting and blocking. Newsletter sign-up with optional Mailchimp sync, plus web push notifications.
Content Organisation – Categories with sub-categories and colours, tags, authors, related stories, breaking-news banner and headline ticker.
Homepage Builder & Media Library – Section layouts, plus automatic WebP image sizes for every upload.
Role-Based Administration – Owner, administrator, editor, writer and custom roles. Includes members, subscriptions, payments and orders, analytics, audit log and system health checks.
SEO Toolkit – Meta tags, JSON-LD structured data, XML sitemaps, Google News sitemap, and RSS and Atom feeds.
Two Site Styles & PWA – Broadcast (TV-news) and Newspaper (classic masthead) styles with dark mode, a mobile-friendly layout, and an installable app (PWA) with an offline page.
Easy Installation – Web installer for shared hosting/cPanel or command-line setup, optional demo content, and a PHPUnit test suite.

Why This Platform?

You buy the complete, unencrypted source code once and run it on your own server, with no per-subscriber fees, no revenue share and no platform lock-in. Your readers, payments and advertising revenue stay under your control.

Publishing, paywall, subscriptions and ad sales in one codebase instead of several paid services
Four payment options, including Razorpay and offline bank transfer
Self-serve ad booking turns your ad positions into a revenue channel your team doesn't have to sell by hand
Cookie consent that controls when analytics and ad scripts load
Editable email templates, menus, static pages, redirects and CSV import/export
Translation-ready: all interface text uses Laravel's __() helper
No Node.js needed to run the site, because the compiled assets are included

Perfect For
 
Digital news publishers and online newspapers
Independent journalists and local news outlets
Magazines and niche publications moving to paid subscriptions
Media startups building a membership or donation model
Agencies and developers building news sites for clients

Tech Stack
 
PHP 8.3
Laravel 13
Livewire 4
Spatie Laravel Permission
Tailwind CSS 4
Alpine.js
TipTap Editor
Vite
MySQL 8+ / MariaDB 10.4+
Stripe, PayPal REST API, Razorpay
Intervention Image (WebP)
HTML Purifier
Web Push (VAPID)
Laravel Socialite (Google sign-in)

Prerequisites
 
PHP 8.3 or newer
PHP extensions: bcmath, ctype, curl, fileinfo, gd, intl, mbstring, openssl, pdo_mysql, tokenizer, xml, zip
MySQL 8+ or MariaDB 10.4+
Apache (with mod_rewrite) or Nginx
Ability to add one cron job running every minute
Writable storage/ and bootstrap/cache/ folders, plus a writable .env file during installation
Node.js 20+ only if you change the design files

Frequently Asked Questions – News Pro
 
1. What is News Pro?
News Pro is a complete news publishing, membership and subscription platform built with Laravel 13, Livewire 4, Alpine.js and Tailwind CSS 4. It lets a newsroom publish stories, run a paywall, sell subscriptions and sell advertising from one self-hosted codebase.

2. What are the server requirements?
PHP 8.3 or newer with the bcmath, ctype, curl, fileinfo, gd, intl, mbstring, openssl, pdo_mysql, tokenizer, xml and zip extensions. You also need MySQL 8+ or MariaDB 10.4+, Apache (with mod_rewrite) or Nginx, and the ability to add one cron job that runs every minute.

3. Can I install it on shared hosting or cPanel?
Yes. News Pro includes a web installer that works on shared hosting and cPanel. It checks requirements, sets up the database and creates your owner account. You can also install it from the command line, or locally with XAMPP, WAMP or MAMP.

4. Do I need Node.js to run the site?
No. The compiled CSS and JavaScript are included in public/build. Node.js 20+ is only needed if you change the design files.

5. Why is a cron job required?
Scheduled publishing, subscription renewals and expiries, queued emails, push notifications, ad campaign completion and clean-up all run from Laravel's scheduler. The exact cron line for your server is shown in Admin ? System health.

6. Which payment gateways are supported?
Stripe, PayPal, Razorpay and manual bank transfer. Secret keys are stored encrypted in the database. Webhooks are verified and processed only once, even if a gateway sends them twice.

7. What paywall options are available?
Each article can be public, free-registration only, metered (X free articles per period), subscriber-only or preview.

8. What subscription features are included?
Monthly, yearly and one-time or donation plans, with free trials, promo codes and tax. Subscribers can cancel, resume, change plan (Stripe) and download receipts. Admins can manage grace periods, refunds, offline payments and complimentary subscriptions.

9. Can I sell advertising on my news site?
Yes. News Pro has 9 built-in ad positions with targeting by page type, section and device, plus impression and click statistics. Advertisers can book and pay online per day, per week, CPM, CPC or by package. Staff approve or reject each booking, and rejected bookings are refunded automatically.

10. Does it support Google AdSense?
Yes. Google AdSense / Ad Manager and consent settings are in Admin ? Settings ? Ads & consent. Code ads load only after the reader accepts advertising cookies.

11. What editorial workflow tools are included?
A TipTap rich-text editor with autosave and revision history, writer ? editor review, edit locking, internal notes, assignments and a publishing checklist. It also supports scheduling, embargoes, corrections, live blogs, galleries, video and sponsored stories.

12. What SEO features does it have?
Meta tags, JSON-LD structured data, XML sitemaps, a Google News sitemap, and RSS and Atom feeds.

13. Can I change the design?
Yes. Settings ? Theme lets you choose between the Broadcast and Newspaper site styles and set colours, fonts, logo, dark mode and the loading spinner. Developers can edit the Blade templates and Tailwind CSS 4 styles directly.

14. Is the platform translation-ready?
Yes. All interface text uses Laravel's __() helper, so you can add a language with JSON files in the lang/ folder.

15. Is the source code encrypted, or limited to one domain?
No. You get the complete source code with no encryption and no domain limitations.

16. How soon will I receive the product after payment?
You will receive your download link as soon as possible, typically within 1–2 hours of payment verification on working days (Monday–Friday) and within 2–4 hours on weekends (Saturday–Sunday).

17. What support and updates are included? Is installation free?
You get unlimited email support and free updates for one year. Installation is not free; our charges range from $5 to $10, depending on the software's complexity and criticality.

18. What does the license allow?
A regular license permits use in a single project, for personal or commercial purposes, by you or on behalf of a client. Resale of the item, alone or as part of a project, is prohibited, and the source files may not be distributed.

More details and download link:
https://www.coderobotics.com/product/digital-newspaper-script
