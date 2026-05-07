# 02 — How the Internet Works / အင်တာနက် ဘယ်လို အလုပ်လုပ်လဲ

---

## 📖 ဒီ Module မှာ ဘာတွေ သင်မလဲ / What You'll Learn

- Network ဆိုတာ ဘာလဲ / What is a network?
- Internet vs Web — ဘာကွာလဲ?
- IP Address နှင့် DNS
- HTTP / HTTPS — Browser ဘယ်လို စကားပြောလဲ
- URL ဖွဲ့စည်းပုံ
- Client-Server Model

---

## 2.1 Network ဆိုတာ ဘာလဲ / What Is a Network?

### 🇲🇲

Network ဆိုတာ ကွန်ပျူတာ အများကြီးကို ချိတ်ဆက်ထားတာ ဖြစ်ပါတယ်။ ဒေတာတွေ မျှဝေသုံးလို့ ရအောင် ဖြစ်ပါတယ်။

- **LAN** (Local Area Network) — အခန်းတွင်း/အဆောက်အဦတွင်း
- **WAN** (Wide Area Network) — နိုင်ငံတကာ ချိတ်ဆက်မှု (Internet = WAN အကြီးဆုံး)

### 🇬🇧

A **network** is two or more computers connected to share data.

- **LAN** — Local Area Network (your home, office)
- **WAN** — Wide Area Network (across cities/countries)
- **The Internet** = the biggest WAN in the world

---

## 2.2 Internet vs World Wide Web

### 🇲🇲

| အင်တာနက် (Internet) | ဝဘ် (World Wide Web) |
|---|---|
| ကမ္ဘာလုံးဆိုင်ရာ network infrastructure | Internet ပေါ်မှာ ပြေးတဲ့ service တစ်ခု |
| Cable, Router, ISP တွေ ပါဝင် | Browser နဲ့ website တွေ |
| ၁၉၆၀ ခုနှစ်များ | ၁၉၉၁ ခုနှစ် (Tim Berners-Lee) |

### 🇬🇧

| Internet | World Wide Web |
|----------|----------------|
| Global network of networks (infrastructure) | A service that runs ON the internet |
| Cables, routers, ISPs | Websites, browsers, HTML |

**Key point:** The Web is *one* service on the Internet — email, FTP, and video calls are others.

---

## 2.3 IP Address နှင့် DNS

### 🇲🇲

Internet ပေါ်က ကွန်ပျူတာတိုင်းမှာ **IP Address** ရှိပါတယ် — အိမ်နံပါတ် လိုပါပဲ။

```
IPv4:  192.168.1.1
IPv6:  2001:0db8:85a3::8a2e:0370:7334
```

**DNS (Domain Name System)** က domain name ကို IP address ပြောင်းပေးပါတယ်။

```
google.com → 142.250.190.46
```

လူတွေက နာမည် မှတ်ရလွယ်ပေမယ့် ကွန်ပျူတာက ဂဏန်း လိုပါတယ်။ DNS က ဘာသာပြန်ပေးတာပါ။

### 🇬🇧

Every device on the internet has an **IP address** — like a home address for computers.

**DNS** translates human-friendly domain names into IP addresses:

```
google.com  ─── DNS lookup ───→  142.250.190.46
```

Think of DNS as the **phonebook of the internet**.

### 🔑 Jargon Buster

| Term | Myanmar | English |
|------|---------|---------|
| IP Address | အိမ်နံပါတ် လို ဂဏန်း | Unique number identifying a device on a network |
| DNS | နာမည် → ဂဏန်း ပြောင်းပေးတဲ့ စနစ် | Translates domain names to IP addresses |
| ISP | Internet ပေးတဲ့ ကုမ္ပဏီ | Internet Service Provider (MPT, Ooredoo…) |
| Router | အိမ်ထဲက network ချိတ်ဆက်ပေးတဲ့ စက် | Forwards packets between networks |

---

## 2.4 HTTP နှင့် HTTPS

### 🇲🇲

Browser က website တစ်ခု ဖွင့်တဲ့အခါ **HTTP** protocol သုံးပြီး server နဲ့ စကားပြောပါတယ်။

- **HTTP** (HyperText Transfer Protocol) — ရိုးရိုး (encrypted မဟုတ်)
- **HTTPS** = HTTP + **TLS encryption** — လုံခြုံပါတယ် 🔒

Browser address bar မှာ 🔒 သင်္ကေတ ပေါ်နေရင် HTTPS သုံးနေတာပါ။

### 🇬🇧

When you visit a website, your browser speaks **HTTP** (or **HTTPS**) to the server.

| | HTTP | HTTPS |
|--|------|-------|
| Encrypted? | ❌ No | ✅ Yes (TLS) |
| Safe for passwords? | ❌ | ✅ |
| URL starts with | `http://` | `https://` |

**Rule of thumb:** Never enter passwords on an HTTP page.

---

## 2.5 URL ဖွဲ့စည်းပုံ / Anatomy of a URL

```
https://www.example.com:443/path/page?q=search#section
  ↑          ↑          ↑      ↑        ↑       ↑
protocol   domain      port   path   query    fragment
```

| Part | မြန်မာ | English | Example |
|------|---------|---------|---------|
| Protocol | ဆက်သွယ်ရေး နည်းလမ်း | Communication method | `https` |
| Domain | ဝဘ်ဆိုက် နာမည် | Website name | `www.example.com` |
| Port | တံခါးနံပါတ် | Door number on server | `443` (HTTPS default) |
| Path | စာမျက်နှာ လမ်းကြောင်း | Page location on server | `/path/page` |
| Query | ရှာဖွေမှု parameters | Search/filter params | `?q=search` |
| Fragment | စာမျက်နှာ အတွင်း အပိုင်း | Section within page | `#section` |

---

## 2.6 Client-Server Model

### 🇲🇲

```
👤 Client (Browser)  ──── Request ────→  🖥️ Server
                     ←─── Response ────
```

- **Client** = သင့် browser (Chrome, Firefox)
- **Server** = website ရဲ့ ဒေတာ သိမ်းထားတဲ့ ကွန်ပျူတာ
- သင် link click → Browser request ပို့ → Server က HTML ပြန်ပေး → Browser က ပြသပေး

### 🇬🇧

The **client-server model** is how the web works:

1. **Client** (your browser) sends a **request**
2. **Server** receives it, processes, sends back a **response**
3. **Client** renders the response (displays the page)

This is why it's called a "request-response cycle."

---

## 2.7 ဘယ်လို ချိတ်ဆက်မှု ဖြစ်ပျက်လဲ / What Happens When You Visit a URL

### 🇲🇲

`https://google.com` ရိုက်ထည့်လိုက်ရင်:

1. Browser က DNS lookup လုပ်တယ် → IP address ရှာတယ်
2. TCP connection ဖွင့်တယ် (3-way handshake)
3. TLS handshake (HTTPS အတွက် encryption ညှိတယ်)
4. HTTP request ပို့တယ်
5. Server က HTTP response ပြန်တယ်
6. Browser က HTML/CSS/JS ကို render လုပ်တယ်
7. စာမျက်နှာ ပေါ်လာတယ်! 🎉

### 🇬🇧

When you type `https://google.com` and hit Enter:

1. **DNS lookup** — browser finds the IP address
2. **TCP connection** — establishes a reliable connection (3-way handshake)
3. **TLS handshake** — negotiates encryption (for HTTPS)
4. **HTTP request** — browser asks for the page
5. **HTTP response** — server sends back HTML, CSS, JS
6. **Rendering** — browser builds the page
7. **Display** — you see the website! 🎉

---

## 🏋️ လေ့ကျင့်ခန်း / Practice Exercises

### Exercise 1: Match the Terms

| Term | Description |
|------|-------------|
| 1. DNS | a. Your device's unique address |
| 2. IP Address | b. Encrypts web traffic |
| 3. HTTPS | c. Translates names to numbers |
| 4. ISP | d. Company that provides internet |
| 5. Router | e. Forwards data between networks |

<details>
<summary>✅ Answer / အဖြေ</summary>

1-c, 2-a, 3-b, 4-d, 5-e

</details>

### Exercise 2: URL Breakdown

Break down this URL into its parts:
```
https://docs.github.com/en/repositories?tab=active#quickstart
```

<details>
<summary>✅ Answer / အဖြေ</summary>

| Part | Value |
|------|-------|
| Protocol | `https` |
| Domain | `docs.github.com` |
| Path | `/en/repositories` |
| Query | `?tab=active` |
| Fragment | `#quickstart` |

</details>

### Exercise 3: Trace the Journey

Describe (in Myanmar or English) what happens when you visit `https://youtube.com`. Use the 7-step process from section 2.7.

---

## 📝 အနှစ်ချုပ် / Summary

| Concept | Myanmar | English |
|---------|---------|---------|
| Network | ကွန်ပျူတာ ချိတ်ဆက်မှု | Connected computers sharing data |
| Internet | ကမ္ဘာလုံးဆိုင်ရာ network | Global network infrastructure |
| Web | Internet ပေါ်က service | Websites accessed via browsers |
| IP Address | ကွန်ပျူတာ အိမ်နံပါတ် | Unique device identifier |
| DNS | နာမည် → ဂဏန်း ပြောင်းပေးသူ | Phonebook of the internet |
| HTTP/S | browser-server စကားပြောနည်း | Protocol for web communication |
| Client-Server | request → response cycle | How the web fundamentally works |

---

← [01 — Computing Basics](../01-Computing-Basics/README.md) | **Next → [03 — Linux Essentials](../03-Linux-Essentials/README.md)**
