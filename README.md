# Astu-Grade9-AI.
ASTU Grade 9 Smart Learning AI

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ASTU Grade 9 AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f6fb;
  color: #172033;
}

header {
  background: #123b70;
  color: white;
  padding: 22px;
  text-align: center;
}

header h1 {
  margin: 0;
}

header p {
  margin-bottom: 0;
}

.container {
  max-width: 750px;
  margin: 25px auto;
  padding: 15px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 3px 12px #0001;
  margin-bottom: 20px;
}

.subjects {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.subject {
  padding: 17px;
  border: 1px solid #dce3ef;
  border-radius: 10px;
  background: #fff;
  font-size: 16px;
  cursor: pointer;
}

.subject:hover {
  background: #eaf2ff;
}

#chat {
  height: 280px;
  overflow-y: auto;
  padding: 12px;
  background: #f5f7fb;
  border-radius: 10px;
  margin-bottom: 15px;
}

.message {
  padding: 12px;
  border-radius: 10px;
  margin: 10px 0;
  line-height: 1.5;
  white-space: pre-wrap;
}

.user {
  background: #dceaff;
  margin-left: 20px;
}

.bot {
  background: white;
  margin-right: 20px;
}

.input-area {
  display: flex;
  gap: 8px;
}

input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border: 1px solid #ccd4e0;
  border-radius: 9px;
  font-size: 16px;
}

button {
  border: none;
  border-radius: 9px;
  background: #1765bd;
  color: white;
  padding: 13px 18px;
  cursor: pointer;
}

footer {
  text-align: center;
  padding: 20px;
  color: #667085;
}
</style>
</head>

<body>

<header>
  <h1>🎓 ASTU GRADE 9 AI</h1>
  <p>Your Smart Learning Assistant</p>
</header>

<div class="container">

  <div class="card">
    <h2>Welcome, Student! 👋</h2>
    <p>Learn, ask questions and improve your knowledge.</p>
  </div>

  <div class="card">
    <h2>📚 Select Your Subject</h2>

    <div class="subjects">
      <button class="subject" onclick="selectSubject('Mathematics')">📐 Mathematics</button>
      <button class="subject" onclick="selectSubject('Physics')">⚡ Physics</button>
      <button class="subject" onclick="selectSubject('Biology')">🧬 Biology</button>
      <button class="subject" onclick="selectSubject('Chemistry')">🧪 Chemistry</button>
      <button class="subject" onclick="selectSubject('English')">📖 English</button>
      <button class="subject" onclick="selectSubject('Geography')">🌍 Geography</button>
      <button class="subject" onclick="selectSubject('History')">🏛️ History</button>
      <button class="subject" onclick="selectSubject('Economics')">💰 Economics</button>
    </div>
  </div>

  <div class="card">
    <h2>🤖 Ask ASTU AI</h2>

    <div id="chat">
      <div class="message bot">
        Hello! Welcome to ASTU Grade 9 AI.

        Select a subject or type your question.
      </div>
    </div>

    <div class="input-area">
      <input id="question"
        type="text"
        placeholder="Ask your question..."
        onkeydown="if(event.key==='Enter') sendMessage()">

      <button onclick="sendMessage()">Send</button>
    </div>
  </div>

</div>

<footer>
  ASTU GRADE 9 AI © 2026
  <br>
  Smart Learning for Every Student
</footer>

<script>
let currentSubject = "General";

function selectSubject(subject) {
  currentSubject = subject;

  addMessage(
    "Selected subject: " + subject,
    "bot"
  );

  document.getElementById("question").placeholder =
    "Ask a " + subject + " question...";
}

function addMessage(text, type) {
  const chat = document.getElementById("chat");
  const message = document.createElement("div");

  message.className = "message " + type;
  message.textContent = text;

  chat.appendChild(message);
  chat.scrollTop = chat.scrollHeight;
}

function sendMessage() {
  const input = document.getElementById("question");
  const question = input.value.trim();

  if (!question) return;

  addMessage(question, "user");
  input.value = "";

  addMessage(
    "Your question has been received! The AI connection is not configured yet. We will connect the real AI engine in the next step.",
    "bot"
  );
}
</script>

</body>
</html>
