# WorkProof

**Did it? Prove it.** Log work wins as they happen, keep proof, and be ready for your appraisal.

**Try it:** https://kowshikkkkkk.github.io/workproof/

## Problem
People forget much of what they did by appraisal time, and the proof is hard to find later. (This is my starting assumption. I am testing it with users.)

## Who it is for
Working professionals who write weekly updates or appraisal self-reviews.

## What it does
- Type or speak a work win, and AI tidies it
- Attach proof files
- Get a weekly update and an appraisal summary, and ask AI to change them
- Count down to your appraisal date
- Watch a short demo

## Choices I made
| Choice | Why | Cost of that choice |
|---|---|---|
| No login | People can try it in seconds | No sync between devices |
| Data stays in the browser | Free and simple | Clearing browser data erases it |
| One shared AI key | No setup for users | Everyone shares one free limit |
| Block AI text with new numbers | Lowers the risk of made-up results | Some good rewrites may be rejected |

## Privacy
Wins and files are saved in your browser. Text you use with AI is sent through a Cloudflare Worker to Groq. The appraisal summary also sends file names and who can confirm. File contents are not sent. Anonymous usage events (such as a saved win) go to PostHog, without typed text or file names.

## Built with
A single HTML file on GitHub Pages, a Cloudflare Worker, and Groq (openai/gpt-oss-20b). All on free plans. Built with help from Claude.

## Status and next steps
A few people are testing it now. Next I will look at whether they come back, where they get stuck, and whether they need login and sync.
