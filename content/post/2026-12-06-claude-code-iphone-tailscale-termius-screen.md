---
title: "Run Claude Code from Your iPhone with Tailscale, Termius and screen"
description: "Run Claude Code on your Mac and check on it from your iPhone. A step-by-step setup with Tailscale, Termius, SSH and GNU screen, plus the gotchas I hit."
author: Ming Tang
date: '2026-12-06'
slug: claude-code-iphone-tailscale-termius-screen
categories:
  - bioinformatics
  - AI
tags:
  - claude-code
  - AI
  - tailscale
  - ssh
  - screen
  - unix
  - remote-work
  - tutorial
math: false
header:
  caption: ''
  image: ''
---

I use Claude Code almost every day. Some tasks run for a long time: porting an old tool, building a pipeline, writing an analysis report. I do not want to sit in front of my Mac the whole time.

So I set things up to run Claude Code on my Mac and check on it from my iPhone. I can approve a step, answer a question, or give it the next instruction while I am away from my desk.

I set this up a while ago and then forgot exactly how I did it. This post is my notes for future me, and hopefully for you. It is based on [Pete Sena's post](https://petesena.medium.com/how-to-run-claude-code-from-your-iphone-using-tailscale-termius-and-tmux-2e16d0e5f68b) on the same setup with tmux. I use GNU screen instead.

## How the pieces fit together

There are four pieces, and each does one job:

| Piece | What it does |
|---|---|
| [Tailscale](https://tailscale.com/) | A private network between your Mac and your iPhone. No ports open to the internet. |
| Remote Login (SSH) | The door into your Mac. |
| [Termius](https://termius.com/) | The SSH app on your iPhone. |
| [GNU screen](https://www.gnu.org/software/screen/) | Keeps Claude Code running after you disconnect, and lets you re-attach from anywhere. |

The flow: start Claude Code inside a screen session on the Mac. Later, open Termius on the phone, SSH into the Mac over Tailscale, and attach to the same screen session. You see exactly what Claude is doing, and you can type into it.

## Step 1: Install Tailscale on the Mac and the iPhone

Install the Tailscale app on your Mac and sign in. Then install the Tailscale app on your iPhone and sign in with **the same account**. Both devices are now on your private network (your "tailnet").

On the Mac, I also installed the command line tool from the Tailscale menu bar app (look for "Install CLI" in the settings). Then you can check things from the terminal:

```bash
tailscale status    # list the devices on your tailnet
tailscale ip -4     # this Mac's Tailscale IP, something like 100.x.y.z
tailscale netcheck  # network diagnostics if something does not connect
```

`tailscale status` should list both your Mac and your iPhone. If the phone is missing, open the Tailscale app on the phone and make sure it is connected.

With MagicDNS (on by default), you can reach your Mac by its machine name, for example `your-mac`, instead of memorizing the IP.

## Step 2: Turn on Remote Login on the Mac

Go to **System Settings → General → Sharing → Remote Login** and turn it on. Click the ⓘ next to it and allow access only for your own user.

Your Mac now accepts SSH connections on port 22. Because the phone reaches the Mac through Tailscale, you never need to open port 22 on your router. Do not port-forward it.

Test it from another computer on your tailnet:

```bash
ssh you@your-mac
```

Replace `you` with your Mac username (run `whoami` if you are not sure) and `your-mac` with the name from `tailscale status`.

## Step 3: Set up Termius on the iPhone

Install Termius on your iPhone and create a new host:

- **Address:** your Mac's Tailscale name (`your-mac`) or its `100.x.y.z` IP
- **Port:** 22
- **Username:** your Mac username
- **Authentication:** a password or an SSH key

**Use the Tailscale IP first.** When I set this up again on my phone, Termius kept saying "connection could not be established," even though Tailscale showed all three devices and the Mac answered pings. Changing the Address field to the Mac's `100.x.y.z` IP (run `tailscale ip -4` on the Mac) fixed it right away. Once the IP works, you can switch to the machine name if you like. Also leave Mosh off for this host unless you have installed `mosh-server` on the Mac.

Honest confession: I started with my macOS password. It works, and Tailscale keeps the port off the internet. But an SSH key is better, and it means no typing passwords on a phone keyboard.

To use a key, generate one in Termius (in the Keychain section, an ED25519 key is fine). Termius can export the public key to the host for you. Or copy the public key and add it to your Mac by hand:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
# paste the public key (one line starting with ssh-ed25519) at the end of this file
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Connect once with the key to make sure it works. Only then, if you want, turn off password login. macOS reads extra sshd settings from `/etc/ssh/sshd_config.d/`, and sshd keeps the first value it reads, so give the file a name that sorts first:

```bash
sudo tee /etc/ssh/sshd_config.d/000-no-password.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
EOF
sudo sshd -T | grep -E 'passwordauthentication|kbdinteractive'
```

Keep one working session open while you test, so you cannot lock yourself out.

Termius also has a desktop app. On a paid plan, hosts, keys and snippets sync between the Mac and the phone, which is handy for setting things up with a real keyboard. On the free plan, just add the host directly on the phone. It takes a minute.

## Step 4: Keep Claude Code alive with screen

This is the part that makes it work. If you start `claude` directly in an SSH session, it dies the moment your phone locks or switches from Wi-Fi to cellular. screen keeps it running on the Mac no matter what happens to the connection.

Here is my `~/.screenrc`, straight from my [dotfiles on GitHub](https://github.com/crazyhottommy/odyssey_dot_files/blob/master/.screenrc):

```bash
startup_message off
vbell off
autodetach on
shell -$SHELL

bind c screen 1
bind ^c screen 1
bind 0 select 10
screen 1

term xterm-256color

hardstatus alwayslastline
# Very nice tabbed colored hardstatus line
hardstatus string '%{= kG}[ %{G}%H | %{R}%l %{g}][%= %{= kw}%?%-Lw%?%{r}(%{W}%n*%f%t%?(%u)%?%{r})%{w}%?%+Lw%?%?%= %{g}][%{B} %d/%m %{W}%c %{g}]'

# change command character from ctrl-a to ctrl-b (emacs users may want this)
#escape ^Bb

# Hide hardstatus: ctrl-a f
bind f eval "hardstatus ignore"
# Show hardstatus: ctrl-a F
bind F eval "hardstatus alwayslastline"
```

What the lines do:

- `autodetach on` is the key line: if the connection drops, the session detaches instead of dying.
- `startup_message off` and `vbell off` skip the splash screen and the screen flash.
- `shell -$SHELL` starts your normal shell as a login shell, so your `PATH` and aliases are there.
- The `bind c`, `bind 0` and `screen 1` lines number windows from 1 instead of 0, which matches the keyboard.
- The `hardstatus` lines draw a status bar at the bottom with the host name, the window list and the time. `Ctrl-a f` hides it and `Ctrl-a F` brings it back, handy on a small phone screen.

One line I would add: `defscrollback 10000`. The default scrollback is only 100 lines, and you will want more when Claude prints a long diff.

On the Mac, start a named session and launch Claude Code inside it:

```bash
screen -S claude      # new session named "claude"
cd ~/my-project
claude
```

Detach with `Ctrl-a` then `d`. Claude keeps working in the background.

From the iPhone, after connecting in Termius:

```bash
screen -ls             # list sessions
screen -x claude       # attach and share it (the Mac stays attached too)
screen -d -r claude    # or take it over (detaches the Mac)
```

### My attach script: `ccs`

I got tired of typing those on a phone keyboard, so I wrote a tiny script. It attaches to the `claude` session if it exists, and creates it if it does not:

```bash
#!/bin/bash
# ccs: attach to my Claude Code screen session, or create it if it doesn't exist.
# Usage: ccs [session-name]    (default: claude)
name="${1:-claude}"
if screen -ls | grep -q "[0-9]\.${name}[[:space:]]"; then
  exec screen -d -r "$name"    # take the session over (detaches the Mac's terminal)
else
  exec screen -S "$name"       # start a new named session
fi
```

Save it as `~/.local/bin/ccs` (any folder on your `PATH` works) and make it executable:

```bash
chmod +x ~/.local/bin/ccs
```

Now on the phone I connect and type three letters: `ccs`. You can also save `ccs` as a Termius snippet so it is one tap.

Do not name it `cc`. That is the C compiler, and if your script folder comes first on your `PATH`, it would shadow the compiler and break R package installs that compile code. Run `which` on a name before you pick it.

## Gotchas I hit

**Start Claude on the Mac first.** Claude Code keeps its login in the macOS Keychain, and an SSH session may not be able to unlock it. A fresh `claude` started over SSH can ask you to log in again. Starting it locally inside screen, then attaching from the phone, avoids that.

**macOS privacy settings.** If a shell started over SSH cannot read `~/Documents` or `~/Desktop`, that is macOS privacy protection. Remote Login has an "Allow full disk access for remote users" option. Again, a session started locally in Terminal and attached later does not have this problem.

**Your Mac goes to sleep.** If the Mac sleeps, Tailscale drops and so does your connection. A laptop with the lid closed sleeps (unless it is plugged in with an external display). Inside a screen window, run:

```bash
caffeinate -dis
```

This keeps the display and the system awake while it runs (`-s` only works on AC power). Claude Code also starts its own short `caffeinate` while it is working, but that does not cover the time it is waiting for you. A desktop Mac like a Mac mini is the most reliable host. I wrote about setting one up in my [OpenClaw on a Mac mini post](/post/openclaw-ai-assistant-mac-mini-setup/).

**The screen that ships with macOS is ancient.** `/usr/bin/screen` is version 4.00.03 from 2006. It works, but colors and Unicode can look off. `brew install screen` gives you a current 5.x version.

**Scrolling.** Swiping in Termius scrolls the phone's view, not screen's history. To scroll back through Claude's output, enter copy mode with `Ctrl-a` then `[`, move with the arrow keys, and press `Esc` to leave. Termius has a Ctrl key on its extra keyboard row. If you use tmux, I wrote about [tmux scroll mode](/archive/how-to-enable-the-scroll-mode-for-tmux/) years ago.

**One VPN at a time on iOS.** If you turn on another VPN app on the phone, Tailscale disconnects. Turn it off and reconnect Tailscale.

**Keep it private.** Port 22 stays inside your tailnet. Use a key, consider turning off password login, and only add devices you own to the tailnet.

## What does it cost?

Apart from Claude Code itself (which needs a Claude plan or API credits), this setup can be free:

- **Tailscale:** the free Personal plan covers up to 6 users and unlimited personal devices. It is licensed for non-commercial use. The paid plans are for teams and businesses.
- **Termius:** the free Starter plan includes SSH, SSH keys and snippets, which is everything this post uses. Syncing hosts and keys across devices is a paid feature. I am on a Pro trial right now, and the free plan covers everything here.
- **SSH and screen:** built into macOS.

If you would rather use a different iPhone SSH app:

- **Blink Shell** is open source and supports Mosh, which handles switching between Wi-Fi and cellular better than plain SSH. The full version is a paid subscription.
- **Secure ShellFish** is free with ads, with a paid upgrade.
- **WebSSH** is free for one saved connection, and one is all you need here.

Prices and plans change, so check [tailscale.com/pricing](https://tailscale.com/pricing), [termius.com/pricing](https://termius.com/pricing) and the App Store before you rely on them.

## Alternatives

**tmux instead of screen.** Same idea, different keys. Pete Sena's post uses `tmux new -s claude` and `tmux attach -t claude`. Use whichever you know.

**Claude Code's built-in Remote Control.** Newer versions of Claude Code have a Remote Control feature (`claude --remote-control`) that lets you continue a local session from the Claude app. It is simpler to set up. I still like the SSH route because I get a full terminal on the phone: I can run `git status`, peek at a file with `head`, or check a log, not just talk to Claude.

## Why this matters

This is another example of what I keep saying in [Is Bioinformatics Doomed?](/post/is-bioinformatics-doomed-future-of-bioinformatics-ai/): AI amplifies what you already know. Nothing in this setup is new. SSH, screen and `~/.ssh/authorized_keys` are the same Unix basics I learned more than ten years ago. Knowing them is what lets me run [Claude Code](/post/reviving-beta-chip-seq-rna-seq-integration-python3/) from anywhere. If the terminal still feels scary, my old post on [setting up the Mac terminal with oh-my-zsh](/archive/change-the-mac-terminal-color-scheme-and-use-oh-my-zsh/) is a gentle start.

Do you run Claude Code from your phone? screen or tmux? Tell me on [X](https://x.com/tangming2005) or [LinkedIn](https://www.linkedin.com/in/ming-tommy-tang-40650014/), or leave a comment below.
