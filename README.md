<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contato - Mercado Eufrásio Barbosa</title>
<style>
  /* Reset básico */
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family: "Segoe UI", Arial, sans-serif; background: #eaf0ff; color: #1c1c1c; }

  /* Cabeçalho com gradiente */
  header {
    background: linear-gradient(135deg, #0a1e40, #123a75, #4da3ff);
    color: #fff;
    padding: 60px 20px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    border-bottom-left-radius: 40px;
    border-bottom-right-radius: 40px;
  }
  header h1 { font-size: 2.6rem; font-weight:bold; margin-bottom:10px; }
  header p { font-size: 1.1rem; color: #dbe6ff; }

  /* Container principal */
  main {
    max-width: 800px;
    margin: -40px auto 60px;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 8px 25px rgba(0,0,0,0.1);
    padding: 50px 30px;
    text-align: center;
  }

  main h2 { font-size: 2rem; margin-bottom: 20px; color: #0a1e40; }
  main p { font-size: 1.15rem; margin-bottom: 30px; line-height: 1.6; color:#333; }

  .contact-info p { font-size: 1.1rem; margin: 15px 0; color:#0a1e40; }
  .contact-info a { color: #0a1e40; text-decoration: none; font-weight: bold; }
  .contact-info a:hover { text-decoration: underline; }

  /* Botão */
  .button {
    display: inline-block;
    margin: 15px 10px;
    padding: 16px 28px;
    background: linear-gradient(135deg, #0a1e40, #4da3ff);
    color: #fff;
    border-radius: 12px;
    font-weight: bold;
    text-decoration: none;
    transition: 0.3s;
    font-size: 1.05rem;
  }
  .button:hover {
    background: linear-gradient(135deg, #123a75, #0a1e40);
    transform: translateY(-2px);
    box-shadow: 0 6px 12px rgba(0,0,0,0.2);
  }

  /* QR Code */
  .qr {
    margin-top: 30px;
    width: 200px;
    border: 5px solid #0a1e40;
    border-radius: 16px;
  }

  /* Rodapé */
  footer {
    background: #0a1e40;
    color: #fff;
    text-align: center;
    padding: 20px;
    font-size: 0.95rem;
    border-top-left-radius: 40px;
    border-top-right-radius: 40px;
  }

  /* Responsivo */
  @media(max-width:500px){
    header h1 { font-size:2rem; }
    main { padding: 30px 20px; }
    .button { padding: 14px 22px; font-size:1rem; }
  }
</style>
</head>
<body>

<header>
  <h1>Mercado Eufrásio Barbosa</h1>
  <p>Olinda - Pernambuco</p>
</header>

<main>
  <h2>Contatos da Administração</h2>
  <p>Para informações sobre <strong>visitações, valores e quaisquer dúvidas</strong>, solicitamos que entre em contato diretamente com a administração do Mercado Eufrásio Barbosa através do e-mail oficial abaixo:</p>

  <div class="contact-info">
    <p><strong>Email:</strong> <a href="mailto:mercadoeufrasiobarbosa@adepe.pe.gov.br">mercadoeufrasiobarbosa@adepe.pe.gov.br</a></p>
  </div>

  <a href="https://www.instagram.com/mercadoeufrasiobarbosa" class="button">Visite nosso instagram!</a>

  
</main>

<footer>
  <p>&copy; 2025 Mercado Eufrásio Barbosa - Administração</p>
</footer>

</body>
</html>
