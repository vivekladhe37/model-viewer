# Forge Model Viewer

A web-based application for interactively viewing 3D models using Autodesk Forge Viewer. Select different models to visualize directly in your browser—no plugins required!

---

## ✨ Features

- **Autodesk Forge Integration:** Renders 3D models using the robust Forge Viewer API.
- **Multiple Model Selection:** Choose from a list of pre-configured models.
- **Real-time Model Loading:** Seamless switching between models.
- **Responsive UI:** Adapts to different screen sizes.
- **Authentication Handling:** Automatically fetches authentication tokens for API access.
- **Error Handling:** Alerts and logs for common failure cases.

---

## 🏗 How It Works

- On load, the app authenticates via Autodesk’s OAuth API to obtain a secure access token.
- Model URNs are pre-populated and displayed in a dropdown.
- When a model is selected, Autodesk’s JavaScript viewer loads and renders the geometry in the UI.
- Switching models updates the viewer in real-time without refreshing the page.

---

## 🛠️ Technologies & Skills Showcased

- **HTML & JavaScript**: Core scaffolding and interactivity.
- **Autodesk Forge Viewer**: For advanced 3D rendering in the browser.
- **OAuth Authentication**: Secure access to Autodesk APIs using client credentials flow.
- **API Integration**: Handling HTTP requests and dynamic token retrieval.
- **DOM Manipulation**: Programmatically handling select elements and event listeners.
- **UI/UX**: Clean, full-window viewer and simple controls.
- **Error Handling & Debugging**: Console logging for troubleshooting.

---

## 📝 Getting Started

> **Note:** You must have valid Autodesk Forge credentials. The credentials in the provided code are publicly visible; **for real deployments, never expose client secrets in client-side code**.

1. **Clone the repository:**
   ```sh
   git clone https://github.com/vivekladhe37/model-viewer.git
   cd model-viewer
   ```

2. **Open index.html in your browser.**
   
   The viewer will auto-fetch a token and present you with a dropdown to choose between models.

---

## 🚧 Security Warning

- **Exposed Credentials:** The Autodesk `client_id` and `client_secret` in `index.html` are public. In production, always generate tokens on a secure server and never expose secrets in client-side code.

---

## 🏆 What I Learned

- Integrating commercial 3D APIs into web projects.
- Handling authentication flows in JavaScript.
- Managing model data and rendering logic.
- Best practices for secure API usage awareness.

---

## 🧩 Challenges & Solutions

- **Secure Token Handling:** (Currently for demonstration only; production should use a backend-proxy for tokens.)
- **Model URN Management:** Learning to prepare and manage multiple model sources.
- **Viewer Initialization and Error Handling:** Ensuring graceful failure if Autodesk Forge or WebGL aren’t supported.

---

## 🚦 Future Improvements

- Move token generation to a secure backend.
- Add drag-and-drop or file upload for custom user models.
- Visual theming and UI improvements.
- Add additional viewer controls (screenshot, section, explode, etc.).
- Persist recently viewed models.

---

## 👋 About Me

**Author:** [Vivek Ladhe](https://github.com/vivekladhe37)

---
