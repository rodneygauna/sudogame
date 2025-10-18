# 🎮 SUDO  
*A Command-Line Adventure in System Mastery*

> **Tagline:** “Become root. Master the system.”

**Sudo** is a text-based hacking and learning simulator inspired by *Hacknet*, designed to teach real Linux commands through interactive missions and puzzles.  
Players “hack” into virtual systems, but every mission teaches authentic shell concepts — from navigation to scripting — in a fun, story-driven environment.

---

## 🧠 Overview

- **Genre:** Educational Puzzle / Simulation  
- **Theme:** Linux learning through system infiltration  
- **Engine:** [LÖVE (Love2D)](https://love2d.org)  
- **Language:** Lua  
- **Goal:** Help players master the Linux command line in an immersive, gamified setting.  

---

## 🧩 Gameplay Loop

1. **Explore terminals** — connect to simulated systems that represent Linux topics.  
2. **Solve puzzles** — use real commands to uncover files, search logs, fix permissions, and more.  
3. **Learn by doing** — every successful command provides hints and real syntax explanations.  
4. **Advance through ranks** — progress from “User” → “Operator” → “Root.”  

---

## ⚙️ Game Mechanics

| Feature | Description |
|----------|--------------|
| **Command Prompt Interface** | Player interacts entirely through a styled text terminal. |
| **Mission System** | Each mission introduces and reinforces a Linux concept. |
| **Man Pages** | In-game help system explaining commands (e.g., `man ls`). |
| **Privilege System** | `sudo` grants new permissions and system access. |
| **Virtual Network Map** | Represents nodes (missions) as connected systems. |
| **Sandbox Mode** | Post-game mode for free experimentation with commands. |

---

## 🧭 Mission Progression

### **Phase 1: Initiation — Learning the Basics**

| Mission | Objective | Commands | Narrative |
|----------|------------|-----------|------------|
| **1. Hello, World** | Navigate the filesystem | `ls`, `cd`, `pwd` | Find a hidden welcome message in the first node. |
| **2. Read the Manual** | View file contents & help | `cat`, `man`, `clear` | Learn to read docs and uncover hints. |
| **3. Hidden Directories** | Work with hidden files | `ls -a`, `mkdir`, `rmdir` | Clean up a compromised config folder. |
| **4. File Operations 101** | Move, copy, and rename | `cp`, `mv`, `rm`, `touch` | Rebuild a directory after a system failure. |
| **5. Permissions Denied** | Manage file access | `chmod`, `chown`, `ls -l` | Modify file permissions to unlock a script. |

---

### **Phase 2: Exploration — Searching and Reading Systems**

| Mission | Objective | Commands | Narrative |
|----------|------------|-----------|------------|
| **6. Signal in the Noise** | Search through files | `grep`, `less`, `head`, `tail` | Find an AUTH_SUCCESS log entry. |
| **7. Finders Keepers** | Locate files | `find`, `locate`, `updatedb` | Retrieve a keyfile buried in `/var`. |
| **8. Pipes and Filters** | Combine commands | `|`, `>`, `>>` | Generate a report by chaining commands. |
| **9. Process Control** | Manage processes | `ps`, `top`, `kill`, `sleep` | Terminate a rogue script process. |
| **10. Networking 101** | Basic networking | `ping`, `ifconfig`, `curl`, `ssh` | Reconnect to a remote node. |

---

### **Phase 3: Escalation — Becoming the Admin**

| Mission | Objective | Commands | Narrative |
|----------|------------|-----------|------------|
| **11. User Management** | Create users & groups | `adduser`, `passwd`, `groups`, `su` | Rebuild compromised user accounts. |
| **12. Automation** | Write shell scripts | `echo`, `for`, `bash`, `chmod +x` | Automate log scanning with a script. |
| **13. Environment Variables** | Manage env settings | `env`, `export`, `PATH` | Repair a broken `$PATH` to restore command access. |
| **14. Privilege Escalation** | Gain root privileges | `sudo`, `whoami`, `id`, `visudo` | Access restricted directories via sudo. |
| **15. Root Access Granted** | Final challenge | All prior commands | Rebuild and secure a crashed node to become root. |

---

## 🧩 Phase 4: Mastery — The Sandbox

After completing the main campaign, players unlock a **sandbox mode**:
- Free exploration of a simulated Linux environment.  
- Timed challenges (“Find all `.conf` files in 90 seconds”).  
- Community-created missions (JSON or Lua files).  
- “Root Challenges” combining advanced techniques (`grep` + `find` + `tar`).  

---

## 🎓 Learning Outcome Matrix

| Phase | Focus | Key Skills |
|-------|--------|------------|
| Initiation | Filesystem basics | Navigation, reading, and organization |
| Exploration | Searching & filtering | Data parsing, chaining commands |
| Escalation | Administration | Permissions, scripting, environment management |
| Mastery | Real-world fluency | Command synthesis & problem-solving |

---

## 🎨 Style & Presentation

- **Visuals:** Retro CRT terminal look — green or amber text, subtle scanlines, ASCII effects.  
- **Audio:** Ambient hums, typewriter keystrokes, synth drones for atmosphere.  
- **Tone:** Calm, immersive, introspective. “You’re not breaking systems — you’re understanding them.”  

---

## 💬 Example Mission (Tutorial)

**Mission:** *Access Level 1 – The Filesystem*  
**Goal:** Find the hidden codeword in this directory.

```text
mission@sudo:~$ ls
readme.txt
mission@sudo:~$ cat readme.txt
Welcome, trainee. Your task: find the hidden file in this directory.
mission@sudo:~$ ls -a
.  ..  .hidden
mission@sudo:~$ cat .hidden
codeword: elevate
mission@sudo:~$ sudo elevate
ACCESS GRANTED

