<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Controle</title>

<style>
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  background: #f2f2f7;
}

.container {
  padding: 20px;
  max-width: 500px;
  margin: auto;
}

h1 {
  font-size: 22px;
}

.card {
  background: white;
  padding: 15px;
  border-radius: 16px;
  margin-bottom: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

.funcionario {
  text-align: center;
  font-weight: 600;
  cursor: pointer;
}

.item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.controle {
  display: flex;
  align-items: center;
  gap: 10px;
}

.btn {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: none;
  font-size: 18px;
}

.menos { background: #e5e5ea; }
.mais { background: #007aff; color: white; }

.qtd {
  font-weight: bold;
  width: 20px;
  text-align: center;
}

.ativo {
  border: 2px solid #34c759;
}

.botao {
  width: 100%;
  padding: 14px;
  border-radius: 12px;
  border: none;
  font-size: 16px;
  margin-top: 10px;
}

.primary { background: #007aff; color: white; }
.secondary { background: #e5e5ea; }
.danger { background: #ff3b30; color: white; }

.header {
  font-size: 14px;
  color: #666;
  margin-bottom: 5px;
}

.status {
  font-size: 12px;
  margin-top: 5px;
}

.pendente { color: orange; }
.concluido { color: green; }

.hidden {
  display: none;
}
</style>
</head>

<body>

<!-- TELA INICIAL -->
<div class="container" id="tela1">
  <h1>Controle</h1>

  <button class="botao secondary" onclick="abrirHistorico()">📊 Verificar histórico</button>

  <h3>Assistentes</h3>
  <div class="card funcionario" onclick="selectUser('Andressa')">Andressa</div>
  <div class="card funcionario" onclick="selectUser('Gabriela')">Gabriela</div>
  <div class="card funcionario" onclick="selectUser('Isa')">Isa</div>

  <h3>Consultores</h3>
  <div class="card funcionario" onclick="selectUser('Ana')">Ana</div>
  <div class="card funcionario" onclick="selectUser('André')">André</div>
  <div class="card funcionario" onclick="selectUser('Caio')">Caio</div>
  <div class="card funcionario" onclick="selectUser('Daniele')">Daniele</div>
  <div class="card funcionario" onclick="selectUser('Josi')">Josi</div>
  <div class="card funcionario" onclick="selectUser('Lucas')">Lucas</div>
  <div class="card funcionario" onclick="selectUser('Matheus')">Matheus</div>
  <div class="card funcionario" onclick="selectUser('Nathalia')">Nathalia</div>

  <h3>Gerente</h3>
  <div class="card funcionario" onclick="selectUser('Suzana')">Suzana</div>
</div>

<!-- TELA ITENS -->
<div class="container" id="tela2" style="display:none;">
  <div class="header" id="boasVindas"></div>
  <h1>Itens</h1>

  <h3>Cases</h3>
  <div id="cases"></div>

  <h3>Flanelas</h3>
  <div id="flanelas"></div>

  <h3>Ecobags</h3>
  <div id="ecobags"></div>

  <button class="botao primary" onclick="goResumo()">Finalizar</button>
  <button class="botao danger" onclick="limparTudo()">Limpar tudo</button>
</div>

<!-- RESUMO -->
<div class="container" id="tela3" style="display:none;">
  <h1>Resumo</h1>
  <div id="resumo"></div>

  <button class="botao secondary" onclick="back()">Voltar</button>
  <button class="botao primary" onclick="save()">Confirmar</button>
</div>

<!-- HISTÓRICO -->
<div class="container" id="tela4" style="display:none;">
  <h1>Histórico</h1>
  <div id="listaHistorico"></div>

  <button class="botao secondary" onclick="voltarInicio()">Voltar</button>
</div>

<script>
let user = "";
let data = {};

const items = {
  "cases": ["Case Archt", "Case Cuore P", "Case Cuore G", "Case Stahl"],
  "flanelas": ["Flanela Cuore Grau", "Flanela Cuore Solar", "Flanela Verão", "Flanela Archt"],
  "ecobags": ["Ecobag Verão", "Ecobag Amarela", "Ecobag Cinza"]
};

function selectUser(nome) {
  user = nome;
  tela1.style.display = "none";
  tela2.style.display = "block";
  boasVindas.innerText = "Olá, " + user + " 👋";
  renderItems();
}

function renderItems() {
  for (let cat in items) {
    let container = document.getElementById(cat);
    container.innerHTML = "";

    items[cat].forEach(item => {
      data[item] = 0;

      let el = document.createElement("div");
      el.className = "card item";

      el.innerHTML = `
        <span>${item}</span>
        <div class="controle">
          <button class="btn menos" onclick="change('${item}', -1)">−</button>
          <div class="qtd" id="${item}">0</div>
          <button class="btn mais" onclick="change('${item}', 1)">+</button>
        </div>
      `;

      container.appendChild(el);
    });
  }
}

function change(item, val) {
  if (data[item] + val >= 0) {
    data[item] += val;
    document.getElementById(item).innerText = data[item];

    let card = document.getElementById(item).closest(".card");
    if (data[item] > 0) card.classList.add("ativo");
    else card.classList.remove("ativo");
  }
}

function limparTudo() {
  for (let item in data) {
    data[item] = 0;
    document.getElementById(item).innerText = 0;
    document.getElementById(item).closest(".card").classList.remove("ativo");
  }
}

function goResumo() {
  tela2.style.display = "none";
  tela3.style.display = "block";

  let html = `<p><b>${user}</b></p><ul>`;
  for (let item in data) {
    if (data[item] > 0) {
      html += `<li>${item} — ${data[item]}</li>`;
    }
  }
  html += "</ul>";

  resumo.innerHTML = html;
}

function back() {
  tela3.style.display = "none";
  tela2.style.display = "block";
}

function save() {
  let registros = JSON.parse(localStorage.getItem("registros")) || [];

  registros.unshift({
    user,
    data: {...data},
    date: new Date().toLocaleString(),
    status: "pendente"
  });

  localStorage.setItem("registros", JSON.stringify(registros));

  alert("Salvo!");
  location.reload();
}

function abrirHistorico() {
  tela1.style.display = "none";
  tela4.style.display = "block";
  renderHistorico();
}

function renderHistorico() {
  let registros = JSON.parse(localStorage.getItem("registros")) || [];
  listaHistorico.innerHTML = "";

  registros.forEach((r, index) => {
    let div = document.createElement("div");
    div.className = "card";

    let statusClass = r.status === "concluido" ? "concluido" : "pendente";

    div.innerHTML = `
      <div onclick="toggle(${index})">
        <b>${r.user}</b> - ${r.date}
        <div class="status ${statusClass}">${r.status}</div>
      </div>
      <div id="detalhe${index}" class="hidden"></div>
      <button class="botao primary" onclick="concluir(${index})">Marcar como concluído</button>
    `;

    listaHistorico.appendChild(div);
  });
}

function toggle(i) {
  let registros = JSON.parse(localStorage.getItem("registros"));
  let div = document.getElementById("detalhe" + i);

  if (!div.innerHTML) {
    let html = "<ul>";
    for (let item in registros[i].data) {
      if (registros[i].data[item] > 0) {
        html += `<li>${item} — ${registros[i].data[item]}</li>`;
      }
    }
    html += "</ul>";
    div.innerHTML = html;
  }

  div.classList.toggle("hidden");
}

function concluir(i) {
  let registros = JSON.parse(localStorage.getItem("registros"));
  registros[i].status = "concluido";
  localStorage.setItem("registros", JSON.stringify(registros));
  renderHistorico();
}

function voltarInicio() {
  tela4.style.display = "none";
  tela1.style.display = "block";
}
</script>

</body>
</html>
