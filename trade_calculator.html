<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculateur Trade Intelligent</title>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; background: #f0f0f0; }
  h1 { text-align: center; }
  label { display: block; margin-top: 10px; }
  input { width: 100%; padding: 5px; margin-top: 5px; }
  button { margin-top: 15px; padding: 10px 15px; cursor: pointer; }
  #result { margin-top: 20px; background: #fff; padding: 15px; border-radius: 8px; }
</style>
</head>
<body>
<h1>Calculateur Trade Intelligent</h1>

<label>Capital total ($) :
  <input type="number" id="capital" value="100">
</label>

<label>Nombre total de trades :
  <input type="number" id="totalTrades" value="5">
</label>

<label>Risque par trade (%) :
  <input type="number" id="riskPercent" value="4">
</label>

<label>Ratio risque/rendement (ex: 1:5 -> tape 5) :
  <input type="number" id="ratio" value="5">
</label>

<label>Profit total visé ($) :
  <input type="number" id="targetProfit" value="20">
</label>

<label>Nombre de trades perdus :
  <input type="number" id="lostTrades" value="0">
</label>

<button onclick="calculate()">Calculer</button>

<div id="result"></div>

<script>
function calculate() {
  const capital = parseFloat(document.getElementById("capital").value);
  const totalTrades = parseInt(document.getElementById("totalTrades").value);
  const riskPercent = parseFloat(document.getElementById("riskPercent").value);
  const ratio = parseFloat(document.getElementById("ratio").value);
  const targetProfit = parseFloat(document.getElementById("targetProfit").value);
  const lostTrades = parseInt(document.getElementById("lostTrades").value);

  if(lostTrades >= totalTrades) {
    document.getElementById("result").innerHTML = "Tous les trades sont perdus. Objectif impossible.";
    return;
  }

  // Calcul du risque par trade en $
  const riskPerTrade = (capital * riskPercent / 100).toFixed(2);

  // Gain par trade normal
  const gainPerTrade = (riskPerTrade * ratio).toFixed(2);

  // Calcul du profit restant pour atteindre l'objectif malgré les pertes
  const remainingTrades = totalTrades - lostTrades;
  const remainingProfit = targetProfit + (lostTrades * gainPerTrade);
  const adjustedGainPerTrade = (remainingProfit / remainingTrades).toFixed(2);

  // Résultats
  let resultHTML = `<h3>Résultats :</h3>`;
  resultHTML += `<p>Risque par trade : <b>$${riskPerTrade}</b></p>`;
  resultHTML += `<p>Gain par trade normal : <b>$${gainPerTrade}</b></p>`;
  resultHTML += `<p>Trades restants : <b>${remainingTrades}</b></p>`;
  resultHTML += `<p>Gain nécessaire par trade restant pour atteindre l'objectif : <b>$${adjustedGainPerTrade}</b></p>`;

  document.getElementById("result").innerHTML = resultHTML;
}
</script>
</body>
</html>
