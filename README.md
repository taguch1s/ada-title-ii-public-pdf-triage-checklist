# ADA Title II public PDF triage checklist

A checklist for web agencies and in-house teams that need to sort the public PDFs on a city, county, school district or public college website before the ADA Title II web deadline.

- [`checklist/triage-matrix.md`](checklist/triage-matrix.md): how to sort each PDF, with a ledger format you can copy

> **Automated checks don't prove compliance.** The rule requires **WCAG 2.1 Level AA**. veraPDF tests PDF/UA-1, which is a different standard. A PDF that passes veraPDF may still fail WCAG 2.1 Level AA, and people still need to check things like alt text, reading order and contrast.
>
> **This isn't legal advice.** Whether an exception applies is a decision for the public entity and its counsel.

## Deadlines

[28 CFR § 35.200](https://www.ecfr.gov/current/title-28/chapter-I/part-35/subpart-H/section-35.200), as extended in April 2026:

| Public entity | Compliance date |
| --- | --- |
| Total population of 50,000 or more, other than special district governments | **April 26, 2027** |
| Total population under 50,000, and all special district governments | **April 26, 2028** |

## The exception for existing documents

[28 CFR § 35.201(b)](https://www.ecfr.gov/current/title-28/chapter-I/part-35/subpart-H/section-35.201) covers PDF, word processor, presentation and spreadsheet files that were already part of the entity's web content or mobile apps before its compliance date. **It doesn't apply if the document is currently used to apply for, gain access to, or participate in the entity's services, programs, or activities.**

So the age of a file isn't enough. You need to know when it was posted and whether people still use it. Section 35.201 has other exceptions too, including archived web content in § 35.201(a). Each has its own conditions.

## Checklist

### 1. Set the scope

- [ ] Confirm the entity's compliance date.
- [ ] List every place that hosts its PDFs: the main site, department subdomains, document portals and external file hosts.
- [ ] Agree on who decides about current use, and who gives legal sign-off.

### 2. Record what is public today

- [ ] Record the URL of each PDF, the page that links to it, and the date you checked.
- [ ] Record a SHA-256 hash, so you can tell later whether the file changed.
- [ ] Record the `Last-Modified` header and the PDF's own dates. Treat them as hints, because neither proves when a file was posted.
- [ ] Keep the dated inventory. It shows what you found public before the deadline.

### 3. Sort

- [ ] Put each PDF in one group from the [triage matrix](checklist/triage-matrix.md): **Active**, **Preexisting Candidate**, or **Form / Unsupported**.
- [ ] If you aren't sure whether a document is in current use, treat it as Active until the client confirms.

### 4. Check

- [ ] Run veraPDF on the files you can open (see below).
- [ ] Look for missing tags, language and title, and for scanned pages without text.
- [ ] Have a person review the Active files against WCAG 2.1 Level AA.

### 5. Decide and repeat

- [ ] For each Active file, choose: fix it, replace it with an accessible HTML page, or remove it if nobody needs it and records rules allow.
- [ ] Record who decided, when and why.
- [ ] Give staff a process for new uploads. A PDF first posted on or after the compliance date can't use the exception in § 35.201(b).
- [ ] Run the inventory again and compare hashes to find new and changed files.

## Check many PDFs in one veraPDF run

Starting Java often takes longer than checking a small PDF. Pass a whole folder to [veraPDF](https://docs.verapdf.org/cli/validation/) so that it starts once, instead of calling it in a loop.

```sh
# Slow: starts Java again for every file
for f in pdfs/*.pdf; do verapdf -f ua1 --format json "$f" > "$f.json"; done

# Faster: starts Java once and writes one report for the whole folder
verapdf -f ua1 --format json --recurse pdfs/ > verapdf-report.json
```

The commands were checked with veraPDF 1.30.4.

- `-f ua1` selects the PDF/UA-1 profile. Without it, veraPDF picks a profile from each file's metadata.
- veraPDF skips files that don't end in `.pdf` unless you add `--nonpdfext`. Some CMS download links save without an extension.
- Exit code `0` means every file passed the profile, and `1` means at least one failed it. An exit code of `7` or `8` means that a file couldn't be parsed or was encrypted, so look for it in the report.
- For a large collection, split the files into folders of a few hundred. If one file stops the run, you lose less work.

To list the failed-check count for each file with [`jq`](https://jqlang.org/):

```sh
jq -r '.report.jobs[] | [.itemDetails.name, (.validationResult[0].details.failedChecks // "not checked")] | @tsv' verapdf-report.json
```

A count of 0 means that no automated PDF/UA-1 check failed. It says nothing about the parts that need a person.

## Related tool

[PDF Drift Ledger](https://pdf-drift-ledger.pages.dev/?utm_source=github-pdfua), from the maintainer of this repository, builds this kind of inventory from a site's public pages. A free check covers the first 25 PDFs, and a paid one-site ledger covers up to 200 pages and 200 PDFs. You can look at a [sample ledger](https://pdf-drift-ledger.pages.dev/sample-ledger?utm_source=github-pdfua) first. It doesn't repair PDFs, and it doesn't prove WCAG 2.1 Level AA conformance.

## Disclaimer

This project is independent. It isn't affiliated with or endorsed by the U.S. Department of Justice, the veraPDF Consortium or any public entity. It's general information, not legal advice, and using it doesn't establish ADA compliance or WCAG 2.1 Level AA conformance. Rules and dates can change, so check the current text of 28 CFR Part 35 and ask counsel.

## License

[MIT](LICENSE).
