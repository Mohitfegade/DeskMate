# DeskMate

> An AI-powered desktop productivity assistant that understands *what* you're working on—not just *which application* you're using.

---

## The Problem

Most productivity tools rely on application-level blocking.

For example:

- YouTube = Distracting
- Chrome = Distracting

But that's not how real work happens.

A software engineer may watch a YouTube tutorial for two hours.
A designer may use Pinterest for inspiration.
A student may read documentation in Chrome.

The application isn't the problem.

The **activity** is.

DeskMate is designed to understand user activity using local AI instead of relying on application names.

---

## Why I Built This

I'm a Computer Science student preparing for software engineering internships.

Instead of building another CRUD web application, I wanted to challenge myself with desktop development, operating system interaction, and local AI integration.

This project is my way of learning:

- Desktop application architecture
- Electron
- IPC communication
- Local AI inference
- Performance optimization
- Software design

Everything is being built in public from scratch.

---

# Architecture

```
                    React UI
                        │
                        ▼
                Preload Script
                        │
                        ▼
                 Electron IPC
                        │
                        ▼
                 Main Process
                        │
      ┌─────────────────┴─────────────────┐
      │                                   │
Screenshot Manager               AI Analyzer
      │                                   │
      └─────────────────┬─────────────────┘
                        │
                        ▼
               Productivity Engine
                        │
                        ▼
                    Dashboard
```

---

# Current Features

- ✅ Electron + React project setup
- ✅ Secure preload architecture
- ✅ Modern project structure

---

# Planned Features

### Productivity Monitoring

- Automatic screenshot capture
- Configurable monitoring interval
- Pause / Resume monitoring

### Local AI

- Offline vision model
- Task-aware productivity analysis
- Context-aware decision making

### Desktop Experience

- Always-on-top floating widget
- Auto start on boot
- System tray controls

### Analytics

- Daily productivity reports
- Weekly trends
- Focus score
- Activity timeline

---

# Design Decisions

## Why Electron?

I chose Electron because it provides access to operating system APIs while allowing me to build the interface using React.

The application requires:

- Screenshot capture
- System tray integration
- Always-on-top windows
- Auto start
- Local AI execution

These capabilities are not available in a standard web browser.

---

## Why Local AI?

Privacy.

No screenshots leave the user's computer.

Everything is processed locally.

---

## Project Status

🚧 Active Development

### Roadmap

- [x] Project initialization
- [x] Electron architecture
- [ ] Custom DeskMate interface
- [ ] IPC communication
- [ ] Screenshot engine
- [ ] Local AI integration
- [ ] Floating assistant
- [ ] Analytics dashboard
- [ ] Windows installer

---

# Tech Stack

### Frontend

- React
- TypeScript
- Vite

### Desktop

- Electron

### Planned

- Local Vision Language Model
- SQLite
- Electron Store

---

# Repository Structure

```
electron/
├── main
├── preload

src/
├── components
├── pages
├── hooks

assets/
```

---

# Development Philosophy

My goal isn't just to build a working application.

I'm documenting the engineering decisions, architecture, and trade-offs throughout development to improve my understanding of desktop software engineering.

---
## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---
Built by **Mohit Fegade**