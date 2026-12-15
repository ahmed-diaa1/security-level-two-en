# Security level two

Arabic version: [الأمن المستوى التاني](https://github.com/ahmed-diaa1/security-level-two)  

The second level after [security from zero](https://github.com/ahmed-diaa1/security-from-zero). That one gave you asset, threat, vulnerability and risk; this one goes inside authentication, permissions, file integrity and a repeating audit.  

## Who this is for

Someone who finished the first level or has the same background: they know what SUID, a hash, sudo and a process are, and they want the mechanism underneath the commands.  

## Chapters

- 1 [Privilege from the inside](01-sudo.md): read the sudo rules and know who gets the power and when
- 2 [Authentication from the inside](02-pam.md): read the PAM files, the order of the steps, and what nullok means
- 3 [File integrity](03-integrity.md): take hashes, keep them off the machine, compare later
- 4 [A repeating audit](04-cadence.md): an audit recorded in numbers you compare every month

## How to use it

Read the whole chapter before you run the lab. Every lab is written out in full: the command, what each part does, the output you should see, and what that output proves.  

## About the output

Every command output here is real output from a machine I ran the exercises on. Where something could not run, its failure output is in the chapter because the failure is itself a lesson: `sudo -l` refused by a flag set on the process, `sha256sum` refused on the password file, and tools that are not installed such as `auditctl`, `fail2ban-client`, `crontab` and `nmap`.  

## After this level

Finish the four chapters and you can read the authentication and permission mechanism, prove that a file changed without trusting its date, and run a repeating audit in numbers you compare.  
