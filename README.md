<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>TARKETT MANUFACTURING MEXICO</title>
<style>
  /* Reset */
  * {
    box-sizing: border-box;
  }
  body, html {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f4f4f4;
    color: #333;
  }
  header {
    background-color: #003366;
    color: white;
    padding: 10px 20px;
    display: flex;
    align-items: center;
    gap: 15px;
  }
  header img {
    max-height: 50px;
  }
  header h1 {
    font-size: 1.5rem;
    margin: 0;
  }
  nav {
    background-color: #0055a5;
    display: flex;
    justify-content: center;
    padding: 10px 0;
  }
  nav a {
    color: white;
    text-decoration: none;
    padding: 10px 18px;
    margin: 0 8px;
    font-weight: bold;
    border-radius: 5px;
    transition: background-color 0.3s;
    cursor: pointer;
  }
  nav a.active, nav a:hover {
    background-color: #003366;
  }

  main {
    height: calc(100vh - 108px); /* resta header + nav */
    position: relative;
    overflow: hidden;
  }
  section {
    position: absolute;
    top: 0; left: 0;
    width: 100%;
    height: 100%;
    background-color: white;
    padding: 40px 30px;
    overflow-y: auto;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s ease;
  }
  section.active {
    opacity: 1;
    pointer-events: auto;
    z-index: 1;
  }
  h2 {
    margin-top: 0;
    color: #003366;
  }
  /* Imágenes en inicio */
  #inicio {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
  }
  #inicio img {
    width: 25%;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    object-fit: cover;
  }
  #inicio div {
    width: 45%;
    min-width: 280px;
  }

  /* Imagenes en otros apartados */
  .section-image {
    max-width: 300px;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    float: right;
    margin-left: 20px;
    margin-bottom: 15px;
    object-fit: cover;
  }

  /* Comunicados acordeón */
  #comunicados article {
    margin-bottom: 15px;
    border-left: 4px solid #0055a5;
    padding-left: 15px;
    cursor: pointer;
    background-color: #f9f9f9;
    border-radius: 4px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    transition: background-color 0.3s ease;
  }
  #comunicados article:hover {
    background-color: #e0e7ff;
  }
  #comunicados h3 {
    margin-top: 0;
    color: #003366;
    user-select: none;
  }
  #comunicados p {
    margin: 8px 0 0;
    color: #555;
    display: none;
  }
  #comunicados article.active p {
    display: block;
  }
  /* Contacto */
  #contacto ul li a {
    color: #0055a5;
    text-decoration: none;
    font-weight: bold;
  }
  #contacto ul li a:hover {
    text-decoration: underline;
  }
  iframe {
    border-radius: 8px;
    margin-top: 20px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    width: 100%;
    height: 300px;
    border: none;
    clear: both;
  }
  /* Scroll interno para sections */
  section::-webkit-scrollbar {
    width: 8px;
  }
  section::-webkit-scrollbar-thumb {
    background-color: #0055a5;
    border-radius: 4px;
  }
  @media(max-width: 700px) {
    #inicio {
      flex-direction: column;
      align-items: center;
    }
    #inicio img {
      width: 80%;
      margin-bottom: 20px;
    }
    #inicio div {
      width: 100%;
    }
    .section-image {
      float: none;
      display: block;
      margin: 0 auto 20px auto;
      max-width: 90%;
    }
  }
</style>
</head>
<body>

<header>
  <img src="logo-tarkett.png" alt="Logo Tarkett" />
  <h1>TARKETT MANUFACTURING MEXICO</h1>
</header>

<nav>
  <a href="#" data-target="inicio" class="active">Inicio</a>
  <a href="#" data-target="quienes-somos">Quiénes somos</a>
  <a href="#" data-target="procesos">Procesos</a>
  <a href="#" data-target="comunicados">Comunicados</a>
  <a href="#" data-target="contacto">Contacto</a>
</nav>

<main>
  <section id="inicio" class="active" tabindex="0">
    <div id="inicio" >
      <img src="planta1.jpg" alt="Imagen planta Tarkett lado izquierdo" />
      <div>
        <h2>Bienvenidos</h2>
        <p><strong>TARKETT MANUFACTURING MEXICO</strong> es una planta dedicada a la manufactura industrial dentro del grupo Tarkett. Nos especializamos en procesos de producción de alta calidad, cumpliendo con los más altos estándares internacionales.</p>
      </div>
      <img src="planta2.jpg" alt="Imagen planta Tarkett lado derecho" />
    </div>
  </section>

  <section id="quienes-somos" tabindex="0">
    <h2>Quiénes somos</h2>
    <img src="mision-vision.jpg" alt="Imagen misión y visión" class="section-image" />
    <p>Somos una unidad operativa estratégica del grupo Tarkett en México. Nuestra planta ubicada en Iztacalco, Ciudad de México, está enfocada en mantener operaciones eficientes, seguras y sustentables.</p>

    <h3>Misión</h3>
    <p>Fabricar productos de alta calidad mediante procesos seguros, responsables y orientados a la mejora continua, contribuyendo al liderazgo global del grupo Tarkett.</p>

    <h3>Visión</h3>
    <p>Ser una planta modelo en manufactura industrial dentro del grupo Tarkett, destacando por su excelencia operativa, compromiso ambiental y cultura de innovación.</p>

    <h3>Valores</h3>
    <ul>
      <li><strong>Seguridad:</strong> Priorizamos el bienestar de nuestro equipo en todo momento.</li>
      <li><strong>Calidad:</strong> Nos comprometemos con estándares elevados en cada proceso.</li>
      <li><strong>Integridad:</strong> Actuamos con ética, transparencia y responsabilidad.</li>
      <li><strong>Innovación:</strong> Promovemos la mejora continua y la eficiencia operativa.</li>
      <li><strong>Sustentabilidad:</strong> Operamos con respeto por el medio ambiente y la comunidad.</li>
    </ul>
  </section>

  <section id="procesos" tabindex="0">
    <h2>Nuestros Procesos</h2>
    <img src="procesos.jpg" alt="Imagen procesos de producción" class="section-image" />
    <ul>
      <li>Producción de recubrimientos y pisos vinílicos</li>
      <li>Control de calidad en línea</li>
      <li>Logística interna y distribución a otras unidades</li>
      <li>Mantenimiento industrial y mejora continua</li>
    </ul>
  </section>

  <section id="comunicados" tabindex="0">
    <h2>Comunicados</h2>
    <img src="comunicados.jpg" alt="Imagen comunicados" class="section-image" />
    <article>
      <h3>15 de agosto de 2025 - Actualización de protocolos de seguridad</h3>
      <p>Se han implementado nuevas medidas para garantizar la seguridad de todos los colaboradores en planta. Es fundamental cumplirlas al 100%.</p>
    </article>
    <article>
      <h3>1 de septiembre de 2025 - Mantenimiento programado</h3>
      <p>El próximo fin de semana se realizará mantenimiento en las líneas de producción, por lo que las operaciones estarán detenidas temporalmente.</p>
    </article>
    <article>
      <h3>28 de agosto de 2025 - Nueva certificación de calidad</h3>
      <p>La planta ha obtenido una certificación internacional que reconoce nuestro compromiso con la calidad y la mejora continua.</p>
    </article>
  </section>

  <section id="contacto" tabindex="0">
    <h2>Contacto</h2>
    <img src="contacto.jpg" alt="Imagen de oficina/contacto" class="section-image" />
    <p>Para asuntos administrativos o corporativos, puede contactarnos en:</p>
    <ul>
      <li><strong>Email:</strong> <a href="mailto:tarkettmexico9@gmail.com">tarkettmexico9@gmail.com</a></li>
      <li><strong>Ubicación:</strong> Canela 229, Iztacalco, Ciudad de México, México</li>
    </ul>
    <h3>Ubicación en el mapa</h3>
    <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3763.1863953338554!2d-99.0996792!3d19.3981265!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x85d1fdaf9c03d173%3A0x464be0c2fdf0dd12!2sCanela%20229%2C%20Granjas%20M%C3%A9xico%2C%20Iztacalco%2C%2008400%20Ciudad%20de%20M%C3%A9xico%2C%20CDMX%2C%20M%C3%A9xico!5e0!3m2!1ses-419!2smx!4v1693768892505!5m2!1ses-419!2smx"
      allowfullscreen=""
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"></iframe>
  </section>
</main>

<footer style="text-align:center; padding:10px 0; background:#003366; color:white; font-size:0.9rem;">
  &copy; 2025 TARKETT MANUFACTURING MEXICO. Todos los derechos reservados.
</footer>

<script>
  const sections = Array.from(document.querySelectorAll('main section'));
  const navLinks = document.querySelectorAll('nav a');

  let currentIndex = 0;

  function showSection(index) {
    if(index < 0) index = sections.length - 1;
    if(index >= sections.length) index = 0;
    currentIndex = index;

    sections.forEach((sec, i) => {
      sec.classList.toggle('active', i === currentIndex);
    });

    navLinks.forEach((link, i) => {
      link.classList.toggle('active', i === currentIndex);
    });

    // Focus on the active section for accessibility
    sections[currentIndex].focus();
  }

  navLinks.forEach((link, i) => {
    link.addEventListener('click', e => {
      e.preventDefault();
      showSection(i);
    });
  });

  // Comunicados toggle
  const comunicadosArticles = document.querySelectorAll('#comunicados article');
  comunicadosArticles.forEach(article => {
    article.addEventListener('click', () => {
      article.classList.toggle('active');
    });
  });

  // Inicializar
  showSection(0);
</script>

</body>
</html>
