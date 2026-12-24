---
order: 3
title: "Automated fee reminders"
headline: "A small script that took over the reminder emails"
summary: "Staff already colour-coded a spreadsheet to track fees. I turned those colours into automatic reminder emails, with no new tool for anyone to learn."
color: "#f7e6bd"
text: "#1d1607"
accent: "#8a4b00"

role: "Spotted it, specified it, built it with Claude"
dates: "2026"
status: "Still in use after I left"
stack: ["Google Apps Script", "Google Sheets", "Gmail", "Claude"]
links: []

visual: steps
steps:
  - "A staff member colours the cell: purple for owing, green for paid"
  - "The script reads the colours and finds who still owes"
  - "Each of those students gets a reminder email"
---

## The problem

I looked after the class lists for several student groups each month. Chasing unpaid fees meant writing each reminder email by hand, and many students still paid only on orientation day or when classes began.

## What I did

The team already tracked payments in a shared sheet: purple for fees owing, green for paid. I worked with Claude to write a Google Apps Script that reads the cell colour, collects the email addresses of students who still owe, and sends a ready-made reminder.

## The decision that mattered

**Build on the habit people already had.** A new payment tracker would have needed training and a second place to update. The script uses the colours staff were already filling in, so nothing changed for them.

## The result

More students paid before orientation, and I got back about an hour a day, by my own estimate. Earlier payment also meant seats and orientation kits could be confirmed in advance. The college still uses it.
