# How visitors meet TensorPass: a redesign of the AI Connect connect journey

An independent product design case study by **Ayodele Babalola**, December 2026. It is not affiliated with or endorsed by TensorPass.

[AI Connect](https://github.com/tensorpass/aiconnect) is TensorPass's open-source SDK. It lets a website add an AI chat that runs on each visitor's own AI account (ChatGPT, Claude, Gemini and others), so the site pays nothing for the AI. This case study looks at the moment a visitor first meets it: the free answers, picking an AI, getting AI Wallet or the TensorPass app, and approving the site.

**Figma file:** [TensorPass connect journey redesign](https://www.figma.com/design/amXzyhTxpiHWmvOugfxahl) (overview, today's screens, redesign, clickable prototype)

![Overview](images/00-overview.png)

## The problem

Visitors drop out between their last free answer and their first answer from their own AI.

The journey hides what it will ask next. It gives two different free allowances the same words. And it goes quiet once the visitor leaves the page to install the wallet or approve the site.

## Research

There were no user interviews for this study. The research is the visitor reports already filed in the AI Connect repository.

- **Source:** every issue about free answers, connecting, the wallet and signing in, open and closed, read on Dec 29, 2026.
- **About 160 open reports from visitors**, grouped by root cause (keyword groups of titles, then the main reports in each group read in full). The groups are in [research/issue-groups.csv](research/issue-groups.csv). Treat the counts as estimates.
- **Today's screens rebuilt from the code**, word for word, at commit [79b2bab](https://github.com/tensorpass/aiconnect/commit/79b2bab8c31c2f4a7d7b1407c6831016c322077f) (Dec 29), after the connect list was rebuilt on Dec 28 ([#1936](https://github.com/tensorpass/aiconnect/pull/1936)).
- **Earlier design proposals read first**, so this work builds on them rather than repeating them: [#629](https://github.com/tensorpass/aiconnect/issues/629), [#994](https://github.com/tensorpass/aiconnect/issues/994), [#1160](https://github.com/tensorpass/aiconnect/issues/1160), [#1428](https://github.com/tensorpass/aiconnect/issues/1428), [#1625](https://github.com/tensorpass/aiconnect/issues/1625).

| Step of the journey | Open reports (estimate) | What goes wrong |
| --- | --- | --- |
| 1. Free answers | about 27 | The promise depends on a state the visitor can't see, and the limit is learned by hitting it. |
| 2. Choose an AI | about 36 | Two allowances share the same words. Nothing says why to connect, who pays or what the site sees. |
| 3. Get the wallet | about 49 | The route (extension, app, Safari menu) is revealed after the tap. Phones hit dead ends. |
| 4. Approve in the wallet | about 26 | The page loses track of the wallet's window and keeps saying it is open. |
| Every step | about 23 | Wording and right-to-left layout in the five shipped languages. |

## Principles

1. **Say the allowance before it is used.** A number and a period, shown before the first question.
2. **Never give two allowances the same words.** "3 every 24 hours on this site" and "5 a week, shared across sites" read differently.
3. **Say what happens after the tap, before the tap.** Each choice names its route: an extension, the app, or a sign in on the page.
4. **Always one way forward with no install.** A visitor who can't install anything can still sign in on the page.
5. **The page always knows where the visitor is.** While they are in AI Wallet, the chat shows what it waits for and can bring the window back.
6. **The same journey in every language and direction.** Arabic and Hebrew get the same screens, mirrored.

## Before and after

| Today (main, Dec 29) | Redesign |
| --- | --- |
| ![Free answers used up today](images/T2-free-answers-used-up-today.png) | ![Free answers used up, redesigned](images/R2-free-answers-used-up.png) |
| The chat counted "free answers left on this site". The first choice then offers "5 free answers a week": same words, a new number and a new period ([#1744](https://github.com/tensorpass/aiconnect/issues/1744), [#1292](https://github.com/tensorpass/aiconnect/issues/1292)). "Extension" names what a row needs, not what will happen ([#1897](https://github.com/tensorpass/aiconnect/issues/1897)). | Both allowances carry their own period. Choices are grouped by what the visitor must do. Each line says what happens after the tap. The saved question is visible, and one line says what the site can and can't see ([#1827](https://github.com/tensorpass/aiconnect/issues/1827), [#1669](https://github.com/tensorpass/aiconnect/issues/1669)). |
| ![Waiting on AI Wallet today](images/T4-waiting-today.png) | ![Waiting on AI Wallet, redesigned](images/R4-waiting-on-ai-wallet.png) |
| "Its window is open", even after the window closed, with no way to open it again ([#2032](https://github.com/tensorpass/aiconnect/issues/2032), [#1794](https://github.com/tensorpass/aiconnect/issues/1794), [#1875](https://github.com/tensorpass/aiconnect/issues/1875)). | The steps the wallet waits for, with the current one marked, and Show AI Wallet to bring a lost window back. When the window closes, main's own "window was closed" wording appears at once (R5). |
| ![Android today](images/T3-android-today.png) | ![Android redesigned](images/R3-android-chatgpt-picked.png) |
| The phone route appears only after the tap, and there is no way forward when the app can't be installed ([#1357](https://github.com/tensorpass/aiconnect/issues/1357), [#1262](https://github.com/tensorpass/aiconnect/issues/1262)). | The route is named on the row before the tap (P1), shown as three steps, with a sign in that needs no install one tap away. |

## All redesigned screens

| Screen | What it covers | Reports it answers |
| --- | --- | --- |
| R1 · Before the first question | The allowance as a number, a period and a meter | [#2039](https://github.com/tensorpass/aiconnect/issues/2039), [#984](https://github.com/tensorpass/aiconnect/issues/984), [#1322](https://github.com/tensorpass/aiconnect/issues/1322), [#1536](https://github.com/tensorpass/aiconnect/issues/1536) |
| R1b · No free answers on this site | Opens on the choice instead of a promise | [#2039](https://github.com/tensorpass/aiconnect/issues/2039), [#2001](https://github.com/tensorpass/aiconnect/issues/2001) |
| R2 · Free answers used up (computer) | Two allowances, grouped choices, trust line | [#1744](https://github.com/tensorpass/aiconnect/issues/1744), [#1428](https://github.com/tensorpass/aiconnect/issues/1428), [#1934](https://github.com/tensorpass/aiconnect/issues/1934) |
| P1 · Free answers used up (Android) | The app route named on each row | [#1514](https://github.com/tensorpass/aiconnect/issues/1514), [#1846](https://github.com/tensorpass/aiconnect/issues/1846) |
| R3 · Android, ChatGPT picked | Three steps and a no-install fallback | [#1357](https://github.com/tensorpass/aiconnect/issues/1357), [#1543](https://github.com/tensorpass/aiconnect/issues/1543) |
| P2 · iPhone Safari, ChatGPT picked | Main's Safari step shown as step 2 of 3 | [#1846](https://github.com/tensorpass/aiconnect/issues/1846), [#1213](https://github.com/tensorpass/aiconnect/issues/1213) |
| P3 · Inside another app's browser | How to leave the in-app browser, question kept | [#802](https://github.com/tensorpass/aiconnect/issues/802), [#1963](https://github.com/tensorpass/aiconnect/issues/1963) |
| R4 · Waiting on AI Wallet | The wallet's steps and Show AI Wallet | [#1506](https://github.com/tensorpass/aiconnect/issues/1506), [#1875](https://github.com/tensorpass/aiconnect/issues/1875), [#1450](https://github.com/tensorpass/aiconnect/issues/1450) |
| R5 · Window closed before approving | Main's closed wording and two ways on | [#2032](https://github.com/tensorpass/aiconnect/issues/2032), [#1794](https://github.com/tensorpass/aiconnect/issues/1794), [#2042](https://github.com/tensorpass/aiconnect/issues/2042) |
| E1 · Returning visitor | Who is answering, use another AI, stop this site | [#794](https://github.com/tensorpass/aiconnect/issues/794), [#965](https://github.com/tensorpass/aiconnect/issues/965) |
| E2 · Weekly TensorPass answers used | The AI they already pay for first, then the plan | [#1493](https://github.com/tensorpass/aiconnect/issues/1493), [#1292](https://github.com/tensorpass/aiconnect/issues/1292) |
| E3 · AI Wallet is locked | The locked state in place of "Thinking" | [#1390](https://github.com/tensorpass/aiconnect/issues/1390) |
| E4 · Sign in cancelled | Main's cancel wording and two ways on | [#1956](https://github.com/tensorpass/aiconnect/issues/1956) |
| R6 · Arabic, right to left | R2 mirrored, "إضافة" for extension | [#1991](https://github.com/tensorpass/aiconnect/issues/1991), [#1573](https://github.com/tensorpass/aiconnect/issues/1573), [#1863](https://github.com/tensorpass/aiconnect/issues/1863) |

## Screen gallery

Every frame in the Figma file, exported at 2x.

### Today (main, Dec 29)

| | | | |
| --- | --- | --- | --- |
| ![T1](images/T1-free-answers-today.png) | ![T2](images/T2-free-answers-used-up-today.png) | ![T3](images/T3-android-today.png) | ![T4](images/T4-waiting-today.png) |
| T1 · Free answers | T2 · Free answers used up | T3 · Android, after tapping ChatGPT | T4 · Waiting on AI Wallet |

### Redesign

| | | | |
| --- | --- | --- | --- |
| ![R1](images/R1-before-first-question.png) | ![R1b](images/R1b-no-free-answers.png) | ![R2](images/R2-free-answers-used-up.png) | ![R3](images/R3-android-chatgpt-picked.png) |
| R1 · Before the first question | R1b · No free answers on this site | R2 · Free answers used up | R3 · Android, ChatGPT picked |
| ![R4](images/R4-waiting-on-ai-wallet.png) | ![R5](images/R5-wallet-window-closed.png) | ![R6](images/R6-arabic-rtl.png) | |
| R4 · Waiting on AI Wallet | R5 · Window closed before approving | R6 · Arabic, right to left | |

### More states

| | | | |
| --- | --- | --- | --- |
| ![P1](images/P1-android-free-answers-used-up.png) | ![P2](images/P2-iphone-safari.png) | ![P3](images/P3-in-app-browser.png) | ![E1](images/E1-returning-visitor.png) |
| P1 · Android, free answers used up | P2 · iPhone Safari, ChatGPT picked | P3 · Inside another app's browser | E1 · Returning visitor |
| ![E2](images/E2-weekly-answers-used.png) | ![E3](images/E3-wallet-locked.png) | ![E4](images/E4-sign-in-cancelled.png) | |
| E2 · Weekly TensorPass answers used | E3 · AI Wallet is locked | E4 · Sign in cancelled | |

## Prototype

The Figma file has two clickable flows on the Redesign page:

- **Computer:** from the first question to the waiting step and back.
- **Android phone:** from the app route to the no-install fallback.

## What it would take to build

- **Mostly wording.** The connect list, the free answers card and the waiting step already exist in `packages/react`. The changes go in `connectMessages.ts`, `webAccountMessages.ts` and `pickerMessages.ts`, in all five languages.
- **One new state for the waiting step.** It needs AI Wallet to report which step it is waiting on, and the SDK to pass it through. The wallet's code is not public, so that part is for the TensorPass team.
- **No new public API and no new option.** Normal behaviour changes for every site at once, in line with the project's direction rules.

## Limits of this study

- No visitors were tested. The findings rest on filed reports, which over-represent people who write issues.
- Report counts are keyword-based estimates.
- The Arabic wording is a draft and needs a native speaker's review.
- Whether a web sign in works inside each in-app browser (P3) still needs checking.

## About

I'm Ayodele Babalola, a product designer working on AI products. Portfolio: [bamdalas.com](https://www.bamdalas.com) · GitHub: [bamdalas6](https://github.com/bamdalas6)

Research synthesis and first drafts were AI-assisted. The design decisions are mine.
