# Everyone who was there: how geofence warrants turned Google into a dragnet

March 2019, Gainesville, Florida. A man rides his bike around his neighbourhood with a fitness app counting the miles. A house on his route is burgled that day, and his loops pass it three times within an hour. Ten months later, Google emails him: police have demanded information from his account, and Google will release it unless he goes to court. He has seven days. He was never charged; the warrant was withdrawn.

This episode explains geofence ("reverse location") warrants: instead of starting with a suspect, police start with a place and a time and ask Google for every device that was there. It covers how Google's Location History and its "Sensorvault" answered those warrants in three steps, Google's own figures (982 warrants in 2018, 8,396 in 2019, 11,554 in 2020, more than a quarter of all US warrants Google received), the Virginia credit-union robbery case (United States v. Chatrie: 19 devices, 9, then 3 names), the Fifth Circuit's 2024 ruling that geofence warrants are "general warrants categorically prohibited by the Fourth Amendment" (United States v. Smith), the Supreme Court's June 2026 decision, Google moving Timeline onto the phone, and four everyday settings anyone can check.

Status lines (as of 3 December 2026):
- Chatrie v. United States, US Supreme Court No. 25-112, decided 29 June 2026 (6–3 in the judgment; opinion by Justice Kagan): obtaining Location History data is a Fourth Amendment search. The Court did NOT decide whether this warrant was lawful; it vacated the Fourth Circuit's judgment and remanded. The Fourth Circuit (No. 22-4489) has not ruled on remand. Chatrie entered a conditional guilty plea (keeping his right to appeal the search) and was sentenced to 141 months; his appeal is pending again.
- United States v. Smith, US Court of Appeals for the Fifth Circuit, 9 August 2024: geofence warrants (as described there) are unconstitutional general warrants, binding in that circuit; the convictions of the three defendants (found guilty by a jury) were affirmed under the good-faith exception. The Supreme Court denied review on 10 November 2025 (No. 24-7237). The defendants are not named by us.
- District court (E.D. Va., 3 March 2022): the warrant "plainly violates the rights enshrined in" the Fourth Amendment; evidence admitted under the good-faith exception.
- Google's statements and figures are Google's own. Google says it can no longer respond to geofence warrants based on Location History data (since July 2025). There is no public count of geofence warrants after 2020, so we don't claim a measured drop.
- The Gainesville cyclist is described as reported by NBC News; we don't name him. No private individuals are named.
This is about ordinary people's data and everyday settings, not a guide to avoiding anyone.

The honest part: an eSIM doesn't change what Google stores in a Google account. Your settings do. What a data-only eSIM with no phone number changes is what stands behind your connection: no number on the eSIM, no name asked, an account that is a handle. The network still sees the device and its rough location. It won't make anyone invisible.

Free guide to a locked-down Pixel and a data-only eSIM: https://ghostbee.io/guide/pixel
GhostBee: https://ghostbee.io · Source code: https://github.com/gh05tb33
X: @gh05tb33 · Telegram: https://t.me/gh05tb33

## Sources

- Chatrie v. United States, No. 25-112, Supreme Court of the United States, slip opinion (29 Jun 2026): https://www.supremecourt.gov/opinions/25pdf/25-112_0am4.pdf ; docket: https://www.supremecourt.gov/docket/docketfiles/html/public/25-112.html
- United States v. Chatrie, 4th Cir. No. 22-4489, en banc (30 Apr 2025): https://www.ca4.uscourts.gov/opinions/224489.p.pdf ; panel opinion 107 F.4th 319 (9 Jul 2024): https://www.courtlistener.com/opinion/10265776/united-states-v-okello-chatrie/ ; remand docket: https://www.courtlistener.com/docket/66665599/united-states-v-okello-chatrie/
- United States v. Chatrie, 590 F. Supp. 3d 901 (E.D. Va. 3 Mar 2022), via EPIC: https://epic.org/wp-content/uploads/2026/03/United-States-v-Chatrie_DCt.pdf
- United States v. Smith, 5th Cir. No. 23-60321 (9 Aug 2024): https://www.ca5.uscourts.gov/Opinions/pub/23/23-60321-CR0.pdf ; Supreme Court docket No. 24-7237 (petition denied 10 Nov 2025): https://www.supremecourt.gov/docket/docketfiles/html/public/24-7237.html
- Carpenter v. United States, 585 U.S. 296 (2018) (tower dumps not decided): https://www.supremecourt.gov/opinions/17pdf/16-402_h315.pdf
- Google, "Supplemental Information on Geofence Warrants in the United States" (2021): https://services.google.com/fh/files/misc/supplemental_information_geofence_warrants_united_states.pdf
- Google LLC amicus brief, E.D. Va. (Dec 2019), hosted by EFF: https://www.eff.org/files/2020/07/02/chatrie-google-amicus.pdf
- Google LLC amicus brief, Supreme Court No. 25-112 (2 Mar 2026): https://www.supremecourt.gov/DocketPDF/25/25-112/399674/20260302134430681_25-112%20Google%20Chatrie%20Amicus.final.pdf
- Google, "Updates to Location History and new controls coming soon to Maps" (12 Dec 2023): https://blog.google/products/maps/updates-to-location-history-and-new-controls-coming-soon-to-maps/
- NBC News, "Google tracked his bike ride past a burglarized home. That made him a suspect." (7 Mar 2020): https://www.nbcnews.com/news/us-news/google-tracked-his-bike-ride-past-burglarized-home-made-him-n1151761
- Google Maps Help, Timeline: https://support.google.com/maps/answer/6258979
- Android Help, app location permissions: https://support.google.com/android/answer/6179507 ; location settings, Wi-Fi and Bluetooth scanning: https://support.google.com/android/answer/3467281
- Google Search Help, location and Web & App Activity: https://support.google.com/websearch/answer/179386 ; auto-delete: https://support.google.com/accounts/answer/465
- Apple Support, Location Services and Precise Location: https://support.apple.com/102647
- Episode 07 (police buying app location data from brokers): see its sources.

## Image credits

- US Supreme Court building at dusk: photo by Noclip (en.wikipedia), public domain, via Wikimedia Commons (graded). https://commons.wikimedia.org/wiki/File:Supreme_Court_Front_Dusk.jpg
- Document crops (court opinions = US government works, public domain): Supreme Court No. 25-112 slip opinion (syllabus p. 2, opinion p. 17); Fifth Circuit No. 23-60321 (p. 34). Red boxes added.
- Phone screen: a real screenshot of the GhostBee app.
- Re-creations (the cyclist, his route, the email), illustrations (a credit union next to a church, a rural post office, a generic courthouse that is NOT the real Fifth Circuit building, a journal, a night march seen from above, a phone on a bedside table, court opinions) and diagrams (geofence map, the three steps, 19 → 9 → 3, request bars, stamps, recreated settings screens) are generated or drawn by us and labelled on screen. No faces, no company logos; Google's and NBC's words are typed on our terminal with their source.

Not affiliated with or endorsed by any company, organisation or agency mentioned (including Google, Apple, NBC News, any court and the GrapheneOS project). Company statements are their own. GhostBee is a trading name of T&T 2026 Ltd (UK).
Voice is AI-generated (mark "altered or synthetic content" on upload).
