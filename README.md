<div align="center">

<!-- ============================================================ -->
<!--  SECTION 1: HERO BANNER — Inline SVG with SMIL animations   -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 320" xmlns="http://www.w3.org/2000/svg" width="900" height="320">
  <defs>
    <!-- Background gradient -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0d1117;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#0f1a2e;stop-opacity:1"/>
    </linearGradient>
    <!-- Cyan glow filter -->
    <filter id="cyanGlow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <!-- Purple glow filter -->
    <filter id="purpleGlow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <!-- Soft text glow -->
    <filter id="textGlow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="2" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <!-- Radial glow for accent nodes -->
    <radialGradient id="cyanNodeGrad" cx="50%" cy="50%" r="50%">
      <stop offset="0%" style="stop-color:#00d4ff;stop-opacity:1"/>
      <stop offset="60%" style="stop-color:#00d4ff;stop-opacity:0.4"/>
      <stop offset="100%" style="stop-color:#00d4ff;stop-opacity:0"/>
    </radialGradient>
    <radialGradient id="purpleNodeGrad" cx="50%" cy="50%" r="50%">
      <stop offset="0%" style="stop-color:#7c3aed;stop-opacity:1"/>
      <stop offset="60%" style="stop-color:#7c3aed;stop-opacity:0.4"/>
      <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:0"/>
    </radialGradient>
    <radialGradient id="greenNodeGrad" cx="50%" cy="50%" r="50%">
      <stop offset="0%" style="stop-color:#10b981;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#10b981;stop-opacity:0"/>
    </radialGradient>
  </defs>

  <!-- Background -->
  <rect width="900" height="320" fill="url(#bgGrad)"/>

  <!-- ── BACKGROUND NODE LAYER (opacity ~0.15) ── -->
  <g opacity="0.15" fill="#00d4ff">
    <circle cx="60" cy="40" r="2.5">
      <animateTransform attributeName="transform" type="translate" values="0,0;8,12;0,0" dur="11s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="200" cy="20" r="2">
      <animateTransform attributeName="transform" type="translate" values="0,0;-6,10;0,0" dur="13s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="380" cy="15" r="2">
      <animateTransform attributeName="transform" type="translate" values="0,0;10,-8;0,0" dur="9s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="600" cy="30" r="3">
      <animateTransform attributeName="transform" type="translate" values="0,0;-8,14;0,0" dur="14s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="800" cy="50" r="2">
      <animateTransform attributeName="transform" type="translate" values="0,0;6,-10;0,0" dur="10s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="850" cy="260" r="2.5">
      <animateTransform attributeName="transform" type="translate" values="0,0;-10,8;0,0" dur="12s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="40" cy="280" r="2">
      <animateTransform attributeName="transform" type="translate" values="0,0;12,-6;0,0" dur="15s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
    <circle cx="700" cy="300" r="2">
      <animateTransform attributeName="transform" type="translate" values="0,0;-7,-12;0,0" dur="11s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    </circle>
  </g>

  <!-- ── MID LAYER NODES + CONNECTING LINES (opacity ~0.4) ── -->
  <g opacity="0.4">
    <!-- Connecting lines with animated dash flow -->
    <line x1="120" y1="80" x2="260" y2="120" stroke="#00d4ff" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2s" repeatCount="indefinite"/>
    </line>
    <line x1="260" y1="120" x2="420" y2="90" stroke="#7c3aed" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.5s" repeatCount="indefinite"/>
    </line>
    <line x1="420" y1="90" x2="600" y2="110" stroke="#00d4ff" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.2s" repeatCount="indefinite"/>
    </line>
    <line x1="600" y1="110" x2="760" y2="85" stroke="#7c3aed" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="1.8s" repeatCount="indefinite"/>
    </line>
    <line x1="120" y1="80" x2="80" y2="220" stroke="#00d4ff" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="3s" repeatCount="indefinite"/>
    </line>
    <line x1="760" y1="85" x2="820" y2="230" stroke="#7c3aed" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.8s" repeatCount="indefinite"/>
    </line>
    <line x1="80" y1="220" x2="260" y2="250" stroke="#00d4ff" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.3s" repeatCount="indefinite"/>
    </line>
    <line x1="260" y1="250" x2="600" y2="240" stroke="#7c3aed" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.6s" repeatCount="indefinite"/>
    </line>
    <line x1="600" y1="240" x2="820" y2="230" stroke="#00d4ff" stroke-width="0.8" stroke-dasharray="6 4">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="1.9s" repeatCount="indefinite"/>
    </line>
    <line x1="420" y1="90" x2="260" y2="250" stroke="#7c3aed" stroke-width="0.6" stroke-dasharray="4 6">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="3.5s" repeatCount="indefinite"/>
    </line>
    <!-- Mid nodes -->
    <circle cx="120" cy="80" r="3" fill="#00d4ff">
      <animateTransform attributeName="transform" type="translate" values="0,0;6,8;0,0" dur="9s" repeatCount="indefinite"/>
    </circle>
    <circle cx="260" cy="120" r="3" fill="#7c3aed">
      <animateTransform attributeName="transform" type="translate" values="0,0;-5,10;0,0" dur="11s" repeatCount="indefinite"/>
    </circle>
    <circle cx="420" cy="90" r="3" fill="#00d4ff">
      <animateTransform attributeName="transform" type="translate" values="0,0;8,-6;0,0" dur="8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="600" cy="110" r="3" fill="#7c3aed">
      <animateTransform attributeName="transform" type="translate" values="0,0;-7,8;0,0" dur="13s" repeatCount="indefinite"/>
    </circle>
    <circle cx="760" cy="85" r="3" fill="#00d4ff">
      <animateTransform attributeName="transform" type="translate" values="0,0;5,10;0,0" dur="10s" repeatCount="indefinite"/>
    </circle>
    <circle cx="80" cy="220" r="3" fill="#7c3aed">
      <animateTransform attributeName="transform" type="translate" values="0,0;10,-5;0,0" dur="12s" repeatCount="indefinite"/>
    </circle>
    <circle cx="260" cy="250" r="3" fill="#00d4ff">
      <animateTransform attributeName="transform" type="translate" values="0,0;-8,6;0,0" dur="9s" repeatCount="indefinite"/>
    </circle>
    <circle cx="600" cy="240" r="3" fill="#7c3aed">
      <animateTransform attributeName="transform" type="translate" values="0,0;6,-9;0,0" dur="14s" repeatCount="indefinite"/>
    </circle>
    <circle cx="820" cy="230" r="3" fill="#00d4ff">
      <animateTransform attributeName="transform" type="translate" values="0,0;-6,7;0,0" dur="11s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- ── FOREGROUND GLOWING ACCENT NODES ── -->
  <!-- Cyan pulse node top-left -->
  <circle cx="150" cy="60" r="18" fill="url(#cyanNodeGrad)" opacity="0.6">
    <animate attributeName="r" values="18;26;18" dur="3s" repeatCount="indefinite" calcMode="spline" keySplines="0.2 0 0.8 1;0.2 0 0.8 1"/>
    <animate attributeName="opacity" values="0.6;0.9;0.6" dur="3s" repeatCount="indefinite"/>
  </circle>
  <circle cx="150" cy="60" r="4" fill="#00d4ff" filter="url(#cyanGlow)">
    <animate attributeName="r" values="4;5.5;4" dur="3s" repeatCount="indefinite"/>
  </circle>

  <!-- Purple pulse node top-right -->
  <circle cx="750" cy="65" r="20" fill="url(#purpleNodeGrad)" opacity="0.5">
    <animate attributeName="r" values="20;30;20" dur="4s" repeatCount="indefinite" calcMode="spline" keySplines="0.2 0 0.8 1;0.2 0 0.8 1" begin="1s"/>
    <animate attributeName="opacity" values="0.5;0.8;0.5" dur="4s" repeatCount="indefinite" begin="1s"/>
  </circle>
  <circle cx="750" cy="65" r="5" fill="#7c3aed" filter="url(#purpleGlow)">
    <animate attributeName="r" values="5;7;5" dur="4s" repeatCount="indefinite" begin="1s"/>
  </circle>

  <!-- Cyan node bottom -->
  <circle cx="300" cy="275" r="16" fill="url(#cyanNodeGrad)" opacity="0.5">
    <animate attributeName="r" values="16;24;16" dur="3.5s" repeatCount="indefinite" begin="0.5s"/>
    <animate attributeName="opacity" values="0.5;0.85;0.5" dur="3.5s" repeatCount="indefinite" begin="0.5s"/>
  </circle>
  <circle cx="300" cy="275" r="4" fill="#00d4ff" filter="url(#cyanGlow)">
    <animate attributeName="r" values="4;6;4" dur="3.5s" repeatCount="indefinite" begin="0.5s"/>
  </circle>

  <!-- Purple node bottom-right -->
  <circle cx="680" cy="265" r="18" fill="url(#purpleNodeGrad)" opacity="0.5">
    <animate attributeName="r" values="18;27;18" dur="2.8s" repeatCount="indefinite" begin="1.5s"/>
    <animate attributeName="opacity" values="0.5;0.9;0.5" dur="2.8s" repeatCount="indefinite" begin="1.5s"/>
  </circle>
  <circle cx="680" cy="265" r="4.5" fill="#7c3aed" filter="url(#purpleGlow)">
    <animate attributeName="r" values="4.5;6.5;4.5" dur="2.8s" repeatCount="indefinite" begin="1.5s"/>
  </circle>

  <!-- ── PIPELINE TEXT ANIMATION ── -->
  <g font-family="'Courier New', monospace" font-size="10" letter-spacing="2" fill="#00d4ff" filter="url(#textGlow)">
    <!-- INPUT -->
    <text x="90" y="175" text-anchor="middle" opacity="0">
      INPUT
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="0.2s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="0.2s" fill="freeze"/>
    </text>
    <!-- → -->
    <text x="130" y="175" text-anchor="middle" opacity="0" fill="#334155">
      →
      <animate attributeName="opacity" values="0;1" dur="0.4s" begin="0.6s" fill="freeze"/>
    </text>
    <!-- RETRIEVAL -->
    <text x="185" y="175" text-anchor="middle" opacity="0">
      RETRIEVAL
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="0.6s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="0.6s" fill="freeze"/>
    </text>
    <!-- → -->
    <text x="234" y="175" text-anchor="middle" opacity="0" fill="#334155">
      →
      <animate attributeName="opacity" values="0;1" dur="0.4s" begin="1.0s" fill="freeze"/>
    </text>
    <!-- CONTEXT -->
    <text x="285" y="175" text-anchor="middle" opacity="0">
      CONTEXT
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="1.0s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="1.0s" fill="freeze"/>
    </text>
    <!-- → -->
    <text x="336" y="175" text-anchor="middle" opacity="0" fill="#334155">
      →
      <animate attributeName="opacity" values="0;1" dur="0.4s" begin="1.4s" fill="freeze"/>
    </text>
    <!-- REASONING -->
    <text x="395" y="175" text-anchor="middle" opacity="0">
      REASONING
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="1.4s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="1.4s" fill="freeze"/>
    </text>
    <!-- → -->
    <text x="450" y="175" text-anchor="middle" opacity="0" fill="#334155">
      →
      <animate attributeName="opacity" values="0;1" dur="0.4s" begin="1.8s" fill="freeze"/>
    </text>
    <!-- EVALUATION -->
    <text x="516" y="175" text-anchor="middle" opacity="0">
      EVALUATION
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="1.8s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="1.8s" fill="freeze"/>
    </text>
    <!-- → -->
    <text x="572" y="175" text-anchor="middle" opacity="0" fill="#334155">
      →
      <animate attributeName="opacity" values="0;1" dur="0.4s" begin="2.2s" fill="freeze"/>
    </text>
    <!-- OUTPUT -->
    <text x="625" y="175" text-anchor="middle" opacity="0">
      OUTPUT
      <animate attributeName="opacity" values="0;1" dur="0.5s" begin="2.2s" fill="freeze"/>
      <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.5s" begin="2.2s" fill="freeze"/>
    </text>
  </g>

  <!-- Underline sweep after pipeline -->
  <line x1="58" y1="180" x2="666" y2="180" stroke="#00d4ff" stroke-width="1" opacity="0.6"
        stroke-dasharray="610" stroke-dashoffset="610">
    <animate attributeName="stroke-dashoffset" values="610;0" dur="0.8s" begin="2.6s" fill="freeze" calcMode="spline" keySplines="0.4 0 0.2 1"/>
  </line>

  <!-- ── NAME ── -->
  <text x="450" y="100" font-family="'Courier New', monospace" font-size="30" font-weight="bold"
        fill="white" text-anchor="middle" letter-spacing="4" opacity="0" filter="url(#textGlow)">
    SOHAM SINGH MEHRA
    <animate attributeName="opacity" values="0;1" dur="0.8s" begin="0.1s" fill="freeze"/>
    <animateTransform attributeName="transform" type="translate" values="0,12;0,0" dur="0.8s" begin="0.1s" fill="freeze"/>
  </text>

  <!-- ── SUBTITLE ── -->
  <text x="450" y="128" font-family="'Courier New', monospace" font-size="12"
        fill="#94a3b8" text-anchor="middle" letter-spacing="3" opacity="0">
    AI SYSTEMS ENGINEER · GENERATIVE AI · RAG
    <animate attributeName="opacity" values="0;1" dur="0.8s" begin="0.5s" fill="freeze"/>
    <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="0.8s" begin="0.5s" fill="freeze"/>
  </text>

  <!-- Blinking cursor after subtitle -->
  <rect x="690" y="115" width="2" height="14" fill="#94a3b8" opacity="0">
    <animate attributeName="opacity" values="0;0;1;1;0" dur="1s" begin="1.2s" repeatCount="indefinite"/>
  </rect>

  <!-- ── IDENTITY TAGLINE ── -->
  <text x="450" y="218" font-family="Georgia, serif" font-size="14" font-style="italic"
        fill="white" text-anchor="middle" opacity="0">
    "Building AI systems that get better with scrutiny."
    <animate attributeName="opacity" values="0;1" dur="1s" begin="1.5s" fill="freeze"/>
    <animateTransform attributeName="transform" type="translate" values="0,10;0,0" dur="1s" begin="1.5s" fill="freeze"/>
  </text>

  <!-- ── ACTIVE INDICATOR (top-right) ── -->
  <circle cx="855" cy="20" r="5" fill="#10b981">
    <animate attributeName="opacity" values="1;0.2;1" dur="2s" repeatCount="indefinite" calcMode="spline" keySplines="0.4 0 0.6 1;0.4 0 0.6 1"/>
    <animate attributeName="r" values="5;7;5" dur="2s" repeatCount="indefinite"/>
  </circle>
  <circle cx="855" cy="20" r="10" fill="#10b981" opacity="0.2">
    <animate attributeName="r" values="10;16;10" dur="2s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0.2;0;0.2" dur="2s" repeatCount="indefinite"/>
  </circle>
  <text x="868" y="24" font-family="'Courier New', monospace" font-size="9" fill="#10b981" letter-spacing="1">SYSTEMS ONLINE</text>
</svg>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER A — Animated SVG Wave                                -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 30" xmlns="http://www.w3.org/2000/svg" width="100%" height="30">
  <path d="M0,15 Q50,5 100,15 Q150,25 200,15 Q250,5 300,15 Q350,25 400,15 Q450,5 500,15 Q550,25 600,15 Q650,5 700,15 Q750,25 800,15 Q850,5 900,15"
        fill="none" stroke="#00d4ff" stroke-width="1.5" opacity="0.4"
        stroke-dasharray="1200" stroke-dashoffset="1200">
    <animate attributeName="stroke-dashoffset" values="1200;0;-1200" dur="4s" repeatCount="indefinite" calcMode="linear"/>
  </path>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 2: ABOUT                                             -->
<!-- ============================================================ -->

<table border="0" cellpadding="0" cellspacing="0" width="100%"><tr><td align="center">
<br/>

<blockquote>
<strong>Most people building with AI focus on what a system can do.<br/>
I am more interested in what makes it fail.</strong>
</blockquote>

<br/>

<sub><i>I engineer the systems surrounding language models — retrieval, context, orchestration, evaluation, and reliability.</i></sub>

<br/><br/>

<table border="0" cellpadding="12" cellspacing="4">
  <tr>
    <td align="center" width="150">
      🔍<br/><strong>RETRIEVAL</strong><br/><sub>Hybrid search, dense + sparse, reranking</sub>
    </td>
    <td align="center" width="150">
      🧠<br/><strong>REASONING</strong><br/><sub>Context assembly, grounding, generation</sub>
    </td>
    <td align="center" width="150">
      🔁<br/><strong>EVALUATION</strong><br/><sub>RAGAS, hallucination detection, quality metrics</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="150">
      🛠️<br/><strong>ORCHESTRATION</strong><br/><sub>LangGraph agents, tool use, MCP</sub>
    </td>
    <td align="center" width="150">
      ⚡<br/><strong>RELIABILITY</strong><br/><sub>Failure tracing, debugging, improvement loops</sub>
    </td>
    <td align="center" width="150">
      🏗️<br/><strong>BACKEND</strong><br/><sub>FastAPI, PostgreSQL, Supabase, Redis</sub>
    </td>
  </tr>
</table>

<br/>
</td></tr></table>

<!-- ============================================================ -->
<!-- DIVIDER B — Dot Matrix                                       -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 24" xmlns="http://www.w3.org/2000/svg" width="100%" height="24">
  <line x1="0" y1="12" x2="900" y2="12" stroke="#1e2938" stroke-width="1"/>
  <circle cx="100" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="0s" repeatCount="indefinite"/></circle>
  <circle cx="200" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="0.25s" repeatCount="indefinite"/></circle>
  <circle cx="300" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="0.5s" repeatCount="indefinite"/></circle>
  <circle cx="400" cy="12" r="3" fill="#00d4ff"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="0.75s" repeatCount="indefinite"/></circle>
  <circle cx="500" cy="12" r="3" fill="#00d4ff"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="1.0s" repeatCount="indefinite"/></circle>
  <circle cx="600" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="1.25s" repeatCount="indefinite"/></circle>
  <circle cx="700" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="1.5s" repeatCount="indefinite"/></circle>
  <circle cx="800" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2s" begin="1.75s" repeatCount="indefinite"/></circle>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 3: ARCHITECTURE PIPELINES                           -->
<!-- ============================================================ -->

<!-- PIPELINE 1: RETRIEVAL SYSTEM -->

<svg viewBox="0 0 900 110" xmlns="http://www.w3.org/2000/svg" width="900">
  <rect width="900" height="110" fill="#0d1117"/>
  <!-- Label -->
  <text x="20" y="22" font-family="'Courier New', monospace" font-size="11" fill="#00d4ff" letter-spacing="2">01 / RETRIEVAL SYSTEM</text>
  <text x="20" y="38" font-family="'Courier New', monospace" font-size="9" fill="#475569">Hybrid search with neural reranking</text>

  <!-- Boxes -->
  <rect x="10"  y="50" width="72" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="46"  y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">QUERY</text>

  <rect x="104" y="50" width="90" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="149" y="68" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">DENSE</text>
  <text x="149" y="79" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">RETRIEVAL</text>

  <rect x="216" y="50" width="90" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="261" y="68" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">SPARSE</text>
  <text x="261" y="79" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">RETRIEVAL</text>

  <rect x="328" y="50" width="84" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="370" y="68" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">RRF</text>
  <text x="370" y="79" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">FUSION</text>

  <rect x="434" y="50" width="84" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="476" y="68" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">RE-</text>
  <text x="476" y="79" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">RANKING</text>

  <rect x="540" y="50" width="84" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="582" y="71" font-family="'Courier New', monospace" font-size="7.5" fill="white" text-anchor="middle">CONTEXT</text>

  <rect x="646" y="50" width="90" height="34" rx="4" fill="#1e2938" stroke="#00d4ff" stroke-width="1.5"/>
  <text x="691" y="71" font-family="'Courier New', monospace" font-size="7.5" fill="#00d4ff" text-anchor="middle">GENERATION</text>

  <!-- Arrows -->
  <line x1="82" y1="67" x2="102" y2="67" stroke="#00d4ff" stroke-width="1.5" marker-end="url(#arrowC)"/>
  <line x1="194" y1="67" x2="214" y2="67" stroke="#00d4ff" stroke-width="1.5"/>
  <line x1="306" y1="67" x2="326" y2="67" stroke="#00d4ff" stroke-width="1.5"/>
  <line x1="412" y1="67" x2="432" y2="67" stroke="#00d4ff" stroke-width="1.5"/>
  <line x1="518" y1="67" x2="538" y2="67" stroke="#00d4ff" stroke-width="1.5"/>
  <line x1="624" y1="67" x2="644" y2="67" stroke="#00d4ff" stroke-width="1.5"/>
  <polygon points="100,64 100,70 104,67" fill="#00d4ff"/>
  <polygon points="212,64 212,70 216,67" fill="#00d4ff"/>
  <polygon points="324,64 324,70 328,67" fill="#00d4ff"/>
  <polygon points="430,64 430,70 434,67" fill="#00d4ff"/>
  <polygon points="536,64 536,70 540,67" fill="#00d4ff"/>
  <polygon points="642,64 642,70 646,67" fill="#00d4ff"/>

  <!-- Animated traveling dot -->
  <circle r="4" fill="#00d4ff" opacity="0.9">
    <filter id="f1"><feGaussianBlur stdDeviation="1.5"/></filter>
    <animateMotion dur="4s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#p1path"/>
    </animateMotion>
  </circle>
  <path id="p1path" d="M46,67 L149,67 L261,67 L370,67 L476,67 L582,67 L691,67" fill="none"/>
</svg>

<br/>

<!-- PIPELINE 2: AGENTIC WORKFLOW -->

<svg viewBox="0 0 900 130" xmlns="http://www.w3.org/2000/svg" width="900">
  <rect width="900" height="130" fill="#0d1117"/>
  <text x="20" y="22" font-family="'Courier New', monospace" font-size="11" fill="#7c3aed" letter-spacing="2">02 / AGENTIC WORKFLOW</text>
  <text x="20" y="38" font-family="'Courier New', monospace" font-size="9" fill="#475569">Tool orchestration with closed-loop evaluation</text>

  <!-- Boxes row 1 -->
  <rect x="10"   y="50" width="80" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="50"   y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">UNDERSTAND</text>

  <rect x="112"  y="50" width="72" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="148"  y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">PLAN</text>

  <rect x="206"  y="50" width="88" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="250"  y="68" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">SELECT</text>
  <text x="250"  y="79" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">TOOL</text>

  <rect x="316"  y="50" width="80" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="356"  y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">EXECUTE</text>

  <rect x="418"  y="50" width="80" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="458"  y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">OBSERVE</text>

  <rect x="520"  y="50" width="80" height="34" rx="4" fill="#1e2938" stroke="#7c3aed" stroke-width="1.5"/>
  <text x="560"  y="71" font-family="'Courier New', monospace" font-size="8" fill="#7c3aed" text-anchor="middle">EVALUATE</text>

  <rect x="622"  y="50" width="80" height="34" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="662"  y="71" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">REPORT</text>

  <!-- Forward arrows -->
  <polygon points="109,64 109,70 113,67" fill="#7c3aed"/>
  <polygon points="203,64 203,70 207,67" fill="#7c3aed"/>
  <polygon points="313,64 313,70 317,67" fill="#7c3aed"/>
  <polygon points="415,64 415,70 419,67" fill="#7c3aed"/>
  <polygon points="517,64 517,70 521,67" fill="#7c3aed"/>
  <polygon points="619,64 619,70 623,67" fill="#7c3aed"/>
  <line x1="90" y1="67" x2="112" y2="67" stroke="#7c3aed" stroke-width="1.5"/>
  <line x1="184" y1="67" x2="206" y2="67" stroke="#7c3aed" stroke-width="1.5"/>
  <line x1="294" y1="67" x2="316" y2="67" stroke="#7c3aed" stroke-width="1.5"/>
  <line x1="396" y1="67" x2="418" y2="67" stroke="#7c3aed" stroke-width="1.5"/>
  <line x1="498" y1="67" x2="520" y2="67" stroke="#7c3aed" stroke-width="1.5"/>
  <line x1="600" y1="67" x2="622" y2="67" stroke="#7c3aed" stroke-width="1.5"/>

  <!-- Feedback loop: EVALUATE → PLAN -->
  <path d="M560,84 Q560,110 148,110 Q148,90 148,84" fill="none" stroke="#7c3aed" stroke-width="1" stroke-dasharray="5 3" opacity="0.7"/>
  <polygon points="145,84 148,90 151,84" fill="#7c3aed" opacity="0.7"/>
  <text x="354" y="122" font-family="'Courier New', monospace" font-size="7" fill="#7c3aed" text-anchor="middle" opacity="0.7">↺ feedback loop</text>

  <!-- Traveling dot -->
  <circle r="4" fill="#7c3aed" opacity="0.9">
    <animateMotion dur="5s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#p2path"/>
    </animateMotion>
  </circle>
  <path id="p2path" d="M50,67 L148,67 L250,67 L356,67 L458,67 L560,67 L662,67" fill="none"/>
</svg>

<br/>

<!-- PIPELINE 3: RELIABILITY LOOP (cycle) -->

<svg viewBox="0 0 900 220" xmlns="http://www.w3.org/2000/svg" width="900">
  <rect width="900" height="220" fill="#0d1117"/>
  <text x="20" y="22" font-family="'Courier New', monospace" font-size="11" fill="#10b981" letter-spacing="2">03 / RELIABILITY LOOP</text>
  <text x="20" y="38" font-family="'Courier New', monospace" font-size="9" fill="#475569">Continuous improvement through failure analysis</text>

  <!-- Pentagon cycle: 5 nodes at center (450, 130) radius 80 -->
  <!-- Node positions (pentagon, top-first):
       GROUND:         450, 50  (top)
       EVALUATE:       525, 102 (top-right)
       DETECT FAILURE: 495, 180 (bottom-right)
       DEBUG:          405, 180 (bottom-left)
       IMPROVE:        375, 102 (top-left)
  -->
  <!-- Boxes -->
  <rect x="406" y="38"  width="88" height="30" rx="4" fill="#1e2938" stroke="#10b981" stroke-width="1.5"/>
  <text x="450"  y="57" font-family="'Courier New', monospace" font-size="8" fill="#10b981" text-anchor="middle">GROUND</text>

  <rect x="522" y="90"  width="88" height="30" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="566"  y="109" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">EVALUATE</text>

  <rect x="492" y="168" width="100" height="30" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="542" y="186" font-family="'Courier New', monospace" font-size="7" fill="white" text-anchor="middle">DETECT FAILURE</text>

  <rect x="308" y="168" width="88" height="30" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="352"  y="186" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">DEBUG</text>

  <rect x="290" y="90"  width="88" height="30" rx="4" fill="#1e2938" stroke="#334155" stroke-width="1"/>
  <text x="334"  y="109" font-family="'Courier New', monospace" font-size="8" fill="white" text-anchor="middle">IMPROVE</text>

  <!-- Cycle arrows -->
  <path d="M494,53 Q530,60 522,95" fill="none" stroke="#10b981" stroke-width="1.5"/>
  <polygon points="519,93 525,97 522,88" fill="#10b981"/>

  <path d="M610,110 Q620,145 592,168" fill="none" stroke="#10b981" stroke-width="1.5"/>
  <polygon points="590,165 595,172 588,169" fill="#10b981"/>

  <path d="M492,183 L396,183" fill="none" stroke="#10b981" stroke-width="1.5"/>
  <polygon points="398,180 393,183 398,186" fill="#10b981"/>

  <path d="M308,183 Q278,145 290,110" fill="none" stroke="#10b981" stroke-width="1.5"/>
  <polygon points="287,112 290,104 293,112" fill="#10b981"/>

  <path d="M334,90 Q370,65 406,53" fill="none" stroke="#10b981" stroke-width="1.5"/>
  <polygon points="404,50 410,57 407,50" fill="#10b981"/>

  <!-- Animated traveling dot around cycle -->
  <circle r="5" fill="#10b981" opacity="0.9">
    <animateMotion dur="6s" repeatCount="indefinite" calcMode="linear" rotate="auto">
      <mpath href="#p3path"/>
    </animateMotion>
  </circle>
  <path id="p3path" d="M450,53 Q530,60 566,105 Q620,145 542,183 Q444,183 352,183 Q278,145 334,105 Q370,65 450,53" fill="none"/>
</svg>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER C — Data-Stream                                      -->
<!-- ============================================================ -->

<div align="center">
  <br/>
  <sub><code>── ── ──&nbsp;&nbsp;[ TECH STACK ]&nbsp;&nbsp;── ── ──</code></sub>
  <br/><br/>
</div>

<!-- ============================================================ -->
<!-- SECTION 4: TECH STACK BADGES                                 -->
<!-- ============================================================ -->

<div align="center">

<sub>LANGUAGES</sub><br/>
<img src="https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-4479a1?style=for-the-badge&logo=postgresql&logoColor=white"/>

<br/><br/>

<sub>GENERATIVE AI</sub><br/>
<img src="https://img.shields.io/badge/LangChain-1c3a4a?style=for-the-badge&logo=chainlink&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1c3a4a?style=for-the-badge&logo=chainlink&logoColor=00d4ff"/>
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq-f55036?style=for-the-badge&logo=groq&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-4285f4?style=for-the-badge&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/RAGAS-7c3aed?style=for-the-badge&logo=python&logoColor=white"/>

<br/><br/>

<sub>RETRIEVAL</sub><br/>
<img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/FastEmbed-00d4ff?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/BM25-334155?style=for-the-badge&logo=elasticsearch&logoColor=white"/>
<img src="https://img.shields.io/badge/Hybrid Search-1e2938?style=for-the-badge&logo=elasticsearch&logoColor=00d4ff"/>

<br/><br/>

<sub>BACKEND</sub><br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-dc382d?style=for-the-badge&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Pydantic-e92063?style=for-the-badge&logo=pydantic&logoColor=white"/>

<br/><br/>

<sub>INFRASTRUCTURE</sub><br/>
<img src="https://img.shields.io/badge/Docker-2496ed?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub Actions-2088ff?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/REST APIs-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>

</div>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER D — Circuit Trace                                    -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 20" xmlns="http://www.w3.org/2000/svg" width="100%" height="20">
  <polyline points="0,10 350,10 350,6 550,6 550,10 900,10" fill="none" stroke="#1e2938" stroke-width="1.5"/>
  <!-- Traveling dot -->
  <circle r="3" fill="#7c3aed">
    <animateMotion dur="3s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#circuitPath"/>
    </animateMotion>
  </circle>
  <path id="circuitPath" d="M0,10 L350,10 L350,6 L550,6 L550,10 L900,10" fill="none"/>
  <!-- Glow halo -->
  <circle r="6" fill="#7c3aed" opacity="0.25">
    <animateMotion dur="3s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#circuitPath"/>
    </animateMotion>
  </circle>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 5: PROJECTS                                          -->
<!-- ============================================================ -->

<div align="center">
<sub><code>── ── ──&nbsp;&nbsp;[ PROJECTS ]&nbsp;&nbsp;── ── ──</code></sub>
</div>

<br/>

<table border="0" cellpadding="0" cellspacing="8" width="100%">

<!-- PROJECT 1: Clinical Trial Navigator -->
<tr><td>
<table border="1" cellpadding="14" cellspacing="0" width="100%" style="border-color:#00d4ff;border-radius:8px;border-left:4px solid #00d4ff;">
<tr><td>
<strong>🟢 &nbsp; Clinical Trial Navigator &nbsp;—&nbsp; <code>Clinic_RAG</code></strong><br/>
<sub><code>[ RAG SYSTEM ]</code></sub><br/><br/>
Hybrid retrieval pipeline over clinical trial data with reranking, grounding, and RAGAS evaluation. Implements dense + sparse fusion (RRF) over PostgreSQL with pgvector, evaluated end-to-end with RAGAS faithfulness and relevance metrics.<br/><br/>
<img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1c3a4a?style=flat-square&logo=chainlink&logoColor=white"/>
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/RAGAS-7c3aed?style=flat-square&logo=python&logoColor=white"/>
</td></tr>
</table>
</td></tr>

<tr><td height="8"></td></tr>

<!-- PROJECT 2: Agentic SRE -->
<tr><td>
<table border="1" cellpadding="14" cellspacing="0" width="100%" style="border-color:#7c3aed;border-radius:8px;border-left:4px solid #7c3aed;">
<tr><td>
<strong>🟣 &nbsp; Agentic SRE</strong><br/>
<sub><code>[ AGENTIC AI ]</code></sub><br/><br/>
Autonomous site reliability agent using LangGraph with tool orchestration, failure detection, and observability. The agent operates a closed loop: detect anomaly → plan response → execute tools → observe outcome → report.<br/><br/>
<img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1c3a4a?style=flat-square&logo=chainlink&logoColor=00d4ff"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-dc382d?style=flat-square&logo=redis&logoColor=white"/>
</td></tr>
</table>
</td></tr>

<tr><td height="8"></td></tr>

<!-- PROJECT 3: Multi-Tenant Restaurant AI Chatbot -->
<tr><td>
<table border="1" cellpadding="14" cellspacing="0" width="100%" style="border-color:#10b981;border-radius:8px;border-left:4px solid #10b981;">
<tr><td>
<strong>🟢 &nbsp; Multi-Tenant Restaurant AI Chatbot</strong><br/>
<sub><code>[ MULTI-TENANT AI ]</code></sub><br/><br/>
Tenant-isolated AI chatbot system with context management, retrieval, and production-ready backend. Each tenant's data, context, and conversation history is fully scoped — no cross-contamination at the retrieval or generation layer.<br/><br/>
<img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1c3a4a?style=flat-square&logo=chainlink&logoColor=white"/>
</td></tr>
</table>
</td></tr>

</table>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER A — Wave (second use)                                -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 30" xmlns="http://www.w3.org/2000/svg" width="100%" height="30">
  <path d="M0,15 Q75,5 150,15 Q225,25 300,15 Q375,5 450,15 Q525,25 600,15 Q675,5 750,15 Q825,25 900,15"
        fill="none" stroke="#7c3aed" stroke-width="1.5" opacity="0.4"
        stroke-dasharray="1200" stroke-dashoffset="1200">
    <animate attributeName="stroke-dashoffset" values="1200;0;-1200" dur="5s" repeatCount="indefinite" calcMode="linear"/>
  </path>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 6: GITHUB STATS                                      -->
<!-- ============================================================ -->

<div align="center">
<sub><code>── ── ──&nbsp;&nbsp;[ GITHUB STATS ]&nbsp;&nbsp;── ── ──</code></sub>
<br/><br/>

<table border="0" cellpadding="4" cellspacing="0">
<tr>
<td align="center">
<img src="https://github-readme-stats.vercel.app/api?username=USERNAME&theme=tokyonight&show_icons=true&hide_border=true&count_private=true&bg_color=0d1117&title_color=00d4ff&icon_color=7c3aed&text_color=94a3b8" height="165"/>
</td>
<td align="center">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=USERNAME&theme=tokyonight&layout=compact&hide_border=true&bg_color=0d1117&title_color=00d4ff&text_color=94a3b8" height="165"/>
</td>
</tr>
<tr>
<td colspan="2" align="center">
<img src="https://streak-stats.demolab.com?user=USERNAME&theme=tokyonight&hide_border=true&background=0d1117&ring=00d4ff&fire=7c3aed&currStreakLabel=00d4ff" width="700"/>
</td>
</tr>
</table>

</div>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER B — Dot Matrix (second)                             -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 24" xmlns="http://www.w3.org/2000/svg" width="100%" height="24">
  <line x1="0" y1="12" x2="900" y2="12" stroke="#1e2938" stroke-width="1"/>
  <circle cx="150" cy="12" r="3" fill="#00d4ff"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" begin="0s" repeatCount="indefinite"/></circle>
  <circle cx="300" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" begin="0.4s" repeatCount="indefinite"/></circle>
  <circle cx="450" cy="12" r="3" fill="#00d4ff"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" begin="0.8s" repeatCount="indefinite"/></circle>
  <circle cx="600" cy="12" r="3" fill="#7c3aed"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" begin="1.2s" repeatCount="indefinite"/></circle>
  <circle cx="750" cy="12" r="3" fill="#00d4ff"><animate attributeName="opacity" values="0.2;1;0.2" dur="2.4s" begin="1.6s" repeatCount="indefinite"/></circle>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 7: CURRENTLY EXPLORING                               -->
<!-- ============================================================ -->

<div align="center">
<sub><code>── ── ──&nbsp;&nbsp;[ CURRENTLY EXPLORING ]&nbsp;&nbsp;── ── ──</code></sub>
</div>

<br/>

<!-- Scrolling ticker -->
<svg viewBox="0 0 900 36" xmlns="http://www.w3.org/2000/svg" width="100%" height="36">
  <rect width="900" height="36" fill="#0d1117"/>
  <rect x="0" y="0" width="900" height="36" fill="none" stroke="#1e2938" stroke-width="1"/>
  <clipPath id="tickerClip">
    <rect x="10" y="0" width="880" height="36"/>
  </clipPath>
  <g clip-path="url(#tickerClip)">
    <text y="23" font-family="'Courier New', monospace" font-size="11" fill="#00d4ff" letter-spacing="2">
      <tspan fill="#00d4ff">ADVANCED RAG</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">AGENTIC WORKFLOWS</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">MODEL CONTEXT PROTOCOL</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">RERANKING</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">AI EVALUATION</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">PRODUCTION AI</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">DOCKER</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">DSA</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <animateTransform attributeName="transform" type="translate" from="0,0" to="-900,0" dur="20s" repeatCount="indefinite" calcMode="linear"/>
    </text>
    <text x="900" y="23" font-family="'Courier New', monospace" font-size="11" fill="#00d4ff" letter-spacing="2">
      <tspan fill="#00d4ff">ADVANCED RAG</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">AGENTIC WORKFLOWS</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">MODEL CONTEXT PROTOCOL</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">RERANKING</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">AI EVALUATION</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">PRODUCTION AI</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">DOCKER</tspan>
      <tspan fill="#7c3aed">  ·  </tspan>
      <tspan fill="#00d4ff">DSA</tspan>
      <animateTransform attributeName="transform" type="translate" from="0,0" to="-900,0" dur="20s" repeatCount="indefinite" calcMode="linear"/>
    </text>
  </g>
</svg>

<br/><br/>

<div align="center">

<table border="0" cellpadding="8" cellspacing="4">
  <tr>
    <td align="center" valign="top" width="200">
      <strong>ADVANCED</strong><br/>
      <sub>Advanced RAG</sub><br/>
      <sub>Agentic AI</sub><br/>
      <sub>MCP</sub><br/>
      <sub>Reranking</sub><br/>
      <sub>AI Evaluation</sub>
    </td>
    <td align="center" valign="top" width="200">
      <strong>PRODUCTION</strong><br/>
      <sub>Docker</sub><br/>
      <sub>Cloud Deploy</sub><br/>
      <sub>CI/CD</sub><br/>
      <sub>Backend Eng.</sub>
    </td>
    <td align="center" valign="top" width="200">
      <strong>FOUNDATIONS</strong><br/>
      <sub>DSA</sub><br/>
      <sub>CS Fundamentals</sub><br/>
      <sub>System Design</sub>
    </td>
  </tr>
</table>

</div>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER C — Data Stream                                      -->
<!-- ============================================================ -->

<div align="center">
<sub><code>── ── ──&nbsp;&nbsp;[ WRITING ]&nbsp;&nbsp;── ── ──</code></sub>
<br/><br/>
</div>

<!-- ============================================================ -->
<!-- SECTION 8: WRITING                                           -->
<!-- ============================================================ -->

<div align="center">

<sub><strong>GENAI · AI SYSTEMS · ENGINEERING</strong></sub><br/>
<sub><i>Notes and explorations on building reliable AI systems.</i></sub>

<br/><br/>

<a href="https://medium.com/@sohammehra04">
  <img src="https://img.shields.io/badge/Medium-sohammehra04-black?style=for-the-badge&logo=medium&logoColor=white"/>
</a>

</div>

<br/>

<!-- ============================================================ -->
<!-- DIVIDER D — Circuit Trace (second)                          -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 20" xmlns="http://www.w3.org/2000/svg" width="100%" height="20">
  <polyline points="0,10 200,10 200,6 400,6 400,14 600,14 600,10 900,10" fill="none" stroke="#1e2938" stroke-width="1.5"/>
  <circle r="3" fill="#00d4ff">
    <animateMotion dur="4s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#circuit2"/>
    </animateMotion>
  </circle>
  <circle r="6" fill="#00d4ff" opacity="0.2">
    <animateMotion dur="4s" repeatCount="indefinite" calcMode="linear">
      <mpath href="#circuit2"/>
    </animateMotion>
  </circle>
  <path id="circuit2" d="M0,10 L200,10 L200,6 L400,6 L400,14 L600,14 L600,10 L900,10" fill="none"/>
</svg>

<br/>

<!-- ============================================================ -->
<!-- SECTION 9: FOOTER BANNER                                     -->
<!-- ============================================================ -->

<svg viewBox="0 0 900 160" xmlns="http://www.w3.org/2000/svg" width="900" height="160">
  <rect width="900" height="160" fill="#0d1117"/>

  <!-- Sparse background nodes -->
  <g opacity="0.12" fill="#00d4ff">
    <circle cx="80" cy="30" r="2"><animateTransform attributeName="transform" type="translate" values="0,0;6,8;0,0" dur="11s" repeatCount="indefinite"/></circle>
    <circle cx="250" cy="20" r="1.5"><animateTransform attributeName="transform" type="translate" values="0,0;-5,10;0,0" dur="13s" repeatCount="indefinite"/></circle>
    <circle cx="500" cy="15" r="2"><animateTransform attributeName="transform" type="translate" values="0,0;8,-6;0,0" dur="9s" repeatCount="indefinite"/></circle>
    <circle cx="700" cy="30" r="1.5"><animateTransform attributeName="transform" type="translate" values="0,0;-7,8;0,0" dur="12s" repeatCount="indefinite"/></circle>
    <circle cx="850" cy="140" r="2"><animateTransform attributeName="transform" type="translate" values="0,0;5,-8;0,0" dur="10s" repeatCount="indefinite"/></circle>
    <circle cx="50" cy="130" r="1.5"><animateTransform attributeName="transform" type="translate" values="0,0;10,5;0,0" dur="14s" repeatCount="indefinite"/></circle>
  </g>

  <!-- Sparse lines -->
  <g opacity="0.2">
    <line x1="80" y1="30" x2="250" y2="20" stroke="#00d4ff" stroke-width="0.6" stroke-dasharray="5 5">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="3s" repeatCount="indefinite"/>
    </line>
    <line x1="250" y1="20" x2="500" y2="15" stroke="#7c3aed" stroke-width="0.6" stroke-dasharray="5 5">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="3.5s" repeatCount="indefinite"/>
    </line>
    <line x1="500" y1="15" x2="700" y2="30" stroke="#00d4ff" stroke-width="0.6" stroke-dasharray="5 5">
      <animate attributeName="stroke-dashoffset" values="0;-20" dur="2.8s" repeatCount="indefinite"/>
    </line>
  </g>

  <!-- Footer text -->
  <text x="450" y="58" font-family="'Courier New', monospace" font-size="11" fill="#00d4ff" text-anchor="middle" letter-spacing="3">
    RETRIEVAL / AGENTS / EVALUATION / RELIABILITY
  </text>
  <text x="450" y="80" font-family="'Courier New', monospace" font-size="9" fill="#475569" text-anchor="middle" letter-spacing="2">
    VIT BHOPAL · B.TECH CSE (AI/ML) · 2024–2028
  </text>

  <!-- Thin separator line -->
  <line x1="200" y1="90" x2="700" y2="90" stroke="#1e2938" stroke-width="1"/>

  <!-- Social badges row (text links) -->
  <text x="450" y="115" font-family="'Courier New', monospace" font-size="9" fill="#94a3b8" text-anchor="middle">
    linkedin.com/in/soham-mehra-b5360a375  ·  medium.com/@sohammehra04
  </text>

  <!-- Version label -->
  <text x="880" y="152" font-family="'Courier New', monospace" font-size="8" fill="#334155" text-anchor="end">
    PROFILE BUILD: 2026.12
  </text>

  <!-- Bottom accent line -->
  <line x1="0" y1="155" x2="900" y2="155" stroke="#00d4ff" stroke-width="0.5" opacity="0.3"/>
</svg>

<br/>

<!-- Social Badges -->
<div align="center">

<a href="https://www.linkedin.com/in/soham-mehra-b5360a375/">
  <img src="https://img.shields.io/badge/LinkedIn-soham--mehra-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
&nbsp;
<a href="https://medium.com/@sohammehra04">
  <img src="https://img.shields.io/badge/Medium-sohammehra04-black?style=for-the-badge&logo=medium&logoColor=white"/>
</a>
&nbsp;
<a href="https://www.udemy.com/certificate/UC-c31d3e33-d0e5-4b66-af99-061ef8241433/">
  <img src="https://img.shields.io/badge/Udemy-Certificate-a435f0?style=for-the-badge&logo=udemy&logoColor=white"/>
</a>

</div>

<br/>

</div>
