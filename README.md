<div align="center">

<img src="assets/logo.png" width="112" alt="Mirsal logo">

# Mirsal · مِرسال

**Your everyday Mac companion, inside Claude.**<br>Emails in your own voice · live writing fixes in any app · prayer times · focus timer · video downloads.

**رفيقك اليومي على الماك من جوه Claude:** إيميلات بأسلوبك، وتصحيح الكتابة في أي برنامج، ومواقيت الصلاة، ومؤقت تركيز، وتحميل فيديوهات.

<p>
<img src="https://img.shields.io/badge/runs%20in-Claude-078DEE?style=flat-square" alt="Runs in Claude">
<img src="https://img.shields.io/badge/macOS-desktop%20app-0449a0?style=flat-square&logo=apple&logoColor=white" alt="macOS">
<img src="https://img.shields.io/badge/one%20file-index.html-43b4ff?style=flat-square" alt="One file">
<img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="MIT">
</p>

<b><a href="https://iomarmohsen.github.io/mirsal/">Website</a></b> · <a href="#install">Install</a> · <a href="#features">Features</a> · <a href="#العربية">العربية</a>

<br><br>

<img src="assets/app-en.png" width="860" alt="Mirsal drafting a reply">

</div>

---

## Why Mirsal

Mirsal puts the small tools you use all day in one light app: a writer, a proofreader that works in every app, prayer times in the menu bar, a Pomodoro timer and a video downloader.

For email, paste the email you got, say in a few words what you want to answer — typed or by voice — and Mirsal writes it the way **you** would. It learns from emails you wrote before, remembers how you talk to each person, and stays out of the way.

No servers, no API keys, no account to make. Mirsal is a single HTML file that runs as a Claude artifact and uses your own Claude plan.

## Features

| | |
|---|---|
| ✍️ **Drafts in your voice** | Learns from your past emails, notes and sign-off. Short or normal, formal or friendly. |
| 🌐 **Arabic & English** | Reply in either language, or match the email automatically. The whole app switches too. |
| 🧠 **Remembers people** | Keeps each person's language and tone, and links emails from the same thread. |
| 🎙️ **Dictation** | Say what you want to reply instead of typing it. |
| 🖼️ **Screenshots** | Paste up to 4 images for context. |
| 📨 **Outlook in Chrome** | Opens the email you're reading straight into Mirsal. |
| 🪄 **Writing tools everywhere** | Select text in any Mac app to fix, shorten or rephrase it; names are left alone. |
| 🕌 **Prayer times** | Live board, iqama steppers, alarms, and the next/previous prayer in the menu bar. |
| ⏱️ **Focus timer** | Pomodoro with breaks, plus a stand-up reminder. |
| ⬇️ **Video downloader** | Save videos you have the right to keep, with quality choice and playlists. |
| ⌨️ **Global shortcut** | Open Mirsal from anywhere with **⌥⇧A**. |

<div align="center">
<img src="assets/prayer.png" width="49%" alt="Prayer times">
<img src="assets/app-dark.png" width="49%" alt="Dark mode">
</div>

## Install

Mirsal runs inside Claude, so each person installs their own copy. It takes about a minute.

1. **Download** [`index.html`](index.html) from this repository.
2. **Open Claude** and attach the file with this message:
   > Publish this file as an artifact for me, with its desktop permissions.
3. **Open the artifact** and choose **Install as app** to add it to your Mac.
4. In Mirsal, open **Settings**, write **your name**, and paste 2–3 emails you wrote so it learns your style.
5. Press **Allow** when Mirsal asks: it needs access for the shortcut, writing tools, Outlook and the menu bar.

> [!NOTE]
> Opening `index.html` directly in a browser shows the interface, but drafting and Mac features only work inside Claude.

## Privacy

Everything you save (settings, history, learned emails) stays in your own copy of the artifact. Drafting uses your Claude account. Mirsal has no server and sends nothing anywhere else.

## Project

```
index.html     the whole app
CHANGELOG.md   version history (click the version number in the app)
assets/        logo and screenshots
```

---

<div dir="rtl" align="right">

## العربية

**مِرسال** بيجمعلك الأدوات اللي بتستخدمها طول اليوم في تطبيق واحد خفيف: كتابة إيميلات، وتصحيح الكتابة في أي برنامج، ومواقيت الصلاة، وبومودورو، وتحميل فيديوهات.

في الإيميلات: الصق الإيميل اللي جالك، وقول عايز ترد بإيه في كلمتين، بالكتابة أو بالصوت، ومرسال يكتبه زي ما إنت بتكتب.

### المميزات

- ✍️ **بأسلوبك:** بيتعلم من إيميلاتك القديمة وتوقيعك.
- 🌐 **عربي وإنجليزي:** الرد والتطبيق كله.
- 🧠 **فاكر الناس:** لغة وأسلوب كل شخص، وبيربط الإيميلات اللي في نفس الموضوع.
- 📨 **Outlook على Chrome:** الإيميل اللي بتفتحه بيتحط في مرسال على طول.
- 🪄 **أدوات الكتابة:** حدد أي نص في أي برنامج وصلّحه أو اختصره.
- 🕌 **مواقيت الصلاة:** لوحة، إقامة، تنبيهات، والصلاة الجاية في شريط القوايم.
- ⏱️ **مؤقت تركيز** وتذكير بالوقوف.
- ⬇️ **تحميل فيديوهات** بالجودة اللي تختارها.

### التسطيب

١. حمّل ملف `index.html`.<br>
٢. افتح Claude وابعتله الملف واكتب: «انشر الملف ده كـ artifact ليا بصلاحيات الديسكتوب».<br>
٣. افتح الـ artifact واختار **Install as app**.<br>
٤. من الإعدادات اكتب **اسمك** والصق ٢ أو ٣ إيميلات كتبتهم.<br>
٥. دوس **اسمح** لما مرسال يطلب.

</div>

---

<div align="center">
<sub>Made by <a href="https://omarmohsen.com">Omar Mohsen</a> with Claude · MIT License</sub>
</div>
