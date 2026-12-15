# 1 Privilege from the inside: who gets sudo and when

The first level told you that `sudo` grants power for a moment and logs the operation. This chapter goes inside the mechanism.  

`sudo` is not magic. It is a program carrying SUID, it reads a config file, it verifies your password, then it runs the command you asked for as another user. Every one of those steps has a place you can read and check.  

## The files that decide

| File | What is in it |
|---|---|
| `/etc/sudoers` | the main rules |
| `/etc/sudoers.d/` | extra rules, one file each |
| `/var/log/auth.log` | every use is logged |

`/etc/sudoers` is read only and cannot be written even by root without a deliberate step. That is on purpose, because one wrong line in it can lock you out of the machine.  

## The lab

### Step 1: see your own permissions

```
sudo -l
```

`-l` lists the rules that apply to you.  

Real output, in my environment:  

```
sudo: The "no new privileges" flag is set, which prevents sudo from running as root.
sudo: If sudo is running in a container, you may need to adjust the container configuration to disable the flag.
```

What this proves: `sudo` itself was refused. The reason is not that you are outside the group, it is that a flag is set on the process preventing privilege raising, called **no new privileges**.  

That is a protection one layer above sudo. Even when sudo wants to raise your privilege, the system refuses.  

What will differ on your machine: on an ordinary box you get a line telling you which commands you may run, and no line at all means you are not in the group.  

### Step 2: read the config file itself

```
ls -l /etc/sudoers
getent group sudo
```

Real output:  

```
-r--r----- 1 root root 1671 Aug  3  2022 /etc/sudoers
sudo:x:27:
```

What this proves: the file is readable by the owner and the group only, and the `sudo` group is empty here.  

Find a name in that group and that name can become root with one command. Every extra name in it is a decision, not a detail.  

### Step 3: understand the difference between sudoers.d and the main file

```
ls /etc/sudoers.d 2>&1 | head -3
```

What this proves: the rules are split into small files in that directory and the system reads all of them.  

The benefit is that each rule has a file with a clear name, so you can tell who added it, when, and remove it alone without touching the main file.  

If those files were written by someone you cannot vouch for, that is the first place to look after an incident.  

### Step 4: understand the logging

Every use of `sudo` is recorded in `/var/log/auth.log` on distributions that use it, and the line carries the user name, the command and the time.  

That log is what separates an incident solved from an incident lost, because it says who raised their privilege and when.  

Anyone with root can edit the log, which is why the real record is the one written on another machine.  

## Wrong ideas

`sudo` means you are root. It runs one command as another user, and the difference shows when there are rules allowing only specific commands.  

Being in the group means you are root. You are root if the rules in sudoers allow it, and membership alone is not enough on every distribution.  

## What will differ on your machine

The names and the rules. What stays is asking `sudo -l` first before any conversation about permissions.  

## Something that makes a difference

When someone tells you they are admin on a machine, ask for the output of `sudo -l`. It says exactly what is allowed, which is not the same as being admin.  
