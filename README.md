<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Girasoles para mi esposa</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;700&family=Open+Sans:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fff9ef;
      --accent:#F6C84C;
      --leaf:#7BB26A;
      --text:#2b2b2b;
      --card:#ffffff;
      --glass: rgba(255,255,255,0.6);
    }
    html,body{height:100%;margin:0;font-family: "Open Sans", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;}
    body{
      background: radial-gradient(circle at 10% 10%, #fffef7 0%, var(--bg) 40%, #fff9ef 100%);
      color:var(--text);
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
    }
    .card{
      max-width:920px;
      width:100%;
      background: linear-gradient(180deg, rgba(255,255,255,0.85), rgba(255,255,255,0.95));
      border-radius:18px;
      box-shadow: 0 10px 30px rgba(12,12,12,0.12);
      padding:28px;
      display:grid;
      grid-template-columns: 1fr 380px;
      gap:20px;
      align-items:stretch;
    }
    @media (max-width:880px){
      .card{grid-template-columns:1fr; padding:20px;}
      .side{order:-1}
    }
    .left{
      padding:18px;
    }
    .title{
      font-family: "Dancing Script", cursive;
      font-size:46px;
      margin:0 0 8px 0;
      color:#cf8b18;
      text-shadow: 0 2px 0 rgba(255,255,255,0.45);
      letter-spacing:0.6px;
    }
    .subtitle{
      margin:0 0 18px 0;
      font-weight:600;
      color:#6b4b1b;
    }
    .poem{
      background: linear-gradient(180deg, rgba(246,200,76,0.04), rgba(123,178,106,0.02));
      padding:16px;
      border-radius:12px;
      line-height:1.6;
      font-size:18px;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.6);
    }
    .poem p{margin:10px 0;}
    .poem .line-italic{font-style:italic;color:#4a3b1a;}
    .actions{
      margin-top:16px;
      display:flex;
      gap:10px;
      flex-wrap:wrap;
    }
    .btn{
      background:var(--accent);
      color:#2b2b2b;
      border:none;
      padding:10px 14px;
      border-radius:10px;
      cursor:pointer;
      font-weight:700;
      box-shadow:0 6px 14px rgba(246,200,76,0.18);
      transition:transform .12s ease;
    }
    .btn:hover{transform:translateY(-3px);}
    .btn.secondary{
      background:transparent;
      border:2px solid rgba(123,178,106,0.12);
      color:var(--text);
      font-weight:600;
      box-shadow:none;
    }
    .side{
      display:flex;
      flex-direction:column;
      align-items:center;
      justify-content:center;
      gap:14px;
      padding:10px;
    }
    .sunflower-wrap{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;}
    .sunflower{width:120px;height:120px;filter:drop-shadow(0 6px 12px rgba(0,0,0,0.08));transition:transform .25s ease;cursor:default;}
    .sunflower:hover{transform:translateY(-8px) rotate(-6deg) scale(1.02);}
    .note{
      font-size:14px;
      background:var(--glass);
      padding:12px;
      border-radius:10px;
      text-align:center;
      width:100%;
      box-shadow: 0 4px 10px rgba(0,0,0,0.04);
    }
    .heart{
      font-size:28px;
      transform-origin:center;
      display:inline-block;
      transition:transform .18s ease;
    }
    .floating{
      animation:float 4s ease-in-out infinite;
    }
    @keyframes float{
      0%{transform:translateY(0)}
      50%{transform:translateY(-8px)}
      100%{transform:translateY(0)}
    }

    /* small footer */
    .credits{font-size:12px;color:#6b6b6b;margin-top:12px;text-align:center;}
    /* copyable hidden text */
    #hiddenText{position:fixed;left:-9999px;top:-9999px;opacity:0}
  </style>
</head>
<body>
  <div class="card" role="article" aria-label="Tarjeta de girasoles para mi esposa">
    <div class="left">
      <h1 class="title">Para mi amor</h1>
      <div class="subtitle">Un girasol para cada sonrisa que me regalas</div>

      <div class="poem" id="poem">
        <p class="line-italic">Mi vida, mi paz — te escribo con pétalos de sol.</p>
        <p>Cada amanecer me recuerda a ti: calor en el alma, luz en la mirada y la certeza de que, donde estés, florezco.</p>
        <p>Me encanta cómo tu risa convierte mis días comunes en jardines. Me encanta tu mano sosteniendo la mía cuando el mundo duda.</p>
        <p><strong>Eres mi girasol:</strong> firme, hermosa, siempre buscando la luz. Gracias por enseñarme a amar con valentía.</p>
        <p style="margin-top:10px;font-weight:700;color:#7b4b1b;">Te amo hoy, mañana y en todos los amaneceres que nos esperan. <span class="heart floating" aria-hidden="true">❤️</span></p>
      </div>

      <div class="actions" role="group" aria-label="Acciones">
        <button class="btn" id="copyBtn">Copiar mensaje</button>
        <button class="btn secondary" id="downloadBtn">Descargar .html</button>
        <button class="btn" id="togglePoem">Ver versión corta</button>
      </div>

      <div class="credits">Envía esto por mensaje o abre el archivo en el navegador y comparte la pantalla. 🌻</div>
    </div>

    <aside class="side" aria-hidden="false">
      <div class="sunflower-wrap" role="img" aria-label="Girasoles">
        <!-- Repite el mismo SVG con tamaños distintos -->
        <svg class="sunflower" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <!-- pétalos -->
          <g transform="translate(100,100)">
            <g id="petals">
              <!-- 16 pétalos -->
              <!-- generated by repeating a path rotated -->
              <g fill="#F6C84C" stroke="#E09E25" stroke-width="1">
                <path d="M0 -58 C14 -78 34 -78 46 -58 C50 -52 46 -30 30 -18 C12 -4 -12 -4 -30 -18 C-46 -30 -50 -52 -46 -58 C-34 -78 -14 -78 0 -58 Z"/>
              </g>
              <g transform="rotate(22.5)"><use href="#petals" /></g>
              <g transform="rotate(45)"><use href="#petals" /></g>
              <g transform="rotate(67.5)"><use href="#petals" /></g>
              <g transform="rotate(90)"><use href="#petals" /></g>
              <g transform="rotate(112.5)"><use href="#petals" /></g>
              <g transform="rotate(135)"><use href="#petals" /></g>
              <g transform="rotate(157.5)"><use href="#petals" /></g>
              <g transform="rotate(180)"><use href="#petals" /></g>
              <g transform="rotate(202.5)"><use href="#petals" /></g>
              <g transform="rotate(225)"><use href="#petals" /></g>
              <g transform="rotate(247.5)"><use href="#petals" /></g>
              <g transform="rotate(270)"><use href="#petals" /></g>
              <g transform="rotate(292.5)"><use href="#petals" /></g>
              <g transform="rotate(315)"><use href="#petals" /></g>
              <g transform="rotate(337.5)"><use href="#petals" /></g>
            </g>
            <!-- centro -->
            <circle cx="0" cy="0" r="30" fill="#6a3d12" />
            <circle cx="0" cy="0" r="18" fill="#4b2e0b" opacity="0.9"/>
            <!-- hojas -->
            <g transform="translate(-58,36) rotate(-18)">
              <path d="M0 0 C -30 -20 -48 -8 -60 8 C -42 4 -26 18 0 30" fill="#7BB26A"/>
            </g>
            <g transform="translate(58,36) scale(-1,1) rotate(-18)">
              <path d="M0 0 C -30 -20 -48 -8 -60 8 C -42 4 -26 18 0 30" fill="#7BB26A"/>
            </g>
          </g>
        </svg>

        <!-- second -->
        <svg class="sunflower" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <g transform="translate(100,100)">
            <g fill="#F6C84C" stroke="#D88E20" stroke-width="0.8">
              <path d="M0 -50 C12 -68 30 -68 42 -50 C46 -44 42 -26 28 -16 C12 -4 -12 -4 -28 -16 C-42 -26 -46 -44 -42 -50 C-30 -68 -12 -68 0 -50 Z"/>
            </g>
            <g transform="rotate(30)"><use href="#petals" /></g>
            <circle cx="0" cy="0" r="28" fill="#7a4410"/>
            <circle cx="0" cy="0" r="14" fill="#4b2e0b"/>
          </g>
        </svg>

        <!-- third (smaller) -->
        <svg class="sunflower" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <g transform="translate(100,100) scale(0.9)">
            <g fill="#F6D76B" stroke="#E2A730" stroke-width="0.9">
              <path d="M0 -52 C16 -72 36 -72 48 -52 C52 -46 48 -28 34 -18 C16 -6 -8 -6 -34 -18 C-48 -28 -52 -46 -48 -52 C-36 -72 -16 -72 0 -52 Z"/>
            </g>
            <circle cx="0" cy="0" r="26" fill="#7a4a12"/>
            <circle cx="0" cy="0" r="12" fill="#412510"/>
          </g>
        </svg>
      </div>

      <div class="note">Puedes copiar el texto y pegarlo en un mensaje, o descargar este archivo para compartirlo.</div>
    </aside>
  </div>

  <!-- texto oculto para copiar -->
  <textarea id="hiddenText" readonly>
Mi vida, mi paz — te escribo con pétalos de sol.
Cada amanecer me recuerda a ti: calor en el alma, luz en la mirada y la certeza de que, donde estés, florezco.
Me encanta cómo tu risa convierte mis días comunes en jardines. Me encanta tu mano sosteniendo la mía cuando el mundo duda.
Eres mi girasol: firme, hermosa, siempre buscando la luz. Gracias por enseñarme a amar con valentía.
Te amo hoy, mañana y en todos los amaneceres que nos esperan. ❤️
  </textarea>

  <script>
    const copyBtn = document.getElementById('copyBtn');
    const hidden = document.getElementById('hiddenText');
    copyBtn.addEventListener('click', async () => {
      try {
        hidden.select();
        hidden.setSelectionRange(0, hidden.value.length);
        await navigator.clipboard.writeText(hidden.value);
        copyBtn.textContent = 'Copiado ✓';
        setTimeout(()=> copyBtn.textContent = 'Copiar mensaje', 1800);
      } catch (e) {
        // Fallback
        hidden.select();
        document.execCommand('copy');
        copyBtn.textContent = 'Copiado ✓';
        setTimeout(()=> copyBtn.textContent = 'Copiar mensaje', 1800);
      }
    });

    // Descargar el HTML como archivo
    const downloadBtn = document.getElementById('downloadBtn');
    downloadBtn.addEventListener('click', () => {
      const html = `<!doctype html>` + document.documentElement.outerHTML;
      const blob = new Blob([html], {type: 'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'girasoles-para-mi-esposa.html';
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
      downloadBtn.textContent = 'Descargando...';
      setTimeout(()=> downloadBtn.textContent = 'Descargar .html', 1400);
    });

    // Alternar versión corta del poema
    const toggleBtn = document.getElementById('togglePoem');
    const poem = document.getElementById('poem');
    let short = false;
    const fullText = poem.innerHTML;
    const shortText = `<p class="line-italic">Eres mi luz y mi lugar seguro.</p><p style="font-weight:700;color:#7b4b1b;">Te amo hoy y siempre. ❤️</p>`;
    toggleBtn.addEventListener('click', ()=>{
      short = !short;
      poem.innerHTML = short ? shortText : fullText;
      toggleBtn.textContent = short ? 'Ver versión larga' : 'Ver versión corta';
    });
  </script>
</body>
</html>
