# 01 — Computing Basics / ကွန်ပျူတာ အခြေခံ

---

## 📖 ဒီ Module မှာ ဘာတွေ သင်မလဲ / What You'll Learn

- ကွန်ပျူတာဆိုတာ ဘာလဲ / What is a computer?
- Hardware vs Software
- Operating System ဆိုတာ ဘာလဲ / What is an OS?
- File နှင့် Folder / Files and Folders
- Binary, Bits, Bytes

---

## 1.1 ကွန်ပျူတာဆိုတာ ဘာလဲ / What Is a Computer?

### 🇲🇲 မြန်မာ

ကွန်ပျူတာဆိုတာ **ဒေတာ (data)** တွေကို **လက်ခံ → လုပ်ဆောင် → ရလဒ်ထုတ်ပေး** တဲ့ စက်ပစ္စည်း ဖြစ်ပါတယ်။

Input → Process → Output ဆိုတဲ့ အခြေခံ loop ကို မှတ်ထားပါ။

### 🇬🇧 English

A computer is a machine that **accepts input, processes it, and produces output**. Remember the fundamental loop:

```
Input → Process → Output
```

**ឧာရာဏ / Example:**
- Keyboard (input) → CPU processes → Monitor shows text (output)

---

## 1.2 Hardware vs Software

### 🇲🇲

| Hardware (ဟာ့ဒ်ဝဲ) | Software (ဆော့ဖ်ဝဲ) |
|---|---|
| လက်နဲ့ ကိုင်တွယ်လို့ ရတဲ့ အရာ | လက်နဲ့ ကိုင်လို့ မရတဲ့ instruction တွေ |
| CPU, RAM, Keyboard, Monitor | Browser, OS, Apps |

### 🇬🇧

| Hardware | Software |
|---|---|
| Physical parts you can touch | Instructions & programs that run on hardware |
| CPU, RAM, Keyboard, Monitor | Browser, Operating System, Apps |

### 🔑 Jargon Buster / အသုံးအနှုန်း ရှင်းလင်းချက်

| Term | Myanmar | English |
|------|---------|---------|
| CPU | ပရိုဆက်ဆာ (ဦးနှောက်) | Central Processing Unit — the "brain" |
| RAM | ယာယီ မှတ်ဉာဏ် | Temporary memory, lost on shutdown |
| Storage (SSD/HDD) | အမြဲတမ်း သိမ်းဆည်းမှု | Permanent data storage |

---

## 1.3 Operating System (OS)

### 🇲🇲

OS ဆိုတာ hardware နဲ့ software ကြားက "လယ်ကြားလူ" ဖြစ်ပါတယ်။ OS မရှိရင် app တွေ hardware ကို သုံးလို့ မရပါ။

လူသိများတဲ့ OS များ:
- **Windows** — Microsoft
- **macOS** — Apple
- **Linux** — Free & Open Source (Ubuntu, Fedora, Debian)

### 🇬🇧

The OS is the **middleman** between hardware and software. Without it, apps can't talk to the CPU, memory, or disk.

Common operating systems:
- **Windows** — Microsoft, most desktops
- **macOS** — Apple, Mac computers
- **Linux** — Free & Open Source (Ubuntu, Fedora, Debian)

---

## 1.4 Files နှင့် Folders / Files and Folders

### 🇲🇲

```
📁 Documents/
├── 📄 resume.pdf
├── 📄 notes.txt
└── 📁 Photos/
    ├── 🖼️ cat.jpg
    └── 🖼️ sunset.png
```

- **File** = ဒေတာ သို့မဟုတ် program တစ်ခု (ဥပမာ: `notes.txt`)
- **Folder** = file တွေကို စုစည်းထားတဲ့ နေရာ
- **Extension** = file အမျိုးအစား ပြတာ (`.txt`, `.pdf`, `.jpg`)

### 🇬🇧

```
📁 Documents/
├── 📄 resume.pdf      ← a document file
├── 📄 notes.txt       ← a plain text file
└── 📁 Photos/         ← a folder containing images
    ├── 🖼️ cat.jpg
    └── 🖼️ sunset.png
```

- **File** = a named unit of data or code (`notes.txt`)
- **Folder (directory)** = a container for files
- **Extension** = the part after the dot that tells the OS what type of file it is

---

## 1.5 Binary, Bits နှင့် Bytes

### 🇲🇲

ကွန်ပျူတာက **0** နှင့် **1** ပဲ နားလည်ပါတယ်။ ဒါကို **binary** လို့ ခေါ်ပါတယ်။

| တိုင်းတာမှု | ပမာဏ |
|---|---|
| 1 bit | 0 or 1 |
| 1 byte | 8 bits |
| 1 KB | 1,024 bytes |
| 1 MB | 1,024 KB |
| 1 GB | 1,024 MB |

### 🇬🇧

Computers only understand **0** and **1** — this is called **binary**.

| Unit | Size |
|------|------|
| 1 bit | A single 0 or 1 |
| 1 byte | 8 bits (e.g., `01001000`) |
| 1 KB | 1,024 bytes |
| 1 MB | 1,024 KB |
| 1 GB | 1,024 MB |

---

## 🏋️ လေ့ကျင့်ခန်း / Practice Exercises

### Exercise 1: Hardware or Software?
Classify each item:

| Item | H/W or S/W? |
|------|-------------|
| Mouse | ___ |
| Zoom app | ___ |
| SSD | ___ |
| Firefox browser | ___ |
| Webcam | ___ |

<details>
<summary>✅ Answer / အဖြေ</summary>

| Item | Answer |
|------|--------|
| Mouse | Hardware |
| Zoom app | Software |
| SSD | Hardware |
| Firefox browser | Software |
| Webcam | Hardware |

</details>

### Exercise 2: Convert It!
1. How many bits in 1 byte? → ___
2. How many bytes in 1 KB? → ___
3. A photo is 3 MB. How many KB is that? → ___

<details>
<summary>✅ Answer / အဖြေ</summary>

1. 8 bits
2. 1,024 bytes
3. 3,072 KB (3 × 1,024)

</details>

### Exercise 3: Folder Tree
Draw a folder tree for your phone's storage. List at least 3 folders and 2 files inside them.

---

## 📝 အနှစ်ချုပ် / Summary

| Concept | Myanmar | English |
|---------|---------|---------|
| Computer | ဒေတာ လက်ခံ → လုပ်ဆောင် → ရလဒ်ထုတ် | Input → Process → Output machine |
| Hardware | လက်နဲ့ ကိုင်တွယ်ရတဲ့ အရာ | Physical components |
| Software | instruction တွေ / program တွေ | Programs & instructions |
| OS | hardware-software ကြားလူ | Manages hardware for apps |
| Binary | 0 နှင့် 1 သာ | Only language computers speak |

---

**Next Module → [02 — How the Internet Works](../02-How-Internet-Works/README.md)**
