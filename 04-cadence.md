# 4 A repeating audit: making this a habit

An audit once is information. A repeating audit is what protects you.  

The difference is not the tools, it is that you record the result every time and compare.  

## The order

Permissions, files open to the world, files with extra privilege, services, updates, logs, and finally the missing tools.  

## The lab

### Step 1: permissions

```
whoami
id
sudo -l
```

Real output:  

```
sandbox
uid=1000(sandbox) gid=1000(sandbox) groups=1000(sandbox)
```

What this proves: an ordinary user with one group, and anything above that needs a deliberate step.  

### Step 2: files anyone can write to

```
find / -xdev -type d -perm -0002 2>/dev/null | head -4
```

`-xdev` stops the search crossing into other filesystems.  

Real output:  

```
/tmp
/var/tmp
/var/crash
/run
```

What this proves: those directories are writable by everyone, which is normal for `/tmp` and `/run` because they are designed that way.  

The question after that is whether any file inside them is executed or read as config. If one is, you have a door.  

### Step 3: files with extra privilege

```
find / -xdev -perm -4000 -type f 2>/dev/null | wc -l
```

Real output:  

```
17
```

What this proves: 17 files run with more privilege than yours, and that number is what you compare next time.  

If it becomes 18 without you installing anything, that is the first question.  

### Step 4: services listening

```
ss -tulpn
```

Real output:  

```
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
tcp   LISTEN 0      4096               *:8080            *:*    users:(("agent-exec-serv",pid=812,fd=3))
```

What this proves: one service on every address, and the question is not whether it is dangerous, it is whether you need it from outside.  

### Step 5: the missing tools

```
for t in auditctl fail2ban-client crontab nmap; do printf '%s: ' "$t"; command -v $t >/dev/null && echo yes || echo missing; done
```

Real output:  

```
auditctl: missing
fail2ban-client: missing
crontab: missing
nmap: missing
```

What this proves: this machine is not set up for detection. There is no auditing system and nothing that blocks after repeated failures.  

What matters is that you know that and say it, not that you assume the machine is protected because Linux is on it.  

### Step 6: write the record

```
date > /tmp/audit-$(date +%F).txt
```

Then record the numbers you saw.  

What this proves: an audit that was not recorded does not exist, and with no number from last month you cannot tell whether today's 17 was 15 before.  

## Wrong ideas

An audit is a tool you download. An audit is an order of questions, and the tool only carries out one question.  

A new machine needs no audit. A new machine needs it most, because you do not know what came with it.  

## What will differ on your machine

The numbers and the lists. What stays is writing them down every time.  

## Something that makes a difference

What separates people here is not the number of tools they own, it is knowing their number today and comparing it with last month. The difference is what tells you something changed.  
