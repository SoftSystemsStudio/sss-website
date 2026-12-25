---
title: "Check If Your Salon Website Looks Right on a Phone"
description: "Learn how to check if your salon website looks right on a phone, including the booking button and tap-to-call number, with no designer needed."
slug: "how-to-check-whether-your-salon-website-looks-right-on-a-phone"
date: "2026-12-24"
tags:
  - "websites"
  - "salons"
  - "mobile"
sources:
  - url: "https://developers.google.com/speed/docs/insights/v5/about"
    title: "About PageSpeed Insights"
  - url: "https://web.dev/articles/click-to-call"
    title: "Click to call"
  - url: "https://digitalcommons.nc.gov/guide/help-topics/clickable-phone-number"
    title: "Clickable Phone Number"
  - url: "https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing"
    title: "Mobile-first Indexing Best Practices"
  - url: "https://developers.googleblog.com/making-your-site-more-mobile-friendly-with-pagespeed-insights/"
    title: "Making your site more mobile-friendly with PageSpeed Insights"
---

The quickest way to check if your salon website looks right on a phone is to open it on your own phone and try what a client would try: read the text, tap the booking button, and tap your phone number. Then run Google's free [PageSpeed Insights tool](https://developers.google.com/speed/docs/insights/v5/about) for a second opinion.

## How do I know if my website is mobile friendly?

Start with your eyes and your thumb. Open your website in your phone's browser, not the desktop view, and go through the page slowly. Google's developers list a few common phone problems to look for, described in [their guide to mobile usability in PageSpeed Insights](https://developers.googleblog.com/making-your-site-more-mobile-friendly-with-pagespeed-insights/):

- Content wider than the screen, so you have to slide sideways to read it.
- Text so small you have to pinch and zoom.
- Buttons and links too small or too close together to press easily.

If you notice any of these, write them down with the page name. That list is useful whether you fix things yourself or hand it to someone else.

## A ten-step walk through your own site

Do this on a real phone, standing up, the way a client might while deciding where to book.

1. Open your home page and read the first screen. Can you tell what the salon is and where it is?
2. Scroll to the bottom without zooming. Is anything cut off or running off the edge?
3. Read your service list. Is every line readable at normal size?
4. Tap your menu. Does it open, and can you close it again?
5. Tap every link in your menu. Do they all go somewhere sensible?
6. Tap your booking button.
7. Tap your phone number.
8. Look at your hours and address. Are they easy to find?
9. Look at your photos. Do they appear properly, or do they push the text around?
10. Fill in the contact form if you have one, and make sure the message reaches you.

## Does my salon booking button work on a phone?

Only a real tap will tell you. Press the button and watch what happens. It should take a client straight to a page where they can pick a service and a time, and that page should also be easy to use on a small screen.

Check these things:

- The button is easy to find without scrolling far.
- It is big enough to press with a thumb without hitting something else.
- The booking page opens, and you can get all the way to the last step.
- You can get back to your own site afterward.

If you use an outside booking service, test that service's page too. A great-looking site that leads to an awkward booking page still loses clients.

## Is my phone number tappable on my website?

A tappable number opens the phone's calling app when pressed. According to [web.dev's click-to-call guide](https://web.dev/articles/click-to-call), this works by wrapping the number in a link that uses the tel: scheme. You cannot see that from the page itself, so test it: tap your number and see whether the phone offers to call it.

Do not assume it works just because the number looks like a link. The [North Carolina state digital commons guide to clickable phone numbers](https://digitalcommons.nc.gov/guide/help-topics/clickable-phone-number) notes that some mobile browsers turn number strings into links automatically and others do not. A number that is tappable on one phone may be plain text on another. For more on why this matters, see our earlier post on [whether a business site needs a tap-to-call button](/blog/does-an-auto-repair-website-need-a-tap-to-call-button).

## Why does my website look different on iPhone and Android?

Different phones use different browsers and screen sizes, and they do not always treat a page the same way. The phone-number example above is one proof: one browser may link the number on its own while another leaves it as text.

So test on more than one phone if you can. Ask a friend, a family member or a stylist with a different type of phone to try the same steps. If something works on yours but fails on theirs, note the phone and what went wrong.

## Does the phone version show everything the desktop does?

It should. Google says it [indexes the mobile version of a site](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing), which means content that is missing or hidden on the phone version can cost you visibility. Its advice is that the mobile page hold the same content as the desktop page.

Compare the two. Open your site on a computer, then on your phone, and check that your services, prices, hours, address and photos appear on both. If something shows up only on the computer, that is a problem worth fixing.

## How fast should a salon website load on a phone?

There is no single number to memorize here. Instead, run your address through [PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about). It is free, reports on the page experience for both mobile and desktop, and suggests improvements. Run it after your hands-on check, and look at the mobile results first.

You can also judge speed by feel. If you are standing in your own salon with a good signal and the page still feels slow to appear, a client on a weaker connection will likely notice too.

## Fix the site or build a new one?

Look at your written list. A few small problems, such as a broken button or a number that does not tap, are usually fixable without starting over. Problems everywhere, like text that runs off the screen on every page, may point to a site that was not built with phones in mind.

Either way, ask whoever maintains your site what they would change and why. If you are weighing a rebuild, [the pricing page](/pricing) shows what packages cost, with builds starting at {{BUILD_FROM}}. If you are not sure how stale your site is, our post on [how often a salon website should be updated](/blog/how-often-should-a-salon-website-be-updated) may help.

## Your next step

Pick one lunch break this week. Run the ten steps above on your own phone, write down anything that fails, then run PageSpeed Insights once. You will have a short, specific list to act on.
