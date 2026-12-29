const btnRight = document.getElementById("btn-right");
const btnWrong = document.getElementById("btn-wrong");
const gateHint = document.getElementById("gate-hint");
const gate = document.getElementById("gate");
const site = document.getElementById("site");

const wrongLines = [
  "Wait, really?",
  "Misclick detected.",
  "Shrinking penalty...",
  "Almost gone...",
  "Bye."
];

let wrongClicks = 0;

btnWrong.addEventListener("click", () => {
  wrongClicks += 1;
  const wrongScale = Math.max(0, 1 - wrongClicks * 0.22);
  const rightScale = 1 + wrongClicks * 0.08;

  btnRight.style.transform = `scale(${rightScale.toFixed(2)})`;

  if (wrongClicks >= wrongLines.length) {
    btnWrong.style.transform = "scale(0)";
    btnWrong.style.opacity = "0";
    setTimeout(() => {
      btnWrong.style.display = "none";
    }, 180);
    gateHint.textContent = "Wrong option deleted. Only one choice left.";
  } else {
    btnWrong.textContent = wrongLines[wrongClicks - 1];
    btnWrong.style.transform = `scale(${wrongScale.toFixed(2)})`;
    btnWrong.style.opacity = String(Math.max(0.2, wrongScale));
    gateHint.textContent = "Nice try. Tap the cherry-red button.";
  }
});

btnRight.addEventListener("click", () => {
  gate.classList.add("hidden");
  site.classList.remove("hidden");
  launchConfetti();
});

const targetDate = new Date("2027-01-21T00:00:00+05:30").getTime();

function updateCountdown() {
  const now = Date.now();
  const diff = targetDate - now;

  if (diff <= 0) {
    document.getElementById("days").textContent = "00";
    document.getElementById("hours").textContent = "00";
    document.getElementById("minutes").textContent = "00";
    document.getElementById("seconds").textContent = "00";
    document.getElementById("countdown-status").textContent =
      "It is officially Anna's birthday!";
    return;
  }

  const days = Math.floor(diff / (1000 * 60 * 60 * 24));
  const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
  const minutes = Math.floor((diff / (1000 * 60)) % 60);
  const seconds = Math.floor((diff / 1000) % 60);

  document.getElementById("days").textContent = String(days).padStart(2, "0");
  document.getElementById("hours").textContent = String(hours).padStart(2, "0");
  document.getElementById("minutes").textContent = String(minutes).padStart(2, "0");
  document.getElementById("seconds").textContent = String(seconds).padStart(2, "0");
}

updateCountdown();
setInterval(updateCountdown, 1000);

const frameCaption = document.getElementById("frame-caption");
document.querySelectorAll(".frame").forEach((frame) => {
  frame.addEventListener("click", () => {
    frameCaption.textContent = frame.dataset.caption;
  });
});

const letterBox = document.getElementById("letter-box");
document.querySelectorAll(".envelope").forEach((env) => {
  env.addEventListener("click", () => {
    letterBox.textContent = env.dataset.note;
  });
});

const quizQuestions = [
  {
    q: "1/2: Which color officially owns this entire website?",
    choices: ["Cherry Red", "Beige Wall Paint"],
    answer: 0
  },
  {
    q: "2/2: What belongs on Anna's YouTube channel?",
    choices: ["Tax spreadsheets", "Gaming clips & wins"],
    answer: 1
  }
];

let quizIndex = 0;
const quizQ = document.getElementById("quiz-q");
const quizOptions = document.getElementById("quiz-options");
const secretNote = document.getElementById("secret-note");

function renderQuiz() {
  const item = quizQuestions[quizIndex];
  quizQ.textContent = item.q;
  quizOptions.innerHTML = "";

  item.choices.forEach((label, idx) => {
    const btn = document.createElement("button");
    btn.className = idx === item.answer ? "btn btn-cherry" : "btn btn-ghost";
    btn.textContent = label;
    let misses = 0;

    btn.addEventListener("click", () => {
      if (idx === item.answer) {
        quizIndex += 1;
        if (quizIndex >= quizQuestions.length) {
          quizQ.textContent = "Quiz cleared.";
          quizOptions.innerHTML = "";
          secretNote.classList.remove("hidden");
          launchConfetti();
        } else {
          renderQuiz();
        }
      } else {
        misses += 1;
        const nextScale = Math.max(0, 1 - misses * 0.34);
        btn.style.transform = `scale(${nextScale.toFixed(2)})`;
        if (nextScale === 0) btn.style.display = "none";
      }
    });

    quizOptions.appendChild(btn);
  });
}

renderQuiz();

document.getElementById("confetti-btn").addEventListener("click", launchConfetti);

function launchConfetti() {
  const canvas = document.getElementById("confetti-canvas");
  const ctx = canvas.getContext("2d");
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;

  const colors = ["#c8102e", "#ff4d6d", "#ffb3c1", "#231417", "#ffffff"];
  const pieces = Array.from({ length: 70 }, () => ({
    x: Math.random() * canvas.width,
    y: -20 - Math.random() * 120,
    size: 5 + Math.random() * 6,
    speed: 2.5 + Math.random() * 3.5,
    color: colors[Math.floor(Math.random() * colors.length)]
  }));

  let frames = 0;
  function step() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    pieces.forEach((p) => {
      p.y += p.speed;
      ctx.fillStyle = p.color;
      ctx.fillRect(p.x, p.y, p.size, p.size);
    });
    frames += 1;
    if (frames < 130) {
      requestAnimationFrame(step);
    } else {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    }
  }
  step();
}
