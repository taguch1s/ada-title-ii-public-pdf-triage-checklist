# PDF triage matrix

Sort each public PDF into one group. These groups are provisional working labels, not legal categories. The public entity and its counsel decide whether an exception in [28 CFR § 35.201](https://www.ecfr.gov/current/title-28/chapter-I/part-35/subpart-H/section-35.201) applies.

## Which group?

Use the first row that matches.

| Question | Group |
| --- | --- |
| Is it a fillable form, a scan without text, password-protected, or impossible to open? | **Form / Unsupported** |
| Was it first posted on or after the compliance date? | **Active** |
| Do people use it now to apply for, get access to, or take part in a service, program or activity? | **Active** |
| Are you unsure about current use, or do you have no evidence that it was public before the compliance date? | **Active**, until someone confirms |
| Was it public before the compliance date, and has the client confirmed that it isn't in current use? | **Preexisting Candidate** |

## What to do with each group

| | Active | Preexisting Candidate | Form / Unsupported |
| --- | --- | --- | --- |
| **Typical city or county files** | Current fee schedule, permit instructions, this year's meeting calendar | Old council minutes, superseded plans, past event flyers | Fillable permit application, scanned ordinance |
| **Typical college or school files** | Current course catalog, student handbook, financial aid guide | Past newsletters, old annual reports | Fillable enrollment form, scanned transcript request |
| **Exception in § 35.201(b)** | Doesn't apply if the file is in current use or was posted on or after the date | May apply. Counsel confirms | Not decided by file type. A form that people use now isn't covered |
| **Evidence to keep** | Who uses it and for what | Date you saw it online, hash, linking page, and who confirmed that it isn't in current use | Why it couldn't be checked automatically |
| **Next step** | Fix it to WCAG 2.1 Level AA, replace it with accessible HTML, or remove it | Record the decision. Review it again if the file changes or is used again | Have a specialist or the client look at it. Consider an HTML form |
| **Priority** | Highest for the most used services | Lowest | High if it's a form people need now |

File names are only a hint. `council-minutes-2019.pdf` could still be in use, and `application.pdf` could be long out of date. Ask the department that owns the file.

## Cases that need extra care

- **The file was replaced under the same URL.** Compare hashes. An updated file may no longer count as preexisting, so send it back for review.
- **The `Last-Modified` date is old.** That doesn't prove when the file was posted. Moving a site to a new CMS can also reset the date.
- **The page is labeled "Archive."** The label isn't enough. Archived web content under § 35.201(a) must meet every part of the definition in [28 CFR § 35.104](https://www.ecfr.gov/current/title-28/chapter-I/part-35/subpart-A/section-35.104).
- **A vendor hosts the file.** Content posted under a contract or other arrangement with the entity isn't covered by the third-party exception in § 35.201(c).
- **It's a password-protected file about one person,** such as a utility bill. § 35.201(d) may apply.
- **Someone asks for an accessible version of a file you set aside.** The entity may still have to provide one under other ADA requirements. Send the request to its ADA coordinator.

## Ledger format

Keep one row per file. The rows below are made up.

| URL | Linked from | Checked on | SHA-256 | Last-Modified | Group | Reason | Decision | Decided by | Decided on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `https://city.example/docs/permit-guide.pdf` | `/permits` | 2027-01-15 | `(hash)` | 2026-08-03 | Active | Used to apply for permits | Replace with HTML | Permits office | 2027-01-20 |
| `https://city.example/docs/minutes-2014-03.pdf` | `/council/past` | 2027-01-15 | `(hash)` | 2014-03-28 | Preexisting Candidate | Department confirmed no current use | Leave, pending counsel | City clerk | 2027-01-22 |
| `https://city.example/docs/rental-form.pdf` | `/parks` | 2027-01-15 | `(hash)` | 2019-05-10 | Form / Unsupported | Fillable form in current use | Build an HTML form | Parks | 2027-01-21 |

---

Neither this matrix nor an automated PDF check proves WCAG 2.1 Level AA conformance. This isn't legal advice.
