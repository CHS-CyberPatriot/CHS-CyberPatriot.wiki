# CyberPatriot Battle Plan

## Windows 10 /Windows Server Battle Plan

1. [Create restore point](https://www.google.com/url?q=https%3A%2F%2Fwinaero.com%2Fblog%2Fhow-to-create-a-restore-point-in-windows-10%2F&sa=D&sntz=1&usg=AOvVaw3aqOKQHjtvGLdPYp6jd7HL)
2. [Enable Firewall / Defender](https://www.google.com/url?q=https%3A%2F%2Fsupport.microsoft.com%2Fen-us%2Fhelp%2F4028544%2Fwindows-10-turn-windows-defender-firewall-on-or-off&sa=D&sntz=1&usg=AOvVaw36xOrMacFzhb3hPwRgSlhm)
3. [Configure Defender AV for weekly scheduled scans](https://www.google.com/url?q=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fwindows%2Fsecurity%2Fthreat-protection%2Fwindows-defender-antivirus%2Fscheduled-catch-up-scans-windows-defender-antivirus&sa=D&sntz=1&usg=AOvVaw3sPY_sDB4WAOWsGrvvdAHk)
4. [Configure AppLocker](https://www.google.com/url?q=https%3A%2F%2Fwww.hackingarticles.in%2Fwindows-applocker-policy-a-beginners-guide%2F&sa=D&sntz=1&usg=AOvVaw3VdE4dU11UNSrFrpNTZQ6U)
5. Run Windows update
Open a admin powershell session
type **Install-Module PSWindowsUpdate**
This will install the Windows Update module for Windows Powershell.
type **Get-WindowsUpdate**
This will connect to the Windows Update servers and download the updates if found.
type **Install-WindowsUpdate**
close powershell
6. Create an audit policy [WINDOWS ADVANCED LOGGING CHEAT SHEET ](https://www.google.com/url?q=https%3A%2F%2Fstatic1.squarespace.com%2Fstatic%2F552092d5e4b0661088167e5c%2Ft%2F5c58669615fcc0dce4024cc1%2F1549297303121%2FWindows%2BAdvanced%2BLogging%2BCheat%2BSheet_ver_Feb_2019_v1.2.pdf&sa=D&sntz=1&usg=AOvVaw3mT2vtTnc_tLZyRurhsj4F)
[42 Windows Server Security Events You Should Monitor](https://www.xplg.com/windows-server-security-events-list/)
7. Answer Forensic questions
8. Reboot
[Accounts: Limit local account use of blank passwords to console logon only](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/accounts-limit-local-account-use-of-blank-passwords-to-console-logon-only)

9. Run a system audit tool, [MS Compliance Toolkit ](https://www.google.com/url?q=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fwindows%2Fsecurity%2Fthreat-protection%2Fsecurity-compliance-toolkit-10&sa=D&sntz=1&usg=AOvVaw2qAyAfdMi8xkbAYVvC_2W4) [MS SCT HowTo ](https://www.google.com/url?q=https%3A%2F%2Fmedium.com%2F%40markmotig%2Fsome-windows-hardening-with-free-tools-65bdddfcb3cd&sa=D&sntz=1&usg=AOvVaw0tJ55mnbB0PO4B_89HVKRh)
10. Correct problems found in audit tool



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