# mcpkit tools for AI agents

Small, fast tools for AI agents, n8n and data pipelines, hosted on [Apify](https://apify.com/mcpkit). Every tool works as an MCP tool through Apify MCP, as a plain HTTP API, and in n8n or Make. You pay per result; failed items are free.

Articles and walkthroughs: [dev.to/mcpkit](https://dev.to/mcpkit)

| Tool | What it does | Price (Free plan) |
|---|---|---|
| [PDF to Markdown & Text Converter](https://apify.com/mcpkit/pdf-to-markdown) | PDF, Word, Excel, PowerPoint and scans (optional OCR) to Markdown, JSON tables, text by page and RAG chunks with headings; arXiv, Google Drive, Dropbox and OneDrive links, password-protected PDFs, URLs from a dataset | $0.003 per document |
| [Website Tech Stack Detector](https://apify.com/mcpkit/tech-stack-detector) | CMS, ecommerce, analytics and ad pixels of any website plus email provider and SaaS tools from DNS; enrich Google Maps leads from a dataset, filter by required technologies, social links, change monitoring | $0.002 per domain |
| [Merge CSV Files & Remove Duplicates](https://apify.com/mcpkit/merge-dedup-datasets) | Merge Apify datasets, CSV, JSON, Excel and Google Sheets; remove duplicates (smart URL/email matching), only new rows between runs, VLOOKUP join, filter and reshape, export CSV or XLSX | $0.05 per 1,000 rows |
| [Sitemap URL Extractor & Broken Link Checker](https://apify.com/mcpkit/sitemap-urls-extractor) | All URLs from any website's sitemaps or RSS feeds: filter by path and date, monitor new, updated and removed pages, hreflang, titles and broken links, crawl sites without a sitemap, export CSV or TXT | $0.20 per 1,000 URLs |
| [Bulk Image Downloader](https://apify.com/mcpkit/bulk-file-downloader) | Files, images and PDFs from URL lists, Apify datasets or web pages to storage with public links, SHA-256 and an optional ZIP; name files by SKU, skip files already saved | $0.001 per file (1 MB included) |
| [Website Email Extractor](https://apify.com/mcpkit/website-contact-scraper) | Emails, phone numbers and social profiles of companies from their own websites, contact pages and Impressum: department tags, E.164 phones, VAT IDs; websites from a list, a dataset or Google Sheets | $0.0009 per website with contacts |
| [Website to Markdown & llms.txt for RAG + Sync](https://apify.com/mcpkit/website-to-markdown) | Any website or docs section to clean Markdown and token-counted RAG chunks with stable IDs; sync changeset (add, update, delete) so you re-embed only what changed, PDF and Office files from the site, llms.txt and llms-full.txt | $0.0005 per page |

## Use with Claude, Cursor or any MCP client

One server, all tools (Streamable HTTP):

```json
{
  "mcpServers": {
    "mcpkit": {
      "url": "https://mcp.apify.com/?tools=mcpkit/pdf-to-markdown,mcpkit/tech-stack-detector,mcpkit/merge-dedup-datasets,mcpkit/sitemap-urls-extractor,mcpkit/bulk-file-downloader,mcpkit/website-contact-scraper,mcpkit/website-to-markdown",
      "headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
    }
  }
}
```

Get a token at [console.apify.com → Settings → API & Integrations](https://console.apify.com/settings/integrations). The Apify Free plan includes $5 of monthly credit. Clients that support OAuth can connect to `https://mcp.apify.com` without a token.

Keep only the tools you need in `tools=`, for example `?tools=mcpkit/pdf-to-markdown`.

## Use as an API

```bash
curl -X POST "https://api.apify.com/v2/acts/mcpkit~pdf-to-markdown/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://arxiv.org/pdf/1706.03762"]}'
```

Replace `mcpkit~pdf-to-markdown` with `mcpkit~tech-stack-detector` (`{"domains": ["stripe.com"]}`), `mcpkit~merge-dedup-datasets` (`{"fileUrls": ["https://example.com/a.csv"], "dedupFields": ["id"]}`), `mcpkit~sitemap-urls-extractor` (`{"urls": ["example.com"], "includePatterns": ["*.pdf"]}`), `mcpkit~bulk-file-downloader` (`{"urls": ["https://example.com/report.pdf"]}`), `mcpkit~website-contact-scraper` (`{"urls": ["example.com"]}`) or `mcpkit~website-to-markdown` (`{"startUrls": ["https://docs.example.com/guide/"]}`).

## n8n

Workflow templates are in [`n8n/`](n8n/) (PDF/Office → Markdown → LLM summary; more coming): import the JSON into n8n, add an HTTP Header Auth credential `Authorization: Bearer <APIFY_TOKEN>`, and run.

## Examples

Ready-to-run examples (Apify public Tasks):

- PDF: [tables to JSON](https://apify.com/mcpkit/pdf-to-markdown/examples/pdf-tables-to-json-markdown), [Word to Markdown](https://apify.com/mcpkit/pdf-to-markdown/examples/word-docx-to-markdown), [Excel to JSON](https://apify.com/mcpkit/pdf-to-markdown/examples/excel-to-json-markdown), [RAG chunks](https://apify.com/mcpkit/pdf-to-markdown/examples/pdf-to-rag-chunks), [image to text (OCR)](https://apify.com/mcpkit/pdf-to-markdown/examples/image-to-text-ocr), [scanned PDF OCR](https://apify.com/mcpkit/pdf-to-markdown/examples/scanned-pdf-to-text-ocr), [arXiv paper to Markdown](https://apify.com/mcpkit/pdf-to-markdown/examples/arxiv-paper-to-markdown)
- Websites: [Shopify store checker](https://apify.com/mcpkit/tech-stack-detector/examples/shopify-store-checker), [email provider lookup](https://apify.com/mcpkit/tech-stack-detector/examples/email-provider-saas-lookup), [CMS detector](https://apify.com/mcpkit/tech-stack-detector/examples/cms-detector), [marketing stack](https://apify.com/mcpkit/tech-stack-detector/examples/marketing-stack-checker), [Google Maps leads enrichment](https://apify.com/mcpkit/tech-stack-detector/examples/google-maps-leads-tech-stack)
- Data: [remove duplicates from CSV](https://apify.com/mcpkit/merge-dedup-datasets/examples/remove-duplicates-csv), [JSON to CSV](https://apify.com/mcpkit/merge-dedup-datasets/examples/json-to-csv), [merge files](https://apify.com/mcpkit/merge-dedup-datasets/examples/merge-files-remove-duplicates), [filter CSV to Excel](https://apify.com/mcpkit/merge-dedup-datasets/examples/filter-csv-to-excel), [only new rows](https://apify.com/mcpkit/merge-dedup-datasets/examples/only-new-rows), [VLOOKUP join](https://apify.com/mcpkit/merge-dedup-datasets/examples/vlookup-join-two-tables)
- Sitemaps: [find PDF files](https://apify.com/mcpkit/sitemap-urls-extractor/examples/find-pdf-files), [new blog posts](https://apify.com/mcpkit/sitemap-urls-extractor/examples/new-blog-posts-monitor), [broken link checker](https://apify.com/mcpkit/sitemap-urls-extractor/examples/broken-link-checker), [sitemap to CSV](https://apify.com/mcpkit/sitemap-urls-extractor/examples/sitemap-to-csv), [hreflang checker](https://apify.com/mcpkit/sitemap-urls-extractor/examples/hreflang-checker), [competitor new pages monitor](https://apify.com/mcpkit/sitemap-urls-extractor/examples/competitor-new-pages-monitor)
- Files: [product images by SKU](https://apify.com/mcpkit/bulk-file-downloader/examples/product-images-by-sku), [all PDFs from a page](https://apify.com/mcpkit/bulk-file-downloader/examples/download-pdfs-from-page), [images to ZIP](https://apify.com/mcpkit/bulk-file-downloader/examples/images-to-zip), [scheduled downloads](https://apify.com/mcpkit/bulk-file-downloader/examples/scheduled-file-downloads)
- Contacts: [Google Maps leads contacts](https://apify.com/mcpkit/website-contact-scraper/examples/google-maps-leads-contacts), [company emails and phones](https://apify.com/mcpkit/website-contact-scraper/examples/company-emails-and-phones), [Impressum VAT ID scraper](https://apify.com/mcpkit/website-contact-scraper/examples/eu-company-legal-data)
- Website to Markdown: [docs to RAG chunks](https://apify.com/mcpkit/website-to-markdown/examples/docs-to-rag-chunks), [sync changeset for a vector database](https://apify.com/mcpkit/website-to-markdown/examples/website-sync-changeset), [website to llms.txt](https://apify.com/mcpkit/website-to-markdown/examples/website-to-llms-txt)

## Feedback

Found a document, website or file that breaks a tool? Open an issue with the input (or a public link to it).
