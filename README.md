# KISISEL-TEST-PROJE
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Kişisel Test</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg, #2c003e, #000000);
    color: white;
    text-align: center;
    padding: 20px;
}

.container {
    background: rgba(255,255,255,0.1);
    padding: 20px;
    border-radius: 20px;
    max-width: 500px;
    margin: auto;
}

button {
    display: block;
    margin: 10px auto;
    padding: 10px;
    width: 80%;
    border: none;
    border-radius: 10px;
    background: #9b59b6;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #8e44ad;
}

#result {
    font-size: 20px;
    margin-top: 20px;
}
</style>

</head>

<body>

<div class="container">
    <h2>Kişilik Testi</h2>
    <p id="question">Soru yükleniyor...</p>
    <div id="answers"></div>
    <p id="result"></p>
</div>

<script>
const questions = [
    {
        question: "Boş zamanında ne yaparsın?",
        answers: [
            { text: "Yalnız kalırım", type: "introvert" },
            { text: "Arkadaşlarla takılırım", type: "extrovert" }
        ]
    },
    {
        question: "Hangi ortamı seversin?",
        answers: [
            { text: "Sessiz ve sakin", type: "introvert" },
            { text: "Kalabalık ve enerjik", type: "extrovert" }
        ]
    },
    {
        question: "Yeni insanlarla tanışmak?",
        answers: [
            { text: "Zor ama denerim", type: "introvert" },
            { text: "Çok kolay!", type: "extrovert" }
        ]
    }
];

let currentQuestion = 0;
let score = {
    introvert: 0,
    extrovert: 0
};

function showQuestion() {
    const q = questions[currentQuestion];
    document.getElementById("question").innerText = q.question;

    const answersDiv = document.getElementById("answers");
    answersDiv.innerHTML = "";

    q.answers.forEach(answer => {
        const btn = document.createElement("button");
        btn.innerText = answer.text;
        btn.onclick = () => selectAnswer(answer.type);
        answersDiv.appendChild(btn);
    });
}

function selectAnswer(type) {
    score[type]++;
    currentQuestion++;

    if (currentQuestion < questions.length) {
        showQuestion();
    } else {
        showResult();
    }
}

function showResult() {
    let resultText = "";

    if (score.introvert > score.extrovert) {
        resultText = "Sen daha çok içe dönüksün 🌙";
    } else {
        resultText = "Sen daha çok dışa dönüksün 🌟";
    }

    document.getElementById("question").innerText = "Test bitti!";
    document.getElementById("answers").innerHTML = "";
    document.getElementById("result").innerText = resultText;
}

showQuestion();
</script>

</body>
</html>
