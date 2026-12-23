<h1 align="center">Nikhilesh Ande</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3500&pause=2000&color=0D9488&center=true&vCenter=true&repeat=true&width=700&height=60&lines=AI-enabled+full-stack+software+engineer" alt="AI-enabled full-stack software engineer" />
</p>
[Featured projects](#featured-projects) • [Tech stack](#technical-skills) • [Contact](mailto:manognanikhil@gmail.com)
## 👋 About me

I'm a final-year B.Tech student in Computer Science building web apps with **Node.js, React and MySQL**. I'm looking for a **backend or full-stack role** as an intern or junior developer.

My projects cover booking APIs, webhook inspection and AI-assisted finance tracking, including retries, concurrency and stale-suggestion handling.

> **What should happen when the same request arrives twice?**  
> In Mukkam, the guest should get **one booking**. In HookLens, the developer should see **both attempts**.

## Featured projects

### Mukkam · Hotel booking

I used MySQL row locks to prevent overbooking and idempotency keys to handle retries. My tests check that **100 guests** competing for the last room produce one reservation, and that **100 identical requests** from one guest return the same booking ID.

[**Try Mukkam ↗**](https://mukkam.vercel.app/) · [Booking tests](https://github.com/nanidirector/Mukkam/blob/main/backend/tests/bookingFlow.test.js#L251) · [Source code](https://github.com/nanidirector/Mukkam)

### HookLens · Webhook debugger

A sender can receive an HTTP `500` even after the receiver saves the event. I built HookLens to reproduce that failure, capture retries and compare JSON payloads field by field.

[**Try HookLens ↗**](https://hooklens-sf2q.onrender.com/) · [Request flow](https://github.com/nanidirector/HookLens/blob/main/HookLens/docs/ARCHITECTURE.md) · [Source code](https://github.com/nanidirector/HookLens/tree/main/HookLens)

### PocketFlow · Income and expense tracker

I integrated Gemini to categorize income and expenses. When someone edits a description, the React form cancels the previous request to prevent stale suggestions. The Express API checks each category against an approved list.

[**Explore PocketFlow ↗**](https://github.com/nanidirector/PocketFlow) · [React form](https://github.com/nanidirector/PocketFlow/blob/main/frontend/src/Expenses.jsx#L144) · [AI validation](https://github.com/nanidirector/PocketFlow/blob/main/backend/src/controllers/aiController.js#L109)

## Technical skills

![JavaScript, Java, Node.js, Express, React, MySQL, MongoDB and Git](https://skillicons.dev/icons?i=js,java,nodejs,express,react,mysql,mongodb,git)

| Area | Technologies |
| --- | --- |
| Languages | JavaScript, Java, SQL, C, C++ |
| Backend | Node.js, Express, REST APIs, webhooks, JWT |
| Databases & ORM | MySQL, MongoDB, Sequelize |
| Frontend | React, Redux, Tailwind CSS, HTML, CSS, Vite |
| Tools & deployment | Git, GitHub, Postman, npm, VS Code, Render, Vercel |

**Currently learning** &nbsp; Spring Boot · System design · Cloud fundamentals


[View my Java solutions for data structures and algorithms ↗](https://github.com/nanidirector/LeetCode-Solutions)
