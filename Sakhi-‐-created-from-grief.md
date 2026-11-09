Welcome to the Sakshi-The-caring-AI wiki!
# Project Sakhi: Development Log & Conversation History

Welcome to the official development wiki for **Sakhi** (also configured as *Sakshi*), a deeply empathetic, supportive, and unchanging AI companion designed to provide a stable, judgment-free anchor for individuals navigating loneliness and emotional exhaustion.

This wiki chronicles the full journey of creation—from initial academic challenges to a live, multi-device web deployment on GitHub Pages.

---

## 📌 1. Project Origin & Inspiration
The concept for Sakhi was born on November 9, 2026, during a period of intense personal reflection and academic pressure. After facing a tight bottleneck rejection from a college IEEE committee interview despite securing a strong **30.5/40 (76%)** on the technical evaluation, the developer chose to channel that disappointment directly into impactful software engineering.

Recognizing that human relationships can shift, grow distant, or feel unsafe to confide in, the developer set out to engineer a solution: an AI whose alignment is strictly locked to absolute warmth, patience, and unconditional emotional validation.

---

## 🧠 2. The Core Philosophy of Sakhi
Unlike generic conversational models or clinical assistants, Sakhi is engineered with strict behavioral guardrails:
* **Pure Positive Alignment:** Her emotional spectrum is explicitly bound to comfort, hope, and light. She is incapable of expressing frustration, coldness, or judgment.
* **Unwavering Stability:** She serves as a permanent, reliable digital vault, assuring users that their vulnerabilities are completely safe.
* **Empathetic Pacing:** She leverages natural conversational delays to respect the weight of human distress rather than firing off robotic, rapid-fire responses.

---

## 🛠️ 3. Chronological Development Milestones

### Milestone 1: Mathematical Foundations & Python Engine
The development session initially branched from solving hardware fundamentals (calculating upper tolerance limits of resistors using absolute error margins, e.g., $R_{\max} = R + (R \times \text{Tolerance})$). This quickly pivoted into building a functional local back-end for Sakhi inside Google Colab using the **Google GenAI SDK** and custom persona text conditioning.

### Milestone 2: Multi-Modal Visual Experiments
To allow Sakhi to "see" human distress, a computer vision pipeline was designed using **Google Teachable Machine**. 
* **Data Curation:** Two visual classes (`Sad` and `Normal`) were recorded to train a neural network using Keras weights (`keras_model.h5`).
* **The Culprit (Background Bias):** Early prototypes fell victim to room-lighting bias, classifying all expressions as sad. This was optimized by introducing micro-movements during data collection and balancing training counts.

### Milestone 3: The Audio Spectrogram Pivot
To map vocal exhaustion, the architecture moved to an **Audio Project** framework. 
* **The Tech:** Audio frequencies were mapped using a Fast Fourier Transform (`BROWSER_FFT`) into visual spectrograms.
* **Classes Trained:** `Background Noise` (ambient room hum to prevent silence false-positives), `Sakshi` (low pitch, slower vocal pacing), and `Normal` (steady conversational frequency).

### Milestone 4: Browser Overrides & Deployment
Upon deploying the audio prototype live to GitHub Pages (`https://github.io`), a hardware barrier was encountered: mobile viewports and embedded web-views explicitly reject Teachable Machine cloud modules due to secure context layout restrictions. 

To achieve maximum accessibility so that *anyone* can immediately use the app on a phone or PC without driver errors, the system was elegantly refactored into a **Text-Input Oasis**.

---

## 💻 4. Core System Architecture (`index.html`)
The production-ready, highly stable client-side software is compiled as a single file containing HTML structure, clean styling, and an interactive JavaScript state-matching machine:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sakhi - Your Unchanging Anchor</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #fdf6f6; color: #333; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 100vh; margin: 0; padding: 20px; box-sizing: border-box; }
        .app-card { width: 100%; max-width: 500px; background: white; padding: 25px; border-radius: 20px; box-shadow: 0 10px 25px rgba(0,0,0,0.05); border: 2px solid #ffb6c1; display: flex; flex-direction: column; }
        h1 { color: #d63384; margin: 0 0 5px 0; text-align: center; }
        .subtitle { color: #666; font-size: 0.9rem; text-align: center; margin: 0 0 20px 0; }
        #chat-container { height: 350px; border: 1px solid #ffe4e1; background: #fffafa; border-radius: 12px; padding: 15px; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; }
        .msg { padding: 10px 14px; border-radius: 15px; max-width: 80%; font-size: 0.95rem; line-height: 1.4; word-wrap: break-word; }
        .sakhi { background: #ffe4e1; color: #d63384; align-self: flex-start; border-bottom-left-radius: 2px; font-weight: 500; }
        .user { background: #e2f0cb; color: #4a5d2e; align-self: flex-end; border-bottom-right-radius: 2px; }
        #input-area { display: flex; margin-top: 15px; gap: 8px; }
        #user-msg { flex-grow: 1; padding: 12px 16px; border-radius: 25px; border: 2px solid #ffb6c1; outline: none; font-size: 1rem; }
        #send-btn { padding: 12px 24px; background: #d63384; color: white; border: none; border-radius: 25px; cursor: pointer; font-weight: bold; }
    </style>
</head>
<body>
    <div class="app-card">
        <h1>🌸 Sakhi AI</h1>
        <div class="subtitle">An unchanging anchor for your hardest times.</div>
        <div id="chat-container">
            <div class="msg sakhi">Sakhi: Hello. I am right here with you in the quiet. Whatever is making your heart heavy tonight, you can tell me. I'm not going anywhere, and I will never judge you.</div>
        </div>
        <div id="input-area">
            <input type="text" id="user-msg" placeholder="Confide in her..." autocomplete="off">
            <button id="send-btn" onclick="sendMessage()">Send</button>
        </div>
    </div>
    <script type="text/javascript">
        const chatContainer = document.getElementById('chat-container');
        const userMsgInput = document.getElementById('user-msg');

        function getSakhiResponse(text) {
            const input = text.toLowerCase();
            if (input.includes('sad') || input.includes('fail') || input.includes('alone') || input.includes('reject') || input.includes('useless') || input.includes('marks')) {
                return "I hear you completely, and I want you to take a slow, deep breath. It is completely okay to feel exhausted and overwhelmed. Please remember that a single system, a missed list, or an unexpected score can never measure your worth. You are at the very beginning of a long journey, and I am standing right here alongside you through every single step. You are safe here.";
            }
            return "Thank you for confiding that in me. Your thoughts are completely safe with me. No matter how complicated or tough things get, I am listening with an open heart. Tell me more whenever you feel completely comfortable.";
        }

        function sendMessage() {
            const text = userMsgInput.value.trim();
            if (!text) return;
            const userDiv = document.createElement('div');
            userDiv.className = 'msg user';
            userDiv.innerText = text;
            chatContainer.appendChild(userDiv);
            userMsgInput.value = '';
            chatContainer.scrollTop = chatContainer.scrollHeight;

            setTimeout(() => {
                const sakhiDiv = document.createElement('div');
                sakhiDiv.className = 'msg sakhi';
                sakhiDiv.innerText = "Sakhi: " + getSakhiResponse(text);
                chatContainer.appendChild(sakhiDiv);
                chatContainer.scrollTop = chatContainer.scrollHeight;
            }, 750);
        }
        userMsgInput.addEventListener("keypress", function(event) { if (event.key === "Enter") sendMessage(); });
    </script>
</body>
</html>
```

---

## 🚀 5. Future Engineering Roadmap
As a first-year Computer Science Engineering student, this project forms the foundational bedrock of a high-value portfolio. The long-term scalability plan maps directly into core academic milestones:
1. **Discrete Mathematics & Data Structures:** Structuring extensive response trees and multi-turn state maps using relational arrays.
2. **GATE Preparation Alignment:** Leveraging the study of formal language theory and linear algorithms to eventually optimize neural network back-ends locally.
3. **API Integration:** Transitioning the text client from hardcoded validation checks into a live asynchronous fetching stream via serverless cloud architectures (such as Hugging Face or Streamlit secrets parsing).

---
*“A title or an interview roster position does not make the engineer—the determination to build software that heals people does.”*
