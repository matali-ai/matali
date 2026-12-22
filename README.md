<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-night.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-parchment.svg">
  <img alt="Matali: your voice-first AI assistant" src="assets/banner-parchment.svg" width="100%">
</picture>

# Matali

Matali is a voice-first AI assistant. It does the work. You stay in command.

Talk to it, or type when you prefer. It is a personal assistant that acts in the apps you connect, writes and runs code in its own sandboxed computer, remembers what matters and works autonomously through schedules and automations. Anything you have not allowed waits for your yes.

**On this page:** [What you can achieve with Matali](#what-you-can-achieve-with-matali) · [The command stays yours](#the-command-stays-yours) · [What Matali cannot do](#what-matali-cannot-do) · [What stays on the machine](#what-stays-on-the-machine) · [What is next](#what-is-next) · [More from the founder](#more-from-the-founder)

## What you can achieve with Matali

You speak or type. Matali does the work, and shows you each step it took.

| You want to | What Matali does | You say |
|:--|:--|:--|
| **Get an answer you can check** | Searches the live web, reads the pages and answers with numbered sources under the reply. | "What's the latest stable Python release?" |
| **Have a job done on a computer** | Works in a sandboxed Linux computer of its own: installs tools, writes and runs code, and produces files, with the output live in the chat. | "Run the tests." |
| **Start something long and walk away** | Moves a long command to the background, and writes to you by itself when it ends. | "Start the build and tell me when it's done." |
| **Find what your documents say** | Searches the documents you gave it and answers from the passages it finds, with the file, page and section of each. | "What does the handbook say about the airlock procedure?" |
| **Keep your files in one place** | A shared folder on your machine, and a permanent library of every upload and every file it delivers. | "Save that as a markdown file." |
| **Stop repeating yourself** | Keeps facts and preferences across conversations, and saves anything you ask it to remember at once. | "Remember that I prefer window seats." |
| **Work in the apps you already use** | Connects to any app through the Model Context Protocol (MCP). Well-known apps are listed, ready to connect. | "List my boards." |
| **Get mail sent** | Works with your mail through Google's own Gmail server, attachments included. Sending always asks first. | "Send Sarah a note that the invoice is approved." |
| **Have routine work done for you** | Follows standing instructions on a schedule or when mail arrives, and sends you a short reply with the full report folded under it. | "Brief me every weekday at 8." |
| **Be reminded** | Waits in the background and tells you when the time comes. | "Remind me in 20 minutes to call the bank." |
| **Keep your hands free** | Say the wake word and speak. It answers aloud, stops when you talk over it, and keeps listening for a moment after each reply. | "Hey Matali, am I all set for tomorrow?" |
| **Choose the brain** | Claude and Gemini models, switched in the picker or by asking, with a backup that takes over when a provider fails. | "Switch to Opus." |

## The command stays yours

Matali acts on its own only where you have said it may. Everything else waits for your yes.

**You decide, tool by tool.** Each tool of each connected app has one setting: **Always allow**, **Needs approval** or **Blocked**. Read-only tools start as Always allow. Every tool that changes something starts as Needs approval. You can move any tool to any of the three, and nothing else decides whether Matali asks.

**Some things always ask.** Whatever your settings, Matali asks first:

- before a terminal command that is not read-only, unless you granted that command or switched on "Run commands freely"
- before its sandbox reaches a new internet site
- before deleting or replacing a file in your shared folder (this one can never be set to Always allow)
- before sending mail

**Your yes has to be a real yes.** Anything that needs it arrives as a card in the conversation, with **Go ahead**, **Decline** and **Not now**. You can click, type or say your answer, and all three are judged the same way:

1. **A request is never approval of the card it creates.** Words can only approve a card that was already on your screen when you wrote them.
2. **A filler is not a yes.** "ok", "yep" and "hmm ok" are refused as approval, and Matali asks one plain question: yes or no?
3. **What runs is what was shown.** The card stores the action. Changing it makes a new card that waits again.

**Once means once.** An approved action runs at most once. A double click, two browser windows, or a click plus a spoken yes cannot run it twice.

## What Matali cannot do

Some of these are limits by design. The rest are not built yet.

**By design, Matali cannot:**

- **Use a tool you blocked.** A blocked app tool is never put in front of the model at all.
- **Take instructions from what it reads.** Every tool result, email, page and document is treated as untrusted data. Nothing inside one can approve an action.
- **Claim something it did not do.** Only a successful result makes "sent", "saved" or "scheduled" true. It never invents a missing detail such as a recipient or a time; it asks one short question instead.
- **Retry a failed action on the outside world by itself.**
- **Reach private network addresses**, or any address that neither you nor an earlier result gave it.
- **Change its own consent settings.** Only you change them.
- **Remove a memory.** It saves memories; you edit or delete them yourself.

**Today, Matali also cannot:**

- **Understand what is inside an image.** It works with the text of files and pages. Image understanding is planned.
- **Read scanned pages.** Documents are read as text.
- **Take voice in a language other than English**, or a spoken request longer than 30 seconds.

## What stays on the machine

| Stays on the machine | Leaves the machine |
|:--|:--|
| Your voice: the wake word, the end-of-speech detection and the speech-to-text are local | The text of the conversation, sent to the model provider you chose |
| The default voice, embeddings and reranking | Web searches and page reads |
| The database: conversations, memories, files, sign-ins | Calls to the apps you connected |
| App sign-ins, encrypted with AES-256-GCM | A reply's text, if you pick a cloud voice |

This is how the product works today. It has not been through an outside audit.

## What is next

Recorded demos come next: the consent check, a cited answer from the live web, code run in front of you, a background job that reports back, and hands-free voice.

## More from the founder

Hello, and thank you for stopping by. I'm Mahesh Muppasani, the founder and developer of Matali.

Most AI assistants can talk about your work. Few can be trusted to do it. They forget you between conversations, and when they do act, you cannot tell what they will do without asking. I built Matali to close those three gaps: tools that act, a memory that lasts, and consent you can count on.

I wanted an assistant I could hand real work to and still know, before it happens, what it will do in my name. That is the whole idea: Matali does the work, and you stay in command.

If you are hiring for agentic AI, or building something like this, I would like to talk: [LinkedIn](https://www.linkedin.com/in/mahesh-muppasani/) · [maheshlabs.com](https://maheshlabs.com)

---

<sub>Matali does the work. You stay in command. · © 2026 Mahesh Muppasani. All rights reserved.</sub>
