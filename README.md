# HLD Case Studies

A collection of **high-level system design (HLD)** case studies, with requirements, back-of-the-envelope estimates, trade-offs, API design, data models and architecture diagrams. It also has quick notes for choosing storage and an HTTP status code cheat sheet.

📖 **Live site:** https://softcodeln.github.io/HLD-Case-Studies/

---

## 📂 Repository Structure

```
HLD-Case-Studies/
├── NewsFeed-HLD_Case_Study.html          # News Feed case study (draw.io diagram)
├── Messenger-WhatsApp-Slack.drawio.svg   # Messenger / WhatsApp / Slack case study (draw.io diagram)
├── Http_status_codes_cheatsheet.txt      # HTTP status codes for HLD / LLD interviews
├── Storage-Choice-Imp-Points/            # Notes for picking a database
│   ├── Storage-Notes.txt                 # SQL vs NoSQL options, by type
│   ├── Redis-Important-Points            # Redis basics
│   └── Cassandra Quick Decision Note.pdf # When to choose (and avoid) Cassandra
└── index.html                            # GitHub Pages entry; redirects to the News Feed case study
```

---

## 🧭 Approach

Each case study follows the same steps:

1. **Requirement gathering:** functional requirements
2. **Scale estimation:** back-of-the-envelope numbers for QPS, read:write ratio, storage and bandwidth
3. **Non-functional requirements and trade-offs:** CAP, PACELC, read vs write performance
4. **Design deep dive:** API design, data model and DB choice, system diagram, request flows

---

## 📚 Case Studies

| Case Study | Summary | Design Document |
| --- | --- | --- |
| [News Feed](#news-feed) | Design a personalized, scalable news feed system. | [Open in browser](https://softcodeln.github.io/HLD-Case-Studies/NewsFeed-HLD_Case_Study.html) |
| [Messenger / WhatsApp / Slack](#messenger--whatsapp--slack) | Design a real-time chat system with 1-to-1 and group messaging. | [Open in browser](https://softcodeln.github.io/HLD-Case-Studies/Messenger-WhatsApp-Slack.drawio.svg) |

## News Feed

- **Difficulty:** Intermediate
- **Focus areas:** Feed generation, fan-out on write/read, caching, ranking, and scalability
- **Design document:** [News Feed HLD Case Study](https://softcodeln.github.io/HLD-Case-Studies/NewsFeed-HLD_Case_Study.html)

**Highlights**
- **Requirements:** users make posts, see posts from friends and celebrities, and like and comment on posts.
- **Scale:** 1 B users and 90 M DAU. About **5K write QPS** and **20K read QPS**, so the system is read-heavy and needs caching. About 4 PB of new data a day, so sharding is required.
- **Trade-offs:** availability over consistency (CAP), and latency over consistency (PACELC).
- **Fan-out:** a hybrid approach. Posts from normal users fan out on write, and posts from celebrities fan out on read.
- **Components:** API gateway and load balancer, Post service, Fan-out service, NewsFeed service, Kafka, a Redis feed cache, a post cache and a user cache, a Post DB, a Graph DB, a User DB, S3 and a CDN.
- **APIs:** `POST /v1/posts`, `GET /v1/feed?cursor=<id>&limit=20`, `POST /v1/posts/{postId}/likes`, `POST /v1/posts/{postId}/comments`, `POST /v1/users/{userId}/follow`

## Messenger / WhatsApp / Slack

- **Difficulty:** Intermediate
- **Focus areas:** Real-time delivery over persistent connections, group fan-out, message ordering, durability, and sharding
- **Design document:** [Messenger / WhatsApp / Slack HLD Case Study](https://softcodeln.github.io/HLD-Case-Studies/Messenger-WhatsApp-Slack.drawio.svg)

**Highlights**
- **Requirements:** 1-to-1 and group chat, creating groups and adding members, and message status (sent, delivered, read).
- **Scale:** about **35K write QPS** and **100K read QPS**, a read:write ratio of about 3:1, so the system is both read-heavy and write-heavy. About 164 TB of messages a year (about 1.64 PB over 10 years), so sharding is required.
- **Trade-offs:** consistency (messages appear in order) and durability (no message is lost), with message order prioritized over latency.
- **Fan-out:** group messages fan out on write only when the group has 1000 members or fewer.
- **Components:** chat servers that hold user connections (tracked in Redis as `user_id → connection_instance`), fan-out write and read services, a message queue, a push service through FCM/APNs for offline users, a Conversation DB on **Cassandra** (`messages` and `user_inbox` tables), a User DB on SQL, S3 and a CDN.
- **APIs:** `POST /v1/msg/{conversation_id}`, `GET /v1/msg/{conversation_id}`, `POST /v1/group/{group_name}`, `PUT /v1/group/{group_name}`

---

## 🗄️ Storage Choice Notes

| Note | What's inside |
| --- | --- |
| [Storage-Notes.txt](Storage-Choice-Imp-Points/Storage-Notes.txt) | Storage options grouped into SQL (MySQL, PostgreSQL and others) and NoSQL: key-value (Redis), document (MongoDB), wide-column (Cassandra) and graph (Neo4j) |
| [Redis-Important-Points](Storage-Choice-Imp-Points/Redis-Important-Points) | Redis as an in-memory key-value store, and how RDB and AOF add durability |
| [Cassandra Quick Decision Note](Storage-Choice-Imp-Points/Cassandra%20Quick%20Decision%20Note.pdf) | Core concepts (partition key, clustering key, tunable consistency), when to choose or avoid Cassandra, design rules, and alternatives to compare |

## 📝 Cheat Sheets

- **[HTTP Status Codes](Http_status_codes_cheatsheet.txt):** status codes grouped by class and by who is at fault, with example endpoints for API design in interviews

---

## ➕ Adding a Case Study

Use the following structure for each new HLD case study:

1. Add one row to the **Case Studies** table.
2. Add a section below the table with the difficulty, focus areas, design document link and highlights.
3. Add or publish the HTML, SVG or Markdown design document in the repository.
4. Keep the case name the same in the table, the section heading and the document link.

### Template

```markdown
| [Case Name](#case-name) | Brief description | [Open in browser](https://softcodeln.github.io/HLD-Case-Studies/<file>) |

## Case Name

- **Difficulty:** Beginner / Intermediate / Advanced
- **Focus areas:** Relevant scalability and architecture topics
- **Design document:** [Case Name HLD Case Study](...)

**Highlights**
- **Requirements:** ...
- **Scale:** ...
- **Trade-offs:** ...
- **Components:** ...
- **APIs:** ...
```

---

⭐ If these case studies help you prepare for system design interviews, please give the repo a star!
