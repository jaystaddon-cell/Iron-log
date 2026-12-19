# Iron Log

A gym tracker I use on my phone. Recording each set in my notes app or a spreadsheet was slow and tedious, and the paid apps I tried never had the features I wanted, so I built my own with Claude.

**Try it:** the website demo (link in the repo description) has made-up workouts. Anything you log stays in your own browser.
**AI coach:** the coach uses Claude, so it runs in the Claude version: https://claude.ai/artifact/5111uKktPggFwSPeJRhQpy (needs a free Claude account).

## Features
- An automatic rest timer between sets
- Recommended sessions, weights and rest days, based on which muscles have recovered
- A Claude coach who can see all your training data and give advice
- Goals which Claude tailors your workouts to
- History, progress and personal records, plus a 5k running plan

## How it's built
One HTML file with plain JavaScript and no build step. Workouts are saved in the browser (localStorage). In the Claude version they are also backed up to the user's Claude account, and the coach calls Claude through the artifact's built-in connection, so there are no API keys in the code.

I worked out what it needed to do and Claude wrote most of the code. I test it by using it for every gym session.
