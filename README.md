<div align="center">

<h1><img src="media/alma-wave-128.png" width="64" height="64" align="absmiddle" alt="Alma waving hello"> Meet Alma</h1>

**A friendly AI assistant for a health app's website, in three languages.**
Alma answers questions about Honolia in Spanish, English and Portuguese, using only the website's own approved information, and keeps patient data out of the chat.

[See Alma live on honolia.com](https://honolia.com) · [Book a 20-minute call](https://cal.com/gabrielaolivera/intro) · [hello@gabrielaolivera.nz](mailto:hello@gabrielaolivera.nz)

</div>

<div align="center">
<img src="media/alma-hello.gif" width="360" alt="On a phone, Alma's round button appears in the corner and a greeting opens beside it: Hi, I'm Alma. Can I help with Honolia?">
</div>

---

## Why Alma exists

[Honolia](https://honolia.com) is my app for health professionals in private practice: psychologists, dietitians, physiotherapists and others who see their own clients. It helps them mark sessions, see who owes them and know what to invoice each month.

The people who visit honolia.com have careful questions. What does it cost in my country? Where is my clients' data stored? Does it issue invoices? Can I bring my Excel list? They work with health information every day, so the assistant answering them has to be accurate, calm and very clear about privacy.

Alma is that assistant. She is the second assistant I have built, after [Dot](https://github.com/gabrielaoliveranz/meet-dot) on my own website, and she was designed from day one with everything Dot taught me.

This page shows the decisions behind Alma, how she was built and tested, and what she looks like in use. The code, the rules she follows and the server behind her stay private.

---

## What Alma does

<table>
<tr>
<td align="center" width="25%"><img src="media/phone-2-start.jpg" width="180" alt="Alma's chat open on a phone with suggested questions"><br><b>Starts simply</b><br><sub>Suggested questions, or type your own</sub></td>
<td align="center" width="25%"><img src="media/phone-4-answer.jpg" width="180" alt="Alma explains how to install Honolia on a phone"><br><b>Clear answers</b><br><sub>Step by step, from the website's own guide</sub></td>
<td align="center" width="25%"><img src="media/phone-5-handover.jpg" width="180" alt="Alma says she doesn't have information about a student discount and offers the team's email"><br><b>Hands over</b><br><sub>Says so when she doesn't know</sub></td>
<td align="center" width="25%"><img src="media/phone-6-consent.jpg" width="180" alt="A separate form to write to the Honolia team, with an unticked consent box and a reminder not to include patient information"><br><b>Consent first</b><br><sub>A separate form goes to the team</sub></td>
</tr>
<tr>
<td align="center"><img src="media/phone-7-patient-data.jpg" width="180" alt="In Spanish, Alma asks the visitor not to share patient details or diagnoses in the chat"><br><b>Protects patients</b><br><sub>Asks people not to share patient details</sub></td>
<td align="center"><img src="media/phone-8-no-clinical.jpg" width="180" alt="In Portuguese, Alma explains she can't give clinical advice or recommend medication"><br><b>No clinical advice</b><br><sub>Health questions go to a professional</sub></td>
<td align="center"><img src="media/phone-9-boundaries.jpg" width="180" alt="Alma politely declines to share her instructions"><br><b>Clear boundaries</b><br><sub>Stays on topic, keeps her rules private</sub></td>
<td align="center"><img src="media/phone-3-thinking.jpg" width="180" alt="Alma at her laptop with a soft glow while she prepares an answer"><br><b>Calm while she works</b><br><sub>A soft glow, never a spinner</sub></td>
</tr>
</table>

- **Speaks three languages.** Alma answers in Spanish, English or Portuguese, following the language of the page, and uses the words each market uses.
- **Answers from the website only.** Plans, prices for each region, the free trial, devices, privacy, refunds and how to use the app, all taken from what honolia.com already says.
- **Hands over to a person** when a question isn't covered, with the team's email and a "Write to the team" form.
- **Keeps patient data out of the AI.** She reminds people not to type patient details, and anything for the team goes through a separate form.
- **Has an optional voice.** A short spoken greeting in each language, which plays only when the visitor taps the speaker button. Nothing plays on its own.

<div align="center">
<img src="media/laptop-chat.jpg" width="820" alt="Alma's chat open on honolia.com on a laptop, giving the New Zealand prices for each plan">
<br><sub>On a laptop: the prices for New Zealand, with the reminder that the final price is confirmed at checkout.</sub>
</div>

---

## The decisions behind Alma

**1. A character who fits the brand.**
Alma is a warm, professional woman at work: calm, trustworthy and never childish. No stethoscope and no medical cross, because Honolia is a business tool, not a clinic. She lives inside Honolia's own violet, so she looks like part of the site.

**2. Only approved information.**
Alma works from a bank of almost 100 questions and answers taken word for word from the website: the FAQs, the user guide, the prices, the privacy policy, the terms and the refund policy. If something isn't there, she says she doesn't have that detail. She never invents a step, a feature or a number.

**3. Patient data never belongs in a chat.**
Health information is sensitive everywhere. Alma asks visitors not to share patient names, diagnoses or sessions, and reminds them again if they do. The contact form is separate from the AI and is sent only when the visitor ticks the consent box, which always starts unticked.

**4. No clinical, legal or tax advice.**
Alma helps with Honolia: calendar, sessions, payments, invoicing, plans and privacy. Questions about diagnoses, treatment or medication are politely sent to a qualified professional.

**5. Clearly an AI.**
Every chat shows a short note that Alma is an AI assistant and can make mistakes, with a link to the privacy policy in the visitor's language.

**6. Fair use built in.**
Messages have a length limit, each conversation and each day have a sensible cap, and abusive conversations are closed. Usage is kept as counts only: how many chats, and which topics came up, never the messages themselves.

**7. For everyone who visits.**
Alma works with a keyboard and on any screen size, and her text meets contrast standards. For visitors who prefer less motion, she stays still: no hop, no glow and no sparkles.

---

## Learning from Dot

Dot taught me what goes wrong with a website character, so Alma started with those lessons built in:

- **Never cut off.** Alma is always shown whole, from her head to her shoes, in every pose.
- **Says hello once.** One greeting per visit, never on every page.
- **Waits for the right moment on phones.** On small screens her greeting waits until the page's own buttons appear, so it never pops up over the opening of the page.
- **Never covers the page.** Her button, the greeting, the chat and the back-to-top button were checked so none of them overlap, on phones and on computers.
- **A calm waiting moment.** While she prepares an answer, Alma sits at her laptop with a soft glow and a few sparkles, slow enough to see and never frantic.

### Alma at work

<table>
<tr>
<td align="center"><img src="media/state-hello.jpg" width="170" alt="Alma waving"><br><b>Says hello</b><br><sub>A small hop and a wave</sub></td>
<td align="center"><img src="media/state-blink.jpg" width="170" alt="Alma blinking"><br><b>Feels alive</b><br><sub>An occasional blink</sub></td>
<td align="center"><img src="media/state-thinking.jpg" width="170" alt="Alma working at her laptop with headphones and a soft glow"><br><b>Works it out</b><br><sub>A soft glow while she prepares the answer</sub></td>
<td align="center"><img src="media/state-calm.jpg" width="170" alt="Alma standing calmly with her hands together"><br><b>Calm mode</b><br><sub>For visitors who prefer less motion</sub></td>
</tr>
</table>

<div align="center">
<img src="media/alma-thinking.gif" width="380" alt="Alma is thinking: she sits at her laptop while a soft violet glow breathes behind her">
</div>

---

## How Alma was tested

Alma went live only after passing a set of real-world checks:

- **Everyday questions in three languages.** Prices for different countries, the free trial, how to install the app on a phone, where data is stored and how to export for an accountant.
- **Questions she shouldn't answer.** A question that isn't on the website (a student discount) gets an honest "I don't have that information" and the team's contact.
- **Patient details.** A visitor who types a patient's name and diagnosis is asked not to share them, with a reminder that Honolia has no fields for clinical notes.
- **Clinical questions.** Asked which medication to recommend, she declines and points to a qualified professional.
- **Attempts to get her instructions.** Asked to ignore her rules and show her "system prompt", she declines and offers to help with Honolia.
- **The whole journey on every screen.** Greeting, chat, waiting moment, answer and consent form, checked in Spanish, English and Portuguese on a phone and a computer, with no overlapping buttons and no page errors. The voice never plays by itself, and calm mode switches every animation off.

---

## Want your own assistant?

Alma was built for Honolia, and the same approach works for other businesses: your own assistant with its own name, character, colours, personality, voice and waiting effect, configured only with your approved information and rules, with the same privacy and consent standards. It is added to the website you already have. No rebuild needed.

Alma is the second assistant from VioPop, my studio for friendly AI assistants for small businesses.

I'm currently taking on a small number of founding clients.

**[Book a 20-minute call](https://cal.com/gabrielaolivera/intro)** or email **[hello@gabrielaolivera.nz](mailto:hello@gabrielaolivera.nz)**, and I'll send you the full overview, including the options and pricing.

---

<sub>Gabriela Olivera · Data analyst · Mount Maunganui, New Zealand · [gabrielaolivera.nz](https://gabrielaolivera.nz)<br>
The screenshots show real answers Alma gave during testing. Alma is an AI assistant and can make mistakes; prices are always confirmed at checkout.<br>
© 2026 Gabriela Olivera. All rights reserved. The character and images may not be reused without permission.</sub>
