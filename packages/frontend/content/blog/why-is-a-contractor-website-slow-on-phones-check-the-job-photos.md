---
title: "Why Is a Contractor Website Slow on Phones? Check Photos"
description: "Slow contractor website on phones? Learn how oversized job photos cause it, how to check for free, and whether you need smaller photos or a rebuild."
slug: "why-is-a-contractor-website-slow-on-phones-check-the-job-photos"
date: "2026-12-10"
tags:
  - "website speed"
  - "contractors"
  - "images"
sources:
  - url: "https://web.dev/articles/lcp"
    title: "Largest Contentful Paint (LCP)"
  - url: "https://web.dev/articles/optimize-lcp"
    title: "Optimize Largest Contentful Paint"
  - url: "https://web.dev/articles/serve-responsive-images"
    title: "Serve responsive images"
  - url: "https://web.dev/articles/compress-images"
    title: "Choose the correct level of compression"
  - url: "https://developer.chrome.com/docs/performance/insights/image-delivery"
    title: "Improve image delivery"
---

A contractor website is often slow on phones because the job photos are much bigger than a phone screen needs. The phone still has to download the whole file, and that takes longer on weak signal. Resizing and compressing the photos is usually the first fix, and you can check it yourself in a few minutes.

## Why is my website fast on my computer but slow on my phone?

On your office computer you are probably on strong Wi-Fi with a fast machine. Your customer in Opelika or Phenix City may be standing in a driveway with two bars of signal.

The photos make that gap worse. If a site sends the same large, desktop-sized image to every device, a phone downloads far more than it can display. According to Google's guide on [serving responsive images](https://web.dev/articles/serve-responsive-images), sending desktop-sized images to phones can use 2 to 4 times more data than needed. Phones should get smaller versions instead.

So the site can look fine to you and still crawl for the people you most want to reach.

## How do I test my website speed on my phone for free?

You don't need special software to get a first read.

1. Turn off Wi-Fi on your phone so it uses cell data, like a customer would.
2. Close the browser tab, then open your home page fresh.
3. Watch how long it takes for the main photo or headline to appear.
4. Repeat on a page with a lot of job photos, such as your gallery.

Google's web.dev uses a measurement called Largest Contentful Paint, or LCP. It is simply how long it takes for the biggest visible piece of the page, often a large photo, to show up. Its [LCP guide](https://web.dev/articles/lcp) calls 2.5 seconds or less good and anything over 4 seconds poor. Counting in your head is rough, but if you are waiting well past that, the page needs work.

## How big should job photos be on a contractor website?

The rule is simple: a photo's file should not be much larger than the size it appears on screen. Google's guide to [choosing the correct level of compression](https://web.dev/articles/compress-images) recommends resizing images so the displayed size is close to the file's real size. Chrome's documentation on [improving image delivery](https://developer.chrome.com/docs/performance/insights/image-delivery) says a page should never serve an image bigger than the version shown on screen, because the extra bytes only slow the load.

In practice, that means:

- **Resize before uploading.** A photo straight from a phone camera is usually far larger than any web page layout needs.
- **Use modern formats.** The same Google guide prefers WebP or AVIF, which are image formats built for the web.
- **Strip needless metadata.** That is extra hidden information stored inside the file, and the guide recommends removing what you don't need.
- **Compress the result.** The Chrome documentation points to free tools for compressing images.

You don't need to memorise numbers. Ask whoever manages your site to compare the size a photo is shown at with the size of the file behind it. If the file is far bigger, you have found a likely cause.

## Do before-and-after galleries slow down my website?

They can, simply because a gallery is many photos on one page. A roofing, remodeling or painting gallery with dozens of full-size images asks the phone to fetch all of them.

The same rules apply to every image in the gallery. Each one should be resized to roughly the size it is displayed, and phones should get smaller versions than desktops. A gallery does not need to be removed. It needs lighter photos, and showing your best handful of projects up front is a sensible compromise.

## Is it the photos or the hosting?

Photos are not the only possible cause. Google's guide to [optimizing LCP](https://web.dev/articles/optimize-lcp) explains that a slow first response from the server can make a good LCP hard to reach, no matter how small the images are.

A rough way to tell them apart: if even a plain page with no photos is slow to start, suspect hosting. If the page starts quickly but the big images appear late, suspect the photos. Your web host or whoever maintains the site can confirm which one it is.

## Do I need a new website or just smaller photos?

Often you need smaller photos, not a new site. If you can log in, replace the images with resized and compressed versions, and the phone test improves, you have fixed the problem without a rebuild.

A rebuild starts to make sense when:

- you can't change the photos because nobody has the login, or the person who built the site is gone;
- the site setup won't let you use smaller images or other formats;
- the page is still slow after the photos are fixed, and the host is the likely cause.

If you do end up comparing options, the [pricing page](/pricing) lays out what different site sizes cost at Soft Systems Studio, and a one-page site is a plain starting point for many trades. If you are also thinking about how many pages a contractor site needs, this earlier post on [whether a contractor needs a separate page for each town](/blog/does-a-contractor-website-need-a-separate-page-for-each-town-it-serves) covers that.

## Your next step

This week, turn off Wi-Fi, open your site on your phone, and time how long your home page and gallery take to show their main photo. Write the numbers down. Then ask whoever manages the site one question: "Are the photos resized to the size they are shown at?" Their answer will tell you whether you need a quick image fix or a bigger conversation.
