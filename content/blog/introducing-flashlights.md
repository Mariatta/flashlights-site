+++
title = "Introducing Flashlights"
date = 2026-12-07
authors = ["mariatta"]
description = "A web app for running the people side of a small community event: speakers, their sessions and the schedule."
image = "images/blog/introducing-flashlights/introducing-flashlights.png"
imageAlt = "Introducing Flashlights: speakers, their sessions and the schedule."
tags = ["announcement"]
+++

Flashlights is a web app for running the people side of a small community event: speakers, their sessions and the schedule. It started as the PyLadiesCon portal, and is now being used for the PyCon US Maintainer Summit: the summit's call for proposals opened on Flashlights on November 24.

For years, the summit and PyLadiesCon ran on Google Forms and spreadsheets, and many other community events likely still do. I know because I've run many of them myself. This post explains what Flashlights does, who it's for, and how you can use it for your own event.

*This post describes Flashlights as of v0.5.1. Read the [changelog](/changelog/) for up-to-date information.*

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

![The Your session part of the proposal form: a summary field holding Markdown with bold text, inline code, a bulleted list and a link, and a note under it saying Markdown is supported.](images/blog/introducing-flashlights/flashlights-proposal.png)

Flashlights works alongside your event website. The PyCon US Maintainer Summit, for example, uses an Astro static site with the [Popular](https://popular.mariatta.ca) theme for its website, and Flashlights for speaker intake.

## A closer look

Three parts of Flashlights do most of the work for speakers and organizers.

**Schedule changes are made once.** Once the schedule is out, speakers ask to move their slot. It happens every year, for good reasons. In Flashlights, an organizer makes the change in one place, and your event site reads from it. When the schedule is published, each affected speaker gets one email listing their changes, in their own timezone.

![An email from Flashlights with the subject The event schedule was updated. It greets the speaker by name, says the organizers just confirmed an update to the event schedule, lists the speaker's two sessions with their day and times in America/New_York, and links to the speaker's schedule page.](images/blog/introducing-flashlights/flashlights-schedule-email.png)

![A speaker's schedule page in Flashlights: three sessions on Saturday 5 December with times in America/New_York, the speaker's two sessions marked Your session, and an Add to calendar link under each.](images/blog/introducing-flashlights/flashlights-schedule.png)

Speakers can also subscribe to their own schedule in Apple Calendar, Google Calendar or Outlook, and their calendar follows every published change.

![The Subscribe in your calendar menu open on the schedule page, with buttons for Apple Calendar or Outlook (desktop), Google Calendar and Outlook.com, and a feed address to paste into any other calendar.](images/blog/introducing-flashlights/flashlights-calendar.png)

**A speaker is one person with one profile.** Speakers often submit more than one proposal. In Flashlights, they fill in their name, bio and photo once, and every proposal they submit links to that profile. If they update their bio, it's updated everywhere. Organizers see one person with all of their proposals, and speakers hand over their email address and personal details only once.

**Checklists that fit your event.** Being a speaker is more than showing up on the day. Sometimes organizers want to review their slides ahead of time. Sometimes organizers have promo assets for speakers to share. Each event's organizers have their own needs. And speakers expect things from us too: instructions on how to register, a registration code, their schedule, and details on how to present and what time to show up.

In Flashlights, you can define a set of checklists with two sides: what the speaker has agreed to do, and what the organizers have promised the speaker. Both sides can see them, so both know what to expect. And if you don't need checklists, that works too. Flashlights wants to stay flexible and fit your own workflow.

![A speaker's checklist for one workshop. Under Your to-dos: check the session title and summary, confirm the scheduled slot, share a link to the workshop materials. Under What we're preparing for you: invitation sent and session scheduled, both ticked, then promo materials, schedule confirmation and a day-of reminder, each with a due date and who on the team is on it.](images/blog/introducing-flashlights/flashlights-checklist.png)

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

| What | What it's for |
| --- | --- |
| A server | Runs Flashlights itself, which ships as a Docker image. Heroku and compatible hosts (such as Dokku), Azure Container Apps, Cabotage, or a plain server with Docker Compose all work. |
| PostgreSQL | The database. |
| Redis | The queue for background work, such as sending emails and processing uploads. |
| An S3-compatible storage bucket | Uploaded files, such as headshots and logos. Speaker files need a second, private bucket at the same provider. DigitalOcean Spaces and AWS S3 both work. |
| An SMTP server | Every email Flashlights sends. Any provider works, such as Mailgun. |

The [docs](https://docs.flashlights.app/latest/) have the detailed steps. Plan for an afternoon.

### Run it yourself

Flashlights is a Django app. You bring the server, the database and the file storage, and in return you own your infrastructure and your data. Nobody else holds your speakers' details.

This is a good fit if someone on your team is comfortable deploying and maintaining a Django app.

### Not ready yet?

If you'd rather wait until Flashlights is more stable, that's understandable too. There are other CFP tools out there, free and paid, and staying with the process and tools you already use is a fine choice.

### At a glance

| Option | What it costs | What you get |
| --- | --- | --- |
| Run it yourself | Your own hosting | Your own infrastructure and your own data. Runs with Docker or on any Heroku-compatible host. |
| Use another CFP tool | Free or paid, depending on the tool | Full-featured review and scoring, built for events with many proposals. |
| Stay with your current process | Nothing new | The workflow and tools your team already knows. Nothing to learn or move, and Flashlights will still be here if you want it later. |

## Thank you

Thank you to the PSF Infrastructure team, who graciously deploy and host the PyLadiesCon portal, and Flashlights for both the PyCon US Maintainer Summit and PyLadies Vancouver, on the PSF's Cabotage. They have supported this work from the very beginning.

Thank you also to the PyCon US Maintainer Summit organizers for trying something new.

If you'd like Flashlights for your event, check the [docs](https://docs.flashlights.app/latest/).
