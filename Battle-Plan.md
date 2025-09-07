# CyberPatriot Battle Plan

## Windows 10 /Windows Server Battle Plan

This guide covers hardening procedures for Windows Desktop environments (e.g., Windows 10, Windows 11). Prioritize these tasks to maximize points and secure the system efficiently.

### Priority 1: The First 15 Minutes
These tasks must be completed immediately to secure the system from initial threats.

Read the README File:

Action: Stop and read any README.txt or Instructions.txt on the desktop or in the user's home folder.

Why: This file contains critical information about the system's purpose and what services must be kept running. Ignoring it can cause you to lose points by disabling a required service.

**Change Administrator Passwords:**

Action: Reset the password for the built-in Administrator account and any other admin-level users. Use a strong, unique password.

Why: Default or weak passwords are the most common entry point for attackers. This is your first and most critical line of defense.

**Review All User Accounts (lusrmgr.msc):**

Action: Open Local Users and Groups (lusrmgr.msc). Look for any unauthorized or suspicious user accounts and disable or delete them. Check group memberships (especially the "Administrators" group).

Why: Attackers often create rogue accounts for persistent access. Removing them locks them out.

**Check for Running Malware:**

Action: Open Task Manager (Ctrl+Shift+Esc) and look for strange or resource-heavy processes. Check the "Startup" tab for suspicious programs that launch at boot. Run a quick scan with Windows Defender.

Why: Active malware can undo your security changes or exfiltrate data. Neutralizing it early is key.

**Review Firewall Status (wf.msc):**

Action: Ensure the Windows Defender Firewall is turned on for all profiles (Domain, Private, Public).

Why: The firewall is your primary defense against network-based attacks.

### Priority 2: Core Security Hardening
Systematically work through this list after the initial triage. This is where most points are scored.

**Update the System:**

Action: Check for and install any pending Windows Updates.

Why: Updates patch known vulnerabilities that are actively exploited by attackers and scoring engines.

**Enforce Strong Password Policies (gpedit.msc):**

Action: Navigate to Computer Configuration > Windows Settings > Security Settings > Account Policies > Password Policy. Enforce password history, maximum age, minimum length (e.g., 12+ characters), and complexity.

Why: A strong password policy prevents users from choosing weak, easily guessable passwords.

**Set Account Lockout Policies (gpedit.msc):**

Action: In Account Policies, set an Account lockout threshold (e.g., 5 invalid logon attempts) and a lockout duration.

Why: This mitigates brute-force attacks by locking an account after multiple failed login attempts.

**Configure Auditing Policies (gpedit.msc):**

Action: Navigate to Local Policies > Audit Policy. Enable auditing for Audit account logon events and Audit logon events (both success and failure).

Why: Auditing creates a log of security-related events, which is crucial for answering forensics questions and tracking unauthorized access attempts.

**Disable Guest Account:**

Action: In lusrmgr.msc, ensure the Guest account is disabled.

Why: The Guest account is a security risk and provides an unnecessary entry point.

**Secure Remote Desktop Protocol (RDP):**

Action: If RDP is not required by the README, disable it (System Properties > Remote Settings). If it is required, ensure only authorized users are in the Remote Desktop Users group.

Why: RDP is a common target for attacks. It should be disabled if not essential.

### Priority 3: Advanced Hardening
Tackle these tasks if you have secured the core system and have extra time.

**Review Shared Folders:**

Action: Check for any open network shares. Remove unnecessary shares and tighten permissions on required ones to ensure they are not accessible to "Everyone."

Why: Open shares can expose sensitive data to anyone on the network.

**Application Whitelisting (AppLocker):**

Action: Use AppLocker (gpedit.msc) to create rules that only allow approved applications to run.

Why: This prevents unauthorized or malicious software from being executed.


## Ubuntu Linux CyberPatriot Battle Plan
🐧 ### Linux (Ubuntu) Battle Plan
This guide covers hardening procedures for Ubuntu Linux environments. Linux is powerful and flexible, so precision is key.

**Priority 1: The First 15 Minutes**
Read the README File:

Action: cat ~/README.txt. Stop and read the instructions. It contains vital information.

Why: The README tells you which services (like apache2 or sshd) are required. Disabling the wrong service can cost you points.

**Change All User Passwords:**

Action: Use passwd <username> for every user on the system, especially root. Make passwords strong and unique.

Why: Just like on Windows, weak or default passwords are the #1 vulnerability.

**Review All User Accounts:**

Action: Examine the /etc/passwd file (cat /etc/passwd). Look for any unfamiliar user accounts. Pay close attention to users with a UID of 0 (root access).

Why: Attackers create hidden or unauthorized accounts for persistence. Lock or delete any accounts that don't belong.

**Check for Malicious Processes:**

Action: Use ps aux or top to view all running processes. Look for anything with a strange name or high CPU usage.

Why: Malicious scripts or reverse shells can be running in the background. Kill any suspicious processes with kill -9 <PID>.

**Check Listening Ports:**

Action: Run netstat -tulpn or ss -tulpn. This shows all open ports and the services listening on them.

Why: This is the fastest way to find unauthorized network services (like a backdoor listener). If you see a service that shouldn't be running, stop it.

**Priority 2: Core Security Hardening**
Update the System:

Action: Run sudo apt update and then sudo apt upgrade -y.

Why: Updates patch critical security vulnerabilities in the operating system and installed software.

**Configure the Firewall (UFW):**

Action: Enable the Uncomplicated Firewall with sudo ufw enable. Allow only the services required by the README (e.g., sudo ufw allow ssh, sudo ufw allow http).

Why: A properly configured firewall is your best defense against network scans and attacks.

**Secure SSH (sshd_config):**

Action: Edit the SSH configuration file (sudo nano /etc/ssh/sshd_config). Disable root login (PermitRootLogin no).

Why: Disabling direct root login forces attackers (and administrators) to log in as a regular user first, which is more secure and creates a better audit trail.

**Review sudo Access:**

Action: Check which users have sudo privileges by viewing the sudo or admin group members (getent group sudo). Remove any unauthorized users from this group (sudo gpasswd -d <username> sudo).

Why: Sudo access gives a user full root control. It must be strictly limited to authorized administrators.

**Check for Malware & Rootkits:**

Action: Install and run chkrootkit and rkhunter to scan for common rootkits.

Why: Rootkits are a form of deep-level malware that can be very difficult to detect manually.

**Priority 3: Advanced Hardening**
**Set Strong Password Policies:**

Action: Install libpam-pwquality and edit /etc/security/pwquality.conf to enforce password complexity, length, and history.

Why: This prevents users from choosing weak passwords that can be easily cracked.

**Configure System Auditing (auditd):**

Action: Install auditd and configure rules in /etc/audit/rules.d/ to monitor for critical file changes (like /etc/passwd) and suspicious system calls.

Why: Auditing provides a detailed log of system activity, which is essential for forensic investigations.

🔎 ### Forensics & Incident Response Guide
In every competition, you will be asked forensics questions. These questions require you to act like a digital detective, searching for clues left behind by an attacker.

**The Golden Questions of Forensics**
Who logged in? (Which user accounts?)

What did they do? (What files were changed? What programs were run?)

When did it happen? (Timestamps are critical!)

Where did they come from? (IP addresses, logon types)

**Common Forensics Tasks & How to Solve Them**
**"What is the secret message in this file?" (Steganography/File Analysis)**

How: Look for unusually large image files or documents. Use the strings command in Linux or open files in Notepad on Windows to look for plain text. Check file properties and metadata.

"An attacker downloaded a file. What was the filename?" (Browser/System History)

How: Check the browser history (Chrome, Firefox, Edge). Look in the user's Downloads folder. Check the user's command history in Linux (.bash_history).

**"Who was the last user to log in?" (Event Logs/Log Files)**

Windows: Open Event Viewer (eventvwr.msc), go to Windows Logs > Security. Filter for Event ID 4624 (An account was successfully logged on).

Linux: Use the last or lastlog commands. Check the /var/log/auth.log file (grep "Accepted password" /var/log/auth.log).

**"An attacker changed a file. When was it modified?" (File System Forensics)**

Windows: Right-click the file -> Properties.

Linux: Use the stat <filename> command.

**"What malicious service was added?" (System Configuration)**

Windows: Open services.msc and look for services with strange names or descriptions. Check Task Scheduler for suspicious scheduled tasks.

Linux: Check the contents of /etc/init.d/ or /etc/systemd/system/ for unusual scripts. Look at crontab -l for suspicious scheduled jobs.

### TIPS

[14 Essential Keyboard Shortcuts for Ubuntu (Plus Cheat Sheet!) - OMG! Ubuntu! (omgubuntu.co.uk)](https://www.omgubuntu.co.uk/2019/09/useful-ubuntu-keyboard-shortcuts)

[Useful keyboard shortcuts (ubuntu.com)](https://help.ubuntu.com/stable/ubuntu-help/shell-keyboard-shortcuts.html.en)

[apropos command in Linux with Examples - GeeksforGeeks](https://www.geeksforgeeks.org/apropos-command-in-linux-with-examples/)

[7 Brilliant Tips for Newbies to Get Comfortable on Linux - Gizbot News](https://www.gizbot.com/computer/features/linux-ubuntu-tips-commands-news-033204.html)

 

[Keyboard shortcuts in Windows (microsoft.com)](https://support.microsoft.com/en-us/windows/keyboard-shortcuts-in-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec)

[List of all Windows 10 keyboard shortcuts: The ultimate guide | Windows Central](https://www.windowscentral.com/best-windows-10-keyboard-shortcuts)

[20 Finding Help (apropos, HELP) (cglab.ca)](https://cglab.ca/~morin/teaching/1405/clcc/book/cli-crash-coursech20.html)

[Complete Guide to Your Windows System Run Commands (lifewire.com)](https://www.lifewire.com/windows-run-command-guide-3401937)

[Useful Run Commands Every Windows User Should Know - Make Tech Easier](https://www.maketecheasier.com/20-run-commands-windows/)