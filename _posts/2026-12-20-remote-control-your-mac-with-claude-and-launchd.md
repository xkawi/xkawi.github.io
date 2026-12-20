---
title: "Remote-Controlling Your Mac From Anywhere With Claude + launchd"
date: 2026-12-20
description: "A how-to guide for keeping a Claude Code remote-control session alive on your Mac 24/7 using launchd and tmux, so you can drive your machine from claude.ai on any device."
tags: ["macos", "claude", "automation", "how-to"]
ai_assisted: true
---

### Why you'd want this

Claude Code has a `remote-control` mode: run `claude remote-control` on a machine, and that machine shows up as a session you can open and drive from claude.ai — on your phone, a tablet, someone else's laptop, wherever you're logged in. No SSH keys to manage, no VPN, no port forwarding. If you can reach claude.ai, you can reach your Mac.

The catch is that it only works while the command is actually running. Close the terminal, and it's gone. Reboot your Mac, and it's gone. That's fine if you only ever want it on demand, but if you want your home machine reachable *whenever you happen to think of it* — mid-commute, from a work laptop, from bed — you want it running persistently, surviving terminal closes, and coming back automatically after a restart.

That's a job for `launchd`, macOS's service manager, paired with `tmux` to give the process a durable home to live in. This post walks through the setup, including a couple of non-obvious failure modes I hit along the way that are worth knowing about up front.

### Who this is for

Anyone comfortable with a terminal, basic shell scripting, and macOS's `launchctl`. You don't need deep `launchd` expertise — I'll explain the parts that matter — but you should be the kind of person who's fine editing a plist and reading `ps` output when something misbehaves.

### How it fits together

```
launchd (on login, and every 5 min)
   └─ runs a small "ensure" script
         └─ checks: is a tmux session already running?
               no  → start one, running `claude remote-control` inside it
               yes → do nothing
```

tmux is the key piece: it gives the `claude remote-control` process a session that keeps running detached, independent of any terminal window. launchd's job is just to make sure that session exists — at login, and periodically in case it ever dies.

### Step 1 — the guard script

This is the script launchd actually calls. It's intentionally dumb: check if the session exists, and if not, create it.

```bash
#!/bin/bash
# claude-remote-ensure.sh
set -euo pipefail

SESSION="claude-remote"
NAME="my-mac"                        # shows up as the session name on claude.ai
TMUX=/opt/homebrew/bin/tmux
CLAUDE=/opt/homebrew/bin/claude

if "$TMUX" has-session -t "$SESSION" 2>/dev/null; then
    exit 0
fi

# launchd jobs start with a bare PATH (/usr/bin:/bin:/usr/sbin:/sbin), so
# anything installed via Homebrew/nvm/pyenv etc. won't be found unless we
# source the normal shell startup files first. Running through a
# login+interactive zsh (-il) does that, then `exec`s into the real
# command so the tmux pane tracks that process directly, not a leftover
# shell.
CMD="zsh -ilc 'exec \"$CLAUDE\" remote-control --name \"$NAME\"'"

exec "$TMUX" new-session -d -s "$SESSION" "$CMD"
```

That PATH detail matters more than it looks. If `claude remote-control` ever shells out to a tool you installed via Homebrew or a version manager, and the process was started with launchd's bare environment, it simply won't find it — with no obvious error pointing at "PATH" as the cause. Routing the launch through `zsh -ilc` (interactive + login) makes it source `~/.zprofile` and `~/.zshrc` exactly like opening a normal Terminal window would, before handing off to the real command.

Save it somewhere stable, e.g. `~/scripts/claude-remote-ensure.sh`, and make it executable:

```sh
chmod +x ~/scripts/claude-remote-ensure.sh
```

### Step 2 — the LaunchAgent

Here's the part that's easy to get wrong (I got it wrong first — more on that in the caveats). Create `~/Library/LaunchAgents/com.user.clauderemote.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.clauderemote</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>/Users/you/scripts/claude-remote-ensure.sh</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/Users/you</string>
    <key>RunAtLoad</key>
    <true/>
    <key>StartInterval</key>
    <integer>300</integer>
    <key>StandardOutPath</key>
    <string>/tmp/claude-remote.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/claude-remote.err</string>
</dict>
</plist>
```

The two load-bearing keys:

- `RunAtLoad` — run once when the agent loads (i.e. at login).
- `StartInterval` of `300` — also run every 5 minutes, regardless of exit status. If the session ever died (crash, manual kill, whatever), the next tick notices and recreates it. Recovery is "within 5 minutes," not instant, but it's automatic.

Load it:

```sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.clauderemote.plist
```

### Step 3 — connect from anywhere

With the session running, open claude.ai on any device, find the remote-control session by the name you gave it (`my-mac` in the example above), and you're in — a terminal on your Mac, from your phone (this is my default workflow), from a browser on any machine you have access too.

### A quick status/recovery helper

Handy to have on hand for when you want to check or force things manually, rather than wait for the next scheduled tick:

```bash
#!/bin/bash
# claude-remote-ctl.sh [status|recover|logs]
SESSION="claude-remote"
NAME="my-mac"
TMUX=/opt/homebrew/bin/tmux
LABEL="com.user.clauderemote"

status() {
    launchctl print "gui/$(id -u)/$LABEL" 2>/dev/null | grep -E "state =|last exit code|runs ="
    if "$TMUX" has-session -t "$SESSION" 2>/dev/null; then
        "$TMUX" list-sessions -F "#{session_name}: created #{t:session_created}" | grep "^$SESSION:"
        "$TMUX" capture-pane -t "$SESSION" -p | tail -15
    else
        echo "no tmux session named '$SESSION'"
    fi
    pgrep -fl "claude remote-control" || echo "no claude remote-control process running"
}

recover() {
    "$TMUX" kill-session -t "$SESSION" 2>/dev/null || true
    "$(dirname "$0")/claude-remote-ensure.sh"
    sleep 1
    status
}

case "${1:-status}" in
    status)  status ;;
    recover) recover ;;
    logs)    tail -20 /tmp/claude-remote.log /tmp/claude-remote.err ;;
    *) echo "usage: $0 [status|recover|logs]"; exit 1 ;;
esac
```

### Caveats

A few things worth knowing before you set this up:

- **Don't reach for `KeepAlive=true`.** My first instinct was to make launchd supervise the session with `KeepAlive=true` on the raw `tmux new-session -d ...` command. Don't — `tmux new-session -d` forks the session and exits successfully in under a second, every time. `KeepAlive=true` sees that exit and instantly relaunches the same command, which now fails with `duplicate session` because the session it just created still exists. That failure triggers another relaunch. Forever. I found mine with over 1,000 recorded `runs` and a stderr log full of `duplicate session` lines, silently thrashing in the background for months. `RunAtLoad` + `StartInterval` on an idempotent script, like above, avoids this entirely.
- **This is a LaunchAgent, not a LaunchDaemon** — it runs in your GUI login session, not as a system-wide service. Logging out of macOS or rebooting kills the tmux session along with everything else in that session; `RunAtLoad` brings it back on your *next* login, but not while you're logged out.
- **Your Mac needs to actually be reachable** — awake, and on the network. If it's asleep, there's no process to connect to. If you want genuine "always reachable," you'll want to adjust Energy Saver / Power settings (or use `caffeinate`) so it doesn't sleep, which has its own power/battery tradeoffs worth thinking about for a laptop. If it's a MacBook and you're running it lid-closed, there's an extra wrinkle: macOS only stays awake in that "clamshell mode" state if the machine is on AC power *and* detects an external display connected — closing the lid on battery alone, or on power with nothing plugged into the video output, puts it straight to sleep (and the tmux session with it). A cheap "dummy" HDMI/USB-C adapter — a dongle with just enough circuitry to fake an EDID signal — tricks macOS into thinking a real monitor is attached, satisfying that requirement with no actual screen plugged in.
- **Treat it like you would an SSH key.** This gives any session logged into your claude.ai account a real terminal on this machine. That's extremely convenient and also exactly as sensitive as it sounds — the usual account-security hygiene (strong auth on your Claude account) applies here with real teeth.
- **Re-login behavior is a bit of an open question.** Whether an active remote-control connection survives something like a Claude account token refresh or a `claude login` isn't something I've found documented one way or the other. A routine silent token refresh seems to be fine in practice; switching accounts on the machine is more likely to break the connection, in which case the recovery script above gets you back up immediately rather than waiting for the next `StartInterval` tick.

Once it's set up, it mostly disappears into the background — which is exactly the point.
