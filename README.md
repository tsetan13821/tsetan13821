<h1 align="center">Tenzin Tsetan</h1>
<p align="center"><b>Backend Developer | Java & Spring Boot | Problem Solver</b></p>

<p align="center">
  <a href="https://www.linkedin.com/in/tenzin-tsetan-712a47275/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://leetcode.com/u/tenzintsetan/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>
  <a href="https://github.com/tsetan13821"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## About Me

Computer Science Engineering student focused on backend development. I build secure, well-tested services with Java and Spring Boot, enjoy solving problems, and like designing services that stay correct under concurrency and keep working when things go wrong.

| | |
|---|---|
| **Focus** | Backend development, API design and security, concurrency, system reliability |
| **Primary stack** | Java, Spring Boot, PostgreSQL, Redis |
| **Practicing** | Data structures and algorithms on LeetCode |

---

## Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | Java, C++, Python, SQL |
| **Backend** | Spring Boot, Spring Security (JWT), Spring Data JPA (Hibernate) |
| **Databases & Caching** | PostgreSQL, Redis |
| **Migrations & Build** | Flyway, Maven |
| **DevOps & Deployment** | Docker, Docker Compose, GitHub Actions, Render |
| **Testing** | JUnit 5, MockMvc, Testcontainers, Postman |

---

## Featured Projects

### 1. URL Shortener

A production-style URL shortener that turns long URLs into short codes and redirects visitors, with caching, rate limiting and click analytics.

**Links:** [Source Code](https://github.com/tsetan13821/URLShortener) | [Live Demo](https://url-shortener-2sjr.onrender.com)

| Feature | Implementation |
|---|---|
| **Short codes** | Non-guessable 6-character Base62 codes, so links can't be enumerated |
| **Caching** | Redis cache-aside for redirects, with automatic fallback to PostgreSQL if Redis fails |
| **Rate limiting** | 20 links per minute per IP, returning `429` with a `Retry-After` header |
| **Click analytics** | Clicks counted in Redis and flushed to PostgreSQL in batches, with an atomic Lua script to avoid double-counting |
| **Validation & security** | Blocks private and loopback addresses, RFC 9457 error responses, security headers |
| **Database** | PostgreSQL with Flyway-managed schema migrations |
| **DevOps** | Multi-stage Docker image, CI on GitHub Actions, deployed on Render |

**Tech:** Java 21, Spring Boot, Spring Data JPA, PostgreSQL, Redis, Flyway, Docker, GitHub Actions

---

### 2. Ticket Booking

A REST backend for booking movie seats in which two people can never book the same seat, proven by a multi-threaded test.

**Links:** [Source Code](https://github.com/tsetan13821/ticket-booking)

| Feature | Implementation |
|---|---|
| **No double booking** | Each booking locks its seat rows with `SELECT ... FOR UPDATE` (pessimistic locking) in one transaction, so concurrent requests for a seat are serialized and exactly one wins |
| **No deadlocks** | Seats are always locked in id order, so overlapping requests such as `[A1, A2]` and `[A2, A1]` cannot deadlock |
| **All or nothing** | If any requested seat is already taken, the whole booking rolls back and returns `409 Conflict` |
| **Cancellation** | Locks the booking and its seats, frees the seats and keeps a record of which seats were held |
| **REST API** | Six endpoints for shows, seat maps and bookings, with request validation and RFC 9457 error responses |
| **Testing** | JUnit concurrency test (10 threads race for one seat, exactly one succeeds), end-to-end API tests on H2, and a Postman collection with live booking races |

**Tech:** Java 21, Spring Boot, Spring Data JPA, PostgreSQL, H2, Lombok, Maven, Postman

---

### 3. ExSplit

A secure REST backend for splitting group expenses: create groups, invite friends with single-use links, record who paid for what, and get the fewest payments needed to settle up.

**Links:** [Source Code](https://github.com/tsetan13821/ExSplit)

| Feature | Implementation |
|---|---|
| **Authentication** | Stateless JWT access tokens (15 min) with rotating refresh tokens; reusing an old refresh token revokes the whole token family |
| **Authorization** | `@PreAuthorize` group-membership checks on every group route to prevent IDOR, covered by 55 parameterized tests |
| **Account security** | Lockout after 5 failed logins, identical errors and timing for unknown emails, and a password reset that never reveals whether an email exists |
| **Debt simplification** | Greedy two-heap algorithm that settles a group in at most n − 1 payments in O(n log n) |
| **Exact money** | Amounts stored as integer paise; equal and exact splits always add up to the total |
| **Concurrency** | Atomic conditional `UPDATE`s for single-use invites and token rotation, and `FOR UPDATE SKIP LOCKED` for a recurring-expense job that is safe across instances |
| **Testing** | 684 tests with JUnit 5, MockMvc and Testcontainers on real PostgreSQL, including multithreaded race tests |
| **DevOps** | Flyway migrations, multi-stage non-root Docker image, GitHub Actions CI on every pull request |

**Tech:** Java 21, Spring Boot, Spring Security, JJWT, Spring Data JPA, PostgreSQL, Flyway, Testcontainers, Docker, GitHub Actions

---

## Problem Solving

<p align="center">
  <a href="https://leetcode.com/u/tenzintsetan/">
    <img src="https://leetcard.jacoblin.cool/tenzintsetan?theme=light&font=Nunito&ext=heatmap" alt="LeetCode Stats">
  </a>
</p>

---

## Connect With Me

| Platform | Link |
|---|---|
| **LinkedIn** | [linkedin.com/in/tenzin-tsetan-712a47275](https://www.linkedin.com/in/tenzin-tsetan-712a47275/) |
| **LeetCode** | [leetcode.com/u/tenzintsetan](https://leetcode.com/u/tenzintsetan/) |
| **GitHub** | [github.com/tsetan13821](https://github.com/tsetan13821) |
