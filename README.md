# BIN/IP Lookup Checker Scraper
> A practical BIN lookup tool that combines card metadata with IP intelligence to assess transaction risk. It helps teams quickly understand where a card comes from, how it’s issued, and whether a transaction looks trustworthy. Built for accuracy, speed, and real-world fraud analysis workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>bin-ip-lookup-checker</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a structured way to look up Bank Identification Numbers (BINs) and optionally cross-check them against IP address data.
It solves the common problem of limited transaction context by enriching BIN data with geographic and network signals.
It’s designed for developers, analysts, and online merchants who need reliable transaction insights without guesswork.

### Transaction Risk Context
- Retrieves detailed card scheme, issuer, and country information from a BIN
- Enhances results by correlating BIN data with client IP metadata
- Produces consistent, machine-readable output for automation
- Scales well for high-volume transaction analysis

## Features
| Feature | Description |
|----------|-------------|
| BIN lookup | Returns scheme, type, issuer, tier, and country details for a card BIN. |
| IP enrichment | Adds location, network, and timezone data when an IP address is provided. |
| Risk context | Enables informed fraud assessment by combining card and network signals. |
| Structured output | Delivers clean datasets ready for storage, analysis, or export. |
| Flexible usage | Works with BIN-only inputs or BIN plus IP for deeper insight. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| BIN.Status | Indicates whether the BIN lookup was successful. |
| BIN.Scheme | Card network such as Visa or Mastercard. |
| BIN.Type | Card type, for example credit or debit. |
| BIN.Issuer | Financial institution that issued the card. |
| BIN.CardTier | Card tier such as Platinum or Gold. |
| BIN.Country | ISO country codes, name, and region. |
| BIN.Luhn | Indicates whether the card number passes Luhn validation. |
| IP.ip | The provided IP address. |
| IP.city | City associated with the IP. |
| IP.region | Region or state associated with the IP. |
| IP.country | Country code derived from the IP. |
| IP.org | Network organization or ISP. |
| IP.timezone | Timezone associated with the IP location. |

---
## Example Output

    [
      {
        "BIN": {
          "Status": "SUCCESS",
          "Scheme": "MASTERCARD",
          "Type": "CREDIT",
          "Issuer": "COMMONWEALTH BANK OF AUSTRALIA",
          "CardTier": "PLATINUM MASTERCARD",
          "Country": {
            "A2": "AU",
            "A3": "AUS",
            "N3": "036",
            "ISD": "61",
            "Name": "Australia",
            "Cont": "Oceania"
          },
          "Luhn": true
        },
        "IP": {
          "ip": "8.8.8.8",
          "hostname": "dns.google",
          "anycast": true,
          "city": "Mountain View",
          "region": "California",
          "country": "US",
          "loc": "37.4056,-122.0775",
          "org": "AS15169 Google LLC",
          "postal": "94043",
          "timezone": "America/Los_Angeles"
        }
      }
    ]

---
## Directory Structure Tree

    BIN/IP Lookup Checker )/
    ├── src/
    │   ├── main.py
    │   ├── services/
    │   │   ├── bin_lookup.py
    │   │   ├── ip_lookup.py
    │   │   └── risk_scoring.py
    │   ├── utils/
    │   │   ├── validators.py
    │   │   └── formatters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Online merchants** use it to evaluate card transactions, so they can reduce fraud-related losses.
- **Payment analysts** use it to enrich transaction logs, so they can spot suspicious patterns faster.
- **Risk teams** use it to automate BIN and IP checks, so they can scale reviews without manual effort.
- **Developers** use it to integrate card intelligence into systems, so they can build safer payment flows.

---
## FAQs
**Can I use the tool with only a BIN number?**
Yes. Submitting just a BIN returns full card metadata including scheme, issuer, tier, and country.

**What additional value does providing an IP address add?**
The IP allows geographic and network correlation, giving more context and helping estimate transaction risk.

**Is the output suitable for data pipelines?**
Absolutely. The structured JSON output is designed for storage, transformation, and downstream analytics.

**Does it support large-scale usage?**
Yes. The design assumes repeated and high-volume lookups with consistent performance.

---
### Performance Benchmarks and Results

**Primary Metric:** Average lookup completion within a few hundred milliseconds per request.

**Reliability Metric:** Consistent success rate across valid BIN inputs with stable enrichment results.

**Efficiency Metric:** Handles high request throughput with minimal processing overhead.

**Quality Metric:** High data completeness due to extensive BIN coverage and accurate IP metadata.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
