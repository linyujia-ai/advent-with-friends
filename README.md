# Advent With Friends

**[tryadventwithfriends.com](https://tryadventwithfriends.com)** is a free online Advent calendar that your friends fill with notes.

You make a calendar with 24 doors, send one link to your friends, and each of them leaves a short note behind an empty door. From December 1 to December 24 you open one door a day. There is no app to install and no account to create.

<p>
  <img src="screenshots/home.png" alt="Home page: a winter-night header with the create form and three themes" width="760">
</p>
<p>
  <img src="screenshots/calendar-cocoa.png" alt="A friend's view of a calendar in the Cocoa Cabin theme, with lit doors where notes are waiting" width="250">
  <img src="screenshots/owner-pine.png" alt="The owner's view in the Midnight Pine theme, reading the note behind door 1" width="250">
  <img src="screenshots/share-image.png" alt="The tall share image with the door grid and the calendar code, in the Frosted Berry theme" width="250">
</p>

## How it works

1. **Make your calendar.** Type your name, pick a theme (Midnight Pine, Cocoa Cabin or Frosted Berry) and create it. It opens with 24 empty doors.
2. **Send the guest link.** Drop it in a group chat, or save the tall share image with your calendar code on it.
3. **Friends fill the doors.** Each friend picks an empty door and a sticker, signs it, and writes a note of up to 200 characters. A friend can fill up to three doors and can hide their name.
4. **Open one door a day.** A door unlocks at midnight on its date, in the time zone the calendar was made in. Until then you can see who filled it, but not what they wrote.

## What makes it different

- **Personalized story cards & 6-second musical videos.** Design a winter card in six styles, ask your friends a question, let them add decorations, and export a 6-second video with music for Instagram or Snapchat Stories.
- **A private owner link.** There is no login, so most calendars like this are tied to one browser. Here you also get a private link that reopens your calendar as its owner on a new phone or after clearing your browser.
- **Notes stay sealed on the server.** The text of a note is not sent to the owner's browser before its day. Friends never see each other's notes. The person who wrote a note can reread or delete it, and owners can react to notes once opened.
- **Four languages.** [English](https://tryadventwithfriends.com/), [Français](https://tryadventwithfriends.com/fr), [Deutsch](https://tryadventwithfriends.com/de), and [Español](https://tryadventwithfriends.com/es), each with its own pages.
- **Late starts work.** If you make a calendar in the middle of December, doors whose date has already passed open as soon as a friend fills them.
- **You control your calendar.** The owner can delete any note or the whole calendar at any time.
- **No links in notes.** Notes are plain short text, so a calendar cannot be used to pass around spam links.

## Guides

- [Advent calendar note ideas: 100 short messages for friends](https://tryadventwithfriends.com/advent-calendar-note-ideas)
- [Online Advent calendar for friends: free, no app, no sign-up](https://tryadventwithfriends.com/online-advent-calendar-for-friends)
- [How Advent With Friends works: links, calendar codes and opening doors](https://tryadventwithfriends.com/how-it-works)
- [Last-minute Advent calendar: start any day in December](https://tryadventwithfriends.com/last-minute-advent-calendar)
- [Advent calendar for your best friend: 24 ideas](https://tryadventwithfriends.com/advent-calendar-for-best-friend)
- [Long-distance Advent calendar: free online ideas](https://tryadventwithfriends.com/long-distance-advent-calendar)
- [Group Advent calendar for friends, teams & classes](https://tryadventwithfriends.com/group-advent-calendar)

## Built with

Next.js on Cloudflare Workers, with a D1 (SQLite) database. Pages are rendered on the server, so the first screen arrives as plain HTML.

This repository holds the project description and screenshots. The application source is not published here.

## Feedback

Found a bug or have an idea? Open an issue in this repository, or write to hello@tryadventwithfriends.com.
