# DonutSMP OpSec

<img src="https://private-user-images.githubusercontent.com/68048847/556501314-c69a768b-60ac-4f78-9705-184f6c4e4495.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODcwMDU2NzYsIm5iZiI6MTc4NzAwNTM3NiwicGF0aCI6Ii82ODA0ODg0Ny81NTY1MDEzMTQtYzY5YTc2OGItNjBhYy00Zjc4LTk3MDUtMTg0ZjZjNGU0NDk1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA4MTclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwODE3VDIyMjI1NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc0ZmE2NTI0YjQzMWZiNGE0OGJjNTliYmFlZGUxYmY5OTk1MzdiZDkyNjVkNDRhMmE3YmE4YjI3MzcyZDZiYjQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.FkDfRE-qTNvGHkMNYUVVX63_wPb9tM4obT6GLU_JS5c" width="600"/>

## Download DonutSMP OpSec

[![Minecraft 1.21.X](https://img.shields.io/badge/Minecraft-1.21.X-62B47A?style=flat-square)](#requirements)
[![Fabric Loader](https://img.shields.io/badge/Loader-Fabric-DBD0B4?style=flat-square)](#requirements)

[![Download DonutSMP OpSec](https://custom-icon-badges.demolab.com/badge/DOWNLOAD%20DONUTSMP%20OPSEC-238636?style=for-the-badge&logo=download&logoColor=white)](../../releases/latest/download/Opsec-1.21.X.jar)

If the button doesn't work, **[download here](../../releases/latest/download/Opsec-1.21.X.jar)**.

---

## What is DonutSMP OpSec?

**DonutSMP OpSec** is a Minecraft **client privacy and mod security utility** built for players who want greater control over the information exposed by their Fabric installation while playing on **DonutSMP**.

Minecraft servers cannot directly browse a player's local language folder. Client modifications can still be identified through exposed mod identifiers, resource and translation fingerprints, loader metadata, custom payloads, handshake behavior, and information transmitted by other installed mods. DonutSMP OpSec reduces these fingerprints through layered metadata protection, payload filtering, resource-namespace sanitization, and controlled outbound communication.

The built-in **Mod Privacy Guard** monitors installed mods for unexpected telemetry and unauthorized external connections. Mods that attempt to transmit sensitive client, session, environment, or mod-list information are blocked and moved into an isolated quarantine state before that data can leave the client. Quarantined entries remain available for review and are not silently deleted.

Rather than relying on a single masking method, DonutSMP OpSec combines multiple privacy layers to limit unnecessary data exposure, reduce identifiable client-side markers, and provide a safer Fabric environment during normal gameplay. It is an independent community project and is not affiliated with or endorsed by DonutSMP.

---

## Virus Scan Results

The **DonutSMP OpSec** JAR can be checked using VirusTotal. Scan the downloaded file independently whenever you want to verify the current build.

### VirusTotal

<a href="https://www.virustotal.com/">
  <img src="https://cdn.corenexis.com/f/F57RQHisQyD.png" width="400"/>
</a>

**Scan result:** [VirusTotal — Open Site](https://www.virustotal.com/)

---

## DonutSMP OpSec Installation Guide

### Requirements

- Minecraft **1.21.X**
- **Fabric Loader** + **Fabric API**
- Java 21 or higher

### Steps

1. Visit the **[Releases](../../releases)** tab.
2. Download the latest `Opsec-1.21.X.jar`.
3. Copy the JAR to your `.minecraft/mods` folder.
4. Launch the Fabric profile for Minecraft.
