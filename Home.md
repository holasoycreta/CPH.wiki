<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CPH</title>
  <center>   <img src=logo.png>
</center>
  <style>
    body {
      font-family: 'Times New Roman', Times, serif;
      margin: 0;
      background-color: #d6d6d6;
    }
    header {
      background-color: #08253f;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      background-color: #4d8a99;
      display: flex;
      justify-content: center;
    }
    nav a {
      padding: 14px 20px;
      display: inline-block;
      color: white;
      text-decoration: none;
      transition: background 0.3s;
    }
    nav a:hover {
      background-color: #4f6dcf;
    }
    section {
      display: none;
      padding: 20px;
    }
    section.active {
      display: block;
    }
    footer {
      background-color: #1e3d59;
      color: white;
      text-align: center;
      padding: 10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Cercos Perimétricos Huacho</h1>
    <p>Seguridad y confianza para tu propiedad</p>
  </header>
  
  <nav>
    <a href="#" onclick="showSection('inicio')">Inicio</a>
    <a href="#" onclick="showSection('servicios')">Servicios</a>
    <a href="#" onclick="showSection('galeria')">Galería</a>
    <a href="#" onclick="showSection('nosotros')">Nosotros</a>
    <a href="#" onclick="showSection('contacto')">Contacto</a>
  </nav>

  <section id="inicio" class="active">
    <h2>¡Evita la invasión con nosotros! </h2>
    <p>
        <li>📍Cercos prefabricados de concreto armado.</li>
        <li>📍Instalación en tiempo record.</li>
        <li>📍Económicos.</li>
        <li>📍Altura de 2.5 y 3 mts.</li>
        <li>📍Elaborado con cemento antisalitre.</li>
        <li>📍Alta resistencia antisísmica.</li>
        <li>📍Materiales 100% peruanos.</li>
        <li>❌NO TRABAJAMOS CON INSUMOS CHINOS❌
</li>
</p>
  </section>

  <section id="servicios">
    <h2>Nuestros Servicios</h2>
    <ul>
      <li>Medición de su terreno.</li>
      <li>Visita técnica sin costo adicional.</li>
      <li>Fabricación de cercos de malla electrosoldada.</li>
      <li>Fabricación de cercos de concreto pre-fabricado.</li>
      <li>Fabricación de columnas antisísmicas.</li>
      <li>Mantenimiento y reparación de cercos según la garantía.</li>
      <li>Proyectos personalizados.</li>
      <li>Elaboración de puertas y portones de fierro a medida.</li>
      <li>Construcción de columnas para portones de fierro.</li>
    </ul>
    <h2>Incluye:</h2>
    <ul>
        <li>✅Materiales de base</li>
        <li>✅Excavación </li>
        <li>✅Servicio de instalación</li>
    </ul>
    <h2>Altura:</h2>
    <ul>
        <li>⬆️A. de 2.5 metros.</li>
        <li>⬆️A. de 3.0 metros.</li>
    </ul>
  </section>

  <section id="galeria">
    <h2>Galería de Trabajos</h2>
    <p>Aquí verás algunos de nuestros proyectos:</p>
    <img src="antes.PNG" alt="Antes del servicio:">
    <img src="dsp.PNG" alt="Cerco terminado:">
    <img src="d1.PNG" alt="">
    <img src="d2.PNG" alt="">
    <img src="d3.PNG" alt="">
  </section>

  <section id="nosotros">
    <h2>Sobre Nosotros</h2>
    <p>Somos una empresa fundada en el 2016. Todos estos años de experiencia nos han ayudado a brindar soluciones en seguridad perimétrica en Huacho y todo el Norte Chico. Nuestro equipo está comprometido con la excelencia y la satisfacción del cliente.</p>
  </section>

  <section id="contacto">
    <h2>Contáctanos</h2>
    <p>Facebook: Cercos Perimétricos Huacho</p>
    <p>Teléfono: +51 999 103 433 / +51 955 138 288</p>
    <p>Dirección: Av. Ceferino Ramirez 458, Santa María, Huaura - Lima</p>
  </section>

  <footer>
    <p>&copy; 2025 Cercos Perimétricos Huacho. Todos los derechos reservados.</p>
  </footer>

  <script>
    function showSection(id) {
      const sections = document.querySelectorAll('section');
      sections.forEach(section => {
        section.classList.remove('active');
      });
      document.getElementById(id).classList.add('active');
    }
  </script>
</body>
</html>
