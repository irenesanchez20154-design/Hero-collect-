# Hero-collect-
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Hero Collect, figuras, ropa y objetos de colección inspirados en el cine.">
  <title>Hero Collect | Tu universo. Tu colección.</title>

  <style>
    :root {
      --fondo: #f0eee8;
      --oscuro: #21172e;
      --morado: #34204f;
      --naranja: #e98b4e;
      --lavanda: #e9e1f3;
    }

    * { box-sizing: border-box; }
    [hidden] { display: none !important; }
    [id] { scroll-margin-top: 16px; }
    body { margin: 0; background: var(--fondo); color: var(--oscuro); font: 1rem/1.6 system-ui, sans-serif; }
    a { color: inherit; }
    a:focus-visible { outline: 3px solid currentColor; outline-offset: 4px; }
    img { display: block; max-width: 100%; height: auto; }
    h1, h2, h3 { line-height: 1.12; margin: 0 0 .55em; }
    h1 { font-size: clamp(2.7rem, 7vw, 5rem); letter-spacing: -.05em; }
    h2 { font-size: clamp(1.9rem, 4vw, 3rem); }
    h3 { font-size: 1.25rem; }
    p { margin: 0 0 1rem; }

    .contenedor { width: min(1120px, calc(100% - 36px)); margin: auto; }
    .seccion { padding: clamp(36px, 6vw, 76px) 0; }
    .oscuro { background: var(--oscuro); color: white; }
    .morado { background: var(--morado); color: white; }
    .lavanda { background: var(--lavanda); }
    .acento { color: var(--naranja); }

    .barra, nav, .acciones {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px 18px;
    }

    .barra { justify-content: space-between; padding: 18px 0; }
    .logo { width: 155px; }
    nav a { padding: 4px 0; font-weight: 750; text-decoration: none; }
    nav a:hover { color: var(--naranja); }

    .dos-columnas {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      align-items: center;
      gap: clamp(22px, 5vw, 56px);
    }

    .dos-columnas > img { width: 100%; border-radius: 14px; }
    .portada { background: linear-gradient(115deg, var(--oscuro), var(--morado)); color: white; }
    .etiqueta { font-size: .83rem; font-weight: 800; text-transform: uppercase; letter-spacing: .07em; }

    .boton {
      display: inline-block;
      padding: 10px 16px;
      border-radius: 7px;
      background: var(--naranja);
      color: var(--oscuro);
      font-weight: 800;
      text-decoration: none;
    }

    .boton:hover { filter: brightness(1.12); }
    .boton-morado { background: var(--morado); color: white; }
    .rejilla { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
    .universos { grid-template-columns: repeat(5, minmax(0, 1fr)); }

    .tarjeta {
      display: block;
      overflow: hidden;
      border-radius: 14px;
      background: white;
      box-shadow: 0 4px 16px #21172e15;
      text-decoration: none;
    }

    .tarjeta img { width: 100%; aspect-ratio: 1; object-fit: cover; }
    .contenido { padding: 16px; }
    .universos a:hover, .tarjeta:target { outline: 3px solid var(--morado); }

    /* El enlace #hero-box abre una vista propia dentro de este HTML. */
    #hero-box { display: none; }
    #hero-box:target { display: block; }
    main:has(#hero-box:target) > section:not(#hero-box) { display: none; }

/* El enlace #catalogo abre una vista propia dentro de este HTML. */
    #catalogo { display: none; }
    #catalogo:target { display: block; }
    main:has(#catalogo:target) > section:not(#catalogo) { display: none; }
/* El enlace #nosotros  abre una vista propia dentro de este HTML. */
    #nosotros { display: none; }
    #nosotros:target { display: block; }
    main:has(#nosotros:target) > section:not(#nosotros) { display: none; }


    .cuenta {
      margin-top: 40px;
      padding: clamp(20px, 5vw, 42px);
      border: 1px solid #b598ce70;
      border-radius: 20px;
      background: radial-gradient(ellipse at top right, #644080, transparent 65%), var(--oscuro);
      color: white;
    }

    .cuenta h3 { margin-bottom: 8px; font-size: clamp(1.7rem, 5vw, 3rem); }
    .cuenta .etiqueta { color: #ffc294; }
    .fecha-estreno { color: #eadff2; }

    .reloj {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 8px;
      max-width: 600px;
      margin-top: 20px;
      text-align: center;
    }

    .reloj div {
      padding: 10px 4px;
      border: 1px solid #ffffff25;
      border-radius: 10px;
      background: #ffffff10;
    }

    .reloj strong {
      display: block;
      color: #ffc294;
      font-size: clamp(1.25rem, 5vw, 2.5rem);
      font-variant-numeric: tabular-nums;
    }

    .reloj span { font-size: .82rem; }
    #aviso-estreno { margin: 16px 0 0; }
    .fuente-estreno { display: inline-block; margin-top: 16px; }
    summary { cursor: pointer; font-weight: 800; }
    details { border-bottom: 1px solid #b3a0c5; padding: 12px 0; }
    details p { margin: 8px 0 0; }
    footer { padding-bottom: 20px; }

    @media (max-width: 850px) {
      .rejilla { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    @media (max-width: 520px) {
      .dos-columnas, .rejilla { grid-template-columns: 1fr; }
      .universos { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
  </style>
</head>

<body>
  <header class="oscuro">
    <div class="contenedor barra">
      <a class="logo" href="#inicio">
        <img src="logo.webp" width="563" height="142" alt="Hero Collect, inicio">
      </a>

      <nav aria-label="Menú principal">
        <a href="#inicio">Inicio</a>
        <a href="#universos">Universos</a>
        <a href="#catalogo">Catálogo</a>
        <a href="#hero-box">Hero Box</a>
        <a href="#nosotros">Nosotros</a>
        <a href="#contacto">Contacto</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="inicio" class="seccion portada">
      <div class="contenedor dos-columnas">
        <div>
          <p class="etiqueta acento">Coleccionismo cinematográfico</p>
          <h1>Tu universo.<br><span class="acento">Tu colección.</span></h1>
          <p>Figuras, ropa y objetos de colección para llevar tus películas favoritas más allá de la pantalla.</p>

          <div class="acciones">
            <a class="boton" href="#universos">Explorar universos</a>
            <a class="boton" href="#catalogo">Ver catálogo</a>
            <a class="boton" href="#hero-box">Descubrir Hero Box</a>
          </div>
        </div>

        <img src="hero.webp" width="1536" height="1024" fetchpriority="high"
             alt="Explorador espacial junto a una esfera iluminada">
      </div>
    </section>
<p>
	<div class="contenedor">
        <aside class="cuenta" aria-labelledby="titulo-estreno">
          <p class="etiqueta">Próximo estreno · Marvel Studios</p>
          <h3 id="titulo-estreno">Avengers: Secret Wars</h3>

          <p class="fecha-estreno">
            Estreno previsto en España el <time datetime="2027-12-17">17 de diciembre de 2027</time>.
          </p>

          <div class="reloj" id="reloj" role="timer" aria-label="Cuenta atrás para el estreno">
            <div><strong id="dias">—</strong><span>Días</span></div>
            <div><strong id="horas">—</strong><span>Horas</span></div>
            <div><strong id="minutos">—</strong><span>Minutos</span></div>
            <div><strong id="segundos">—</strong><span>Segundos</span></div>
          </div>
 				<p>
          <p id="aviso-estreno" role="status" hidden></p>
          <noscript><p>Activa JavaScript en la vista previa para ver la cuenta atrás.</p></noscript>

          <a class="boton" href="https://www.discine.es/ano/2027/downhill/ia794">
            Consultar fecha de estreno
          </a>
        </aside>
      </div>
    </section>

    <section id="universos" class="seccion">
      <div class="contenedor">
        <h2>Explora los universos</h2>

        <div class="rejilla universos">
          <a class="tarjeta" href="#terror">
            <img src="universo-3.webp" alt="Jack Torrance asoma por la puerta en El resplandor">
            <div class="contenido"><h3>Terror</h3></div>
          </a>
          <a class="tarjeta" href="#ciencia-ficcion">
            <img src="universo-4.webp" alt="Dos exploradores en el desierto de Dune">
            <div class="contenido"><h3>Ciencia ficción</h3></div>
          </a>
          <a class="tarjeta" href="#distopia">
            <img src="universo-5.webp" alt="Un grupo corre hacia el muro de un laberinto">
            <div class="contenido"><h3>Distopía</h3></div>
          </a>
          <a class="tarjeta" href="#superheroes">
            <img src="universo-6.webp" alt="Personajes de cómic reunidos en un ascensor">
            <div class="contenido"><h3>Superhéroes</h3></div>
          </a>
          <a class="tarjeta" href="#culto">
            <img src="universo-7.webp" alt="Cartel de La guerra de las galaxias">
            <div class="contenido"><h3>Fantasía y culto</h3></div>
          </a>
        </div>
      </div>
    </section>

    <section id="catalogo" class="seccion lavanda">
      <div class="contenedor">
        <h2>Catálogo</h2>
        <p>Piezas de muestra con precios orientativos.</p>

        <div class="rejilla">
          <article class="tarjeta" id="terror">
            <img src="pieza-cartel.webp" alt="Cartel rojo con una entrada de cine ilustrada">
            <div class="contenido">
              <p class="etiqueta">Terror · Decoración</p>
              <h3>Cartel Medianoche</h3>
              <p>Inspirado en los cines de sesión nocturna.</p>
              <strong>14,90 €</strong>
            </div>
          </article>

          <article class="tarjeta" id="ciencia-ficcion">
            <img src="pieza-orbita.webp" alt="Lámpara esférica naranja con base oscura">
            <div class="contenido">
              <p class="etiqueta">Ciencia ficción · Decoración</p>
              <h3>Lámpara Órbita</h3>
              <p>Una esfera de luz cálida que recuerda a un pequeño planeta.</p>
              <strong>32,90 €</strong>
            </div>
          </article>

          <article class="tarjeta">
            <img src="pieza-vigia.webp" alt="Figura de explorador espacial con capa negra">
            <div class="contenido">
              <p class="etiqueta">Ciencia ficción · Figura</p>
              <h3>El Vigía</h3>
              <p>Un explorador espacial para tu vitrina.</p>
              <strong>39,90 €</strong>
            </div>
          </article>

          <article class="tarjeta" id="distopia">
            <img src="pieza-parche.webp" alt="Parche con un emblema naranja en forma de diamante">
            <div class="contenido">
              <p class="etiqueta">Distopía · Accesorio</p>
              <h3>Parche Sector 09</h3>
              <p>Un emblema bordado para mochilas y chaquetas.</p>
              <strong>8,90 €</strong>
            </div>
          </article>

          <article class="tarjeta" id="superheroes">
            <img src="pieza-sudadera.webp" alt="Sudadera negra con un emblema violeta">
            <div class="contenido">
              <p class="etiqueta">Superhéroes · Ropa</p>
              <h3>Sudadera Alter Ego</h3>
              <p>Inspirada en las dobles identidades de los superhéroes.</p>
              <strong>34,90 €</strong>
            </div>
          </article>

          <article class="tarjeta" id="culto">
            <img src="pieza-lamina.webp" alt="Ilustración de un portal iluminado entre montañas">
            <div class="contenido">
              <p class="etiqueta">Fantasía y culto · Decoración</p>
              <h3>Lámina Umbral</h3>
              <p>Un portal a un mundo de fantasía.</p>
              <strong>16,90 €</strong>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="hero-box" class="seccion morado">
      <div class="contenedor dos-columnas">
        <div>
          <p class="etiqueta acento">Caja sorpresa temática</p>
          <h2>Hero Box</h2>
          <h3>Expedición Órbita</h3>
          <p>Una edición conceptual inspirada en los viajes espaciales.</p>

          <ul>
            <li>Figura de explorador para vitrina.</li>
            <li>Parche de expedición.</li>
            <li>Tarjeta ilustrada de la misión.</li>
          </ul>

          <div class="acciones">
            <a class="boton" href="#inicio">Volver a Inicio</a>
            <a class="boton" href="#catalogo">Ver catálogo</a>
            <a href="#contacto">Consultar sobre Hero Box</a>
          </div>
        </div>

        <img src="caja.webp" width="1000" height="667"
             alt="Caja morada con una figura, un parche y una tarjeta ilustrada">
      </div>

      </section>

<p>
    <section id="nosotros" class="caja">
      <div class="contenedor dos-columnas">
        <div>
          <h2>El cine sigue después de los créditos.</h2>
          <p>Hero Collect es un proyecto académico de tienda de merchandising cinematográfico. Organizamos las piezas por universos para que puedas reunir objetos de las historias que más te gustan.</p>
          <a class="boton boton-morado" href="#catalogo">Explorar el catálogo</a>
        </div>

        <article class="tarjeta">
          <img src="alex.webp" alt="Retrato ilustrativo de Alex rodeado de carteles de cine">
          <div class="contenido">
            <p class="etiqueta"><b>Caso de uso simulado</b></p>
            <h3><i>LA COLECCIÓN DE ALEX</i></h3>
            <p>Alex elige El Vigía para su vitrina, la Lámpara Órbita para su estantería y el Parche Sector 09 para su mochila.</p>
          </div>
        </article>
      </div>
    </section>
<p>
<p>
    <section id="contacto" class="seccion lavanda">
      <div class="contenedor dos-columnas">
        <div>
          <h2>Contacto</h2>
          <p>Cuéntanos qué universo te gustaría ver o escríbenos si tienes dudas sobre Hero Box.</p>

          <a class="boton boton-morado"
             href="https://hero-collect.idf-ia-3989.chatgpt.site/contacto.html">
            Abrir formulario de contacto
          </a>
        </div>

        <aside aria-labelledby="preguntas">
          <h3 id="preguntas">Preguntas frecuentes</h3>
          <details>
            <summary>¿Puedo comprar las piezas?</summary>
            <p>Las piezas y sus precios son ejemplos del proyecto académico.</p>
          </details>
          <details>
            <summary>¿Qué incluye una Hero Box?</summary>
            <p>Cada edición reúne una selección de piezas de un mismo universo.</p>
          </details>
          <details>
            <summary>¿Cómo propongo un universo?</summary>
            <p>Abre el formulario y elige «Sugerencia».</p>
          </details>
        </aside>
      </div>
    </section>
  </main>

  <footer class="oscuro">
    <div class="contenedor">
      <div class="barra">
        <a class= "boton" href="#inicio">Volver a Inicio</a>

        <nav aria-label="Menú secundario">
          <a href="#catalogo">Catálogo</a>
          <a href="#hero-box">Hero Box</a>
          <a href="#preguntas">Preguntas frecuentes</a>
        </nav>
      </div>

      <p>Hero Collect · Proyecto académico · Madrid, España</p>
    </div>
  </footer>

  <script>
    (() => {
      // La cuenta acaba a medianoche del día previsto, hora peninsular.
      const estreno = Date.parse("2027-12-17T00:00:00+01:00");
      const reloj = document.getElementById("reloj");
      const aviso = document.getElementById("aviso-estreno");

      const cifras = ["dias", "horas", "minutos", "segundos"].map(id =>
        document.getElementById(id)
      );

      let intervalo;

      function actualizarCuenta() {
        const segundos = Math.ceil((estreno - Date.now()) / 1000);

        if (segundos <= 0) {
          clearInterval(intervalo);
          reloj.hidden = true;
          aviso.textContent = "Ya se ha alcanzado la fecha prevista de estreno.";
          aviso.hidden = false;
          return;
        }

        const valores = [
          Math.floor(segundos / 86400),
          Math.floor(segundos % 86400 / 3600),
          Math.floor(segundos % 3600 / 60),
          segundos % 60
        ];

        cifras.forEach((elemento, i) => {
          elemento.textContent = String(valores[i]).padStart(2, "0");
        });
      }

      intervalo = setInterval(actualizarCuenta, 1000);
      actualizarCuenta();
    })();
  </script>
</body>
</html>
