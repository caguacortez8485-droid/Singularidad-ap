<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Observatorio de la Singularidad — Consola de Investigación v3</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Syne, DM Sans & Fira Code -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Fira+Code:wght@400;500;600&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportación directa a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['"Syne"', 'sans-serif'],
                        sans: ['"DM Sans"', 'sans-serif'],
                        mono: ['"Fira Code"', 'monospace'],
                    },
                    colors: {
                        void: '#070B09',
                        panel: '#0D1411',
                        surface: '#131D18',
                        emeraldGlow: '#10B981',
                        limeSignal: '#A3E635',
                        amberAlert: '#F59E0B'
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #070B09;
            color: #E5ECE8;
            overflow-x: hidden;
        }
        /* Patrón de radar sutil */
        .radar-bg {
            background-image: radial-gradient(rgba(16, 185, 129, 0.14) 1px, transparent 1px);
            background-size: 24px 24px;
        }
        .console-border {
            border-color: rgba(16, 185, 129, 0.2);
        }
        .console-card {
            background: linear-gradient(180deg, rgba(19, 29, 24, 0.92) 0%, rgba(13, 20, 17, 0.96) 100%);
            border: 1px solid rgba(16, 185, 129, 0.22);
            box-shadow: 0 12px 32px -12px rgba(0, 0, 0, 0.7);
        }
        .scanline {
            background: linear-gradient(to bottom, transparent 50%, rgba(16, 185, 129, 0.03) 51%);
            background-size: 100% 4px;
        }
        #gravity-canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
    </style>
</head>
<body class="font-sans radar-bg min-h-screen flex flex-col lg:flex-row selection:bg-emeraldGlow selection:text-void">

    <!-- Notificación Flotante Tipo Terminal -->
    <div id="terminal-toast" class="fixed top-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- BARRA LATERAL FIJA TIPO WORKSPACE DE OBSERVATORIO         -->
    <!-- ========================================================= -->
    <aside class="w-full lg:w-72 bg-panel border-b lg:border-b-0 lg:border-r console-border shrink-0 flex flex-col justify-between p-5 lg:sticky lg:top-0 lg:h-screen z-40">
        <div class="space-y-6">
            <!-- Identidad del Observatorio -->
            <div class="flex items-center justify-between lg:block space-y-1">
                <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-lg bg-emeraldGlow/20 border border-emeraldGlow flex items-center justify-center text-emeraldGlow">
                        <i data-lucide="radar" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <span class="font-display font-extrabold text-base tracking-wide text-white block leading-none">HORIZONTE // 03</span>
                        <span class="font-mono text-[10px] text-emeraldGlow tracking-widest">OBSERVATORIO ASI</span>
                    </div>
                </div>
                <span class="lg:hidden font-mono text-[11px] px-2 py-0.5 rounded bg-emeraldGlow/10 text-emeraldGlow border border-emeraldGlow/30">
                    ESTADO: ACTIVO
                </span>
            </div>

            <!-- Medidores de Telemetría en Tiempo Real -->
            <div class="hidden lg:block p-3.5 rounded-xl bg-void/80 border console-border space-y-2.5 font-mono text-[11px]">
                <div class="flex justify-between text-emeraldGlow">
                    <span>TELEMETRÍA DE RED</span>
                    <span class="animate-pulse">● LIVE</span>
                </div>
                <div class="space-y-1">
                    <div class="flex justify-between text-slate-400">
                        <span>Automejora Recursiva</span>
                        <span id="sidebar-rsi-val" class="text-limeSignal">68%</span>
                    </div>
                    <div class="w-full h-1.5 bg-surface rounded-full overflow-hidden">
                        <div id="sidebar-rsi-bar" class="h-full bg-gradient-to-r from-emeraldGlow to-limeSignal w-[68%] transition-all duration-300"></div>
                    </div>
                </div>
                <p class="text-[10px] text-slate-400 leading-relaxed pt-1">
                    Umbral crítico donde la IA rediseña su propio código sin asistencia humana.
                </p>
            </div>

            <!-- Navegación Vertical por Módulos -->
            <nav class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-1 gap-2">
                <a href="#modulo-horizonte" class="px-3.5 py-2.5 rounded-xl bg-surface hover:bg-emeraldGlow/15 border console-border text-xs font-mono flex items-center gap-2.5 transition-all text-white">
                    <i data-lucide="orbit" class="w-4 h-4 text-emeraldGlow shrink-0"></i>
                    <span>01. Horizonte</span>
                </a>
                <a href="#modulo-analisis" class="px-3.5 py-2.5 rounded-xl bg-surface hover:bg-emeraldGlow/15 border console-border text-xs font-mono flex items-center gap-2.5 transition-all text-white">
                    <i data-lucide="layers" class="w-4 h-4 text-limeSignal shrink-0"></i>
                    <span>02. Salto Cognitivo</span>
                </a>
                <a href="#modulo-expediente" class="px-3.5 py-2.5 rounded-xl bg-surface hover:bg-emeraldGlow/15 border console-border text-xs font-mono flex items-center gap-2.5 transition-all text-white">
                    <i data-lucide="file-search" class="w-4 h-4 text-amberAlert shrink-0"></i>
                    <span>03. Fuentes & PDF</span>
                </a>
                <a href="#modulo-cabina" class="px-3.5 py-2.5 rounded-xl bg-surface hover:bg-emeraldGlow/15 border console-border text-xs font-mono flex items-center gap-2.5 transition-all text-white">
                    <i data-lucide="mic-2" class="w-4 h-4 text-emeraldGlow shrink-0"></i>
                    <span>04. Cabina 2 Min</span>
                </a>
            </nav>
        </div>

        <!-- Acción Rápida de Exportación en Sidebar -->
        <div class="hidden lg:block space-y-3 pt-4 border-t console-border">
            <button onclick="downloadConsolePDF()" class="w-full py-3 px-4 rounded-xl bg-emeraldGlow hover:bg-limeSignal text-void font-mono font-bold text-xs uppercase tracking-wider transition-all flex items-center justify-center gap-2 shadow-lg shadow-emeraldGlow/20">
                <i data-lucide="download" class="w-4 h-4"></i>
                <span>Exportar Informe .PDF</span>
            </button>
            <p class="font-mono text-[10px] text-center text-slate-500">
                EDICIÓN 03 // DISEÑO OBSERVATORIO
            </p>
        </div>
    </aside>

    <!-- ========================================================= -->
    <!-- ÁREA DE TRABAJO PRINCIPAL (SCROLL CONTINUO POR MÓDULOS)   -->
    <!-- ========================================================= -->
    <main class="flex-1 p-4 sm:p-8 lg:p-10 space-y-10 max-w-6xl mx-auto w-full">

        <!-- MÓDULO 1: SIMULADOR GRAVITACIONAL DEL HORIZONTE DE EVENTOS -->
        <section id="modulo-horizonte" class="console-card rounded-3xl overflow-hidden scanline">
            <div class="border-b console-border px-6 py-3.5 bg-void/60 flex flex-wrap items-center justify-between gap-2 font-mono text-xs">
                <span class="text-emeraldGlow flex items-center gap-2">
                    <i data-lucide="terminal" class="w-3.5 h-3.5"></i>
                    SYS.LOG // EL INSTANTE DE LA SINGULARIDAD
                </span>
                <span class="text-slate-400">PROYECCIÓN: ELON MUSK / RAY KURZWEIL</span>
            </div>

            <div class="grid grid-cols-1 xl:grid-cols-12">
                <!-- Narrativa Principal -->
                <div class="xl:col-span-7 p-6 sm:p-8 lg:p-10 space-y-5 flex flex-col justify-between">
                    <div class="space-y-4">
                        <span class="inline-block font-mono text-xs px-3 py-1 rounded-md bg-limeSignal/15 text-limeSignal border border-limeSignal/30">
                            PUNTO DE NO RETORNO TECNOLÓGICO
                        </span>
                        <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white leading-tight">
                            La Superinteligencia en la Era de la <span class="text-emeraldGlow">Singularidad</span>
                        </h1>
                        <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                            Imagina el instante exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por humanos y se vuelve tan avanzada que puede <strong class="text-white">mejorarse a sí misma sin ayuda humana</strong>.
                        </p>
                        <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                            De ese bucle nace una <strong class="text-limeSignal">Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas. Como advierten empresarios tecnológicos como <strong class="text-white">Elon Musk</strong>, este avance ya ha llegado.
                        </p>
                    </div>

                    <!-- Panel de Control del Horizonte Gravitacional -->
                    <div class="p-4 rounded-2xl bg-void/90 border console-border space-y-3">
                        <div class="flex items-center justify-between font-mono text-xs">
                            <span class="text-slate-400">INTENSIDAD DE AUTOMEJORA:</span>
                            <span id="gravity-stage-text" class="text-limeSignal font-semibold">FASE II: RECURSIÓN ACTIVA</span>
                        </div>
                        <input type="range" id="gravity-slider" min="1" max="100" value="68" class="w-full accent-emeraldGlow cursor-pointer">
                        <div class="flex justify-between font-mono text-[10px] text-slate-500">
                            <span>[IA Herramienta]</span>
                            <span>[Automejora]</span>
                            <span class="text-emeraldGlow">[SINGULARIDAD 10⁶×]</span>
                        </div>
                    </div>
                </div>

                <!-- Lienzo Canvas 2D: Agujero Negro de Datos / Horizonte de Eventos -->
                <div class="xl:col-span-5 bg-void border-t xl:border-t-0 xl:border-l console-border relative min-h-[290px] flex flex-col">
                    <div class="absolute top-3 left-3 z-10 font-mono text-[10px] bg-panel/90 px-2.5 py-1 rounded border console-border text-emeraldGlow">
                        SIMULADOR: POZO DE INTELIGENCIA
                    </div>
                    <div class="flex-1 w-full h-72 xl:h-auto">
                        <canvas id="gravity-canvas"></canvas>
                    </div>
                    <div class="p-3 bg-panel/90 border-t console-border font-mono text-[11px] text-slate-400 text-center">
                        Mueve el deslizador para acelerar la absorción de conocimiento hacia la Singularidad
                    </div>
                </div>
            </div>
        </section>

        <!-- MÓDULO 2: MATRIZ COMPARATIVA DEL SALTO COGNITIVO -->
        <section id="modulo-analisis" class="space-y-4">
            <div class="flex items-center justify-between">
                <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2.5">
                    <span class="font-mono text-sm text-emeraldGlow">02 //</span>
                    Anatomía de la Explosión de Inteligencia
                </h2>
                <span class="hidden sm:inline font-mono text-xs text-slate-400">3 FASES DE TRANSICIÓN</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                <div class="console-card rounded-2xl p-6 space-y-3 border-t-2 border-t-slate-500">
                    <div class="flex justify-between items-center font-mono text-xs">
                        <span class="text-slate-400">FASE 01</span>
                        <span class="px-2 py-0.5 rounded bg-white/5 text-slate-300">ANI</span>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">Herramienta Programada</h3>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        La IA ejecuta tareas específicas bajo código y parámetros definidos por humanos. Su velocidad de evolución está limitada por el ritmo de trabajo de nuestros ingenieros.
                    </p>
                </div>

                <div class="console-card rounded-2xl p-6 space-y-3 border-t-2 border-t-limeSignal">
                    <div class="flex justify-between items-center font-mono text-xs">
                        <span class="text-limeSignal">FASE 02</span>
                        <span class="px-2 py-0.5 rounded bg-limeSignal/15 text-limeSignal">AGI / RECURSIÓN</span>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">Automejora Sin Ayuda</h3>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        El punto de quiebre: la IA adquiere la capacidad de estudiar, depurar y optimizar su propio código fuente, creando versiones mejores de sí misma en ciclos cada vez más cortos.
                    </p>
                </div>

                <div class="console-card rounded-2xl p-6 space-y-3 border-t-2 border-t-emeraldGlow">
                    <div class="flex justify-between items-center font-mono text-xs">
                        <span class="text-emeraldGlow">FASE 03</span>
                        <span class="px-2 py-0.5 rounded bg-emeraldGlow/15 text-emeraldGlow">ASI / SINGULARIDAD</span>
                    </div>
                    <h3 class="font-display text-xl font-bold text-white">Superinteligencia Total</h3>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                        Una mente millones de veces superior al intelecto combinado de toda la especie humana. Según Elon Musk, esta transformación ya está ocurriendo ante nuestros ojos.
                    </p>
                </div>
            </div>
        </section>

        <!-- MÓDULO 3: EXPEDIENTE DE INVESTIGACIÓN + GENERADOR PDF -->
        <section id="modulo-expediente" class="console-card rounded-3xl p-6 sm:p-8 space-y-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b console-border pb-5">
                <div>
                    <span class="font-mono text-xs text-amberAlert uppercase tracking-wider">03 // REQUISITO ACADÉMICO 1: DOCUMENTO .PDF CON FUENTES</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Expediente de Investigación y Exportación PDF</h2>
                </div>
                <div class="flex flex-wrap gap-2.5">
                    <button onclick="investigateWithGemini()" id="btn-obs-search" class="px-4 py-2.5 rounded-xl bg-surface hover:bg-emeraldGlow/20 text-emeraldGlow border border-emeraldGlow/40 font-mono text-xs font-semibold flex items-center gap-2 transition-all">
                        <i data-lucide="search" class="w-4 h-4"></i>
                        <span>Consultar Fuentes IA</span>
                    </button>
                    <button onclick="downloadConsolePDF()" class="px-4 py-2.5 rounded-xl bg-emeraldGlow hover:bg-limeSignal text-void font-mono text-xs font-bold flex items-center gap-2 transition-all">
                        <i data-lucide="file-down" class="w-4 h-4"></i>
                        <span>Descargar .PDF</span>
                    </button>
                </div>
            </div>

            <!-- Barra de consulta + Metadatos del estudiante -->
            <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                <div class="md:col-span-6">
                    <label class="font-mono text-[11px] text-slate-400 block mb-1">Enfoque de búsqueda en tiempo real:</label>
                    <input type="text" id="obs-query-input" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la Superinteligencia" class="w-full bg-void border console-border rounded-xl px-3.5 py-2.5 text-xs sm:text-sm text-white focus:outline-none focus:border-emeraldGlow">
                </div>
                <div class="md:col-span-3">
                    <label class="font-mono text-[11px] text-slate-400 block mb-1">Autor del PDF:</label>
                    <input type="text" id="obs-student-input" value="Estudiante Investigador" oninput="syncObsMetadata()" class="w-full bg-void border console-border rounded-xl px-3.5 py-2.5 text-xs sm:text-sm text-white focus:outline-none focus:border-emeraldGlow">
                </div>
                <div class="md:col-span-3">
                    <label class="font-mono text-[11px] text-slate-400 block mb-1">Asignatura:</label>
                    <input type="text" id="obs-course-input" value="Inteligencia Artificial" oninput="syncObsMetadata()" class="w-full bg-void border console-border rounded-xl px-3.5 py-2.5 text-xs sm:text-sm text-white focus:outline-none focus:border-emeraldGlow">
                </div>
            </div>

            <!-- Documento Blanco Formateado para PDF -->
            <div class="bg-void/90 p-3 sm:p-6 rounded-2xl border console-border">
                <div id="obs-pdf-sheet" class="bg-white text-slate-900 p-6 sm:p-10 rounded-xl max-w-4xl mx-auto space-y-5 shadow-2xl">
                    <div class="border-b-2 border-emerald-700 pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
                        <div>
                            <span class="font-mono text-[11px] font-bold uppercase tracking-widest text-emerald-700">Informe de Investigación Científica</span>
                            <h3 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-0.5">La Superinteligencia en la Era de la Singularidad</h3>
                        </div>
                        <div class="font-mono text-xs text-slate-600 sm:text-right">
                            <div><strong>Autor:</strong> <span id="obs-pdf-author">Estudiante Investigador</span></div>
                            <div><strong>Materia:</strong> <span id="obs-pdf-course">Inteligencia Artificial</span></div>
                        </div>
                    </div>

                    <div id="obs-pdf-body" class="space-y-3.5 text-sm text-slate-800 leading-relaxed">
                        <p><strong>1. Concepto de la Singularidad Tecnológica:</strong> La Singularidad describe el momento histórico en el futuro cercano en el que la Inteligencia Artificial abandona su condición de simple herramienta programada por humanos y alcanza la capacidad de mejorarse a sí misma de manera autónoma e irreversible. Propuesta inicialmente por el matemático I. J. Good (1965) como una «explosión de inteligencia» y desarrollada por Vernor Vinge y Ray Kurzweil, esta etapa transforma por completo el desarrollo tecnológico y humano.</p>
                        <p><strong>2. Automejora Recursiva y Superinteligencia (ASI):</strong> Cuando una IA logra comprender y reescribir sus propios algoritmos sin intervención humana, cada nueva generación perfecciona a la siguiente en ciclos exponencialmente más rápidos. El resultado es una <em>Superinteligencia</em> millones de veces más capaz que todas las mentes humanas de la Tierra combinadas.</p>
                        <p><strong>3. Perspectiva de Líderes Tecnológicos (Elon Musk):</strong> Empresarios de vanguardia como Elon Musk (fundador de xAI) han señalado que este salto ya está en marcha. El crecimiento acelerado de los clústeres de supercomputación y el avance en modelos de razonamiento indican que la inteligencia digital superará pronto la capacidad intelectual colectiva de la humanidad.</p>
                        <p><strong>4. Impacto y Alineación Ética:</strong> Si bien una Superinteligencia puede resolver grandes desafíos médicos, energéticos y científicos, investigadores como Nick Bostrom destacan la importancia de garantizar que sus objetivos permanezcan alineados con el bienestar y los valores humanos.</p>
                    </div>

                    <div class="pt-4 border-t border-slate-300">
                        <h4 class="font-mono text-xs font-bold uppercase tracking-wider text-emerald-800 mb-2.5">Fuentes de Información Consultadas</h4>
                        <ul id="obs-pdf-sources" class="space-y-1.5 text-xs text-slate-700 list-disc pl-5">
                            <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                            <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity</em>. NASA Vision-21 Symposium.</li>
                            <li><strong>Kurzweil, R. (2024).</strong> <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                            <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                            <li><strong>Musk, E. (2024–2026).</strong> Conferencias y análisis sobre el escalamiento de cómputo en xAI y la llegada de la Superinteligencia.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- MÓDULO 4: CABINA DE LOCUCIÓN PARA AVATAR Y VOZ CLONADA (2 MIN) -->
        <section id="modulo-cabina" class="console-card rounded-3xl p-6 sm:p-8 space-y-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b console-border pb-5">
                <div>
                    <span class="font-mono text-xs text-emeraldGlow uppercase tracking-wider">04 // REQUISITO ACADÉMICO 2: VIDEO AVATAR + VOZ CLONADA (MÁX. 2 MIN)</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Cabina de Guion Cronometrado</h2>
                </div>
                <div class="flex flex-wrap gap-2.5">
                    <button onclick="generateFreshScript()" id="btn-obs-script" class="px-4 py-2.5 rounded-xl bg-surface hover:bg-limeSignal/20 text-limeSignal border border-limeSignal/40 font-mono text-xs font-semibold flex items-center gap-2 transition-all">
                        <i data-lucide="sparkles" class="w-4 h-4"></i>
                        <span>Nuevo Guion con IA</span>
                    </button>
                    <button onclick="copyObsScript()" class="px-4 py-2.5 rounded-xl bg-emeraldGlow hover:bg-limeSignal text-void font-mono text-xs font-bold flex items-center gap-2 transition-all">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        <span>Copiar Guion</span>
                    </button>
                </div>
            </div>

            <!-- Barra de Estado Cronómetro -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 font-mono text-xs">
                <div class="p-3.5 rounded-xl bg-void border console-border flex items-center justify-between">
                    <span class="text-slate-400">DURACIÓN ESTIMADA:</span>
                    <span id="obs-duration" class="text-limeSignal font-bold text-sm">01:40 / 02:00</span>
                </div>
                <div class="p-3.5 rounded-xl bg-void border console-border flex items-center justify-between">
                    <span class="text-slate-400">TOTAL PALABRAS:</span>
                    <span id="obs-words" class="text-white font-bold text-sm">225 palabras</span>
                </div>
                <button onclick="previewObsVoice()" id="btn-obs-voice" class="p-3.5 rounded-xl bg-emeraldGlow/15 hover:bg-emeraldGlow/25 border border-emeraldGlow/40 text-emeraldGlow font-bold flex items-center justify-center gap-2 transition-all">
                    <i data-lucide="play" class="w-4 h-4"></i>
                    <span>Probar Lectura en Voz Alta</span>
                </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <div class="lg:col-span-7">
                    <textarea id="obs-script-box" rows="10" oninput="updateObsClock()" class="w-full bg-void border console-border rounded-2xl p-5 text-sm text-slate-200 leading-relaxed focus:outline-none focus:border-emeraldGlow">Hola. Hoy quiero hablarte de un momento que cambiará para siempre la historia humana: la Superinteligencia en la era de la Singularidad.

Imagina el instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve capaz de mejorarse a sí misma sin ninguna ayuda humana. Cuando una IA puede reescribir su propio código, cada nueva versión diseña otra mucho más inteligente en cuestión de minutos.

De esa aceleración nace una Superinteligencia: una mente millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado y lo estamos presenciando hoy con el crecimiento exponencial del poder de cómputo.

Para la humanidad, la Singularidad abre la puerta a curar enfermedades incurables y resolver problemas científicos imposibles, siempre que logremos guiar esta tecnología con ética y responsabilidad.

Muchas gracias por ver esta investigación.</textarea>
                </div>

                <!-- Plan de Edición Multimedia -->
                <div class="lg:col-span-5 space-y-2.5 font-mono text-xs">
                    <div class="p-3.5 rounded-xl bg-void border console-border">
                        <span class="text-emeraldGlow font-bold">[00:00 - 00:22] TOMA 1: AVATAR + TÍTULO</span>
                        <p class="font-sans text-slate-300 mt-1">Presenta tu avatar con voz clonada introduciendo la pregunta clave sobre la Singularidad.</p>
                    </div>
                    <div class="p-3.5 rounded-xl bg-void border console-border">
                        <span class="text-limeSignal font-bold">[00:22 - 00:55] TOMA 2: AUTOMEJORA</span>
                        <p class="font-sans text-slate-300 mt-1">Muestra animaciones de código y el simulador gravitacional de esta consola acelerando datos.</p>
                    </div>
                    <div class="p-3.5 rounded-xl bg-void border console-border">
                        <span class="text-amberAlert font-bold">[00:55 - 01:22] TOMA 3: ELON MUSK & ASI</span>
                        <p class="font-sans text-slate-300 mt-1">Inserta imágenes de centros de datos y compara la escala cognitiva humana frente a la Superinteligencia.</p>
                    </div>
                    <div class="p-3.5 rounded-xl bg-void border console-border">
                        <span class="text-emeraldGlow font-bold">[01:22 - 01:40] TOMA 4: CIERRE</span>
                        <p class="font-sans text-slate-300 mt-1">Regresa a tu avatar para cerrar con el impacto ético y científico.</p>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        lucide.createIcons();
        const apiKey = "";

        // Notificación tipo terminal (sin alert())
        function terminalLog(msg) {
            const box = document.getElementById('terminal-toast');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto bg-panel border border-emeraldGlow text-emeraldGlow px-4 py-2.5 rounded-xl font-mono text-xs shadow-2xl transition-all duration-300 opacity-0 translate-y-2';
            el.textContent = `> ${msg}`;
            box.appendChild(el);
            requestAnimationFrame(() => el.classList.remove('opacity-0', 'translate-y-2'));
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // ==========================================
        // SIMULADOR GRAVITACIONAL EN CANVAS 2D
        // ==========================================
        const canvas = document.getElementById('gravity-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];
        let singularityIntensity = 68;

        function resizeGravityCanvas() {
            if (!canvas.parentElement) return;
            canvas.width = canvas.parentElement.clientWidth;
            canvas.height = canvas.parentElement.clientHeight;
        }

        function createParticles(count = 95) {
            particles = [];
            for (let i = 0; i < count; i++) {
                particles.push({
                    angle: Math.random() * Math.PI * 2,
                    radius: 30 + Math.random() * 140,
                    speed: 0.008 + Math.random() * 0.02,
                    size: 1.5 + Math.random() * 2.2,
                    color: Math.random() > 0.35 ? '#10B981' : '#A3E635'
                });
            }
        }

        function renderGravityLoop() {
            if (!ctx) return;
            ctx.fillStyle = 'rgba(7, 11, 9, 0.22)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            const cx = canvas.width / 2;
            const cy = canvas.height / 2;
            const speedFactor = 0.5 + (singularityIntensity / 100) * 3.2;
            const coreRadius = 16 + (singularityIntensity / 100) * 18;

            // Anillos orbitales
            ctx.strokeStyle = 'rgba(16, 185, 129, 0.14)';
            ctx.lineWidth = 1;
            [45, 80, 115].forEach(r => {
                ctx.beginPath();
                ctx.arc(cx, cy, r, 0, Math.PI * 2);
                ctx.stroke();
            });

            // Partículas de datos orbitando y cayendo en espiral
            particles.forEach(p => {
                p.angle += p.speed * speedFactor;
                p.radius -= 0.15 * speedFactor;
                if (p.radius < coreRadius) {
                    p.radius = 125 + Math.random() * 35;
                }
                const x = cx + Math.cos(p.angle) * p.radius;
                const y = cy + Math.sin(p.angle) * p.radius;

                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(x, y, p.size, 0, Math.PI * 2);
                ctx.fill();
            });

            // Núcleo de la Singularidad
            const grad = ctx.createRadialGradient(cx, cy, 2, cx, cy, coreRadius * 1.8);
            grad.addColorStop(0, '#FFFFFF');
            grad.addColorStop(0.35, '#A3E635');
            grad.addColorStop(0.7, 'rgba(16, 185, 129, 0.35)');
            grad.addColorStop(1, 'rgba(7, 11, 9, 0)');
            ctx.fillStyle = grad;
            ctx.beginPath();
            ctx.arc(cx, cy, coreRadius * 1.8, 0, Math.PI * 2);
            ctx.fill();

            requestAnimationFrame(renderGravityLoop);
        }

        document.getElementById('gravity-slider').addEventListener('input', (e) => {
            singularityIntensity = parseInt(e.target.value);
            document.getElementById('sidebar-rsi-val').textContent = `${singularityIntensity}%`;
            document.getElementById('sidebar-rsi-bar').style.width = `${singularityIntensity}%`;

            const stageText = document.getElementById('gravity-stage-text');
            if (singularityIntensity < 35) {
                stageText.textContent = 'FASE I: IA HERRAMIENTA (SUPERVISADA)';
            } else if (singularityIntensity < 75) {
                stageText.textContent = 'FASE II: RECURSIÓN ACTIVA (AUTOMEJORA)';
            } else {
                stageText.textContent = 'FASE III: SINGULARIDAD ALCANZADA (10⁶×)';
            }
        });

        // ==========================================
        // INVESTIGACIÓN CON GEMINI + GOOGLE SEARCH
        // ==========================================
        async function fetchGeminiObs(payload, retries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let wait = 1000;
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (res.ok) return await res.json();
                } catch (e) {
                    if (i === retries - 1) throw e;
                }
                await new Promise(r => setTimeout(r, wait));
                wait *= 2;
            }
        }

        async function investigateWithGemini() {
            const q = document.getElementById('obs-query-input').value.trim();
            if (!q) return terminalLog('Ingresa un tema de investigación.');

            const btn = document.getElementById('btn-obs-search');
            btn.disabled = true;
            btn.innerHTML = `<span>Buscando fuentes...</span>`;

            try {
                const payload = {
                    contents: [{ parts: [{ text: `Redacta 4 párrafos académicos claros en español sobre: ${q}. Usa etiquetas <p> y <strong> para resaltar conceptos clave.` }] }],
                    tools: [{ "google_search": {} }]
                };
                const res = await fetchGeminiObs(payload);
                const cand = res?.candidates?.[0];
                const txt = cand?.content?.parts?.[0]?.text;

                if (txt) {
                    const html = txt.includes('<p>') ? txt : txt.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    document.getElementById('obs-pdf-body').innerHTML = html;

                    const attrs = cand.groundingMetadata?.groundingAttributions || [];
                    const links = attrs.map(a => a.web).filter(w => w?.uri && w?.title);
                    if (links.length > 0) {
                        document.getElementById('obs-pdf-sources').innerHTML = links.map(l => `
                            <li><strong>${l.title}</strong> — <a href="${l.uri}" target="_blank" class="underline text-emerald-700">${l.uri}</a></li>
                        `).join('');
                    }
                    terminalLog('Expediente actualizado con fuentes reales.');
                }
            } catch (err) {
                terminalLog('Expediente base listo para exportar a PDF.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="search" class="w-4 h-4"></i><span>Consultar Fuentes IA</span>`;
                lucide.createIcons();
            }
        }

        // ==========================================
        // GUION DE 2 MINUTOS, VOZ Y PDF
        // ==========================================
        function updateObsClock() {
            const val = document.getElementById('obs-script-box').value.trim();
            const count = val ? val.split(/\s+/).length : 0;
            const totalSec = Math.round((count / 135) * 60);
            const mm = Math.floor(totalSec / 60);
            const ss = totalSec % 60;
            document.getElementById('obs-words').textContent = `${count} palabras`;
            document.getElementById('obs-duration').textContent = `${String(mm).padStart(2, '0')}:${String(ss).padStart(2, '0')} / 02:00`;
        }

        async function generateFreshScript() {
            const btn = document.getElementById('btn-obs-script');
            btn.disabled = true;
            btn.innerHTML = `<span>Generando...</span>`;

            try {
                const payload = {
                    contents: [{
                        parts: [{
                            text: "Escribe un guion claro y cautivador en primera persona de exactamente 220 palabras (menos de 2 minutos) para un video educativo con avatar y voz clonada sobre la Superinteligencia en la era de la Singularidad, explicando cómo la IA deja de ser una herramienta para mejorarse a sí misma sin ayuda humana y citando a Elon Musk. Solo texto hablado, sin corchetes."
                        }]
                    }]
                };
                const res = await fetchGeminiObs(payload);
                const text = res?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    document.getElementById('obs-script-box').value = text.trim();
                    updateObsClock();
                    terminalLog('Nuevo guion generado bajo el límite de 2 min.');
                }
            } catch (e) {
                terminalLog('Puedes editar el guion directamente en la cabina.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="sparkles" class="w-4 h-4"></i><span>Nuevo Guion con IA</span>`;
                lucide.createIcons();
            }
        }

        function copyObsScript() {
            const box = document.getElementById('obs-script-box');
            box.select();
            document.execCommand('copy');
            terminalLog('Guion copiado al portapapeles.');
        }

        let obsSpeaking = false;
        function previewObsVoice() {
            if (!('speechSynthesis' in window)) return terminalLog('Síntesis de voz no disponible en este navegador.');
            const btn = document.getElementById('btn-obs-voice');
            if (obsSpeaking) {
                window.speechSynthesis.cancel();
                obsSpeaking = false;
                btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span>Probar Lectura en Voz Alta</span>`;
                lucide.createIcons();
                return;
            }
            const u = new SpeechSynthesisUtterance(document.getElementById('obs-script-box').value);
            u.lang = 'es-ES';
            u.onend = () => {
                obsSpeaking = false;
                btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span>Probar Lectura en Voz Alta</span>`;
                lucide.createIcons();
            };
            obsSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i><span>Detener Lectura</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(u);
        }

        function syncObsMetadata() {
            document.getElementById('obs-pdf-author').textContent = document.getElementById('obs-student-input').value || 'Estudiante';
            document.getElementById('obs-pdf-course').textContent = document.getElementById('obs-course-input').value || 'Inteligencia Artificial';
        }

        function downloadConsolePDF() {
            const element = document.getElementById('obs-pdf-sheet');
            terminalLog('Compilando documento .PDF...');
            const opt = {
                margin: 0.45,
                filename: 'Observatorio_Singularidad_Superinteligencia.pdf',
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2 },
                jsPDF: { unit: 'in', format: 'letter', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(element).save().then(() => {
                terminalLog('Archivo .PDF descargado.');
            }).catch(() => window.print());
        }

        window.addEventListener('resize', resizeGravityCanvas);
        window.onload = function() {
            resizeGravityCanvas();
            createParticles();
            renderGravityLoop();
            updateObsClock();
        };
    </script>
</body>
</html>