---
layout: post
title: "UI text overflow in Unreal: setting length limits for German, Russian and Japanese"
description: "How to give every UI string a length limit, tell the AI translator about it, and catch translations that would overflow a button or label."
---

You localize a menu, ship the German build to a tester, and the "Save & Quit" button now reads "Speichern und Beenden" in a box sized for the English text. UI overflow is one of the most common localization bugs in games, and it is easy to miss because the translation itself is correct. This guide shows how to catch it before a tester does, using the Length Check feature of the LocHub editor plugin for Unreal Engine 5.

LocHub's documentation gives the rule of thumb: German or Russian text often runs 30–40% longer than English, and English often runs far longer than Chinese. Those are tendencies, not guarantees, so the useful approach is to give each string a concrete limit and check every translation against it.

## How a limit is computed

Length Check gives each UI string a limit derived from its source text:

> limit = visible length of the source × the ratio for the culture, rounded up, plus Extra Characters

"Visible length" is what the player sees, not the raw character count:

- Format arguments such as `{0}` or `{PlayerName}` and rich-text tags count 0.
- A `|plural(...)`, `|ordinal(...)`, `|gender(...)` or `|hpp(...)` argument counts as its longest form.
- Chinese, Japanese and Korean characters, fullwidth forms, and most emoji in the blocks U+1F300–U+1F64F and U+1F900–U+1F9FF count 2. Other symbols count 1.
- Accents and other marks that draw no glyph of their own, and zero-width characters, count 0.
- The rich-text entities `&amp;`, `&lt;`, `&gt;` and `&quot;` count 1 each.
- A string whose source has nothing visible gets no limit.

The worked example from the documentation: "Save & Quit" has 11 visible characters. With the defaults (ratio `1.3`, Extra Characters `4`) the limit is 11 × 1.3 = 14.3, rounded up to 15, plus 4 = **19**. "Speichern und Beenden" is 21 characters, so it would be flagged. "Speichern & Beenden" is 19 and fits.

## Step 1: Open the settings

Go to **Project Settings > Plugins > LocHub > Length Check**.

![Project Settings > Plugins > LocHub > Length Check]({{ "/assets/11_length_check_settings.png" | relative_url }})

The settings that matter:

| Setting | Default | What it does |
|---|---|---|
| **Enable Length Check** | On | Turns the check on. The other settings are greyed out while it is off. |
| **Length Check Scope** | UI strings | **UI strings** checks only strings sent as widget text. **All strings** checks every string. |
| **Max Length Ratio** | `1.3` | How many times as long as the source a translation may be (1.0–5.0). |
| **Extra Characters** | `4` | Characters allowed on top of the ratio, so a short string such as "OK" or "Back" is not flagged for a few extra letters. |
| **Culture Ratio Overrides** | Empty | A different ratio for one culture or a whole language. |
| **Tell the Translator** | On | Sends each string's limit with the translation request. |
| **Length Severity** | Warning | **Warning** or **Must Confirm**. |

## Step 2: Decide which strings count as UI

With the default scope, only strings that LocHub receives as widget text are checked. A string counts as widget text when its manifest source location matches one of the wildcards in **Ui Source Patterns** (under the Push settings). The defaults are `*/UI/*`, `*/Hud/*`, `*/Widgets/*`, `*/Menus/*` and `*/WBP_*`.

If your widgets live somewhere else, for example `*/Frontend/*`, add that pattern. Otherwise those strings get no limit and nothing is flagged. If you would rather check everything, set **Length Check Scope** to **All strings** and every string gets a limit, so expect more flags.

## Step 3: Set a ratio per language

One global ratio is a compromise. Use **Culture Ratio Overrides** to set a different ratio for a single culture (`pt-BR`) or for a whole language (`de`, which then applies to every German culture). An exact culture wins over its language, and anything not listed uses **Max Length Ratio**. Ratios outside 1.0–5.0 are clamped, and a key that is not a culture or language code is skipped and named in the Output Log.

A reasonable way to pick values is to start from the documentation's 30–40% guidance for German and Russian, then measure against your own widgets: find the tightest buttons in your UI and see what actually fits. Your layouts decide the right number, not a general rule.

## Step 4: Japanese and Chinese sources, and Japanese targets

Because CJK characters count 2, the ratio behaves differently when CJK text is involved:

- **CJK source to a Latin-script language** (for example a game written in Simplified Chinese, translated into English): the documentation suggests starting around `1.8`, or setting it per culture in **Culture Ratio Overrides**. CJK characters already count 2, but a translation still usually needs more room than that.
- **Any source to Japanese**: lengths are counted by visible characters, with Japanese characters counting 2 whenever they appear. The documentation notes that English often runs far longer than Chinese, so check the first batch of output for each target and adjust that culture's override if the flags look too strict or too loose.

LocHub translates from the localization target's native culture, which you can set with **Setup Native Culture** under **Project Settings > Plugins > LocHub > Localization Target** when you first set up the target (see the earlier guide on localizing a Chinese-source game).

## Step 5: Choose how strict to be

**Length Severity** decides what happens to a translation over its limit:

- **Warning** (the default): the string is flagged in band Y and shown in the problem list. Nothing is blocked and you can approve it as usual.
- **Must Confirm**: approving or saving needs **Approve anyway** or **Save anyway**. An AI draft over the limit is written **Needs fix**, which the next translation job picks up and translates again.

Start with Warning to see how many strings are affected. Switch to Must Confirm once the ratios are tuned and you want the check to stop overflow from shipping unnoticed.

## Step 6: Let the AI know the limit

With **Tell the Translator** on, every string that has a limit goes to the AI together with that limit. The AI is asked to stay within it, counting visible characters the same way (placeholders and tags as 0, CJK characters as 2), and to prefer a natural shorter wording over abbreviations.

A draft that still comes back too long is sent back once per job for a shorter wording under **Warning**, and in every repair round, like any other warning, under **Must Confirm**. What is still too long after that stays an AI draft in band Y (Warning) or is written Needs fix (Must Confirm).

## Step 7: Review what is left

In the review UI, a string over its limit shows a message such as "Too long for the UI: 40/19 characters (Length Check in Project Settings)". The cell panel has a length counter under the edit box that shows visible characters against the limit and is highlighted once the text is over, so you can shorten a translation by hand and watch the count change as you type.

![A translation over its Length Check limit]({{ "/assets/16_length_check_hint.png" | relative_url }})

Because the counter uses the same rules as the check, it can differ from a plain character count: placeholders and tags count 0, and CJK characters count 2.

Changes to Length Check settings apply to the running LocHub service right away, or right after the current translation job finishes if one is running. Strings translated earlier keep their review band until the next job or an edit checks them again; the cell panel always checks against the current settings.

## What Length Check does not do

It counts characters. It does not measure rendered pixel width in your font, and it does not know the size of your widget. A string that passes can still overflow a narrow box with a wide font, and a flagged string might fit fine. Treat the limits as a cheap first filter and still look at the tightest screens in-game in each language.

## Summary

1. Keep **Enable Length Check** on and make sure **Ui Source Patterns** match where your widgets live.
2. Set **Culture Ratio Overrides** for the languages that differ most, and start CJK-to-Latin around `1.8`.
3. Start with **Length Severity** at Warning, then move to Must Confirm.
4. Leave **Tell the Translator** on so the AI aims for a fit up front.
5. Fix what remains in the cell panel using the length counter, then check your tightest screens in-game.

LocHub is on [GitHub](https://github.com/DmVergasov/LocHub) and [Fab](https://www.fab.com/listings/aaf6a7ae-e02e-4975-91b4-129e2456e491), and the full settings are described in the [documentation](https://app.notion.com/p/LocHub-3e7fed51161881b6be04fb732972cb38). LocHub is source-available under the Business Source License 1.1: free in production for personal projects, education, academic research, game jams and games given away free with no monetization; other production use needs a license purchased on Fab.

*Drafted by LocHub's AI assistant; every step and setting is checked against the LocHub documentation.*
