<!DOCTYPE html>  
<html lang="de">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Pot Valentine</title>  
  
<style>  
body {  
  margin: 0;  
  background: #111;  
  color: #eee;  
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  height: 100vh;  
  text-align: center;  
}  
  
.container {  
  max-width: 500px;  
  padding: 30px;  
}  
  
button {  
  margin-top: 25px;  
  padding: 12px 25px;  
  border: 1px solid #eee;  
  background: transparent;  
  color: #eee;  
  cursor: pointer;  
  transition: 0.3s ease;  
  font-weight: 500;  
}  
  
button:hover {  
  background: #e10600;  
  border-color: #e10600;  
}  
  
.hidden {  
  display: none;  
}  
  
.rose {  
  font-size: 40px;  
  margin-top: 20px;  
  opacity: 0;  
  transition: opacity 0.8s ease;  
}  
  
.show {  
  opacity: 1;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
  <h1>Was geht Potata.</h1>  
  <p>  
    Heute ist dein Glückstag.<br>  
    Weil ich hab dich gechoosed.<br><br>  
    Du bist mein offizielles<br>  
    <strong>Pot Valentine.</strong>  
  </p>  
  
  <button onclick="nextStep()">Weiter.</button>  
  
  <div id="step2" class="hidden">  
    <div class="rose" id="rose">🌹</div>  
    <p>  
      Hier. Deine Rose.<br><br>  
      Und jetzt komm mir nicht mit Julia.  
    </p>  
    <button onclick="finalStep()">Okay…</button>  
  </div>  
  
  <div id="final" class="hidden">  
    <p>  
      Also sagst du ja?  
    </p>  
    <button onclick="accept()">Ja.</button>  
  </div>  
  
  <div id="end" class="hidden">  
    <p>  
      Wusste ich.<br><br>  
      Gute Entscheidung.<br><br>  
      — NinskBinsk  
    </p>  
  </div>  
  
</div>  
  
<script>  
function nextStep() {  
  document.getElementById("step2").classList.remove("hidden");  
  document.getElementById("rose").classList.add("show");  
}  
  
function finalStep() {  
  document.getElementById("final").classList.remove("hidden");  
}  
  
function accept() {  
  document.getElementById("end").classList.remove("hidden");  
}  
</script>  
  
</body>  
</html>  
