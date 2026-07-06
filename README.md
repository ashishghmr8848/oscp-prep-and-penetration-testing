<div align="center">

# 🎯 Penetration Testing — Offensive Security Field Notes

**Hands-on offensive security: box-a-day OSCP prep, Active Directory assessments, web exploitation, and privilege escalation — the way attackers actually think, chained end to end.**

[![Read the Blog](https://img.shields.io/badge/READ-ashishhacks.hashnode.dev-00E5FF?style=for-the-badge&logo=hashnode&logoColor=00E5FF&labelColor=0A0E27)](https://ashishhacks.hashnode.dev/)
[![Posts](https://img.shields.io/badge/POSTS-21-00FF9C?style=for-the-badge&labelColor=0A0E27)](https://ashishhacks.hashnode.dev/archive)
[![Focus](https://img.shields.io/badge/FOCUS-Red_Team_%2F_OSCP-FF3E3E?style=for-the-badge&labelColor=0A0E27)](https://ashishhacks.hashnode.dev/)

</div>

---

> No copy-paste exploit dumps. Every post walks the full kill chain — recon to foothold to privilege escalation to domain admin — showing the enumeration that found the door, the reasoning behind each pivot, and why the attack worked. If you want to watch a defender learn to attack so he can defend better, this is the lab notebook.

```bash
$ whoami
Ashish "Ace" Ghimire — Senior Network & Security Engineer

$ cat ~/.target
discipline : Offensive Security | OSCP Prep | AD Exploitation | Web AppSec
lab        : bare-metal Kali · VirtualBox · GOAD (Game of Active Directory)
method     : one box a day — enumerate, exploit, escalate, document, publish
creds      : OSCP · CCNP · AWS SAA · AZ-500 · RHCSA (CISSP in progress)
why        : you defend better once you've kicked the door in yourself
```

---

## 🗺️ The Spine: Box-a-Day OSCP Prep

This blog is built around a public OSCP journey — one machine a day, every enumeration path and exploit written up as it happened. The tracks below follow the kill chain.

### 🚀 Start Here — Kickoff & Foundations
| Date | Post | What it covers |
|------|------|----------------|
| Jun 14 | [I'm Hacking a Box a Day Until I Pass the OSCP. Come With Me](https://ashishhacks.hashnode.dev/i-m-hacking-a-box-a-day-until-i-pass-the-oscp-come-with-me) | The series kickoff — the plan, the discipline, and the rules of the grind. |
| Jun 16 | [The Boring Post That Decides Whether You Pass](https://ashishhacks.hashnode.dev/the-boring-post-that-decides-whether-you-pass) | Enumeration methodology and note-taking — the unglamorous work that wins exams. |
| Jun 12 | [Linux for Cybersecurity Professionals: The Definitive Practical Guide](https://ashishhacks.hashnode.dev/linux-for-cybersecurity-professionals-the-definitive-practical-guide) | The Linux fluency every offensive operator needs, built for practical use. |

### 🔎 Service Enumeration & Exploitation
Turning open ports into footholds — one protocol at a time.

| Date | Post | Target |
|------|------|--------|
| Jun 14 | [Port 21 Is Talking. Are You Listening?](https://ashishhacks.hashnode.dev/port-21-is-talking-are-you-listening) | FTP enumeration & exploitation |
| Jun 14 | [Port 22 Doesn't Let You In. It Lets You Back.](https://ashishhacks.hashnode.dev/port-22-doesn-t-let-you-in-it-lets-you-back) | SSH as a re-entry vector |
| Jun 14 | [Port 445 Overshares. Lean In.](https://ashishhacks.hashnode.dev/port-445-overshares-lean-in) | SMB enumeration |
| Jun 16 | [The Front Desk That Confirms Who Works Here](https://ashishhacks.hashnode.dev/the-front-desk-that-confirms-who-works-here) | Username enumeration — building a valid-user list |
| Jun 16 | [The Magic Word Is "public"](https://ashishhacks.hashnode.dev/the-magic-word-is-public) | SNMP enumeration (default community strings) |
| Jun 17 | [The Share That Trusts You to Be Root](https://ashishhacks.hashnode.dev/the-share-that-trusts-you-to-be-root) | NFS enumeration & exploitation *(Part 07)* |
| Jun 18 | [A Database Is Just a Shell That Hasn't Introduced Itself Yet](https://ashishhacks.hashnode.dev/a-database-is-just-a-shell-that-hasn-t-introduced-itself-yet) | MSSQL · MySQL · Postgres · Redis *(Part 9)* |

### 🕸️ Web Application Attacks
| Date | Post | Technique |
|------|------|-----------|
| Jun 17 | [Every Web App Is Lying to You. Find Out How.](https://ashishhacks.hashnode.dev/every-web-app-is-lying-to-you-find-out-how) | Web enum — dirbusting, vhosts, tech fingerprinting *(Part 11)* |
| Jun 20 | [The Page That Reads Whatever File You Ask It To](https://ashishhacks.hashnode.dev/the-page-that-reads-whatever-file-you-ask-it-to) | LFI/RFI, directory traversal, log poisoning to RCE *(Part 12)* |
| Jun 25 | [The Login Form That Can't Tell Code From Conversation](https://ashishhacks.hashnode.dev/the-login-form-that-can-t-tell-code-from-conversation) | SQL injection — manual exploitation, auth bypass, sqlmap *(Part 13)* |
| Jun 25 | [The "Upload Your Profile Picture" Button That Wasn't Checking](https://ashishhacks.hashnode.dev/the-upload-your-profile-picture-button-that-wasn-t-checking) | File upload vulnerabilities to code execution |

### 🧗 Privilege Escalation
| Date | Post | Target |
|------|------|--------|
| Jun 26 | [You Got a Shell. Now You're Nobody. Let's Fix That.](https://ashishhacks.hashnode.dev/you-got-a-shell-now-you-re-nobody-let-s-fix-that) | Shell stabilization & the climb from www-data |
| Jun 26 | [When the Easy Paths Are Locked, You Go Deeper](https://ashishhacks.hashnode.dev/when-the-easy-paths-are-locked-you-go-deeper) | Advanced Linux privilege escalation |
| Jun 29 | [Same Climb, New Mountain: Welcome to Windows](https://ashishhacks.hashnode.dev/same-climb-new-mountain-welcome-to-windows) | Windows PrivEsc I — enumeration, services, registry, scheduled tasks *(Part 18)* |

### 🏰 Active Directory
| Date | Post | What it covers |
|------|------|----------------|
| Jun 11 | [Pwning Active Directory from Zero to Domain Admin: A Homelab Walkthrough](https://ashishhacks.hashnode.dev/pwning-active-directory-from-zero-to-domain-admin-a-homelab-walkthrough) | Full AD kill chain — foothold to Domain Admin, start to finish. |
| Jun 12 | [I Am a Broadcast And Someone Just Locked Me in a Room](https://ashishhacks.hashnode.dev/i-am-a-broadcast-and-someone-just-locked-me-in-a-room) | Abusing broadcast name resolution (LLMNR/NBT-NS) to capture credentials. |

### 🧰 References & Cheatsheets
| Date | Post | What it covers |
|------|------|----------------|
| Jun 21 | [The OSCP Toolkit: Every Tool You Need to Pass the Exam](https://ashishhacks.hashnode.dev/the-oscp-toolkit-every-tool-you-need-to-pass-the-exam) | The tools that matter — and knowing which to reach for, when. |
| Jun 25 | [The OSCP Kali Command Reference: Every Syntax You'll Actually Reach For](https://ashishhacks.hashnode.dev/the-oscp-kali-command-reference-every-syntax-you-ll-actually-reach-for) | The command syntax you'll actually use under exam pressure. |

---

## 🧰 Arsenal Covered

![Kali](https://img.shields.io/badge/Kali_Linux-000000?style=flat-square&logo=kalilinux&logoColor=00FF9C&labelColor=0A0E27)
![Nmap](https://img.shields.io/badge/Nmap-000000?style=flat-square&logoColor=00FF9C&labelColor=0A0E27)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-000000?style=flat-square&logoColor=FF3E3E&labelColor=0A0E27)
![Metasploit](https://img.shields.io/badge/Metasploit-000000?style=flat-square&logo=metasploit&logoColor=FF3E3E&labelColor=0A0E27)
![BloodHound](https://img.shields.io/badge/BloodHound-000000?style=flat-square&logoColor=00E5FF&labelColor=0A0E27)
![sqlmap](https://img.shields.io/badge/sqlmap-000000?style=flat-square&logoColor=00E5FF&labelColor=0A0E27)
![GOAD](https://img.shields.io/badge/GOAD_Lab-000000?style=flat-square&logoColor=00FF9C&labelColor=0A0E27)

---

## 🔗 Connect

[![Blog](https://img.shields.io/badge/Blog-Hashnode-00E5FF?style=flat-square&logo=hashnode&logoColor=00E5FF&labelColor=0A0E27)](https://ashishhacks.hashnode.dev/)
[![X](https://img.shields.io/badge/X-@PingAshish-00FF9C?style=flat-square&logo=x&logoColor=00FF9C&labelColor=0A0E27)](https://x.com/PingAshish)

---

<div align="center">

**Enumerate everything. Trust nothing. Try harder.**

</div>
