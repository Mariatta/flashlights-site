+++
title = "Introducing Flashlights"
date = 2026-11-25
authors = ["mariatta"]
description = "A web app for running the people side of a small community event: speakers, their sessions and the schedule."
image = "images/blog/hello-flashlights/introducing-flashlights.png"
imageAlt = "Introducing Flashlights: speakers, their sessions and the schedule."
tags = ["announcement"]
draft = true
+++

Flashlights is a web app for running the people side of a small community event: speakers, their sessions and the schedule. It started as the PyLadiesCon portal, and is now being used for the PyCon US Maintainer Summit: the summit's call for proposals opened on Flashlights on November 24.

For years, the summit and PyLadiesCon ran on Google Forms and spreadsheets, and many other community events likely still do. I know because I've run many of them myself. This post explains what Flashlights does, why I built it instead of sticking with forms, who it's for, and how you can use it for your own event.

*This post describes Flashlights as of v0.5.1. The [changelog](/changelog/) has what changed since.*

## What Flashlights does today

- **Speaker intake.** People propose a session and you say yes or no, or you invite the speakers you've already chosen. Organizers can add their own questions to the proposal form, and each question says who will read the answer.
- **More than one presenter per session.** Panels and co-presented talks are normal, not a workaround.
- **Session details in Markdown.** Write your abstract the way you write a README.
- **A timezone-aware schedule.** Speakers see their slot in their own timezone, with a personal calendar feed that stays correct if a slot moves.
- **Two-sided checklists.** A shared list of what each side has agreed to do, so speakers and organizers both know what to expect. More on this below.
- **Speakers and schedule on your event site.** Export or embed them, so your website reads from the same source instead of a copy.
- **Video transcription.** When switched on, the instance drafts each talk's transcript with Whisper on its own worker, and a person on the team reviews it. Recordings aren't sent to an outside service.
- **Teams and permissions.** Each team gets its permissions from a catalogue, with presets such as Organizers, Program and Proposal reviewers. A speaker liaison sees only the speakers assigned to them.
- **Edition after edition.** One instance serves your community year after year, with an edition for each event, and next year starts from this year's setup.

![The Your session part of the proposal form: a summary field holding Markdown with bold text, inline code, a bulleted list and a link, and a note under it saying Markdown is supported.](images/blog/hello-flashlights/flashlights-proposal.png)

Flashlights works alongside your event website. The PyCon US Maintainer Summit, for example, uses an Astro static site with the [Popular](https://popular.mariatta.ca) theme for its website, and Flashlights for speaker intake.

## Why not just Google Forms?

A form is good at one thing: collecting answers. A conference needs more than that, and the rest ends up in email threads and more spreadsheets.

![A speaker schedule kept in a spreadsheet, with made-up speakers. Cells are cut off, the same speaker appears in several rows with different email addresses and bios, a panel's co-presenters each take their own row, and the Notes column says things like "asked to move (email 3/2)", "swapped with Priya. sent email? (check)" and "speaker is in BRT not PT!! confirm time".](images/blog/hello-flashlights/speaker-schedule-spreadsheet.png)

**A form is not a scheduling app.** Once the schedule is out, speakers ask to move their slot. It happens every year, for good reasons. With a form and a spreadsheet, that request arrives by email. Someone copies it from the email into the spreadsheet, then copies it again into the conference website. Every copy is a chance for a mistake. In Flashlights, the change is made once, and your site reads from it. When the schedule is published, each affected speaker gets one email listing their changes, in their own timezone.

![An email from Flashlights with the subject The event schedule was updated. It greets the speaker by name, says the organizers just confirmed an update to the event schedule, lists the speaker's two sessions with their day and times in America/New_York, and links to the speaker's schedule page.](images/blog/hello-flashlights/flashlights-schedule-email.png)

![A speaker's schedule page in Flashlights: three sessions on Saturday 5 December with times in America/New_York, the speaker's two sessions marked Your session, and an Add to calendar link under each.](images/blog/hello-flashlights/flashlights-schedule.png)

Speakers can also subscribe to their own schedule in Apple Calendar, Google Calendar or Outlook, and their calendar follows every published change.

![The Subscribe in your calendar menu open on the schedule page, with buttons for Apple Calendar or Outlook (desktop), Google Calendar and Outlook.com, and a feed address to paste into any other calendar.](images/blog/hello-flashlights/flashlights-calendar.png)

**Speakers often submit more than one proposal.** With a form, that means filling in the form once per proposal. Every form has to ask for the speaker's details as well as the proposal, so the speaker types their name, email address, bio and photo again for every proposal. Organizers end up with the same person in the spreadsheet several times, sometimes with a different bio or a different email address in each row. In database terms, the data isn't normalized. For the speaker, it means handing over their email address and personal details again and again.

In Flashlights, a speaker is one person with one profile. They write their bio once, and every proposal they submit links to it. If they update their bio, it's updated everywhere.

**Being a speaker is more than showing up on the day.** Sometimes organizers want to review the talk ahead of time. Sometimes organizers have promo assets for speakers to share. And speakers expect things from us too: instructions on how to register, a registration code, their schedule, and details on how to present and what time to show up. Behind every event, organizers keep a checklist of all this. Most speakers don't know it exists, because they've never seen it: it lives in yet another spreadsheet that only the organizers can open. So the rest ends up in email threads and people's memories, and things get missed on both sides.

In Flashlights, each speaker has a checklist with two sides: what the speaker has agreed to do, and what the organizers have promised the speaker. Both sides can see it, so both know what to expect.

![A speaker's checklist for one workshop. Under Your to-dos: check the session title and summary, confirm the scheduled slot, share a link to the workshop materials. Under What we're preparing for you: invitation sent and session scheduled, both ticked, then promo materials, schedule confirmation and a day-of reminder, each with a due date and who on the team is on it.](images/blog/hello-flashlights/flashlights-checklist.png)

## What Flashlights is not

Flashlights is not a replacement for full-featured CFP tools with review workflows, scoring and anonymized reviews. It's designed for smaller events that don't need that process.

If you already run your CFP in another tool, you can keep doing that and invite your accepted speakers into Flashlights.

## Who Flashlights is for

Flashlights is built for small open source communities: meetups, summits, and community conferences run by volunteers in their evenings and weekends.

## A few choices made on purpose

- **No tracking.** No analytics, no tracking scripts.
- **Readable URLs.** A speaker's page uses a readable slug, not a numeric ID or a short random code.
- **Self-hosted where it can be.** Third-party services only when there's no decent self-hosted option. Even the CAPTCHA is self-hosted.

## What's next

The PyCon US Maintainer Summit will show me what works and what doesn't, and that will shape what comes next.

The PyLadies Vancouver meetup is next for Flashlights. A meetup runs several events a year, not one conference or summit a year, and I'll keep learning from that experience to see how Flashlights can serve it.

## Want Flashlights for your event?

Flashlights itself is free and open source, under the [GNU AGPL version 3](https://github.com/mariatta/flashlights/blob/main/LICENSE).

Flashlights is also under active development, and it's still going through many iterations. Deploying it for the PyCon US Maintainer Summit alone turned up more than a dozen bugs and issues. You can follow them on the [issues list](https://github.com/mariatta/flashlights/issues).

If you want to use it at this stage anyway, you're welcome to bring your own deployment. Here's what you need:

- **What you need:** PostgreSQL, Redis, an S3-compatible storage bucket (such as DigitalOcean Spaces or AWS S3) and an SMTP server for email (any provider, such as Mailgun), plus a server to run them on.
- **How:** the [docs](https://docs.flashlights.app/latest/) have the detailed steps.
- **How long:** an afternoon.

### Run it yourself

Flashlights is a Django app. You bring the server, the database and the file storage, and in return you own your infrastructure and your data. Nobody else holds your speakers' details.

This is a good fit if someone on your team is comfortable deploying and maintaining a Django app.

### Not ready yet?

If you'd rather wait until Flashlights is more stable, that's understandable too. There are other CFP tools out there, free and paid, and forms and spreadsheets are what the PyCon US Maintainer Summit and PyLadiesCon ran on for years.

### At a glance

| Option | What it costs | What you get |
| --- | --- | --- |
| Run it yourself | Your own hosting | Your own infrastructure and your own data. Runs with Docker or on any Heroku-compatible host. |
| Use another CFP tool | Free or paid, depending on the tool | Full-featured review and scoring, built for events with many proposals. |
| Stay with forms and spreadsheets | Nothing in money | What the PyCon US Maintainer Summit and PyLadiesCon ran on for years. Familiar to everyone, but schedule changes and speaker details are copied by hand. |

## Thank you

Thank you to the PSF Infrastructure team, who graciously deploy and host the PyLadiesCon portal, and Flashlights for both the PyCon US Maintainer Summit and PyLadies Vancouver, on the PSF's Cabotage. They have supported this work from the very beginning.

Thank you also to the PyCon US Maintainer Summit organizers for trying something new.

If you'd like Flashlights for your event, check the [docs](https://docs.flashlights.app/latest/).
