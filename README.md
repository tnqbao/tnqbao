<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 220" width="840" height="220">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#090d16"/>
      <stop offset="100%" stop-color="#0f172a"/>
    </linearGradient>

    <radialGradient id="subtleGlow" cx="78%" cy="50%" r="45%">
      <stop offset="0%" stop-color="#1d4ed8" stop-opacity="0.16"/>
      <stop offset="100%" stop-color="#0f172a" stop-opacity="0"/>
    </radialGradient>

    <linearGradient id="topBar" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#326CE5"/>
      <stop offset="50%" stop-color="#00ADD8"/>
      <stop offset="100%" stop-color="#FF9900"/>
    </linearGradient>

    <clipPath id="clip">
      <rect width="840" height="220" rx="12"/>
    </clipPath>
  </defs>

  <style>
    .pill-1 { animation: floatSlow 5s ease-in-out infinite; }
    .pill-2 { animation: floatSlow 5s ease-in-out 0.8s infinite; }
    .pill-3 { animation: floatSlow 5s ease-in-out 1.6s infinite; }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }
  </style>

  <g clip-path="url(#clip)">
    <!-- Clean Dark Background -->
    <rect width="840" height="220" fill="url(#bg)"/>
    <rect width="840" height="220" fill="url(#subtleGlow)"/>
    <rect x="0" y="0" width="840" height="2" fill="url(#topBar)" opacity="0.85"/>

    <!-- LEFT: Crisp Minimalist Typography -->
    <g transform="translate(56, 0)">
      <text x="0" y="96" font-family="Segoe UI, -apple-system, BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif" font-size="34" font-weight="700" fill="#f8fafc" letter-spacing="-0.5">
        Tran Nguyen Quoc Bao
      </text>
      <text x="2" y="128" font-family="Consolas, 'Courier New', monospace" font-size="12.5" font-weight="600" fill="#60a5fa" letter-spacing="2.5">
        CLOUD-NATIVE &amp; BACKEND ENGINEER
      </text>
      <text x="2" y="156" font-family="Segoe UI, -apple-system, BlinkMacSystemFont, Roboto, sans-serif" font-size="13" fill="#64748b">
        @tnqbao  •  Scalable Systems &amp; Infrastructure
      </text>
    </g>

    <!-- RIGHT: 3 Clean Minimalist Tech Cards -->
    <!-- 1. Kubernetes -->
    <g transform="translate(545, 48)">
      <g class="pill-1">
        <rect width="235" height="36" rx="8" fill="#1e293b" fill-opacity="0.55" stroke="#334155" stroke-width="1"/>
        <!-- Minimalist K8s Wheel -->
        <g transform="translate(22, 18)" stroke="#326CE5" stroke-width="1.8" fill="none">
          <circle cx="0" cy="0" r="7.5"/>
          <circle cx="0" cy="0" r="2" fill="#326CE5"/>
          <line x1="0" y1="-2" x2="0" y2="-10"/>
          <line x1="1.9" y1="-0.6" x2="9.5" y2="-3.1"/>
          <line x1="1.2" y1="1.6" x2="5.9" y2="8.1"/>
          <line x1="-1.2" y1="1.6" x2="-5.9" y2="8.1"/>
          <line x1="-1.9" y1="-0.6" x2="-9.5" y2="-3.1"/>
        </g>
        <text x="44" y="22.5" font-family="Consolas, monospace" font-size="12.5" font-weight="600" fill="#e2e8f0" letter-spacing="1">KUBERNETES</text>
      </g>
    </g>

    <!-- 2. Golang -->
    <g transform="translate(545, 92)">
      <g class="pill-2">
        <rect width="235" height="36" rx="8" fill="#1e293b" fill-opacity="0.55" stroke="#334155" stroke-width="1"/>
        <text x="22" y="23" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="13" font-weight="900" font-style="italic" fill="#00ADD8">Go</text>
        <text x="44" y="22.5" font-family="Consolas, monospace" font-size="12.5" font-weight="600" fill="#e2e8f0" letter-spacing="1">GOLANG</text>
      </g>
    </g>

    <!-- 3. AWS -->
    <g transform="translate(545, 136)">
      <g class="pill-3">
        <rect width="235" height="36" rx="8" fill="#1e293b" fill-opacity="0.55" stroke="#334155" stroke-width="1"/>
        <!-- Minimalist AWS Smile -->
        <text x="22" y="19" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="10.5" font-weight="800" fill="#f8fafc">aws</text>
        <path d="M 11 23 Q 22 28 33 23" fill="none" stroke="#FF9900" stroke-width="1.8" stroke-linecap="round"/>
        <text x="44" y="22.5" font-family="Consolas, monospace" font-size="12.5" font-weight="600" fill="#e2e8f0" letter-spacing="1">AWS</text>
      </g>
    </g>

    <!-- Clean 1px Border -->
    <rect x="0.5" y="0.5" width="839" height="219" rx="12" fill="none" stroke="#1e293b" stroke-width="1"/>
  </g>
</svg>

<h1 align="center"> Hi 👋, I'm Tran Nguyen Quoc Bao</h1>
<p align="left"> <img src="https://komarev.com/ghpvc/?username=tnqbao&label=Profile%20views&color=0e75b6&style=flat" alt="tnqbao" /> </p>  
  
<a href="https://github.com/tnqbao"> 
    <img width=840 align="center" src="https://streak-stats.demolab.com?user=tnqbao" />
</a>  


<p></p>
