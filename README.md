[Dach Region 2m Business Leads Emails From Google Maps Ppr](https://apify.com/xmiso_scrapers/dach-region-2m-business-leads-emails-from-google-maps-ppr?fpr=data)

# DACH Region Business Leads with Emails, scraped from Google Maps

**NEW**

Now you can verify emails directly from inside this actor at $1/1000 emails, no need to look for other actors.

**🇩🇪 Deutsche Einleitung:**

Suchen Sie nach einer günstigen Alternative für hochwertige B2B-Leads in Deutschland, Österreich und der Schweiz?

Unser **DACH Business Leads Scraper** liefert über **2 Millionen geprüfte Geschäftskontakte** direkt aus Google Maps, inklusive **E-Mails und Social-Media-Links** – zu einem Bruchteil der Kosten anderer Anbieter.

---

The **DACH Business Leads Scraper** is a high-volume, continuously updated tool that extracts business leads directly from Google Maps and found websites, including **emails and social links**. Easily search by business category, keyword, and country (Germany, Austria, Switzerland).

With **over 2M+ leads** in the database and startin at $0.8/1000 leads, it’s one of the most affordable alternatives

---

## Features

- **2M+ Verified DACH Leads**: Over two million business contacts with emails.
- **Category or Keyword Search**: Choose from 1000+ business categories or use custom keywords (e.g., "zahnarzt", "it consulting").
- **Country Filtering**: Target **Germany (DE)**, **Austria (AT)**, or **Switzerland (CH)**.
- **Social Links Included**: Facebook, Instagram, and LinkedIn when available.
- **Review Data**: Reviews count and average score included.
- **Flexible Output**: Download as CSV, Excel, or JSON—ready for CRM or marketing tools.
- **Up to 50,000 Leads Per Run**: Adjustable `max_results` parameter.
- **Continuously Updated**: New leads added and verified daily.

---

## Input Options

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| `category` | string | Predefined business category to scrape (e.g., `bäckerei`, `zahnarzt`). Ignored if `keyword` set. | `zahnarzt` |
| `keyword` | string | Custom keyword to search all Google Maps business categories. | `steuerberater` |
| `country` | string | `DE`, `AT`, `CH`, or `ALL` for full region. | `DE` |
| `max_results` | integer | Maximum number of results per run (1–50,000). | `2000` |

---

## Output Fields

Each lead contains:

- `name`
- `street`
- `city`
- `country`
- `country_code`
- `url`
- `phone_number`
- `email`
- `google_business_categories`
- `google_maps_url`
- `review_score`
- `reviews_number`
- `facebook`
- `instagram`
- `linkedin`

---

## Example Usage

**Example Input**

```
{
  "category": "dentist",
  "keyword": "",
  "country": "DE",
  "max_results": 500
}
```