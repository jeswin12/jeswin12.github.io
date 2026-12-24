---
order: 3
title: "Automated fee reminders"
headline: "A small script that got more students paying on time"
summary: "Staff already colour-coded a spreadsheet to track fees. I turned those colours into automatic reminder emails, with no new tool for anyone to learn."
color: "#f7e6bd"
text: "#1d1607"
accent: "#8a4b00"

role: "Spotted it, specified it, built it with Claude"
dates: "2026"
status: "Still in use after I left"
stack: ["Google Apps Script", "Google Sheets", "Gmail", "Claude"]
links: []

visual: bars
bars:
  title: "Students paid up before orientation"
  items:
    - label: "Before"
      percent: 50
      show: "about 50%"
    - label: "After"
      percent: 70
      show: "about 70%"
      strong: true
  note: "My own estimate across about 80 students a month."
---

## The problem

Every month I looked after the class lists for about 80 students. About half hadn't paid by orientation day, and some still hadn't paid when classes began. Each reminder was a separate email written by hand.

## What I did

The team already tracked payments in a shared sheet: purple for fees owing, green for paid. I worked with Claude to write a Google Apps Script that reads the cell colour, collects the email addresses of students who still owe, and sends a ready-made reminder.

## The decision that mattered

**Build on the habit people already had.** A new payment tracker would have needed training and a second place to update. The script uses the colours staff were already filling in, so nothing changed for them.

## The result

By my estimate, students paying before orientation rose from about 50% to about 70%, and I got back about an hour a day. Earlier payment also meant seats and orientation kits could be confirmed in advance. The college still uses it.
