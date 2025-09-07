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
1. [Enable GUFW Firewall](https://www.google.com/url?q=https%3A%2F%2Fitsfoss.com%2Fset-up-firewall-gufw%2F&sa=D&sntz=1&usg=AOvVaw2gYUNmapch2QcvfGSnJHZ_)
2. [Enable ClamAV](https://www.google.com/url?q=https%3A%2F%2Fkifarunix.com%2Fhow-to-install-and-use-clamav-antivirus-on-ubuntu-18-04%2F&sa=D&sntz=1&usg=AOvVaw26OQrpHWZEcUc8kAkv9N4Q)
3. [Install auditd](https://www.google.com/url?q=https%3A%2F%2Flinoxide.com%2Fhow-tos%2Fauditd-tool-security-auditing%2F&sa=D&sntz=1&usg=AOvVaw0tSUE0NYF7CIlS6K6rPrQE) and create [audit rules](https://www.google.com/url?q=https%3A%2F%2Fsecurity.stackexchange.com%2Fquestions%2F4629%2Fsimple-example-auditd-configuration&sa=D&sntz=1&usg=AOvVaw1q0CUOOf7_3_KLZ6ymfbI8)
4.[Enable Apparmor](https://www.google.com/url?q=https%3A%2F%2Fwww.techrepublic.com%2Farticle%2Fhow-to-set-the-apparmor-mode-for-a-service-in-ubuntu-server%2F&sa=D&sntz=1&usg=AOvVaw2xBk5PjiledaUF6KgHhFo_)
5. Update   terminal: **sudo apt-get update**
6. Answer Foresic questions
7. Reboot
8. [Follow Best Practices Guide](https://www.google.com/url?q=https%3A%2F%2Fwww.cyberciti.biz%2Ftips%2Flinux-security.html&sa=D&sntz=1&usg=AOvVaw2aMXXA1C3iZLEcVelTmh1q)
[40 Linux Server Hardening Security Tips [2022 edition]](https://www.cyberciti.biz/tips/linux-security.html)
9. Run a system audit tool, [Lynis](https://www.google.com/url?q=https%3A%2F%2Fkifarunix.com%2Fhow-to-perform-system-security-auditing-with-lynis-on-ubuntu-18-04%2F&sa=D&sntz=1&usg=AOvVaw2zjfl4iDcKUzlEc_blGiSQ)
10. Correct problems found in audit tool

## TIPS

[14 Essential Keyboard Shortcuts for Ubuntu (Plus Cheat Sheet!) - OMG! Ubuntu! (omgubuntu.co.uk)](https://www.omgubuntu.co.uk/2019/09/useful-ubuntu-keyboard-shortcuts)

[Useful keyboard shortcuts (ubuntu.com)](https://help.ubuntu.com/stable/ubuntu-help/shell-keyboard-shortcuts.html.en)

[apropos command in Linux with Examples - GeeksforGeeks](https://www.geeksforgeeks.org/apropos-command-in-linux-with-examples/)

[7 Brilliant Tips for Newbies to Get Comfortable on Linux - Gizbot News](https://www.gizbot.com/computer/features/linux-ubuntu-tips-commands-news-033204.html)

 

[Keyboard shortcuts in Windows (microsoft.com)](https://support.microsoft.com/en-us/windows/keyboard-shortcuts-in-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec)

[List of all Windows 10 keyboard shortcuts: The ultimate guide | Windows Central](https://www.windowscentral.com/best-windows-10-keyboard-shortcuts)

[20 Finding Help (apropos, HELP) (cglab.ca)](https://cglab.ca/~morin/teaching/1405/clcc/book/cli-crash-coursech20.html)

[Complete Guide to Your Windows System Run Commands (lifewire.com)](https://www.lifewire.com/windows-run-command-guide-3401937)

[Useful Run Commands Every Windows User Should Know - Make Tech Easier](https://www.maketecheasier.com/20-run-commands-windows/)