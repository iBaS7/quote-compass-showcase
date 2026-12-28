<p align="center"><a href="https://quotecompass5574.pinet.com"><img src="assets/cover.png" alt="Quote Compass: got several quotes? Pick the right one." width="620"></a></p>

<h1 align="center">Quote Compass</h1>

<p align="center"><b>The cheapest quote is not always the best one. Quote Compass shows which one is, and why.</b></p>

<p align="center">
<a href="https://quotecompass5574.pinet.com"><b>Open the app</b></a> (<code>quotecompass5574.pinet.com</code> in Pi Browser) &nbsp;·&nbsp;
<a href="https://youtu.be/qokISeMGX5A"><b>Watch the demo</b></a> (2:57) &nbsp;·&nbsp;
<a href="https://www.youtube.com/shorts/iEn5WVFko30"><b>15-second Short</b></a> &nbsp;·&nbsp;
<a href="#türkçe">Türkçe</a>
</p>

## See it working

<p align="center"><a href="https://youtu.be/qokISeMGX5A"><img src="assets/video.jpg" alt="Watch the Quote Compass demo on YouTube, 2:57" width="720"></a></p>

## The problem

Three suppliers answer. One is cheap but slow, one wants the money up front, one quotes in another currency. Many people compare them in their head or in a spreadsheet they build again every time, and a year later nobody remembers why that supplier won.

## What it does

| | |
|---|---|
| **Compares fairly** | Every quote keeps its own currency: 40 of them, including Pi. Each one gets a score out of 100 |
| **Follows your priorities** | Cost, delivery, time to pay and quality. You set what matters most, for one purchase or for all |
| **Explains itself** | Every score opens up and shows how it was worked out |
| **Remembers** | What you bought, from whom and for how much, with every supplier in one ranked list |
| **Reports** | One purchase or the whole history, as text for a message or as a table for Excel |
| **Hands over** | Importing? Copy the quote and paste it into Landed Cost Desk to add duty, taxes and transport |

![Four screens: the comparison, the weights, the supplier list and the history report](assets/screens.png)

<sub>All names and amounts in the pictures are made up.</sub>

![Four more screens: entering quotes, a purchase report, the result and the history](assets/screens-2.png)

## How it feels to use

```mermaid
flowchart LR
  A[Enter the quotes] --> B[Set what matters]
  B --> C[See the scores]
  C --> D[Choose a seller]
  D --> E[History and reports]
  C -. buying from abroad .-> F[Landed Cost Desk]
```

## Built with

- HTML, CSS and JavaScript, without a framework, made for the phone first
- Serverless backend and database on Cloudflare
- Pi Network: sign-in and payments with the Pi SDK. The user confirms every payment in the Pi wallet
- English, Türkçe, 한국어, 简体中文, Tiếng Việt, each one tested automatically in a real browser at phone size

The first analysis and its report are free. After that, analyses are sold in packs, with no subscription.

## Status

Live on Pi Mainnet. Submitted to the Pi Next hackathon; the result is pending.

**28 December 2026:** the launch posts of all three apps were near the top of the "Hot" feed on Fireside, the social app of the Pi community: Landed Cost Desk 1st, Quote Compass 2nd, Procurement & Supply Chain Terms 4th (seen at 01:57, Türkiye time; the order changes through the day).

## One toolkit, three questions

![The buttons at the end of each app that open the other two](assets/three-apps.png)

Each app ends with a button to the other two. They are separate apps, each with its own sign-in and pricing.

- **Quote Compass**: which quote is the better deal? (this one)
- [Procurement & Supply Chain Terms](https://github.com/iBaS7/supply-chain-terms-showcase): what does my supplier call it?
- [Landed Cost Desk](https://github.com/iBaS7/landed-cost-desk-showcase): what will it cost at my door?

## Source code

Source code is private. All rights reserved. Access is granted only with the owner's permission; request it by [opening an issue in this repository](https://github.com/iBaS7/quote-compass-showcase/issues/new?title=Access%20request).

This repository is a showcase: it holds this page and its pictures, nothing else.

## Türkçe

Birden çok teklif aldığınızda hangisinin size daha uygun olduğunu 100 üzerinden puanla gösteren bir Pi Browser uygulaması. Teklifler kendi para biriminde kalır (Pi dahil 40 para birimi), neyin önemli olduğuna siz karar verirsiniz, her puanın nasıl çıktığını görürsünüz. Alımlarınız ve tedarikçileriniz geçmişte saklanır, raporu metin veya Excel tablosu olarak kopyalanır. İlk analiz ücretsizdir. Kaynak kod gizlidir; görmek isteyenler bu depoda konu (issue) açarak izin isteyebilir.

---

Designed by [Dr. Ali İbrahim Balın](https://ibas7.github.io/), a procurement and supply chain professional, and developed with AI coding assistants. Independent app, not made by the Pi Core Team. Pi is a trademark of PI Community Company.
