
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#191426">
<title>Lola Creative Studio</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #fffaf7;
  color: #292333;
  line-height: 1.6;
}

header {
  background: #191426;
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  color: white;
  font-size: 20px;
  font-weight: bold;
  letter-spacing: 1px;
}

.logo span {
  color: #efa9bd;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 13px;
}

nav a:hover {
  color: #efa9bd;
}

.hero {
  background: linear-gradient(135deg, #191426, #48345f);
  color: white;
  padding: 100px 8%;
  text-align: center;
}

.tag {
  color: #efa9bd;
  letter-spacing: 3px;
  font-size: 12px;
  font-weight: bold;
}

.hero h1 {
  font-family: Georgia, serif;
  font-size: clamp(38px, 7vw, 66px);
  line-height: 1.15;
  max-width: 850px;
  margin: 25px auto;
}

.hero h1 span {
  color: #efa9bd;
}

.hero p {
  max-width: 600px;
  margin: 0 auto 30px;
  color: #e6deed;
}

.button {
  display: inline-block;
  background: #efa9bd;
  color: #191426;
  padding: 14px 25px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
  margin: 5px;
  transition: .3s;
}

.button:hover {
  transform: translateY(-3px);
  background: #f7c4d2;
}

.button-light {
  background: transparent;
  border: 1px solid white;
  color: white;
}

section {
  padding: 75px 8%;
}

.heading {
  text-align: center;
  margin-bottom: 40px;
}

.heading small {
  color: #8966aa;
  font-weight: bold;
  letter-spacing: 3px;
}

.heading h2 {
  font-family: Georgia, serif;
  font-size: clamp(30px, 5vw, 43px);
  margin-top: 10px;
}

.heading p {
  max-width: 600px;
  margin: 12px auto;
  color: #756d7b;
}

.services {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  max-width: 1000px;
  margin: auto;
}

.service {
  background: white;
  border: 1px solid #eee2eb;
  padding: 30px;
  border-radius: 15px;
  transition: .3s;
}

.service:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px #291d3212;
}

.icon {
  font-size: 32px;
  margin-bottom: 12px;
}

.service h3 {
  margin-bottom: 10px;
}

.service p {
  color: #756d7b;
  font-size: 14px;
}

.prices {
  background: #f3edf5;
}

.price-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  max-width: 1100px;
  margin: auto;
}

.price-card {
  background: white;
  border-radius: 15px;
  padding: 25px 18px;
  text-align: center;
  border: 1px solid #eadfeb;
}

.price-card h3 {
  font-size: 16px;
  min-height: 48px;
}

.value {
  font-family: Georgia, serif;
  color: #8060a4;
  font-size: 29px;
  font-weight: bold;
  margin: 15px 0;
}

.price-card p {
  color: #756d7b;
  font-size: 13px;
}

.price-card a {
  display: inline-block;
  margin-top: 18px;
  background: #191426;
  color: white;
  padding: 10px 15px;
  border-radius: 20px;
  text-decoration: none;
  font-size: 12px;
}

.portfolio {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 22px;
  max-width: 950px;
  margin: auto;
}

.project {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  border: 1px solid #eee2eb;
}

.project-cover {
  min-height: 200px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #eaa9bb, #75538e);
  color: white;
  font-family: Georgia, serif;
  font-size: 30px;
}

.project-info {
  padding: 23px;
}

.project-info p {
  color: #756d7b;
  font-size: 14px;
  margin-top: 8px;
}

.project-info a {
  display: inline-block;
  margin-top: 15px;
  color: #8060a4;
  font-weight: bold;
  text-decoration: none;
}

.about {
  background: #191426;
  color: white;
  text-align: center;
}

.about h2 {
  font-family: Georgia, serif;
  font-size: 38px;
  margin: 15px 0;
}

.about p {
  color: #ded5e7;
  max-width: 700px;
  margin: auto;
}

.contact {
  text-align: center;
  background: #f3edf5;
}

.contact p {
  max-width: 550px;
  margin: 15px auto 25px;
  color: #756d7b;
}

footer {
  background: #191426;
  color: white;
  text-align: center;
  padding: 30px 15px;
  font-size: 13px;
}

footer span {
  color: #efa9bd;
}

@media (max-width: 750px) {
  header {
    justify-content: center;
    text-align: center;
  }

  nav {
    justify-content: center;
  }

  .services,
  .portfolio {
    grid-template-columns: 1fr;
  }

  .price-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 400px) {
  .price-grid {
    grid-template-columns: 1fr;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">LOLA <span>✦</span> CREATIVE STUDIO</div>

  <nav>
    <a href="#inicio">Início</a>
    <a href="#servicos">Serviços</a>
    <a href="#precos">Preços</a>
    <a href="#portfolio">Portfólio</a>
    <a href="#contato">Contato</a>
  </nav>
</header>

<main>

<section class="hero" id="inicio">
  <div class="tag">CRIATIVIDADE • DESIGN • TECNOLOGIA</div>

  <h1>Sua marca merece um lugar <span>especial no digital.</span></h1>

  <p>
    Transformamos ideias em experiências digitais.
    Criamos sites, catálogos e identidades visuais
    para pequenos negócios e empreendedores.
  </p>

  <a class="button" href="#servicos">Conhecer serviços</a>
  <a class="button button-light" href="#contato">Fazer orçamento</a>
</section>

<section id="servicos">
  <div class="heading">
    <small>NOSSOS SERVIÇOS</small>
    <h2>O que podemos criar?</h2>
    <p>Soluções criativas para apresentar sua marca ao mundo.</p>
  </div>

  <div class="services">

    <div class="service">
      <div class="icon">💻</div>
      <h3>Sites personalizados</h3>
      <p>Sites modernos para apresentar sua empresa, seus serviços e facilitar o contato com clientes.</p>
    </div>

    <div class="service">
      <div class="icon">🛍️</div>
      <h3>Catálogos digitais</h3>
      <p>Produtos, imagens e preços organizados em um catálogo fácil de compartilhar.</p>
    </div>

    <div class="service">
      <div class="icon">🎨</div>
      <h3>Identidade visual</h3>
      <p>Cores, tipografia e elementos visuais para representar a personalidade da sua marca.</p>
    </div>

    <div class="service">
      <div class="icon">✨</div>
      <h3>Design criativo</h3>
      <p>Materiais digitais personalizados para destacar seu negócio.</p>
    </div>

  </div>
</section>

<section class="prices" id="precos">
  <div class="heading">
    <small>VALORES INICIAIS</small>
    <h2>Preços de lançamento</h2>
    <p>Projetos acessíveis para quem está começando a construir sua presença digital.</p>
  </div>

  <div class="price-grid">

    <div class="price-card">
      <h3>Catálogo digital</h3>
      <div class="value">R$ 49,90</div>
      <p>Produtos, fotos, valores e contato.</p>
      <a href="#contato">Solicitar</a>
    </div>

    <div class="price-card">
      <h3>Site básico</h3>
      <div class="value">R$ 79,90</div>
      <p>Uma página personalizada para seu negócio.</p>
      <a href="#contato">Solicitar</a>
    </div>

    <div class="price-card">
      <h3>Site completo</h3>
      <div class="value">R$ 119,90</div>
      <p>Mais seções, apresentação, serviços e galeria.</p>
      <a href="#contato">Solicitar</a>
    </div>

    <div class="price-card">
      <h3>Identidade visual básica</h3>
      <div class="value">R$ 39,90</div>
      <p>Paleta de cores e logotipo simples.</p>
      <a href="#contato">Solicitar</a>
    </div>

  </div>

  <p style="text-align:center;font-size:12px;margin-top:25px;color:#756d7b;">
    Valores promocionais iniciais. Domínio, hospedagem paga e serviços extras são cobrados separadamente.
  </p>
</section>

<section id="portfolio">
  <div class="heading">
    <small>PORTFÓLIO</small>
    <h2>Projetos criativos</h2>
    <p>Conheça alguns exemplos do nosso trabalho.</p>
  </div>

  <div class="portfolio">

    <div class="project">
      <div class="project-cover">Ateliê Amora ✿</div>
      <div class="project-info">
        <h3>Ateliê Amora</h3>
        <p>Site demonstrativo para uma profissional de nail design, com serviços e apresentação.</p>
        <a href="https://SEU-LINK-DO-ATELIE" target="_blank" rel="noopener">Conhecer projeto ↗</a>
      </div>
    </div>

    <div class="project">
      <div class="project-cover" style="background:linear-gradient(135deg,#d9bd8c,#80664a);">
        Seu negócio
      </div>
      <div class="project-info">
        <h3>Seu projeto pode estar aqui!</h3>
        <p>Vamos transformar sua ideia em uma apresentação digital exclusiva.</p>
        <a href="#contato">Criar meu projeto ↗</a>
      </div>
    </div>

  </div>
</section>

<section class="about" id="sobre">
  <div class="tag">SOBRE O ESTÚDIO</div>
  <h2>Ideias com identidade.</h2>
  <p>
    A Lola Creative Studio nasceu com o propósito de tornar
    a presença digital mais acessível, criativa e especial.
    Acreditamos que todo negócio merece uma apresentação
    que transmita sua essência e personalidade.
  </p>
</section>

<section class="contact" id="contato">
  <div class="heading">
    <small>VAMOS CRIAR JUNTOS?</small>
    <h2>Seu próximo projeto começa aqui.</h2>
    <p>
      Conte o que você deseja criar.
      Vamos conversar sobre uma solução para sua marca!
    </p>
    <a class="button" href="https://wa.me/5500000000000">
      Solicitar orçamento pelo WhatsApp
    </a>
  </div>

  <p>Instagram: @SEUINSTAGRAM</p>
</section>

</main>

<footer>
  <p><span>LOLA CREATIVE STUDIO ✦</span></p>
  <p>Transformando ideias em presença digital.</p>
  <p style="margin-top:12px;">© 2026 Lola Creative Studio</p>
</footer>

</body>
</html>
