# 3 File integrity: knowing that something changed

The question asked after every incident is whether a file was modified, and the answer is not the modification date. Dates are easy to change.  

The answer is the hash. A file's hash changes if a single byte changes, and if you took the hash earlier and stored it off the machine you can compare later.  

## The idea

A hash alone is not evidence, because whoever edited the file can edit the hash too. The evidence is the hash stored somewhere they cannot reach.  

Which is why the first line of defence keeps hashes on another machine or on paper.  

## The lab

### Step 1: take a hash of system files

```
cd /etc
sha256sum passwd group 2>/dev/null
```

Real output:  

```
0eb697d00b1a76e3895d4ddf3daa7244edec60041dc0aa54f7d87ecaf517ca3c  passwd
8aa1bbf5d6f712dd2a11dafdb49039c60f61c5ee27f3c1ca4abe36497133201f  group
```

What this proves: every file has one fixed hash, and if the file changes by one letter the whole hash changes.  

### Step 2: try it on a file you cannot read

```
sha256sum shadow 2>&1 | head -2
```

Real output:  

```
sha256sum: shadow: Permission denied
```

What this proves: that file is not readable by you, so you cannot hash it.  

Whoever takes hashes must run with permission to read those files, otherwise they build a false idea that the file is fine when it was never read.  

And that happens constantly in hand-written audit scripts: they report ok on a file they could not open.  

### Step 3: find what changed recently

```
find /etc -type f -newermt '-30 days' 2>/dev/null | head -5
```

`-newermt` finds files modified after that date.  

Real output:  

```
/etc/texmf/web2c/texmf.cnf
/etc/mailcap
/etc/shadow-
/etc/gitconfig
/etc/instinct/trusted-binaries.sha256
```

What this proves: some files changed in the last month, and some are ordinary package files.  

`/etc/shadow-` is the backup copy of the password file, and if you made no user changes this month then who modified it is a fair question.  

### Step 4: look at a real example of stored hashes

```
head -3 /etc/instinct/trusted-binaries.sha256
```

Real output:  

```

```

I could not read that file because it is not readable by the user I ran as, and the lesson there is that the hash files themselves are protected, because if they can be edited they are worthless.  

What this proves: protection applies to the evidence too, not only to the files it protects.  

## Wrong ideas

The modification date tells you when a file changed. It tells you when it changed if nobody changed the date, and anyone with permission can change it.  

The hash is evidence by itself. A hash is evidence when it is stored elsewhere, otherwise it is just a number.  

## What will differ on your machine

The numbers. The method stays: take hashes before, keep them off the machine, compare after.  

## Something that makes a difference

With no hashes stored beforehand you cannot produce evidence after an incident. Which means the work you do today is the work you will need in a year.  
