# School Bullying Simulator — 2학년 3반 단톡방

**A browser-based empathy exercise for school-violence prevention classes: students experience being ignored and mocked in a simulated class group chat.**

The student enters a nickname and joins a KakaoTalk-style class chat. Whatever they type, scripted classmates ignore it, talk over it, or mimic it back. At the end, a debrief screen shows how many messages they sent versus how many were ignored, followed by a prompt to share their feelings with a teacher or classmate.

> Personal project, made for the *School Violence Prevention* course in my teacher-certification program, Korea University, July 2026.

<!-- TODO: add 2–3 screenshots (intro, chat, debrief) and the GitHub Pages link -->

---

## Design decisions

- **Safety first:** before entering, students are asked whether they have experienced bullying. Those who answer yes are offered to skip, with a pointer to the national school-violence hotline (117). An **[나가기] exit button** is always visible during the chat.
- **Realism through familiarity:** the UI deliberately mirrors a mobile group-chat app (read counts, typing indicators, timestamps) so the situation feels close to students' daily lives.
- **Responding to the user:** scripted classmates react to the student's actual input (e.g. echoing it back mockingly), so the exclusion feels directed at *them*.
- **Reflection over shock:** the session ends with personal statistics and a statistic about bystanders, turning the experience into a discussion starter.

## Run

No build step — a single self-contained `index.html` (HTML, CSS, vanilla JavaScript).

```bash
open index.html   # or serve the folder with GitHub Pages
```

Designed for phone-sized screens (max width 390 px).
