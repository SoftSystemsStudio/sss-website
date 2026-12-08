---
title: "How to Know If Your Website Contact Form Still Works"
description: "A simple test to check your small business website contact form still works, plus the usual reasons messages go missing and who should check."
slug: "how-to-tell-if-your-business-website-contact-form-still-works"
date: "2026-12-08"
tags:
  - "contact form"
  - "websites"
  - "small business"
sources:
  - url: "https://support.google.com/mail/answer/81126?hl=en"
    title: "Email sender guidelines - Gmail Help"
  - url: "https://wpforms.com/docs/troubleshooting-email-notifications/"
    title: "Troubleshooting Form Notification Emails"
  - url: "https://support.squarespace.com/hc/en-us/articles/205813938-Troubleshooting-form-issues"
    title: "Troubleshooting form issues"
  - url: "https://help.webflow.com/hc/en-us/articles/40586232381331-Why-am-I-not-receiving-form-notification-emails"
    title: "Why am I not receiving form notification emails?"
  - url: "https://help.typeform.com/hc/en-us/articles/4856605225108-Not-receiving-form-notification-emails-Here-s-what-to-do"
    title: "Not receiving form notification emails? Here's what to do"
---

The only reliable way to know is to test it. Fill in your own contact form from your phone, then check that the message arrives in the inbox you actually read, including the spam folder. A "thanks, your message was sent" screen shows the form ran. It does not prove the email reached you.

## How do you test your contact form?

This takes about five minutes and needs no technical skill.

1. Open your website on your phone, the way a customer would.
2. Fill in the form with an obvious test message, such as "Test, please ignore." Use a personal email address as the sender, not the one that is supposed to receive the messages.
3. Press send and note the time.
4. Check the inbox that should receive form messages. Then check its spam or junk folder.
5. If your site has more than one form (a quote request and a booking form, for example), test each one separately.

If the form tool you use has a dashboard, look there as well. Typeform's help page suggests [checking whether the form has recorded any new submissions](https://help.typeform.com/hc/en-us/articles/4856605225108-Not-receiving-form-notification-emails-Here-s-what-to-do). A test that shows up in the dashboard but not in your inbox tells you the form is fine and the email step is the problem.

## Why does my contact form say sent but I get no email?

A form does two jobs. It collects what the customer typed, and then it sends you an email about it. The first job can work while the second quietly fails.

WPForms lists several ways this happens: [a notification that has been switched off, a condition that is not being met, or the web host's default email sending not working](https://wpforms.com/docs/troubleshooting-email-notifications/). Any of these can happen without an error message, so the customer sees a success screen and you see nothing.

Webflow's help page adds two more things to check. Each form has its own notification recipient address, so [confirm every form points to an inbox you still use](https://help.webflow.com/hc/en-us/articles/40586232381331-Why-am-I-not-receiving-form-notification-emails). It also notes that a custom form action stops Webflow from sending its own notifications.

A common real-world version: someone changes email providers or retires an old address, and the form keeps sending to the old one.

## Why are contact form emails going to spam?

Spam filters are suspicious of automatic emails, and form notifications are automatic emails.

Google says senders need [SPF or DKIM authentication to reach Gmail inboxes](https://support.google.com/mail/answer/81126?hl=en). These are behind-the-scenes records that help show an email really comes from the domain it claims to. If your site's notifications are not set up that way, they are more likely to be filtered or lost. You will not fix this yourself in most cases. It is something to raise with whoever manages your website or domain.

There is also a quick fix on your side. Squarespace's help notes that form emails sometimes land in spam or junk, and it advises [allowing the sender address through a rule or filter](https://support.squarespace.com/hc/en-us/articles/205813938-Troubleshooting-form-issues). In practice, that means marking a test message as "not spam" and creating a filter that always keeps messages from that address in your inbox.

## What should you do if your contact form stopped working?

Work through this list in order:

- **Check spam and junk.** Search for the subject line of your test message.
- **Allow the sender address.** Add it to your contacts or create a filter so it always lands in your inbox.
- **Confirm the recipient address.** Make sure the email the form sends to is one you still read, and that it has no typos.
- **Look at the form's own records.** If the tool keeps a list of submissions, see whether recent customer messages are sitting there unsent.
- **Contact whoever built or hosts the site.** Tell them exactly what you tested, when, and what happened.

While it is being fixed, make sure your phone number is easy to find and tap on every page, so a customer who cannot reach you by form has another route. If you are not sure how that should look, see this earlier post on [whether an auto repair website needs a tap-to-call button](/blog/does-an-auto-repair-website-need-a-tap-to-call-button).

## How often should you test your contact form?

There is no official schedule, but a sensible habit is to test once a month. Also test after anything changes: a new email address, a new host, a redesign, or an edit to the page with the form.

If you depend on form messages for jobs and bookings, a missed message can mean a lost customer. That is worth five minutes on a regular day, say the first Monday of each month.

## Who is responsible for checking the form after the site is built?

Often, nobody, unless it was agreed. A designer who delivered a working form on launch day is not automatically watching it afterwards, and a friend or relative who built your site as a favour may not be either. If your site was built by someone else, find out who, if anyone, is expected to monitor it.

Ask these questions and get the answers in writing:

- Who checks that the form still delivers messages, and how often?
- Who do I contact if it stops?
- Where is the form set up, and who has the logins?

A written agreement is the natural place for this. Our earlier posts on [whether you need a written contract with a web designer](/blog/do-you-need-a-written-contract-for-a-one-page-business-website) and [what happens if your web designer stops answering](/blog/what-happens-to-your-website-if-your-web-designer-stops-answering) cover how to set that up. If you are weighing ongoing support, the [pricing page](/pricing) shows what monthly Care Plans cost at {{RETAINER_RANGE}}.

## Your next step

Do the test today. Send a message through every form on your site, then write down three things: which inbox it arrived in, how long it took, and who you would call if it did not arrive. Keep that note somewhere you will find it next month.
