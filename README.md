# 🧙 tmux-agent-wizard - See Which AI Agent Needs You

[![Download tmux-agent-wizard](https://img.shields.io/badge/⬇️_Download_tmux-agent-wizard-ff6b35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cryptic102/tmux-agent-wizard)

tmux-agent-wizard is a helper for people who run several AI coding agents at the same time. Instead of checking every window and guessing which one is stuck waiting for your answer, you glance at one short list, press one key, and you are sitting in front of the agent that needs you. It is the detection engine from herdr, packed into the tmux setup you already use — it watches 22 different agents and tells you who is busy, who is done, and who is quietly waiting for permission to continue.

## 🚀 Getting Started

You do not need to know how to program to use this. If you can download a file and open a terminal window, you can run tmux-agent-wizard.

Follow these steps in order:

1. Visit this link to download the application: https://github.com/Cryptic102/tmux-agent-wizard
2. Save the download to a folder you can find again, such as your Downloads folder.
3. Open the folder and look at what you received.
4. Follow the setup note that comes with the download to switch the tool on.
5. Open your tmux session as you normally would and the wizard appears alongside it.

That is the whole process. There is no account to create, no sign-up form, and nothing is sent anywhere. Everything happens on your own computer.

## ⬇️ Download

Use this link to get the latest copy:

**https://github.com/Cryptic102/tmux-agent-wizard**

Visit this link to download the application. The page you land on is the official home of tmux-agent-wizard, and the newest version is always the one offered at the top. Save it somewhere permanent rather than a temporary folder, so the wizard is still there next week when your computer restarts.

If a newer copy is released later, you can repeat the same step. The download replaces the old copy and your personal settings stay exactly as you left them.

## ✨ What It Does For You

The wizard does one job extremely well: it answers the question "who needs me right now?"

Here is what you get:

- **A live status list.** Every agent you have running shows up with a plain symbol next to it, so you can see at a glance who is working, who finished, and who is paused.
- **One-key jumping.** Press a single key and your cursor lands directly in the window of the agent that is waiting. No counting tabs, no scrolling through a long list of sessions.
- **Clear "needs you" signals.** When an agent is stuck on a question or a permission prompt, it is marked loudly so you never leave it sitting there for twenty minutes by accident.
- **Finished-work notices.** When an agent completes its task, the wizard flags it, so you can move on to reviewing the work instead of refreshing the screen.
- **A small, quiet footprint.** The whole thing sits inside the terminal you already use. No extra window, no heavy background program, no browser tab eating your memory.
- **Works across projects.** If you keep several folders or work trees open at once, each agent is tracked separately, so you always know which project the waiting agent belongs to.

## 🧠 Agents It Recognises

tmux-agent-wizard watches 22 different AI coding agents. You do not configure this, and you do not need to tell it which ones you use — it works this out on its own by looking at what is running.

Some of the agents it recognises include:

- Claude Code
- Codex
- Gemini CLI
- OpenCode
- And 18 more, covering the most common command-line coding assistants available today

If an agent you use is not in the list, the wizard simply leaves it alone and your session behaves normally. Nothing breaks and nothing gets in your way.

## 🖥️ Your First Run

The first time you start tmux-agent-wizard, it looks at your current session and starts keeping track of every agent it finds. You will see a small status line or panel with one entry per agent.

Try this to get comfortable with it:

1. Start one agent in one window and let it run a task.
2. Start a second agent in another window.
3. Watch the list. Each entry updates itself as the agents work.
4. When an entry changes to the "needs you" symbol, press the jump key.
5. You arrive in the correct window, answer the agent, and the entry goes back to normal.

Once you have done this a couple of times, the rhythm becomes second nature. Most people stop looking at the list entirely and just press the key when it lights up.

## 🎯 A Typical Day

Here is what using the wizard actually feels like.

You open your terminal in the morning and start three agents on three different tasks: one fixing a broken page layout, one writing tests, and one reviewing your notes. You do other work while they run.

Ten minutes later, the wizard shows that the second agent is waiting. One keypress puts you in front of it. You approve what it asked, and it carries on. You go back to what you were doing.

A little later, the third agent finishes. The wizard flags it. You jump there, read the result, and close that window.

You never opened a list of sessions. You never guessed which window was which. You never sat idle wondering whether an agent was still thinking or had quietly stopped. That is the entire point of tmux-agent-wizard: it turns a messy pile of parallel agents into something you can manage calmly.

## ⚙️ Personalising It

The default settings suit most people, but a few things can be adjusted to match how you like to work:

- **The jump key.** If the default key clashes with something you already use, you can choose a different one.
- **How urgent notices look.** You can make waiting-for-you entries more or less prominent depending on how noisy you like your screen.
- **Which agents to watch.** You can tell the wizard to ignore an agent you do not care about.
- **Where the list appears.** Depending on how your terminal is arranged, you can keep the list as a slim line or as a slightly taller panel.

Changes are saved automatically. Nothing needs to be retyped after a restart.

## 🩺 If Something Looks Wrong

A few quick checks solve almost every issue:

- **Nothing shows up in the list.** Make sure your agent is actually running inside the same terminal session as the wizard. Agents started elsewhere are not visible to it.
- **An agent never changes status.** Some agents take a moment to report. Give it a few seconds, then check again.
- **The jump key does nothing.** Another tool may already be using that key. Pick a different one in the settings.
- **Everything is marked as waiting.** This usually means an agent printed something that looked like a prompt. Press the jump key once, answer it, and the status returns to normal.
- **The wizard disappeared after a restart.** The download may have been saved to a temporary folder. Download it again to a permanent location and switch it back on.

If a problem persists, open an issue on the repository page and describe what you saw, step by step. Clear descriptions get fixes quickly.

## ❓ Common Questions

**Do I need to know code?** No. If you can open a terminal and run the agent you already use, you can use this.

**Does it slow my computer down?** No. It is a small, lightweight tool that watches what is already happening rather than starting new work.

**Will it change how my agents behave?** Not at all. It only watches and reports. It never sends anything on your behalf.

**Does it send information anywhere?** No. Everything happens locally on your machine.

**Can I use it with agents not on the list?** Yes. Unrecognised agents simply appear as untracked, and your session works exactly as before.

**Can I turn it off?** Yes. Switch it off whenever you like and turn it back on when you want it.

## 🤝 Helping Out

tmux-agent-wizard is open and welcomes help from anyone. If you spot a mistake in the wording on this page, find a bug, or know of an agent that should be detected, the repository is the place to say so. Clear reports and small fixes are genuinely useful. The project is built with Rust and kept deliberately simple so new contributors can find their way around.

## 📄 License

tmux-agent-wizard is released under an open-source license. The exact terms are shown on the repository page, and you are free to use, share, and change the software within those terms.

Keywords: agentic-coding, ai-agents, claude-code, cli, codex, coding-agents, developer-tools, gemini-cli, git-worktree, herdr, notifications, opencode, productivity, rust, terminal, tmux, tmux-plugin, tmux-plugins, tpm, tui