# The Notification Leak: what your phone's alerts tell Apple, Google and governments

It's late. Your phone lights up: one new message. It feels private. But on almost every smartphone, that alert didn't come straight from the app. It went through Apple or Google first. In December 2023, a US senator revealed that governments had been asking those two companies for records of those alerts, and that the companies had been told not to talk about it.

This episode covers how push notifications travel (the "digital post office", in Senator Ron Wyden's words), what the push token is, what metadata Apple and Google can see, the tip of spring 2022 and Wyden's letter of 6 December 2023, Apple's and Google's responses, Apple's switch to a judge's order for US requests and its published counts (70 requests worldwide in the second half of 2022, 489 in the second half of 2025, mostly from the UK and the US), The Washington Post's review of court records (more than 130 warrants and orders) and one case it described, a 2024 study of 21 secure messaging apps (11 leaked metadata to Google, 4 leaked message content), the right way to build pushes (encrypted or empty "wake-up" pushes), and five settings you can check tonight.

Status lines: Senator Wyden's letter is his account; Reuters' source was unnamed. Apple's and Google's positions are their own statements. Apple's judge's-order rule is in its guidelines for US requests; other countries' requests follow their own laws. Transparency figures are requests, not people, and one request can name many tokens. The Washington Post's count includes broader account requests that mentioned push tokens. The Ohio case: the man pleaded guilty and was sentenced on 5 May 2025 to 27 years in prison (US Attorney's Office, N.D. Ohio); he is not named here. The 2024 study tested Android apps in 2023; apps may have changed since. No private individuals are named. This is ordinary privacy hygiene for law-abiding people, not a guide to avoiding a court order.

The honest part: an eSIM changes nothing about push notifications. They travel through Apple or Google whatever SIM is in the phone. What a data-only eSIM with no phone number changes is smaller: one less identifier registered to you in the chain. The account on your phone is a separate choice.

Free guide to a locked-down Pixel and a data-only eSIM: https://ghostbee.io/guide/pixel
GhostBee: https://ghostbee.io · Source code: https://github.com/gh05tb33
X: @gh05tb33 · Telegram: https://t.me/gh05tb33

## Sources

- Sen. Ron Wyden, letter to Attorney General Merrick B. Garland on smartphone push notification records (6 Dec 2023): https://www.wyden.senate.gov/imo/media/doc/wyden_smartphone_push_notification_surveillance_letter.pdf
- Reuters, "Governments spying on Apple, Google users through push notifications - US senator" (6 Dec 2023): https://www.reuters.com/technology/cybersecurity/governments-spying-apple-google-users-through-push-notifications-us-senator-2023-12-06/
- Reuters, "Apple now requires a judge's consent to hand over push notification data" (12 Dec 2023): https://www.reuters.com/technology/apple-now-requires-judges-consent-hand-over-push-notification-data-2023-12-12/
- Apple statement (6 Dec 2023), as reported: https://www.nbcnews.com/tech/security/governments-are-spying-apple-google-users-phone-notifications-us-senat-rcna128496
- Google statement (6 Dec 2023), as reported: https://thehill.com/policy/technology/4344946-foreign-governments-spying-push-notifications-apple-google-ron-wyden/ ; WIRED: https://www.wired.com/story/apple-google-push-notification-surveillance/
- Apple, Legal Process Guidelines, US (Oct 2025), section on APNs: https://images.apple.com/legal/privacy/law-enforcement-guidelines-us.pdf
- Apple Transparency Report, push-token requests: https://www.apple.com/legal/transparency/push-token.html ; H2 2025: https://www.apple.com/legal/transparency/push-token/h2-2025.html
- Gizmodo on the guideline change (13 Dec 2023): https://gizmodo.com/apple-harder-police-access-your-push-notifications-1851095527
- The Washington Post, "The FBI's new tactic: Catching suspects with push alerts" (29 Feb 2024): https://www.washingtonpost.com/technology/2024/02/29/push-notification-surveillance-fbi/ (syndicated text: https://bendbulletin.com/2024/03/01/the-fbis-new-tactic-catching-suspects-with-push-alerts/)
- US Attorney's Office, Northern District of Ohio, sentencing release (5 May 2025): https://www.justice.gov/usao-ndoh/pr/ohio-man-sentenced-27-years-prison-after-admitting-sexually-abusing-and-exploiting
- Samarin et al., "The Medium is the Message: How Secure Messaging Apps Leak Sensitive Data to Push Notification Services", Proceedings on Privacy Enhancing Technologies 2024(4): https://petsymposium.org/popets/2024/popets-2024-0151.pdf
- Firebase Cloud Messaging architecture: https://firebase.google.com/docs/cloud-messaging/fcm-architecture
- Apple developer documentation, modifying (decrypting) notification content: https://developer.apple.com/documentation/usernotifications/modifying-content-in-newly-delivered-notifications
- Apple support, notification previews: https://support.apple.com/guide/iphone/change-notification-settings-iph7c3d96bab/ios
- Google Android Help, lock-screen notifications: https://support.google.com/android/answer/9079661
- Signal Support, notification options: https://support.signal.org/hc/en-us/articles/360043273491-In-App-Notification-Options
- GrapheneOS FAQ and usage guide (notifications, sandboxed Google Play): https://grapheneos.org/faq ; https://grapheneos.org/usage#sandboxed-google-play

## Image credits

- Dirksen Senate Office Building, Washington: Architect of the Capitol, public domain, via Wikimedia Commons (graded). https://commons.wikimedia.org/wiki/File:DirksenSenateOfficeBuilding.jpg
- Phone screen: a real screenshot of the GhostBee app.
- Illustrations (mail-sorting hall incl. one generated motion clip, shipping label with a made-up token, letter on a desk, phone on a nightstand, envelope grid, postmark), the notification mock-up and all diagrams and charts are generated or drawn by us and labelled on screen. No faces, no company logos; article headlines and documents are typed on our terminal with their source.

Not affiliated with or endorsed by any company, organisation or agency mentioned (including Apple, Google, Signal, Reuters, The Washington Post, the Electronic Frontier Foundation, the US Department of Justice and the GrapheneOS project). Company and agency statements are their own. GhostBee is a trading name of T&T 2026 Ltd (UK).
Voice is AI-generated (mark "altered or synthetic content" on upload).
