# Wrong Guess

Claude often fills in what you didn't say: that you're on Windows, that you own a drill, that you're a beginner. You find out ten steps later. This plugin shows those guesses **right under the answer**, so you can fix a wrong one before you waste any time.

![Example: Claude plans four dinners and lists two guesses. The user says 1 is wrong, and only two dinners change.](wrong-guess-demo.gif)

## Install

**Claude app (web or desktop):**
1. Download `wrong-guess.plugin` from the latest [release](../../releases/latest).
2. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins), click **Add**, then **Upload plugin**, and choose the file.

**Claude Code:** run these two commands.

```
/plugin marketplace add wrong-guess/wrong-guess
```

```
/plugin install wrong-guess@wrong-guess
```

Then ask Claude anything as usual. No command or plugin name needed. Try: "make me a workout plan to get stronger, 3 days a week".

## How it looks

> *(Claude's answer: 9 steps to build a small robot)*
>
> **I guessed:**
> 1. You have a 3D printer. *If wrong, step 3 and the parts list change.*
> 2. You can solder. *If wrong, step 5 changes.*
>
> Is one wrong? Just say "2 is wrong".

You say: **"1 is wrong."**

Claude redoes only the steps that needed a printer, tells you which steps stay the same, and remembers it for the rest of the chat.

## What it does

- **Checks first.** If the answer is in your chat or easy to look up on the web, Claude uses it and doesn't bother you.
- **Shows only what matters.** At most 3 guesses, and only those that would change the answer. If there are none, you see nothing extra.
- **Asks first** before a step that can't be undone, like erasing a drive.
- **Puts safety guesses at the top,** like "I guessed nobody has a food allergy".
- **Says what each guess affects,** so you know which ones matter.
- **Fixes the whole plan,** not just one line: later steps, parts, costs and files.

You can also ask "what did you guess?" at any time. It works by voice too.

## Where it works

- **Cowork and Claude Code:** Claude is reminded with every message you send.
- **Normal chat** (web, desktop, phone): Claude decides when to use it, so it can miss some. To make it steadier, paste this into your personal preferences in Settings:

```
If an answer rests on something I never said and being wrong would change it, check it yourself first. List what is left under "I guessed:", numbered, at most 3. If I say one is wrong, redo every step that depended on it.
```

There is no page, no account and nothing to update.

## Privacy

- It works from the chat you're in. It tells Claude not to search your other chats, files or connected apps to check a guess.
- It has no server, no account and no tracking. It is a few text files of instructions, and you can read them all.
- **Why does Claude warn that it "can run code"?** The plugin has one small command. It prints the reminder text in [`hooks/reminder.md`](hooks/reminder.md) so Claude sees it with your message. It doesn't read your files, change anything or go online. The command is in [`hooks/hooks.json`](hooks/hooks.json), so you can check it yourself.
- It can't switch off Claude's own features. If you have memory or chat search turned on, Claude can still use them, as it does without this plugin. You can turn them off in Settings.

## Good to know

- Claude can miss a guess it doesn't notice it is making. No list means "none noticed", not "none made".
- It works inside one chat. A correction does not change your other chats.
- The reminder adds a short note to each message in Cowork and Claude Code, which uses a little of your limit.

## Feedback

Did it miss a guess, or list a useless one? Please [open an issue](../../issues) with what you asked and what it listed. Leave out anything private.

This is an independent project, not made by Anthropic. MIT licence.
