<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Service Desk</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f1f5f9; padding: 20px; }
    .formulario { background: #fff; max-width: 480px; margin: auto; padding: 25px; border-radius: 12px; }
    label { font-weight: bold; font-size: 14px; }
    input, select, textarea, button {
      box-sizing: border-box; width: 100%; padding: 12px; margin: 6px 0 16px; font-size: 15px;
    }
    button { background: #1557b0; color: #fff; border: none; border-radius: 6px; cursor: pointer; }
    button:disabled { background: #8aa4cf; cursor: wait; }
    .oculto { position: absolute; left: -9999px; }
  </style>
</head>
<body>
  <div class="formulario">
    <h2>Service Desk</h2>
    <p>Abertura de incidentes de TI</p>

    <form id="formulario">
      <label for="nome">Nome</label>
      <input id="nome" maxlength="100" required>

      <label for="email">E-mail do solicitante</label>
      <input type="email" id="email" maxlength="254" required>

      <label for="categoria">Categoria</label>
      <select id="categoria">
        <option>Hardware</option>
        <option>Software</option>
        <option>Rede/Internet</option>
        <option>Acesso/Senha</option>
        <option>Outro</option>
      </select>

      <label for="assunto">Assunto</label>
      <input id="assunto" maxlength="120" required>

      <label for="descricao">Descrição do incidente</label>
      <textarea id="descricao" maxlength="5000" rows="6" required></textarea>

      <div class="oculto" aria-hidden="true">
        <input id="site" tabindex="-1" autocomplete="off">
      </div>

      <button id="enviar" type="submit">Enviar chamado</button>
    </form>

    <p id="status" role="status"></p>
  </div>

  <script>
    const URL_SCRIPT = "https://script.google.com/macros/s/AKfycby8I23HBI_NoymJ20VNaHm4tC9AjBqH0WPX4qHM7xKZp-unY6M2mBZuG8_EDTQ0xk-1_A/exec";

    const form = document.getElementById("formulario");
    const botao = document.getElementById("enviar");
    const status = document.getElementById("status");

    form.addEventListener("submit", function (e) {
      e.preventDefault();
      botao.disabled = true;
      status.textContent = "Enviando...";

      const dados = {
        nome: document.getElementById("nome").value,
        email: document.getElementById("email").value,
        categoria: document.getElementById("categoria").value,
        assunto: document.getElementById("assunto").value,
        descricao: document.getElementById("descricao").value,
        site: document.getElementById("site").value
      };

      // Sem cabeçalho Content-Type personalizado, para evitar bloqueio de CORS
      fetch(URL_SCRIPT, { method: "POST", body: JSON.stringify(dados) })
        .then(function (r) { return r.json(); })
        .then(function (res) {
          if (!res.ok) throw new Error(res.mensagem);
          status.textContent = res.mensagem;
          form.reset();
        })
        .catch(function (erro) {
          status.textContent = "Erro: " + erro.message;
        })
        .finally(function () {
          botao.disabled = false;
        });
    });
  </script>
</body>
