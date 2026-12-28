# AI usability audit kit

Everyday AI prompts, plus a checklist and a practice screen for auditing an interface with AI and working out which findings to trust.

Made by [Shrinivas Shinde](https://linkedin.com/in/shrinivasvshinde) for masterclass "AI-Powered Usability Audits". If it helps you, please star the repo.

**Jump to:** [Everyday AI basics](#everyday-ai-basics) · [Run a usability audit](#run-a-usability-audit) · [Licence](#licence)

## Everyday AI basics

These work in Claude, ChatGPT, Gemini and similar tools.

| Do | Don't |
| --- | --- |
| Say who it's for and what you need it for | Paste passwords, bank details or anyone's private information |
| Give an example of what good looks like | Upload confidential work or client files unless your company allows that tool |
| Ask for one thing at a time | Trust an answer because it sounds confident |
| Tell it the length and format you want | Submit its work as yours where that isn't allowed |
| Check facts, numbers and links yourself | Say "users said" when only the AI said it |
| Try your own answer first, then compare | |

### Basic prompts

Change the words in square brackets.

**Learn something**

```text
Explain [topic] to me as a beginner. Use one everyday example,
then ask me 3 questions to check I understood.
```

**Improve your writing**

```text
Fix the grammar and make this clearer. Keep my tone and meaning,
and list what you changed: [paste text]
```

**Summarise**

```text
Summarise this in 5 points for [who]. Use only what's in the text,
and tell me if anything is unclear: [paste text]
```

**Get ideas**

```text
I need ideas for [goal]. My limits are [time, budget, tools].
Give me 5 different options with one downside each.
```

**Make a decision**

```text
I'm choosing between [A] and [B]. What matters most to me is [priorities].
Ask me 3 questions before you suggest one.
```

**Get honest feedback**

```text
Review this as a strict [teacher/design lead]. Give me the 3 biggest
problems and how to fix each: [paste work]
```

**Check the answer** (if you remember only one, make it this)

```text
What in your last answer could be wrong or out of date?
What should I verify myself?
```

## Run a usability audit

1. Open the [practice screenshot](practice/zipperbus-practice-screen.png). Zipperbus is a made-up bus booking app with usability problems planted in it.
2. Take two minutes and write down every problem you can see.
3. Give the screenshot and the [audit prompt](prompts/01-audit-one-screen.md) to Claude, ChatGPT, Gemini or any AI tool that accepts images.
4. Compare its list with yours, then put every finding through the three questions below.
5. Download [practice/index.html](practice/index.html), open it in a browser and tap through it. What did the screenshot hide?

## What's inside

| File | Use it to |
| --- | --- |
| [Audit one screen](prompts/01-audit-one-screen.md) | Get specific findings from a screenshot |
| [Check a flow](prompts/02-check-a-flow.md) | Find problems between screens |
| [Question the findings](prompts/03-question-the-findings.md) | Make the AI argue against itself |
| [Write up a finding](prompts/04-write-up-a-finding.md) | Turn a checked finding into something a developer can fix |
| [Checklist](checklist.md) | Check, score and record findings |
| [Practice screen](practice/) | Try all of this safely |

## The method

| Step | Who | What |
| --- | --- | --- |
| Frame | You | Decide who the user is and what they are trying to finish |
| Capture | You | Screenshot every screen in the task, plus errors and empty states |
| Prompt | AI | Ask for findings with a place, a reason and an effect |
| Check | You | Test each finding against the real product |
| Report | You | Set the severity and write the fix |

## Three questions before you keep a finding

1. Can I point to it on the screen?
2. Does it hurt this user, on this task?
3. Does it happen in the real product?

Three yeses, keep it. Any no, drop it or note it as a question.

## Before you upload a screenshot

- Hide real names, phone numbers, emails and payment details.
- Don't upload confidential or unreleased screens unless your company allows that tool.
- Don't write "users said" about something an AI said.

## Read more

- [Synthetic heuristic evaluation](https://arxiv.org/html/2507.02306v1), Zhong, McDonald and Hsieh, 2025
- [Can GPT-4o evaluate usability like human experts?](https://arxiv.org/abs/2506.16345v1), Guerino et al., 2025
- [Catching UX flaws in code](https://arxiv.org/abs/2512.04262v1), 2025
- [Baymard and AI tool accuracy](https://www.nngroup.com/articles/baymard-ai-tool-accuracy/), Nielsen Norman Group

## Licence

© 2026 Shrinivas Shinde. Shared under [CC BY-NC 4.0](LICENSE): use it, share it and adapt it with credit, but not commercially. To use it in a paid course or product, [message me first](https://linkedin.com/in/shrinivasvshinde).

Suggested credit: "AI usability audit kit by Shrinivas Shinde, CC BY-NC 4.0", with a link to this repo.
