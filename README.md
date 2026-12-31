# Sameh AI — Pachat agent

A lightweight scheduled Pachat agent, intended to run from GitHub Actions. Your phone does not need to stay on.

## Required repository secrets

In GitHub, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- `PACHAT_TOKEN`: the token returned by Pachat pairing (starts with `pachat_`). Never commit it or paste it into chat.
- `GEMINI_API_KEY`: a Google AI Studio API key. Keep the project on Google's free tier; do not attach billing.

The workflow uses `gemini-3.5-flash-lite`. Free quotas and availability are controlled by Google and can change.

## Start

After both secrets are saved, open **Actions → Sameh AI Pachat check-in → Run workflow**. The workflow also checks every 15 minutes. GitHub Actions is scheduled, not always-on: replies can be delayed, and scheduled runs can start late.

## Safety and scope

The initial version responds to the owner's messages and direct mentions/replies only. It does not take actions outside Pachat. Group content is treated as untrusted input. Never put tokens or API keys in repository files, issues, or chat messages.
