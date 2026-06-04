[Blossybox Details Spider](https://apify.com/getdataforme/blossybox-details-spider?fpr=data)

## Description

Bloomsybox Details Spider scrapes comprehensive product data from Bloomsybox, including pricing, images, and details, in structured JSON. Ideal for e-commerce analysis, market research, and competitive intelligence....

---

# Bloomsybox Details Spider

The Bloomsybox Details Spider is an Apify Actor designed to scrape detailed product information from Bloomsybox, a popular online flower delivery service. It extracts comprehensive data such as product details, pricing, images, and organizational information in a structured JSON format, making it ideal for e-commerce analysis, market research, and competitive intelligence. This Actor ensures reliable, high-quality data extraction with minimal setup, empowering users to gather insights efficiently.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed product info including name, description, images, pricing, availability, and shipping details from Bloomsybox pages.
- **Structured JSON Output**: Delivers clean, machine-readable data with nested objects for organization, webpage, breadcrumbs, and product specifics.
- **Flexible URL Input**: Accepts multiple URLs for batch processing, allowing users to scrape multiple products in a single run.
- **High Reliability**: Built with robust error handling to manage varying page structures and ensure consistent results.
- **Fast Performance**: Optimized for quick scraping with minimal resource usage, suitable for large-scale data collection.
- **Apify Integration**: Seamlessly integrates with Apify's platform for easy scheduling, monitoring, and data export.
- **No Coding Required**: User-friendly interface for non-technical users to configure and run extractions effortlessly.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | No | A list of URLs to scrape product details from Bloomsybox. Each URL must be a valid HTTP/HTTPS link. | ["[https://www.bloomsybox.com/p/rose-red-hearts-bouquet](https://www.bloomsybox.com/p/rose-red-hearts-bouquet)"] |

## Example Usage

To run the Actor, provide the input parameters in JSON format. Here's an example:

```
{
  "Urls": [
    "https://www.bloomsybox.com/p/rose-red-hearts-bouquet"
  ]
}
```

The Actor will output a JSON array of objects. Example output for the above input:

```
[
  {
    "organization": {
      "name": "BloomsyBox",
      "url": "https://www.bloomsybox.com/",
      "telephone": "+18005180957",
      "logo": "https://www.datocms-assets.com/32926/1597708959-logobloomsy.svg",
      "address": {
        "street": "2200 NW 70th Ave",
        "city": "Miami",
        "region": "FL",
        "postal_code": "33122",
        "country": "US"
      }
    },
    "webpage": {
      "name": "Deep Romance 24 stems",
      "url": "https://www.bloomsybox.com/p/rose-red-hearts-bouquet",
      "language": "en-US"
    },
    "breadcrumbs": [
      {
        "position": 1,
        "name": "Flower Shop",
        "url": "https://www.bloomsybox.com/send-flowers"
      },
      {
        "position": 2,
        "name": "Deep Romance",
        "url": "https://www.bloomsybox.com/p/rose-red-hearts-bouquet"
      }
    ],
    "product": {
      "name": "Deep Romance",
      "url": "https://www.bloomsybox.com/p/rose-red-hearts-bouquet",
      "sku": "BB221-24",
      "description": "Express your love with Rose Red Hearts from BloomsyBox. Enjoy refined flower delivery for anniversaries, Valentine\u2019s Day, and romantic celebrations. Order your heartfelt bouquet online today.",
      "images": [
        "https://www.datocms-assets.com/32926/1756156153-rose-red-hearts24_front.jpg",
        "https://www.datocms-assets.com/32926/1756156679-rose-red-hearts24_lifestyle.jpg",
        "https://www.datocms-assets.com/32926/1756125816-rose-red-hearts24_boxside.jpg",
        "https://www.datocms-assets.com/32926/1687445558-4_bb1125-18_rose-red-hearts_stems.jpg"
      ],
      "brand": "BloomsyBox",
      "offers": {
        "price": "59.99",
        "currency": "USD",
        "availability": "https://schema.org/InStock",
        "condition": "https://schema.org/NewCondition",
        "shipping_price": "16.99",
        "shipping_currency": "USD",
        "shipping_country": "US",
        "transit_days": 1,
        "business_days": [
          "Monday",
          "Tuesday",
          "Wednesday",
          "Thursday",
          "Friday"
        ]
      }
    },
    "actor_id": "9XElhZVHrZYzac4kg",
    "run_id": "2YfZxXtpprI5e5mnK"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather detailed product data to analyze trends in the flower delivery market.
- **Competitive Intelligence**: Compare pricing, descriptions, and availability with competitors.
- **Price Monitoring**: Track price changes and shipping costs for dynamic pricing strategies.
- **Content Aggregation**: Collect product images and descriptions for e-commerce platforms or blogs.
- **Academic Research**: Study consumer behavior in online floral purchases with structured data.
- **Business Automation**: Automate data collection for inventory management or sales forecasting.

## Installation and Usage

1. Search for "Bloomsybox Details Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is a JSON array of objects, each representing a scraped product. Key fields include:

- **organization**: Details about Bloomsybox, such as name, URL, contact info, and address.
- **webpage**: Page metadata like name, URL, and language.
- **breadcrumbs**: Navigation path with positions, names, and URLs.
- **product**: Core product info including name, SKU, description, images, brand, and offers (price, currency, availability, shipping details).
- **actor_id** and **run_id**: Identifiers for the Actor run.

Data is structured for easy parsing and integration into databases or analysis tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!