<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 3200 720" width="3200" height="720" font-family="Inter, -apple-system, sans-serif">

  <!-- Background -->
  <rect width="3200" height="720" fill="#1a1a2e"/>

  <!-- Labels -->
  <text x="20" y="706" font-size="11" fill="#888780">Sprint 1: HU01, HU02</text>
  <circle cx="130" cy="702" r="5" fill="#185FA5"/>
  <text x="145" y="706" font-size="11" fill="#888780">Sprint 2: HU03, HU04, HU05</text>
  <circle cx="295" cy="702" r="5" fill="#0F6E56"/>
  <text x="310" y="706" font-size="11" fill="#888780">Sprint 3: HU06, HU07, HU08</text>

  <!-- ══════════════════════════════════════════ -->
  <!-- PHONE FRAME helper macro: x offset = 0    -->
  <!-- Each phone: 320w, placed at x*340         -->
  <!-- ══════════════════════════════════════════ -->

  <!-- ── HU01: Catálogo de álbumes (x=20) ───── -->
  <g transform="translate(20,20)">
    <!-- Phone shell -->
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <!-- Status bar -->
    <rect width="320" height="28" rx="28" fill="#1A1A2E"/>
    <rect x="0" y="14" width="320" height="14" fill="#1A1A2E"/>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <!-- Top bar -->
    <rect y="28" width="320" height="48" fill="#1A1A2E"/>
    <text x="16" y="59" font-size="16" font-weight="600" fill="white">🎵 Vinilos</text>
    <!-- Content -->
    <text x="16" y="102" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">CATÁLOGO DE ÁLBUMES</text>
    <!-- Card 1 -->
    <rect x="12" y="110" width="296" height="82" rx="10" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <rect x="12" y="110" width="82" height="82" rx="10" fill="#2d2d44"/>
    <text x="53" y="157" font-size="22" text-anchor="middle" fill="white">🎸</text>
    <text x="104" y="130" font-size="12" font-weight="600" fill="#1A1A1A">Buscando América</text>
    <text x="104" y="146" font-size="10" fill="#888780">Rubén Blades · 1984</text>
    <rect x="104" y="155" width="36" height="16" rx="8" fill="#E6F1FB"/>
    <text x="122" y="167" font-size="9" fill="#0C447C" text-anchor="middle">Salsa</text>
    <!-- Card 2 -->
    <rect x="12" y="200" width="296" height="82" rx="10" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <rect x="12" y="200" width="82" height="82" rx="10" fill="#2d2d44"/>
    <text x="53" y="247" font-size="22" text-anchor="middle" fill="white">🎺</text>
    <text x="104" y="220" font-size="12" font-weight="600" fill="#1A1A1A">The Wall</text>
    <text x="104" y="236" font-size="10" fill="#888780">Pink Floyd · 1979</text>
    <rect x="104" y="245" width="32" height="16" rx="8" fill="#E6F1FB"/>
    <text x="120" y="257" font-size="9" fill="#0C447C" text-anchor="middle">Rock</text>
    <!-- Card 3 -->
    <rect x="12" y="290" width="296" height="82" rx="10" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <rect x="12" y="290" width="82" height="82" rx="10" fill="#2d2d44"/>
    <text x="53" y="337" font-size="22" text-anchor="middle" fill="white">🎹</text>
    <text x="104" y="310" font-size="12" font-weight="600" fill="#1A1A1A">Kind of Blue</text>
    <text x="104" y="326" font-size="10" fill="#888780">Miles Davis · 1959</text>
    <rect x="104" y="335" width="30" height="16" rx="8" fill="#E6F1FB"/>
    <text x="119" y="347" font-size="9" fill="#0C447C" text-anchor="middle">Jazz</text>
    <!-- FAB -->
    <circle cx="284" cy="600" r="24" fill="#185FA5"/>
    <text x="284" y="607" font-size="22" text-anchor="middle" fill="white">+</text>
    <!-- Bottom nav -->
    <rect y="616" width="320" height="44" fill="white" stroke="#E0E0E0" stroke-width="1"/>
    <text x="53" y="644" font-size="10" text-anchor="middle" fill="#185FA5">💿 Álbumes</text>
    <text x="160" y="644" font-size="10" text-anchor="middle" fill="#888780">🎤 Artistas</text>
    <text x="267" y="644" font-size="10" text-anchor="middle" fill="#888780">👤 Coleccionistas</text>
    <!-- Label -->
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU01 — Catálogo de álbumes</text>
  </g>

  <!-- ── HU02: Detalle álbum (x=360) ─────────── -->
  <g transform="translate(360,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <!-- Header image -->
    <rect width="320" height="180" rx="28" fill="#2d2d44"/>
    <rect y="152" width="320" height="28" fill="#2d2d44"/>
    <text x="160" y="100" font-size="40" text-anchor="middle" fill="white">🎸</text>
    <!-- Back arrow -->
    <text x="16" y="56" font-size="11" fill="#7BA7D4">← Álbumes</text>
    <!-- Status dots -->
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <!-- Content -->
    <text x="16" y="204" font-size="15" font-weight="700" fill="#1A1A1A">Buscando América</text>
    <text x="16" y="220" font-size="10" fill="#888780">Sony Music · 1984</text>
    <rect x="16" y="228" width="36" height="16" rx="8" fill="#E6F1FB"/>
    <text x="34" y="240" font-size="9" fill="#0C447C" text-anchor="middle">Salsa</text>
    <!-- Description -->
    <text x="16" y="264" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">DESCRIPCIÓN</text>
    <text x="16" y="280" font-size="10" fill="#555">Álbum conceptual que narra historias</text>
    <text x="16" y="294" font-size="10" fill="#555">de Latinoamérica con salsa y conciencia.</text>
    <!-- Tracks -->
    <text x="16" y="318" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">TRACKS</text>
    <line x1="16" y1="328" x2="304" y2="328" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="344" font-size="11" fill="#444">1</text>
    <text x="32" y="344" font-size="11" fill="#1A1A1A">Buscando América</text>
    <text x="288" y="344" font-size="11" fill="#888780" text-anchor="end">4:32</text>
    <line x1="16" y1="354" x2="304" y2="354" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="370" font-size="11" fill="#444">2</text>
    <text x="32" y="370" font-size="11" fill="#1A1A1A">Decisiones</text>
    <text x="288" y="370" font-size="11" fill="#888780" text-anchor="end">3:58</text>
    <line x1="16" y1="380" x2="304" y2="380" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="396" font-size="11" fill="#444">3</text>
    <text x="32" y="396" font-size="11" fill="#1A1A1A">Desapariciones</text>
    <text x="288" y="396" font-size="11" fill="#888780" text-anchor="end">5:10</text>
    <!-- Artists -->
    <text x="16" y="424" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">ARTISTAS</text>
    <circle cx="36" cy="448" r="18" fill="#E1F5EE"/>
    <text x="36" y="453" font-size="14" text-anchor="middle" fill="#0F6E56">🎤</text>
    <text x="60" y="446" font-size="11" font-weight="600" fill="#1A1A1A">Rubén Blades</text>
    <text x="60" y="460" font-size="10" fill="#888780">Cantante principal</text>
    <!-- Add track button -->
    <rect x="16" y="590" width="288" height="40" rx="8" fill="white" stroke="#185FA5" stroke-width="1.5"/>
    <text x="160" y="615" font-size="12" fill="#185FA5" text-anchor="middle">+ Agregar track</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU02 — Detalle de álbum</text>
  </g>

  <!-- ── HU03: Listado artistas (x=700) ──────── -->
  <g transform="translate(700,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="28" rx="28" fill="#1A1A2E"/>
    <rect y="14" width="320" height="14" fill="#1A1A2E"/>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <rect y="28" width="320" height="48" fill="#1A1A2E"/>
    <text x="16" y="59" font-size="16" font-weight="600" fill="white">🎵 Vinilos</text>
    <text x="16" y="102" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">ARTISTAS</text>
    <!-- Row 1 -->
    <circle cx="40" cy="136" r="22" fill="#E1F5EE"/>
    <text x="40" y="142" font-size="18" text-anchor="middle">🎤</text>
    <text x="72" y="130" font-size="12" font-weight="600" fill="#1A1A1A">Rubén Blades</text>
    <text x="72" y="146" font-size="10" fill="#888780">Salsa · Panamá</text>
    <text x="300" y="138" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <line x1="16" y1="166" x2="304" y2="166" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Row 2 -->
    <circle cx="40" cy="196" r="22" fill="#E1F5EE"/>
    <text x="40" y="202" font-size="18" text-anchor="middle">🎸</text>
    <text x="72" y="190" font-size="12" font-weight="600" fill="#1A1A1A">Carlos Vives</text>
    <text x="72" y="206" font-size="10" fill="#888780">Vallenato · Colombia</text>
    <text x="300" y="198" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <line x1="16" y1="226" x2="304" y2="226" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Row 3 -->
    <circle cx="40" cy="256" r="22" fill="#E1F5EE"/>
    <text x="40" y="262" font-size="18" text-anchor="middle">🎺</text>
    <text x="72" y="250" font-size="12" font-weight="600" fill="#1A1A1A">Celia Cruz</text>
    <text x="72" y="266" font-size="10" fill="#888780">Salsa · Cuba</text>
    <text x="300" y="258" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <line x1="16" y1="286" x2="304" y2="286" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Row 4 -->
    <circle cx="40" cy="316" r="22" fill="#E1F5EE"/>
    <text x="40" y="322" font-size="18" text-anchor="middle">🥁</text>
    <text x="72" y="310" font-size="12" font-weight="600" fill="#1A1A1A">Shakira</text>
    <text x="72" y="326" font-size="10" fill="#888780">Pop · Colombia</text>
    <text x="300" y="318" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <!-- Bottom nav -->
    <rect y="616" width="320" height="44" fill="white" stroke="#E0E0E0" stroke-width="1"/>
    <text x="53" y="644" font-size="10" text-anchor="middle" fill="#888780">💿 Álbumes</text>
    <text x="160" y="644" font-size="10" text-anchor="middle" fill="#185FA5">🎤 Artistas</text>
    <text x="267" y="644" font-size="10" text-anchor="middle" fill="#888780">👤 Coleccionistas</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU03 — Listado de artistas</text>
  </g>

  <!-- ── HU04: Detalle artista (x=1040) ──────── -->
  <g transform="translate(1040,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="180" rx="28" fill="#0F6E56"/>
    <rect y="152" width="320" height="28" fill="#0F6E56"/>
    <text x="160" y="100" font-size="40" text-anchor="middle" fill="white">🎤</text>
    <text x="16" y="56" font-size="11" fill="#9FE1CB">← Artistas</text>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <text x="16" y="204" font-size="15" font-weight="700" fill="#1A1A1A">Rubén Blades</text>
    <text x="16" y="220" font-size="10" fill="#888780">Panamá · Salsa · Activista</text>
    <text x="16" y="248" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">BIOGRAFÍA</text>
    <text x="16" y="264" font-size="10" fill="#555">Cantante, compositor y actor panameño.</text>
    <text x="16" y="278" font-size="10" fill="#555">Pionero de la salsa con conciencia social.</text>
    <text x="16" y="292" font-size="10" fill="#555">Ha ganado múltiples Grammy Latinos.</text>
    <text x="16" y="320" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">ÁLBUMES</text>
    <rect x="12" y="330" width="296" height="56" rx="8" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <text x="24" y="354" font-size="12" font-weight="600" fill="#1A1A1A">Buscando América</text>
    <text x="24" y="370" font-size="10" fill="#888780">1984 · Salsa</text>
    <rect x="12" y="394" width="296" height="56" rx="8" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <text x="24" y="418" font-size="12" font-weight="600" fill="#1A1A1A">Agua de Luna</text>
    <text x="24" y="434" font-size="10" fill="#888780">1987 · Salsa</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU04 — Detalle de artista</text>
  </g>

  <!-- ── HU05: Coleccionistas (x=1380) ───────── -->
  <g transform="translate(1380,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="28" rx="28" fill="#1A1A2E"/>
    <rect y="14" width="320" height="14" fill="#1A1A2E"/>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <rect y="28" width="320" height="48" fill="#1A1A2E"/>
    <text x="16" y="59" font-size="16" font-weight="600" fill="white">🎵 Vinilos</text>
    <text x="16" y="102" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">COLECCIONISTAS</text>
    <!-- Row 1 -->
    <circle cx="40" cy="136" r="22" fill="#FAEEDA"/>
    <text x="40" y="142" font-size="14" font-weight="700" text-anchor="middle" fill="#633806">MM</text>
    <text x="72" y="130" font-size="12" font-weight="600" fill="#1A1A1A">Manolo Morales</text>
    <text x="72" y="146" font-size="10" fill="#888780">12 álbumes · Bogotá</text>
    <text x="300" y="138" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <line x1="16" y1="166" x2="304" y2="166" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Row 2 -->
    <circle cx="40" cy="196" r="22" fill="#FAEEDA"/>
    <text x="40" y="202" font-size="14" font-weight="700" text-anchor="middle" fill="#633806">JM</text>
    <text x="72" y="190" font-size="12" font-weight="600" fill="#1A1A1A">Jaime Monsalve</text>
    <text x="72" y="206" font-size="10" fill="#888780">8 álbumes · Medellín</text>
    <text x="300" y="198" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <line x1="16" y1="226" x2="304" y2="226" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Row 3 -->
    <circle cx="40" cy="256" r="22" fill="#FAEEDA"/>
    <text x="40" y="262" font-size="14" font-weight="700" text-anchor="middle" fill="#633806">CL</text>
    <text x="72" y="250" font-size="12" font-weight="600" fill="#1A1A1A">Catalina López</text>
    <text x="72" y="266" font-size="10" fill="#888780">21 álbumes · Cali</text>
    <text x="300" y="258" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <!-- Bottom nav -->
    <rect y="616" width="320" height="44" fill="white" stroke="#E0E0E0" stroke-width="1"/>
    <text x="53" y="644" font-size="10" text-anchor="middle" fill="#888780">💿 Álbumes</text>
    <text x="160" y="644" font-size="10" text-anchor="middle" fill="#888780">🎤 Artistas</text>
    <text x="267" y="644" font-size="10" text-anchor="middle" fill="#185FA5">👤 Coleccionistas</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU05 — Listado coleccionistas</text>
  </g>

  <!-- ── HU06: Detalle coleccionista (x=1720) ── -->
  <g transform="translate(1720,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="180" rx="28" fill="#FAEEDA"/>
    <rect y="152" width="320" height="28" fill="#FAEEDA"/>
    <circle cx="160" cy="100" r="40" fill="#F5C4B3"/>
    <text x="160" y="108" font-size="24" font-weight="700" text-anchor="middle" fill="#633806">MM</text>
    <text x="16" y="56" font-size="11" fill="#854F0B">← Coleccionistas</text>
    <circle cx="288" cy="18" r="3" fill="#854F0B" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="#854F0B" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="#854F0B" opacity=".6"/>
    <text x="160" y="204" font-size="15" font-weight="700" fill="#1A1A1A" text-anchor="middle">Manolo Morales</text>
    <text x="160" y="220" font-size="10" fill="#888780" text-anchor="middle">manolo@email.com</text>
    <line x1="16" y1="234" x2="304" y2="234" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="252" font-size="10" fill="#888780">Teléfono</text>
    <text x="304" y="252" font-size="10" font-weight="600" fill="#1A1A1A" text-anchor="end">+57 310 000 0000</text>
    <line x1="16" y1="262" x2="304" y2="262" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="280" font-size="10" fill="#888780">Álbumes</text>
    <text x="304" y="280" font-size="10" font-weight="600" fill="#1A1A1A" text-anchor="end">12 coleccionados</text>
    <text x="16" y="308" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">ÁLBUMES FAVORITOS</text>
    <rect x="12" y="318" width="296" height="46" rx="8" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <text x="24" y="338" font-size="11" font-weight="600" fill="#1A1A1A">Buscando América</text>
    <text x="24" y="354" font-size="10" fill="#888780">Rubén Blades · Salsa</text>
    <rect x="12" y="370" width="296" height="46" rx="8" fill="#F8F8F8" stroke="#E0E0E0" stroke-width="1"/>
    <text x="24" y="390" font-size="11" font-weight="600" fill="#1A1A1A">The Wall</text>
    <text x="24" y="406" font-size="10" fill="#888780">Pink Floyd · Rock</text>
    <text x="16" y="432" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">ARTISTAS FAVORITOS</text>
    <circle cx="36" cy="460" r="18" fill="#E1F5EE"/>
    <text x="36" y="466" font-size="14" text-anchor="middle">🎤</text>
    <text x="62" y="458" font-size="11" font-weight="600" fill="#1A1A1A">Rubén Blades</text>
    <text x="300" y="460" font-size="16" fill="#C0C0C0" text-anchor="end">›</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU06 — Detalle coleccionista</text>
  </g>

  <!-- ── HU07: Crear álbum (x=2060) ───────────── -->
  <g transform="translate(2060,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="28" rx="28" fill="#1A1A2E"/>
    <rect y="14" width="320" height="14" fill="#1A1A2E"/>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <rect y="28" width="320" height="48" fill="#1A1A2E"/>
    <text x="16" y="56" font-size="11" fill="#7BA7D4">← Álbumes</text>
    <text x="160" y="59" font-size="14" font-weight="600" fill="white" text-anchor="middle">Crear álbum</text>
    <!-- Form fields -->
    <text x="16" y="102" font-size="10" fill="#555">Nombre del álbum *</text>
    <rect x="16" y="108" width="288" height="38" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="132" font-size="11" fill="#BBBBBB">Ej: Buscando América</text>
    <text x="16" y="162" font-size="10" fill="#555">Portada (URL) *</text>
    <rect x="16" y="168" width="288" height="38" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="192" font-size="11" fill="#BBBBBB">https://...</text>
    <text x="16" y="222" font-size="10" fill="#555">Fecha de lanzamiento *</text>
    <rect x="16" y="228" width="288" height="38" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="252" font-size="11" fill="#BBBBBB">AAAA-MM-DD</text>
    <text x="16" y="282" font-size="10" fill="#555">Sello discográfico *</text>
    <rect x="16" y="288" width="288" height="38" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="312" font-size="11" fill="#BBBBBB">Ej: Sony Music</text>
    <text x="16" y="342" font-size="10" fill="#555">Género *</text>
    <rect x="16" y="348" width="288" height="38" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="372" font-size="11" fill="#BBBBBB">Seleccionar género...</text>
    <text x="296" y="372" font-size="12" fill="#888780" text-anchor="end">▾</text>
    <text x="16" y="402" font-size="10" fill="#555">Descripción</text>
    <rect x="16" y="408" width="288" height="72" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="430" font-size="11" fill="#BBBBBB">Descripción del álbum...</text>
    <!-- Buttons -->
    <rect x="16" y="496" width="288" height="42" rx="8" fill="#185FA5"/>
    <text x="160" y="522" font-size="13" font-weight="600" fill="white" text-anchor="middle">Guardar álbum</text>
    <rect x="16" y="546" width="288" height="40" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1"/>
    <text x="160" y="571" font-size="12" fill="#888780" text-anchor="middle">Cancelar</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU07 — Crear álbum</text>
  </g>

  <!-- ── HU08: Agregar tracks (x=2400) ────────── -->
  <g transform="translate(2400,20)">
    <rect width="320" height="660" rx="28" fill="#ffffff" stroke="#2C2C2A" stroke-width="2"/>
    <rect x="120" y="8" width="80" height="10" rx="5" fill="#2C2C2A"/>
    <rect width="320" height="28" rx="28" fill="#1A1A2E"/>
    <rect y="14" width="320" height="14" fill="#1A1A2E"/>
    <circle cx="288" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="298" cy="18" r="3" fill="white" opacity=".6"/>
    <circle cx="308" cy="18" r="3" fill="white" opacity=".6"/>
    <rect y="28" width="320" height="48" fill="#1A1A2E"/>
    <text x="16" y="56" font-size="11" fill="#7BA7D4">← Álbum</text>
    <text x="160" y="59" font-size="14" font-weight="600" fill="white" text-anchor="middle">Agregar track</text>
    <!-- Tracks actuales -->
    <text x="16" y="102" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">TRACKS ACTUALES</text>
    <line x1="16" y1="112" x2="304" y2="112" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="130" font-size="11" fill="#888780">1</text>
    <text x="32" y="130" font-size="11" fill="#1A1A1A">Buscando América</text>
    <text x="300" y="130" font-size="11" fill="#888780" text-anchor="end">4:32</text>
    <line x1="16" y1="142" x2="304" y2="142" stroke="#F0F0F0" stroke-width="1"/>
    <text x="16" y="160" font-size="11" fill="#888780">2</text>
    <text x="32" y="160" font-size="11" fill="#1A1A1A">Decisiones</text>
    <text x="300" y="160" font-size="11" fill="#888780" text-anchor="end">3:58</text>
    <line x1="16" y1="172" x2="304" y2="172" stroke="#F0F0F0" stroke-width="1"/>
    <!-- Nuevo track -->
    <text x="16" y="200" font-size="10" font-weight="600" fill="#888780" letter-spacing="1">NUEVO TRACK</text>
    <text x="16" y="226" font-size="10" fill="#555">Nombre del track *</text>
    <rect x="16" y="232" width="288" height="42" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="258" font-size="11" fill="#BBBBBB">Ej: Desapariciones</text>
    <text x="16" y="292" font-size="10" fill="#555">Duración (mm:ss) *</text>
    <rect x="16" y="298" width="288" height="42" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="324" font-size="11" fill="#BBBBBB">Ej: 5:10</text>
    <text x="16" y="358" font-size="10" fill="#555">URL de video (opcional)</text>
    <rect x="16" y="364" width="288" height="42" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1.5"/>
    <text x="28" y="390" font-size="11" fill="#BBBBBB">https://youtube.com/...</text>
    <!-- Buttons -->
    <rect x="16" y="424" width="288" height="42" rx="8" fill="#185FA5"/>
    <text x="160" y="450" font-size="13" font-weight="600" fill="white" text-anchor="middle">Agregar track</text>
    <rect x="16" y="474" width="288" height="40" rx="8" fill="white" stroke="#E0E0E0" stroke-width="1"/>
    <text x="160" y="499" font-size="12" fill="#888780" text-anchor="middle">Cancelar</text>
    <text x="160" y="676" font-size="11" font-weight="600" fill="#888780" text-anchor="middle">HU08 — Agregar track</text>
  </g>

</svg>
Diponible en: https://www.figma.com/design/YHWZ7k9sN13yBCpuC5NDFY/VinylApp?node-id=1-214&t=9G9wUaGE3posXqFn-1