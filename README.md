<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Orquídeas Agua Purificada | Entrega Rápida y Facturación</title>
  <meta name="description" content="Agua purificada con entrega rápida y facturación para negocios en Tuxtla Gutiérrez y atención extendida en Fraccionamiento Orquídeas, Circuito Bennetti #159." />
  
  <!-- Fuente Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            orquideas: {
              navy: '#151540',
              magenta: '#F32F7F',
              sage: '#71B278',
              aqua: '#53ADB5',
              blue: '#1286DD',
              logoBlue: '#176AA8',
              logoGreen: '#7EB01E',
              whatsapp: '#25D366',
              whatsappDark: '#1EBE5D'
            }
          },
          boxShadow: {
            'soft': '0 10px 30px -5px rgba(21, 21, 64, 0.08)',
            'glow-green': '0 10px 25px -4px rgba(37, 211, 102, 0.45)',
          }
        }
      }
    }
  </script>
</head>
<body class="bg-white text-orquideas-navy antialiased selection:bg-orquideas-aqua/20 selection:text-orquideas-navy">

  <!-- ===================================================================== -->
  <!-- HEADER / BARRA SUPERIOR                                               -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-40 bg-white/50 backdrop-blur-md border-b border-slate-100">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-18 py-3 flex items-center justify-between gap-3">
      
      <!-- Espacio para el Logo (Carga 'logo.png' y si aún no existe muestra el SVG vectorial idéntico a tu marca) -->
      <a href="#" class="flex items-center gap-3 group focus:outline-none">
        <img 
          src="logo.png" 
          alt="Orquídeas Agua Purificada" 
          class="h-12 w-auto object-contain rounded-lg"
          onerror="this.style.display='none'; document.getElementById('logo-fallback').classList.remove('hidden');"
        />
        <!-- Fallback SVG con los colores exactos del logotipo (#176AA8 y #7EB01E) -->
        <div id="logo-fallback" class="hidden flex items-center gap-2.5">
          <div class="w-11 h-11 rounded-2xl bg-slate-50 border border-slate-100 flex items-center justify-center p-1.5 shadow-sm">
            <svg viewBox="0 0 64 64" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <!-- Gota externa verde logo -->
              <path d="M32 5C32 5 12 27.5 12 41.5C12 52.5 21 60 32 60C43 60 52 52.5 52 41.5C52 27.5 32 5 32 5Z" fill="#7EB01E"/>
              <!-- Ola blanca divisoria -->
              <path d="M16 33C23 27 31 32 37 39C42 44.5 47 45.5 51.2 43.5C49.8 53 41.8 60 32 60C21 60 12 52.5 12 41.5C12 38.4 13.5 35.4 16 33Z" fill="#FFFFFF"/>
              <!-- Núcleo de agua azul logo -->
              <path d="M14.5 36.5C21 31.5 28.5 35.5 34.5 42C39.5 47.5 44.5 48.5 49 46.8C47 54 40.2 58.5 32 58.5C22.2 58.5 14.2 51.2 14.2 41.5C14.2 39.7 14.3 38 14.5 36.5Z" fill="#176AA8"/>
            </svg>
          </div>
          <div class="leading-tight">
            <span class="block text-base sm:text-lg font-extrabold tracking-tight text-orquideas-logoBlue">ORQUÍDEAS</span>
            <span class="block text-[11px] font-bold tracking-widest text-orquideas-logoGreen uppercase">Agua Purificada</span>
          </div>
        </div>
      </a>

      <!-- Botón Compacto de Pedido Rápido 
      <a 
        href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20me%20gustar%C3%ADa%20hacer%20un%20pedido%20de%20agua%20purificada."
        target="_blank"
        rel="noopener noreferrer"
        class="inline-flex items-center gap-2 bg-orquideas-whatsapp hover:bg-orquideas-whatsappDark active:scale-95 text-white font-semibold text-sm px-4 py-2.5 rounded-full shadow-sm transition-all"
      >
        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M20.52 3.48A11.86 11.86 0 0012.07 0C5.49 0 .16 5.33.16 11.9c0 2.1.55 4.14 1.59 5.95L0 24l6.33-1.66a11.86 11.86 0 005.74 1.46h.01c6.58 0 11.91-5.33 11.91-11.9 0-3.18-1.24-6.17-3.47-8.42zM12.08 21.8h-.01a9.87 9.87 0 01-5.03-1.38l-.36-.21-3.76.98 1-3.66-.24-.38a9.85 9.85 0 01-1.51-5.25c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 012.89 7c0 5.45-4.44 9.89-9.88 9.89zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.16-.17.2-.35.22-.64.07-.3-.15-1.26-.46-2.39-1.47-.88-.79-1.48-1.76-1.65-2.06-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.21 3.07.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
        </svg>
        <span>Pedir ahora</span>
      </a> -->
    </div>
  </header>

  <main>
    <!-- ===================================================================== -->
    <!-- ===================================================================== -->
    <!-- HERO SECTION (PANTALLA COMPLETA MÓVIL / QR)                           -->
    <!-- ===================================================================== -->
    <section class="relative min-h-[calc(100dvh-68px)] sm:min-h-[calc(100dvh-76px)] flex flex-col justify-between overflow-hidden bg-gradient-to-b from-orquideas-aqua/10 via-white to-white pt-6 pb-5 sm:pt-10 sm:pb-8">
      <!-- Detalles decorativos sutiles -->
      <div class="absolute -top-24 -right-24 w-72 h-72 rounded-full bg-orquideas-blue/10 blur-3xl pointer-events-none"></div>
      <div class="absolute top-1/3 -left-24 w-64 h-64 rounded-full bg-orquideas-logoGreen/10 blur-3xl pointer-events-none"></div>

      <!-- Espaciador superior flexible para centrado óptico -->
      <div class="hidden sm:block"></div>

      <!-- Contenido Principal Centrado -->
      <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center relative z-10 my-auto">
        <!-- Badge Superior -->
       <!-- <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-orquideas-aqua/30 shadow-sm mb-5 sm:mb-6">
          <span class="w-2 h-2 rounded-full bg-orquideas-logoGreen animate-pulse"></span>
          <span class="text-xs sm:text-sm font-semibold text-orquideas-logoBlue">Pureza certificada en Tuxtla Gutiérrez</span>
        </div> -->
<br>
        <!-- Título Principal -->
        <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold text-orquideas-navy tracking-tight leading-[1.12] mb-4 sm:mb-5">
          Agua purificada con entrega puntual para tu <span class="text-orquideas-blue">negocio</span> y tu <span class="text-orquideas-logoGreen">hogar</span>.
        </h1>

        <!-- Eslogan -->
        <p class="text-base sm:text-xl font-medium text-slate-600 max-w-2xl mx-auto mb-7 sm:mb-9">
          "Calidad que respalda tu hogar y tu negocio.”
        </p>
<br>
        <!-- Botón Principal Verde WhatsApp -->
        <div class="flex flex-col items-center justify-center gap-4">
          <a 
            href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20me%20gustar%C3%ADa%20hacer%20un%20pedido%20de%20agua%20purificada"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-3 bg-orquideas-whatsapp hover:bg-orquideas-whatsappDark active:scale-[0.98] text-white font-bold text-base sm:text-lg px-8 py-4 rounded-2xl shadow-glow-green transition-all"
          >
            <svg class="w-6 h-6 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true">
              <path d="M20.52 3.48A11.86 11.86 0 0012.07 0C5.49 0 .16 5.33.16 11.9c0 2.1.55 4.14 1.59 5.95L0 24l6.33-1.66a11.86 11.86 0 005.74 1.46h.01c6.58 0 11.91-5.33 11.91-11.9 0-3.18-1.24-6.17-3.47-8.42zM12.08 21.8h-.01a9.87 9.87 0 01-5.03-1.38l-.36-.21-3.76.98 1-3.66-.24-.38a9.85 9.85 0 01-1.51-5.25c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 012.89 7c0 5.45-4.44 9.89-9.88 9.89zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.16-.17.2-.35.22-.64.07-.3-.15-1.26-.46-2.39-1.47-.88-.79-1.48-1.76-1.65-2.06-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.21 3.07.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
            </svg>
            <span>Pedir por WhatsApp ahora</span>
          </a>
          <!-- Selector Rápido de Mensajes Prellenados (Hogar vs. Negocio) -->
          <div class="w-full max-w-xl pt-2">
            <p class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2.5">O elige tu tipo de pedido directo:</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">

              <!-- Opción 1: Hogar Fracc. Orquídeas -->
              <a 
                href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20quiero%20pedir%20garrafones%20para%20mi%20Hogar%20en%20Fracc.%20Orqu%C3%ADdeas."
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-50/90 hover:bg-orquideas-sage/10 border border-slate-200/80 hover:border-orquideas-logoGreen transition-all text-left group"
              >
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-orquideas-logoGreen/15 text-orquideas-logoGreen flex items-center justify-center shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
                    </svg>
                  </div>
                  <div>
                    <span class="block text-sm font-bold text-orquideas-navy">Pedir para mi Hogar</span>
                    <span class="block text-xs text-slate-500">Vecinos Fracc. Orquídeas</span>
                  </div>
                </div>
                <svg class="w-4 h-4 text-slate-400 group-hover:text-orquideas-logoGreen group-hover:translate-x-0.5 transition-transform" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                </svg>
              </a>

              <!-- Opción 2: Negocio / Facturación -->
              <a 
                href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20me%20interesa%20cotizar%20suministro%20para%20mi%20Negocio%20(requiero%20facturaci%C3%B3n)."
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-50/90 hover:bg-orquideas-blue/10 border border-slate-200/80 hover:border-orquideas-blue transition-all text-left group"
              >
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-orquideas-blue/15 text-orquideas-blue flex items-center justify-center shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
                    </svg>
                  </div>
                  <div>
                    <span class="block text-sm font-bold text-orquideas-navy">Cotizar para Negocio</span>
                    <span class="block text-xs text-orquideas-magenta font-semibold">Facturación CFDI disponible</span>
                  </div>
                </div>
                <svg class="w-4 h-4 text-slate-400 group-hover:text-orquideas-blue group-hover:translate-x-0.5 transition-transform" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Indicador sutil de Scroll hacia el resto de la información -->
      <div class="relative z-10 pt-4 flex flex-col items-center justify-center text-slate-400">
        <span class="text-[11px] font-medium tracking-wide uppercase mb-1">Desliza para ver cobertura y horarios</span>
        <svg class="w-4 h-4 animate-bounce text-orquideas-blue" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
        </svg>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECCIÓN DESTACADA: NEGOCIOS (B2B) Y VECINOS FRACC. ORQUÍDEAS          -->
    <!-- ===================================================================== -->
    <section class="py-10 sm:py-14 bg-slate-50/70 border-y border-slate-100">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 space-y-6">
        
        <!-- Tarjeta Principal Destacada para Negocios en Azul Marino (#151540) -->
        <div class="bg-orquideas-navy text-white rounded-3xl p-6 sm:p-10 shadow-soft relative overflow-hidden">
          <!-- Acento visual turquesa/azul -->
          <div class="absolute -right-16 -bottom-16 w-64 h-64 rounded-full bg-orquideas-blue/20 blur-2xl pointer-events-none"></div>
          
          <div class="relative z-10">
            <div class="flex flex-wrap items-center gap-2.5 mb-4">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-orquideas-magenta text-white text-xs font-bold uppercase tracking-wide">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
                Facturación Disponible
              </span>
              <span class="inline-flex items-center px-3 py-1 rounded-full bg-white/10 text-orquideas-aqua text-xs font-semibold">
                Atención a Empresas y Comercios
              </span>
            </div>

            <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-3">
              Suministro confiable para empresas, oficinas y comercios
            </h2>
            <p class="text-slate-300 text-sm sm:text-base max-w-2xl mb-7 leading-relaxed">
              Sabemos que tu operación no puede detenerse por falta de agua. Ofrecemos atención prioritaria, tarifas preferenciales por volumen y cumplimiento administrativo total.
            </p>

            <!-- Grid de 4 beneficios clave para negocios -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-8">
              <div class="flex items-start gap-3.5 bg-white/5 border border-white/10 rounded-2xl p-4">
                <div class="w-10 h-10 rounded-xl bg-orquideas-magenta/20 text-orquideas-magenta flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="font-bold text-white text-sm sm:text-base">Facturación Electrónica (CFDI)</h3>
                  <p class="text-xs sm:text-sm text-slate-300 mt-0.5">Comprobantes fiscales puntuales para deducir el consumo de tu negocio.</p>
                </div>
              </div>

              <div class="flex items-start gap-3.5 bg-white/5 border border-white/10 rounded-2xl p-4">
                <div class="w-10 h-10 rounded-xl bg-orquideas-aqua/20 text-orquideas-aqua flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="font-bold text-white text-sm sm:text-base">Entregas Programadas y Rápidas</h3>
                  <p class="text-xs sm:text-sm text-slate-300 mt-0.5">Abastecimiento continuo y entregas de alto volumen sin retrasos.</p>
                </div>
              </div>

              <div class="flex items-start gap-3.5 bg-white/5 border border-white/10 rounded-2xl p-4">
                <div class="w-10 h-10 rounded-xl bg-orquideas-logoGreen/20 text-orquideas-logoGreen flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                  </svg>
                </div>
                <div>
                  <h3 class="font-bold text-white text-sm sm:text-base">Lavado y Desinfección Rigurosa</h3>
                  <p class="text-xs sm:text-sm text-slate-300 mt-0.5">Sanitización interna y externa de cada garrafón con sellado de garantía.</p>
                </div>
              </div>

              <div class="flex items-start gap-3.5 bg-white/5 border border-white/10 rounded-2xl p-4">
                <div class="w-10 h-10 rounded-xl bg-orquideas-blue/25 text-sky-300 flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="font-bold text-white text-sm sm:text-base">Atención Prioritaria Directa</h3>
                  <p class="text-xs sm:text-sm text-slate-300 mt-0.5">Línea directa por WhatsApp para gestionar pedidos recurrentes o urgentes.</p>
                </div>
              </div>
            </div>

            <a 
              href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20quiero%20informaci%C3%B3n%20y%20tarifas%20para%20suministro%20a%20mi%20negocio."
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-orquideas-blue hover:bg-orquideas-logoBlue text-white font-bold text-sm sm:text-base px-6 py-3.5 rounded-2xl transition-colors shadow-md"
            >
              <span>Solicitar atención para mi negocio</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </a>
          </div>
        </div>

        <!-- Tarjeta Dedicada para Vecinos de Fraccionamiento Orquídeas -->
        <div class="bg-white rounded-3xl p-6 sm:p-8 border border-orquideas-sage/40 shadow-soft flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
          <div class="space-y-2 max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-orquideas-logoGreen/15 text-orquideas-logoGreen text-xs font-bold">
              <span class="w-2 h-2 rounded-full bg-orquideas-logoGreen"></span>
              Servicio Express Local
            </div>
            <h3 class="text-xl sm:text-2xl font-extrabold text-orquideas-navy">
              Atención directa y horarios extendidos para vecinos de Fracc. Orquídeas
            </h3>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Al estar ubicados dentro del fraccionamiento, contamos con entrega rápida hasta la puerta de tu casa y flexibilidad de horario extendido según disponibilidad del día.
            </p>
          </div>
          <a 
            href="https://wa.me/529611190927?text=Hola%20vecinos%20de%20Orqu%C3%ADdeas,%20me%20pueden%20mandar%20garrafones%20a%20domicilio%20en%20el%20fraccionamiento?"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full md:w-auto shrink-0 inline-flex items-center justify-center gap-2 bg-orquideas-logoGreen hover:bg-orquideas-sage text-white font-bold text-sm px-6 py-3.5 rounded-2xl transition-colors shadow-sm"
          >
            <span>Pedir a mi domicilio</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
            </svg>
          </a>
        </div>

      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- PROCESO DE PURIFICACIÓN EN 3 PASOS                                    -->
    <!-- ===================================================================== -->
    <section class="py-12 sm:py-16 bg-white">
      <div class="max-w-5xl mx-auto px-4 sm:px-6">
        <div class="text-center max-w-2xl mx-auto mb-10">
          <span class="text-xs font-bold uppercase tracking-widest text-orquideas-aqua">Calidad Garantizada</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-orquideas-navy mt-1">
            Nuestro proceso de purificación
          </h2>
          <p class="text-sm sm:text-base text-slate-600 mt-2">
            Cada gota pasa por estrictos controles de higiene y filtración para ofrecerte agua cristalina, ligera y segura.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <!-- Paso 1 -->
          <div class="rounded-3xl p-6 bg-slate-50 border border-slate-100 hover:border-orquideas-blue/30 transition-all">
            <div class="w-12 h-12 rounded-2xl bg-orquideas-blue/10 text-orquideas-blue flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"/>
              </svg>
            </div>
            <span class="text-xs font-bold text-orquideas-blue uppercase">Paso 01</span>
            <h3 class="text-lg font-bold text-orquideas-navy mt-1 mb-2">Filtración avanzada y ósmosis inversa</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Eliminación de sedimentos, cloro, metales pesados y exceso de sales para lograr un sabor fresco y balanceado.
            </p>
          </div>

          <!-- Paso 2 -->
          <div class="rounded-3xl p-6 bg-slate-50 border border-slate-100 hover:border-orquideas-aqua/40 transition-all">
            <div class="w-12 h-12 rounded-2xl bg-orquideas-aqua/15 text-orquideas-logoBlue flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/>
              </svg>
            </div>
            <span class="text-xs font-bold text-orquideas-logoBlue uppercase">Paso 02</span>
            <h3 class="text-lg font-bold text-orquideas-navy mt-1 mb-2">Desinfección con luz UV y ozono</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Esterilización bacteriológica de grado alimenticio sin alterar las propiedades naturales del agua purificada.
            </p>
          </div>

          <!-- Paso 3 -->
          <div class="rounded-3xl p-6 bg-slate-50 border border-slate-100 hover:border-orquideas-logoGreen/40 transition-all">
            <div class="w-12 h-12 rounded-2xl bg-orquideas-logoGreen/15 text-orquideas-logoGreen flex items-center justify-center mb-4">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
              </svg>
            </div>
            <span class="text-xs font-bold text-orquideas-logoGreen uppercase">Paso 03</span>
            <h3 class="text-lg font-bold text-orquideas-navy mt-1 mb-2">Lavado y sellado hermético</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Cepillado, enjuague sanitizante a presión y colocación de tapa y sello termoencogible nuevo en cada envase.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SECCIÓN DE UBICACIÓN, HORARIOS Y COBERTURA                            -->
    <!-- ===================================================================== -->
    <section class="py-12 sm:py-16 bg-gradient-to-b from-slate-50 to-orquideas-aqua/10 border-t border-slate-100">
      <div class="max-w-5xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          
          <!-- Tarjeta de Ubicación -->
          <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-soft border border-slate-100 flex flex-col justify-between">
            <div>
              <div class="w-11 h-11 rounded-2xl bg-orquideas-blue/10 text-orquideas-blue flex items-center justify-center mb-4">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                </svg>
              </div>
              <h3 class="text-xl font-extrabold text-orquideas-navy mb-2">Nuestra Planta</h3>
              <p class="text-base font-medium text-slate-700 leading-relaxed">
                Fraccionamiento Orquídeas, Circuito Bennetti #159, Tuxtla Gutiérrez, Chiapas.
              </p>
              <p class="text-sm text-slate-500 mt-2">
                Recepción en mostrador y rutas de reparto a negocios y hogares.
              </p>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-100">
              <a 
                href="https://www.google.com/maps/search/?api=1&query=Fraccionamiento+Orquideas+Circuito+Bennetti+159+Tuxtla+Gutierrez+Chiapas"
                target="_blank"
                rel="noopener noreferrer"
                class="w-full inline-flex items-center justify-center gap-2 bg-slate-100 hover:bg-orquideas-blue hover:text-white text-orquideas-navy font-bold text-sm px-5 py-3.5 rounded-2xl transition-colors"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                </svg>
                <span>Abrir ubicación en Google Maps</span>
              </a>
            </div>
          </div>

          <!-- Tarjeta de Horarios -->
          <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-soft border border-slate-100 flex flex-col justify-between">
            <div>
              <div class="w-11 h-11 rounded-2xl bg-orquideas-logoGreen/15 text-orquideas-logoGreen flex items-center justify-center mb-4">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <h3 class="text-xl font-extrabold text-orquideas-navy mb-2">Horarios de Atención</h3>
              <div class="flex items-center justify-between py-2.5 border-b border-slate-100">
                <span class="text-sm font-semibold text-slate-600">Lunes a Sábado</span>
                <span class="text-sm sm:text-base font-extrabold text-orquideas-navy">8:00 a 17:00 hrs</span>
              </div>
              
              <!-- Nota clara de horario extendido -->
              <div class="mt-4 p-3.5 rounded-2xl bg-orquideas-sage/10 border border-orquideas-sage/30 flex items-start gap-2.5">
                <svg class="w-5 h-5 text-orquideas-logoGreen shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
                <p class="text-xs sm:text-sm font-medium text-orquideas-navy leading-snug">
                  <strong class="text-orquideas-logoGreen">Horario extendido disponible</strong> dentro del Fraccionamiento Orquídeas según disponibilidad. ¡Escríbenos por WhatsApp!
                </p>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-100">
              <a 
                href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20%C2%BFtienen%20disponibilidad%20de%20entrega%20en%20este%20momento?"
                target="_blank"
                rel="noopener noreferrer"
                class="w-full inline-flex items-center justify-center gap-2 bg-orquideas-whatsapp hover:bg-orquideas-whatsappDark text-white font-bold text-sm px-5 py-3.5 rounded-2xl transition-colors shadow-sm"
              >
                <span>Consultar disponibilidad por WhatsApp</span>
              </a>
            </div>
          </div>

        </div>
      </div>
    </section>
  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER LIMPIO                                                         -->
  <!-- ===================================================================== -->
  <footer class="bg-orquideas-navy text-slate-300 py-10 pb-24 sm:pb-12">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-6 text-center sm:text-left">
      <div>
        <p class="text-lg font-extrabold text-white tracking-tight">Orquídeas Agua Purificada</p>
        <p class="text-xs sm:text-sm text-slate-400 mt-1">
          Fraccionamiento Orquídeas, Circuito Bennetti #159 • Tuxtla Gutiérrez, Chiapas.
        </p>
      </div>

      <div class="flex flex-col items-center sm:items-end gap-1.5">
        <a 
          href="tel:+529611190927" 
          class="inline-flex items-center gap-2 text-white font-bold text-base hover:text-orquideas-aqua transition-colors"
        >
          <svg class="w-4 h-4 text-orquideas-whatsapp" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
          </svg>
          <span>961 119 0927</span>
        </a>
        <span class="text-xs text-slate-400">Pedidos a domicilio y facturación para negocios</span>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- BOTÓN FLOTANTE DE WHATSAPP (SIEMPRE ACCESIBLE EN ESQUINA INFERIOR)    -->
  <!-- ===================================================================== -->
  <a 
    href="https://wa.me/529611190927?text=Hola%20Orqu%C3%ADdeas,%20me%20gustar%C3%ADa%20hacer%20un%20pedido%20de%20agua%20purificada."
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Contactar por WhatsApp a Orquídeas Agua Purificada"
    class="fixed bottom-5 right-5 z-50 flex items-center gap-2.5 bg-orquideas-whatsapp hover:bg-orquideas-whatsappDark active:scale-95 text-white font-bold px-4 py-3.5 rounded-full shadow-glow-green transition-all"
  >
    <svg class="w-6 h-6 fill-current" viewBox="0 0 24 24" aria-hidden="true">
      <path d="M20.52 3.48A11.86 11.86 0 0012.07 0C5.49 0 .16 5.33.16 11.9c0 2.1.55 4.14 1.59 5.95L0 24l6.33-1.66a11.86 11.86 0 005.74 1.46h.01c6.58 0 11.91-5.33 11.91-11.9 0-3.18-1.24-6.17-3.47-8.42zM12.08 21.8h-.01a9.87 9.87 0 01-5.03-1.38l-.36-.21-3.76.98 1-3.66-.24-.38a9.85 9.85 0 01-1.51-5.25c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 012.89 7c0 5.45-4.44 9.89-9.88 9.89zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.16-.17.2-.35.22-.64.07-.3-.15-1.26-.46-2.39-1.47-.88-.79-1.48-1.76-1.65-2.06-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.21 3.07.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
    </svg>
    <span class="text-sm sm:inline">WhatsApp</span>
  </a>

</body>
</html>
