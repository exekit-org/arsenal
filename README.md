# Arsenal

Proof-of-concept exploits for exekit.org, one Markdown page per CVE.

Pages live under `Exploits/` and `PoCs/` and are published to [arsenal.exekit.org](https://arsenal.exekit.org/).
A push to `main` rebuilds the site.

## Page fields

`title` and `description` are the basics. These optional fields fill the list on the section page:

```yaml
product: FortiOS
vendor: Fortinet
bug: Format string
cvss: 9.8
published: 2024-02-15
exploited: true
```

Set `exploited` only when attacks in the wild are confirmed, for example by the CISA KEV catalog.

## Page layout

The colour card on the left holds the CVE id, the product name, the page fields
and a table of contents built from the `##` headings. The write-up reads in the
column beside it: `description` is the lead line at the top, then the body with
its `##` sections, code blocks and images.

## Authorized use only

Everything here is for authorized testing and research. Do not run these
against systems you have no written permission to test. Keep real targets,
results, and credentials out of the pages.
