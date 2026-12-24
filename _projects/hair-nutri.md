---
order: 1
title: "Hair Nutri"
headline: "An AI meal-planning app, shipped to Google Play testing"
summary: "A short quiz becomes a personal 7-day meal plan for hair health. I designed and built it solo, and put a code check between the AI and the user so allergies are never left to the model alone."
color: "#1d130d"
text: "#ffffff"
accent: "#f0a468"

role: "Solo builder: product, prompts, testing, release"
dates: "2026"
status: "Google Play closed testing with 12 testers"
stack: ["React Native (Expo)", "Supabase", "Claude API", "RevenueCat", "Google Play"]
links:
  - label: "Code on GitHub"
    url: "https://github.com/jeswin12/hair-nutri"

visual: phones
images:
  - file: "hair-home.jpg"
    alt: "Hair Nutri home screen showing that a 7-day plan is ready"
  - file: "hair-plan.jpg"
    alt: "Monday in the 7-day plan, with breakfast, lunch, dinner and a snack"
  - file: "hair-foods.jpg"
    alt: "Searchable food library with 59 foods and their nutrients"
---

## The problem

Most hair-loss products sell supplements. When diet is part of the cause, food is a sensible first step, but general advice doesn't fit your diet, your allergies or your kitchen.

## What I built

An Android app that asks about diet, lifestyle and hair, then has Claude write a 7-day meal plan with reasons, one-tap meal swaps and a grocery list. It also has a library of 59 foods, daily reminders, Google sign-in and a subscription paywall.

## Decisions that mattered

**Don't trust the AI with safety.** In testing, the model sometimes ignored an allergy, such as suggesting fish to someone with a seafood allergy. Now every plan is scanned in code. If it breaks a rule, the app sends it back to Claude with the exact violation, up to three tries. If it still fails, the user sees an error and not an unsafe plan.

**Handle answers that contradict each other.** An outside reviewer asked what happens to a pescatarian with a seafood allergy. I tested it, then changed the app to detect the conflict, switch to a safe diet and tell the user why.

**Keep the API key off the phone.** Anything shipped inside an app can be extracted. I moved every Claude call to a server function and capped it at 40 calls per device and 1,500 in total per day, so a leak or a bug can't run up the bill.

## Where it stands

It's live in Google Play closed testing with 12 testers. A Google Forms and Apps Script flow sends each new tester their install link by email. Public release is next.

## How it was built

Claude Code wrote most of the code. I wrote the specs and the prompts, reviewed the output, and tested each change on a phone.
