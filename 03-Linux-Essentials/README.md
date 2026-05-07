# 03 — Linux Essentials / Linux အခြေခံ

---

## 📖 ဒီ Module မှာ ဘာတွေ သင်မလဲ / What You'll Learn

- Linux ဆိုတာ ဘာလဲ / What is Linux and why it matters
- Terminal အသုံးပြုခြင်း / Using the Terminal
- File system navigation
- Files ဖန်တီးခြင်း၊ ကြည့်ရှုခြင်း / Creating & viewing files
- Permissions (chmod)
- Package management basics

---

## 3.1 Linux ဆိုတာ ဘာလဲ / What Is Linux?

### 🇲🇲

Linux ဆိုတာ **free & open-source operating system** ဖြစ်ပါတယ်။ Server အများစု Linux ပဲ သုံးပါတယ်။ GitHub, Google, Facebook — အကုန် Linux ပေါ်မှာ ပြေးပါတယ်။

**Linux Distribution များ:**
| Distro | သုံးရတာ | ဘယ်သူ့အတွက် |
|--------|---------|--------------|
| Ubuntu | လွယ်ကူ | အစပြုသူများ ⭐ |
| Debian | တည်ငြိမ် | Server |
| Fedora | နောက်ဆုံး feature | Developer |
| Arch | DIY | Advanced user |

### 🇬🇧

Linux is a **free, open-source operating system** inspired by Unix. It runs on:
- 🌐 96%+ of the world's top web servers
- 📱 All Android phones
- 🖧 Most cloud infrastructure (AWS, GCP, Azure)

**Why learn it?** Most developer tools, servers, and DevOps pipelines run on Linux.

---

## 3.2 Terminal / Command Line

### 🇲🇲

Terminal ဆိုတာ text-based interface ဖြစ်ပါတယ်။ Mouse မသုံးဘဲ command ရိုက်ပြီး အလုပ်လုပ်ပါတယ်။

```
username@hostname:~$
```

- `username` = သင့် အကောင့် နာမည်
- `hostname` = ကွန်ပျူတာ နာမည်
- `~` = home directory
- `$` = normal user (`#` = root/admin)

### 🇬🇧

The **terminal** (or shell, or command line) is a text-based way to interact with your computer — no mouse needed.

```
user@server:~$ _
```

- `user` — your username
- `@server` — the machine's hostname
- `~` — your current directory (home)
- `$` — prompt (you're a normal user; `#` means root)

---

## 3.3 Navigation Commands

### 🇲🇲 / 🇬🇧

| Command | Myanmar | English |
|---------|---------|---------|
| `pwd` | အခု ဘယ်မှာ ရှိလဲ | Print current directory |
| `ls` | ဘာတွေ ရှိလဲ | List files & folders |
| `ls -la` | အသေးစိတ် ပြပါ | List all (incl. hidden) with details |
| `cd folder` | folder ထဲ ဝင်ပါ | Change directory |
| `cd ..` | အပေါ် တက်ပါ | Go up one level |
| `cd ~` | အိမ် ပြန်ပါ | Go to home directory |
| `cd -` | နောက်ဆုံး နေရာ ပြန်ပါ | Go to previous directory |

```bash
# ဥပမာ / Example session
pwd                                    # /home/user
ls                                     # Documents  Downloads  notes.txt
cd Documents                           # now in /home/user/Documents
ls -la                                 # detailed listing
cd ..                                  # back to /home/user
```

---

## 3.4 File Operations

### 🇲🇲 / 🇬🇧

| Command | Myanmar | English |
|---------|---------|---------|
| `cat file.txt` | file အတွင်း ပြပါ | Display file contents |
| `head -n 5 file.txt` | ပထမ ၅ ကြောင်း | Show first 5 lines |
| `tail -n 5 file.txt` | နောက်ဆုံး ၅ ကြောင်း | Show last 5 lines |
| `touch file.txt` | file အသစ် ဖန်တီးပါ | Create empty file |
| `mkdir mydir` | folder အသစ် ဖန်တီးပါ | Create directory |
| `cp src dest` | ကူးပါ | Copy file |
| `mv old new` | ရွှေ့ပြောင်း / နာမည်ပြောင်း | Move or rename |
| `rm file.txt` | ဖျက်ပါ | Delete file |
| `rm -r folder/` | folder လုံးလုံး ဖျက်ပါ | Delete directory recursively |

### ⚠️ သတိပြုရန် / Warning

```bash
# ❌ NEVER do this — deletes everything from root!
rm -rf /

# ✅ Always double-check before deleting
ls folder/          # check contents first
rm -i file.txt      # -i = ask for confirmation
```

---

## 3.5 Permissions (chmod)

### 🇲🇲

Linux မှာ file တိုင်းမှာ **permission** ရှိပါတယ် — ဘယ်သူ ဖတ်/ရေး/run လုပ်လို့ ရလဲ။

```
-rwxr-xr--
││││││││││
│││││││││╰── Others: read
││││││││╰─── Others: (no write)
│││││││╰──── Others: (no execute)
││││││╰───── Group: read
│││││╰────── Group: (no write)
││││╰─────── Group: execute
│││╰──────── Owner: read
││╰───────── Owner: write
│╰────────── Owner: execute
╰─────────── File type (- = file, d = directory)
```

| Octal | Permission | Meaning |
|-------|-----------|---------|
| `7` | `rwx` | Read + Write + Execute |
| `6` | `rw-` | Read + Write |
| `5` | `r-x` | Read + Execute |
| `4` | `r--` | Read only |
| `0` | `---` | No permission |

```bash
chmod 755 script.sh    # owner: rwx, group: r-x, others: r-x
chmod 644 notes.txt    # owner: rw-, group: r--, others: r--
chmod +x script.sh     # add execute for everyone
```

### 🇬🇧

Every file has permissions for three categories: **Owner**, **Group**, **Others** — each can **Read (r)**, **Write (w)**, or **Execute (x)**.

---

## 3.6 Package Management (apt)

### 🇲🇲

Ubuntu/Debian မှာ software install ဖို့ `apt` သုံးပါတယ်။

```bash
sudo apt update                    # စာရင်း အသစ်ယူပါ / refresh package list
sudo apt upgrade                   # အားလုံး update လုပ်ပါ / upgrade all
sudo apt install vim               # install ပါ / install a package
sudo apt remove vim                # uninstall ပါ / remove a package
```

`sudo` = "Super User DO" — admin permission ယာယီ ယူပါတယ်။

### 🇬🇧

`apt` is the package manager for Debian/Ubuntu Linux:

```bash
sudo apt update         # refresh available packages
sudo apt upgrade        # upgrade installed packages
sudo apt install vim    # install a new package
sudo apt remove vim     # uninstall a package
```

`sudo` = run the command with administrator (root) privileges.

---

## 3.7 Wildcards & Pipes

### 🇲🇲 / 🇬🇧

**Wildcards** — pattern matching:
```bash
ls *.txt              # all .txt files
ls image?.png         # image1.png, imageA.png (single char)
rm *.log              # delete all .log files
```

**Pipes** — command ကို command ချိတ်ဆက်:
```bash
ls -la | grep ".md"           # list files, filter for .md
cat server.log | grep "ERROR" # find errors in log
history | tail -20            # last 20 commands you ran
```

`|` (pipe) = ရှေ့ command ရဲ့ output ကို နောက် command ရဲ့ input အဖြစ် ပို့ပေးပါတယ်။

---

## 🏋️ လေ့ကျင့်ခန်း / Practice Exercises

### Exercise 1: Navigation

Starting from your home directory (`~`), write the commands to:
1. Create a folder called `practice`
2. Go into `practice`
3. Create a file called `hello.txt` with content "Hello Linux"
4. Show the content of `hello.txt`
5. Go back to home

<details>
<summary>✅ Answer / အဖြေ</summary>

```bash
mkdir practice
cd practice
echo "Hello Linux" > hello.txt
cat hello.txt
cd ~
```

</details>

### Exercise 2: Permissions

What do these permission numbers mean?

| Number | Binary | rwx |
|--------|--------|-----|
| 755 | ___ | ___ |
| 644 | ___ | ___ |
| 700 | ___ | ___ |

<details>
<summary>✅ Answer / အဖြေ</summary>

| Number | Binary | rwx |
|--------|--------|-----|
| 755 | 111 101 101 | rwx r-x r-x |
| 644 | 110 100 100 | rw- r-- r-- |
| 700 | 111 000 000 | rwx --- --- |

</details>

### Exercise 3: Pipe Challenge

Given a file `students.txt` with one name per line:
```bash
# Write a command to count how many lines contain "Myanmar"
___
```

<details>
<summary>✅ Answer / အဖြေ</summary>

```bash
cat students.txt | grep "Myanmar" | wc -l
# or more simply:
grep -c "Myanmar" students.txt
```

</details>

---

## 📝 အနှစ်ချုပ် / Summary

| Concept | Key Commands |
|---------|-------------|
| Navigation | `pwd`, `ls`, `cd` |
| Files | `cat`, `touch`, `mkdir`, `cp`, `mv`, `rm` |
| Permissions | `chmod`, `chown` |
| Packages | `sudo apt update/install/remove` |
| Power tools | Wildcards (`*`, `?`), Pipes (`\|`) |

---

← [02 — How the Internet Works](../02-How-Internet-Works/README.md) | **Next → [04 — Programming Logic](../04-Programming-Logic/README.md)**
