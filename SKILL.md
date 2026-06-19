---
name: humanizer
description: "Strip AI-isms from text. Add real voice, cut filler, sound human."
platforms: [linux, macos, windows]
---

# Humanizer Skill

Transform AI-generated text into natural, human-sounding writing.

## When to Use

User has AI-generated text that sounds robotic, generic, or obviously AI-written. Keywords: humanize, rewrite, make natural, remove AI-isms.

## The Problem

AI text has patterns humans notice:
- Empty hedging ("It's worth noting that...")
- Generic openers ("In today's fast-paced world...")
- Triple conjunctions ("Furthermore, additionally, moreover")
- Meta-commentary ("This article will explore...")
- Passive voice overuse
- Excessive qualifiers ("very", "really", "quite")

## Rules

### Cut These Phrases
- "It's worth noting that" → just say it
- "In today's fast-paced world" → cut
- "At the end of the day" → cut
- "Needless to say" → cut
- "It goes without saying" → cut
- "In conclusion" → cut or just summarize
- "This article will explore" → just explore
- "Let's dive in" → cut
- "Without further ado" → cut

### Fix These Patterns
- "Furthermore, additionally, moreover" → pick one or use "and"
- "It is important to note" → just note it
- "The fact of the matter is" → cut, state the fact
- "In terms of" → cut or rephrase
- "A significant number of" → "many" or "most"
- "In order to" → "to"

### Add These
- Specific examples over general statements
- Personal observations (when appropriate)
- Short sentences mixed with long ones
- Contractions (don't, can't, won't)
- Direct address ("you", "we")
- Questions to the reader
- Concrete details over abstractions

### Voice Adjustments
- **Academic → Conversational:** Reduce jargon, add examples
- **Corporate → Direct:** Cut buzzwords, use active voice
- **Blog → Personal:** Add opinions, anecdotes, specific details
- **Technical → Clear:** Explain terms, use analogies

## Workflow

1. Read the full text
2. Identify the AI patterns present
3. Rewrite preserving the original meaning and facts
4. Vary sentence length (short-medium-long rhythm)
5. Add specific details where generic
6. Read aloud test — if it sounds like a speech, rewrite

## Before/After Examples

**Before (AI):**
"It is important to note that artificial intelligence has fundamentally transformed the way we approach problem-solving in today's rapidly evolving technological landscape."

**After (Human):**
"AI changed how we solve problems. Not in some abstract future sense — right now, today, in the tools we already use."

**Before (AI):**
"There are several key factors that contribute to the success of this approach, including but not limited to improved efficiency, enhanced accuracy, and streamlined workflows."

**After (Human):**
"Three things make this work: it's faster, it's more accurate, and the workflow doesn't make you want to throw your laptop out the window."

## Pitfalls

- Don't change facts or data — only style
- Preserve technical accuracy in technical text
- Some AI-isms are fine in formal/academic contexts
- The goal is natural, not sloppy
