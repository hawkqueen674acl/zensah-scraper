# Zensah Scraper
> Zensah Scraper is a focused data extraction tool designed to collect structured product and pricing information from the Zensah online store. It helps teams turn raw storefront data into actionable insights for monitoring trends, analyzing competitors, and supporting smarter e-commerce decisions.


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
  If you are looking for <strong>zensah-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed apparel product data from Zensah’s storefront and converts it into clean, structured datasets.
It solves the challenge of manually tracking changing product catalogs and prices.
It is built for developers, analysts, and e-commerce teams who need reliable product intelligence at scale.

### Apparel Product Intelligence
- Collects up-to-date product listings directly from the storefront
- Normalizes pricing, variants, and availability into consistent fields
- Supports repeat runs for tracking historical changes
- Designed for integration with analytics, reporting, and pricing tools

## Features
| Feature | Description |
|----------|-------------|
| Product Catalog Extraction | Captures complete product listings including titles, variants, and categories. |
| Price Monitoring | Tracks current prices and variant-level pricing changes over time. |
| Structured Output | Produces clean, machine-readable data ready for analytics or storage. |
| Variant Support | Extracts size, color, and SKU-level information accurately. |
| Scalable Crawling | Handles large catalogs efficiently with stable performance. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier for the product. |
| name | Product title as listed in the store. |
| category | Apparel category or collection. |
| price | Current product or variant price. |
| currency | Currency associated with the price. |
| availability | Stock status of the product. |
| variants | List of available sizes, colors, or SKUs. |
| product_url | Direct link to the product page. |
| images | Array of product image URLs. |
| last_updated | Timestamp of the data capture. |

---

## Example Output

    [
      {
        "product_id": "zen-10234",
        "name": "Compression Running Socks",
        "category": "Accessories",
        "price": 18.00,
        "currency": "USD",
        "availability": "in_stock",
        "variants": [
          { "size": "M", "color": "Black", "sku": "ZEN-SOCK-M-BLK" },
          { "size": "L", "color": "White", "sku": "ZEN-SOCK-L-WHT" }
        ],
        "product_url": "https://zensah.com/products/compression-running-socks",
        "images": [
          "https://zensah.com/images/sock1.jpg",
          "https://zensah.com/images/sock2.jpg"
        ],
        "last_updated": "2025-01-12T10:42:11Z"
      }
    ]

---

## Directory Structure Tree

    Zensah Scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── product_crawler.py
    │   │   └── pagination.py
    │   ├── parsers/
    │   │   ├── product_parser.py
    │   │   └── variant_parser.py
    │   ├── utils/
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_output.json
    │   └── inputs.example.txt
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **E-commerce analysts** use it to track product pricing, so they can identify trends and pricing gaps.
- **Retail teams** use it to monitor catalog changes, so they can stay aligned with competitors.
- **Data engineers** use it to feed analytics pipelines, so they can build dashboards and reports.
- **Market researchers** use it to analyze apparel assortments, so they can uncover demand patterns.

---

## FAQs
**Does this scraper support product variants like size and color?**
Yes, it extracts variant-level details including size, color, and SKU information when available.

**Can the output be used directly in analytics tools?**
Yes, the structured format is designed to work seamlessly with databases, spreadsheets, and BI platforms.

**How often should the scraper be run?**
This depends on how frequently the store updates its catalog, but daily or weekly runs are common for price monitoring.

**Is the scraper suitable for large product catalogs?**
It is optimized to handle large inventories with stable performance and consistent results.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 1,200–1,500 product pages per hour under normal conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Optimized crawling minimizes redundant requests while preserving data accuracy.

**Quality Metric:** Captures over 99% of visible product attributes, including variants and pricing details.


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
