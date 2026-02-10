<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>SrikiSH | Diabetes Prediction</title>

<style>
/* ---------- GLOBAL ---------- */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
}

body {
    min-height: 100vh;
    background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
    overflow: hidden;
    color: #fff;
}

/* ---------- BUBBLES ---------- */
.bubbles span {
    position: absolute;
    bottom: -50px;
    width: 40px;
    height: 40px;
    background: rgba(255,255,255,0.15);
    border-radius: 50%;
    animation: rise 10s infinite ease-in;
}

.bubbles span:nth-child(odd) {
    background: rgba(0,255,255,0.25);
}

@keyframes rise {
    0% {
        transform: translateY(0) scale(0.6);
    }
    100% {
        transform: translateY(-120vh) scale(1.2);
    }
}

/* ---------- CONTAINER ---------- */
.container {
    width: 420px;
    margin: 60px auto;
    padding: 30px;
    background: rgba(255,255,255,0.15);
    border-radius: 15px;
    backdrop-filter: blur(10px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.3);
    z-index: 10;
    position: relative;
}

.container h1 {
    text-align: center;
    margin-bottom: 5px;
}

.container p {
    text-align: center;
    font-size: 14px;
    opacity: 0.9;
    margin-bottom: 20px;
}

/* ---------- FORM ---------- */
input {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
    border: none;
    border-radius: 8px;
    outline: none;
}

button {
    width: 100%;
    padding: 12px;
    margin-top: 15px;
    background: linear-gradient(45deg, #00c6ff, #0072ff);
    border: none;
    border-radius: 10px;
    font-size: 16px;
    color: #fff;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.05);
}

/* ---------- RESULT ---------- */
.result {
    margin-top: 20px;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
}
.success {
    color: #00ffae;
}
.danger {
    color: #ff4d4d;
}

/* ---------- FOOTER ---------- */
footer {
    text-align: center;
    margin-top: 15px;
    font-size: 12px;
    opacity: 0.8;
}
</style>
</head>

<body>

<!-- BUBBLES -->
<div class="bubbles">
    <span style="left:10%; animation-duration:12s"></span>
    <span style="left:20%; animation-duration:9s"></span>
    <span style="left:30%; animation-duration:14s"></span>
    <span style="left:40%; animation-duration:11s"></span>
    <span style="left:50%; animation-duration:10s"></span>
    <span style="left:60%; animation-duration:13s"></span>
    <span style="left:70%; animation-duration:9s"></span>
    <span style="left:80%; animation-duration:15s"></span>
    <span style="left:90%; animation-duration:12s"></span>
</div>

<!-- MAIN CARD -->
<div class="container">
    <h1>Diabetes Prediction</h1>
    <p>SrikiSH Data Analytics System</p>

    <input type="number" id="glucose" placeholder="Glucose Level">
    <input type="number" id="bp" placeholder="Blood Pressure">
    <input type="number" id="bmi" placeholder="BMI">
    <input type="number" id="age" placeholder="Age">

    <button onclick="predict()">Predict Result</button>

    <div class="result" id="output"></div>

    <footer>
        © 2025 SrikiSH | Portfolio Project
    </footer>
</div>

<script>
/* ---------- SAMPLE 750 DATASET (SIMULATION) ---------- */
let dataset = [];
for(let i=0;i<750;i++){
    dataset.push({
        glucose: Math.random()*200,
        bp: Math.random()*120,
        bmi: Math.random()*50,
        age: Math.random()*80,
        outcome: Math.random()>0.5 ? 1 : 0
    });
}

/* ---------- LOGISTIC REGRESSION (SIMULATED WEIGHTS) ---------- */
function sigmoid(x){
    return 1 / (1 + Math.exp(-x));
}

function predict(){
    let glucose = Number(document.getElementById("glucose").value);
    let bp = Number(document.getElementById("bp").value);
    let bmi = Number(document.getElementById("bmi").value);
    let age = Number(document.getElementById("age").value);

    if(!glucose || !bp || !bmi || !age){
        alert("Please fill all values");
        return;
    }

    // Pre-trained weights (example)
    let score =
        (0.03 * glucose) +
        (0.02 * bp) +
        (0.04 * bmi) +
        (0.01 * age) - 5;

    let probability = sigmoid(score);
    let result = probability >= 0.5 ? 1 : 0;

    let output = document.getElementById("output");
    if(result === 1){
        output.innerHTML = "Result: 1 <br> High Chance of Diabetes";
        output.className = "result danger";
    } else {
        output.innerHTML = "Result: 0 <br> No Diabetes Detected";
        output.className = "result success";
    }
}
</script>

</body>
</html>
