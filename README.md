# Managed Nextcloud hosting: what €9/month covers, what €25+ plans add, and how to pick between per-user and per-instance pricing (backups, admin rights, own domain, migration)

DANIAN runs managed Nextcloud from **€9 a month**, with installation, updates, backups, SSL, monitoring and human support included, plus a free trial before you commit. That €9 buys one instance, not one seat, and you choose the datacenter region and either a free DANIAN address or your own domain when you order.

The rest of the market prices the same software very differently. One German provider charges €25/month plus a €25 setup fee for an entry plan with no admin rights and no custom domain. Another sells Nextcloud Hub at $5.90 per user per month, which is $59 a month for ten people. A third starts at €25/month for five users and rises to €1,588 for 200.

So the useful question isn't "who is cheapest". It's which four things you actually need: admin rights, your own domain, backup retention long enough to undo a mistake, and whether Talk and online Office are included or billed per user. Below is what's verified about DANIAN, what the other pricing models cost, and the limits that only show up after you've paid.

> **Quick pick:** for a small team moving off Google Drive, Dropbox or a local file server, DANIAN's €9/month entry plan with a free DANIAN address is the cheapest way to get a fully managed instance, and the trial lets you test sync and sharing before paying. Add your own domain at order time if you need branded share links from day one.
> 👉 [See DANIAN's Nextcloud plans and start the free trial](https://danian.co/nextcloud?atp=appstack)

## What DANIAN actually sells

DANIAN's Nextcloud product is documented in two places: the Nextcloud page and a knowledge-base article on how to order. Between them you get the full purchase flow, which is more than most providers publish.

| Item | What DANIAN publishes | Why it matters |
| --- | --- | --- |
| Starting price | €9/month, fully managed | An entry price per instance, not per user |
| Included | Installation, updates, backups, SSL, monitoring, security, support | The work you'd otherwise do on PHP, the database and Redis |
| Address | Free DANIAN URL, or your own domain/subdomain | Own domain is an order-time option, not an upgrade tier you must reach |
| Region | Chosen at order; the app sits in that datacenter | Relevant if data location is a compliance question |
| Trial | A free trial is offered; length isn't stated | Test sync clients and sharing before paying |
| Billing | Portal shows plan, disk, region, public IP and total cost per month per app | One monthly charge per app, no per-seat field in the flow |
| Not published | Tier limits, disk sizes, backup retention, whether the €9 plan includes admin rights, VAT treatment | Ask these four before you pay |

The order flow itself is worth knowing because it tells you what you're buying: log into the portal, choose Manage Apps → Add an App → Nextcloud, pick the service region, then pick either the free DANIAN address or your own domain. If you enter your own domain, an automated email follows with the DNS details. You get credentials, IP, plan and monthly charge in the portal once the app shows as delivered.

👉 [Check the €9/month entry plan and the current disk options](https://danian.co/nextcloud?atp=appstack)

## Three pricing models, three very different bills

This is where most comparisons go wrong. Per-user pricing and per-instance pricing produce wildly different numbers depending on team size, and a "cheap" plan can be the expensive one once you add the setup fee and the missing features.

| Model | Verified example | Entry price | What you get | Watch for |
| --- | --- | --- | --- | --- |
| Per instance | DANIAN | €9/month | Managed Nextcloud, backups, SSL, monitoring, support, region choice | Tier limits and backup retention aren't published |
| Per instance + setup fee | SaaS Web (Germany) | €25/month + €25 setup; Premium €75/month + €150 setup | Standard: shared instance, provider domain only, no admin, no Talk, no OnlyOffice, 7-day backups. Premium: own VM, admin rights, one own domain, 14-day backups, 2 cores/4 GB RAM/50 GB NVMe | The cheap tier removes admin rights and your own domain |
| Per instance, sized by users | CloudHosting.lv (Riga) | €25/month for 5 users; €21.25/month on a 12-month term; 200-user Enterprise €1,588 | Separate virtual server, Nextcloud Office included, daily backups kept 7 days, free migration | Net prices, 21% VAT added; support weekdays 9:00–17:00 only |
| Per user | MassiveGRID | $5.90 / $12.90 / $19.90 per user per month; dedicated from $15.22 per user per month billed annually | Hub apps, 100 GB per user on Starter, 1 TB on the others, up to 50 users self-service online | Dedicated instances start at 100 users |
| Per storage, no user cap | NETZFABRIK (Frankfurt) | No list price in the published page text | Dedicated resources, full admin, unlimited user count, Talk/Office configured on request | Pricing and backup retention are agreed per contract |

**Ten people, three price tags.** DANIAN's published entry price works out to **€108 a year** at €9/month. SaaS Web's Standard plan is **€325 in year one** (€25 × 12 + €25 setup). MassiveGRID's Starter plan for ten users is **$59/month, or $708 a year**. Those are calculations from published prices, not quotes, and they don't buy identical things: the €9 plan is an entry configuration, while the $5.90 plan includes 100 GB per user and Talk on every tier.

That gap is the whole argument for checking the pricing model first. A ten-person team on per-user pricing pays roughly six times what a per-instance entry plan costs, before anyone has added storage or an Office licence.

## The setup fee, the VAT and the annual discount

Three line items separate the advertised price from the invoice.

**Setup fees are real and one-off.** SaaS Web charges €25 on Standard and €150 on Premium. On Standard that's a 8% surcharge in year one and nothing afterwards, which makes the first-year figure (€325) the only honest comparison against a provider with no setup fee. DANIAN's documented order flow doesn't include a setup-fee step, but confirm on the order screen before paying.

**VAT depends on where you are.** CloudHosting.lv publishes net prices and adds 21% Latvian VAT where applicable, which turns €25 into €30.25 for a consumer. If you're a VAT-registered business in another EU country, reverse-charge rules usually apply. Check this before comparing a gross price against a net one.

**Annual prepay saves 15% and costs you flexibility.** CloudHosting.lv's 5-user plan drops from €25 to €21.25/month on a 12-month term, a saving of €45 a year. The trade is a 12-month commitment, versus SaaS Web's monthly contracts cancellable with two weeks' notice to month-end.

At the other end, MassiveGRID's dedicated instances start at 100 users billed annually. At $15.22 per user per month, the minimum commitment works out to roughly **$18,264 a year**, a computed figure the page doesn't state directly but which follows from its own terms.

## What the cheapest tier usually drops

Entry plans in this market are not smaller versions of the same product. They're different products with the same name.

**Admin rights.** SaaS Web's Standard plan gives you no Nextcloud admin account at all. You can't install apps, change theming or manage the instance. Premium, at €75/month, is where the admin account appears. NETZFABRIK goes the other way and hands over full admin access without artificial limits. If you plan to install apps from the Nextcloud App Store, this single line decides which plan you buy.

**Your own domain.** SaaS Web Standard runs on a provider domain only. CloudHosting.lv switches you to your own domain on request by adding one DNS record. DANIAN lets you choose a free address or your own domain at order time.

**Talk and online Office.** SaaS Web Standard includes neither. Premium adds Talk for small groups and OnlyOffice as an option billed by user count. IONOS sells Collabora Online as an add-on priced by the number of Collabora users, expandable later. NETZFABRIK configures Talk, OnlyOffice or Collabora on request with licensing agreed separately. CloudHosting.lv is the exception: Nextcloud Office, built on Collabora, is in every plan and runs on the same server as your files.

**Backup retention.** Seven days on SaaS Web Standard and on every CloudHosting.lv plan, fourteen days on SaaS Web Premium, and contract-defined at NETZFABRIK. Seven days means a file deleted eight days ago is gone. If your team is the type that notices a missing folder three weeks later, this number matters more than the price difference.

**Branding.** CloudHosting.lv states plainly that the desktop and mobile apps keep the Nextcloud name and icon on every plan, including Enterprise, because white-label apps come with Nextcloud GmbH's own Enterprise subscription. You can change the logo, colours and login background inside the web interface, but not the app your staff install on their phones.

## Which configuration fits

**3–5 people, files and sync only.** You need storage, sharing, calendar and contacts. You don't need Talk or browser editing. Take the cheapest entry plan available and skip the setup fee if you can. DANIAN's €9/month with a free address is the lowest entry point here, and the trial covers the migration test.

**You need your own domain and an admin account.** Check both explicitly. At SaaS Web that combination means Premium at €75/month plus €150 setup. At CloudHosting.lv it's a DNS record and a request. At DANIAN it's an option during ordering. If the plan page doesn't say "admin", assume you don't get one.

**You need Talk plus real-time document editing.** Budget for licensing, because Office is normally a per-user add-on. Compare the total per-user cost against a plan that bundles Nextcloud Office, and remember that Talk without a signalling server is fine for small groups only.

**100+ users needing their own compliance boundary.** Per-user shared platforms stop making sense and dedicated instances start. MassiveGRID's dedicated tier requires 100 users minimum, billed annually. Storage-based providers size the server to your data and don't cap user numbers, which usually works out better at that scale.

## Migration: what actually moves, and what you rebuild

Every provider says migration is supported. Fewer say what doesn't transfer.

Google Workspace exports go through Google Takeout. Google Docs arrive as Word, Excel and PowerPoint files, so live co-editing links break and formatting needs a pass. Calendars and contacts export as iCalendar and vCard files and import cleanly.

Shared links do not migrate. Every public link your team has ever sent out has to be recreated on the new instance, which is why it's worth setting a cut-off date and telling everyone that from that morning, files live in Nextcloud only.

Permissions need review. CloudHosting.lv says it recreates sharing settings where possible and warns that some permissions need manual checking, because sharing models differ between platforms. Budget an afternoon for a 20-person team.

Free migration is not universal. CloudHosting.lv includes it on every plan. SaaS Web and NETZFABRIK describe assisting or supporting the move without promising it costs nothing. Ask before you assume.

👉 [See the step-by-step order flow, including the own-domain path](https://danian.co/kb/how-to-order-nextcloud?atp=appstack)

## Questions that decide the purchase

**How long are backups kept?**
Seven days on CloudHosting.lv and on SaaS Web Standard, fourteen on SaaS Web Premium, negotiated at NETZFABRIK, and not published for DANIAN's entry plan. Ask for the retention window in writing; it determines how far back you can recover.

**Can I use my own domain?**
Usually yes, sometimes only above the entry tier. SaaS Web Standard can't. Everywhere else it's a DNS record or an order-time field. CloudHosting.lv issues an HTTPS address immediately and moves you to your own domain on request.

**Is support really 24/7?**
Rarely for general questions. CloudHosting.lv's engineers answer on working days from 9:00 to 17:00 Riga time, with 24/7 monitoring. NETZFABRIK runs a 24/7 on-call phone line for P1 outages while routine tickets follow P1–P4 priorities. MassiveGRID lists 24x7 support as a plan option.

**Is the 99.9% uptime figure contractual?**
At CloudHosting.lv it is explicitly a target, not a penalty clause, and each plan runs on a single server. If you need availability written into an agreement, ask for terms in the offer. Redundancy beyond one server is a separate conversation.

**How do I leave later?**
Nextcloud stores files as files and exposes WebDAV, CalDAV, CardDAV and IMAP, so you can pull data out with standard tools. Providers that assist migration in also assist migration out. Keep your domain in your own registrar account so switching is a DNS change.

**Who updates the apps I install?**
Not always the provider. IONOS maintains the operating system, firewall and SSL certificate, but you update the Nextcloud apps you've chosen. CloudHosting.lv disables an app automatically if no compatible version exists for the Nextcloud release it has approved. Plan for someone to own that.

## The short version

Match the pricing model to your headcount first. Under ten people with basic needs, per-instance pricing wins by a wide margin, and DANIAN's **€9/month** with included backups, SSL, monitoring and support is the cheapest managed entry point in this comparison. Between ten and fifty people, price both a per-instance plan and a per-user plan before deciding, because the crossover is steep. Past a hundred users with compliance requirements, dedicated instances priced per user annually or per storage are the realistic options.

Two things to confirm before you enter card details: whether a one-off setup fee applies, and whether the quoted price includes VAT and what contract term you're agreeing to. Neither is cosmetic. A €25 setup fee and 21% VAT turn a €25 plan into a €55 first month.

👉 [Deploy managed Nextcloud from €9/month and test it on the free trial](https://danian.co/nextcloud?atp=appstack)
