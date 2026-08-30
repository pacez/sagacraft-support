# SagaCraft — Support & Privacy Policy

**Languages:** English · [简体中文](https://github.com/pacez/sagacraft-support/blob/main/README.zh-Hans.md) · [日本語](https://github.com/pacez/sagacraft-support/blob/main/README.ja.md) · [한국어](https://github.com/pacez/sagacraft-support/blob/main/README.ko.md)

---

## About SagaCraft

SagaCraft is an AI-powered interactive story app for language practice. You pick a story world ("script"), then talk with AI characters in your target language — by text or voice — and the adventure unfolds based on what you say. SagaCraft uses a **BYOK (Bring Your Own Key)** model: you connect your own AI provider account, and the app talks directly to the provider you configure.

- **Supported platforms:** iOS 17.0 or later (iPhone & iPad)
- **Interface languages:** English, 简体中文, 日本語, 한국어
- **Supported AI providers:** OpenAI, DeepSeek, OpenRouter, Groq, and any custom OpenAI-compatible endpoint (including local servers such as Ollama)

---

## Technical Support

### Contact

The fastest way to get help is to open an issue on GitHub:

- **Support / bug reports:** <https://github.com/pacez/sagacraft-support/issues>

When reporting a problem, please include: your device model, iOS version, SagaCraft version, the AI provider you configured, and the steps to reproduce the issue. **Never include your API key** in an issue.

### Frequently Asked Questions

**How do I set up an AI model?**
Go to **Settings → Model**, pick a provider, then enter the three required fields: **Base URL**, **Model ID**, and **API Key**. For built-in providers the Base URL is pre-filled with the recommended value, and you can edit it (e.g. to use a proxy). For a custom provider you must enter all three fields yourself.

**Where do I get an API key?**
From your AI provider's developer console — e.g. OpenAI (platform.openai.com), DeepSeek (platform.deepseek.com), OpenRouter (openrouter.ai), or Groq (console.groq.com). Keys are issued and billed by the provider, not by SagaCraft.

**Is there a free trial?**
Yes. SagaCraft offers a **7-day free trial** that unlocks Pro features. After the trial ends, previously unlocked Pro features require a purchase.

**What does Pro include?**
Pro is a one-time in-app purchase that unlocks all advanced models and Pro features permanently, with no subscription.

**How do I restore my purchase?**
Use the **Restore Purchases** option on the purchase screen, or go to **Settings** and restore from there. Make sure you are signed in with the same Apple ID used for the original purchase.

**Voice input is not working.**
SagaCraft needs both **Microphone** and **Speech Recognition** permissions. Check **iOS Settings → SagaCraft** and enable both. Voice input uses Apple's Speech framework and works best with a stable network connection.

**Where is my data stored? Can I back it up?**
All adventures and conversations are stored locally on your device. You can export any adventure as an **EPUB or HTML** file from the app and share or archive it wherever you like. Deleting the app deletes all local data.

**Which languages can I practice?**
The app interface and your learning language can be set independently during onboarding or later in **Settings**. The AI adapts to the learning language you choose.

---

## Privacy Policy

**Last updated: August 29, 2026**

SagaCraft ("the app") is built with a privacy-first, local-first design. This policy explains what data is involved, where it goes, and who can see it.

### 1. Data We Do Not Collect

- No account or registration is required.
- No analytics, no usage tracking, no advertising SDKs.
- We operate **no servers** and receive **none of your data**.

### 2. Data Stored Locally on Your Device

The following data never leaves your device except as described in Sections 3 and 4:

- Your adventures, conversations, and story content (stored in the app's local database).
- Your preferences (interface language, learning language, model configuration).
- Your Pro purchase status.

You can delete this data at any time by deleting the app.

### 3. API Keys and Third-Party AI Providers (BYOK)

- Your API keys are stored exclusively in the **iOS Keychain**, protected by the operating system. They are never written to plain-text storage and never sent anywhere except to the provider endpoint you configured.
- When you chat in an adventure, the conversation content is sent **directly from your device to the AI provider you chose** (OpenAI, DeepSeek, OpenRouter, Groq, or your custom endpoint) over HTTPS, solely to generate responses.
- We do not proxy, inspect, or store these requests. Your use of a provider is subject to that provider's own privacy policy and terms. You can point the app at a self-hosted endpoint (e.g. a local Ollama server) to keep all conversation data entirely within your own infrastructure.

### 4. Voice Input

- Voice input uses Apple's **Speech** framework. Audio is processed by Apple's speech recognition service (on-device where supported, otherwise via Apple's servers, subject to Apple's privacy policy).
- The resulting text becomes part of your conversation and is handled exactly like typed text (Sections 2 and 3).
- Microphone and Speech Recognition permissions are requested only when you first use voice input and can be revoked at any time in iOS Settings.

### 5. Purchases

Purchases and the free trial are processed entirely by **Apple (App Store / StoreKit)**. We never see or store your Apple ID, payment method, or transaction details. The app only receives a confirmation of your entitlement status from Apple's systems.

### 6. Data Sharing

We share nothing, because we collect nothing. The only network communication the app performs is:

1. Requests to the AI provider endpoint **you configured**, using **your** API key.
2. Communication with Apple's App Store for purchase validation.
3. Speech recognition via Apple's Speech framework (voice input only).

### 7. Children's Privacy

The app is not directed at children under 13. Because the app sends conversation content to third-party AI providers under the user's own account, parents and guardians should supervise use by minors.

### 8. Changes to This Policy

If this policy changes, the updated version will be published in this repository with a revised "Last updated" date. Continued use of the app after a change constitutes acceptance of the updated policy.

### 9. Contact

For privacy questions or requests, open an issue at <https://github.com/pacez/sagacraft-support/issues>.
