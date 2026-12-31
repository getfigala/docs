---
description: How to pay for a Figala plan: the cards and wallets we take, the countries where paid plans are sold, the currency, the tax, and what to do when a payment fails. The free plan needs no card.
updated: 2026-12-31
---

# Paying for Figala

The [free plan](https://figala.dev/pricing.md) needs no card. A paid plan starts at the checkout in the dashboard, where you see the total before you order.

| | |
|---|---|
| **Cards** | Visa, Mastercard, American Express, UnionPay, JCB, Discover and Diners Club, credit or debit |
| **Wallets** | Apple Pay, Google Pay |
| **Bank account** | SEPA Direct Debit, for prices in euros |
| **Currency** | euros in Europe, including the United Kingdom; everywhere else the same number in US dollars |
| **Not taken** | Alipay, WeChat Pay, bank transfer |

You give the card on Stripe's page; we never see its number. The plan renews from the same card every month or every year, until you cancel it.

## If an agent works for you

An agent cannot pay. When something needs a paid plan, such as your own domain, it gets a link (`checkout_url`) and passes it to you. Open it, sign in, fill in
the billing details, and give the card on the next page. The project switches to the paid plan when the payment goes through; there is nothing to deploy again. The app and
its database restart once at that moment to get the resources of the new plan, so the app can be away for some seconds.

## Countries

Individuals and businesses can order from these countries and regions:

- **European Union:** Austria, Belgium, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden
- **Rest of Europe:** Iceland, Liechtenstein, Norway, Switzerland, Ukraine, United Kingdom
- **Asia:** Cambodia, China, Hong Kong, Indonesia, Japan, Kuwait, Malaysia, Nepal, Qatar, Singapore, Sri Lanka, Thailand
- **Americas:** Argentina, Canada, Colombia, Ecuador, United States
- **Africa and Oceania:** Australia, New Zealand, South Africa

Only registered businesses can order from the next eight countries. The checkout asks for the tax number of the business, and the number stands on the invoices:

| Country | Tax number in the order | Format |
|---|---|---|
| Bangladesh | Business Identification Number (BIN) | `123456789-0123` |
| Chile | Company RUT | `76.123.456-0` |
| India | GSTIN | `29ABCDE1234F1ZW` |
| Saudi Arabia | VAT number | `300123456700003` |
| Serbia | PIB | `101234569` |
| South Korea | Business registration number | `123-45-67891` |
| Türkiye | Tax number (VKN) | `1234567890` |
| United Arab Emirates | Tax Registration Number (TRN) | `100123456700003` |

An individual there can use the free plan.

Is your country not on the list? Write to **support@figala.dev**. We open a country once we know its tax rules.

## UnionPay

Type in the number of your UnionPay card on Stripe's page, and approve the payment in the window of your bank if it asks. The card has to allow online payments
in US dollars. A UnionPay card inside Apple Pay cannot be saved for the next month, so it does not work for a plan: enter the card number instead.

## Cards from India

Banks in India ask the cardholder to approve every charge from a company abroad, so a plan cannot renew there on its own. You approve the first payment right after the order.
At each renewal we email you a link: open it and approve the payment in the window of your bank within 14 days, and your app keeps running. With yearly billing this comes up once a year.

## Tax

Prices are net. In the European Union and the United Kingdom the checkout adds the VAT of your country; a business in the EU with a valid VAT ID pays without it.
Everywhere else we do not collect tax: you pay the net price, and any local tax on it is yours to declare. Every payment comes with a PDF invoice.

## If a payment fails

We email you, and the Billing page in the dashboard shows what is unpaid. There you can pay again or give another card. Banks often block the first payment to a company abroad:
allow it in your bank's app, or ask your bank, then press **Pay again**.
