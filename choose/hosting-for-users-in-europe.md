---
description: Where to put an app and its Postgres when the users are in Europe: the EU regions of eleven platforms, which ones start outside the EU by default, where backups go, and what GDPR asks of a company outside the EU.
updated: 2026-12-31
nav: Hosting for users in Europe
---

# Where to host an app for users in Europe

**Short answer.** Put the app and its database in the same city: Frankfurt, Amsterdam, Paris or Nuremberg. For a small team Render (Frankfurt), Railway (Amsterdam),
DigitalOcean (Amsterdam, Frankfurt) and Figala (Nuremberg) run both in one place. AWS and Google Cloud have the most
regions and the most work. Check the region before the first deployment, because some platforms, such as Vercel, start in the United States unless you change it, and a database rarely moves
later. If the company behind the platform has to be European as well, the list is in
[European app hosting](european-app-hosting.md).

This page is written by Figala. The facts about the others come from their own pages, read on 31 December 2026 and listed
under [Sources](sources.md#hosting-for-users-in-europe). It explains rules in plain words and is not legal advice.

## Regions in the EU

| Platform | EU regions for the app | Postgres | Without a choice you get |
|---|---|---|---|
| **Figala** | Nuremberg | in the same place | Nuremberg; there is no other region |
| **Render** | Frankfurt | Frankfurt | Oregon, in a Blueprint file |
| **Railway** | Amsterdam | next to its service | the region set in your account |
| **DigitalOcean** App Platform | Amsterdam, Frankfurt | Amsterdam, Frankfurt | not found |
| **Fly.io** | Frankfurt for new apps; Amsterdam, Paris and Stockholm close in 2027 | Frankfurt | the fastest one for you |
| **Vercel** | Frankfurt, Paris, Dublin, Stockholm | a partner's; you choose its region | Washington, D.C. |
| **Cloudflare** | runs near the visitor | D1 (SQLite) can be fixed to the EU, only when you create it | near the place you created it from |
| **Supabase** | no app server | Ireland, Paris, Frankfurt, Stockholm | "Europe" can also mean London or Zurich |
| **Neon** | functions only, in Frankfurt | Frankfurt | cannot be changed after you create the project |
| **AWS** | Frankfurt, Ireland, Milan, Paris, Spain, Stockholm | the same | not found |
| **Google Cloud** | Belgium, Frankfurt, Netherlands, Paris, Berlin, Milan, Madrid, Warsaw and more | in European regions, Frankfurt among them | not found |

London and Zurich are in Europe and outside the EU. The EU has decided that both countries protect data well enough, so data may go there without
extra steps.

## The database decides the speed

A page often asks the database several times. If the app is in Frankfurt and the database in Virginia, each question crosses the Atlantic and back. So:

1. Choose the region of the database first.
2. Put the app into the same region, best on the same platform.
3. Only then think about a network that caches pages near the visitor.

For visitors all over Europe one place in the middle is enough for most apps. A second region is worth the work when you also have many visitors on another
continent.

## Where the backups are

The region of the database is not always the region of its backups.

| Platform | What it says |
|---|---|
| **Figala** | in the EU jurisdiction of Cloudflare R2; restore to any minute of 14 days on Pro |
| **Render** | in the region of the database |
| **Google Cloud SQL** | in the multi-region closest to the instance, unless you choose one |
| **AWS RDS** | in Amazon S3, kept 1 to 35 days as you set it |
| **Vercel, Railway, Fly.io, DigitalOcean, Neon, Supabase** | we did not find the place on their pages: ask |

## If your company is outside the EU

- **GDPR can apply to you.** It covers a company anywhere that offers goods or services to people in the EU, paid or free, or that watches their behaviour there.
  A server in Frankfurt does not change that, and a server in Singapore does not free you from it.
- **You may need a representative in the EU.** Article 27 asks for one. The exception is for processing that is occasional, has no sensitive data on a large
  scale and is unlikely to put people at risk. The European Data Protection Board reads "occasional" as outside your normal business, so a running app seldom fits it.
- **You need a contract with the platform.** It is called a data processing agreement. Figala's is [public](https://figala.dev/legal/dpa), with the list of
  [subprocessors](https://figala.dev/legal/subprocessors). Figala Tech Ltd is a British company; the servers are in Germany.
- **Sending data out of the EU needs a basis.** Switzerland and the United Kingdom are on the EU's list of adequate countries. The United States is on it only for companies
  that take part in the EU-US Data Privacy Framework.

## Which one to take

- **One app, one database, little time:** Render, Railway or Figala. Set the region to Frankfurt or Amsterdam at the first two.
- **A price that does not follow the traffic, with email and restore in it:** Figala, 12 €<!--ar--> a month a project.
- **A site that is mostly static, with visitors everywhere:** Cloudflare or Vercel, with the database in Frankfurt.
- **Many services, audits, special certificates:** AWS or Google Cloud.
- **No American company in the path of the data:** Figala does not fit: Cloudflare stands in front of the apps and stores the backups. Ask Scalingo, or
  Clever Cloud for Paris, for the list of subprocessors.

## Questions

### Is Frankfurt better than Amsterdam or Paris?

For visitors spread over Europe the difference is small. The same region for app and database matters more.

### Does hosting in the EU make my app GDPR compliant?

No. It answers one question, where the data is. You still need a reason for each piece of data, a privacy notice, contracts, and a way to delete.

## Keep reading

- [European app hosting platforms, compared](european-app-hosting.md)
- [What a small SaaS costs](small-saas-hosting-cost.md)
- [How Figala protects apps](../security.md)
