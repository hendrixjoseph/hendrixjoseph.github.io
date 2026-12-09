---
layout: post
title: Secure QR Reader (Android App)
tags: [android]
keywords: [qr code, qr code reader, qr reader]
image: /images/secure-qr-reader.png
---

I was tired of QR scanners (looking at you, Pixel Camera) opening URLs before I could see that URL, so I created my own app.

I called this app  *Secure QR Reader*. Or *Secure QR* for short. Or even *SQR* for shorter.

I was also frustrated with the number of QR codes sent to my device with no way of reading them - often from my kids' school or my church - so I added a feature to receive images (via Android's native share feature).

Finally, I added some common actions I figured I'd want to do to URLs - remove those pesky utm query parameters, remove all query parameters (which is more likely to "break" the link), and check for redirects.

As best as I could, I kept the ability to perform an action for the given QR code text. Here are the actions I've implemented:

* View (open) URL
* Dial phone number (doesn't actually dial, just opens the phone number in the phone app)
* Email
* Text
* Map coordinates
* WiFi
* Add event
* Add contact

These events are defined in [QrActionType.kt](https://github.com/hendrixjoseph/qrreader/blob/master/app/src/main/java/com/joehxblog/qrreader/QrActionType.kt).

You can see [the source code on GitHub](https://github.com/hendrixjoseph/qrreader). The app itself is available on [Google Play](https://play.google.com/store/apps/details?id=com.joehxblog.qrreader) and [the release section in the GitHub Repo](https://github.com/hendrixjoseph/qrreader/releases).

I'm thinking of publishing it on [F-Droid](https://f-droid.org/), but I haven't gotten around to it. I'd need to add a license file and rearrange some of the metadata.

I tried publishing it on the Amazon App Store, but while it looked like it would be "publishable" it didn't look like it would be compatible with any Amazon devices. I'm note sure why.

![Secure QR Reader (Android App) feature image](/images/secure-qr-reader.png)
*Feature image for my Secure QR Reader (Android App)*
