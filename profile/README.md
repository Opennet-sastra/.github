<div align="center">

<img src="https://raw.githubusercontent.com/Opennet-sastra/opennet-website/master/assets/logo.svg" width="72" alt="opennet logo" />

# Opennet

**A student-run open-source community at SASTRA Deemed University, Thanjavur.**<br/>
We build free, privacy-first software for SASTRA students, in the open.

[Website](https://opennet.punith.tech/) · [Get the app](https://opennet.punith.tech/app/) · [Privacy](https://opennet.punith.tech/privacy) · [Contribute](#-join-us)

</div>

---

## 📱 opennet: the SASTRA student app

Attendance, marks, timetable, mess menu and a 3D campus map in one free app.
No ads, no tracking, and your password stays on your phone.

| | |
|---|---|
| **Attendance** | Per-course percentages, a bunk planner, hour-wise history, OD and absent marking |
| **Marks & grades** | CIA and assignment scores, SGPA, CGPA and a grade planner |
| **Every day** | Timetable with day order, mess menu, exam halls |
| **Campus map** | A 3D offline map; friends share a *building*, never GPS |
| **Reminders** | Hostel roll-call alerts and an evening attendance summary |
| **Campus life** | Academic calendar, circulars, syllabus PDFs saved offline |

<p align="center">
  <img src="https://raw.githubusercontent.com/Opennet-sastra/opennet-website/master/assets/screens/home.webp" width="200" alt="Home screen" />
  <img src="https://raw.githubusercontent.com/Opennet-sastra/opennet-website/master/assets/screens/attendance.webp" width="200" alt="Attendance screen" />
  <img src="https://raw.githubusercontent.com/Opennet-sastra/opennet-website/master/assets/screens/map.webp" width="200" alt="Campus map screen" />
</p>

**Download:**
[Android APK](https://github.com/Opennet-sastra/opennet/releases/latest/download/opennet-android-arm64.apk) ·
[Windows](https://github.com/Opennet-sastra/opennet/releases/latest/download/opennet-windows-x86_64-setup.exe) ·
[Linux .deb](https://github.com/Opennet-sastra/opennet/releases/latest/download/opennet-linux-amd64.deb) ·
[All releases](https://github.com/Opennet-sastra/opennet/releases/latest)

## 🔒 Privacy by design

- **Your password never leaves your phone.** The app talks to SASTRA's portal directly; there is no Opennet server in the middle.
- **The captcha is solved on the device** by a small bundled model.
- **Credentials are encrypted** with a key held in the system keystore.
- **No ads, no analytics, no trackers.** Everything is open source, so you can check.

## 🧩 Projects

| Repository | What it is | Stack |
|---|---|---|
| [**opennet**](https://github.com/Opennet-sastra/opennet) | The student app for Android, Windows and Linux | Rust · Dioxus |
| [**sastrakit**](https://github.com/Opennet-sastra/sastrakit) | The library behind it: portal login, on-device captcha solving, offline-first SQLite sync. Build your own app on it. | Rust · ONNX · SQLite |
| [**opennet-website**](https://github.com/Opennet-sastra/opennet-website) | [opennet.punith.tech](https://opennet.punith.tech/), the community site and student FAQ | HTML · CSS |

## 🙋 Join us

Design, Rust, testing, writing or just ideas: first-time contributors are very welcome.

1. **Pick an issue** in [opennet](https://github.com/Opennet-sastra/opennet/issues) or [sastrakit](https://github.com/Opennet-sastra/sastrakit/issues), or open one with your idea.
2. **Branch and build.** `just check` runs the same checks as CI.
3. **Open a pull request.** We review, help, and ship it in the next release.

Read the [contributing guide](https://github.com/Opennet-sastra/opennet/blob/master/CONTRIBUTING.md) to get started.

**Like the app?** ⭐ Star [opennet](https://github.com/Opennet-sastra/opennet), share it with your class group, or [report a bug](https://github.com/Opennet-sastra/opennet/issues/new).

---

<sub>Opennet is an independent student community. It is not affiliated with or endorsed by SASTRA Deemed University. Projects are dual-licensed under MIT or Apache-2.0.</sub>
