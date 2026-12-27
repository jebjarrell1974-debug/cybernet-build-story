# CYBERNET

How I built a home lab where several AI agents work together, and what broke along the way.

I'm self-taught. I have no computer science degree, and I built this by talking it through with AI, one problem at a time. This page shares the ideas and the mistakes, because those are the parts that will help you build your own.

**The method, not the map.** I left out names, addresses, locations and security details on purpose. If you share yours, do the same.

*Written in December 2026 from the notes I kept along the way.*

## The idea

I run a handful of AI agents on second-hand and hand-me-down computers. Each agent has its own job, like reminders, research, or making pictures and audio.

There is no big framework tying them together. They work from **shared files**. The agents in the lab share a folder of notes, and an index at the top tells each one which note to open for the job at hand.

The rule that matters most is simple: **looking something up can run by itself, and changing the lab waits for a person.**

```mermaid
flowchart TD
    A[A request comes in] --> B{Does it change the lab?}
    B -- No --> C[Runs right away]
    B -- Yes --> D[Waits for a person to approve it]
    C --> E[Shared notes: plain files with an index]
    D --> E
    E --> F[Agents pick up the work]
```

## What I built

| Piece | What it does |
| --- | --- |
| Shared memory | Plain text notes the lab's agents work from. An index sends each one to the right file, so nobody reads everything. |
| Lab connector | Lets a chat look things up. Writing is limited to a short list of files. |
| Hand-off notes | Lets a job started in one place get finished in another. Notes are added, never overwritten, and archived before anything is trimmed. |
| Cost router | Sends easy questions to a free local model, middle ones to a cheap one, and hard ones to the best one. |
| Task runner | Runs look-up jobs by itself. Anything that makes a change waits for my OK. |
| Health checks | The same small program on each machine reports how it's doing. |
| Phone dashboard | Shows the lab's status on my phone, and can tell "the lab is down" from "my phone is offline." |
| Backups | Encrypted copies, with test restores to prove they work. |

## Nine ideas worth stealing

1. **Files beat a framework.** My agents run on different software and different machines, and they still work together through one folder. There's no central program to crash, but that folder needs good backups.
2. **Limit what the tools can do, not just what you ask the AI to do.** A rule you give an AI is a request. A tool that can only write to a few files is a wall.
3. **Decide the risky machines ahead of time.** Write down which ones are hands off, which ones need a question first, and which ones are fine to work on. Don't leave that call to the AI in the moment.
4. **Pay for brains only when you need them.** Small local models aren't as good. For most jobs that doesn't matter.
5. **Date every fact.** If nobody has checked a note in two weeks, treat it as unknown.
6. **Archive before you trim.** Copy it, read the copy back, compare it to the original, and only then cut. If any step fails, cut nothing and make noise.
7. **Keep home, business and other people's data apart.** Give each one its own notes and its own agent.
8. **Prove that it reached a person.** Every step can say "success" while nobody gets the message.
9. **Keep passwords and keys out of your scripts from day one.** It's an easy rule to start with and a hard one to add later.

## What broke, and the rule I made

| What happened | The rule now |
| --- | --- |
| A note described a setting that had been gone for about two months. Every session read it and believed it. | Every fact carries the date it was last checked. |
| Two sessions wrote the same report minutes apart. One wiped out the other three times before it noticed. | Add to a file, never overwrite it. Lock it first, and sign your work. |
| A correction went into a log that gets trimmed. It was lost, and I had to figure it out all over again. | Put corrections where the index will find them. |
| A computer's temperature looked fine next to the last reading. The cooler was already failing, and later the machine shut itself down. | Compare a reading to what the part is rated for, not to yesterday. |
| Early on, a system did every step right except the last one, so nobody got the message. It looked healthy for weeks. | Test it all the way to the person. |
| An agent wrote down something false about what it could do, and sounded sure. | Test it before you write it down. |
| I got advice on buying hardware from prices that were out of date, twice in one conversation. | Look up prices live, and say "I don't know" when you don't. |

Almost none of these were crashes. They were **confident wrong answers**. A crash tells you about itself. A system that says "all good" while it does nothing is the one that costs you.

## Still hard

- **Everything is a little too big for the hardware.** A graphics card never has as much free memory as the box says. Check before you plan.
- **Local AI music isn't there yet.** I tried several free models, and none of them got past my ears.
- **I have no automatic test for how an agent behaves.** I check by hand and with written lists.

## If you want to build one

Start small: one folder, one index file and one agent that can only read. Get that working, then add one way to write, and keep a person in front of it.
