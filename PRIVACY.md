# Privacy Policy

**InvoiceQuick** — an offline invoicing app for Android

- **App name:** InvoiceQuick
- **Package name:** `com.invoicequick.app`
- **Developer:** Huzail Imran
- **Contact:** huzailimran6688@gmail.com
- **Effective date:** 6 December 2026
- **Last updated:** 6 December 2026

---

## The short version

InvoiceQuick stores your invoices, clients and business details **on your phone**.
There is no account, no sign-up and no server belonging to the developer. Your
invoices are never uploaded to us, and we cannot see them.

The app contains **no advertising, no analytics, no trackers and no crash
reporting**. The only time the app uses the internet is when you explicitly ask
it to use the optional AI feature with a key you supply yourself.

---

## 1. Who we are

InvoiceQuick is an independent app developed by Huzail Imran. In the sense of
app-store privacy requirements, the developer acts as the **data controller** for
the app, but the practical position is simpler: the app is designed so that the
developer never receives your data at all.

If you have a privacy question, contact **huzailimran6688@gmail.com**.

---

## 2. What the app stores, and where

Everything the app saves is written to the app's **private storage on your own
device** (Android app-private storage). It is not transmitted anywhere.

**Business profile (you enter this):**

- Business name and optional tagline
- Address, phone number, email address and website
- Optional tax / VAT / GST registration number
- Optional business logo that you upload
- Currency, default tax rate and tax label
- Invoice and estimate number prefixes
- Default note and payment details
- Your chosen invoice template design

**Client records (you enter these):**

- Client name, email, phone and billing address
- Optional client tax number
- A private note about the client

**Documents (invoices and estimates):**

- Invoice number, issue date and due date
- Line items, quantities, rates and per-line tax
- Discounts, deposit percentages and purchase-order references
- Notes and payment details
- Status (draft, sent, partial, paid) and payment history: amounts, dates,
  payment method and reference
- Recurring-invoice schedules

This data is created by you, for your own record-keeping. It may contain
personal data about **your clients**, and you are responsible for having a lawful
basis to hold and process it, just as you would be for any paper invoice file.

**Where it lives:** in the app's own storage area. Other apps cannot read it.
Uninstalling InvoiceQuick deletes it. You can also erase it at any time with
**Settings → Delete all data**.

---

## 3. What we do not collect

We want to be explicit, because most apps do these things:

- **No account or login.** We never receive your name or email.
- **No cloud sync or backup.** Nothing is uploaded to the developer.
- **No analytics or telemetry.** No usage events, screens or sessions are reported.
- **No advertising.** The app contains no advertising SDK. No advertising
  identifier (GAID) is read or transmitted.
- **No crash reporting.** No stack traces or diagnostic data leave your device.
- **No location, contacts, microphone, camera or photo-library access.**
- **No third-party trackers, pixels or social SDKs.**

---

## 4. Permissions the app requests

InvoiceQuick declares a single Android permission:

| Permission | Why |
|---|---|
| `INTERNET` | Used **only** for the optional AI feature described in section 5. The app works fully offline without it. |

The app does **not** request access to your storage, location, contacts, camera
or microphone. When you choose a logo, Android's system file picker hands the
app only the single image you selected.

---

## 5. Optional AI features (bring your own key)

Settings includes an optional AI assistant that can draft line-item wording and
payment reminders. It is **off by default** and does nothing until you add your
own API key.

If — and only if — you add a key and tap an AI action:

- The app sends your **prompt text** (a short description of the work, or the
  invoice details needed for a reminder) and your **API key** directly from your
device to the AI provider you chose.
- The request goes **from your device to that provider**. It is not routed
  through, or visible to, the developer.
- The provider is one of:
  - **Google Gemini** — `generativelanguage.googleapis.com`
  - **Groq** — `api.groq.com`
  - **OpenAI or an OpenAI-compatible endpoint** that you enter yourself

Your API key is stored **only on your device**. It is removed if you tap
“Remove key”, uninstall the app, or delete app data. Each provider processes
that request under **its own privacy policy and terms**, which we recommend you
read before enabling the feature.

No AI request is ever made automatically or in the background. If you never add
a key, the app makes **no network requests at all**.

---

## 6. Sharing documents

When you tap **Share PDF**, the app generates the PDF **on your device** and
hands it to Android's system share sheet, or saves it where you choose. You pick
the destination — email, messaging app, cloud drive or local storage. The
developer is not involved and receives no copy.

The same applies to:

- **Export** — writes a JSON backup file to a location you choose.
- **Restore / Import** — reads a file you choose. Nothing is uploaded.
- **Template export** — writes a template file you choose.

The content of anything you share is then governed by the app or service you
shared it with.

---

## 7. Device backups

If you have Google's Android backup service enabled on your phone, Android may
include app data in your device backup, under **Google's** terms and privacy
policy. This is an operating-system feature, not something InvoiceQuick controls
or receives. You can disable it in your device settings.

---

## 8. Data retention and deletion

There is nothing for us to retain, because we never receive your data.

On your device, data stays until **you** delete it:

- Delete an individual invoice, estimate or client inside the app.
- **Settings → Delete all data** erases everything the app stores.
- Uninstalling the app removes its private storage.

Because there is no server-side copy, deletion is immediate and permanent. Keep
an exported backup if you want a copy.

---

## 9. Security

Your data is protected by Android's app sandbox, which prevents other
applications from reading InvoiceQuick's private storage. On modern Android,
device storage is encrypted at rest and protected by your screen lock.

Your business logo is downscaled and stored as image data inside the app's own
storage. Your AI key, if you add one, is stored in the same private storage. We
recommend keeping a screen lock enabled and keeping your device updated.

No method of storage is perfectly secure, but because nothing is transmitted to
the developer, there is no developer-side database that could be breached.

---

## 10. Children

InvoiceQuick is a business tool intended for adults. It is not directed at
children and does not knowingly collect information from anyone, of any age.

---

## 11. Your rights

Privacy laws such as the GDPR and CCPA give you rights to access, correct,
export and delete your personal data. Because we hold none of your data, you
exercise these rights directly:

- **Access / portability** — use **Settings → Export** to obtain a JSON copy of
  everything the app stores.
- **Rectification** — edit any record in the app at any time.
- **Erasure** — delete individual records, or use **Settings → Delete all data**.

If you believe your data has reached us somehow, contact
**huzailimran6688@gmail.com** and we will investigate and respond.

---

## 12. International transfers

We do not transfer your data internationally, because we do not collect it. If
you enable the AI feature, the provider you selected may process your request in
another country under its own policy.

---

## 13. Third-party services

InvoiceQuick itself bundles no third-party analytics or advertising services.
The only external services involved are:

| Service | When | Governed by |
|---|---|---|
| Google Gemini | Only if you add a Gemini key and use an AI action | Google's privacy policy |
| Groq | Only if you add a Groq key and use an AI action | Groq's privacy policy |
| OpenAI / compatible endpoint | Only if you add such a key and use an AI action | That provider's policy |
| Google Play | App distribution and, if enabled, device backup | Google's privacy policy |

---

## 14. Changes to this policy

If this policy changes, the updated version will be published in this repository
with a new “Last updated” date, and material changes will be noted in the app's
release notes. Continued use of the app after an update means you accept the
revised policy.

---

## 15. Contact

Questions, corrections or privacy requests:

**Huzail Imran**
Email: **huzailimran6688@gmail.com**

---

### Summary table

| Question | Answer |
|---|---|
| Do you collect personal data? | No |
| Do you have a server? | No |
| Are there ads? | No |
| Is there analytics or tracking? | No |
| Does it work offline? | Yes, entirely |
| What needs internet? | Only the optional AI feature, if you add your own key |
| Can I delete my data? | Yes — in the app, or by uninstalling |
| Do you share data with third parties? | Only if you choose to use the AI feature |
