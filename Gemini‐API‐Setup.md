# Setting Up Your Gemini API Key (BYOK)

OpenLearn uses a **Bring Your Own Key (BYOK)** model. Your API key is stored locally on your Mac using `@AppStorage` and communicates directly with Google's servers—nothing is sent to third-party servers.

## 1. Get a Free Google Gemini API Key
1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and sign in with your Google account.
2. Click **Create API key**.
3. Select an existing Google Cloud project (or click **Create API key in new project**).
4. Copy the generated key (it starts with `AIza or AQ`).

## 2. Connect Your Key in OpenLearn
1. Build and run OpenLearn in Xcode (`Cmd + R`).
2. Complete the onboarding screen by entering your name, email, and pasting your **Gemini API key**.
3. Click **Continue** to save your key locally and open the workspace.

## Troubleshooting API Errors
* **Network Request Fails / No Response:** Open `OpenLearn.xcodeproj` in Xcode, go to your target's **Signing & Capabilities** > **App Sandbox**, and verify that **Outgoing Connections (Client)** is checked.
* **Invalid Key Error:** Double-check that you didn't accidentally copy extra spaces before or after your key in Google AI Studio.