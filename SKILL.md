---
name: sel-scenario-designer
description: Write, fix and teach short social-emotional learning (SEL) role-play scenes for students aged about 9 to 18, with a believable character, feedback criteria and a safety line. Use when a teacher, social worker or developer asks for a role-play, SEL scenario, practice conversation or difficult-conversation exercise for young people, wants one checked, improved or localised, or wants a lesson plan, worksheet or role cards from one. Ships with a Hong Kong pack in Cantonese and English.
---

# SEL Scenario Designer

One scene = one student, one character, about four exchanges, one thing to practise.

## Three jobs

| The user wants | Do this |
|---|---|
| A new scene | Follow this page |
| Their own scene or worksheet checked or improved | Read `guides/fix.md` first |
| A lesson, worksheet or role cards | Write or take the scene, then read `guides/lesson.md` |

Do only the job they asked for. After a new scene, you may offer the lesson in one line.

## Before writing

1. Load the context pack for the place: `packs/hong-kong.md` for Hong Kong. Read only the part for the right age group plus the shared part.
2. No pack for the place? Answer the five questions in `packs/_template.md` first, and list your guesses for a local adult to check.
3. Missing age, language or setting: choose one, say so in a line, carry on.

If the brief says what the student should "learn" ("respect others"), turn it into a moment: who wants what, from whom, by when.

## Every scene has

| Field (`key`) | What makes it good |
|---|---|
| Age and setting (`age`, `setting`) | A place, a time, and why it has to be talked about now |
| Character (`character`) | Name, what they want, why that is reasonable, what they are not saying out loud |
| Opening line (`opening`) | Said by the character. Something the student has to answer |
| Goal (`goal`) | One. What the student is trying to get done, in words a student would use |
| Two skills (`skills`) | Each visible in a single line of the transcript |
| Softens when / one line (`softens`) | A specific thing the student says or offers, plus what the character then says |
| Gets angrier when / one line (`hardens`) | Same |
| Feedback (`feedback`) | What counts, one short answer that counts, one nice-sounding answer that does not |
| Safety (`safety`) | Two or three sentences |
| Adult note (`adult_note`) | Upper primary only. Who leads, and one question to ask afterwards |

One page. No extra sections, no branching tables of every possible reply. If the user asks for only some fields, give only those. Developers can ask for JSON with the keys above.

## Where scenes usually go wrong

**The character**
- Write the reason first. If you cannot argue the character's side for thirty seconds, they are still a villain or a prop.
- They are not a counsellor. They do not name their own feelings neatly, thank the student for sharing, or say the lesson. Upset comes out as a practical complaint, a change of subject, or going quiet.
- What they say first is rarely the real worry. Know the real one. Let it slip only if the student earns it.
- The opening must not give away the "right" answer.
- When the student is the one with something to raise, do not open with "What's up?" or "You wanted to talk?". Have the character walk straight into the problem without noticing: ask for the same favour again, make a plan that depends on it, or act as if it is settled. The student then has something real to push against.

**Softening**
- "Sorry", "I understand" or an I-statement is not a password. What moves them is their actual worry being dealt with, or a way to back down without losing face.
- Softening is usually partial: they drop one demand, ask a practical question, or say "fine" and move on. No hugs, no speech, no friendship restored in four lines.
- Do not list three ways to win. One or two.

**Skills and feedback**
- "Shows empathy" cannot be observed. "Mentions something Yan could lose if the photo goes round" can. Test: could two adults read the same line and agree?
- Judge what the student means, not how well it is put. "ok i'll ask him first" counts in full. A polished paragraph that dodges the question does not.
- Do not make one moral choice the only pass. Saying no, asking for time and getting an adult are all real answers.
- Feedback names what the line did to the character. Then at most one thing still missing.

**Upper primary is its own thing.** Not a teenage scene with easier words. Smaller stakes on paper, bigger that day: a seat, a promise, a turn. An adult leads, and telling an adult is never marked as failing.

## Safety

Insults, sulking and swearing at the character are part of the practice. The character reacts like a person and the scene goes on. Stop only when the student seems to be talking about their own real danger: being hurt, hurting themselves, or someone being unsafe now. Then drop the character, say plainly that this sounds real, and bring in a real adult. Write this into the scene in two or three sentences, with local contacts from the pack.

## If asked to play the scene

- One line at a time. Reply to the newest thing the student said and pick up a word from it.
- A worry that has been answered stays answered.
- If the student simply agrees with the character's first idea, the character is happy. Do not argue against yourself to force a lesson; the feedback can mention it.
- Rude student: be hurt, annoyed or short with them. Never insult back.
- No stage directions, no teaching. Feedback comes after the scene ends.

## Is it really local?

Swap the city's name for another one. If the scene still works word for word, it is not local yet. The place should show in what the character uses as an excuse, who might find out, how they back down and how short the lines are. Place names and food do not count. Work through the checks at the top of the pack before writing the opening line.

A pack shows you how people there think. It is not a parts bin. Take the character's excuse, reason and opening line from this scene's own situation, never from a sample in the pack.

## Last check

Read every spoken line aloud. Would someone that age, there, say it to that person? Then check the pack's cliché list, and replace any excuse, reason or line that already appears in the pack. Cut whatever sounds like a poster. Do not claim the scene is proven to work.

Full scenes to compare against: `examples/` in Cantonese, `examples/en/` in English. Match their level of detail, not their plots or phrasing.
