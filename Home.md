[CHS-CyberPatriots](https://sites.google.com/view/chs-cyberpatriots/home?authuser=0)	
[Home](https://sites.google.com/view/chs-cyberpatriots/home?authuser=0)[CHS CyberPatriot Team Pages](https://sites.google.com/view/chs-cyberpatriots/chs-cyberpatriot-team-pages?authuser=0)[Windows](https://sites.google.com/view/chs-cyberpatriots/windows?authuser=0)[Linux](https://sites.google.com/view/chs-cyberpatriots/linux?authuser=0)[Security Tools](https://sites.google.com/view/chs-cyberpatriots/security-tools?authuser=0)[How To's](https://sites.google.com/view/chs-cyberpatriots/how-tos?authuser=0)	
CyberPatriot Battle Plan
Windows 10 /Windows Server Battle Plan
[Create restore point](https://www.google.com/url?q=https%3A%2F%2Fwinaero.com%2Fblog%2Fhow-to-create-a-restore-point-in-windows-10%2F&sa=D&sntz=1&usg=AOvVaw3aqOKQHjtvGLdPYp6jd7HL)

[Enable Firewall / Defender](https://www.google.com/url?q=https%3A%2F%2Fsupport.microsoft.com%2Fen-us%2Fhelp%2F4028544%2Fwindows-10-turn-windows-defender-firewall-on-or-off&sa=D&sntz=1&usg=AOvVaw36xOrMacFzhb3hPwRgSlhm)

[Configure Defender AV for weekly scheduled scans](https://www.google.com/url?q=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fwindows%2Fsecurity%2Fthreat-protection%2Fwindows-defender-antivirus%2Fscheduled-catch-up-scans-windows-defender-antivirus&sa=D&sntz=1&usg=AOvVaw3sPY_sDB4WAOWsGrvvdAHk)

[Configure AppLocker](https://www.google.com/url?q=https%3A%2F%2Fwww.hackingarticles.in%2Fwindows-applocker-policy-a-beginners-guide%2F&sa=D&sntz=1&usg=AOvVaw3VdE4dU11UNSrFrpNTZQ6U)

Run Windows update

Open a admin powershell session

type Install-Module PSWindowsUpdate

This will install the Windows Update module for Windows Powershell.

type Get-WindowsUpdate

This will connect to the Windows Update servers and download the updates if found.

type Install-WindowsUpdate

close powershell

Create an audit policy [WINDOWS ADVANCED LOGGING CHEAT SHEET ](https://www.google.com/url?q=https%3A%2F%2Fstatic1.squarespace.com%2Fstatic%2F552092d5e4b0661088167e5c%2Ft%2F5c58669615fcc0dce4024cc1%2F1549297303121%2FWindows%2BAdvanced%2BLogging%2BCheat%2BSheet_ver_Feb_2019_v1.2.pdf&sa=D&sntz=1&usg=AOvVaw3mT2vtTnc_tLZyRurhsj4F)

Answer Forensic questions

Reboot

Run a system audit tool, [MS Compliance Toolkit ](https://www.google.com/url?q=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fwindows%2Fsecurity%2Fthreat-protection%2Fsecurity-compliance-toolkit-10&sa=D&sntz=1&usg=AOvVaw2qAyAfdMi8xkbAYVvC_2W4) [MS SCT HowTo ](https://www.google.com/url?q=https%3A%2F%2Fmedium.com%2F%40markmotig%2Fsome-windows-hardening-with-free-tools-65bdddfcb3cd&sa=D&sntz=1&usg=AOvVaw0tJ55mnbB0PO4B_89HVKRh)

Correct problems found in audit tool



Ubuntu Linux CyberPatriot Battle Plan
[Enable GUFW Firewall](https://www.google.com/url?q=https%3A%2F%2Fitsfoss.com%2Fset-up-firewall-gufw%2F&sa=D&sntz=1&usg=AOvVaw2gYUNmapch2QcvfGSnJHZ_)

[Enable ClamAV](https://www.google.com/url?q=https%3A%2F%2Fkifarunix.com%2Fhow-to-install-and-use-clamav-antivirus-on-ubuntu-18-04%2F&sa=D&sntz=1&usg=AOvVaw26OQrpHWZEcUc8kAkv9N4Q)

[Install auditd](https://www.google.com/url?q=https%3A%2F%2Flinoxide.com%2Fhow-tos%2Fauditd-tool-security-auditing%2F&sa=D&sntz=1&usg=AOvVaw0tSUE0NYF7CIlS6K6rPrQE) and create [audit rules](https://www.google.com/url?q=https%3A%2F%2Fsecurity.stackexchange.com%2Fquestions%2F4629%2Fsimple-example-auditd-configuration&sa=D&sntz=1&usg=AOvVaw1q0CUOOf7_3_KLZ6ymfbI8)

[Enable Apparmor](https://www.google.com/url?q=https%3A%2F%2Fwww.techrepublic.com%2Farticle%2Fhow-to-set-the-apparmor-mode-for-a-service-in-ubuntu-server%2F&sa=D&sntz=1&usg=AOvVaw2xBk5PjiledaUF6KgHhFo_)

Update   terminal: sudo apt-get update

Answer Foresic questions

Reboot

[Follow Best Practices Guide](https://www.google.com/url?q=https%3A%2F%2Fwww.cyberciti.biz%2Ftips%2Flinux-security.html&sa=D&sntz=1&usg=AOvVaw2aMXXA1C3iZLEcVelTmh1q)

Run a system audit tool, [Lynis](https://www.google.com/url?q=https%3A%2F%2Fkifarunix.com%2Fhow-to-perform-system-security-auditing-with-lynis-on-ubuntu-18-04%2F&sa=D&sntz=1&usg=AOvVaw2zjfl4iDcKUzlEc_blGiSQ)

Correct problems found in audit tool