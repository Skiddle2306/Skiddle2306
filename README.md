# Hi, I'm Ayush Dewangan 👋

Computer Engineering student at **Vishwakarma Institute of Technology, Pune** (B.Tech, 2024–2028).
I like building systems software from scratch to learn how it works underneath: storage engines, shells, web servers and operating systems.

- 🔭 Currently building **[Blueberry OS](https://github.com/Skiddle2306/Blueberry-Operating-System)**, a hobby x86 kernel written in C
- 🌱 Learning database internals, OS internals and concurrent systems
- 📫 Reach me at **ayushdewangan2306@gmail.com**

---

## 🛠️ Tech Stack

**Languages:** C · C++ · Java · SQL · JavaScript
**Systems & DB:** Linux system programming · PostgreSQL · CMake · C++ templates
**Frameworks & Web:** Spring Boot · React · Node.js
**Tools:** Git · GDB · QEMU · NASM · Maven

---

## 🚀 Featured Projects

### 🌳 [B+ Tree Storage Engine](https://github.com/Skiddle2306/B-TreeStorageSystem) · `C++20`
A disk-backed storage engine with its own SQL command-line interface.
- A paged B+ tree on **4 KB disk pages**, with a **buffer pool** that evicts pages by **LRU** and **shared/exclusive page latches**
- Primary-key lookups in **O(log n)** and range scans (`BETWEEN`) in **O(log n + k)**, with insert and delete (including sibling borrowing)
- A recursive-descent **SQL parser** and an interactive CLI with context-aware tab completion, history and syntax highlighting (replxx)

### 📊 [Distributed Server Monitoring System](https://github.com/Skiddle2306/ServerManagementSys) · `Java` `Spring Boot` `React` `Node.js` `PostgreSQL`
A platform for monitoring several servers from one place.
- Agents on each machine send CPU, memory and web-server access-log metrics to a central Spring Boot server
- Rule-based anomaly detection that flags IP floods, traffic surges, path scanning and bot user agents
- A React dashboard with per-server charts and alerts, served by a separate read-only Node.js API

### 🌐 [Java HTTP Application Server](https://github.com/Skiddle2306/httpserverv2) · `Java` `TCP Sockets` `JDBC`
An HTTP server built directly on Java sockets, with no web framework.
- Request parsing, routing, response serialization and HTML template rendering
- Session-based authentication with cookies, login and registration flows, and protected routes
- PostgreSQL access through JDBC with parameterized queries

### 🐚 [Custom Unix Shell](https://github.com/Skiddle2306/customShell) · `C`
A small Unix shell.
- Runs commands with multi-stage pipelines, `<` `>` `2>` redirection and background jobs
- Built on `fork()`, `execvp()`, `pipe()` and `dup2()`, managing file descriptors directly

### 🫐 [Blueberry OS](https://github.com/Skiddle2306/Blueberry-Operating-System) · `C` `x86 Assembly` *(in progress)*
A hobby operating system I'm building one milestone at a time, with a document for each step.
- Cross-compiled i686 kernel booted through GRUB and Multiboot, with a VGA text driver
- Make-based build with QEMU and GDB debugging; next up are the GDT, interrupts and paging

---

## 📈 GitHub Stats

![Ayush's GitHub stats](https://github-readme-stats.vercel.app/api?username=Skiddle2306&show_icons=true&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Skiddle2306&layout=compact&hide_border=true)
