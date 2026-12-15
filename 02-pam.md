# 2 Authentication from the inside: the file that decides who gets in

When you type your password on Linux, it is not one program checking it. There is a system called **PAM** running that sequence.  

PAM is not a program you run. It is a set of config files that tell the system which steps run, in which order, when someone tries to log in.  

Those files are in `/etc/pam.d`, one file per service: the normal login, `su`, `sudo` and `sshd` each have their own.  

## The order of the steps

Every line has three parts: the type, such as `auth`, `account` or `password`; the control, such as `required`, `requisite` or `sufficient`; and the name of the module that does the work.  

The control decides the fate of the attempt. `required` means it must succeed. `requisite` means it must succeed and a failure stops the attempt at once. `sufficient` means success ends the attempt successfully without carrying on.  

## The lab

### Step 1: look at the files that decide

```
ls /etc/pam.d | head -6
```

Real output:  

```
chfn
chpasswd
chsh
common-account
common-auth
common-password
```

What this proves: every service has a file, and the ones named `common-` are shared between several services so the same text is not repeated.  

### Step 2: read the login sequence

```
grep -v '^#' /etc/pam.d/common-auth | head -4
```

`-v '^#'` drops the comment lines.  

Real output:  

```
auth	[success=1 default=ignore]	pam_unix.so nullok
auth	requisite			pam_deny.so
auth	required			pam_permit.so
```

Read the lines in order.  

The first calls `pam_unix.so`, the module that compares your password against the hash in `/etc/shadow`. The brackets say that on success it skips one line. The second line is `pam_deny.so`, which means refuse. So if the first fails, control falls to the second and the attempt is refused.  

What this proves: the order is the logic, and that config file is a program written as lines.  

### Step 3: understand the word nullok

The word `nullok` on the first line means an empty password is allowed.  

That is dangerous, because it means an account with an empty password can log in without typing anything.  

Find it on a server and the first thing you do is confirm no account has an empty password, then remove the option.  

What this proves: one line in a config file can open a whole door, and knowing it matters more than any scanning tool.  

### Step 4: understand that PAM controls more than login

The same system decides other things: how many login attempts are allowed, whether a password has expired, whether an account is locked.  

`common-account` checks whether the account is allowed to log in right now, and `common-password` controls password strength and change history.  

What this proves: authentication is not one question. It is three: who you are, whether your account is allowed, and whether your password is acceptable.  

## Wrong ideas

PAM is advanced and you do not need it. Every login problem on Linux passes through here, and whoever does not know these files walks in circles.  

Editing PAM is safe once you are sure. One wrong line locks the whole machine out, and the edit belongs on a copy tested from a second open session.  

## What will differ on your machine

The content of the files. The order and the three types stay.  

## Something that makes a difference

Before you edit any PAM file, open a second session and leave it open. If the edit locks login, you still have a session to fix it from, and that advice saves you a reinstall.  
