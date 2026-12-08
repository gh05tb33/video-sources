# Every Call You Made in 2022: how 50 billion AT&T call records were stolen

Think back to the summer of 2022. Every call you made, every text you sent: who it went to, how many times, for how long. If you were with AT&T, a record of all that sat in a cloud account. In April 2024, someone logged in with stolen login details and copied it. Not one word of any conversation. Just the records around them, for nearly every AT&T mobile customer.

This episode covers AT&T's own SEC filing of 12 July 2024 (what was in the records and what wasn't, and the sentence about finding names), the wider campaign against Snowflake customers that Mandiant described (about 165 organisations notified, passwords stolen by infostealer malware, no multi-factor authentication), the timeline and the Justice Department's two disclosure delays, the reported ransom payment, the indictment in Seattle and Connor Moucka's guilty plea, a separate case in which stolen call records were posted to extort, what an FBI document said the stolen logs could reveal, the regulators and the $177 million class settlement, and what you can and can't do after a breach like this.

Status lines: Connor Moucka pleaded guilty on 5 August 2026 to four counts (conspiracy, computer fraud, wire fraud, aggravated identity theft) in the US District Court for the Western District of Washington; as of early December 2026 he had not been sentenced (US Department of Justice). His co-defendant is charged, not in US custody, and is not named here: a charge is not a conviction. The court papers call the company "Victim-2, a major telecommunications company located in the United States"; reporters identified it as AT&T from the matching dates. Cameron Wagenius pleaded guilty on 5 March 2025 and 15 July 2025 and was sentenced on 25 September 2026 to 70 months in prison (US DOJ); the Justice Department does not say which company's records he posted. The ransom payment is WIRED's reporting (AT&T did not respond to WIRED) and an allegation in the indictment. Mandiant's findings describe the wider Snowflake campaign, not one company. The FBI-agents story is Bloomberg's account of an FBI document. The FCC said in July 2024 it had an ongoing investigation and, as of December 2026, had announced no fine or settlement over this breach; its $13 million AT&T settlement of September 2024 concerned a different breach (a vendor's cloud, January 2023). The $177 million class settlement ($28 million for the call records) was agreed by both sides; the court did not decide who was right. Company and agency statements are their own. Call logs shown are re-creations with made-up numbers. This is ordinary privacy hygiene for law-abiding people, not a guide to avoiding a court order.

The honest part: GhostBee can't touch records that were stolen in 2024, and it doesn't replace your phone number. A call record exists because a phone number makes calls and texts through a carrier. A data-only eSIM has no number, so that line makes no call log like these, and we don't ask for your name. The network still logs data sessions and roughly where the phone is, and your real number, if you keep one, still makes records.

Free guide to a locked-down Pixel and a data-only eSIM: https://ghostbee.io/guide/pixel
GhostBee: https://ghostbee.io · Source code: https://github.com/gh05tb33
X: @gh05tb33 · Telegram: https://t.me/gh05tb33

## Sources

- AT&T Inc., Form 8-K, Item 1.05 (filed 12 Jul 2024): https://www.sec.gov/Archives/edgar/data/732717/000073271724000046/t-20240506.htm
- AT&T, "AT&T Addresses Illegal Download of Customer Data" (12 Jul 2024): https://www.prnewswire.com/news-releases/att-addresses-illegal-download-of-customer-data-302195733.html
- Reuters, "AT&T says data from 109 million US customer accounts illegally downloaded" (12 Jul 2024, incl. FBI statement): https://www.reuters.com/technology/cybersecurity/att-says-data-around-109-mln-us-customer-accounts-illegally-downloaded-2024-07-12/
- CNN (FCC statement, 12 Jul 2024): https://www.cnn.com/2024/07/12/business/att-customers-massive-breach
- WIRED, "AT&T Paid a Hacker $370,000 to Delete Stolen Phone Records" (14 Jul 2024): https://www.wired.com/story/atandt-paid-hacker-300000-to-delete-stolen-call-records/
- The Record, "AT&T ransom laundered through mixers, gambling services" (16 Jul 2024): https://therecord.media/att-ransom-laundered-mixers-research
- Mandiant (Google Cloud), "UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion" (10 Jun 2024): https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion
- Snowflake, CrowdStrike and Mandiant joint statement (2 Jun 2024), as quoted by TechRadar: https://www.techradar.com/pro/security/snowflake-says-it-wasnt-to-blame-for-ticketmaster-breach-and-its-security-pals-agree
- Cybersecurity Dive, "Snowflake allows admins to enforce MFA as breach investigations conclude" (9 Jul 2024): https://www.cybersecuritydive.com/news/snowflake-mfa-policy-change/720851/
- US v. Moucka & Binns, No. 2:24-cr-00180 (W.D. Wash.), case page with indictment (10 Oct 2024) and plea agreement (5 Aug 2026): https://www.justice.gov/usao-wdwa/united-states-vs-connor-riley-moucka-and-john-erin-binns
- US DOJ, "Canadian Man Pleads Guilty to Hacking U.S. Cloud Storage Provider and Extorting Its Customers for Millions" (5 Aug 2026): https://www.justice.gov/opa/pr/canadian-man-pleads-guilty-hacking-us-cloud-storage-provider-and-extorting-its-customers
- TechCrunch on the indictment and Victim-2 (12 Nov 2024): https://techcrunch.com/2024/11/12/snowflake-hackers-identified-and-charged-with-stealing-50-billion-att-records/
- US DOJ, W.D. Wash., "Former U.S. Soldier Sentenced for Hacking and Extortion Scheme…" (25 Sep 2026): https://www.justice.gov/usao-wdwa/pr/former-us-soldier-sentenced-hacking-and-extortion-scheme-exposed-sensitive-data-us
- Bloomberg, "FBI Has Warned Agents It Believes Hackers Stole Their Call Logs" (16 Jan 2025): https://www.bloomberg.com/news/articles/2025-01-16/fbi-has-warned-agents-it-believes-hackers-stole-their-call-logs
- Mayer, Mutchler, Mitchell, "Evaluating the privacy properties of telephone metadata", PNAS 113(20), 2016: https://doi.org/10.1073/pnas.1508081113
- FCC, "FCC Announces $13 Million Settlement with AT&T Resolving Vendor Cloud Breach Investigation" (17 Sep 2024): https://www.fcc.gov/document/fcc-settles-att-vendor-cloud-breach ; consent decree: https://docs.fcc.gov/public/attachments/DA-24-892A1.pdf
- FCC privacy enforcement matters (checked 6 Dec 2026): https://www.fcc.gov/enforcement/bureau-initiatives/privacy-data-protection/enforcement-matters
- In re AT&T Inc. Customer Data Security Breach Litigation, MDL 3:24-md-03114 (N.D. Tex.), settlement website: https://www.telecomdatasettlement.com/
- FBI and CISA joint statement on PRC targeting of commercial telecommunications infrastructure (13 Nov 2024): https://www.cisa.gov/news-events/news/joint-statement-fbi-and-cisa-peoples-republic-china-prc-targeting-commercial-telecommunications
- AT&T support, "Protect Your Account From Fraud of Scams": https://www.att.com/support/article/wireless/KM1159567/
- CBS News on AT&T's advice after the breach (12 Jul 2024): https://www.cbsnews.com/news/at-t-data-breach-records-calls-texts-was-i-affected/

## Image credits

- Plea agreement, United States v. Moucka, W.D. Wash., filed 5 Aug 2026, page 11 (US court record, public domain); cropped; the co-defendant's name covered by us.
- FCC news release of 17 Sep 2024, page 1 (US government work, public domain); cropped.
- Phone screen: a real screenshot of the GhostBee app.
- Illustrations (filing on a desk, printed call log, data hall with an open door, a contractor's desk, a ledger, blurred forum posts, a courtroom, a lab desk) and all call-log re-creations, diagrams and charts are generated or drawn by us and labelled on screen. No faces, no company logos; company statements and articles are typed on our terminal with their source.

Not affiliated with or endorsed by any company, organisation or agency mentioned (including AT&T, Snowflake, Mandiant, CrowdStrike, WIRED, Reuters, Bloomberg, the FCC, the FBI, CISA and the US Department of Justice). Company and agency statements are their own. GhostBee is a trading name of T&T 2026 Ltd (UK).
Voice is AI-generated (mark "altered or synthetic content" on upload).
