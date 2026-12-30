# Prompts for your AI

Copy a prompt into your AI assistant. For the flight prompts, paste the table it gives you into **Import** on the site.

## Find your flights

### If your AI can read your email

Works with assistants connected to Gmail or Outlook. Change the year first.

```text
Find every flight I took in 2026 by searching my email.

Search the whole year plus the last three months of 2025, because flights are often booked early. Look for:
- airline confirmations, e-tickets, check-in reminders, gate changes and "how was your flight" surveys
- bookings made through travel sites, credit card travel portals and company travel agencies
- itineraries that someone forwarded to me

Search month by month, and open the emails instead of relying on previews. If a booking changed, use the latest version. Leave out bookings that were canceled or refunded, flights booked for other people, and flights I haven't taken yet.

Reply with one CSV code block and nothing inside it except the table. Use exactly this header row:
date,from,to,flight,departs,arrives,type,trip

Rules:
- One row per takeoff. A trip with a connection is two rows.
- date: the local departure date, written YYYY-MM-DD.
- from and to: three-letter airport codes, such as ORD.
- flight: airline name and number, such as Sample Air 101.
- departs and arrives: local times such as 2:15 PM. If it lands on a later day, write it in quotes with the date, such as "7:40 AM, Mar 9".
- type: work or personal. If you can't tell, write personal and tell me which rows you guessed.
- trip: a short name for the trip, the same on every flight in it.
- List flights in the order I flew them.
- Leave a cell blank if you don't know. Never guess a flight number, time or airport.
- Leave out confirmation codes, ticket numbers and payment details.

After the table, list:
1. flights with a booking but no sign that I actually flew
2. gaps where one flight lands in one city and the next leaves from another
3. months where you found nothing
```

### If your AI can’t read your email

Paste in confirmation emails, or upload screenshots of your airline app’s past trips.

```text
I'm going to give you flight confirmations, screenshots or past-trip lists. Turn them into one table of the flights I took.

Combine duplicates that describe the same flight. If two sources disagree, use the most recent one and tell me. Skip canceled flights and flights for other passengers.

Reply with one CSV code block and nothing inside it except the table. Use exactly this header row:
date,from,to,flight,departs,arrives,type,trip

Rules:
- One row per takeoff. A trip with a connection is two rows.
- date: the local departure date, written YYYY-MM-DD.
- from and to: three-letter airport codes, such as ORD.
- flight: airline name and number, such as Sample Air 101.
- departs and arrives: local times such as 2:15 PM. If it lands on a later day, write it in quotes with the date, such as "7:40 AM, Mar 9".
- type: work or personal. If you can't tell, write personal and tell me which rows you guessed.
- trip: a short name for the trip, the same on every flight in it.
- List flights in the order I flew them.
- Leave a cell blank if you don't know. Never guess a flight number, time or airport.
- Leave out confirmation codes, ticket numbers and payment details.

After the table, list anything you couldn't read or weren't sure about. If I say I have more to send, add the new flights and give me the full table again.
```

### To double-check the list

Paste this after you get a table back.

```text
Check the flight table you just gave me before I use it.

1. Follow my location from row to row. Point out any place where I land in one city and leave from another, and ask me how I got there.
2. Point out any trip with an outbound flight but no return.
3. Look for duplicates, and for the same flight listed under two airline codes.
4. Check each row against its source. Tell me which rows come from a booking only, with no check-in, boarding or survey email.
5. Check that every airport code is real and matches the city in the source.

Ask me about the problems first. Then give me the corrected table in the same CSV format.
```

### Tips for a complete list

- Check your work email too. Trips booked by an employer often never reach a personal inbox.
- Airline apps usually list past trips, which helps fill gaps the email search leaves.
- A booking doesn’t prove you flew. Skim the list for trips you changed or skipped.
- Remove confirmation codes and ticket numbers before you paste emails into an AI.
- Got to your next city by car, train or boat? Leave it out. The plane will start again from the next airport.

## Change or host the site

### To change the design

For a coding assistant that can open this folder.

```text
This folder is a website called Flight Lapse Visualizer. It is plain HTML and JavaScript with no build step. Read README.md and index.html first.

I want to change: [say what you want, such as a new color, a different year or my name in the title]

Keep it working on phones, keep the flights stored only in the visitor's browser, and don't add tracking. Show me how to preview it on my computer before I upload it.
```

### To put your own copy online

```text
Help me put this folder online for free with GitHub Pages. I'm new to GitHub, so go one step at a time and wait for me after each step.

Before anything is uploaded, search every file for personal details, such as my real flights, email address or confirmation codes, and tell me what you find. Then help me create a public repository, upload the files and turn on Pages from the main branch. Finish by opening the public link and checking that the globe loads.
```
