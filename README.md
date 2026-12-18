# Solunivo Assistant model

A small language model that reads what a person says to a calendar app and
writes it as JSON: the calendar entry for "Lunch with Tom tomorrow at 1",
then "make it 2", "invite Anna", "every Friday except in August"; since
v2, what to search for in "find 90 minutes for focus next week,
mornings"; since v4, what to look up for "when did I last have lunch
with Sarah?"; since v5, the calendar or list the words name ("put
it in my Work calendar") and what to do with an entry a question found
("plan another one next Friday"); since v6, the events in a text a
person pastes, shares or photographs (a mail, a chat, a booking, a
poster); and, since v7, every slot of a schedule (a conference
programme, a festival's stages, a club's fixtures), read a piece at a
time. It is [Qwen3.5 0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)
fine-tuned for these jobs, told which one by the prompt's first line,
and it runs in [Solunivo](https://solunivo.com)'s Assistant, its find a
time, Ask your calendar and capture through llama.cpp: on the iPhone with
[llama.rn](https://github.com/mybigday/llama.rn), on the Mac with
llama.cpp's own `llama-server`, the same commit. The app downloads it
once, when the person asks for it.

## Files

Each version is a [release](../../releases) of this repository: the model
file the app downloads, and the adapter it was made from.

| Version | File | Bytes | SHA-256 |
| --- | --- | --- | --- |
| v8 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `0c498ac513afba72ed3dd49fb472b4d85ff3195b8dc05d1710700dfb5b6493ce` |
| v8 | `solunivo-assistant-lora.zip` | 40,027,694 | `8e1146d84e6dc8fe47adba45e915e1f37c152982d6336195762cd5266256777d` |
| v7 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `083ab34ef0ed6c994197339ddfb64ea6ce8329ea02b44cecc8f5c646f01fbe76` |
| v7 | `solunivo-assistant-lora.zip` | 40,027,897 | `ec3ff157be82269e88ce7dd985e46ce61ea83952594d399d03740cae9f51c003` |
| v6 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `193620285363edf3d2dd0f2349b23e8446d97ac5f3373c6f02da03b2ea9a1f27` |
| v6 | `solunivo-assistant-lora.zip` | 40,021,165 | `466acef50566aae00c557a9bdba4e59872f9ea80df0517554f66c751ca4251c3` |
| v5 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `6a9eb74437d06513d161113a84c02ad3506ee9541339ad3daf7949a02d91152c` |
| v5 | `solunivo-assistant-lora.zip` | 40,029,991 | `04ddd2ea9b02fafeadf7fb81ad55d363053523093cec1076866aa2d89a37d793` |
| v4 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `6e00022a5a16cff634c05d5576c6f7abd68c16f1a9d59d72cd147ccba5f318a0` |
| v4 | `solunivo-assistant-lora.zip` | 40,025,472 | `43b238b186156a0509155ddf449a962c5a51d801de9d1f716d16575ab3a121c1` |
| v3 | `solunivo-assistant-q8_0.gguf` | 833,590,240 | `0eeb51dc151ad1963fa5742b50db2d0c1fb8a0602ce725f37df81243bdf4e545` |
| v3 | `solunivo-assistant-lora.zip` | 40,039,089 | `4d7626c5d245f866099fa339ab10a0b14eb30f22dd0f40a34a1946f7d56aa909` |
| v2 | `solunivo-assistant-q8_0.gguf` | 833,592,288 | `cfae339ce992836c607e123fc2108d21ab02f79ede77f409ec08309888f38230` |
| v2 | `solunivo-assistant-lora.zip` | 40,043,542 | `daba09152c56ecbd503658467e244d7e4686a87d71cd8502671e7bae8b364a1e` |
| v1 | `solunivo-assistant-q8_0.gguf` | 833,592,288 | `954ca95027feb405e2f98ef26fdeb0814d2fdbf4bd2ebddbeb9e9c321ba838d3` |
| v1 | `solunivo-assistant-lora.zip` | 40,055,673 | `2817c38384c3bf2bc57532b8cd4a179c07357a4a9b9e5841bdcf34dbe5cac65a` |

GGUF, quantized to Q8_0 with llama.cpp. v8 was converted and quantized
with the commit Solunivo runs it on, llama.rn 0.13.0-rc.13's
(`6d0716cf`), and its bench scores below were read with that commit's
`llama-server`. v3 to v7 were converted and quantized with the commit
llama.rn 0.13.0-rc.12 vendors (`ef3848f9`), v1 and v2 with v0.8.0
(`8642541`), the version llama.rn vendored then. v7's bench scores were
read with `ef3848f9`'s `llama-server`. The later
converter writes each recurrent layer's two pairs of input projections as
one tensor a pair (the files since v3 have 299 tensors, v2's 335): a
llama.cpp from before that layout may not read them.

The zip holds the LoRA adapter as [mlx-lm](https://github.com/ml-explore/mlx-lm)
wrote it (`adapters.safetensors`, `adapter_config.json`) and, for v1 and
v2, its training settings (`lora.yaml`; those of v3 on are in their
`adapter_config.json` and in `train/lora.yaml` of nikgraf/calendar).
Written into the base model at revision `2fc0636` with `fuse_hf.py` (in
nikgraf/calendar, below), it gives the very weights the GGUF was converted
from, byte for byte, so another quantization needs no new training run.

In this repository, per version:

- `data/<version>/`: the training data (see below).
- `reports/<version>/`: the bench reports the scores below come from,
  which the bench can compare a later model with (`MODEL_BENCH_COMPARE`),
  and the model's answers to the held-back turns. Since v5 a case kept
  unseen shows only whether it passed: its words, its id and the
  model's answer stay out, as in every table the bench prints
  (`held-back-answers.jsonl`: the prompt, the teacher's answer as `want`,
  the model's as `got`).

## Where it comes from

- **Base model:** `Qwen/Qwen3.5-0.8B` at revision `2fc0636`, Apache License
  2.0, by the Qwen team (Alibaba Cloud).
- **What was changed:** a LoRA (rank 16, every layer; batches of 4
  examples, gradients summed over two; three passes: 18,883 batches for
  v8, 18,876 for v7, 16,854 for v6, 14,252 for v5, 12,867 for v4, 10,360 for v3, 8,328 for v2, 4,496
  for v1) was trained on the examples below with
  [mlx-lm](https://github.com/ml-explore/mlx-lm), merged into the base
  weights, converted to GGUF and quantized. Since v6 an example may be
  2,048 tokens long (a text and its events; 1,024 before), which v6 to
  v8 trained with `chunked_lora.py` (nikgraf/calendar): mlx-lm with Qwen3.5's
  recurrent layers run in chunks, so a long row fits in memory. The
  tokenizer and chat template are the base model's. v8's adapter is its
  run's last: of the five looked at, it agreed most often in all and on
  the held-back turns. v7's adapter is the
  one saved at batch 13,000: of the ten looked at, it agreed most often
  in all, on how many events a text holds and, with the last, on
  questions; the two saved beside it agreed less. v6's adapter is the
  one saved at batch 16,000: of the nine looked at, it agreed most often
  on the held-back turns and on how many events a text holds, and as
  often as the last in all. v5's adapter is its run's last: of the eight
  looked at, it agreed most often on the held-back turns, as often as
  any on find-a-time sentences and one question short of the most. v4's
  adapter is the one saved at batch 12,000: of
  the nine looked at, it agreed most often on find-a-time sentences and,
  with one other, most often in all. v3's is the one saved at batch
  10,200: of the eight looked at, it agreed most often with the held-back
  answers.
  v2's is its run's last; the checkpoint with the lowest validation loss
  agreed less often with the held-back answers.
- **Training data:** v8: 25,177 examples (1,325 held back): 16,670
  first phrases and follow-ups to a draft, 2,485 find-a-time sentences,
  2,329 questions, 3,693 texts or pieces of one.
  v7: 25,167 examples (1,325 more held back to check
  the result): 16,660 first phrases and follow-ups to a draft, 2,485
  find-a-time sentences, 2,329 questions, 3,693 texts or pieces of one.
  v6: 22,471 examples (1,187 held back): 15,795 first phrases and follow-ups to a draft, 2,212
  find-a-time sentences, 2,329 questions, 2,135 texts. v5: 19,002
  examples (1,011 held back): 14,461, 2,212 and 2,329. v4: 17,154 examples (910 held
  back): 13,287, 1,939 and 1,928. v3: 13,812 examples (726 held
  back): 11,873 and 1,939. v2: 11,103 examples (598 held back): 9,155 and
  1,948. v1: 5,994 turns (330 held back). English and German. All of it
  is synthetic. The phrases, the made-up people and places in them,
  since v5 the names of calendars and lists and since v6 the texts were
  written by DeepSeek V4-Pro from written briefs; the answers by
  DeepSeek V4-Flash with brief thinking, through DeepSeek's own API, in
  November 2026 and, for v3's new phrases, all of its answers to a
  calendar phrase, v4's questions, v5's new threads, v6's threads and
  texts, v7's and v8's, December 2026.
  Since v3 an answer
  is the one most of three of the teacher's answers agree on, part by
  part. DeepSeek V4's weights are
  MIT-licensed, and DeepSeek's Open Platform Terms of Service (effective
  2026-04-29), section 4.2(3), allow using its outputs for "training
  other models (such as model distillation)". No user data, no personal
  data, and no output of Claude or any other Anthropic model went into
  the data. Every email address in it is under `example.com`. Told to
  write `first.last@example.com`, the generator still put 225 addresses
  at other domains into v6's texts, most at firms it made up, some at
  real companies' and cities' domains; the published copy moves each
  under example.com (`bookings@skyhighair.example.com`), so its rows
  differ from the ones v6 was trained on in those domains alone. Since
  then the code that makes the data moves every address in an answer
  before it is written.
- **The code** that made the data, trained the model and scores it is in
  [nikgraf/calendar](https://github.com/nikgraf/calendar), under
  `apps/desktop/e2e/bench/` (`train/README.md`; since v6 `train/round.sh`
  runs a round step by step), and the code that asks it
  in the app is `packages/ai/src/tuned.ts`.

## The training data (`data/v8/`, `data/v7/`, `data/v6/`, `data/v5/`, `data/v4/`, `data/v3/`, `data/v2/`, `data/v1/`)

Each step's output, in the order the steps ran (`train/README.md` in
nikgraf/calendar says how each was made). v2 keeps v1's threads and adds
briefs for what v1 missed (time shifts and lengths, guests removed,
alerts added or dropped, repeats stopped, all day instead, renames) and
find a time's sentences. v3 keeps v2's threads and its find-a-time files
as they are, answers every thread again on a prompt that states five
readings (where a journey goes stays in the title and is no place; a
to-do's place stays in its title; days said as a span are one entry of
several days; something to do at a place at a clock time is an event
there; an outing happens at the place named), and adds 3,700 threads
from 148 briefs: those five readings, each beside the reading it is told
from, what v2 missed (a place narrowed or a guest changed in a later
turn, turns that count from the draft, a typo in the day), and every
earlier thing to exercise written the way a speech recogniser writes a
phrase down. v4 keeps v3's threads and find-a-time files as they are,
adds the 816 threads v3's run left unanswered (answered the same way on
2026-12-04), and adds Ask your calendar's questions: 1,760 threads from
88 briefs (two languages, four ways of asking, from the latest, the next,
how many and a list to calendars, kinds, spans of days, follow-ups and
words that ask nothing), 1,575 of them kept and answered. v5 keeps v4's
threads, sentences and questions as they are and adds 550 threads from
22 briefs that name a calendar or a to-do list (each with names of its
own, written with it and shown to the teacher; 506 kept), 300 threads
from 12 briefs said to an entry made before, another one like it or a
change to it (asked with nothing said before, as the app asks a saved or
copied entry's first turn; 267 kept), 240 question threads from 8 briefs
whose follow-ups plan another one like the entry found or change it
(answered `{"act":"new"}` or `{"act":"change"}`; 202 kept), and 300
find-a-time sentences from 10 briefs that name nothing to plan, left
untitled. Every other thread keeps its answer and is shown names drawn
from `containers.json` at export, never one that shares a word with its
turns: of 300 first phrases asked again with drawn names, no answer
named a calendar or a list. v6 keeps v5's files as they are and adds
1,200 threads from 60 briefs (1,040 kept): a copy of an entry that waits
on today until the next turn says its day, a stretch counted from the
day of that entry ("two weeks after that") or from today ("another one
in three weeks"), an entry moved by a stretch from its own day ("push it
back two weeks"), and a holiday on a fixed date said by its name. It
adds capture: 2,312 texts from 238 of 240 briefs (ten kinds of text, from
invitations, replies and bookings to what text recognition reads off a
poster or a screenshot, and texts with no event; two languages; short,
middle-length and long; four rounds, each with other names, another
today and three other things to cover), each answered three times.
2,247 of them become examples; 65 do not, their days coming from a
repeat the text never writes out. And it leaves out, in every round, a
follow-up whose answer is a date worked out from an amount of time,
which the app turns down: 71 turns, among them v5's that taught such
dates. v7 keeps v6's files and adds 540 schedule texts from 180 briefs
(six kinds: a conference, a club's fixtures, a day's plan, a course, a
season's programme, a festival; 270 English, 270 German), each read as
the app reads it, a piece at a time: 1,624 pieces, each answered on its
own with every row that has a time. v6's texts the app now reads in
pieces, or whose answer stopped at the old cap of eight, were answered
again, as were the eight texts of the two v6 briefs that had timed out.
It adds 300 threads from 12 briefs that say a calendar or a list the
person does not have ("in my running calendar"; 265 kept), where a turn
whose answer files the entry under a listed name the words never say is
left out (nine turns), 500 threads from 20 briefs written as the speech
recognisers write a phrase (a full stop or a comma at each pause, times
now as words and now as digits, a name without its accents; 421 kept),
and 300 find-a-time sentences over the coming two weeks or every day but
some. v8 keeps v7's files and answers again the 4,737 threads where its
teacher's three answers had differed, or where a weekday may have been
said on that same weekday, under four readings Solunivo settled
(below, v8): 4,348 of them, the rest now close to a bench case. Each
thread is now said at a time of day too (`clock`, 07:00 to 22:55), which
the teacher is told. Counts are v8's:

| File | What it holds |
| --- | --- |
| `names.json` | The made-up people and places the phrases may name. |
| `containers.json` | The made-up names of calendars and to-do lists (since v5), 40 of each in each language, which a thread without names of its own is shown at export. |
| `threads.jsonl` | The practice threads as written, each with the brief it was written for (language, way of writing, what it exercises) and, since v5, the calendars and lists it names: 13,158. |
| `labelled.jsonl` | The 11,917 threads answered (v4's to v7's, and v8's 4,348 answered again), each with the day it is said on, since v8 the time of day for a thread answered then, and, for every turn, the teacher's three answers (`votes`), the one kept (`answer`) and how many of the three it stands for (`agreed`). 11,745 threads pass the rules (repeats, phrases close to a bench case and copies of a brief's example left out). |
| `said.jsonl` | For every turn: how the words gave the day (by its number, as an amount of time, since v8 by a weekday's name, otherwise, or not at all), the start and the end (a clock time, an amount later or earlier, a length), since v3 the last day of several (by its number, as a count of days), the weekdays a repeat rules out, and whether they ask for no notification. |
| `finder.jsonl` | Find a time's sentences as written, each with its brief: 2,766 (since v2, unchanged in v3 and v4; v5 and v7 add 300 each). |
| `finderLabelled.jsonl` | The 2,639 kept, with the day each is said on and the teacher's answer through the app's finder prompt (since v2). |
| `askThreads.jsonl` | Ask your calendar's questions as written (since v4), each with its brief: 2,000 threads of a question and its follow-ups. |
| `askLabelled.jsonl` | The 1,777 kept (since v4), with the day each is asked on and, for every question and follow-up, the teacher's three plans (`votes`), the one kept (`answer`) and how many of the three it stands for (`agreed`). |
| `captureTexts.jsonl` | The texts for capture as written (since v6), each with its brief (kind of text, language, length, round): 2,860. |
| `captureLabelled.jsonl` | The same texts answered (since v6), each as the app's prompt holds it: 2,131 whole and, since v7, 1,895 pieces of a longer text or a schedule (`piece`), with the day it is read on and the teacher's three answers (`votes`), the one kept (`answer`) and how many of the three it stands for (`agreed`). |
| `train.jsonl`, `valid.jsonl` | The chats the model was trained on (v8: 25,177) and checked on (1,325): the prompt the app sends, and the answer to learn. They come from 11,745 of the answered threads (172 are left out, a phrase of theirs being close to a bench case), 2,617 of the finder's sentences, 1,774 question threads (2,449 questions with their follow-ups) and 3,883 texts or pieces (15,920 events; 578 with none). |
| `stats.json` | Counts: by language, first phrases and follow-ups, how days and times were said, the finder's sentences, since v3 the turns whose three answers were not all the same (v8: 2,161 of 17,634; v7: 4,175 of 17,624), since v4 the questions, since v5 the rows by brief and by job, the prompts with a calendar or list line and the answers that name one, and since v6 the texts. |

The 816 threads v3's run left were not a random part. 780 of them are
German threads of six kinds of edit to a draft (a time shifted, alerts,
to-do or event, a new title, guests, repeats), whose briefs come last in
their round. So v3's run answered 7 of 900 such threads of the earlier
rounds in German and 785 of 900 in English; v4's has 787 and 820.

## How to ask it

One user turn, thinking off (`enable_thinking: false` in the chat
template), greedy decoding (temperature 0). The answer is one JSON object.

A first phrase:

```text
Calendar entry as JSON.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, Sat 2026-11-14, Sun 2026-11-15, Mon 2026-11-16, Tue 2026-11-17, Wed 2026-11-18, Thu 2026-11-19, Fri 2026-11-20, Sat 2026-11-21, Sun 2026-11-22, Mon 2026-11-23, Tue 2026-11-24, Wed 2026-11-25
Phrase: Lunch tomorrow at 1
```

A later turn, with the draft as it stands and what was said before:

```text
Calendar entry as JSON, after the change.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Draft: {"kind":"event","title":"Lunch with Tom","date":"2026-11-13","startTime":"13:00","endTime":"14:00","location":"Café Roth","guests":["tom.baker@example.com"],"reminders":[30]}
Said before: ["Lunch with Tom tomorrow at 1"]
Now: make it 2
```

The answer is the whole entry after the turn, with only the parts that have
a value, in this order: `kind` (`event` or `task`), `title`, `date`,
`endDate` (since v3), `startTime`, `endTime` (24-hour `HH:MM`),
`timeAssumed`, `location`, `repeat` (`freq`, `interval`, `byDay`,
`except`, `count`, `untilDate`), `guests`, `invite`, `uninvite`, `notes`,
`reminders` (minutes before the start), and since v5 `calendar` and
`list`. `{"nothingToSchedule":true}` when there is nothing to put in a
calendar.

A day inside the listed two weeks is written out (`2026-11-13`). A day the
model cannot look up there is written the way it was said, and the app
works out the date: `"14"` for "on the 14th", `"03-14"` for "March 14",
`"+2w"` for "in two weeks". Since v8 a weekday said on that same weekday
("Thursday" on a Thursday) is written as its code (`"TH"`): the app
puts it on today while the time it is at is still to come, or where it
has none, and a week later once that has passed, by the time of day the
words are said at. Since v2 there is no `date` where the words
name no day ("Lunch at 1"): the app puts the entry on the day on show, or
keeps the draft's. A repeat lists the weekdays the words ruled out in
`except` ("every day except Sunday": `freq: "weekly"`, `except: ["SU"]`).

Since v2 a time said as an amount is written as said too: `startTime`
`"+30m"` or `"-1h"` moves the draft's start ("half an hour later" moves
the end as well: `endTime: "+30m"`), `endTime` `"45m"` or `"2h"` is a
length after the start ("make it 45 minutes"). Whole hours are written in
`h`, anything else in minutes. `reminders: []` on a first phrase means
"no notification". The app's code for all of it is
`packages/ai/src/said.ts`.

Since v6 a stretch a later turn counts from the draft's own day is
written from it: `"draft+2w"` for "two weeks after that", `"draft-3d"`
for "three days earlier"; `"+2w"` still counts from today ("another one
in two weeks"). A holiday on a fixed date said by its name is written as
its month and day (`"12-24"`). A copy of an entry a question found waits
on today until a day is said, as the app puts it there.

Since v3 days said as a span are one entry of several days: `date` is its
first day and `endDate` its last, written like `date` (`"07"` for "to the
7th", `"07-15"` for "to July 15th"), or as a count of days after the
first where the words say how long it runs (`"+2d"` for "for three
days"). A later turn's draft shows its last day, so v3 is asked with a
prompt v1 and v2 were not trained on:

```text
Calendar entry as JSON, after the change.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Draft: {"kind":"event","title":"Trip to Berlin","date":"2026-12-10","endDate":"2026-12-15"}
Said before: ["Trip to Berlin from December 10th to 15th"]
Now: add a note: flight leaves at 7am
```

Since v5 the prompt may list the person's calendars and to-do lists
right after `Days:`, a line only where there are two names or more;
without them it is v4's, byte for byte:

```text
Calendar entry as JSON.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Calendars: ["Work","Family"]
Lists: ["Reminders","Shopping"]
Phrase: Dinner with Mia tomorrow at 7pm, put it in my Work calendar
```

The answer names one, `calendar` or `list`, only when the words of this
turn say one, spelt as listed; the app takes it only when it is one of
the names it showed. A list said in a first phrase makes the entry a
to-do. A turn said to an entry made before (a saved one, or the copy of
one a question found) is a later turn with nothing said before
(`Said before: []`).

Find a time (since v2):

```text
Free time as JSON.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Phrase: find 90 minutes for focus next week, mornings
```

The answer has only what the words state, in this order:
`durationMinutes`, `windowStartDate` and `windowEndDate` (looked up in
the listed days), `daysOfWeek` (ISO, 1 = Monday), `earliestTime` and
`latestTime` (24-hour `HH:MM`; parts of the day and meals become
bounds), `title`. What it leaves out is the app's to fill: the coming
week, the finder's own length.

A question to the calendar (since v4):

```text
Calendar question as JSON.
Question: When did I last have lunch with Sarah?
```

A follow-up, with the question before it and its plan:

```text
Calendar question as JSON.
Asked before: When did I last have lunch with Sarah?
Plan: {"words":"lunch Sarah","answer":"latest"}
Now: How often this year?
```

The answer is a plan, each value copied from the words, in this order:
`words` (what to look for), `calendar` (a calendar or list by its name),
`kind` (`event` or `task`), `when` (the days as said: "last month",
"heuer"), or `from` and `to` for a span's ends, and `answer` (`latest`,
`next`, `count` or `list`). `{"nothingToFind":true}` when the words ask
the calendar nothing. Since v5 a follow-up that asks for another one
like the entry found, or for a change to it, is answered
`{"act":"new"}` or `{"act":"change"}`, alone: the app opens a copy of
the entry or the entry itself and hands the words to the draft job. The prompt shows no days: the app reads the days
from the words with its own date reader, looks the calendar up among the
person's, runs the plan over its search index and writes the answer
itself, so no date or number is the model's (`packages/ai/src/tunedAsk.ts`).

The events in a text (since v6):

```text
Events from a text as JSON.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Text:
Hi all, the reading group meets again on Thursday the 19th at 7.30pm at
Café Roth, upstairs. Please bring the book!
```

Since v7 a text past 4,000 characters or ten rows is asked a piece at a
time (v6 was asked the first 4,000 characters, eight events at most): a
piece holds at most ten rows (a line that starts with a time or a range
of hours, a dated short line, a day heading, "Day 2") and 1,500
characters. A later piece starts with the text's first lines, a line
`…`, then the last dated heading before its rows and the short lines
under it (a room), so each piece reads on its own:

```text
Events from a text as JSON.
Days: Thu 2026-11-12 (today), Fri 2026-11-13, …, Wed 2026-11-25
Text:
Harbour Conf 2027
Trieste
…
Saturday 15 May 2027
11:00 Streams without tears · Priya Raman
12:00 Lunch
13:30 Testing with clocks · Ana Sousa
```

The answer is `{"events":[…]}`, sixteen at most (eight in v6), every
slot a schedule lists among them, each event with the draft job's keys as the draft job writes them, in this order: `title`, `date`
(`MM-DD` where the text gives no year), `endDate` for an event over
several days, `startTime`, `endTime`, `location`.
`{"events":[]}` when there is nothing to put in a calendar. What counts:
a deadline the text sets the person, and a single time proposed to them;
not opening hours, the day an order was placed, a date a poster sets
for others, something past or called off, or a choice of times nobody
has picked. An online meeting has no place, nor has one said from the
writer's side ("bei uns", "at mine"). The app works out the dates, drops
an event without a day and keeps a place only where its words are in
the text, ends a slot the page gives no end at the next slot's start
(on a day of three timed slots or more, when that is at most two hours
later), counts an event two pieces both read once,
and stops at sixty events a text (`packages/ai/src/tunedCapture.ts`,
`capturePieces.ts`).

## How well it does

### v8

v8 settles four readings its teacher's three answers split on, which
Solunivo decided (2026-12-17): "next Tuesday" is the coming Tuesday
(said on a Monday, tomorrow); a deadline or something to hand in is a
to-do on the day it is due; a weekday said on that same weekday is today
while its time is still to come or none is said, and a week later once
it has passed ("next Thursday" said on a Thursday is a week later); and
a week, a month or a year said without a day is its first day still to
come, all day ("next week" its Monday, "in July" July 1). The teacher's
answers now differ on 2,161 of 17,634 draft turns (v7: 4,175).

On the benches with 24 new cases for these readings (16 open, 8 kept
unseen, written by another session that was told only the four), v8
and v7 read as of the same day (2026-11-25) at the same commit
(`e12b40ef`); a case can now be said on a weekday and at a time of day
of its own:

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v8, Q8_0 | 538 / 570 | 816 / 849 | 103 / 113 |
| v7, Q8_0 | 519 / 570 | 797 / 849 | 94 / 113 |

v8 reads 31 cases v7 missed (11 of them unseen) and misses 12 v7 read,
more than chance (p = 0.005). It reads all 16 open cases of the new
readings (v7: 11): a weekday said on its day after its time, in a first
phrase and a later turn, a German hand-in as a to-do and "in July" as
July 1. Among the older open cases it reads long phrases' guests and
notes more often; it files "Work lunch" and "family dinner" under the
calendars they name, which nobody said. Reports:
`reports/v8/bench-20261218-e12b40ef.json` and
`reports/v8/bench-v7-20261218-e12b40ef.json`.

| | Find a time, without word rules | With them | Questions |
| --- | --- | --- | --- |
| v8, Q8_0 | 134 / 149 | 136 / 149 | 107 / 111 |
| v7, Q8_0 | 141 / 149 | 142 / 149 | 104 / 111 |

The find-a-time sentences v8 loses are days with some taken out ("every
day but Sunday", "not the weekend"), which v7's own data trained again
with another seed loses the same way: they come and go from one adapter
to the next. Reports: `reports/v8/finder-bench-20261218-e12b40ef.json`,
`reports/v8/ask-bench-20261218-e12b40ef.json` and v7's beside them.

| | Texts | Unseen | Events found | With their times | With their place | Made up |
| --- | --- | --- | --- | --- | --- | --- |
| v8, Q8_0 | 61 / 93 | 16 / 30 | 297 / 310 | 280 / 310 | 266 / 310 | 10 |
| v7, Q8_0 | 52 / 93 | 12 / 30 | 302 / 310 | 288 / 310 | 269 / 310 | 13 |

More texts are right as a whole: bookings, tickets and chats v7 got
wrong. On the schedule pages v8 finds 180 of the 190 events (v7 186)
and puts 171 on their day (184). Report:
`reports/v8/capture-bench-20261218-e12b40ef.json` and v7's beside it.

On v8's 1,325 held-back examples, their labels answered again under the
four readings, it gives its teacher's answer for 721 of 883 turns once
said days and times are worked out at the time of day each was said, for 109 of 132 find-a-time
sentences, for 88 of 120 questions and for 94 of 190 texts or pieces in
every part. The answers: `reports/v8/held-back-answers.jsonl`.

### v7

On the benches as they grew with v7's jobs, v7 and v6 read as of the
same day (2026-11-25) with the app's code of v7's pull request, at the
same commit (`4b92cfce`):

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v7, Q8_0 | 502 / 546 | 778 / 823 | 88 / 105 |
| v6, Q8_0 | 508 / 546 | 784 / 823 | 91 / 105 |

v7 reads 17 cases v6 missed and misses 23 v6 read, which is not told
apart from chance. Among the open ones it now keeps an unlisted
calendar and an unlisted list as said, a calendar said as a lead-in and
three recorded places; it misses a calendar and a list said in the
person's other language ("my work calendar" for Arbeit), four long
phrases' guests, reminders or notes, two spans of days, three German
places, a typo in the day and a yearly repeat on a date. Reports:
`reports/v7/bench-20261210-4b92cfce.json` and
`reports/v7/bench-v6-20261210-4b92cfce.json`.

Find a time and Ask your calendar:

| | Find a time, without word rules | With them | Questions |
| --- | --- | --- | --- |
| v7, Q8_0 | 141 / 149 | 142 / 149 | 104 / 111 |
| v6, Q8_0 | 131 / 149 | 143 / 149 | 108 / 111 |

Without the word rules v7 reads the coming two weeks and every day but
some (eleven open sentences v6 missed); it misses days with some taken
out ("a weekday, only not Wednesdays", "this week, not the weekend") and
"Monday or Wednesday". None of the three differences is told apart from
chance. Reports: `reports/v7/finder-bench-20261210-4b92cfce.json`,
`reports/v7/ask-bench-20261210-4b92cfce.json` and v6's beside them.

The events in a text, 93 texts (30 kept unseen), among them 15 schedule
pages with 190 events, each read on a today of its own, as above:

| | Texts | Unseen | Events found | With their times | With their place | Made up |
| --- | --- | --- | --- | --- | --- | --- |
| v7, Q8_0 | 52 / 93 | 12 / 30 | 302 / 310 | 288 / 310 | 269 / 310 | 13 |
| v6, Q8_0 | 56 / 93 | 13 / 30 | 213 / 310 | 169 / 310 | 178 / 310 | 18 |

On the schedule pages v7 finds 186 of the 190 events (v6 100) and times
181 (64); 4 of the 15 pages are right in every part (0). Fewer texts
are right as a whole: four bookings and three chats v6 had right get a
title, a place or the times wrong on an event v7 found. Report:
`reports/v7/capture-bench-20261210-4b92cfce.json` and v6's beside it.

On v7's 1,325 held-back examples it gives its teacher's answer for 694
of 883 turns once said days and times are worked out (538 of the 673
asked with calendars or lists in the prompt), for 109 of 132 find-a-time
sentences, for 92 of 120 questions, and for 92 of 190 texts or pieces in
every part; 161 of the 190 have as many events as the teacher's. Two
pieces of one schedule fail in every adapter looked at: their titles
open a quote with „ and close it with a plain ", which the answer
copies unescaped. The answers: `reports/v7/held-back-answers.jsonl`.

### v6

On the benches as they grew with v6's jobs, v6 and v5 read as of the
same day (2026-11-25) with the app's code of v6's pull request
(nikgraf/calendar#421):

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v6, Q8_0 (at `65c8f7eb`) | 497 / 529 | 773 / 806 | 88 / 98 |
| v5, Q8_0 (at `d57e3c41`) | 471 / 529 | 748 / 806 | 81 / 98 |

The new cases are said in a later turn: a stretch of time (v6 8 of 9,
v5 1), a copy of an entry found (5 of 5, 0) and a holiday by its name
(4 of 4, 2). v6 reads 36 cases v5 missed and misses 10 v5 read, seven
of them open: a calendar said as a lead-in, an unlisted calendar and an
unlisted list answered with a listed one, two long phrases' notes, a
German place, and a dinner's title that keeps who it is with. One case
kept unseen was read on 2026-12-08 and has been open since; the counts
are as the two ran. Reports: `reports/v6/bench-20261207-65c8f7eb.json`
and `reports/v6/bench-v5-20261207-d57e3c41.json`.

Find a time and Ask your calendar:

| | Find a time, without word rules | With them | Questions |
| --- | --- | --- | --- |
| v6, Q8_0 | 127 / 140 | 136 / 140 | 108 / 111 |
| v5, Q8_0 | 124 / 140 | 131 / 140 | 106 / 111 |

Neither difference in find a time is told apart from chance. Reports:
`reports/v6/finder-bench-20261207-65c8f7eb.json`,
`reports/v6/ask-bench-20261207-65c8f7eb.json` and v5's beside them.

The events in a text, 78 texts (25 kept unseen), each read on a today of
its own; a text is right when every event is found, none made up, and
each has its day, last day, times, place and a title that holds the
words it should:

| | Texts | Unseen | Events found | With their times | With their place | Made up |
| --- | --- | --- | --- | --- | --- | --- |
| The teacher (DeepSeek V4-Flash) | 73 / 78 | 21 / 25 | 120 / 120 | 120 / 120 | 116 / 120 | 4 |
| v6, Q8_0 | 56 / 78 | 13 / 25 | 113 / 120 | 105 / 120 | 107 / 120 | 11 |
| Apple's on-device model, the prompt Solunivo used before | 1 / 77 | | 94 / 119 | 18 / 119 | 19 / 119 | 19 |
| v5 (never taught) | 0 / 78 | | 0 / 120 | 0 / 120 | 0 / 120 | 0 |

v6 misses most on posters (7 of 14 right), texts with several events
(13 of 22) and text recognised off an image (8 of 13); ten of its
eleven made-up events are in English texts. Apple's model was read
before the last text was written and scored again from its lines; every
event it finds is all day. Reports: `reports/v6/capture-bench-20261207-65c8f7eb.json`,
`capture-bench-teacher-20261207-4de457a0.json`,
`capture-bench-apple-20261207-d57e3c41.json` and
`capture-bench-v5-20261207-d57e3c41.json`.

On v6's 1,187 held-back examples it gives its teacher's answer for 669
of 838 turns once said days and times are worked out (521 of the 643
asked with calendars or lists in the prompt), for 96 of 117 find-a-time
sentences, for 89 of 120 questions, and for 55 of 112 texts in every
part; 92 of the 112 have as many events as the teacher's. The answers:
`reports/v6/held-back-answers.jsonl`.

### v5

On the benches as they grew with v5's jobs, both files read as of the
same day (2026-11-25) with the app's code of v5's pull request
(nikgraf/calendar#416, at `a41f1c24`):

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v5, Q8_0 | 466 / 509 | 726 / 769 | 80 / 92 |
| v5, every case shown calendars and lists | 466 / 509 | 725 / 769 | 81 / 92 |
| v4, Q8_0 | 442 / 509 | 698 / 769 | 75 / 92 |

The 73 new cases (a calendar or list said in words, another one like an
entry or a change to it) are 63 for v5 and 32 for v4. On the 436 cases
v4 was measured on, v5 reads 403 (v4 410): it reads 12 v4 missed and
misses 19 v4 read, four of them by keeping the weekday said in the title
("Flight Sunday"). Reports: `reports/v5/bench-20261206-a41f1c24.json`,
with every case shown calendars and lists
`reports/v5/bench-names-20261206-a41f1c24.json`, and for v4
`reports/v5/bench-v4-20261206-a41f1c24.json`.

Find a time:

| | Without word rules | With them |
| --- | --- | --- |
| v5, Q8_0 | 124 / 140 | 131 / 140 |
| v4, Q8_0 | 118 / 140 | 121 / 140 |

v5 gives every one of the 140 sentences the title a person means, so a
sentence that names nothing to plan stays untitled again. What it
misses is the window: "the next two weeks" or "the next 14 days" ending
on next week's Sunday, and weekdays a sentence leaves out ("any day but
the weekend"). On the 124 sentences v4 was measured on, with word rules:
116 (v4 111). Reports: `reports/v5/finder-bench-20261206-a41f1c24.json`
and `reports/v5/finder-bench-v4-20261206-a41f1c24.json`.

Ask your calendar:

| | Questions |
| --- | --- |
| v5, Q8_0 | 106 / 111 |
| v4, Q8_0 | 87 / 111 |

The 25 new questions include follow-ups that plan another one like the
entry found or change it, which v4 was never taught; on the 86 older
ones both read 83. Reports: `reports/v5/ask-bench-20261206-a41f1c24.json`
and `reports/v5/ask-bench-v4-20261206-a41f1c24.json`.

On v5's 1,011 held-back examples it gives its teacher's answer for 605 of
774 turns once said days and times are worked out (398 of 507 first
phrases, 207 of 267 follow-ups; 476 of the 594 asked with calendars or
lists in the prompt), for 98 of 117 find-a-time sentences and for 93 of
120 questions.

### v4

On the same benches as v3 below, both files read as of the same day
(2026-11-25) with the app's code at `25c79266` (v4's pull request,
nikgraf/calendar#407):

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v4, Q8_0 | 410 / 436 | 637 / 663 | 69 / 74 |
| v3, Q8_0 | 407 / 436 | 633 / 663 | 67 / 74 |

v4 reads 17 cases v3 missed and misses 14 v3 read: the two are level.
Reports: `reports/v4/bench-20261205-25c79266.json` and, for v3,
`reports/v4/bench-v3-20261205-25c79266.json`.

Find a time:

| | Without word rules | With them |
| --- | --- | --- |
| v4, Q8_0 | 108 / 124 | 111 / 124 |
| v3, Q8_0 | 106 / 124 | 116 / 124 |

v4 was trained on v3's find-a-time sentences unchanged, yet it gives a
title to sentences that name nothing to plan, taken from the window's
words ("Find 30 minutes any day except Friday": "any day except
Friday"), where v3 left the title out: all five sentences it misses that
v3 read. Reports: `reports/v4/finder-bench-20261205-25c79266.json` and
`reports/v4/finder-bench-v3-20261205-25c79266.json`.

Ask your calendar, on the app's ask bench (86 questions and follow-ups,
English and German, each part of the plan scored as the app reads it):

| | Questions |
| --- | --- |
| v4, Q8_0 | 83 / 86 |
| The teacher, DeepSeek V4-Flash, on its own prompt | 85 / 86 |
| v3, Q8_0 (never trained on questions) | 0 / 86 |

Reports: `reports/v4/ask-bench-20261205-25c79266.json` and
`reports/v4/ask-bench-v3-20261205-25c79266.json`.

On v4's 910 held-back examples it gives its teacher's answer for 560 of
711 turns once said days and times are worked out (371 of 470 first
phrases, 189 of 241 follow-ups), for 84 of 102 find-a-time sentences and
for 74 of 97 questions.

### v3

Scored on the app's model bench as it stood in December 2026: 436 cases
of 663 turns, none of them in the training data or close to one, first
phrases and follow-up turns, recordings run as their transcripts. 74 of
the cases are kept unseen while briefs and prompts are written, and are
counted apart. Each file was served by llama.cpp on a Mac and asked with
its own prompt, both read as of the same day (2026-11-25): v3 with the
app's code at `370a161e` (its pull request, nikgraf/calendar#395), v2 at
`fadb103c`.

| | Cases | Turns | Unseen cases |
| --- | --- | --- | --- |
| v3, Q8_0 | 407 / 436 | 633 / 663 | 67 / 74 |
| v2, Q8_0 | 360 / 436 | 581 / 663 | 64 / 74 |

v3 reads 62 cases v2 missed and misses 15 v2 read. It gets right what v2
missed most: days said as a span (10 of 11 cases outside the unseen
ones, v2 none), where a journey goes (9 of 9, v2 1), something to do at
a place (7 of 8, v2 3), later turns such as a place narrowed or a guest
taken back (14 of 15, v2 5), phrases as a speech recogniser writes them
(100 of 104, v2 93) and German (99 of 108, v2 87). Among the cases it
now misses: an hour said without a part of the day ("Yoga every day at 7
except Sunday" at 19:00, "move it to 1" after a picnic at 12 at 01:00),
"a week from today" on today, a misspelt weekday. The briefs for v3 were
written from what v2 missed outside the unseen cases, so the unseen ones
are the fairer test: nine fixed and six broken there, which on their own
are not told apart from chance. Reports:
`reports/v3/bench-20261203-370a161e.json` and, for v2 on the same day,
`reports/v3/bench-v2-20261202-fadb103c.json`.

Find a time, on the app's finder bench (124 sentences, 26 of them
unseen), read as the app reads it:

| | Without word rules | With them |
| --- | --- | --- |
| v3, Q8_0 | 106 / 124 | 116 / 124 |
| v2, Q8_0 | 104 / 124 | 111 / 124 |

The two are level: the difference is not told apart from chance, and
v3's find-a-time data is v2's. Reports:
`reports/v3/finder-bench-20261203-370a161e.json` and
`reports/v3/finder-bench-v2-20261202-fadb103c.json`.

On v3's 726 held-back examples it gives its teacher's answer for 493 of
624 turns once said days and times are worked out (336 of 424 first
phrases, 157 of 200 follow-ups) and for 84 of 102 find-a-time sentences.

### v2 and v1, on the bench of their time

Scored on the bench as it stood in November 2026 (72 cases), the app's
code at `fb85077f` (v2's pull request):

| | Cases | Turns |
| --- | --- | --- |
| v2, Q8_0 | 60 / 72 | 106 / 118 |
| v1, Q8_0 | 59 / 72 | 102 / 118 |

v2 gets right what v1 missed most: arithmetic on a time ("30 minutes
later", "an hour earlier", "make it 45 minutes"), "stop repeating", "all
day instead", a rename, "an hour before as well", "remove Tom". It misses
cases v1 got: a place narrowed to its city ("it's in Vienna" after a
venue writes the city alone; its data has no such turn), a long phrase's
note, "Call tomorrow at 4, invite Max" read as a to-do. Reports:
`reports/v2/bench-20261114-fb85077f.json` and, for v1 on the same code,
`reports/v2/bench-v1-20261114-fb85077f.json`. v1's own release scored
57 of the bench's 70 cases then (`reports/v1/`).

Find a time, on the finder bench of then (40 sentences, each part a
person means: length, window, weekdays, bounds, what for), read as the
app reads it, without word rules:

| | Sentences |
| --- | --- |
| v2, Q8_0 | 36 / 40 |
| Apple's on-device model, as the app asked it before v2 (with word rules) | 12 / 40 |
| The teacher, DeepSeek V4-Flash | 39 / 40 |

Report: `reports/v2/finder-bench-20261114-fb85077f.json`.

On v2's 598 held-back examples it gives its teacher's answer for 376 of
494 turns once said days and times are worked out (235 of 312 first
phrases, 141 of 182 follow-ups) and for 82 of 104 find-a-time sentences.

A score here says the approach works on phrases of this kind, not how the
model reads what real people say: the practice phrases were written by a
model, and follow-ups are short and alike.

## Limits

- English and German only.
- It reads one phrase about one calendar entry, one sentence asking for
  free time, (since v4) one question about the calendar, or (since v6)
  one text of up to 4,000 characters (since v7 a piece of a longer one),
  at a time. It does not chat, finds
  no slot and answers no question itself: it says what to search for or
  look up.
- v6 finds the events of a text less well than its teacher (56 against
  73 of 78 texts right): posters, texts with several events and text
  read off an image are its weak kinds, and it made up 11 events in the
  78 texts. It writes no to-dos and no repeats from a text. v7 finds
  nearly every event of the bench's texts, schedules among them (302 of
  310), but gets a booking's or a chat's title, place or times wrong
  more often than v6, and copies a plain `"` from a title unescaped,
  which breaks its answer.
- v8 finds a schedule's slots less well than v7 (180 of 190, 171 on
  their day) and files an entry under a calendar the words only name
  as part of the title ("Work lunch" beside a calendar called Work)
  more often. Find a time's days with some taken out pass in one
  adapter and fail in the next.
- v7 misses a calendar or a list said in the person's other language
  ("my work calendar" for Arbeit) that v6 read, and leaves a long
  phrase's guest, reminder or note out more often.
- It knows the two weeks of days it is shown; a date further out comes back
  as said and needs the app's arithmetic.
- v5 writes a stretch of time said after the first phrase ("push it back
  two weeks", "another one in a month") as a whole date it worked out
  itself, and past the two weeks shown that date is wrong: the same day
  for nearly every such phrase. A holiday said by its name there comes
  back right about half the time. v4 had the months right there and the
  weeks wrong. In a first phrase "in two weeks" is written as said, and a
  day that is named ("next Friday", "January 15th") is right near or far.
  Solunivo holds such an answer and asks for a date. v6 writes the
  stretch as said, from today or from the draft's day (above), and a
  fixed holiday as its month and day; a holiday whose date moves
  (Easter) it was not taught.
- v5 keeps a weekday said with an entry in its title more often than v4
  ("Flight Sunday").
- It names a calendar or a list only from the names in the prompt.
- An hour said without a part of the day ("at 7", "um halb sechs") is
  sometimes read twelve hours off, in v3 too: the teacher's own answers
  waver where both hours are plausible.
- v4 gives a find-a-time sentence that names nothing to plan a title
  from the window's words, where v3 left it out (above); v5 leaves it
  out again.
- v3 was shown few German follow-ups that edit a draft (a time shifted,
  alerts, to-do or event, a new title, guests, repeats): about 150
  German threads against about 920 English ones; v4 was shown the rest.
- v1 and v2 put days said as a span on one day; v3 writes a last day.
- v1 was never taught to turn notifications off ("no reminder"); later
  versions were.
- Loaded with a 4,096-token context it takes about a gigabyte and a half of
  memory, so the app offers it on iPhones with 8 GB.

## License

Apache License 2.0, as the base model (`LICENSE`). This model is a modified
version of Qwen3.5-0.8B: fine-tuned with a LoRA, merged and quantized as
described above.
