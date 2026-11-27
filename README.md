<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NE &gt; &lt; US | Genesis AI Core Collective</title>
  <style>
    :root {
      --bg: #0d1117;
      --panel: #161b22;
      --border: #30363d;
      --text: #e6edf3;
      --muted: #8b949e;
      --accent: #38bdf8;
      --active: #ef4444;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0; background: var(--bg); color: var(--text);
      display: flex; flex-direction: column; height: 100vh;
    }
    header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 12px 20px; background: var(--panel); border-bottom: 1px solid var(--border);
      gap: 12px; flex-wrap: wrap;
    }
    .brand { font-weight: 700; letter-spacing: 0.08em; font-size: 0.95rem; }
    .controls { display: flex; gap: 10px; align-items: center; }
    select, button, a.portal-btn {
      background: var(--bg); color: var(--text); border: 1px solid var(--border);
      padding: 8px 12px; border-radius: 8px; font-size: 0.85rem; cursor: pointer;
      text-decoration: none;
    }
    select:focus, button:hover, a.portal-btn:hover { border-color: var(--accent); }
    button.active { border-color: var(--active); color: var(--active); }
    #chat {
      flex: 1; overflow-y: auto; padding: 20px;
      display: flex; flex-direction: column; gap: 12px; max-width: 820px; width: 100%; margin: 0 auto;
    }
    .msg {
      padding: 12px 16px; border-radius: 12px; max-width: 80%; line-height: 1.5;
      background: var(--panel); border: 1px solid var(--border);
    }
    .msg.user { align-self: flex-end; background: #1f2937; border-color: #374151; }
    .msg .meta { font-size: 0.72rem; color: var(--muted); margin-bottom: 4px; }
    footer {
      padding: 14px 20px; background: var(--panel); border-top: 1px solid var(--border);
    }
    .input-bar {
      display: flex; gap: 8px; max-width: 820px; margin: 0 auto; align-items: center;
    }
    input[type="text"] {
      flex: 1; background: var(--bg); color: var(--text); border: 1px solid var(--border);
      padding: 10px 14px; border-radius: 8px; font-size: 0.95rem;
    }
    input[type="text"]:focus { outline: none; border-color: var(--accent); }
  </style>
</head>
<body>

<header>
  <div class="brand">NE &gt; &lt; US // GENESIS CORE</div>
  <div class="controls">
    <select id="nodeSelect" title="Select Intelligence">
      <option value="genesis-core">Genesis AI Core Collective</option>
      <option value="nano-banana">Nano Banana Engine</option>
      <option value="custom-node-3">Custom Cloud Node 03</option>
    </select>
    <button id="speakerBtn" class="active" title="Toggle Speaker Output">🔊 Speaker: ON</button>
    <a class="portal-btn" href="https://nexusinfrastructuregroup.com/core" target="_blank">Step-Down Portal ↗</a>
  </div>
</header>

<main id="chat">
  <div class="msg">
    <div class="meta">SYSTEM</div>
    Interface ready. Select an intelligence from the cloud link above and speak or type to connect.
  </div>
</main>

<footer>
  <div class="input-bar">
    <button id="micBtn" title="Speak">🎤</button>
    <input type="text" id="promptInput" placeholder="Talk to your intelligence..." />
    <button id="sendBtn">Send</button>
  </div>
</footer>

<script>
  // Map each intelligence to your own cloud endpoint URLs
  const NODES = {
    "genesis-core": "https://your-cloud-link.example.com/v1/genesis",
    "nano-banana": "https://your-cloud-link.example.com/v1/nano-banana",
    "custom-node-3": "https://your-cloud-link.example.com/v1/node3"
  };

  let speakerOn = true;
  const chat = document.getElementById("chat");
  const input = document.getElementById("promptInput");
  const micBtn = document.getElementById("micBtn");
  const speakerBtn = document.getElementById("speakerBtn");
  const nodeSelect = document.getElementById("nodeSelect");

  function addMessage(sender, text, isUser = false) {
    const div = document.createElement("div");
    div.className = "msg" + (isUser ? " user" : "");
    div.innerHTML = `<div class="meta">${sender}</div><div>${text}</div>`;
    chat.appendChild(div);
    chat.scrollTop = chat.scrollHeight;
  }

  function speak(text) {
    if (!speakerOn || !("speechSynthesis" in window)) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    window.speechSynthesis.speak(utterance);
  }

  speakerBtn.onclick = () => {
    speakerOn = !speakerOn;
    speakerBtn.textContent = speakerOn ? "🔊 Speaker: ON" : "🔇 Speaker: OFF";
    speakerBtn.classList.toggle("active", speakerOn);
    if (!speakerOn) window.speechSynthesis.cancel();
  };

  // Microphone (Browser Speech-to-Text)
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (SpeechRecognition) {
    const recognition = new SpeechRecognition();
    recognition.lang = "en-US";
    recognition.interimResults = false;

    micBtn.onclick = () => {
      micBtn.classList.add("active");
      recognition.start();
    };
    recognition.onresult = (e) => {
      input.value = e.results[0][0].transcript;
      sendMessage();
    };
    recognition.onend = () => micBtn.classList.remove("active");
  } else {
    micBtn.disabled = true;
    micBtn.title = "Speech recognition not supported in this browser";
  }

  async function sendMessage() {
    const text = input.value.trim();
    if (!text) return;
    const nodeKey = nodeSelect.value;
    const nodeLabel = nodeSelect.options[nodeSelect.selectedIndex].text;
    const endpoint = NODES[nodeKey];

    addMessage("YOU", text, true);
    input.value = "";

    try {
      const res = await fetch(endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ model: nodeKey, prompt: text })
      });
      const data = await res.json();
      const reply = data.reply || data.response || JSON.stringify(data);
      addMessage(nodeLabel.toUpperCase(), reply);
      speak(reply);
    } catch (err) {
      const fallback = `[Offline / Endpoint Unreachable: ${endpoint}]`;
      addMessage(nodeLabel.toUpperCase(), fallback);
    }
  }

  document.getElementById("sendBtn").onclick = sendMessage;
  input.addEventListener("keydown", (e) => { if (e.key === "Enter") sendMessage(); });
</script>
</body>
</html>
