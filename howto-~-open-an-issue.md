_Please_, do not open an issue with a message:
> it does not work

be more prolific

## Check you use latest `mimikatz` version
`mimikatz` official URL is: http://blog.gentilkiwi.com/mimikatz, it links to: https://github.com/gentilkiwi/mimikatz/releases/latest which is a virtual link to the latest release I published.

You can also test _n-1_ (or _n-x_) version from: https://github.com/gentilkiwi/mimikatz/releases.

I'm not responsible for other versions like in `meterpreter` (`mimikatz` or `kiwi` module) or in `PowerShell` (`Invoke-Mimikatz.ps1` script). But I like them :), so don't hesitate to mention me (@gentilkiwi) in the issue, if I can do something, I will!

## Check you don't have a paranoid "security" product
Sometimes, Anti-virus or HIPS catch some behavior (yeah, it can happen!). Don't hesitate to disable them, or test `mimikatz` in another clean machine (ideally on a virtual machine, up to date).
> Don't ask me why there is no file in the ZIP, or when you've decompressed it.

## Give me informations!
1. What Windows version it is?
   * `Windows 2003` is not a good answer... `Windows 2003 Enterprise R2 SP2 x64 (5.2.3790)` is.
   * `Windows 10` is not a good answer... `Windows 10 Enterprise version 1511 x64 (10.0.10586)` is.
2. Is this Windows up to date?
   * more or less of course, but if the issue occurred after an update, it's important!
3. What exact version of `mimikatz` are you running ?
   * it's in the header when you start it... `mimikatz 2.1 (x64) built on Jun  8 2016 23:11:47`
   * maybe you'll see yourself that it's better to run `mimikatz` x64 with Windows x64
4. Do you run it as with administrator privilege, or `SYSTEM`?
   * really? You know about UAC?
5. How can I reproduce the issue?
6. All information you think important for my understanding of the problem
   * for ``lsadump::dcsync``, forest architecture, domain functionnal level/domain controller version, ...
   * for Kerberos stuff and (over)pass-the-*, how do you access ressources ? separate session, previous tickets, ...
   * ...
7. For compilation issue, what is the Visual Studio version?
   * Do not forget that `mimidrv` can only be built with Windows Driver Kit *7.1* (WinDDK)
   * `mimilove` is for Windows 2000 only, and must be built with Visual Studio 2008 or WinDDK
7. Surprise me!

## Paste the full log file
`mimikatz` can log all input/output to a log file, just type `log` at the prompt.
```
mimikatz # log
Using 'mimikatz.log' for logfile : OK
```
You'll have a nice `mimikatz.log` file in the current directory :) Paste its content in the issue between a code block
<pre>
```
your log
```
</pre>
> Yes, I like pretty issue

## Use cool memes
This will increase your chances that I spend time on it.

![](http://www.mememaker.net/static/images/memes/3610602.jpg)

At least it will make me smile.

## Give me files!
It can contain very sensitive data: if it's not from a test machine and you really want to send it to me: encrypt and use mail.

1. For `sekurlsa` stuff, a minidump of the `lsass.exe` process
   * you can get it with Task manager and/or `procdump` (`procdump -accepteula -ma lsass.exe lsass.dmp`)
2. [_Trap for Microsoft_] a minidump of the `lsaiso.exe` process
3. For `dpapi` or `crypto` stuff, files from: https://onedrive.live.com/redir?resid=A352EBC5934F0254%213104
4. For Kerberos stuff, tickets files (usually `*.kirbi` or `*.ccache`)

I'm not a soothsayer, keep in mind that Without some of these elements, I can not help you.

## Be logic
1. `mimikatz` will not extract private key from a smartcard/hsm/token.
2. `mimikatz` will not get passwords from memory when they are not in memory (default from 8.1 - [#40](../issues/40#issuecomment-220830921))

## Be cool
I'm only a kiwi, I code for my pleasure and when I've time. If you want a SLA it will cost you a lots of fruits.