[quiz_saude_mental_caams.html](https://github.com/user-attachments/files/22262965/quiz_saude_mental_caams.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quiz Saúde Mental – CAAMS</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 30px; background: #fafafa; }
    h1 { color: #d1a200; }
    .question { margin-bottom: 20px; }
    button { background: #d1a200; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; cursor: pointer; }
    button:hover { background: #b88b00; }
    .result { margin-top: 30px; padding: 20px; background: #fff3cd; border-radius: 8px; display: none; }
  </style>
</head>
<body>
  <h1>🎯 Quiz Interativo – Saúde Mental na Advocacia</h1>
  <p><b>📅 Campanha Setembro Amarelo | CAAMS</b></p>
  <p>✨ Responda às perguntas abaixo. No final, você verá dicas, informações úteis e conhecerá os auxílios da CAAMS voltados à saúde mental.</p>
  <form id="quizForm">
    <div class="question">
      <p>1️⃣ Qual destas frases você mais se identifica no último mês?</p>
      <label><input type="radio" name="q1" value="a"> Tenho conseguido manter equilíbrio.</label><br>
      <label><input type="radio" name="q1" value="b"> Minha rotina de trabalho está me sobrecarregando.</label><br>
      <label><input type="radio" name="q1" value="c"> Tenho sinais de exaustão (insônia, ansiedade, irritabilidade).</label>
    </div>

    <div class="question">
      <p>2️⃣ O que você costuma fazer para aliviar o estresse da advocacia?</p>
      <label><input type="radio" name="q2" value="a"> Pratico atividades físicas regularmente.</label><br>
      <label><input type="radio" name="q2" value="b"> Converso com amigos ou familiares.</label><br>
      <label><input type="radio" name="q2" value="c"> Não tenho conseguido cuidar de mim como gostaria.</label>
    </div>

    <div class="question">
      <p>3️⃣ Você sabia que a advocacia é uma das profissões com maior índice de estresse no Brasil?</p>
      <label><input type="radio" name="q3" value="a"> Sim, já sabia.</label><br>
      <label><input type="radio" name="q3" value="b"> Não, fiquei surpreso.</label><br>
      <label><input type="radio" name="q3" value="c"> Já senti isso na prática.</label>
    </div>

    <div class="question">
      <p>4️⃣ Se percebesse sinais de depressão em um colega, o que faria?</p>
      <label><input type="radio" name="q4" value="a"> Conversaria e recomendaria ajuda profissional.</label><br>
      <label><input type="radio" name="q4" value="b"> Indicaria os canais de apoio da CAAMS.</label><br>
      <label><input type="radio" name="q4" value="c"> Evitaria me envolver.</label>
    </div>

    <div class="question">
      <p>5️⃣ Qual desses serviços você sabia que a CAAMS oferece?</p>
      <label><input type="radio" name="q5" value="d"> Todos os anteriores.</label><br>
      <label><input type="radio" name="q5" value="a"> Convênios com psicólogos e psiquiatras.</label><br>
      <label><input type="radio" name="q5" value="b"> Programas de apoio psicológico emergencial.</label><br>
      <label><input type="radio" name="q5" value="c"> Palestras, workshops e campanhas.</label>
    </div>

    <button type="button" onclick="calculateResult()">Ver resultado</button>
  </form>

  <div class="result" id="resultBox"></div>

  <script>
    function calculateResult() {
      const form = document.getElementById('quizForm');
      const data = new FormData(form);
      let a = 0, b = 0, c = 0;

      for (let value of data.values()) {
        if (value === "a") a++;
        if (value === "b") b++;
        if (value === "c") c++;
      }

      let resultText = "";
      if (a >= b && a >= c) {
        resultText = "✅ Suas respostas mostram equilíbrio! Continue cuidando da sua saúde mental, a prevenção é contínua.";
      } else if (b > a && b >= c) {
        resultText = "⚠️ Atenção! Você pode estar entrando em sobrecarga. Procure equilibrar sua rotina e considere apoio profissional.";
      } else {
        resultText = "🚨 Sinal de alerta! Você não está sozinho(a). Procure ajuda e saiba que a CAAMS apoia você!";
      }

      document.getElementById('resultBox').innerHTML = `
        <h3>🌟 Resultado</h3>
        <p>${resultText}</p>
        <p>💛 A CAAMS disponibiliza:<br>
        ✔ Convênios com psicólogos e psiquiatras credenciados.<br>
        ✔ Auxílio psicológico emergencial.<br>
        ✔ Palestras e rodas de conversa.<br>
        ✔ Apoio institucional em clínicas e hospitais.</p>
        <p>📲 Entre em contato: (67) 99974-2450</p>
      `;
      document.getElementById('resultBox').style.display = "block";
    }
  </script>
</body>
</html>
