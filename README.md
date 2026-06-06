[Company Description Finder](https://apify.com/amr-mando/company-description-finder?fpr=data)

# 🏢 Company Description Finder

Give it a list of company websites. Get back a one-line description for each one.

> **Free plan users are limited to 10 results per run.** We do not get paid for free-tier usage, so we have to cap it to keep this actor running. Upgrading to any paid Apify plan removes the limit entirely.

---

## What it does

You provide a list of company domains, either by uploading a CSV file or typing them in directly. The actor visits each company homepage, finds their description, and returns it to you.

If you uploaded a CSV, you get the same file back with a new **description** column added at the end. Every other column stays exactly as it was.

---

## How to use it

### Option A - Upload a CSV

1. Upload your CSV file
2. Specify which column holds the domains (e.g. `domain`, `website`, `url`), or leave it blank and it will be detected automatically
3. Run the actor
4. Download the results - your original CSV with a `description` column added as the last column

### Option B - Paste domains directly

1. Type or paste one domain per line in the **Domains** field
2. Run the actor
3. Download the results

Domains can be in any format. `stripe.com`, `www.stripe.com`, and `https://stripe.com` all work the same way.

> **If both a CSV file and a direct domain list are provided, the CSV takes priority and the domain list is ignored.**

---

## Output

| Column | What it contains |
| --- | --- |
| *(your original columns)* | Unchanged, in their original order |
| `description` | The company description pulled from their homepage |

---

## What counts as a description?

The actor looks for descriptions in this order:

1. The meta description tag
2. The Open Graph description tag
3. The page title
4. The first paragraph of readable text

---

## Speed

- **1,000 domains** - under 2 minutes
- **20,000 domains** - under 15 minutes

---

## When a description cannot be found

Some websites actively block automated visitors. Large retail sites, financial institutions, and some enterprise software companies are the most common cases. When that happens, the description will be blank for that row.

---

## Tips

- If your CSV has a column called `domain`, `website`, `url`, `site`, or `homepage`, it will be detected automatically
- Column name matching is not case-sensitive, so `Domain`, `DOMAIN`, and `domain` all work
- Duplicate domains in your CSV are fine - each row gets its own result