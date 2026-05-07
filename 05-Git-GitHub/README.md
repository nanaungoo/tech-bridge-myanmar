# 05 — Git & GitHub / Git နှင့် GitHub

---

## 📖 ဒီ Module မှာ ဘာတွေ သင်မလဲ / What You'll Learn

- Version Control ဆိုတာ ဘာလဲ / What is version control?
- Git vs GitHub
- Git install & config
- Core workflow: init → add → commit → push
- Branching & Merging
- Pull Requests (PRs)
- .gitignore
- README.md writing

---

## 5.1 Version Control ဆိုတာ ဘာလဲ / What Is Version Control?

### 🇲🇲

Version Control System (VCS) ဆိုတာ **file တွေရဲ့ ပြောင်းလဲမှု မှတ်တမ်း** ထားတဲ့ စနစ် ဖြစ်ပါတယ်။

စိတ်ကူးကြည့်ပါ:
```
📄 essay_v1.docx
📄 essay_v2_final.docx
📄 essay_v2_final_REAL.docx
📄 essay_v2_final_REAL_2.docx    ← 😩 ဒါက ဘယ်ဟာလဲ?
```

Git က ဒီပြဿနာကို ဖြေရှင်းပေးပါတယ် — **file တစ်ခုထဲ** ထားပြီး **history အပြည့်အစုံ** ရှိပါတယ်။

### 🇬🇧

A **Version Control System (VCS)** tracks changes to files over time, letting you:
- ✅ See what changed, when, and by whom
- ✅ Revert to any previous version
- ✅ Collaborate without overwriting each other
- ✅ Work on features in parallel (branches)

**Without Git:**
```
project_final_v2_REAL.docx  ← chaos
```

**With Git:**
```
project.docx + full history  ← peace ✌️
```

---

## 5.2 Git vs GitHub

### 🇲🇲

| Git | GitHub |
|-----|--------|
| Software (tool) | Website (platform) |
| ကိုယ့် computer မှာ run | cloud-based |
| version control လုပ်ပေး | Git repo တွေ သိမ်း/မျှဝေ |
| ၂၀၀၅ (Linus Torvalds) | ၂၀၀၈ (Microsoft ပိုင်) |

### 🇬🇧

| Git | GitHub |
|-----|--------|
| A **tool** that runs on your computer | A **website** that hosts Git repositories |
| Tracks changes locally | Stores repos in the cloud |
| Created by Linus Torvalds (2005) | Founded 2008, now owned by Microsoft |
| Free & open source | Free tier + paid plans |

**Analogy:** Git = ကိုယ့် notes ရေးတဲ့ စာအုပ် | GitHub = library ထဲ ထားတဲ့ နေရာ

---

## 5.3 Git Install & Config

### Install

```bash
# Linux (Ubuntu/Debian)
sudo apt update && sudo apt install git -y

# macOS (Homebrew)
brew install git

# Windows — download from https://git-scm.com
```

### First-time Config

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Verify
git config --list
```

⚠️ `--global` = ဒီ computer ပေါ်က repo အားလုံးအတွက် / applies to all repos on this machine

---

## 5.4 Core Git Workflow

### 🇲🇲

Git ရဲ့ အခြေခံ အလုပ်လုပ်ပုံ:

```
Working Directory ──add──→ Staging Area ──commit──→ Local Repo ──push──→ GitHub
```

### 🇬🇧

```
Working          Staging        Local          Remote
Directory   →    Area      →    Repo      →    (GitHub)
  (edit)        (prepare)      (save)         (share)
```

### Step-by-step

```bash
# 1. Project folder ဖန်တီး / Create project
mkdir my-project && cd my-project

# 2. Git repo စတင် / Initialize git
git init

# 3. File ဖန်တီး / Create a file
echo "# My Project" > README.md

# 4. Staging area ထဲ ထည့် / Stage the file
git add README.md
# သို့မဟုတ် / or stage everything:
git add .

# 5. Commit (မှတ်တမ်းတင်) / Commit with a message
git commit -m "Initial commit: add README"

# 6. GitHub ချိတ်ဆက် / Connect to GitHub
git remote add origin https://github.com/YOU/my-project.git

# 7. Push (တင်ပါ) / Push to GitHub
git branch -M main
git push -u origin main
```

---

## 5.5 Git Commands Reference

### 🇲🇲 / 🇬🇧

| Command | Myanmar | English |
|---------|---------|---------|
| `git init` | repo အသစ် စတင် | Initialize new repo |
| `git status` | အခြေအနေ ကြည့်ရန် | Show working tree status |
| `git add .` | ပြောင်းလဲမှု အားလုံး stage | Stage all changes |
| `git commit -m "msg"` | မှတ်တမ်းတင် | Save snapshot with message |
| `git log` | မှတ်တမ်း ကြည့်ရန် | View commit history |
| `git diff` | ဘာတွေ ပြောင်းလဲလဲ | Show unstaged changes |
| `git push` | GitHub ပေါ် တင်ရန် | Upload to remote |
| `git pull` | GitHub ကနေ ဆွဲယူ | Download from remote |
| `git clone URL` | repo ကူးယူ | Copy a remote repo |
| `git branch` | branch တွေ ကြည့်ရန် | List branches |
| `git checkout -b name` | branch အသစ် | Create & switch to new branch |

---

## 5.6 .gitignore

### 🇲🇲

တခါတရံ file တချို့ကို Git မှာ မထည့်ချင်ပါ — ဥပမာ password, secret keys, temporary files။ `.gitignore` file ထဲ ထည့်ပါ။

### 🇬🇧

A `.gitignore` file tells Git which files/folders to **never track**.

```gitignore
# .gitignore — ဥပမာ / Example

# Secrets (လျှို့ဝှက်)
.env
*.key
secrets.json

# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
*.swp
*.swo

# Dependencies
node_modules/
__pycache__/
*.pyc

# Build output
dist/
build/
```

⚠️ **Rule:** Secret keys, passwords, tokens ဘယ်တော့မှ Git မှာ မထည့်ပါနဲ့။

---

## 5.7 Branching နှင့် Merging

### 🇲🇲

Branch ဆိုတာ **main code ကို မထိခိုက်ဘဲ feature အသစ် စမ်းလုပ်ကြည့်တာ** ဖြစ်ပါတယ်။

```
main ───○───○──────────○───○     (stable)
                ╲         ╱
feature-x ──────○───○───○        (new feature)
```

### 🇬🇧

Branches let you **work on features without affecting the main code**:

```
main ─────●────●──────────●──── merge
                ╲              ╱
feature-login    ●────●────●
```

### Branch Workflow

```bash
# Branch အသစ် ဖန်တီး / Create new branch
git checkout -b feature-login

# အလုပ်လုပ်ပါ / Do your work
echo "login code..." > login.py
git add login.py
git commit -m "feat: add login page"

# GitHub တင်ပါ / Push branch
git push -u origin feature-login

# main ပြန်သွား / Switch back to main
git checkout main

# Branch ပေါင်း / Merge
git merge feature-login

# Branch ဖျက်ပါ / Delete merged branch
git branch -d feature-login
```

---

## 5.8 Pull Requests (PRs)

### 🇲🇲

Pull Request ဆိုတာ **"ကျွန်တော့် code ကို main ထဲ ထည့်ပေးပါ"** လို့ တောင်းဆိုတာ ဖြစ်ပါတယ်။ GitHub ပေါ်မှာ လုပ်ပါတယ်။

### 🇬🇧

A **Pull Request (PR)** is a request to merge your branch into `main`. It's how teams review code before merging.

### PR Workflow (Myanmar / English)

```
1. Branch ဖန်တီး → feature လုပ် → push
   Create branch → build feature → push

2. GitHub မှာ "New Pull Request" click
   On GitHub, click "New Pull Request"

3. Description ရေး — ဘာပြောင်းလဲလဲ ရှင်းပြ
   Write a description explaining your changes

4. Team member တွေ review လုပ်
   Team members review your code

5. Feedback ရှိရင် fix လုပ် → push (PR auto-update)
   Fix any feedback → push (PR updates automatically)

6. Approve → Merge → Done! 🎉
```

### PR Description Template

```markdown
## ဘာပြောင်းလဲလဲ / What Changed
- Login page added
- Form validation

## ဘယ်လို စမ်းလဲ / How to Test
1. Go to /login
2. Enter credentials
3. Click "Login"

## Screenshot
(if UI changes)

## Related Issues
Closes #42
```

---

## 5.9 README.md ရေးနည်း / Writing a Good README

### 🇲🇲

README.md ဆိုတာ repo ရဲ့ **မျက်နှာစာ** ဖြစ်ပါတယ်။ GitHub ဖွင့်လိုက်ရင် ပထမဆုံး မြင်ရတာပါ။

### 🇬🇧

A README is the **front page** of your repository. Every good project has one.

### README Template

```markdown
# 🚀 Project Name

Short description of what this project does.

## Features
- Feature 1
- Feature 2

## Installation
```bash
git clone https://github.com/YOU/project.git
cd project
npm install
```

## Usage
```bash
npm start
```

## Contributing
PRs welcome! See CONTRIBUTING.md.

## License
MIT
```

---

## 🏋️ လေ့ကျင့်ခန်း / Practice Exercises

### Exercise 1: First Repo

Create your first GitHub repository:
1. On GitHub.com → click "+" → "New repository"
2. Name it `hello-tech-bridge`
3. Check "Add a README file"
4. Clone it to your computer
5. Edit README.md → commit → push

<details>
<summary>✅ Commands / အမိန့်များ</summary>

```bash
git clone https://github.com/YOUR_USERNAME/hello-tech-bridge.git
cd hello-tech-bridge
echo "Hello from Tech Bridge Myanmar! 🇲🇲" >> README.md
git add README.md
git commit -m "Update README with greeting"
git push
```

</details>

### Exercise 2: Branch & PR

1. Create a branch called `add-contact-info`
2. Add your name and email to `README.md`
3. Push the branch
4. Create a Pull Request on GitHub

<details>
<summary>✅ Commands / အမိန့်များ</summary>

```bash
git checkout -b add-contact-info
echo "## Contact" >> README.md
echo "- Name: Mg Mg" >> README.md
echo "- Email: mgmg@example.com" >> README.md
git add README.md
git commit -m "feat: add contact info to README"
git push -u origin add-contact-info
# Then go to GitHub and create a Pull Request
```

</details>

### Exercise 3: Git Scenario

What command would you use in each situation?

| Situation | Command |
|-----------|---------|
| 1. See what files changed | `___` |
| 2. Save changes with message "fix typo" | `___` |
| 3. Download latest from GitHub | `___` |
| 4. Create branch "new-feature" | `___` |
| 5. See commit history | `___` |

<details>
<summary>✅ Answer / အဖြေ</summary>

| # | Command |
|---|---------|
| 1 | `git status` or `git diff` |
| 2 | `git add . && git commit -m "fix typo"` |
| 3 | `git pull` |
| 4 | `git checkout -b new-feature` |
| 5 | `git log --oneline` |

</details>

### Exercise 4: .gitignore

Create a `.gitignore` for a Python project that excludes:
- `.env` files
- `__pycache__/`
- `*.pyc`
- `venv/`
- `.vscode/`

<details>
<summary>✅ Answer / အဖြေ</summary>

```gitignore
.env
__pycache__/
*.pyc
venv/
.vscode/
```

</details>

---

## 📝 အနှစ်ချုပ် / Summary

| Concept | Myanmar | Key Command |
|---------|---------|-------------|
| Version Control | ပြောင်းလဲမှု မှတ်တမ်း | `git init` |
| Stage changes | prepare for commit | `git add .` |
| Commit | မှတ်တမ်းတင် | `git commit -m "msg"` |
| Push | GitHub တင် | `git push` |
| Pull | GitHub ဆွဲ | `git pull` |
| Branch | feature ခွဲလုပ် | `git checkout -b name` |
| Merge | branch ပေါင်း | `git merge name` |
| PR | code review တောင်းဆို | GitHub UI |

---

← [04 — Programming Logic](../04-Programming-Logic/README.md) | **Back to [Home](../README.md)**
