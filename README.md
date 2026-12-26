### Hi, I'm Shivaraj Patil

![Profile Views](https://komarev.com/ghpvc/?username=ShivarajPatil-21&label=Profile+views&color=007ec6&style=flat-square)

I finished my B.Tech in Computer Science at CHARUSAT (9.18/10 CGPA) and I am applying for an MS in Computer Science for Fall 2027. Most of what I build sits around distributed systems, databases, and backend code.

I like figuring out what actually happens behind the scenes when an app gets hit with heavy traffic, messages show up late, or a machine suddenly goes down. Building small systems from scratch is how I really learn how things stay in sync and recover from crashes.

### Tools and languages I use

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

**Data and tools**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Web**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge)

### Projects I built

#### [CollabX](https://github.com/ShivarajPatil-21/CollabX-CRDT-Offline-First-CustomRGA)
*TypeScript, Next.js, Quill, WebSockets, Redis, PostgreSQL* | [Live App](https://collabx-shivaraj.vercel.app/) | [GitHub Repo](https://github.com/ShivarajPatil-21/CollabX-CRDT-Offline-First-CustomRGA)

CollabX is a collaborative text editor where people can type together with live cursors and keep editing even when their internet drops. Instead of locking the document so only one person can change it at a time, I wrote a custom RGA CRDT that lets every copy sort out edits on its own so everyone ends up with the same text. WebSockets and Redis handle the live updates, and PostgreSQL saves the data. I ran 80 random tests that threw 4,000 edits in the wrong order and cut off the connection in between to make sure every copy still matched at the end.

#### [Raft KV Store](https://github.com/ShivarajPatil-21/Raft-Kv-Store)
*Go, React* | [GitHub Repo](https://github.com/ShivarajPatil-21/Raft-Kv-Store)

I built a replicated key value store in Go with my own version of the Raft protocol. The goal was to actually understand how multiple servers agree on the same data instead of just reading about it in a book. It handles picking a leader, copying logs to a majority of nodes so they stay aligned, saving data to disk so it survives a crash, and taking snapshots so the log file does not keep growing forever. I also added a small React dashboard to watch what the nodes are doing. To test it, I ran 15 crash tests on a three node cluster. The median time to pick a new leader was about 415 milliseconds, and no committed keys were lost.

#### Distributed Semantic Cache and Stateful Routing
*Go, Python, Redis*

This was my final year project at CHARUSAT in 2024, built with a teammate. It routes requests across servers in Go and uses Redis to cache past answers based on meaning instead of exact word matches, so similar questions do not repeat the same steps. Python handles turning the text into embeddings. Building it gave me a much better feel for how caching, routing, and response time affect each other.

### A bit more about me

I studied Computer Science and Engineering at Charotar University of Science and Technology (CHARUSAT) from October 2020 to April 2024. Outside of projects, I enjoy solving coding problems in C++ on LeetCode and Codeforces (over 1,000 solved so far), and my team came in fourth at the university in the Code Pie 3.0 contest. When I am away from my laptop, I usually play basketball.

### Top languages

![Top Languages](https://github-stats-extended.vercel.app/api/top-langs/?username=ShivarajPatil-21&layout=compact&theme_light=light_github&theme_dark=dark_github)

### Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/shivaraj-b-patil)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ShivarajPatil-21)
