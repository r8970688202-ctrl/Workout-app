<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Smart Workout Tracker</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
    font-family: Arial, sans-serif;
    background: #f2f2f2;
    padding: 15px;
    transition: 0.3s;
}
.dark {
    background: #121212;
    color: white;
}
h1, h3 {
    text-align: center;
}
.workout {
    background: white;
    padding: 12px;
    margin: 10px 0;
    border-radius: 8px;
    display: flex;
    justify-content: space-between;
}
.dark .workout {
    background: #1e1e1e;
}
button {
    padding: 6px 10px;
    border: none;
    border-radius: 5px;
}
.done {
    background: green;
    color: white;
}
.notdone {
    background: red;
    color: white;
}
.controls {
    text-align: center;
    margin: 10px 0;
}
.chart {
    background: white;
    padding: 10px;
    border-radius: 8px;
}
.dark .chart {
    background: #1e1e1e;
}
.bar {
    height: 20px;
    background: green;
    margin: 5px 0;
}
.timer {
    font-size: 24px;
    text-align: center;
}
</style>
</head>
<body>

<h1>🏋️ Smart Workout Tracker</h1>
<h3 id="date"></h3>

<div class="controls">
    <button onclick="toggleDark()">🌙 Dark Mode</button>
</div>

<div class="workout"><span>🏃 Cardio</span><button onclick="toggle(this)">Not Done</button></div>
<div class="workout"><span>💪 Push-ups</span><button onclick="toggle(this)">Not Done</button></div>
<div class="workout"><span>🔥 Squats</span><button onclick="toggle(this)">Not Done</button></div>
<div class="workout"><span>🧘 Plank</span><button onclick="toggle(this)">Not Done</button></div>
<div class="workout"><span>🤸 Leg Raises</span><button onclick="toggle(this)">Not Done</button></div>

<div class="controls">
    ✅ Done Today: <span id="count">0</span>
</div>

<h3>⏱ Workout Timer</h3>
<div class="timer" id="timer">00:00</div>
<div class="controls">
    <button onclick="startTimer()">Start</button>
    <button onclick="stopTimer()">Stop</button>
    <button onclick="resetTimer()">Reset</button>
</div>

<h3>📊 Weekly Progress</h3>
<div class="chart" id="chart"></div>

<script>
const today = new Date().toLocaleDateString();
document.getElementById("date").innerText = "📅 " + today;

let data = JSON.parse(localStorage.getItem("workoutData")) || {};
data[today] = data[today] || [];

function toggle(btn) {
    let name = btn.parentElement.innerText.trim();
    if (btn.innerText === "Not Done") {
        btn.innerText = "Done";
        btn.className = "done";
        if (!data[today].includes(name)) data[today].push(name);
    } else {
        btn.innerText = "Not Done";
        btn.className = "notdone";
        data[today] = data[today].filter(w => w !== name);
    }
    localStorage.setItem("workoutData", JSON.stringify(data));
    updateCount();
    updateChart();
}

function updateCount() {
    document.getElementById("count").innerText = data[today].length;
}

function updateChart() {
    let chart = document.getElementById("chart");
    chart.innerHTML = "";
    Object.keys(data).slice(-7).forEach(day => {
        let bar = document.createElement("div");
        bar.className = "bar";
        bar.style.width = (data[day].length * 20) + "%";
        bar.innerText = day + " (" + data[day].length + ")";
        chart.appendChild(bar);
    });
}

let seconds = 0, interval;
function startTimer() {
    if (!interval) {
        interval = setInterval(() => {
            seconds++;
            let m = String(Math.floor(seconds / 60)).padStart(2, "0");
            let s = String(seconds % 60).padStart(2, "0");
            document.getElementById("timer").innerText = m + ":" + s;
        }, 1000);
    }
}
function stopTimer() {
    clearInterval(interval);
    interval = null;
}
function resetTimer() {
    stopTimer();
    seconds = 0;
    document.getElementById("timer").innerText = "00:00";
}

function toggleDark() {
    document.body.classList.toggle("dark");
}

updateCount();
updateChart();
</script>

</body>
</html>
