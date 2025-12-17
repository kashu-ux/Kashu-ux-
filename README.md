<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>For You ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  font-family: 'Segoe UI', sans-serif;
  overflow: hidden;
}

/* Card */
.card {
  background: rgba(255, 255, 255, 0.96);
  padding: 35px;
  border-radius: 25px;
  max-width: 520px;
  text-align: center;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
  animation: fadeIn 1.5s ease;
  position: relative;
  z-index: 10;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

h1 {
  color: #c9184a;
  font-size: 2.4em;
  margin-bottom: 10px;
}

.hearts {
  font-size: 1.9em;
  margin-bottom: 20px;
}

/* Button */
button {
  background: linear-gradient(135deg, #ff4d6d, #c9184a);
  color: white;
  border: none;
  padding: 14px 28px;
  border-radius: 30px;
  font-size: 1.1em;
  cursor: pointer;
  box-shadow: 0 10px 20px rgba(0,0,0,0.25);
  transition: transform 0.2s, box-shadow 0.2s;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 28px rgba(0,0,0,0.3);
}

/* Hidden content */
.message {
  max-height: 0;
  opacity: 0;
  overflow: hidden;
  transition: max-height 1s ease, opacity 1s ease;
}

.message.show {
  max-height: 800px;
  opacity: 1;
}

p {
  color: #5a1a2b;
  font-size: 1.15em;
  line-height: 1.7;
  margin-top: 15px;
}

.footer {
  margin-top: 22px;
  font-size: 1.25em;
  color: #a4133c;
  font-weight: 600;
}
</style>
</head>

<body>

<div class="card">
  <h1>I Have Something For You 💌</h1>
  <div class="hearts">💞💗💓💘</div>

  <button onclick="revealMessage()">Click to Reveal ❤️</button>

  <div id="loveMessage" class="message">
    <p>
      I love you so much. Please never leave me.
      The feeling I have for you is not there for anyone else.
      I cannot even explain how deeply my feelings for you have grown.
    </p>

    <p>
      I think about you all the time — in quiet moments, in small smiles,
      and in every heartbeat. I don’t know whether you think about me or not,
      but I know that my heart always chooses you.
    </p>

    <p>
      I just wanted you to know how special you are to me,
      and how deeply, truly, endlessly I love you. 💕
    </p>

    <div class="footer">Forever yours ❤️🌹</div>
  </div>
</div>

<script>
function revealMessage() {
  const message = document.getElementById("loveMessage");
  message.classList.add("show");
}
</script>

</body>
</html>
