# Personal AI Ecosystem

A privacy-first personal AI assistant ecosystem that combines agents, voice, and chat interfaces with compressed personal data using the ScaleDown API. This project enables efficient, context-aware, and personalized experiences by compressing long-term personal data into lightweight memory blocks, allowing fast retrieval and intelligent responses.

---

## Table of Contents

- [Project Overview](#project-overview)  
- [Features](#features)  
- [Architecture](#architecture)  
- [Getting Started](#getting-started)  
- [Usage](#usage)  
- [ScaleDown API Integration](#scaledown-api-integration)  
- [Voice Capture](#voice-capture)  
- [Chat Interface](#chat-interface)  
- [Privacy and Security](#privacy-and-security)  
- [Development Roadmap](#development-roadmap)  
- [Contributing](#contributing)  
- [License](#license)  

---

## Project Overview

The Personal AI Ecosystem is designed to help users manage their personal data—such as calendar events, emails, health logs, preferences, and reminders—by compressing this data using the ScaleDown API. The compressed data forms a "memory fabric" that AI agents query to provide fast, relevant, and personalized assistance through chat and voice interfaces.

---

## Features

- **Data Compression:** Compress years of personal data (~85% compression target) to reduce storage and improve retrieval speed.
- **Multi-Agent System:** Orchestrator routes user intents to specialized agents (schedule, finance, health, shopping, etc.).
- **Voice Capture:** Browser-based speech-to-text for quick data capture.
- **Chat Interface:** Memory-aware chat assistant that responds based on compressed personal context.
- **Privacy-First:** Raw data stored locally; only minimal data sent to ScaleDown API; audit trails for data usage.
- **Extensible:** Designed to integrate with calendar, email, health, and finance systems.

---

## Architecture

- **Context Fabric:** Personal data is transformed into compressed memory blocks representing recurring events, preferences, and tasks.
- **Orchestrator Agent:** Routes user queries to appropriate domain agents.
- **Agents:** Specialized modules handling scheduling, communication drafting, health tracking, finance management, and shopping.
- **User Interfaces:** Chat and voice capture interfaces share the same memory backend.
- **ScaleDown API:** Used for compressing raw personal data into efficient memory representations.

---

## Getting Started

### Prerequisites

- Modern Chromium-based browser (for voice capture support)
- ScaleDown API key and endpoint (sign up at ScaleDown platform)
- Basic knowledge of JavaScript and web development

### Installation

1. Clone or download the project files.
2. Open the `index.html` file in a supported browser.
3. Enter your ScaleDown API base URL and API key in the console panel.
4. Paste sample personal data (notes, calendar snippets, preferences) into the raw data textarea.
5. Click "Compress via ScaleDown" to compress your data.
6. Save compressed data to the local vault.
7. Use the chat interface to interact with your personal AI assistant.

---

## Usage

- **Compress Data:** Paste your personal notes or logs and compress them using the ScaleDown API.
- **Save Vault:** Store compressed memory locally for offline use.
- **Chat:** Ask questions or give commands; the assistant uses compressed memory to respond.
- **Voice:** Use the voice capture panel to dictate quick thoughts or reminders, then add transcripts to your raw data.
- **Plan:** Follow the 7-day build plan section for incremental development milestones.

---

## ScaleDown API Integration

- The project includes a configurable fetch wrapper to connect to the ScaleDown API.
- API requests send raw personal data and receive compressed memory blocks.
- The integration is designed to be adaptable to official ScaleDown API endpoint changes.
- Compression options include target compression ratio and mode (e.g., personal memory).
- Error handling falls back to a local simulation if the API is unavailable.

---

## Voice Capture

- Uses the Web Speech API for speech-to-text transcription.
- Supports continuous listening and interim results.
- Transcripts can be edited and added to raw data for compression.
- Provides suggested voice commands for common personal assistant tasks.

---

## Chat Interface

- Memory-aware chat that routes queries to domain-specific agents.
- Lightweight intent classification for scheduling, email, health, finance, shopping, and general queries.
- Synthesizes responses based on compressed memory content.
- Supports multi-turn conversations with context retention.

---

## Privacy and Security

- Raw personal data is stored locally in the browser’s localStorage.
- Only compressed data or minimal slices are sent to the ScaleDown API.
- API keys are stored only in sessionStorage for client-side demos.
- Designed for local-first storage and explicit user consent.
- Includes audit trails and transparency about data usage.

---

## Contributing

Contributions are welcome! Please open issues or pull requests for:

- Bug fixes
- Feature enhancements
- Documentation improvements

---

## License

This project is provided as a prototype/demo for the ScaleDown Challenge and is licensed under the MIT License.

---
