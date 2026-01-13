<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>You Were Not Supposed To Stay</title>

<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400&display=swap" rel="stylesheet">

<style>
html, body {
    margin: 0;
    padding: 0;
    height: 100%;
    background: #070707;
    color: #eaeaea;
    font-family: 'Space Grotesk', sans-serif;
    overflow: hidden;
}

#overlay {
    position: fixed;
    inset: 0;
    background: #000;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    cursor: pointer;
    z-index: 10;
}

#overlay h1 {
    font-size: 3rem;
    letter-spacing: 0.2em;
}

#overlay p {
    opacity: 0.6;
    margin-top: 10px;
}

#scene {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 40px;
}

.text {
    opacity: 0;
    font-size: 2.2rem;
    transition: opacity 2s ease;
}

.show {
    opacity: 1;
}

/* film grain */
body::after {
    content: "";
    position: fixed;
    inset: 0;
    background: url("https://grainy-gradients.vercel.app/noise.svg");
    opacity: 0.08;
    pointer-events: none;
}
</style>
</head>

<body>

<div id="overlay">
    <h1>ENTER</h1>
    <p>sound required</p>
</div>

<div id="scene">
    <div id="text" class="text"></div>
</div>

<audio id="audio" src="audio.mp3" loop></audio>

<script>
const overlay = document.getElementById("overlay");
const textEl = document.getElementById("text");
const audio = document.getElementById("audio");

const now = new Date();
const time = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
const device = /Mobi/i.test(navigator.userAgent) ? "a phone" : "a computer";

const scenes = [
    "You came here alone.",
    "Good.",
    "Something is observing you.",
    "You can leave at any time.",
    `It is currently ${time}.`,
    `You are using ${device}.`,
    "You didn't close the tab.",
    "Most people don't make it this far.",
    "This isn't a website.",
    "It's a mirror."
];

let index = 0;

function showText() {
    if (index >= scenes.length) {
        audio.pause();
        textEl.style.opacity = 0;
        document.body.style.background = "#000";
        return;
    }

    textEl.classList.remove("show");
    setTimeout(() => {
        textEl.textContent = scenes[index];
        textEl.classList.add("show");
        index++;
    }, 1200);
}

overlay.addEventListener("click", () => {
    overlay.style.display = "none";
    audio.volume = 0.18;
    audio.play();
    showText();
    setInterval(showText, 4500);
});

// cursor fade
let mouseTimer;
document.addEventListener("mousemove", () => {
    document.body.style.cursor = "default";
    clearTimeout(mouseTimer);
    mouseTimer = setTimeout(() => {
        document.body.style.cursor = "none";
    }, 2000);
});
</script>

</body>
</html>
