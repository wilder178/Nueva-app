<!DOCTYPE html>
<html lang="es" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WC Barber Shop | Willder Carrillo - Reservas</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter y Playfair Display -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,500&display=swap" rel="stylesheet">
    <!-- Iconos Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        obsidian: '#09090b',
                        card: '#141416',
                        cardHover: '#1c1c20',
                        silver: {
                            light: '#f4f4f5',
                            DEFAULT: '#d4d4d8',
                            dark: '#71717a'
                        },
                        gold: {
                            DEFAULT: '#d4af37',
                            light: '#e6c86e',
                            dark: '#a88720'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #09090b;
            color: #f4f4f5;
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #09090b; }
        ::-webkit-scrollbar-thumb { background: #27272a; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #d4d4d8; }

        .silver-gradient-text {
            background: linear-gradient(135deg, #ffffff 0%, #d4d4d8 50%, #71717a 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .gold-gradient-text {
            background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 50%, #aa820a 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .luxury-glow {
            box-shadow: 0 0 30px rgba(212, 212, 216, 0.06);
        }
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-obsidian text-zinc-100 selection:bg-gold selection:text-black">

    <!-- ==================== BARRA SUPERIOR ==================== -->
    <header class="sticky top-0 z-40 bg-obsidian/90 backdrop-blur-md border-b border-zinc-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
            <!-- Logo / Nombre -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="switchView('client')">
                <div class="w-10 h-10 rounded-full bg-zinc-900 border border-zinc-700 overflow-hidden flex items-center justify-center shrink-0">
                    <img src="1000541608.webp" alt="WC Logo" class="w-full h-full object-cover" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                    <div class="hidden w-full h-full items-center justify-center font-serif font-bold text-sm silver-gradient-text">WC</div>
                </div>
                <div class="leading-tight">
                    <h1 id="navShopName" class="font-serif font-bold text-base sm:text-lg tracking-wide silver-gradient-text">WC Barber Shop</h1>
                    <p class="text-[11px] flex items-center gap-1.5 text-zinc-400">
                        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                        Willder Carrillo
                    </p>
                </div>
            </div>

            <!-- Botones de acción -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="openModifyModal()" class="text-xs sm:text-sm px-3 py-1.5 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-zinc-700 text-zinc-200 flex items-center gap-1.5 transition">
                    <i data-lucide="search" class="w-3.5 h-3.5 text-gold"></i>
                    <span>Mi Cita</span>
                </button>
                <button id="btnToggleView" onclick="toggleMainView()" class="text-xs sm:text-sm px-3 py-1.5 rounded-lg bg-gold/10 hover:bg-gold/20 border border-gold/40 text-gold font-medium flex items-center gap-1.5 transition">
                    <i data-lucide="lock" class="w-3.5 h-3.5"></i>
                    <span id="toggleViewText" class="hidden sm:inline">Panel de Willder Carrillo</span>
                    <span class="sm:hidden">Admin</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Notificaciones Toast -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

    <!-- ==================== VISTA PRINCIPAL: CLIENTE ==================== -->
    <main id="clientView" class="flex-1 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12 fade-in">

        <!-- HERO con Logo WC -->
        <section class="relative overflow-hidden rounded-3xl bg-card border border-zinc-800/80 p-6 sm:p-10 mb-12 luxury-glow">
            <div class="absolute -top-24 -right-24 w-72 h-72 bg-zinc-400/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -left-24 w-64 h-64 bg-gold/10 rounded-full blur-3xl pointer-events-none"></div>

            <div class="relative z-10 flex flex-col md:flex-row items-center justify-between gap-8">
                <div class="max-w-xl text-center md:text-left">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-900 border border-zinc-700 text-zinc-300 text-xs font-medium mb-4">
                        <i data-lucide="clock" class="w-3.5 h-3.5 text-gold"></i>
                        <span>Lun a Sáb · 8:00 a.m. - 6:00 p.m. (Dom Cerrado)</span>
                    </div>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight text-white mb-4">
                        WC <span class="silver-gradient-text">Barber Shop</span>
                    </h2>
                    <p class="text-zinc-400 text-sm sm:text-base leading-relaxed mb-6">
                        Atención profesional por <strong class="text-white">Willder Carrillo</strong>. Cortes limpios, degradados precisos y acabados de lujo. Agenda tu cita en segundos y confirma tu pago de forma rápida y segura.
                    </p>
                    <div class="flex flex-wrap justify-center md:justify-start gap-3">
                        <a href="#bookingSection" class="px-6 py-3 rounded-xl bg-white hover:bg-zinc-200 text-black font-semibold text-sm flex items-center gap-2 transition shadow-lg">
                            <i data-lucide="calendar-check" class="w-4 h-4"></i>
                            Agendar Cita
                        </a>
                        <a href="#portfolioSection" class="px-6 py-3 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700 text-zinc-200 font-medium text-sm flex items-center gap-2 transition">
                            <i data-lucide="image" class="w-4 h-4 text-gold"></i>
                            Ver Cortes
                        </a>
                    </div>
                </div>

                <!-- Logo Principal WC -->
                <div class="w-44 h-44 sm:w-56 sm:h-56 rounded-3xl bg-black border border-zinc-700/80 shadow-2xl overflow-hidden flex items-center justify-center p-2 shrink-0">
                    <img src="1000541608.webp" alt="WC Barber Shop Logo" class="w-full h-full object-contain rounded-2xl" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                    <div class="hidden w-full h-full flex-col items-center justify-center text-center p-4">
                        <i data-lucide="crown" class="w-10 h-10 text-zinc-300 mb-1"></i>
                        <span class="font-serif text-5xl font-bold silver-gradient-text tracking-wider">WC</span>
                        <span class="text-[10px] tracking-[0.25em] text-zinc-400 uppercase mt-1">Barber Shop</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- GALERÍA DE CORTES / PORTAFOLIO -->
        <section id="portfolioSection" class="mb-14 scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-6 gap-2">
                <div>
                    <p class="text-xs uppercase tracking-widest text-gold font-semibold mb-1">Portafolio Real</p>
                    <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white">Mis Trabajos</h3>
                </div>
                <p class="text-zinc-400 text-sm">Cortes realizados por Willder Carrillo.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                <!-- Corte 1 -->
                <div class="group bg-card border border-zinc-800 hover:border-zinc-600 rounded-2xl overflow-hidden transition">
                    <div class="aspect-[4/5] bg-zinc-900 overflow-hidden relative">
                        <img src="1000547615.jpg" alt="Corte Clásico / Fade Limpio" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.onerror=null; this.src='https://placehold.co/600x750/18181b/d4d4d8?text=Corte+Clasico+Fade';">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent p-4">
                            <span class="inline-block px-2.5 py-0.5 rounded-full bg-zinc-900/80 border border-zinc-700 text-[11px] text-gold font-medium mb-1">Clásico · $4</span>
                            <h4 class="text-white font-semibold text-base">Corte Clásico / Fade Limpio</h4>
                        </div>
                    </div>
                </div>

                <!-- Corte 2 -->
                <div class="group bg-card border border-zinc-800 hover:border-zinc-600 rounded-2xl overflow-hidden transition">
                    <div class="aspect-[4/5] bg-zinc-900 overflow-hidden relative">
                        <img src="1000541609.webp" alt="Diseño de Estrella" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.onerror=null; this.src='https://placehold.co/600x750/18181b/d4d4d8?text=Diseno+de+Estrella';">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent p-4">
                            <span class="inline-block px-2.5 py-0.5 rounded-full bg-zinc-900/80 border border-zinc-700 text-[11px] text-gold font-medium mb-1">Premium · $5</span>
                            <h4 class="text-white font-semibold text-base">Diseño de Estrella</h4>
                        </div>
                    </div>
                </div>

                <!-- Corte 3 -->
                <div class="group bg-card border border-zinc-800 hover:border-zinc-600 rounded-2xl overflow-hidden transition">
                    <div class="aspect-[4/5] bg-zinc-900 overflow-hidden relative">
                        <img src="1000541613.webp" alt="Fade con Doble Raya" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" onerror="this.onerror=null; this.src='https://placehold.co/600x750/18181b/d4d4d8?text=Fade+Doble+Raya';">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent p-4">
                            <span class="inline-block px-2.5 py-0.5 rounded-full bg-zinc-900/80 border border-zinc-700 text-[11px] text-gold font-medium mb-1">Premium · $5</span>
                            <h4 class="text-white font-semibold text-base">Fade con Doble Raya</h4>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SERVICIOS -->
        <section class="mb-12">
            <div class="mb-6">
                <p class="text-xs uppercase tracking-widest text-gold font-semibold mb-1">Tarifas</p>
                <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white">Nuestros Servicios</h3>
            </div>
            <div id="clientServicesGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                <!-- Dinámico -->
            </div>
        </section>

        <!-- FORMULARIO DE RESERVA -->
        <section id="bookingSection" class="scroll-mt-24">
            <div class="bg-card border border-zinc-800/80 rounded-3xl p-5 sm:p-8 luxury-glow">
                <div class="border-b border-zinc-800 pb-5 mb-6">
                    <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white">Agenda tu Cita</h3>
                    <p class="text-zinc-400 text-sm mt-1">Atención de Lunes a Sábado de 8:00 a.m. a 6:00 p.m. (Domingos cerrado).</p>
                </div>

                <form id="bookingForm" class="space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Selecciona tu servicio *</label>
                            <select id="bookService" required onchange="updateBookingSummary()" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white outline-none transition">
                                <!-- Dinámico -->
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Barbero</label>
                            <input type="text" value="Willder Carrillo" readonly class="w-full bg-zinc-900/60 border border-zinc-800 rounded-xl px-4 py-3 text-sm text-zinc-300 outline-none cursor-default">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Fecha de la cita *</label>
                            <input type="date" id="bookDate" required onchange="renderAvailableSlots()" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white outline-none transition [color-scheme:dark]">
                            <p id="dateClosedWarning" class="hidden text-xs text-red-400 mt-2 flex items-center gap-1.5">
                                <i data-lucide="alert-circle" class="w-4 h-4 shrink-0"></i>
                                Los domingos estamos cerrados. Por favor selecciona de Lunes a Sábado.
                            </p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Hora disponible *</label>
                            <div id="timeSlotsContainer" class="grid grid-cols-3 sm:grid-cols-4 gap-2 max-h-48 overflow-y-auto pr-1">
                                <!-- Botones de hora -->
                            </div>
                            <input type="hidden" id="bookTime" required>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 pt-3 border-t border-zinc-800/80">
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Tu nombre completo *</label>
                            <input type="text" id="bookName" required placeholder="Ej: Carlos Pérez" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white placeholder-zinc-600 outline-none transition">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-zinc-300 mb-2">Tu teléfono / WhatsApp *</label>
                            <input type="tel" id="bookPhone" required placeholder="Ej: 0412-1234567" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white placeholder-zinc-600 outline-none transition">
                        </div>
                    </div>

                    <!-- Métodos de Pago -->
                    <div class="pt-4 border-t border-zinc-800/80">
                        <h4 class="text-xs font-semibold text-gold uppercase tracking-wider mb-3 flex items-center gap-2">
                            <i data-lucide="credit-card" class="w-4 h-4"></i>
                            Método de Pago
                        </h4>
                        <div class="grid grid-cols-3 gap-3 mb-4">
                            <label class="cursor-pointer">
                                <input type="radio" name="paymentMethod" value="Pago Móvil" checked onchange="renderPaymentDetails()" class="peer sr-only">
                                <div class="p-3 rounded-xl border border-zinc-700 bg-obsidian text-center text-xs sm:text-sm font-medium text-zinc-300 peer-checked:border-gold peer-checked:bg-gold/10 peer-checked:text-gold transition">Pago Móvil</div>
                            </label>
                            <label class="cursor-pointer">
                                <input type="radio" name="paymentMethod" value="Transferencia" onchange="renderPaymentDetails()" class="peer sr-only">
                                <div class="p-3 rounded-xl border border-zinc-700 bg-obsidian text-center text-xs sm:text-sm font-medium text-zinc-300 peer-checked:border-gold peer-checked:bg-gold/10 peer-checked:text-gold transition">Transferencia</div>
                            </label>
                            <label class="cursor-pointer">
                                <input type="radio" name="paymentMethod" value="Efectivo" onchange="renderPaymentDetails()" class="peer sr-only">
                                <div class="p-3 rounded-xl border border-zinc-700 bg-obsidian text-center text-xs sm:text-sm font-medium text-zinc-300 peer-checked:border-gold peer-checked:bg-gold/10 peer-checked:text-gold transition">Efectivo</div>
                            </label>
                        </div>

                        <div class="bg-obsidian border border-zinc-800 rounded-xl p-4 mb-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div id="paymentDetailsText" class="text-sm text-zinc-300"></div>
                            <button type="button" id="btnCopyBank" onclick="copyTextFromElement('paymentDetailsText', 'Datos bancarios copiados')" class="px-3 py-2 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-xs font-medium text-white flex items-center gap-1.5 w-fit shrink-0 transition">
                                <i data-lucide="copy" class="w-3.5 h-3.5 text-gold"></i> Copiar datos
                            </button>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div id="referenceGroup">
                                <label class="block text-sm font-medium text-zinc-300 mb-2">N° de Referencia</label>
                                <input type="text" id="bookReference" placeholder="Ej: últimos 4 dígitos" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white placeholder-zinc-600 outline-none transition">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-zinc-300 mb-2">Notas (opcional)</label>
                                <input type="text" id="bookNotes" placeholder="Ej: Fade bajo, diseño, etc." class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-sm text-white placeholder-zinc-600 outline-none transition">
                            </div>
                        </div>
                    </div>

                    <div class="pt-5 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between gap-4">
                        <div class="text-center sm:text-left">
                            <p class="text-xs text-zinc-400">Total del servicio</p>
                            <p id="bookingTotalPrice" class="text-3xl font-bold gold-gradient-text">$4.00</p>
                        </div>
                        <button type="submit" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-white hover:bg-zinc-200 text-black font-bold text-sm uppercase tracking-wider flex items-center justify-center gap-2 transition shadow-lg">
                            <i data-lucide="check-circle" class="w-4 h-4"></i>
                            Confirmar Cita
                        </button>
                    </div>
                </form>
            </div>
        </section>
    </main>

    <!-- ==================== VISTA: PANEL DE WILLDER CARRILLO ==================== -->
    <main id="barberView" class="hidden flex-1 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 fade-in">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between mb-6 gap-4">
            <div>
                <h2 class="font-serif text-2xl sm:text-3xl font-bold silver-gradient-text">Panel de Willder Carrillo</h2>
                <p class="text-zinc-400 text-sm">Gestiona citas, horarios bloqueados, precios, datos de pago y tu mensaje de WhatsApp.</p>
            </div>
            <button onclick="switchView('client')" class="text-sm px-4 py-2 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700 text-zinc-200 flex items-center gap-2 w-fit transition">
                <i data-lucide="arrow-left" class="w-4 h-4 text-gold"></i> Volver a la Página
            </button>
        </div>

        <!-- Métricas -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
            <div class="bg-card border border-zinc-800 rounded-2xl p-5 flex items-center justify-between">
                <div>
                    <p class="text-xs text-zinc-400 uppercase tracking-wider mb-1">Citas de hoy</p>
                    <p id="metricTodayCount" class="text-3xl font-bold text-white">0</p>
                </div>
                <i data-lucide="calendar" class="w-8 h-8 text-zinc-500"></i>
            </div>
            <div class="bg-card border border-zinc-800 rounded-2xl p-5 flex items-center justify-between">
                <div>
                    <p class="text-xs text-zinc-400 uppercase tracking-wider mb-1">Pendientes</p>
                    <p id="metricPendingCount" class="text-3xl font-bold text-amber-400">0</p>
                </div>
                <i data-lucide="clock" class="w-8 h-8 text-amber-400/70"></i>
            </div>
            <div class="bg-card border border-zinc-800 rounded-2xl p-5 flex items-center justify-between">
                <div>
                    <p class="text-xs text-zinc-400 uppercase tracking-wider mb-1">Ingresos</p>
                    <p id="metricRevenue" class="text-3xl font-bold gold-gradient-text">$0</p>
                </div>
                <i data-lucide="dollar-sign" class="w-8 h-8 text-gold/70"></i>
            </div>
        </div>

        <!-- Tabs -->
        <div class="flex overflow-x-auto gap-2 border-b border-zinc-800 mb-6">
            <button onclick="switchBarberTab('appointments')" id="tabBtn-appointments" class="barber-tab px-4 py-2.5 text-sm font-medium border-b-2 border-gold text-gold whitespace-nowrap">Citas Reservadas</button>
            <button onclick="switchBarberTab('schedule')" id="tabBtn-schedule" class="barber-tab px-4 py-2.5 text-sm font-medium border-b-2 border-transparent text-zinc-400 hover:text-white whitespace-nowrap">Horarios y Bloqueos</button>
            <button onclick="switchBarberTab('settings')" id="tabBtn-settings" class="barber-tab px-4 py-2.5 text-sm font-medium border-b-2 border-transparent text-zinc-400 hover:text-white whitespace-nowrap">Servicios, Pagos y WhatsApp</button>
        </div>

        <!-- TAB 1: CITAS -->
        <div id="tab-appointments" class="barber-tab-content fade-in">
            <div id="barberAppointmentsList" class="space-y-3"></div>
        </div>

        <!-- TAB 2: HORARIOS Y BLOQUEOS -->
        <div id="tab-schedule" class="barber-tab-content hidden fade-in">
            <div class="bg-card border border-zinc-800 rounded-2xl p-6 space-y-5">
                <h3 class="text-lg font-serif font-bold text-white">Bloquear / Desbloquear Horas</h3>
                <p class="text-xs text-zinc-400">Horario base: Lunes a Sábado de 8:00 a.m. a 6:00 p.m. (Domingos siempre cerrados).</p>
                <div class="flex flex-wrap gap-3 items-center">
                    <input type="date" id="blockDate" class="bg-obsidian border border-zinc-700 rounded-xl px-3 py-2 text-sm text-white [color-scheme:dark]">
                    <input type="time" id="blockTime" class="bg-obsidian border border-zinc-700 rounded-xl px-3 py-2 text-sm text-white [color-scheme:dark]">
                    <button type="button" onclick="addBlockedSlot()" class="px-4 py-2 rounded-xl bg-white text-black font-semibold text-xs hover:bg-zinc-200 transition">Bloquear Hora</button>
                </div>
                <div id="blockedSlotsList" class="flex flex-wrap gap-2 pt-2"></div>
            </div>
        </div>

        <!-- TAB 3: SERVICIOS, PAGOS Y MENSAJE WHATSAPP -->
        <div id="tab-settings" class="barber-tab-content hidden fade-in space-y-6">
            <!-- Mensaje listo para clientes -->
            <div class="bg-card border border-emerald-500/30 rounded-2xl p-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-3">
                    <div>
                        <h3 class="text-lg font-serif font-bold text-white">Mensaje Personalizado de WhatsApp</h3>
                        <p class="text-xs text-zinc-400">Cópialo y envíaselo a cualquier cliente que te escriba para agendar.</p>
                    </div>
                    <button onclick="copyShareMessage()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold flex items-center gap-1.5 w-fit transition">
                        <i data-lucide="copy" class="w-3.5 h-3.5"></i> Copiar Mensaje
                    </button>
                </div>
                <textarea id="shareMessageBox" rows="7" class="w-full bg-obsidian border border-zinc-800 rounded-xl p-3 text-xs text-zinc-200 leading-relaxed outline-none"></textarea>
            </div>

            <!-- Configuración General y Pagos -->
            <form id="settingsForm" class="bg-card border border-zinc-800 rounded-2xl p-6 space-y-5">
                <h3 class="text-lg font-serif font-bold text-white">Configuración de WC Barber Shop</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Número de WhatsApp (sin + ni espacios)</label>
                        <input type="text" id="cfgWhatsapp" required class="w-full bg-obsidian border border-zinc-700 rounded-xl px-3 py-2.5 text-sm text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">PIN de acceso al Panel</label>
                        <input type="text" id="cfgAdminPin" required maxlength="8" class="w-full bg-obsidian border border-zinc-700 rounded-xl px-3 py-2.5 text-sm text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Datos de Pago Móvil</label>
                        <textarea id="cfgPagoMovil" rows="2" class="w-full bg-obsidian border border-zinc-700 rounded-xl px-3 py-2.5 text-sm text-white"></textarea>
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Datos de Transferencia</label>
                        <textarea id="cfgTransferencia" rows="2" class="w-full bg-obsidian border border-zinc-700 rounded-xl px-3 py-2.5 text-sm text-white"></textarea>
                    </div>
                </div>
                <button type="submit" class="px-6 py-2.5 rounded-xl bg-gold hover:bg-gold-light text-black font-bold text-sm transition">Guardar Datos</button>
            </form>

            <!-- Editor de Servicios -->
            <div class="bg-card border border-zinc-800 rounded-2xl p-6">
                <h3 class="text-lg font-serif font-bold text-white mb-4">Editar Servicios y Precios</h3>
                <div id="barberServicesList" class="space-y-3"></div>
            </div>
        </div>
    </main>

    <!-- ==================== MODALES ==================== -->
    <!-- Confirmación -->
    <div id="confirmationModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-card border border-zinc-700 rounded-2xl max-w-md w-full p-6 text-center shadow-2xl fade-in">
            <div class="w-12 h-12 rounded-full bg-emerald-500/15 border border-emerald-500/40 text-emerald-400 flex items-center justify-center mx-auto mb-3">
                <i data-lucide="check" class="w-6 h-6"></i>
            </div>
            <h3 class="font-serif text-2xl font-bold text-white mb-1">¡Cita Agendada!</h3>
            <p class="text-xs text-zinc-400 mb-4">Guarda tu código para consultar o modificar tu cita.</p>
            <div class="bg-obsidian border border-zinc-800 rounded-xl p-4 mb-5">
                <p class="text-[11px] uppercase text-zinc-500 tracking-wider">Código de Reserva</p>
                <p id="confirmCode" class="text-2xl font-mono font-bold gold-gradient-text tracking-widest mt-1">WC-0000</p>
                <div id="confirmDetails" class="text-xs text-zinc-300 mt-3 pt-3 border-t border-zinc-800 space-y-1 text-left"></div>
            </div>
            <a id="confirmWhatsappBtn" href="#" target="_blank" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm flex items-center justify-center gap-2 mb-2 transition">
                <i data-lucide="message-circle" class="w-4 h-4"></i> Enviar a WhatsApp de Willder
            </a>
            <button onclick="closeModal('confirmationModal')" class="w-full py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-200 text-sm transition">Cerrar</button>
        </div>
    </div>

    <!-- Consultar / Modificar Cita -->
    <div id="modifyModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-card border border-zinc-700 rounded-2xl max-w-md w-full p-6 shadow-2xl fade-in">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-serif text-xl font-bold text-white">Mi Cita</h3>
                <button onclick="closeModal('modifyModal')" class="text-zinc-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div class="flex gap-2 mb-4">
                <input type="text" id="lookupInput" placeholder="Código (WC-1234) o Teléfono" class="flex-1 bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-3 py-2 text-sm text-white outline-none">
                <button onclick="lookupAppointment()" class="px-4 py-2 rounded-xl bg-white text-black font-semibold text-sm">Buscar</button>
            </div>
            <div id="lookupResult" class="hidden space-y-3"></div>
            <p id="lookupEmpty" class="hidden text-center text-xs text-zinc-400 py-3">No se encontró ninguna cita con ese código o teléfono.</p>
        </div>
    </div>

    <!-- Login PIN Barbero -->
    <div id="pinModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-card border border-zinc-700 rounded-2xl max-w-sm w-full p-6 text-center shadow-2xl fade-in">
            <i data-lucide="lock" class="w-8 h-8 text-gold mx-auto mb-3"></i>
            <h3 class="font-serif text-xl font-bold text-white mb-1">Panel de Willder Carrillo</h3>
            <p class="text-xs text-zinc-400 mb-4">Ingresa tu PIN de seguridad (por defecto: <span class="text-gold font-mono">1234</span>).</p>
            <input type="password" id="pinInput" inputmode="numeric" placeholder="••••" class="w-full bg-obsidian border border-zinc-700 focus:border-gold rounded-xl px-4 py-3 text-center text-lg tracking-widest text-white outline-none mb-3">
            <p id="pinError" class="hidden text-xs text-red-400 mb-3">PIN incorrecto.</p>
            <div class="flex gap-2">
                <button onclick="closeModal('pinModal')" class="flex-1 py-2.5 rounded-xl bg-zinc-800 text-zinc-200 text-sm">Cancelar</button>
                <button onclick="verifyAdminPin()" class="flex-1 py-2.5 rounded-xl bg-gold text-black font-semibold text-sm">Entrar</button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="border-t border-zinc-900 py-6 text-center text-xs text-zinc-500 mt-auto">
        <p>&copy; <span id="footerYear">2026</span> WC Barber Shop · Willder Carrillo</p>
    </footer>

    <!-- ==================== LÓGICA JAVASCRIPT ==================== -->
    <script>
        const STORAGE_KEY = 'wc_barber_shop_v1';

        const defaultState = {
            settings: {
                shopName: "WC Barber Shop",
                barberName: "Willder Carrillo",
                whatsapp: "584122699840",
                openTime: "08:00",
                closeTime: "18:00",
                interval: 60,
                blockedSlots: [],
                pagoMovil: "Banco de Venezuela (0102) · Telf: 0412-2699840 · CI: Coloca tu cédula",
                transferencia: "Coloca aquí tu Banco, N° de cuenta y CI",
                adminPin: "1234"
            },
            services: [
                { id: "svc-clasico", name: "Corte Clásico", price: 4, desc: "Incluye únicamente corte clásico / fade limpio." },
                { id: "svc-premium", name: "Servicio Premium", price: 5, desc: "Incluye corte, ceja, raya y barba." }
            ],
            appointments: []
        };

        let state = JSON.parse(JSON.stringify(defaultState));
        let selectedTime = '';
        let currentMainView = 'client';

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    state.settings = { ...defaultState.settings, ...(parsed.settings || {}) };
                    state.services = Array.isArray(parsed.services) && parsed.services.length ? parsed.services : defaultState.services;
                    state.appointments = Array.isArray(parsed.appointments) ? parsed.appointments : [];
                }
            } catch (e) { console.warn(e); }
        }

        function saveState() {
            try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) { console.warn(e); }
        }

        function getTodayStr() {
            const d = new Date();
            const offset = d.getTimezoneOffset() * 60000;
            return new Date(d.getTime() - offset).toISOString().split('T')[0];
        }

        function formatTime12(time24) {
            if (!time24) return '';
            const [h, m] = time24.split(':').map(Number);
            const suffix = h >= 12 ? 'PM' : 'AM';
            const h12 = h % 12 || 12;
            return `${h12}:${String(m).padStart(2, '0')} ${suffix}`;
        }

        function showToast(msg, type = 'success') {
            const c = document.getElementById('toastContainer');
            const el = document.createElement('div');
            const cls = type === 'error' ? 'bg-red-950/95 border-red-700 text-red-200' : 'bg-zinc-900/95 border-gold/50 text-gold-light';
            el.className = `pointer-events-auto border rounded-xl px-4 py-3 text-sm shadow-xl fade-in ${cls}`;
            el.textContent = msg;
            c.appendChild(el);
            setTimeout(() => el.remove(), 3500);
        }

        function renderShareMessage() {
            const pageUrl = window.location.href.startsWith('http') ? window.location.href : '[PEGA-AQUI-TU-LINK]';
            const msg = `✂️ *¡Bienvenido a WC Barber Shop!* 💈\n` +
                `Atendido por *Willder Carrillo*\n\n` +
                `📅 *Horario:* Lunes a Sábado (8:00 a.m. - 6:00 p.m.)\n` +
                `🚫 *Domingos:* Cerrado\n\n` +
                `💵 *Servicios:*\n` +
                `• Corte Clásico (Fade): *$4*\n` +
                `• Servicio Premium (Corte, ceja, raya y barba): *$5*\n\n` +
                `📲 *Agenda tu cita aquí:*\n${pageUrl}\n\n` +
                `¡Te esperamos para que salgas con el mejor estilo!`;
            const box = document.getElementById('shareMessageBox');
            if (box) box.value = msg;
        }

        window.copyShareMessage = () => {
            const box = document.getElementById('shareMessageBox');
            box.select();
            document.execCommand('copy');
            showToast('Mensaje de WhatsApp copiado');
        };

        window.copyTextFromElement = (id, toastMsg) => {
            const text = document.getElementById(id).innerText;
            const ta = document.createElement('textarea');
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast(toastMsg);
        };

        function generateSlots() {
            const slots = [];
            for (let h = 8; h < 18; h++) {
                slots.push(`${String(h).padStart(2, '0')}:00`);
            }
            return slots;
        }

        function renderAll() {
            // Servicios Cliente
            const grid = document.getElementById('clientServicesGrid');
            grid.innerHTML = state.services.map(s => `
                <div onclick="selectService('${s.id}')" class="cursor-pointer bg-card hover:bg-cardHover border border-zinc-800 hover:border-gold/50 rounded-2xl p-6 transition flex flex-col justify-between">
                    <div>
                        <div class="flex items-start justify-between gap-3 mb-2">
                            <h4 class="font-serif text-xl font-bold text-white">${s.name}</h4>
                            <span class="text-2xl font-bold gold-gradient-text shrink-0">$${s.price}</span>
                        </div>
                        <p class="text-zinc-400 text-sm">${s.desc}</p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-zinc-800/80 flex items-center justify-between text-xs text-zinc-300">
                        <span>Willder Carrillo</span>
                        <span class="text-gold font-semibold">Reservar &rarr;</span>
                    </div>
                </div>
            `).join('');

            // Select de Servicios
            const sel = document.getElementById('bookService');
            const prev = sel.value;
            sel.innerHTML = state.services.map(s => `<option value="${s.id}">${s.name} - $${s.price}</option>`).join('');
            if (prev && state.services.some(x => x.id === prev)) sel.value = prev;

            updateBookingSummary();
            renderPaymentDetails();
            renderAvailableSlots();
            renderBarberPanel();
            renderShareMessage();
            lucide.createIcons();
        }

        window.selectService = (id) => {
            document.getElementById('bookService').value = id;
            updateBookingSummary();
            document.getElementById('bookingSection').scrollIntoView({ behavior: 'smooth' });
        };

        window.updateBookingSummary = () => {
            const id = document.getElementById('bookService').value;
            const svc = state.services.find(s => s.id === id);
            document.getElementById('bookingTotalPrice').textContent = svc ? `$${Number(svc.price).toFixed(2)}` : '$0.00';
        };

        window.renderPaymentDetails = () => {
            const method = document.querySelector('input[name="paymentMethod"]:checked')?.value;
            const box = document.getElementById('paymentDetailsText');
            const refGroup = document.getElementById('referenceGroup');
            const btnCopy = document.getElementById('btnCopyBank');

            if (method === 'Pago Móvil') {
                box.innerHTML = `<p class="text-gold font-semibold text-xs mb-1">Pago Móvil:</p><p>${state.settings.pagoMovil}</p>`;
                refGroup.classList.remove('hidden'); btnCopy.classList.remove('hidden');
            } else if (method === 'Transferencia') {
                box.innerHTML = `<p class="text-gold font-semibold text-xs mb-1">Transferencia:</p><p>${state.settings.transferencia}</p>`;
                refGroup.classList.remove('hidden'); btnCopy.classList.remove('hidden');
            } else {
                box.innerHTML = `<p class="text-gold font-semibold text-xs mb-1">Efectivo:</p><p>Pagas directamente a Willder Carrillo al llegar a tu cita.</p>`;
                refGroup.classList.add('hidden'); btnCopy.classList.add('hidden');
            }
        };

        window.renderAvailableSlots = () => {
            const input = document.getElementById('bookDate');
            if (!input.value) input.value = getTodayStr();
            input.min = getTodayStr();

            const dateStr = input.value;
            const day = new Date(dateStr + 'T12:00:00').getDay(); // 0 = Domingo
            const warn = document.getElementById('dateClosedWarning');
            const container = document.getElementById('timeSlotsContainer');

            if (day === 0) {
                warn.classList.remove('hidden');
                container.innerHTML = `<p class="col-span-full text-xs text-red-400/80 py-2">Domingo cerrado.</p>`;
                document.getElementById('bookTime').value = '';
                selectedTime = '';
                return;
            }
            warn.classList.add('hidden');

            const booked = state.appointments.filter(a => a.date === dateStr && a.status !== 'Cancelada').map(a => a.time);
            const blocked = (state.settings.blockedSlots || []).filter(b => b.startsWith(dateStr + '|')).map(b => b.split('|')[1]);

            container.innerHTML = generateSlots().map(t => {
                const occ = booked.includes(t) || blocked.includes(t);
                const sel = selectedTime === t && !occ;
                if (occ) return `<button type="button" disabled class="py-2 rounded-lg border border-zinc-800 bg-zinc-900/50 text-zinc-600 text-xs line-through cursor-not-allowed">${formatTime12(t)}</button>`;
                return `<button type="button" onclick="pickTime('${t}')" class="py-2 rounded-lg border text-xs font-medium transition ${sel ? 'bg-gold text-black border-gold font-bold' : 'bg-obsidian border-zinc-700 text-zinc-200 hover:border-gold'}">${formatTime12(t)}</button>`;
            }).join('');
        };

        window.pickTime = (t) => {
            selectedTime = t;
            document.getElementById('bookTime').value = t;
            renderAvailableSlots();
        };

        // Guardar Reserva
        document.getElementById('bookingForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const dateVal = document.getElementById('bookDate').value;
            if (new Date(dateVal + 'T12:00:00').getDay() === 0) {
                showToast('Los domingos estamos cerrados. Elige de Lunes a Sábado.', 'error');
                return;
            }
            const timeVal = document.getElementById('bookTime').value;
            if (!timeVal) {
                showToast('Por favor selecciona una hora disponible.', 'error');
                return;
            }

            const svc = state.services.find(s => s.id === document.getElementById('bookService').value);
            const method = document.querySelector('input[name="paymentMethod"]:checked').value;
            const appt = {
                id: 'id-' + Date.now(),
                code: 'WC-' + Math.floor(1000 + Math.random() * 9000),
                name: document.getElementById('bookName').value.trim(),
                phone: document.getElementById('bookPhone').value.trim(),
                serviceName: svc.name,
                price: Number(svc.price),
                date: dateVal,
                time: timeVal,
                paymentMethod: method,
                reference: document.getElementById('bookReference').value.trim() || (method === 'Efectivo' ? 'En el local' : 'Sin ref.'),
                notes: document.getElementById('bookNotes').value.trim(),
                status: 'Pendiente'
            };

            state.appointments.push(appt);
            saveState();

            document.getElementById('confirmCode').textContent = appt.code;
            document.getElementById('confirmDetails').innerHTML = `
                <p><strong>Cliente:</strong> ${appt.name}</p>
                <p><strong>Servicio:</strong> ${appt.serviceName} ($${appt.price})</p>
                <p><strong>Fecha:</strong> ${appt.date} a las ${formatTime12(appt.time)}</p>
                <p><strong>Pago:</strong> ${appt.paymentMethod} (${appt.reference})</p>
            `;

            const waText = `¡Hola *Willder Carrillo*! Acabo de agendar en *WC Barber Shop*:%0A%0A` +
                `🔖 *Código:* ${appt.code}%0A` +
                `👤 *Cliente:* ${encodeURIComponent(appt.name)}%0A` +
                `📱 *Teléfono:* ${encodeURIComponent(appt.phone)}%0A` +
                `✂️ *Servicio:* ${encodeURIComponent(appt.serviceName)} ($${appt.price})%0A` +
                `📅 *Fecha:* ${appt.date}%0A` +
                `⏰ *Hora:* ${formatTime12(appt.time)}%0A` +
                `💳 *Pago:* ${encodeURIComponent(appt.paymentMethod)} - Ref: ${encodeURIComponent(appt.reference)}` +
                (appt.notes ? `%0A📝 *Nota:* ${encodeURIComponent(appt.notes)}` : '');

            document.getElementById('confirmWhatsappBtn').href = `https://wa.me/${state.settings.whatsapp.replace(/\D/g, '')}?text=${waText}`;
            document.getElementById('confirmationModal').classList.remove('hidden');

            selectedTime = '';
            document.getElementById('bookTime').value = '';
            document.getElementById('bookReference').value = '';
            document.getElementById('bookNotes').value = '';
            renderAll();
        });

        // Mi Cita (Cliente)
        window.openModifyModal = () => {
            document.getElementById('modifyModal').classList.remove('hidden');
            document.getElementById('lookupResult').classList.add('hidden');
            document.getElementById('lookupEmpty').classList.add('hidden');
            document.getElementById('lookupInput').value = '';
        };

        window.lookupAppointment = () => {
            const q = document.getElementById('lookupInput').value.trim().toLowerCase();
            if (!q) return;
            const a = state.appointments.find(x => x.code.toLowerCase() === q || x.phone.toLowerCase().includes(q));
            const res = document.getElementById('lookupResult');
            const empty = document.getElementById('lookupEmpty');
            if (!a) {
                res.classList.add('hidden'); empty.classList.remove('hidden'); return;
            }
            empty.classList.add('hidden'); res.classList.remove('hidden');
            res.innerHTML = `
                <div class="bg-obsidian border border-zinc-800 rounded-xl p-4 text-sm space-y-1">
                    <div class="flex justify-between"><span class="font-mono text-gold font-bold">${a.code}</span><span class="text-xs px-2 py-0.5 rounded-full bg-zinc-800">${a.status}</span></div>
                    <p class="font-semibold text-white">${a.serviceName} ($${a.price})</p>
                    <p class="text-xs text-zinc-400">${a.date} · ${formatTime12(a.time)}</p>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <input type="date" id="modDate" value="${a.date}" min="${getTodayStr()}" class="bg-obsidian border border-zinc-700 rounded-lg px-2 py-2 text-xs text-white [color-scheme:dark]">
                    <input type="time" id="modTime" value="${a.time}" class="bg-obsidian border border-zinc-700 rounded-lg px-2 py-2 text-xs text-white [color-scheme:dark]">
                </div>
                <div class="flex gap-2">
                    <button onclick="updateClientAppt('${a.id}')" class="flex-1 py-2 rounded-xl bg-white text-black font-semibold text-xs">Cambiar Hora</button>
                    <button onclick="cancelClientAppt('${a.id}')" class="px-4 py-2 rounded-xl bg-red-950 border border-red-800 text-red-300 font-semibold text-xs">Cancelar</button>
                </div>
            `;
        };

        window.updateClientAppt = (id) => {
            const nd = document.getElementById('modDate').value;
            const nt = document.getElementById('modTime').value;
            if (!nd || !nt) return;
            if (new Date(nd + 'T12:00:00').getDay() === 0) {
                showToast('Los domingos estamos cerrados.', 'error'); return;
            }
            const a = state.appointments.find(x => x.id === id);
            if (a) { a.date = nd; a.time = nt; saveState(); renderAll(); }
            closeModal('modifyModal');
            showToast('Cita modificada con éxito');
        };

        window.cancelClientAppt = (id) => {
            const a = state.appointments.find(x => x.id === id);
            if (a) { a.status = 'Cancelada'; saveState(); renderAll(); }
            closeModal('modifyModal');
            showToast('Cita cancelada', 'error');
        };

        // Panel Admin
        function renderBarberPanel() {
            const today = getTodayStr();
            document.getElementById('metricTodayCount').textContent = state.appointments.filter(a => a.date === today && a.status !== 'Cancelada').length;
            document.getElementById('metricPendingCount').textContent = state.appointments.filter(a => a.status === 'Pendiente').length;
            document.getElementById('metricRevenue').textContent = '$' + state.appointments.filter(a => a.status !== 'Cancelada').reduce((s, a) => s + Number(a.price || 0), 0);

            const listEl = document.getElementById('barberAppointmentsList');
            if (!state.appointments.length) {
                listEl.innerHTML = `<div class="bg-card border border-zinc-800 rounded-2xl p-6 text-center text-zinc-500 text-sm">Aún no hay citas registradas.</div>`;
            } else {
                listEl.innerHTML = [...state.appointments].reverse().map(a => `
                    <div class="bg-card border border-zinc-800 rounded-2xl p-4 flex flex-col md:flex-row md:items-center justify-between gap-3">
                        <div class="text-sm space-y-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="font-mono text-xs text-gold font-bold">${a.code}</span>
                                <span class="font-semibold text-white">${a.name}</span>
                                <span class="text-[11px] px-2 py-0.5 rounded-full bg-zinc-800 text-zinc-300">${a.status}</span>
                            </div>
                            <p class="text-xs text-zinc-300">${a.serviceName} ($${a.price}) · ${a.date} · ${formatTime12(a.time)}</p>
                            <p class="text-xs text-zinc-500">Tel: ${a.phone} · Pago: ${a.paymentMethod} (${a.reference})</p>
                        </div>
                        <div class="flex flex-wrap gap-2">
                            ${a.status === 'Pendiente' ? `<button onclick="setApptStatus('${a.id}','Confirmada')" class="px-3 py-1.5 rounded-lg bg-emerald-600/20 text-emerald-300 border border-emerald-500/40 text-xs">Confirmar Pago</button>` : ''}
                            ${a.status === 'Confirmada' ? `<button onclick="setApptStatus('${a.id}','Completada')" class="px-3 py-1.5 rounded-lg bg-blue-600/20 text-blue-300 border border-blue-500/40 text-xs">Completar</button>` : ''}
                            <button onclick="setApptStatus('${a.id}','Cancelada')" class="px-3 py-1.5 rounded-lg bg-red-950/60 text-red-300 text-xs">Cancelar</button>
                        </div>
                    </div>
                `).join('');
            }

            // Bloqueos
            const bl = state.settings.blockedSlots || [];
            document.getElementById('blockedSlotsList').innerHTML = bl.map((b, i) => {
                const [d, t] = b.split('|');
                return `<span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-zinc-800 text-xs text-zinc-200">${d} ${formatTime12(t)} <button onclick="removeBlocked(${i})" class="text-red-400">&times;</button></span>`;
            }).join('');

            // Config
            document.getElementById('cfgWhatsapp').value = state.settings.whatsapp;
            document.getElementById('cfgAdminPin').value = state.settings.adminPin;
            document.getElementById('cfgPagoMovil').value = state.settings.pagoMovil;
            document.getElementById('cfgTransferencia').value = state.settings.transferencia;

            // Servicios editables
            document.getElementById('barberServicesList').innerHTML = state.services.map((s, i) => `
                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center bg-obsidian p-3 rounded-xl border border-zinc-800">
                    <input type="text" value="${s.name}" onchange="editSvc(${i}, 'name', this.value)" class="sm:col-span-4 bg-card border border-zinc-700 rounded-lg px-2 py-1.5 text-xs text-white">
                    <input type="number" value="${s.price}" onchange="editSvc(${i}, 'price', Number(this.value))" class="sm:col-span-2 bg-card border border-zinc-700 rounded-lg px-2 py-1.5 text-xs text-gold font-bold">
                    <input type="text" value="${s.desc}" onchange="editSvc(${i}, 'desc', this.value)" class="sm:col-span-6 bg-card border border-zinc-700 rounded-lg px-2 py-1.5 text-xs text-zinc-300">
                </div>
            `).join('');
        }

        window.setApptStatus = (id, status) => {
            const a = state.appointments.find(x => x.id === id);
            if (a) { a.status = status; saveState(); renderAll(); showToast(`Cita marcada como ${status}`); }
        };

        window.editSvc = (i, key, val) => {
            state.services[i][key] = val;
            saveState(); renderAll(); showToast('Servicio actualizado');
        };

        window.addBlockedSlot = () => {
            const d = document.getElementById('blockDate').value;
            const t = document.getElementById('blockTime').value;
            if (!d || !t) return showToast('Elige fecha y hora', 'error');
            const k = `${d}|${t}`;
            if (!state.settings.blockedSlots.includes(k)) {
                state.settings.blockedSlots.push(k);
                saveState(); renderAll(); showToast('Hora bloqueada');
            }
        };

        window.removeBlocked = (i) => {
            state.settings.blockedSlots.splice(i, 1);
            saveState(); renderAll(); showToast('Hora desbloqueada');
        };

        document.getElementById('settingsForm').addEventListener('submit', (e) => {
            e.preventDefault();
            state.settings.whatsapp = document.getElementById('cfgWhatsapp').value.trim();
            state.settings.adminPin = document.getElementById('cfgAdminPin').value.trim() || '1234';
            state.settings.pagoMovil = document.getElementById('cfgPagoMovil').value.trim();
            state.settings.transferencia = document.getElementById('cfgTransferencia').value.trim();
            saveState(); renderAll(); showToast('Configuración guardada');
        });

        // Navegación
        window.switchView = (v) => {
            currentMainView = v;
            document.getElementById('clientView').classList.toggle('hidden', v !== 'client');
            document.getElementById('barberView').classList.toggle('hidden', v !== 'barber');
            document.getElementById('toggleViewText').textContent = v === 'client' ? 'Panel de Willder Carrillo' : 'Vista Cliente';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        window.toggleMainView = () => {
            if (currentMainView === 'client') {
                document.getElementById('pinInput').value = '';
                document.getElementById('pinError').classList.add('hidden');
                document.getElementById('pinModal').classList.remove('hidden');
            } else {
                switchView('client');
            }
        };

        window.verifyAdminPin = () => {
            if (document.getElementById('pinInput').value.trim() === (state.settings.adminPin || '1234')) {
                closeModal('pinModal'); switchView('barber');
            } else {
                document.getElementById('pinError').classList.remove('hidden');
            }
        };

        window.switchBarberTab = (t) => {
            document.querySelectorAll('.barber-tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`tab-${t}`).classList.remove('hidden');
            document.querySelectorAll('.barber-tab').forEach(b => {
                b.classList.remove('border-gold', 'text-gold');
                b.classList.add('border-transparent', 'text-zinc-400');
            });
            const active = document.getElementById(`tabBtn-${t}`);
            active.classList.add('border-gold', 'text-gold');
            active.classList.remove('border-transparent', 'text-zinc-400');
        };

        window.closeModal = (id) => document.getElementById(id).classList.add('hidden');

        // Inicio
        loadState();
        document.getElementById('footerYear').textContent = new Date().getFullYear();
        renderAll();
    </script>
</body>
</html>
