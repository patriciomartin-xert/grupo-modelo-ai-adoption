# Prompt y Especificación de Diseño: Presentación Roadmap Estratégico 2027 (Xertica.ai / Grupo Modelo)

Este documento contiene la especificación de diseño y el código fuente completo de la aplicación web interactiva de diapositivas (`roadmap2027.html`). Puedes adjuntar este archivo directamente en Claude o copiar y pegar las secciones siguientes.

---

## 1. Prompt para Claude

```text
Actúa como un Diseñador Frontend Senior y Director de Arte Web de clase mundial (especializado en Swiss Modernism, diseño corporativo para C-level y sistemas interactivos para empresas como Figma, Linear o Stripe).

A continuación te entrego el diseño completo y el código fuente de una presentación interactiva web de alto impacto ("Roadmap Estratégico 2027"). 

Por favor, analiza este sistema de diseño y utilízalo como referencia canónica para [INSERTAR AQUÍ LO QUE QUIERAS QUE CLAUDE HAGA, EJ: "crear una nueva lámina sobre X tema", "replicar este estilo en una nueva presentación", "adaptar este código a otro cliente"].

### Características Principales del Sistema de Diseño:
1. Identidad Visual & Swiss Modernism:
   - Fondo: Tono marfil/hueso cálido elegante (#FBF9F4 / #F8F6F0) que evita la fatiga visual del blanco puro.
   - Tipografía: Arimo para títulos display monumentales, Inter para cuerpo de lectura y JetBrains Mono para metadatos, tags y métricas técnicas.
   - Acento Primario: Azul eléctrico corporativo (#1652F0 / #0047FF), tinta negra profunda (#0F172A) y toques esmeralda (#10B981) o ámbar para estados.
   - Retícula y Contenedores: Tarjetas limpias con bordes sutiles (border-slate-200/80), radios suaves (rounded-2xl / rounded-3xl), sombras difusas multicapa (box-shadow suave de elevación).

2. Experiencia e Interactividad:
   - Lienzo 16:9 Escalable: Todo el viewport se ajusta automáticamente a cualquier resolución mediante transform: scale() manteniendo la proporción sin solapar el dock ni generar scroll vertical.
   - Fondo interactivo con Canvas: Retícula arquitectónica con partículas sutiles que reaccionan con micro-movimientos al paso del cursor.
   - Navegación Integral: Flechas del teclado, barra espaciadora, números 1-8, gestos táctiles (swipe), hash URLs (#1, #2...) y modo pantalla completa (tecla F).
   - Componentes Visuales a Medida:
     * Lámina 1: Portada con stepper trienal interactivo y composición de mosaico de marca.
     * Lámina 2: Fórmula visual con operadores matemáticos y 3 pilares conectados por conductos SVG.
     * Lámina 3: Sándwich Isométrico 3D con animación de levitación continua (Microsoft 365 -> Capa SSO/DLP -> Gemini Enterprise).
     * Lámina 4: Motor 70-20-10 con engranajes SVG interactivos rotando a distintas velocidades relativas + Red Neural tipo Mind Map con nodos satélite.
     * Lámina 5: Blueprint arquitectónico de tubería (GE App -> Conectores -> GE Agent Platform / Vertex AI / BigQuery) y desglose de financiamiento Fondo GET.
     * Lámina 6: Riel ascendente / cinta transportadora industrial con 4 estaciones de arranque inmediato.
     * Lámina 7: Motor de Roadmap dinámico con barra de progreso segmentada, selector interactivo de 4 fases y matriz comparativa completa alternable.
     * Lámina 8: Cierre de alto impacto estilo página oficial ("Unlock Your AI Superpowers - Build the agentic enterprise").
```

---

## 2. Sistema de Diseño (Design Tokens)

### Colores
| Token | Valor Hex | Uso |
|---|---|---|
| `xe-ivory` / Fondo base | `#FBF9F4` | Fondo de la aplicación |
| `xe-warm` / Fondo de tarjetas | `#F8F6F0` | Relleno de contenedores secundarios |
| `xe-ink` / Texto principal | `#0F172A` | Títulos y lectura de alto contraste |
| `xe-slate` / Texto secundario | `#475569` | Bajadas y descripciones |
| `xe-blue` / Acento de marca | `#1652F0` | Botones activos, enlaces, nodos destacados |
| `xe-blue-dark` | `#0E3BB5` | Hover y estados de presión |
| `xe-border` | `rgba(226, 232, 240, 0.8)` | Delimitadores de módulos y tarjetas |
| `xe-green` | `#10B981` | Indicadores de hito y éxito |
| `xe-yellow` | `#FEEA3B` / `#FACC15` | Botón de acción principal / acento cálido |

### Tipografía
- **Display & Encabezados:** `'Arimo', -apple-system, BlinkMacSystemFont, sans-serif` (peso 600 y 700). Títulos en *sentence case*.
- **Lectura & UI:** `'Inter', system-ui, sans-serif` (peso 400 y 500).
- **Datos técnicos & Código:** `'JetBrains Mono', monospace` (peso 500, uppercase tracked para etiquetas y fechas).

---

## 3. Código Fuente Completo (`roadmap2027.html`)

A continuación se encuentra el archivo HTML completo y autocontenido (con Tailwind CSS, fuentes Google Fonts, Canvas animado, SVGs isométricos y lógica JavaScript):

```html
<!DOCTYPE html>
<html lang="es" class="h-full bg-[#F5F0E8]">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Grupo Modelo · Roadmap Estratégico IA 2027 | Xertica.ai</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Arimo:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
            display: ['Arimo', 'Helvetica Neue', 'Helvetica', 'Arial', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace']
          },
          colors: {
            xe: {
              paper: '#F5F0E8',
              white: '#FFFEF8',
              cream: '#F2EDD8',
              border: '#E3DFD5',
              borderDark: '#CDC7B9',
              ink: '#1E1E1E',
              gray: '#6E6B65',
              muted: '#8E8B84',
              blue: '#3D63AC',
              celeste: '#1899AF',
              magenta: '#C45BAA',
              coral: '#DE5B48',
              pink: '#E2B8D2',
              yellow: '#FAF338',
              orange: '#E37744',
              green: '#2E8B5A',
              teal: '#39C6AE',
              violet: '#5A4A96',
              gold: '#D97706'
            }
          }
        }
      }
    }
  </script>
  <style>
    :root {
      --xe-slide-bg: #F5F0E8;
      --xe-card-bg: #FFFEF8;
      --xe-border: #E3DFD5;
      --xe-ink: #1E1E1E;
      --xe-yellow: #FAF338;
      --xe-blue: #3D63AC;
      --xe-celeste: #1899AF;
      --xe-coral: #DE5B48;
      --xe-green: #2E8B5A;
      --xe-orange: #E37744;
      --xe-violet: #5A4A96;
      --lh-slide-title: 1.05;
      --ease-premium: cubic-bezier(0.16, 1, 0.3, 1);
    }

    * { box-sizing: border-box; }

    body {
      background-color: var(--xe-slide-bg);
      color: var(--xe-ink);
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overflow: hidden;
      user-select: none;
    }

    .display-title {
      font-family: 'Arimo', 'Helvetica Neue', Arial, sans-serif;
      font-weight: 700;
      letter-spacing: -0.025em;
      line-height: var(--lh-slide-title);
    }

    /* Top Global Progress Line */
    .progress-track {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: rgba(227, 223, 213, 0.8);
      z-index: 50;
    }

    .progress-fill {
      height: 100%;
      background: #1E1E1E;
      transition: width 0.4s var(--ease-premium);
    }

    /* Slide Viewport & Boundaries */
    .slide-viewport {
      position: relative;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
    }

    .slide {
      position: absolute;
      top: 4.75rem;
      bottom: 2rem;
      left: 3rem;
      right: 3rem;
      max-width: 1380px;
      margin-left: auto;
      margin-right: auto;
      opacity: 0;
      visibility: hidden;
      transform: translateY(14px);
      transition: opacity 0.35s var(--ease-premium), transform 0.35s var(--ease-premium), visibility 0.35s;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      pointer-events: none;
    }

    .slide.active {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
      z-index: 10;
    }

    /* Swiss Architectural Cards & Frames */
    .xe-card {
      background-color: var(--xe-card-bg);
      border: 1px solid var(--xe-border);
      border-radius: 12px;
      transition: transform 0.25s var(--ease-premium), box-shadow 0.25s var(--ease-premium), border-color 0.25s;
    }

    .xe-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px -4px rgba(30, 30, 30, 0.08);
      border-color: #CDC7B9;
    }

    /* Subtle ribbons */
    .ribbon-blue { border-top: 3px solid #3D63AC; }
    .ribbon-celeste { border-top: 3px solid #1899AF; }
    .ribbon-coral { border-top: 3px solid #DE5B48; }
    .ribbon-green { border-top: 3px solid #2E8B5A; }
    .ribbon-gold { border-top: 3px solid #D97706; }
    .ribbon-violet { border-top: 3px solid #5A4A96; }

    /* Interactive Buttons */
    .btn-xe-yellow {
      background-color: var(--xe-yellow);
      color: #1E1E1E;
      font-family: 'Inter', sans-serif;
      font-weight: 600;
      padding: 0.6rem 1.25rem;
      border-radius: 8px;
      border: 1px solid rgba(30, 30, 30, 0.12);
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      transition: all 0.2s var(--ease-premium);
      cursor: pointer;
    }
    .btn-xe-yellow:hover {
      background-color: #f5ed20;
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(250, 243, 56, 0.4);
    }

    .btn-xe-outline {
      background: transparent;
      color: #1E1E1E;
      font-family: 'Inter', sans-serif;
      font-weight: 600;
      padding: 0.6rem 1.25rem;
      border-radius: 8px;
      border: 1px solid #CDC7B9;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      transition: all 0.2s var(--ease-premium);
      cursor: pointer;
    }
    .btn-xe-outline:hover {
      background: #FFFEF8;
      border-color: #1E1E1E;
      transform: translateY(-1px);
    }

    /* Eyebrow badge */
    .xe-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #6E6B65;
    }
    .xe-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      display: inline-block;
    }

    /* Rotating SVG Gears */
    @keyframes gear-cw {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes gear-ccw {
      from { transform: rotate(0deg); }
      to { transform: rotate(-360deg); }
    }
    .rotate-cw {
      animation: gear-cw 20s linear infinite;
      transform-origin: 65px 65px;
    }
    .rotate-ccw {
      animation: gear-ccw 14s linear infinite;
      transform-origin: 155px 65px;
    }
    .rotate-cw-fast {
      animation: gear-cw 10s linear infinite;
      transform-origin: 235px 65px;
    }

    /* Animated pipeline signal */
    @keyframes pulse-signal {
      0% { stroke-dashoffset: 60; }
      100% { stroke-dashoffset: 0; }
    }
    .pipeline-signal {
      stroke-dasharray: 8 6;
      animation: pulse-signal 2.5s linear infinite;
    }

    /* Floating Isometric Stack Effect */
    .iso-layer {
      transition: transform 0.3s var(--ease-premium), filter 0.3s var(--ease-premium);
    }
    .iso-layer:hover {
      filter: drop-shadow(0 12px 20px rgba(30, 30, 30, 0.15));
    }

    /* Process Conveyor / Rail Track on Slide 6 */
    .rail-node {
      transition: all 0.25s var(--ease-premium);
    }
    .rail-node:hover {
      transform: translateY(-4px);
    }

    /* Print styles */
    @media print {
      body { overflow: visible !important; }
      .slide {
        position: relative !important;
        opacity: 1 !important;
        visibility: visible !important;
        transform: none !important;
        page-break-after: always;
        height: 100vh;
      }
      .progress-track, .nav-controls { display: none !important; }
    }

    /* Ambient Background System */
    .ambient-background {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .ambient-grid-drift {
      position: absolute;
      inset: -60px;
      background-image: 
        linear-gradient(to right, rgba(30, 30, 30, 0.025) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 30, 30, 0.025) 1px, transparent 1px);
      background-size: 44px 44px;
      animation: gridDrift 50s linear infinite;
    }
    @keyframes gridDrift {
      0% { transform: translate3d(0, 0, 0); }
      50% { transform: translate3d(22px, 18px, 0); }
      100% { transform: translate3d(0, 0, 0); }
    }
    .ambient-glow {
      position: absolute;
      border-radius: 50%;
      filter: blur(80px);
      pointer-events: none;
    }
    .ambient-glow-1 {
      top: -120px;
      left: 15%;
      width: 650px;
      height: 500px;
      background: radial-gradient(circle, rgba(61, 99, 172, 0.06) 0%, transparent 70%);
      animation: glowFloat1 18s ease-in-out infinite alternate;
    }
    .ambient-glow-2 {
      bottom: -150px;
      right: 10%;
      width: 750px;
      height: 550px;
      background: radial-gradient(circle, rgba(24, 153, 175, 0.05) 0%, rgba(250, 243, 56, 0.025) 50%, transparent 70%);
      animation: glowFloat2 24s ease-in-out infinite alternate;
    }
    @keyframes glowFloat1 {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(40px, 30px) scale(1.1); }
    }
    @keyframes glowFloat2 {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(-35px, -25px) scale(1.08); }
    }
    .ambient-noise-texture {
      position: absolute;
      inset: 0;
      opacity: 0.025;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    /* Floating Levitation Animations for Isometric Stack */
    @keyframes levitateLayer1 {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }
    @keyframes levitateLayer2 {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }
    @keyframes levitateLayer3 {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-2px); }
    }

    .float-layer-1 {
      animation: levitateLayer1 4.5s ease-in-out infinite;
    }
    .float-layer-2 {
      animation: levitateLayer2 5.2s ease-in-out infinite 0.4s;
    }
    .float-layer-3 {
      animation: levitateLayer3 6.0s ease-in-out infinite 0.8s;
    }


    /* Roadmap Sequential Engine (Slide 7) - Focused Frosted Motion */
    @keyframes phaseFocusEnter {
      0% {
        opacity: 0;
        transform: translateY(8px) scale(0.975);
        filter: blur(6px);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
        filter: blur(0);
      }
    }
    .phase-reveal-active {
      animation: phaseFocusEnter 0.26s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .roadmap-node-btn {
      transition: all 0.25s var(--ease-premium);
      cursor: pointer;
      position: relative;
    }
    .roadmap-node-btn:hover {
      transform: translateY(-2px);
    }
    .roadmap-node-btn.active-node {
      border-color: #1E1E1E !important;
      background-color: #FFFEF8 !important;
      box-shadow: 0 6px 20px rgba(30, 30, 30, 0.12);
    }
    .roadmap-node-btn.active-node .node-badge {
      transform: scale(1.08);
      box-shadow: 0 0 0 3px rgba(30, 30, 30, 0.15);
    }
    .roadmap-track-fill {
      transition: width 0.45s var(--ease-premium);
    }

    /* Slide 1 Triennial Interactive Card */
    .triennial-phase-card {
      transition: all 0.22s var(--ease-premium);
      cursor: pointer;
    }
    .triennial-phase-card:hover {
      transform: translateX(4px);
    }
    .triennial-phase-card.active-phase {
      border-color: #1899AF !important;
      background-color: #FFFEF8 !important;
      box-shadow: 0 4px 14px rgba(24, 153, 175, 0.15);
    }

    #interactiveBg {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      pointer-events: none;
      z-index: 0;
    }
  </style>
</head>
<body class="h-full antialiased text-xe-ink select-none">

  <!-- Interactive Subtle Architectural Background Grid Canvas -->
  <canvas id="interactiveBg"></canvas>


  <!-- Top Progress Bar -->
  <div class="progress-track">
    <div id="progressFill" class="progress-fill" style="width: 12.5%;"></div>
  </div>

  <!-- Global Header -->
  <header class="fixed top-0 left-0 right-0 h-14 bg-[#F5F0E8]/95 backdrop-blur-sm border-b border-xe-border px-8 flex items-center justify-between z-40">
    <div class="flex items-center space-x-3">
      <img src="assets/Logo Xertica.ai - Black.png" alt="Xertica.ai" class="h-5 object-contain" />
      <span class="text-xe-borderDark font-mono">|</span>
      <span class="text-xs font-semibold tracking-tight text-xe-ink font-display">Grupo Modelo</span>
      <span class="text-[11px] font-mono text-xe-muted">· AI Roadmap 2027</span>
    </div>

    <!-- Center Slide Dots -->
    <div class="flex items-center space-x-1.5" id="slideDots">
      <button onclick="goToSlide(1)" class="w-2.5 h-2.5 rounded-full bg-xe-blue transition-all" title="01. Portada"></button>
      <button onclick="goToSlide(2)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="02. La Fórmula"></button>
      <button onclick="goToSlide(3)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="03. Coexistencia M365"></button>
      <button onclick="goToSlide(4)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="04. Motor 70-20-10 & Red"></button>
      <button onclick="goToSlide(5)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="05. Agentes & Fondo GET"></button>
      <button onclick="goToSlide(6)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="06. ¿Cómo Empezar Ya?"></button>
      <button onclick="goToSlide(7)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="07. Roadmap 2026-2027"></button>
      <button onclick="goToSlide(8)" class="w-2 h-2 rounded-full bg-xe-borderDark transition-all" title="08. Cierre Estratégico"></button>
    </div>

    <!-- Right Controls -->
    <div class="flex items-center space-x-4">
      <span id="slideCounter" class="text-xs font-mono font-bold text-xe-ink">01 / 08</span>
      <div class="flex items-center space-x-1 nav-controls">
        <button onclick="prevSlide()" class="p-1.5 rounded hover:bg-[#E9E4D9] text-xe-ink transition-colors" title="Slide anterior (←)">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <button onclick="nextSlide()" class="p-1.5 rounded hover:bg-[#E9E4D9] text-xe-ink transition-colors" title="Siguiente slide (→)">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
        </button>
        <button onclick="toggleFullscreen()" class="p-1.5 rounded hover:bg-[#E9E4D9] text-xe-ink transition-colors" title="Pantalla completa (F)">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"/></svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Slide Viewport -->
  <main class="slide-viewport">

    <!-- ==================== SLIDE 1: PORTADA & HORIZONTE TRIENAL ==================== -->
    <section class="slide active" data-slide="1">
      <div class="grid grid-cols-12 gap-8 items-center h-full my-auto">
        <!-- Left Column: Executive Copy -->
        <div class="col-span-12 lg:col-span-7 space-y-6 relative">
          <!-- Subtle Cuadrados serigraphic accent -->
          <div class="absolute -bottom-8 -left-8 w-36 h-36 opacity-15 pointer-events-none rounded-xl overflow-hidden -z-10">
            <img src="assets/Figura Xertica.ai - Cuadrados 1.png" alt="" class="w-full h-full object-contain" />
          </div>
          <div class="xe-eyebrow">
            <span class="w-2 h-2 rounded-full bg-xe-blue"></span>
            <span>PROGRAMA ESTRATÉGICO · GRUPO MODELO 2026-2027</span>
          </div>
          
          <h1 class="display-title text-4xl lg:text-5xl xl:text-6xl text-xe-ink leading-tight">
            Roadmap Estratégico 2027:<br>
            <span class="text-xe-blue">Grupo Modelo</span>
          </h1>

          <p class="text-base lg:text-lg text-xe-gray max-w-xl leading-relaxed">
            Habilitación de <strong>300 superusuarios</strong> con Gemini Enterprise, adopción cultural y cofinanciamiento de Google Cloud (Fondo GET).
          </p>

          <!-- Minimal Serigraphic Badges -->
          <div class="flex flex-wrap items-center gap-3 pt-1">
            <span class="inline-flex items-center px-3.5 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-semibold text-xe-ink shadow-xs">
              <span class="w-2 h-2 rounded-full bg-xe-blue mr-2"></span>
              300 Superusuarios
            </span>
            <span class="inline-flex items-center px-3.5 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-semibold text-xe-ink shadow-xs">
              <span class="w-2 h-2 rounded-full bg-xe-celeste mr-2"></span>
              Coexistencia M365
            </span>
            <span class="inline-flex items-center px-3.5 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-semibold text-xe-ink shadow-xs">
              <span class="w-2 h-2 rounded-full bg-xe-green mr-2"></span>
              Subsidio Fondo GET
            </span>
          </div>

          <!-- CTAs -->
          <div class="flex items-center gap-3 pt-2">
            <button onclick="nextSlide()" class="btn-xe-yellow text-base font-bold shadow-sm !px-7 !py-3.5">
              Comenzar Presentación →
            </button>
            <button onclick="goToSlide(6)" class="btn-xe-outline text-sm font-semibold !px-5 !py-3.5">
              Ir a Propuesta Inmediata
            </button>
          </div>
        </div>

        <!-- Right Column: Brand Mosaic Composition + Triennial Stepper -->
        <div class="col-span-12 lg:col-span-5 relative">
          <!-- Decorative Brand Mosaic Accent -->
          <div class="absolute -top-6 -right-6 w-32 h-32 opacity-25 pointer-events-none rounded-xl overflow-hidden shadow-sm">
            <img src="assets/Figura Xertica.ai - Mosaico.png" alt="" class="w-full h-full object-cover" />
          </div>

          <div class="xe-card p-6 bg-[#FFFEF8] border-xe-borderDark shadow-md relative z-10 space-y-4">
            <div class="flex items-center justify-between border-b border-xe-border pb-3">
              <div class="flex items-center space-x-2">
                <span class="w-2 h-2 rounded-full bg-xe-blue"></span>
                <span class="text-xs font-mono uppercase tracking-wider text-xe-gray font-bold">HORIZONTE TRIENAL</span>
              </div>
              <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-blue-50 text-xe-blue font-bold border border-blue-200">Grupo Modelo</span>
            </div>

            <!-- Stepper 3 Fases Interactivas -->
            <div class="space-y-2.5" id="triennialPhaseList">
              <!-- Fase 1 -->
              <div onclick="selectTriennialPhase(1)" id="triennialCard1" class="triennial-phase-card active-phase p-3.5 rounded-xl border border-blue-200 bg-white flex items-start space-x-3.5 shadow-xs cursor-pointer">
                <span class="w-8 h-8 rounded-lg bg-xe-blue text-white font-mono font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">01</span>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center justify-between">
                    <span class="text-base font-bold text-xe-ink font-display truncate">Fase 1: Fundación y Cultura</span>
                    <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-blue-50 text-xe-blue font-bold shrink-0">Q4-Q1</span>
                  </div>
                  <div class="text-xs lg:text-sm text-xe-gray mt-1 leading-relaxed">300 AI Champions, SSO Azure AD y primer MVP operativo.</div>
                </div>
              </div>

              <!-- Fase 2 -->
              <div onclick="selectTriennialPhase(2)" id="triennialCard2" class="triennial-phase-card p-3.5 rounded-xl border border-teal-100 bg-teal-50/20 flex items-start space-x-3.5 cursor-pointer">
                <span class="w-8 h-8 rounded-lg bg-xe-celeste text-white font-mono font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">02</span>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center justify-between">
                    <span class="text-base font-bold text-xe-ink font-display truncate">Fase 2: Despliegue y Optimización</span>
                    <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-teal-50 text-xe-celeste font-bold shrink-0">2026-2027</span>
                  </div>
                  <div class="text-xs lg:text-sm text-xe-gray mt-1 leading-relaxed">Célula de co-creación y automatización de procesos clave.</div>
                </div>
              </div>

              <!-- Fase 3 -->
              <div onclick="selectTriennialPhase(3)" id="triennialCard3" class="triennial-phase-card p-3.5 rounded-xl border border-green-100 bg-green-50/20 flex items-start space-x-3.5 cursor-pointer">
                <span class="w-8 h-8 rounded-lg bg-xe-green text-white font-mono font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">03</span>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center justify-between">
                    <span class="text-base font-bold text-xe-ink font-display truncate">Fase 3: Transformación Total</span>
                    <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-green-50 text-xe-green font-bold shrink-0">2027</span>
                  </div>
                  <div class="text-xs lg:text-sm text-xe-gray mt-1 leading-relaxed">Ecosistema cognitivo integrado con Vertex AI y agentes.</div>
                </div>
              </div>
            </div>

            <!-- Footer Badge -->
            <div class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs text-xe-muted font-mono">
              <span>Alianza Tecnológica Xertica.ai</span>
              <span class="font-mono text-xe-ink font-semibold">Google Cloud Premier</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Slide Footer -->
      <footer class="pt-3 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>01 / 08</span>
        <span class="tracking-wide">«Roadmap Estratégico Grupo Modelo 2027 — Xertica.ai»</span>
        <span class="font-mono text-xs text-xe-muted font-mono">Confidencial · Grupo Modelo</span>
      </footer>
    </section>

    <!-- ==================== SLIDE 2: LA FÓRMULA & PILARES CONECTADOS (PDF P.2) ==================== -->
    <section class="slide" data-slide="2">
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-blue"></span>
            <span>02. ESTRATEGIA DE ENTRADA Y APALANCAMIENTO FINANCIERO</span>
          </div>
          <span class="text-xs font-mono text-xe-gray">Presupuesto Remanente Q4 · Fondo GET Google Cloud</span>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          Habilitación Estratégica para 300 Usuarios Clave
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          La fórmula de máxima eficiencia: capturar el remanente de fin de año de Grupo Modelo y apalancar fondos de preventa de Google Cloud para subsidiar el 100% de la arquitectura y desarrollo del MVP.
        </p>
      </div>

      <!-- THE FORMULA BANNER (Inspirado en PDF Página 2) -->
      <div class="my-auto space-y-4">
        
        <!-- Formula Row -->
        <div class="bg-[#FFFEF8] border border-xe-borderDark rounded-xl p-4 shadow-sm flex flex-col md:flex-row items-center justify-between gap-3 text-center md:text-left">
          
          <!-- Term 1: Activación Modelo -->
          <div class="flex-1 bg-[#F5F0E8]/70 border border-xe-border rounded-lg p-3 w-full">
            <div class="text-xs font-mono uppercase tracking-wider text-xe-gray font-bold">INVERSIÓN MODELO</div>
            <div class="text-lg font-bold text-xe-ink font-display mt-0.5">Activación 300 Licencias</div>
            <div class="text-sm text-xe-gray">Gemini Enterprise Standalone (Q4)</div>
          </div>

          <!-- Operator + -->
          <div class="w-8 h-8 rounded-full bg-[#FFFEF8] border border-xe-border flex items-center justify-center font-display font-bold text-lg text-xe-ink shadow-sm shrink-0">
            +
          </div>

          <!-- Term 2: Subsidios Google GET -->
          <div class="flex-1 bg-blue-50/60 border border-blue-200 rounded-lg p-3 w-full">
            <div class="text-xs font-mono uppercase tracking-wider text-xe-blue font-bold">SUBSIDIO GOOGLE</div>
            <div class="text-lg font-bold text-xe-ink font-display mt-0.5">Fondo Estratégico GET</div>
            <div class="text-sm text-xe-gray">100% de arquitectura & MVP financiado</div>
          </div>

          <!-- Operator = -->
          <div class="w-8 h-8 rounded-full bg-[#FFFEF8] border border-xe-border flex items-center justify-center font-display font-bold text-lg text-xe-ink shadow-sm shrink-0">
            =
          </div>

          <!-- Term 3: Resultado Inmediato -->
          <div class="flex-1 bg-yellow-50/70 border-2 border-xe-yellow rounded-lg p-3 w-full shadow-sm">
            <div class="text-xs font-mono uppercase tracking-wider text-amber-900 font-bold">RESULTADO INMEDIATO</div>
            <div class="text-lg font-bold text-xe-ink font-display mt-0.5">Despliegue MVP Financiado</div>
            <div class="text-sm text-xe-gray">Agentes en producción en 30 días</div>
          </div>

        </div>

        <!-- 3 Connected Architectural Pillars with SVG Conduit Pipes (PDF P.2 Layout) -->
        <div class="relative">
          <!-- SVG Connecting Backbone Conduit -->
          <svg class="hidden md:block absolute top-0 left-12 right-12 h-6 w-[calc(100%-6rem)] pointer-events-none" viewBox="0 0 800 24" fill="none">
            <path d="M 130 0 V 16 H 670 V 0" stroke="#CDC7B9" stroke-width="2" stroke-linecap="round"/>
            <path d="M 400 16 V 24" stroke="#CDC7B9" stroke-width="2"/>
            <circle cx="130" cy="16" r="4" fill="#3D63AC"/>
            <circle cx="400" cy="16" r="4" fill="#1899AF"/>
            <circle cx="670" cy="16" r="4" fill="#2E8B5A"/>
          </svg>

          <!-- 3 Technical Modules -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-5 pt-4">
            
            <!-- Pillar 1: Tecnología Cero Fricción -->
            <div class="xe-card p-5 ribbon-blue bg-[#FFFEF8] space-y-3">
              <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                  <div class="w-11 h-11 rounded-xl bg-blue-50 border border-blue-200 flex items-center justify-center shadow-inner">
                    <svg class="w-7 h-7" viewBox="0 0 32 32" fill="none">
                      <!-- Isometric Gear Graphic -->
                      <polygon points="16,3 28,10 28,22 16,29 4,22 4,10" stroke="#3D63AC" stroke-width="2" fill="#E8EEF8"/>
                      <circle cx="16" cy="16" r="5" fill="#3D63AC"/>
                      <path d="M 16 7 L 16 11 M 16 21 L 16 25 M 7 16 L 11 16 M 21 16 L 25 16" stroke="#3D63AC" stroke-width="2" stroke-linecap="round"/>
                    </svg>
                  </div>
                  <div>
                    <span class="text-xs font-mono font-bold text-xe-blue bg-blue-50 px-2.5 py-1 rounded border border-blue-200">CERO FRICCIÓN</span>
                  </div>
                </div>
                </div>
              <h3 class="font-display font-bold text-lg lg:text-xl text-xe-ink">Tecnología de Coexistencia</h3>
              <ul class="text-sm lg:text-[15px] text-xe-gray space-y-3 leading-relaxed">
                <li class="flex items-start">
                  <span class="text-xe-blue mr-1.5 font-bold">▸</span>
                  <span><strong>Despliegue Standalone:</strong> 300 licencias activadas sin tocar Exchange ni correo.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-blue mr-1.5 font-bold">▸</span>
                  <span><strong>SSO Azure AD:</strong> Autenticación directa con las credenciales corporativas existentes.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-blue mr-1.5 font-bold">▸</span>
                  <span><strong>Gobernanza DLP:</strong> Datos estrictamente aislados sin entrenamiento público.</span>
                </li>
              </ul>
            </div>

            <!-- Pillar 2: Cultura & People Mindset -->
            <div class="xe-card p-5 ribbon-celeste bg-[#FFFEF8] space-y-3">
              <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                  <div class="w-11 h-11 rounded-xl bg-teal-50 border border-teal-200 flex items-center justify-center shadow-inner">
                    <svg class="w-7 h-7" viewBox="0 0 32 32" fill="none">
                      <!-- Isometric Mind / Network Hub -->
                      <polygon points="16,3 28,10 28,22 16,29 4,22 4,10" stroke="#1899AF" stroke-width="2" fill="#E6F5F7"/>
                      <circle cx="16" cy="12" r="3.5" fill="#1899AF"/>
                      <path d="M 10 23 C 10 18, 22 18, 22 23" stroke="#1899AF" stroke-width="2" stroke-linecap="round"/>
                      <circle cx="25" cy="8" r="2" fill="#FAF338" stroke="#1899AF" stroke-width="1"/>
                      <circle cx="7" cy="8" r="2" fill="#FAF338" stroke="#1899AF" stroke-width="1"/>
                    </svg>
                  </div>
                  <div>
                    <span class="text-xs font-mono font-bold text-xe-celeste bg-teal-50 px-2.5 py-1 rounded border border-teal-200">ADOPCIÓN RÁPIDA</span>
                  </div>
                </div>
                </div>
              <h3 class="font-display font-bold text-lg lg:text-xl text-xe-ink">Cultura & People Mindset</h3>
              <ul class="text-sm lg:text-[15px] text-xe-gray space-y-3 leading-relaxed">
                <li class="flex items-start">
                  <span class="text-xe-celeste mr-1.5 font-bold">▸</span>
                  <span><strong>People & Culture Focus:</strong> 140 licencias para reclutamiento, onboarding y clima.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-celeste mr-1.5 font-bold">▸</span>
                  <span><strong>Líderes y Operaciones:</strong> 110 licencias para Finanzas, Compras y Logística.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-celeste mr-1.5 font-bold">▸</span>
                  <span><strong>Red de 50 Champions:</strong> Célula interna multiplicadora con acompañamiento metodológico.</span>
                </li>
              </ul>
            </div>

            <!-- Pillar 3: Finanzas & Fondo GET -->
            <div class="xe-card p-5 ribbon-green bg-[#FFFEF8] space-y-3">
              <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                  <div class="w-11 h-11 rounded-xl bg-green-50 border border-green-200 flex items-center justify-center shadow-inner">
                    <svg class="w-7 h-7" viewBox="0 0 32 32" fill="none">
                      <!-- Isometric Growth & Coin Graphic -->
                      <polygon points="16,3 28,10 28,22 16,29 4,22 4,10" stroke="#2E8B5A" stroke-width="2" fill="#E8F5EE"/>
                      <path d="M 9 20 L 14 15 L 18 18 L 24 10" stroke="#2E8B5A" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
                      <polygon points="21,10 24,10 24,13" fill="#2E8B5A"/>
                    </svg>
                  </div>
                  <div>
                    <span class="text-xs font-mono font-bold text-xe-green bg-green-50 px-2.5 py-1 rounded border border-green-200">ROI ACELERADO</span>
                  </div>
                </div>
                </div>
              <h3 class="font-display font-bold text-lg lg:text-xl text-xe-ink">Finanzas & Fondo GET</h3>
              <ul class="text-sm lg:text-[15px] text-xe-gray space-y-3 leading-relaxed">
                <li class="flex items-start">
                  <span class="text-xe-green mr-1.5 font-bold">▸</span>
                  <span><strong>Captura Presupuestal:</strong> Ejecución inmediata del remanente 2024/2025.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-green mr-1.5 font-bold">▸</span>
                  <span><strong>Fondo GET de Google:</strong> Cobertura total de horas de arquitectura y desarrollo.</span>
                </li>
                <li class="flex items-start">
                  <span class="text-xe-green mr-1.5 font-bold">▸</span>
                  <span><strong>Riesgo Cero:</strong> Grupo Modelo no desembolsa costos de ingeniería para el MVP.</span>
                </li>
              </ul>
            </div>

          </div>
        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>02 / 08</span>
        <span class="tracking-wide">«Habilitación Estratégica · Grupo Modelo 2027»</span>
        <button onclick="goToSlide(3)" class="btn-xe-outline !py-1 text-xs">
          Ver Arquitectura de Coexistencia →
        </button>
      </footer>
    </section>

    <!-- ==================== SLIDE 3: ARQUITECTURA DE COEXISTENCIA (ISOMETRIC SANDWICH - PDF P.3) ==================== -->
    <section class="slide" data-slide="3">
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-celeste"></span>
            <span>03. ARQUITECTURA TÉCNICA · CERO FRICCIÓN</span>
          </div>
          <span class="text-xs font-mono text-xe-gray">Coexistencia M365 + Gemini Enterprise</span>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          La Arquitectura de Coexistencia
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          Gemini opera como una capa de inteligencia superior. Coexiste directamente con las herramientas de Microsoft 365, respetando permisos y protegiendo los datos con políticas DLP estrictas.
        </p>
      </div>

      <!-- 3D ISOMETRIC SANDWICH DIAGRAM (PDF P.3) + TECHNICAL BRACKETS -->
      <div class="grid grid-cols-12 gap-6 my-auto items-center py-2">
        
        <!-- Left: The 3D Isometric Stack Graphic with Levitation Floating Animation -->
        <div class="col-span-12 lg:col-span-6 flex flex-col items-center justify-center">
          <div class="w-full bg-[#FFFEF8] border border-xe-borderDark rounded-2xl p-5 shadow-sm space-y-3 relative">
            
            <div class="flex items-center justify-between border-b border-xe-border pb-2.5">
              <div class="flex items-center space-x-2">
                <span class="w-2.5 h-2.5 rounded-full bg-xe-blue"></span>
                <span class="text-xs font-mono uppercase tracking-wider text-xe-ink font-bold">STACK ARQUITECTÓNICO MODELO</span>
              </div>
              <span class="text-xs font-mono px-2.5 py-0.5 rounded bg-green-50 text-xe-green font-bold border border-green-200">100% CERO IMPACTO EN CORREO</span>
            </div>

                        <!-- SVG Isometric Sandwich with Living Levitation Motion -->
            <svg class="w-full h-80" viewBox="0 0 840 280" fill="none" style="overflow: visible;">
              <!-- Grid background lines -->
              <pattern id="isoGrid" width="30" height="20" patternUnits="userSpaceOnUse">
                <path d="M 0 10 L 15 0 L 30 10 L 15 20 Z" stroke="#EAE6DC" stroke-width="0.5" fill="none"/>
              </pattern>
              <rect width="840" height="280" fill="url(#isoGrid)" opacity="0.35"/>

              <!-- Layer 3: Bottom Foundation - Microsoft 365 (Floats gently) -->
              <g class="float-layer-3">
                <polygon points="420,195 560,220 420,244 280,220" fill="#1E293B" stroke="#0F172A" stroke-width="1.5"/>
                <polygon points="280,220 420,244 420,250 280,226" fill="#0F172A"/>
                <polygon points="420,244 560,220 560,226 420,250" fill="#020617"/>
                
                <!-- Callout Pointer & Label for Layer 3 (Floats together on left) -->
                <line x1="280" y1="220" x2="245" y2="220" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 2"/>
                <circle cx="280" cy="220" r="4.5" fill="#475569"/>
                <text x="230" y="216" font-family="'Arimo', sans-serif" font-weight="700" font-size="15" fill="#0F172A" text-anchor="end">Microsoft 365</text>
                <text x="230" y="234" font-family="'Inter', sans-serif" font-size="13" fill="#475569" text-anchor="end">Outlook · Teams · OneDrive</text>
              </g>

              <!-- Conduits / Connecting Vertical Signals Up to Layer 2 -->
              <path d="M 350 198 V 158" stroke="#1899AF" stroke-width="1.5" stroke-dasharray="3 3"/>
              <path d="M 490 198 V 158" stroke="#1899AF" stroke-width="1.5" stroke-dasharray="3 3"/>

              <!-- Layer 2: Middle Translucent Security Shield - SSO & DLP (Floats at mid pace) -->
              <g class="float-layer-2">
                <polygon points="420,132 560,157 420,181 280,157" fill="rgba(217, 119, 6, 0.22)" stroke="#D97706" stroke-width="2"/>
                <polygon points="280,157 420,181 420,186 280,162" fill="rgba(180, 83, 9, 0.35)"/>
                <polygon points="420,181 560,157 560,162 420,186" fill="rgba(146, 64, 14, 0.35)"/>
                <!-- Central Security Shield Emblem -->
                <circle cx="420" cy="156" r="16" fill="#FEF3C7" stroke="#D97706" stroke-width="1.5"/>
                <text x="420" y="161" font-family="'JetBrains Mono', monospace" font-size="14" fill="#B45309" text-anchor="middle" font-weight="bold">🛡️</text>

                <!-- Callout Pointer & Label for Layer 2 (Floats together on right) -->
                <line x1="560" y1="157" x2="595" y2="157" stroke="#D97706" stroke-width="1.5" stroke-dasharray="3 2"/>
                <circle cx="560" cy="157" r="4.5" fill="#D97706"/>
                <text x="610" y="153" font-family="'Arimo', sans-serif" font-weight="700" font-size="15" fill="#92400E" text-anchor="start">Capa de Seguridad</text>
                <text x="610" y="171" font-family="'Inter', sans-serif" font-size="13" fill="#B45309" text-anchor="start">SSO Azure AD & DLP Estricto</text>
              </g>

              <!-- Conduits Up to Layer 1 -->
              <path d="M 350 136 V 96" stroke="#3D63AC" stroke-width="1.5" stroke-dasharray="3 3"/>
              <path d="M 490 136 V 96" stroke="#3D63AC" stroke-width="1.5" stroke-dasharray="3 3"/>

              <!-- Layer 1: Top Intelligence Plane - Gemini Enterprise (Floats highest) -->
              <g class="float-layer-1">
                <polygon points="420,68 560,93 420,117 280,93" fill="#FFFEF8" stroke="#3D63AC" stroke-width="2.5"/>
                <polygon points="280,93 420,117 420,123 280,99" fill="#3D63AC"/>
                <polygon points="420,117 560,93 560,99 420,123" fill="#2E4B82"/>
                
                <!-- Circuit Node Accents on Platform -->
                <circle cx="350" cy="91" r="4.5" fill="#FAF338" stroke="#3D63AC" stroke-width="1.5"/>
                <circle cx="490" cy="91" r="4.5" fill="#1899AF" stroke="#3D63AC" stroke-width="1.5"/>
                <line x1="350" y1="91" x2="420" y2="88" stroke="#3D63AC" stroke-width="1"/>
                <line x1="490" y1="91" x2="420" y2="88" stroke="#3D63AC" stroke-width="1"/>
                
                <!-- Center Core Badge -->
                <rect x="385" y="77" width="70" height="22" rx="4" fill="#3D63AC"/>
                <text x="420" y="92" font-family="'Arimo', sans-serif" font-weight="700" font-size="12" fill="#FFFFFF" text-anchor="middle">GEMINI</text>

                <!-- Callout Pointer & Label for Layer 1 (Floats together on left) -->
                <line x1="280" y1="93" x2="245" y2="93" stroke="#3D63AC" stroke-width="1.5" stroke-dasharray="3 2"/>
                <circle cx="280" cy="93" r="4.5" fill="#3D63AC"/>
                <text x="230" y="89" font-family="'Arimo', sans-serif" font-weight="700" font-size="15" fill="#1E40AF" text-anchor="end">Gemini Enterprise</text>
                <text x="230" y="107" font-family="'Inter', sans-serif" font-size="13" fill="#1E293B" text-anchor="end">Standalone · 300 Superusuarios</text>
              </g>
            </svg>

            <!-- Caption Callout -->
            <div class="text-xs lg:text-sm text-xe-gray font-medium text-center italic bg-[#F5F0E8]/70 p-2.5 rounded-lg border border-xe-border">
              "Gemini opera como una capa de inteligencia superior que coexiste con Microsoft 365 sin migración de correo ni alteración de infraestructura."
            </div>
          </div>
        </div>

        <!-- Right: 3 Clear Technical Brackets (Colleague's Page 3 Guarantees) -->
        <div class="col-span-12 lg:col-span-6 space-y-3.5">
          
          <div class="xe-card p-4 ribbon-green bg-[#FFFEF8] space-y-1.5">
            <div class="flex items-center space-x-2">
              <span class="w-5 h-5 rounded-full bg-green-50 text-xe-green font-mono font-bold text-xs flex items-center justify-center border border-green-200">✓</span>
              <h4 class="font-display font-bold text-base text-xe-ink">Privacidad y Cumplimiento Total</h4>
            </div>
            <p class="text-sm text-xe-gray leading-relaxed pl-7">
              Google Cloud garantiza contractualmente que los datos, prompts y documentos de Grupo Modelo <strong>jamás se utilizan para reentrenar modelos públicos</strong> ni son accesibles por otras entidades.
            </p>
          </div>

          <div class="xe-card p-4 ribbon-blue bg-[#FFFEF8] space-y-1.5">
            <div class="flex items-center space-x-2">
              <span class="w-5 h-5 rounded-full bg-blue-50 text-xe-blue font-mono font-bold text-xs flex items-center justify-center border border-blue-200">✓</span>
              <h4 class="font-display font-bold text-base text-xe-ink">Cero Migración ni Cambio de Hábitos</h4>
            </div>
            <p class="text-sm text-xe-gray leading-relaxed pl-7">
              Los 300 usuarios continúan utilizando su cliente de correo Outlook y Teams de forma habitual. Gemini se consume como portal de trabajo web inteligente, eliminando la resistencia al cambio.
            </p>
          </div>

          <div class="xe-card p-4 ribbon-gold bg-[#FFFEF8] space-y-1.5">
            <div class="flex items-center space-x-2">
              <span class="w-5 h-5 rounded-full bg-amber-50 text-amber-700 font-mono font-bold text-xs flex items-center justify-center border border-amber-200">✓</span>
              <h4 class="font-display font-bold text-base text-xe-ink">Conexión Segura a Repositorios Corporativos</h4>
            </div>
            <p class="text-sm text-xe-gray leading-relaxed pl-7">
              GE App indexa de forma nativa SharePoint, Google Drive y sistemas internos, <strong>heredando los mismos permisos y listas de control de acceso (ACLs)</strong> ya definidos en Azure AD.
            </p>
          </div>

        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>03 / 08</span>
        <span class="tracking-wide">«Arquitectura de Coexistencia · Grupo Modelo 2027»</span>
        <button onclick="goToSlide(4)" class="btn-xe-outline !py-1 text-xs">
          Ver Metodología 70/20/10 →
        </button>
      </footer>
    </section>

    <!-- ==================== SLIDE 4: MOTOR CULTURAL 70-20-10 & RED CHAMPIONS (PDF P.4 & P.6) ==================== -->
    <section class="slide" data-slide="4">
      <!-- Xertica Cuadrados watermark -->
      <div class="absolute -bottom-8 -right-8 w-44 h-44 opacity-15 pointer-events-none -z-0">
        <img src="assets/Figura Xertica.ai - Cuadrados 1.png" alt="" class="w-full h-full object-contain" />
      </div>
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-coral"></span>
            <span>04. GOBERNANZA Y TRANSFORMACIÓN CULTURAL</span>
          </div>
          <span class="text-xs font-mono text-xe-gray">Metodología 70-20-10 · Red AI Champions</span>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          Motor Cultural: 70-20-10 y Red de Champions
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          La adopción no se logra con manuales teóricos, sino integrando la IA en la práctica operativa diaria y creando una red de líderes internos guiados por la célula de arquitectura de Xertica.
        </p>
      </div>

      <!-- 2 BESPOKE DIAGRAMS SIDE BY SIDE: GEARS (PDF P.4) + RADIAL MIND MAP (PDF P.6) -->
      <div class="grid grid-cols-12 gap-6 my-auto items-stretch py-2">
        
        <!-- Left: Motor 70-20-10 with 3 Interlocking Rotating Gears (PDF P.4) -->
        <div class="col-span-12 lg:col-span-6 xe-card p-5 bg-[#FFFEF8] flex flex-col justify-between space-y-4">
          <div class="flex items-center justify-between border-b border-xe-border pb-2">
            <span class="text-xs font-mono uppercase tracking-wider text-xe-gray font-bold">MOTOR DE TRANSFORMACIÓN CULTURAL (70-20-10)</span>
            <span class="text-xs font-mono px-2.5 py-1 rounded bg-blue-50 text-xe-blue font-bold border border-blue-200">APRENDIZAJE EN ACCIÓN</span>
          </div>

          <!-- Interlocking Gears Animated SVG -->
          <div class="flex items-center justify-center py-2">
            <svg class="w-full max-w-[340px] h-32" viewBox="0 0 300 130" fill="none">
              <!-- Big Gear: 70% (Azul Xertica) -->
              <g class="rotate-cw">
                <circle cx="65" cy="65" r="46" fill="#3D63AC" opacity="0.15"/>
                <circle cx="65" cy="65" r="42" stroke="#3D63AC" stroke-width="3" stroke-dasharray="10 5"/>
                <circle cx="65" cy="65" r="28" fill="#3D63AC"/>
                <text x="65" y="70" font-family="'Arimo', sans-serif" font-weight="700" font-size="14" fill="#FFFFFF" text-anchor="middle">70%</text>
              </g>

              <!-- Medium Gear: 20% (Celeste Xertica) -->
              <g class="rotate-ccw">
                <circle cx="155" cy="65" r="36" fill="#1899AF" opacity="0.15"/>
                <circle cx="155" cy="65" r="32" stroke="#1899AF" stroke-width="2.5" stroke-dasharray="8 4"/>
                <circle cx="155" cy="65" r="22" fill="#1899AF"/>
                <text x="155" y="69" font-family="'Arimo', sans-serif" font-weight="700" font-size="12" fill="#FFFFFF" text-anchor="middle">20%</text>
              </g>

              <!-- Small Gear: 10% (Ámbar / Especializado) -->
              <g class="rotate-cw-fast">
                <circle cx="235" cy="65" r="28" fill="#D97706" opacity="0.15"/>
                <circle cx="235" cy="65" r="24" stroke="#D97706" stroke-width="2" stroke-dasharray="6 3"/>
                <circle cx="235" cy="65" r="16" fill="#D97706"/>
                <text x="235" y="69" font-family="'Arimo', sans-serif" font-weight="700" font-size="11" fill="#FFFFFF" text-anchor="middle">10%</text>
              </g>
            </svg>
          </div>

          <!-- 3 Structured Methodology Bands -->
          <div class="space-y-2.5">
            <div class="p-2.5 rounded-lg border-l-4 border-l-xe-blue bg-[#F5F0E8]/70 border border-xe-border">
              <div class="text-base font-bold text-xe-ink font-display">70% Experiencia Práctica (El Día a Día)</div>
              <div class="text-sm lg:text-[15px] text-xe-gray leading-relaxed">Creación de agentes sin código para Talento, Finanzas, Compras y Cadena de Suministro.</div>
            </div>

            <div class="p-2.5 rounded-lg border-l-4 border-l-xe-celeste bg-[#F5F0E8]/70 border border-xe-border">
              <div class="text-base font-bold text-xe-ink font-display">20% Aprendizaje Interactivo (Talleres en Vivo)</div>
              <div class="text-sm lg:text-[15px] text-xe-gray leading-relaxed">Ingeniería de prompts, retos departamentales, gamificación y cápsulas asincrónicas.</div>
            </div>

            <div class="p-2.5 rounded-lg border-l-4 border-l-amber-600 bg-[#F5F0E8]/70 border border-xe-border">
              <div class="text-base font-bold text-xe-ink font-display">10% Soporte Especializado (Mentoría 1:1)</div>
              <div class="text-sm lg:text-[15px] text-xe-gray leading-relaxed">Arquitectos de Xertica desbloqueando casos complejos de negocio con los líderes.</div>
            </div>
          </div>
        </div>

        <!-- Right: Radial Mind Map (Colleague's Page 6) -->
        <div class="col-span-12 lg:col-span-6 xe-card p-5 bg-[#FFFEF8] flex flex-col justify-between space-y-4">
          <div class="flex items-center justify-between border-b border-xe-border pb-2">
            <span class="text-xs font-mono uppercase tracking-wider text-xe-gray font-bold">GOBERNANZA Y RED "AI CHAMPIONS"</span>
            <span class="text-xs font-mono px-2.5 py-1 rounded bg-green-50 text-xe-green font-bold border border-green-200">50 LÍDERES MULTIPLICADORES</span>
          </div>

          <!-- Mind Map Graphic Area with SVG Conduit Connections -->
          <div class="relative bg-[#F5F0E8]/50 rounded-xl p-4 border border-xe-border">
            
            <!-- SVG Neural Connection Lines -->
            <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 400 220" fill="none">
              <!-- Top Left Line -->
              <line x1="200" y1="45" x2="95" y2="95" stroke="#3D63AC" stroke-width="2"/>
              <!-- Top Right Line -->
              <line x1="200" y1="45" x2="305" y2="95" stroke="#1899AF" stroke-width="2"/>
              <!-- Bottom Left Line -->
              <line x1="200" y1="45" x2="95" y2="165" stroke="#2E8B5A" stroke-width="2"/>
              <!-- Bottom Right Line -->
              <line x1="200" y1="45" x2="305" y2="165" stroke="#E37744" stroke-width="2"/>
            </svg>

            <!-- Center Core Hub -->
            <div class="flex justify-center mb-6 relative z-10">
              <div class="px-4 py-2 rounded-lg bg-[#1E1E1E] text-white text-center shadow-md border border-neutral-700">
                <div class="text-[10px] font-mono text-xe-yellow uppercase tracking-wider font-bold">CÉLULA DE ARQUITECTURA E IA</div>
                <div class="text-xs font-bold font-display mt-0.5 flex items-center justify-center gap-1.5">
                  <span>Alianza Tecnológica Xertica.ai</span>
                </div>
              </div>
            </div>

            <!-- 4 Satellite Champion Clusters -->
            <div class="grid grid-cols-2 gap-3 relative z-10">
              <div class="p-2.5 rounded-lg bg-[#FFFEF8] border border-blue-200 shadow-sm">
                <div class="flex items-center space-x-1.5 mb-1">
                  <span class="w-2 h-2 rounded-full bg-xe-blue"></span>
                  <span class="font-bold text-base text-xe-ink font-display">People & Culture</span>
                </div>
                <div class="text-sm text-xe-gray">15 Champions · Clima y HR</div>
              </div>

              <div class="p-2.5 rounded-lg bg-[#FFFEF8] border border-teal-200 shadow-sm">
                <div class="flex items-center space-x-1.5 mb-1">
                  <span class="w-2 h-2 rounded-full bg-xe-celeste"></span>
                  <span class="font-bold text-base text-xe-ink font-display">Finanzas & Control</span>
                </div>
                <div class="text-sm text-xe-gray">12 Champions · Presupuestos</div>
              </div>

              <div class="p-2.5 rounded-lg bg-[#FFFEF8] border border-green-200 shadow-sm">
                <div class="flex items-center space-x-1.5 mb-1">
                  <span class="w-2 h-2 rounded-full bg-xe-green"></span>
                  <span class="font-bold text-base text-xe-ink font-display">Compras & Abastecimiento</span>
                </div>
                <div class="text-sm text-xe-gray">13 Champions · Contratos</div>
              </div>

              <div class="p-2.5 rounded-lg bg-[#FFFEF8] border border-orange-200 shadow-sm">
                <div class="flex items-center space-x-1.5 mb-1">
                  <span class="w-2 h-2 rounded-full bg-xe-orange"></span>
                  <span class="font-bold text-base text-xe-ink font-display">Operaciones & Supply</span>
                </div>
                <div class="text-sm text-xe-gray">10 Champions · Logística</div>
              </div>
            </div>

          </div>

          <!-- Multiplier Impact Statement -->
          <div class="text-xs lg:text-sm text-xe-gray font-medium bg-[#FFFEF8] p-3.5 rounded-lg border border-xe-border">
            <strong>Impacto Directo:</strong> Cada Champion lidera la adopción de 5 a 6 usuarios en su área, alcanzando <strong>>85% de uso semanal activo</strong> en los primeros 60 días.
          </div>
        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>04 / 08</span>
        <span class="tracking-wide">«Motor Cultural y Red Champions · Grupo Modelo 2027»</span>
        <button onclick="goToSlide(5)" class="btn-xe-outline !py-1 text-xs">
          Ver Ecosistema de Agentes y GET →
        </button>
      </footer>
    </section>

    <!-- ==================== SLIDE 5: ECOSISTEMA DE AGENTES & FONDO GET (PDF P.11 & GET GUIDELINES) ==================== -->
    <section class="slide" data-slide="5">
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-green"></span>
            <span>05. CAPACIDADES DE AGENTES Y FONDO DE TRANSFORMACIÓN GET</span>
          </div>
          <span class="text-xs font-mono text-xe-gray">Cofinanciamiento Oficial Google Cloud</span>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          Ecosistema de Agentes y Apalancamiento GET
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          El Fondo GET de Google Cloud subvenciona el desarrollo de MVPs de agentes sobre la suite de Gemini Enterprise, conectando fuentes de datos sin costo adicional de desarrollo o arquitectura para Grupo Modelo.
        </p>
      </div>

      <!-- INDUSTRIAL BLUEPRINT ARCHITECTURE (Inspirado en PDF P.11) -->
      <div class="my-auto py-2 space-y-4">
        
        <!-- Architectural Pipeline Strip -->
        <div class="bg-[#1E1E1E] text-white rounded-xl p-4 shadow-md">
          <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center">
            
            <!-- Left: GE App (Punto de Entrada) -->
            <div class="md:col-span-3 bg-neutral-800/90 border border-neutral-700 rounded-lg p-3 text-center md:text-left">
              <span class="text-xs font-mono text-xe-celeste font-bold px-2 py-0.5 rounded bg-neutral-900 border border-neutral-700">EMPLEADOS</span>
              <div class="text-base font-bold font-display mt-1 text-white">GE App</div>
              <div class="text-xs text-neutral-300 mt-0.5">Agent Designer sin código · Búsqueda empresarial unificada</div>
            </div>

            <!-- Conduit 1 -->
            <div class="md:col-span-1 hidden md:flex items-center justify-center">
              <svg class="w-8 h-4" viewBox="0 0 32 16" fill="none">
                <line x1="0" y1="8" x2="32" y2="8" stroke="#1899AF" stroke-width="2" class="pipeline-signal"/>
              </svg>
            </div>

            <!-- Center: Conectores y Fuentes de Datos -->
            <div class="md:col-span-4 bg-neutral-800/90 border border-neutral-700 rounded-lg p-3 text-center md:text-left">
              <span class="text-xs font-mono text-xe-yellow font-bold px-2 py-0.5 rounded bg-neutral-900 border border-neutral-700">CONEXIÓN SEGURA</span>
              <div class="text-base font-bold font-display mt-1 text-white">Conectores de Datos Modelo</div>
              <div class="text-xs text-neutral-300 mt-0.5">SharePoint · SAP · OneDrive · Google Drive · DLP Aislado</div>
            </div>

            <!-- Conduit 2 -->
            <div class="md:col-span-1 hidden md:flex items-center justify-center">
              <svg class="w-8 h-4" viewBox="0 0 32 16" fill="none">
                <line x1="0" y1="8" x2="32" y2="8" stroke="#2E8B5A" stroke-width="2" class="pipeline-signal"/>
              </svg>
            </div>

            <!-- Right: GE Agent Platform / Vertex AI / BigQuery -->
            <div class="md:col-span-3 bg-neutral-800/90 border border-neutral-700 rounded-lg p-3 text-center md:text-left">
              <span class="text-xs font-mono text-xe-green font-bold px-2 py-0.5 rounded bg-neutral-900 border border-neutral-700">PLATAFORMA CORE</span>
              <div class="text-base font-bold font-display mt-1 text-white">GE Agent Platform</div>
              <div class="text-xs text-neutral-300 mt-0.5">BigQuery · Vertex AI · Runtime de larga duración</div>
            </div>

          </div>
        </div>

        <!-- 3 Pillars detailing WHAT GET FUNDS (De las pautas oficiales GET) -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          
          <!-- Box 1: GE App Financiado -->
          <div class="xe-card p-4 ribbon-blue bg-[#FFFEF8] space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-base lg:text-lg font-bold text-xe-blue font-display">1. GE App (Empleados)</span>
              <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-blue-50 text-xe-blue font-bold">Subsidio GET</span>
            </div>
            <p class="text-sm lg:text-[15px] text-xe-gray font-medium leading-relaxed">
              Punto de entrada para usuarios de negocio: creación de agentes sin código (Agent Designer) y automatización de flujos de trabajo.
            </p>
            <div class="p-2 rounded bg-blue-50/50 border border-blue-100 text-sm text-xe-ink leading-relaxed">
              <strong>Qué financia GET aquí:</strong> MVPs de agentes de búsqueda conectada a SharePoint, Drive o SAP sin costo de desarrollo.
            </div>
          </div>

          <!-- Box 2: GE CX Financiado -->
          <div class="xe-card p-4 ribbon-celeste bg-[#FFFEF8] space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-base lg:text-lg font-bold text-xe-celeste font-display">2. GE CX (Servicio & Soporte)</span>
              <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-teal-50 text-xe-celeste font-bold">Subsidio GET</span>
            </div>
            <p class="text-sm lg:text-[15px] text-xe-gray font-medium leading-relaxed">
              Agentes multimodales y de voz para contact centers y mesas de ayuda internas: Agent Assist para asesores y CX Insights.
            </p>
            <div class="p-2 rounded bg-teal-50/50 border border-teal-100 text-sm text-xe-ink leading-relaxed">
              <strong>Qué financia GET aquí:</strong> MVP de agente virtual en 2 o 3 casos de uso de alto volumen o célula piloto de Agent Assist.
            </div>
          </div>

          <!-- Box 3: GE Agent Platform Financiado -->
          <div class="xe-card p-4 ribbon-green bg-[#FFFEF8] space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-base lg:text-lg font-bold text-xe-green font-display">3. GE Agent Platform</span>
              <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-green-50 text-xe-green font-bold">Subsidio GET</span>
            </div>
            <p class="text-sm lg:text-[15px] text-xe-gray font-medium leading-relaxed">
              Plataforma para desarrolladores: construcción y gobierno de agentes a medida con Agent Studio, ADK y Memory Bank.
            </p>
            <div class="p-2 rounded bg-green-50/50 border border-green-100 text-sm text-xe-ink leading-relaxed">
              <strong>Qué financia GET aquí:</strong> MVPs de agentes a la medida sobre procesos críticos que consultan datos de BigQuery.
            </div>
          </div>

        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>05 / 08</span>
        <span class="tracking-wide">«Ecosistema de Agentes y Fondo GET — Google Cloud & Xertica.ai»</span>
        <button onclick="goToSlide(6)" class="btn-xe-yellow !py-1 text-xs font-bold">
          Ver Propuesta de Arranque Inmediato →
        </button>
      </footer>
    </section>

    <!-- ==================== SLIDE 6: ¿CÓMO PODEMOS EMPEZAR YA? (ASCENDING RAIL CONVEYOR - PDF P.8 & P.14) ==================== -->
    <section class="slide" data-slide="6">
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-coral"></span>
            <span>06. RUTA DE ACCESO INMEDIATO · PROPUESTA EJECUTIVA</span>
          </div>
          <span class="text-xs font-mono text-xe-gray">Ventana de Cierre Q4 · Arranque en 30 Días</span>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          ¿Cómo Podemos Empezar Ya?
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          Propuesta de arranque rápido: <strong>300 licencias de Gemini Enterprise</strong> con acompañamiento metodológico de Xertica y <strong>100% de desarrollo y arquitectura subvencionados</strong> por Google Cloud (Fondo GET).
        </p>
      </div>

      <!-- BESPOKE ASCENDING RAIL / INDUSTRIAL CONVEYOR PIPELINE -->
      <div class="my-auto py-3 space-y-5">
        
        <!-- Rail Track Assembly with 4 Industrial Nodes (Colleague's Page 8 & 14) -->
        <div class="relative bg-[#FFFEF8] border border-xe-borderDark rounded-2xl p-6 shadow-sm overflow-hidden">
          
          <!-- Background Subway / Conveyor Track Line -->
          <div class="hidden md:block absolute top-[44px] left-12 right-12 h-1 bg-[#E3DFD5] z-0">
            <!-- Animated Progress Filament -->
            <div class="h-full bg-gradient-to-r from-xe-blue via-xe-celeste to-xe-green w-3/4"></div>
          </div>

          <!-- 4 Connected Pipeline Stations -->
          <div class="grid grid-cols-1 md:grid-cols-4 gap-6 relative z-10">
            
            <!-- Station 1: Formalizar Contrato -->
            <div class="rail-node flex flex-col justify-between space-y-3">
              <div>
                <!-- Top Node Badge on Track -->
                <div class="flex items-center justify-between mb-3">
                  <div class="w-12 h-12 rounded-xl bg-xe-blue text-white font-mono font-bold text-base flex items-center justify-center shadow-md">
                    01
                  </div>
                  <span class="text-xs font-mono font-bold text-xe-blue bg-blue-50 px-2.5 py-1 rounded border border-blue-200">Q4 INMEDIATO</span>
                </div>
                <h4 class="font-display font-bold text-base lg:text-lg text-xe-ink">Formalizar Contrato</h4>
                <p class="text-sm lg:text-[15px] text-xe-gray font-medium mt-1 leading-relaxed">
                  Firma comercial de 300 licencias Gemini Enterprise Standalone para capturar presupuesto remanente.
                </p>
              </div>
              <div class="p-2 rounded bg-[#F5F0E8] border border-xe-border text-sm text-xe-ink leading-relaxed font-medium">
                <strong>Entregable:</strong> Activación de licencias en consola.
              </div>
            </div>

            <!-- Station 2: Registro Proyecto GET -->
            <div class="rail-node flex flex-col justify-between space-y-3">
              <div>
                <div class="flex items-center justify-between mb-3">
                  <div class="w-12 h-12 rounded-xl bg-xe-celeste text-white font-mono font-bold text-base flex items-center justify-center shadow-md">
                    02
                  </div>
                  <span class="text-xs font-mono font-bold text-xe-celeste bg-teal-50 px-2.5 py-1 rounded border border-teal-200">DÍAS 1-5</span>
                </div>
                <h4 class="font-display font-bold text-base lg:text-lg text-xe-ink">Registro Proyecto GET</h4>
                <p class="text-sm lg:text-[15px] text-xe-gray font-medium mt-1 leading-relaxed">
                  Bloqueo oficial de fondos de preventa GET de Google, destinados íntegramente a financiar el MVP de Xertica.
                </p>
              </div>
              <div class="p-2 rounded bg-[#F5F0E8] border border-xe-border text-sm text-xe-ink leading-relaxed font-medium">
                <strong>Entregable:</strong> Subsidio 100% formalizado por Google.
              </div>
            </div>

            <!-- Station 3: Habilitación SSO & DLP -->
            <div class="rail-node flex flex-col justify-between space-y-3">
              <div>
                <div class="flex items-center justify-between mb-3">
                  <div class="w-12 h-12 rounded-xl bg-xe-green text-white font-mono font-bold text-base flex items-center justify-center shadow-md">
                    03
                  </div>
                  <span class="text-xs font-mono font-bold text-xe-green bg-green-50 px-2.5 py-1 rounded border border-green-200">SEMANAS 1-2</span>
                </div>
                <h4 class="font-display font-bold text-base lg:text-lg text-xe-ink">Habilitación SSO & DLP</h4>
                <p class="text-sm lg:text-[15px] text-xe-gray font-medium mt-1 leading-relaxed">
                  Configuración de federación de identidades con Azure AD y aplicación de políticas de gobierno de datos corporativos.
                </p>
              </div>
              <div class="p-2 rounded bg-[#F5F0E8] border border-xe-border text-sm text-xe-ink leading-relaxed font-medium">
                <strong>Entregable:</strong> Acceso seguro para 300 usuarios.
              </div>
            </div>

            <!-- Station 4: Entrega MVP & Red -->
            <div class="rail-node flex flex-col justify-between space-y-3">
              <div>
                <div class="flex items-center justify-between mb-3">
                  <div class="w-12 h-12 rounded-xl bg-amber-600 text-white font-mono font-bold text-base flex items-center justify-center shadow-md">
                    04
                  </div>
                  <span class="text-xs font-mono font-bold text-amber-800 bg-amber-50 px-2.5 py-1 rounded border border-amber-200">DÍAS 30-45</span>
                </div>
                <h4 class="font-display font-bold text-base lg:text-lg text-xe-ink">Entrega MVP & Red</h4>
                <p class="text-sm lg:text-[15px] text-xe-gray font-medium mt-1 leading-relaxed">
                  Lanzamiento de la red de 50 AI Champions y entrega del primer MVP de agentes sobre GE App en producción.
                </p>
              </div>
              <div class="p-2 rounded bg-[#F5F0E8] border border-xe-border text-sm text-xe-ink leading-relaxed font-medium">
                <strong>Entregable:</strong> MVP operando y cobro de subsidio GET.
              </div>
            </div>

          </div>

        </div>

      </div>

      <!-- Slide Footer (NO "Alianza Tecnológica · Xertica.ai") -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>06 / 08</span>
        <span class="tracking-wide">«Propuesta Ejecutiva de Arranque Rápido · Grupo Modelo 2027»</span>
        <button onclick="goToSlide(7)" class="btn-xe-outline !py-1 text-xs">
          Ver Roadmap Multianual →
        </button>
      </footer>
    </section>

    <!-- ==================== SLIDE 7: ROADMAP 2026-2027 (MATRIZ MULTIANUAL - PDF P.7 & 9-11) ==================== -->
    <section class="slide" data-slide="7">
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="xe-eyebrow">
            <span class="xe-dot bg-xe-blue"></span>
            <span>07. HORIZONTE DE EJECUCIÓN MULTIANUAL</span>
          </div>
          <div class="flex items-center space-x-2">
            <span class="text-xs font-mono text-xe-gray hidden md:inline">Vista Interactiva de Fases</span>
            <button onclick="toggleRoadmapViewMode()" id="viewModeToggleBtn" class="px-3 py-1 rounded-lg border border-xe-border bg-[#FFFEF8] hover:bg-[#F5F0E8] text-xs font-mono font-semibold text-xe-ink transition-colors flex items-center gap-1.5 shadow-sm">
              
              <span id="viewModeText">Ver Matriz Completa</span>
            </button>
          </div>
        </div>
        <h2 class="display-title text-3xl lg:text-4xl text-xe-ink">
          Roadmap Estratégico 2026-2027
        </h2>
        <p class="text-sm lg:text-base text-xe-gray max-w-4xl leading-relaxed">
          Haz clic en cada fase o presiona <kbd class="px-1.5 py-0.5 rounded bg-white border border-xe-border font-mono text-xs">Espacio / →</kbd> para avanzar secuencialmente en el roadmap de Grupo Modelo.
        </p>
      </div>

      <!-- ROADMAP ENGINE CONTAINER -->
      <div class="my-auto py-2 space-y-3">
        
        <!-- Interactive Phase Stepper Rail with Dedicated Xertica Progress Bar -->
        <div class="relative bg-[#FFFEF8] border border-xe-borderDark rounded-xl p-3.5 shadow-sm space-y-3 z-10">
          
          <!-- Top Progress Indicator Strip (Clean, Elevated, Above Text) -->
          <div class="flex items-center justify-between gap-3 px-1 border-b border-xe-border/50 pb-2">
            <div class="flex items-center space-x-2">
              <span class="w-2 h-2 rounded-full bg-xe-blue"></span>
              <span class="text-[11px] font-mono uppercase tracking-wider text-xe-gray font-bold">HORIZONTE MULTIANUAL · 4 HITOS</span>
            </div>
            
            <!-- Segmented Progress Bar -->
            <div class="flex-1 max-w-sm h-2 bg-[#EBE7DF] rounded-full overflow-hidden flex p-0.5">
              <div id="roadmapProgressBar" class="h-full rounded-full transition-all duration-400 ease-out bg-gradient-to-r from-xe-blue via-xe-celeste to-xe-green" style="width: 25%;"></div>
            </div>
            
            <span id="roadmapProgressPct" class="text-[11px] font-mono font-bold text-xe-ink px-2 py-0.5 rounded bg-[#F5F0E8] border border-xe-border shrink-0">Fase 0 · Q4 2026</span>
          </div>

          <!-- 4 Interactive Node Buttons (Clean, Solid Cards with Zero Overlap) -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5" id="roadmapNodeList">
            
            <!-- Node 0 -->
            <button onclick="setRoadmapPhase(0)" id="nodeBtn0" class="roadmap-node-btn active-node p-3 rounded-lg border-2 border-xe-ink bg-white flex items-center space-x-2.5 text-left shadow-sm transition-all cursor-pointer">
              <span class="node-badge w-7 h-7 rounded-lg bg-xe-blue text-white font-mono font-bold text-xs flex items-center justify-center shrink-0">0</span>
              <div class="min-w-0">
                <div class="text-sm font-bold text-xe-ink font-display truncate">Fase 0: Fundación</div>
                <div class="text-[11px] font-mono text-xe-muted truncate">Q4 2026 · 300 Superusuarios</div>
              </div>
            </button>

            <!-- Node 1 -->
            <button onclick="setRoadmapPhase(1)" id="nodeBtn1" class="roadmap-node-btn p-3 rounded-lg border border-xe-border bg-[#F5F0E8]/70 flex items-center space-x-2.5 text-left opacity-80 hover:opacity-100 transition-all cursor-pointer">
              <span class="node-badge w-7 h-7 rounded-lg bg-xe-celeste text-white font-mono font-bold text-xs flex items-center justify-center shrink-0">1</span>
              <div class="min-w-0">
                <div class="text-sm font-bold text-xe-ink font-display truncate">Fase 1: Desembarco</div>
                <div class="text-[11px] font-mono text-xe-muted truncate">Q1 2027 · MVP & 70-20-10</div>
              </div>
            </button>

            <!-- Node 2 -->
            <button onclick="setRoadmapPhase(2)" id="nodeBtn2" class="roadmap-node-btn p-3 rounded-lg border border-xe-border bg-[#F5F0E8]/70 flex items-center space-x-2.5 text-left opacity-80 hover:opacity-100 transition-all cursor-pointer">
              <span class="node-badge w-7 h-7 rounded-lg bg-amber-600 text-white font-mono font-bold text-xs flex items-center justify-center shrink-0">2</span>
              <div class="min-w-0">
                <div class="text-sm font-bold text-xe-ink font-display truncate">Fase 2: Co-creación</div>
                <div class="text-[11px] font-mono text-xe-muted truncate">Q2 2027 · Célula & Supply</div>
              </div>
            </button>

            <!-- Node 3 -->
            <button onclick="setRoadmapPhase(3)" id="nodeBtn3" class="roadmap-node-btn p-3 rounded-lg border border-xe-border bg-[#F5F0E8]/70 flex items-center space-x-2.5 text-left opacity-80 hover:opacity-100 transition-all cursor-pointer">
              <span class="node-badge w-7 h-7 rounded-lg bg-xe-green text-white font-mono font-bold text-xs flex items-center justify-center shrink-0">3</span>
              <div class="min-w-0">
                <div class="text-sm font-bold text-xe-ink font-display truncate">Fase 3: Escala Global</div>
                <div class="text-[11px] font-mono text-xe-muted truncate">S2 2027 · Agentes & CoE</div>
              </div>
            </button>

          </div>
        </div>

        <!-- DYNAMIC CINEMATIC STAGE (Interactive Phase View - Centered Spotlight with Xertica Brand Geometry) -->
        <div id="roadmapStageContainer" class="relative py-2 flex items-center justify-center min-h-[370px]">
          
          

          <!-- Ambient Frosted Halo Backdrop -->
          <div class="absolute inset-0 max-w-2xl mx-auto rounded-3xl bg-gradient-to-r from-blue-100/30 via-teal-100/20 to-green-100/20 blur-xl pointer-events-none -z-10"></div>
          
          <!-- Focused Centered Stage Card with Frosted Glass -->
          <div id="roadmapStageCard" class="w-full max-w-2xl mx-auto xe-card p-6 lg:p-7 bg-[#FFFEF8]/95 backdrop-blur-xl border border-xe-borderDark/25 shadow-xl rounded-2xl space-y-4 relative z-10">
            <!-- Dynamic concentrated phase details injected by renderRoadmapPhase() -->
          </div>
        </div>

        <!-- FULL COMPARATIVE MATRIX TABLE (Toggled View) -->
        <div id="roadmapMatrixContainer" class="hidden xe-card overflow-hidden border-xe-borderDark bg-[#FFFEF8]">
          <div class="grid grid-cols-12 border-b border-xe-border bg-[#F5F0E8]/70 text-xs lg:text-sm font-mono font-bold text-xe-ink py-2.5 px-4">
            <div class="col-span-3">TRACK / DIMENSIÓN</div>
            <div class="col-span-2 text-center text-xe-blue">FASE 0 (Q4 2026)</div>
            <div class="col-span-2 text-center text-xe-celeste">FASE 1 (Q1 2027)</div>
            <div class="col-span-2 text-center text-amber-600">FASE 2 (Q2 2027)</div>
            <div class="col-span-3 text-center text-xe-green">FASE 3 (S2 2027)</div>
          </div>

          <!-- Row 1: Finanzas & Fondo GET -->
          <div class="grid grid-cols-12 border-b border-xe-border py-2.5 px-4 text-xs items-center hover:bg-[#F5F0E8]/30">
            <div class="col-span-3 font-display font-bold text-sm lg:text-base text-xe-ink">
              1. Finanzas & Fondo GET
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Firma 300 licencias & bloqueo subsidio GET
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Cobro subsidio GET ante entrega de MVP
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Cofinanciamiento de célula conjunta
            </div>
            <div class="col-span-3 text-center text-sm text-xe-gray">
              Consolidación de contrato multianual
            </div>
          </div>

          <!-- Row 2: Despliegue Técnico -->
          <div class="grid grid-cols-12 border-b border-xe-border py-2.5 px-4 text-xs items-center bg-white">
            <div class="col-span-3 font-display font-bold text-sm lg:text-base text-xe-ink">
              2. Despliegue Técnico
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              SSO Azure AD + Políticas DLP aisladas
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Integración con SharePoint y Drive
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Conexión a bases transaccionales SAP
            </div>
            <div class="col-span-3 text-center text-sm text-xe-gray">
              BigQuery + Vertex AI + Agentes Autónomos
            </div>
          </div>

          <!-- Row 3: Adopción Cultural -->
          <div class="grid grid-cols-12 border-b border-xe-border py-2.5 px-4 text-xs items-center hover:bg-[#F5F0E8]/30">
            <div class="col-span-3 font-display font-bold text-sm lg:text-base text-xe-ink">
              3. Adopción Cultural
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Selección de 50 AI Champions
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Despliegue Metodología 70-20-10
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Hackathons y foros de co-creación
            </div>
            <div class="col-span-3 text-center text-sm text-xe-gray">
              Cultura de IA y Centro de Excelencia (CoE)
            </div>
          </div>

          <!-- Row 4: Impacto de Negocio -->
          <div class="grid grid-cols-12 py-2.5 px-4 text-xs items-center bg-white">
            <div class="col-span-3 font-display font-bold text-sm lg:text-base text-xe-ink">
              4. Impacto de Negocio
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Captura de presupuesto remanente Q4
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              MVP operando en People & Culture
            </div>
            <div class="col-span-2 text-center text-sm text-xe-gray">
              Automatización de Compras y Finanzas
            </div>
            <div class="col-span-3 text-center text-sm text-xe-gray font-medium text-xe-ink">
              Escala a Operaciones y Logística Global
            </div>
          </div>
        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>07 / 08</span>
        <span class="tracking-wide">«Roadmap de Escala Industrial · Grupo Modelo 2027»</span>
        <button onclick="goToSlide(8)" class="btn-xe-outline !py-1 text-xs">
          Ver Cierre Estratégico →
        </button>
      </footer>
</section>

    <!-- ==================== SLIDE 8: CIERRE ESTRATÉGICO · VISIÓN 2027 ==================== -->
    <section class="slide" data-slide="8">
      
      <!-- Top Eyebrow -->
      <div class="flex items-center justify-between border-b border-xe-border/60 pb-2">
        <div class="xe-eyebrow">
          <span class="xe-dot bg-xe-coral"></span>
          <span>08. CIERRE ESTRATÉGICO · VISIÓN 2027</span>
        </div>
        <span class="text-xs font-mono text-xe-gray font-medium">Grupo Modelo · Google Cloud · Xertica</span>
      </div>

      <!-- Main Stage: Official Website Hero Layout -->
      <div class="grid grid-cols-12 gap-8 lg:gap-12 my-auto items-center py-2">
        
        <!-- Left: Massive Display Swiss Typography -->
        <div class="col-span-12 lg:col-span-7 flex flex-col justify-center space-y-4">
          <div class="space-y-2">
            <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-stone-100 border border-stone-200">
              <span class="w-2 h-2 rounded-full bg-xe-coral"></span>
              <span class="text-[11px] font-mono font-bold tracking-wider text-xe-ink uppercase">Alianza Estratégica 2026–2027</span>
            </div>

            <!-- Massive Display Typography identical to official xertica.ai -->
            <h1 class="display-title font-black text-5xl sm:text-6xl lg:text-[72px] text-xe-ink tracking-tight leading-[0.92]">
              Unlock Your<br>
              AI Super-<br>
              powers
            </h1>

            <p class="text-xl sm:text-2xl font-display font-medium text-xe-gray tracking-tight pt-1">
              Build the agentic enterprise.
            </p>
          </div>

          <p class="text-sm sm:text-base text-xe-gray leading-relaxed max-w-lg">
            Habilitación de <strong>300 líderes</strong> en People & Culture sobre Microsoft 365, con <strong>100% de subsidio en arquitectura</strong> mediante el Fondo Google GET y cero fricción operativa.
          </p>

          <!-- Key Metrics Pills -->
          <div class="flex flex-wrap gap-2 pt-1">
            <span class="px-3 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-bold text-xe-ink shadow-2xs">
              <span class="text-xe-blue">●</span> 300 Champions
            </span>
            <span class="px-3 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-bold text-xe-ink shadow-2xs">
              <span class="text-xe-green">●</span> 100% Subsidio GET
            </span>
            <span class="px-3 py-1.5 rounded-lg bg-[#FFFEF8] border border-xe-border text-xs font-mono font-bold text-xe-ink shadow-2xs">
              <span class="text-xe-celeste">●</span> Cero Fricción M365
            </span>
          </div>

          <!-- Action Buttons -->
          <div class="pt-2 flex items-center space-x-3.5">
            <button onclick="goToSlide(7)" class="btn-xe-yellow text-sm font-bold !py-3 !px-6 shadow-sm hover:shadow transition-all">
              Explorar Roadmap Multianual →
            </button>
            <button onclick="goToSlide(1)" class="btn-xe-outline text-xs !py-3 !px-4 hover:border-xe-ink transition-all">
              ↺ Portada
            </button>
          </div>
        </div>

        <!-- Right: Official Geometric Artwork (Mosaico) -->
        <div class="col-span-12 lg:col-span-5 flex justify-center">
          <div class="relative w-full max-w-[420px] aspect-square rounded-2xl overflow-hidden shadow-lg border border-xe-borderDark">
            <img src="assets/Figura Xertica.ai - Mosaico.png" alt="Xertica Geometric Artwork" class="w-full h-full object-cover" />
            
            <!-- Floating Executive Seal Badge -->
            <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md border border-xe-border rounded-xl p-3.5 shadow-md flex items-center justify-between">
              <div class="space-y-0.5">
                <div class="text-[10px] font-mono font-bold uppercase tracking-wider text-xe-muted">Alianza Tecnológica</div>
                <div class="text-xs sm:text-sm font-display font-bold text-xe-ink">Grupo Modelo · Google Cloud · Xertica</div>
              </div>
              <span class="text-[10px] font-mono font-bold px-2 py-1 rounded bg-green-50 text-xe-green border border-green-200 uppercase shrink-0">
                Fase 0 Lista
              </span>
            </div>
          </div>
        </div>

      </div>

      <!-- Slide Footer -->
      <footer class="pt-2 border-t border-xe-border/70 flex items-center justify-between text-xs lg:text-sm text-xe-gray font-medium">
        <span>08 / 08</span>
        <span class="tracking-wide">«Grupo Modelo · AI Roadmap 2027 — Alianza Xertica & Google Cloud»</span>
        <span class="text-xs font-mono text-xe-muted">Confidencial · Grupo Modelo</span>
      </footer>
    </section>

  </main>

  <!-- Navigation & Keyboard Script -->
  <script>
    let currentSlide = 1;
    const totalSlides = 8;

    function updateView() {
      // Toggle active classes
      document.querySelectorAll('.slide').forEach(el => {
        const slideNum = parseInt(el.getAttribute('data-slide'));
        if (slideNum === currentSlide) {
          el.classList.add('active');
        } else {
          el.classList.remove('active');
        }
      });

      // Update counter
      const counterEl = document.getElementById('slideCounter');
      if (counterEl) {
        counterEl.textContent = `${String(currentSlide).padStart(2, '0')} / ${String(totalSlides).padStart(2, '0')}`;
      }

      // Update progress fill
      const progressEl = document.getElementById('progressFill');
      if (progressEl) {
        progressEl.style.width = `${(currentSlide / totalSlides) * 100}%`;
      }

      // Update dots
      const dots = document.querySelectorAll('#slideDots button');
      dots.forEach((dot, idx) => {
        if (idx + 1 === currentSlide) {
          dot.className = 'w-2.5 h-2.5 rounded-full bg-xe-blue transition-all scale-110';
        } else {
          dot.className = 'w-2 h-2 rounded-full bg-xe-borderDark hover:bg-xe-gray transition-all';
        }
      });
    }

    function goToSlide(n) {
      if (n >= 1 && n <= totalSlides) {
        currentSlide = n;
        updateView();
      }
    }

    function nextSlide() {
      if (currentSlide < totalSlides) {
        currentSlide++;
        updateView();
      }
    }

    function prevSlide() {
      if (currentSlide > 1) {
        currentSlide--;
        updateView();
      }
    }

    function toggleFullscreen() {
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen().catch(() => {});
      } else {
        if (document.exitFullscreen) {
          document.exitFullscreen();
        }
      }
    }

    // Keyboard navigation with Slide 7 Phase Interception
    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight' || e.key === 'Space' || e.key === 'PageDown') {
        if (currentSlide === 7 && activeRoadmapPhase < 3 && !isMatrixOverview) {
          nextRoadmapPhase();
        } else {
          nextSlide();
        }
      } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
        if (currentSlide === 7 && activeRoadmapPhase > 0 && !isMatrixOverview) {
          prevRoadmapPhase();
        } else {
          prevSlide();
        }
      } else if (e.key === 'Home') {
        goToSlide(1);
      } else if (e.key === 'End') {
        goToSlide(totalSlides);
      } else if (e.key === 'f' || e.key === 'F') {
        toggleFullscreen();
      } else if (e.key >= '1' && e.key <= '8') {
        goToSlide(parseInt(e.key));
      }
    });

    // Touch swipe support
    let touchStartX = 0;
    let touchEndX = 0;
    window.addEventListener('touchstart', e => {
      touchStartX = e.changedTouches[0].screenX;
    }, false);
    window.addEventListener('touchend', e => {
      touchEndX = e.changedTouches[0].screenX;
      if (touchStartX - touchEndX > 50) nextSlide();
      if (touchEndX - touchStartX > 50) prevSlide();
    }, false);


    // ==================== ROADMAP INTERACTIVE ENGINE ====================
    let activeRoadmapPhase = 0;
    let isMatrixOverview = false;

    const roadmapData = [
      {
        phase: 0,
        badge: "FASE 0 · Q4 2026",
        badgeClass: "bg-blue-50 text-xe-blue border-blue-200",
        pill: "Paso 1 de 4",
        title: "Arranque Rápido & Subsidio Google GET",
        subtitle: "Aseguramiento de presupuesto Q4 y subsidio 100% de Google Cloud.",
        filamentWidth: "12.5%",
        items: [
          { title: "Firma Comercial", tag: "300 Licencias Gemini Enterprise Standalone" },
          { title: "Habilitación Técnica", tag: "SSO Azure AD y políticas DLP sin tocar correo" },
          { title: "Subsidio Google GET", tag: "100% de desarrollo y arquitectura cubierto" },
          { title: "Fondos Asegurados", tag: "Inicio inmediato de célula para el MVP" }
        ],
        resultado: "Fondos GET asegurados y 300 licencias activadas"
      },
      {
        phase: 1,
        badge: "FASE 1 · Q1 2027",
        badgeClass: "bg-teal-50 text-xe-celeste border-teal-200",
        pill: "Paso 2 de 4",
        title: "Fundación y Cultura",
        subtitle: "Programa AI Champions y entrega del primer MVP de agentes.",
        filamentWidth: "37.5%",
        items: [
          { title: "Capacitación AI Champions", tag: "Red de 50 líderes embajadores bajo modelo 70-20-10" },
          { title: "Infraestructura Gemini", tag: "Despliegue de GE App para los 300 superusuarios" },
          { title: "Integración Datos Maestros", tag: "Conexión segura a SharePoint y Google Drive" },
          { title: "Primer MVP en Producción", tag: "Agente de búsqueda inteligente de talento y políticas" }
        ],
        resultado: "MVP operando y adopción >85% en líderes"
      },
      {
        phase: 2,
        badge: "FASE 2 · Q2 2027",
        badgeClass: "bg-amber-50 text-amber-800 border-amber-200",
        pill: "Paso 3 de 4",
        title: "Despliegue y Optimización",
        subtitle: "Célula de co-creación y automatización de procesos transaccionales.",
        filamentWidth: "62.5%",
        items: [
          { title: "Célula Ágil de Innovación", tag: "Equipo conjunto de ingenieros Xertica + Modelo" },
          { title: "Operaciones y Logística", tag: "Priorización de casos en manufactura y cadena" },
          { title: "Integración Transaccional", tag: "Conexión técnica de IA con SAP y bases core" },
          { title: "Retorno de Inversión 4x", tag: "Automatización de compras, talento y finanzas" }
        ],
        resultado: "Célula activa y agentes conectados a SAP"
      },
      {
        phase: 3,
        badge: "FASE 3 · S2 2027",
        badgeClass: "bg-green-50 text-xe-green border-green-200",
        pill: "Paso 4 de 4",
        title: "Transformación Total",
        subtitle: "Ecosistema cognitivo integrado con analítica avanzada de Google Cloud.",
        filamentWidth: "100%",
        items: [
          { title: "Ecosistema Cognitivo", tag: "BigQuery + Vertex AI para analítica avanzada" },
          { title: "Predicción Real-Time", tag: "Modelos de demanda e inteligencia de operaciones" },
          { title: "Flujos Multiagente", tag: "Agentes autónomos para automatizaciones complejas" },
          { title: "Liderazgo Industrial", tag: "Modelo híbrido paulatino con cero disrupción operativa" }
        ],
        resultado: "Centro de Excelencia y gobierno autónomo de IA"
      }
    ];

    function renderRoadmapPhase(idx) {
      if (idx < 0 || idx >= roadmapData.length) return;
      activeRoadmapPhase = idx;
      const data = roadmapData[idx];

      // Update Node buttons in Top Rail
      for (let i = 0; i < 4; i++) {
        const btn = document.getElementById(`nodeBtn${i}`);
        if (btn) {
          if (i === idx) {
            btn.className = "roadmap-node-btn active-node p-3 rounded-lg border-2 border-xe-ink bg-white flex items-center space-x-2.5 text-left shadow-sm transition-all";
          } else {
            btn.className = "roadmap-node-btn p-3 rounded-lg border border-xe-border bg-[#F5F0E8]/70 flex items-center space-x-2.5 text-left opacity-80 hover:opacity-100 transition-all";
          }
        }
      }

      // Update Top Progress Bar and Badge
      const progressBar = document.getElementById("roadmapProgressBar");
      const progressPct = document.getElementById("roadmapProgressPct");
      const widths = ["25%", "50%", "75%", "100%"];
      const labels = ["Fase 0 · Q4 2026", "Fase 1 · Q1 2027", "Fase 2 · Q2 2027", "Fase 3 · S2 2027"];
      if (progressBar) progressBar.style.width = widths[idx];
      if (progressPct) progressPct.textContent = labels[idx];

      // Build Focused Centered Stage Card HTML
      const stageCard = document.getElementById("roadmapStageCard");
      if (!stageCard) return;

      stageCard.classList.remove("phase-reveal-active");
      void stageCard.offsetWidth; // trigger reflow
      stageCard.classList.add("phase-reveal-active");

      stageCard.innerHTML = `
        <!-- Focused Card Header with Xertica Symbol -->
        <div class="border-b border-xe-border/70 pb-3.5 space-y-2">
          <div class="flex items-center justify-between">
            <div class="flex items-center space-x-2">
              <span class="text-xs font-mono font-bold px-2.5 py-0.5 rounded border ${data.badgeClass}">
                ${data.badge}
              </span>
            </div>
            <span class="text-xs font-mono text-xe-muted font-semibold">
              ${data.pill}
            </span>
          </div>
          <div>
            <h3 class="display-title text-2xl lg:text-3xl text-xe-ink font-bold leading-tight">
              ${data.title}
            </h3>
            <p class="text-sm text-xe-gray mt-1 leading-relaxed">
              ${data.subtitle}
            </p>
          </div>
        </div>

        <!-- 4 Concentrated Key Highlights (2x2 Grid with Xertica Brand Points) -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 py-1">
          ${data.items.map((it, i) => `
            <div class="p-3.5 rounded-xl border border-xe-border/70 bg-[#F5F0E8]/40 space-y-1.5 hover:border-xe-borderDark transition-colors">
              <div class="flex items-center justify-between border-b border-xe-border/40 pb-1.5">
                <span class="text-[10px] font-mono font-bold tracking-wider text-xe-muted uppercase">PUNTO 0${i+1}</span>
              </div>
              <div class="font-display font-bold text-sm lg:text-[15px] text-xe-ink">${it.title}</div>
              <div class="text-xs text-xe-gray leading-relaxed">${it.tag}</div>
            </div>
          `).join("")}
        </div>

        <!-- Key Outcome Ribbon (Solid calm dot + Xertica Seal) -->
        <div class="p-3 rounded-xl bg-white border border-xe-border flex items-center justify-between shadow-2xs">
          <div class="flex items-center space-x-2.5 text-xs lg:text-sm font-medium">
            <span class="w-2.5 h-2.5 rounded-full bg-xe-green shrink-0"></span>
            <span class="text-xe-muted font-mono">Resultado Clave:</span>
            <strong class="text-xe-ink font-display">${data.resultado}</strong>
          </div>
          <div>
            <span class="text-[10px] font-mono font-bold px-2 py-0.5 rounded bg-green-50 text-xe-green border border-green-200 uppercase">Hito</span>
          </div>
        </div>

        <!-- Integrated Stepper & Action Controls -->
        <div class="pt-2 border-t border-xe-border/60 flex items-center justify-between">
          <button onclick="prevRoadmapPhase()" class="btn-xe-outline text-xs !py-1.5 !px-3.5 ${idx === 0 ? 'opacity-40 cursor-not-allowed' : 'cursor-pointer'}" ${idx === 0 ? 'disabled' : ''}>
            ← Anterior
          </button>
          
          <div class="flex items-center space-x-1.5">
            ${roadmapData.map((d, sIdx) => `
              <span onclick="setRoadmapPhase(${sIdx})" class="h-2 rounded-full transition-all cursor-pointer ${sIdx === idx ? 'w-6 bg-xe-ink' : 'w-2 bg-xe-border hover:bg-xe-gray'}"></span>
            `).join("")}
          </div>

          <button onclick="nextRoadmapPhase()" class="btn-xe-yellow text-xs font-bold !py-1.5 !px-4 shadow-sm">
            ${idx === 3 ? 'Ver Cierre Estratégico →' : 'Siguiente Fase →'}
          </button>
        </div>
      `;
    }

    function setRoadmapPhase(idx) {
      if (isMatrixOverview) {
        toggleRoadmapViewMode(); // return to interactive stage
      }
      renderRoadmapPhase(idx);
    }

    function nextRoadmapPhase() {
      if (activeRoadmapPhase < 3) {
        renderRoadmapPhase(activeRoadmapPhase + 1);
      } else {
        goToSlide(8); // advance to Slide 8
      }
    }

    function prevRoadmapPhase() {
      if (activeRoadmapPhase > 0) {
        renderRoadmapPhase(activeRoadmapPhase - 1);
      }
    }

    function toggleRoadmapViewMode() {
      isMatrixOverview = !isMatrixOverview;
      const stage = document.getElementById("roadmapStageContainer");
      const matrix = document.getElementById("roadmapMatrixContainer");
      const icon = document.getElementById("viewModeIcon");
      const text = document.getElementById("viewModeText");

      if (isMatrixOverview) {
        if (stage) stage.classList.add("hidden");
        if (matrix) matrix.classList.remove("hidden");
        if (icon) icon.textContent = "↺";
        if (text) text.textContent = "Ver Vista Secuencial";
      } else {
        if (stage) stage.classList.remove("hidden");
        if (matrix) matrix.classList.add("hidden");
        if (icon) icon.textContent = "⊞";
        if (text) text.textContent = "Ver Matriz Completa";
        renderRoadmapPhase(activeRoadmapPhase);
      }
    }

    function goToRoadmapPhase(phaseNum) {
      goToSlide(7);
      setRoadmapPhase(phaseNum);
    }

    // Slide 1 Triennial Interactive Stepper
    function selectTriennialPhase(phaseNum) {
      for (let i = 1; i <= 3; i++) {
        const card = document.getElementById(`triennialCard${i}`);
        const sub = document.getElementById(`triennialSub${i}`);
        if (card) {
          if (i === phaseNum) {
            card.className = "triennial-phase-card active-phase p-3.5 rounded-xl border border-blue-200 bg-white flex items-start space-x-3.5 shadow-sm";
            if (sub) sub.classList.remove("hidden");
          } else {
            card.className = "triennial-phase-card p-3.5 rounded-xl border border-xe-border bg-[#F5F0E8]/40 flex items-start space-x-3.5";
            if (sub) sub.classList.add("hidden");
          }
        }
      }
    }

    // Initial render
    updateView();
    renderRoadmapPhase(0);

    // ==================== INTERACTIVE SUBTLE ARCHITECTURAL BACKGROUND ====================
    (function initInteractiveBg() {
      const canvas = document.getElementById('interactiveBg');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      let width, height;
      let dpr = window.devicePixelRatio || 1;
      
      const SPACING = 40;
      const INFLUENCE_RADIUS = 130;
      const MAX_DISP = 3.5;
      const SPRING = 0.07;
      const DAMPING = 0.88;
      
      let points = [];
      let mouse = { x: -1000, y: -1000, active: false };
      let animId = null;
      let isRunning = false;

      function resize() {
        width = window.innerWidth;
        height = window.innerHeight;
        canvas.width = width * dpr;
        canvas.height = height * dpr;
        ctx.scale(dpr, dpr);
        initPoints();
        draw();
      }

      function initPoints() {
        points = [];
        const cols = Math.ceil(width / SPACING) + 1;
        const rows = Math.ceil(height / SPACING) + 1;
        const offsetX = (width - (cols - 1) * SPACING) / 2;
        const offsetY = (height - (rows - 1) * SPACING) / 2;

        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            const ox = offsetX + c * SPACING;
            const oy = offsetY + r * SPACING;
            const isCross = (c % 4 === 0 && r % 4 === 0);
            points.push({
              ox: ox,
              oy: oy,
              x: ox,
              y: oy,
              vx: 0,
              vy: 0,
              isCross: isCross,
              intensity: 0
            });
          }
        }
      }

      function update() {
        let anyMoving = false;

        for (let i = 0; i < points.length; i++) {
          const pt = points[i];
          const dx = mouse.x - pt.ox;
          const dy = mouse.y - pt.oy;
          const dist = Math.sqrt(dx * dx + dy * dy);

          let targetX = pt.ox;
          let targetY = pt.oy;
          let targetIntensity = 0;

          if (mouse.active && dist < INFLUENCE_RADIUS) {
            const force = 1 - (dist / INFLUENCE_RADIUS);
            const angle = Math.atan2(dy, dx);
            const disp = Math.sin(force * Math.PI * 0.5) * MAX_DISP;
            targetX = pt.ox - Math.cos(angle) * disp;
            targetY = pt.oy - Math.sin(angle) * disp;
            targetIntensity = force;
          }

          const ax = (targetX - pt.x) * SPRING;
          const ay = (targetY - pt.y) * SPRING;
          pt.vx = (pt.vx + ax) * DAMPING;
          pt.vy = (pt.vy + ay) * DAMPING;
          pt.x += pt.vx;
          pt.y += pt.vy;
          pt.intensity += (targetIntensity - pt.intensity) * 0.12;

          if (Math.abs(pt.vx) > 0.005 || Math.abs(pt.vy) > 0.005 || Math.abs(pt.x - pt.ox) > 0.05 || Math.abs(pt.y - pt.oy) > 0.05 || pt.intensity > 0.005) {
            anyMoving = true;
          }
        }

        return anyMoving;
      }

      function draw() {
        ctx.clearRect(0, 0, width, height);

        // Ultra-soft atmospheric halo around cursor
        if (mouse.active && mouse.x > 0 && mouse.y > 0) {
          const grad = ctx.createRadialGradient(mouse.x, mouse.y, 10, mouse.x, mouse.y, INFLUENCE_RADIUS * 1.2);
          grad.addColorStop(0, 'rgba(43, 89, 255, 0.022)');
          grad.addColorStop(0.6, 'rgba(0, 168, 107, 0.012)');
          grad.addColorStop(1, 'rgba(245, 240, 232, 0)');
          ctx.fillStyle = grad;
          ctx.fillRect(0, 0, width, height);
        }

        // Render delicate points & crosses
        for (let i = 0; i < points.length; i++) {
          const pt = points[i];

          if (pt.isCross) {
            const arm = 1.8 + pt.intensity * 0.8;
            ctx.lineWidth = 0.65;
            if (pt.intensity > 0.05) {
              ctx.strokeStyle = `rgba(43, 89, 255, ${0.12 + pt.intensity * 0.22})`;
            } else {
              ctx.strokeStyle = 'rgba(90, 80, 65, 0.10)';
            }
            ctx.beginPath();
            ctx.moveTo(pt.x - arm, pt.y);
            ctx.lineTo(pt.x + arm, pt.y);
            ctx.moveTo(pt.x, pt.y - arm);
            ctx.lineTo(pt.x, pt.y + arm);
            ctx.stroke();
          } else {
            const radius = 0.85 + pt.intensity * 0.55;
            if (pt.intensity > 0.05) {
              ctx.fillStyle = `rgba(43, 89, 255, ${0.10 + pt.intensity * 0.22})`;
            } else {
              ctx.fillStyle = 'rgba(90, 80, 65, 0.075)';
            }
            ctx.beginPath();
            ctx.arc(pt.x, pt.y, radius, 0, Math.PI * 2);
            ctx.fill();
          }
        }
      }

      function loop() {
        const moving = update();
        draw();

        if (moving || mouse.active) {
          animId = requestAnimationFrame(loop);
          isRunning = true;
        } else {
          isRunning = false;
          animId = null;
        }
      }

      function startLoop() {
        if (!isRunning) {
          isRunning = true;
          loop();
        }
      }

      window.addEventListener('mousemove', (e) => {
        mouse.x = e.clientX;
        mouse.y = e.clientY;
        mouse.active = true;
        startLoop();
      });

      window.addEventListener('mouseleave', () => {
        mouse.active = false;
        startLoop();
      });

      window.addEventListener('resize', resize);
      resize();
    })();

  </script>
</body>
</html>

```
