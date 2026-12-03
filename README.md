# Games2026
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Interaktif Pro - Arena Belajar &amp; Bermain</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Fredoka (Ramah Anak & Judul) & Plus Jakarta Sans (Teks) -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Mammoth.js untuk Impor Dokumen Microsoft Word (.docx) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>

    <style>
        :root {
            --font-display: 'Fredoka', cursive, sans-serif;
            --font-body: 'Plus Jakarta Sans', sans-serif;
        }

        body {
            font-family: var(--font-body);
            overflow-x: hidden;
            transition: background 0.4s ease, color 0.3s ease;
        }

        .font-display {
            font-family: var(--font-display);
        }

        /* 5 Tema Visual Utama */
        body.theme-kids {
            background: radial-gradient(circle at top left, #2563eb 0%, #7c3aed 50%, #db2777 100%);
            color: #ffffff;
        }
        body.theme-gameshow {
            background: radial-gradient(circle at top, #1e1b4b 0%, #0f172a 60%, #020617 100%);
            color: #ffffff;
        }
        body.theme-chalkboard {
            background: radial-gradient(circle at center, #1f4e3d 0%, #143328 75%, #0c2119 100%);
            color: #f8fafc;
        }
        body.theme-space {
            background: radial-gradient(ellipse at bottom, #1b2735 0%, #090a0f 100%);
            color: #f1f5f9;
        }
        body.theme-minimal {
            background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
            color: #0f172a;
        }

        /* Glassmorphism Panel */
        .glass-panel {
            background: rgba(255, 255, 255, 0.13);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.24);
            box-shadow: 0 12px 35px rgba(0, 0, 0, 0.2);
        }
        body.theme-minimal .glass-panel {
            background: rgba(255, 255, 255, 0.92);
            border: 1px solid rgba(15, 23, 42, 0.12);
            box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
        }

        /* Tombol Arcade Taktil */
        .btn-arcade {
            transition: transform 0.15s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.15s ease, filter 0.15s ease;
            box-shadow: 0 5px 0 rgba(0, 0, 0, 0.28);
        }
        .btn-arcade:hover:not(:disabled) {
            transform: translateY(-2px);
            filter: brightness(1.06);
        }
        .btn-arcade:active:not(:disabled) {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.28);
        }

        /* Kartu Balik 3D */
        .perspective-1000 {
            perspective: 1000px;
        }
        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }
        .flip-card.flipped .flip-card-inner {
            transform: rotateY(180deg);
        }
        .flip-card-front, .flip-card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 1.75rem;
        }
        .flip-card-back {
            transform: rotateY(180deg);
        }

        /* Animasi Kustom */
        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.92) translateY(10px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }
        .animate-pop {
            animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }

        @keyframes floatY {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-7px); }
        }
        .animate-float {
            animation: floatY 3.2s ease-in-out infinite;
        }

        @keyframes shakeX {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }
        .animate-shake {
            animation: shakeX 0.4s ease-in-out;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: rgba(0,0,0,0.12); border-radius: 99px; }
        ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.28); border-radius: 99px; }
    </style>
</head>
<body class="theme-kids min-h-screen flex flex-col justify-between selection:bg-amber-300 selection:text-slate-950">

    <!-- Canvas Konfeti Perayaan -->
    <canvas id="confetti-canvas" class="fixed inset-0 pointer-events-none z-50"></canvas>

    <!-- Toast Notifikasi -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- ===================================================================== -->
    <!-- HEADER & NAVIGASI UTAMA                                               -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 glass-panel border-b border-white/20 px-4 py-3">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <!-- Kiri: Logo, Judul Kuis Interaktif & Lencana Peran -->
            <div class="flex items-center gap-3 min-w-0">
                <button onclick="app.goPortal()" title="Kembali ke Portal Awal"
                    class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-300 to-orange-500 text-slate-950 flex items-center justify-center text-xl shadow-lg hover:scale-105 transition shrink-0">
                    <i class="fa-solid fa-gamepad"></i>
                </button>

                <div class="min-w-0">
                    <div class="flex items-center gap-2">
                        <h1 id="header-quiz-title" onclick="app.promptEditTitle()"
                            class="font-display text-lg sm:text-xl font-bold truncate max-w-[200px] sm:max-w-xs md:max-w-md">
                            Kuis Akuntansi Dasar &amp; Bisnis Digital
                        </h1>
                        <button id="btn-edit-title-icon" onclick="app.promptEditTitle()" title="Edit Judul Kuis"
                            class="hidden text-xs opacity-75 hover:opacity-100 p-1 rounded-lg bg-white/15">
                            <i class="fa-solid fa-pen"></i>
                        </button>
                    </div>

                    <div class="flex flex-wrap items-center gap-1.5 mt-0.5 text-[11px] font-bold">
                        <span id="header-question-count" class="px-2 py-0.5 rounded-full bg-white/15">
                            8 Soal
                        </span>
                        <span id="header-role-badge" class="px-2.5 py-0.5 rounded-full bg-amber-300 text-slate-950">
                            Portal Awal
                        </span>
                        <span id="header-sync-badge" class="hidden px-2.5 py-0.5 rounded-full bg-emerald-400/25 border border-emerald-300/40 text-emerald-200 items-center gap-1">
                            <i class="fa-solid fa-cloud-check"></i> Terhubung Guru
                        </span>
                    </div>
                </div>
            </div>

            <!-- Kanan: Kontrol Navigasi, Pemilih 5 Tema, Menu Guru, Peringkat & Audio -->
            <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                <button onclick="app.goPortal()" class="px-3 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5 transition" title="Ke Portal Awal">
                    <i class="fa-solid fa-house"></i>
                    <span class="hidden md:inline">Portal</span>
                </button>

                <!-- Pemilih 5 Tema -->
                <div class="relative">
                    <select id="theme-selector" onchange="app.setTheme(this.value)" title="Pilih Tema Tampilan"
                        class="appearance-none bg-white/15 hover:bg-white/25 border border-white/20 rounded-xl pl-3 pr-7 py-2 text-xs font-bold cursor-pointer focus:outline-none">
                        <option value="kids" class="text-slate-900">🎨 Ceria Anak</option>
                        <option value="gameshow" class="text-slate-900">🎪 TV Game Show</option>
                        <option value="chalkboard" class="text-slate-900">🏫 Papan Tulis</option>
                        <option value="space" class="text-slate-900">🚀 Luar Angkasa</option>
                        <option value="minimal" class="text-slate-900">☀️ Cerah Minimalis</option>
                    </select>
                    <i class="fa-solid fa-chevron-down text-[10px] absolute right-2.5 top-1/2 -translate-y-1/2 pointer-events-none opacity-80"></i>
                </div>

                <!-- Tombol Khusus Guru (Tersembunyi di Jendela Khusus Siswa / Belum Login) -->
                <div id="teacher-nav-controls" class="hidden flex-wrap items-center gap-1.5">
                    <button onclick="app.openEditor()" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold flex items-center gap-1.5 shadow">
                        <i class="fa-solid fa-pen-to-square"></i>
                        <span class="hidden sm:inline">Bank Soal</span>
                    </button>
                    <button onclick="app.openTeacherDashboard()" class="px-3 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-bold flex items-center gap-1.5 shadow">
                        <i class="fa-solid fa-chart-column"></i>
                        <span class="hidden sm:inline">Rekap Siswa</span>
                    </button>
                    <button onclick="app.openSettingsModal()" class="px-3 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-bold flex items-center gap-1.5 shadow">
                        <i class="fa-solid fa-gear"></i>
                        <span class="hidden lg:inline">Pengaturan</span>
                    </button>
                    <button onclick="app.openShareModal()" class="px-3 py-2 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 text-xs font-bold flex items-center gap-1.5 shadow">
                        <i class="fa-solid fa-share-nodes"></i>
                        <span class="hidden lg:inline">Bagikan</span>
                    </button>
                    <button onclick="app.logoutTeacher()" title="Keluar Sesi Guru" class="px-2.5 py-2 rounded-xl bg-rose-600/80 hover:bg-rose-500 text-white text-xs font-bold flex items-center gap-1">
                        <i class="fa-solid fa-right-from-bracket"></i>
                        <span class="hidden xl:inline">Keluar Guru</span>
                    </button>
                </div>

                <!-- Tombol Login Guru (Muncul jika belum login & tidak dikunci ke mode siswa) -->
                <button id="btn-header-login-guru" onclick="app.openAdminLoginModal('home')"
                    class="px-3 py-2 rounded-xl bg-indigo-600/85 hover:bg-indigo-500 text-white text-xs font-bold flex items-center gap-1.5 shadow">
                    <i class="fa-solid fa-lock"></i>
                    <span class="hidden sm:inline">Login Guru</span>
                </button>

                <!-- Tombol Peringkat -->
                <button id="btn-header-leaderboard" onclick="app.openLeaderboardModal()"
                    class="px-3 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5 transition" title="Papan Peringkat">
                    <i class="fa-solid fa-trophy text-amber-300"></i>
                    <span class="hidden md:inline">Peringkat</span>
                </button>

                <!-- Tombol Mute / Unmute Suara Efek Web Audio API -->
                <button id="btn-audio-toggle" onclick="app.toggleMute()" title="Suara Efek"
                    class="w-9 h-9 rounded-xl bg-white/15 hover:bg-white/25 flex items-center justify-center text-sm transition">
                    <i id="audio-icon" class="fa-solid fa-volume-high text-emerald-300"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- KONTEN DINAMIS UTAMA                                                  -->
    <!-- ===================================================================== -->
    <main id="app-main" class="flex-1 max-w-7xl w-full mx-auto px-4 py-6 sm:py-8 flex flex-col justify-center">
        <!-- Dirender oleh JavaScript -->
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER KREDIT                                                         -->
    <!-- ===================================================================== -->
    <footer class="glass-panel border-t border-white/15 py-3.5 px-4 text-center text-xs sm:text-sm font-semibold opacity-90">
        Dikembangkan oleh <span class="font-bold text-amber-300">Jovano Filep Kakalang, S.Ak</span>
    </footer>

    <!-- ===================================================================== -->
    <!-- MODAL 1: LOGIN ADMIN / GURU (Username: Admin, Password: admin123)     -->
    <!-- ===================================================================== -->
    <div id="modal-admin-login" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
        <div id="admin-login-box" class="bg-slate-900 border-2 border-indigo-400/50 text-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl animate-pop space-y-5">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-2xl bg-indigo-600 flex items-center justify-center text-2xl shadow-lg">
                        <i class="fa-solid fa-shield-halved text-amber-300"></i>
                    </div>
                    <div>
                        <h3 class="font-display text-xl font-bold">Login Admin / Guru</h3>
                        <p class="text-xs text-slate-400">Akses khusus pengelolaan soal &amp; rekap nilai</p>
                    </div>
                </div>
                <button onclick="app.closeModal('modal-admin-login')" class="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-sm">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form onsubmit="app.handleAdminLoginSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">Username</label>
                    <div class="relative">
                        <i class="fa-solid fa-user absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input type="text" id="admin-username" required autocomplete="username" placeholder="Masukkan username"
                            class="w-full pl-10 pr-4 py-3 rounded-2xl bg-slate-800 border border-slate-700 focus:outline-none focus:border-amber-300 text-sm font-bold">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">Password</label>
                    <div class="relative">
                        <i class="fa-solid fa-key absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input type="password" id="admin-password" required autocomplete="current-password" placeholder="Masukkan password"
                            class="w-full pl-10 pr-11 py-3 rounded-2xl bg-slate-800 border border-slate-700 focus:outline-none focus:border-amber-300 text-sm font-bold">
                        <button type="button" onclick="app.toggleAdminPasswordVisibility()"
                            class="absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white text-sm" title="Lihat/Sembunyikan Password">
                            <i id="admin-pass-eye" class="fa-solid fa-eye"></i>
                        </button>
                    </div>
                </div>

                <div id="admin-login-error" class="hidden p-3 rounded-xl bg-rose-500/20 border border-rose-500/50 text-rose-300 text-xs font-bold flex items-center gap-2">
                    <i class="fa-solid fa-circle-exclamation"></i>
                    <span>Username atau Password salah! Silakan periksa kembali.</span>
                </div>

                <button type="submit" class="btn-arcade w-full bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-400 hover:to-purple-500 text-white py-3.5 rounded-2xl font-display text-base font-bold flex items-center justify-center gap-2 shadow-lg">
                    <i class="fa-solid fa-right-to-bracket"></i> Masuk Ruang Guru
                </button>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: PENGATURAN SISTEM TERSENDIRI (KHUSUS GURU)                   -->
    <!-- ===================================================================== -->
    <div id="modal-settings" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-white/20 text-white rounded-3xl max-w-3xl w-full p-6 sm:p-8 shadow-2xl animate-pop max-h-[92vh] overflow-y-auto space-y-6">
            <div class="flex items-center justify-between border-b border-white/15 pb-4">
                <div>
                    <h3 class="font-display text-2xl font-bold text-amber-300 flex items-center gap-2">
                        <i class="fa-solid fa-sliders"></i> Pengaturan Sistem &amp; Aturan Kuis
                    </h3>
                    <p class="text-xs text-slate-400">Atur kesempatan menjawab 2 kali, timer, pengacakan, dan koneksi Google Sheets.</p>
                </div>
                <button onclick="app.closeModal('modal-settings')" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Bagian A: Aturan Permainan -->
            <div class="space-y-4">
                <h4 class="font-display text-base font-bold text-indigo-300 uppercase tracking-wider">
                    1. Aturan Permainan &amp; Kesempatan Menjawab
                </h4>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <!-- Toggle Kesempatan 2 Kali -->
                    <label class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10 cursor-pointer hover:border-amber-300/40">
                        <div class="pr-3">
                            <div class="font-bold text-sm text-amber-300">Izinkan Menjawab 2 Kali (2x Coba)</div>
                            <div class="text-[11px] text-slate-400">Jika salah di percobaan ke-1, siswa diberi 1 kesempatan lagi.</div>
                        </div>
                        <input type="checkbox" id="set-allow-second-chance" class="w-5 h-5 accent-amber-400 rounded cursor-pointer">
                    </label>

                    <!-- Rasio Poin Percobaan Ke-2 -->
                    <div class="p-4 rounded-2xl bg-white/5 border border-white/10 flex flex-col justify-center">
                        <label class="font-bold text-sm mb-1">Poin Jika Benar di Percobaan Ke-2</label>
                        <select id="set-second-chance-ratio" class="bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-xs font-bold focus:outline-none">
                            <option value="0.25">25% dari Poin Penuh</option>
                            <option value="0.5">50% dari Poin Penuh (Standar)</option>
                            <option value="0.75">75% dari Poin Penuh</option>
                            <option value="1">100% Poin Penuh</option>
                        </select>
                    </div>

                    <!-- Durasi Timer per Soal -->
                    <div class="p-4 rounded-2xl bg-white/5 border border-white/10 flex flex-col justify-center">
                        <label class="font-bold text-sm mb-1">Durasi Timer per Soal</label>
                        <select id="set-timer-seconds" class="bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-xs font-bold focus:outline-none">
                            <option value="10">10 Detik (Cepat)</option>
                            <option value="20">20 Detik (Normal)</option>
                            <option value="30">30 Detik (Santai)</option>
                            <option value="60">60 Detik (Hitungan / Analisis)</option>
                            <option value="0">Tanpa Batas Waktu (∞)</option>
                        </select>
                    </div>

                    <!-- Acak Urutan Soal -->
                    <label class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
                        <div>
                            <div class="font-bold text-sm">Acak Urutan Soal</div>
                            <div class="text-[11px] text-slate-400">Setiap siswa mendapat urutan nomor soal berbeda.</div>
                        </div>
                        <input type="checkbox" id="set-shuffle-questions" class="w-5 h-5 accent-emerald-400 cursor-pointer">
                    </label>

                    <!-- Acak Posisi Pilihan A-E -->
                    <label class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
                        <div>
                            <div class="font-bold text-sm">Acak Posisi Pilihan (A–E)</div>
                            <div class="text-[11px] text-slate-400">Mengacak posisi opsi jawaban di setiap soal.</div>
                        </div>
                        <input type="checkbox" id="set-shuffle-options" class="w-5 h-5 accent-emerald-400 cursor-pointer">
                    </label>

                    <!-- Tampilkan Pembahasan -->
                    <label class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
                        <div>
                            <div class="font-bold text-sm">Tampilkan Pembahasan</div>
                            <div class="text-[11px] text-slate-400">Munculkan penjelasan setelah siswa menjawab.</div>
                        </div>
                        <input type="checkbox" id="set-show-explanation" class="w-5 h-5 accent-emerald-400 cursor-pointer">
                    </label>

                    <!-- Tampilkan Papan Peringkat -->
                    <label class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
                        <div>
                            <div class="font-bold text-sm">Tampilkan Papan Peringkat</div>
                            <div class="text-[11px] text-slate-400">Izinkan siswa melihat daftar skor tertinggi.</div>
                        </div>
                        <input type="checkbox" id="set-show-leaderboard" class="w-5 h-5 accent-emerald-400 cursor-pointer">
                    </label>

                    <!-- Animasi Konfeti & Kunci Mode Siswa -->
                    <div class="p-4 rounded-2xl bg-white/5 border border-white/10 space-y-2.5">
                        <label class="flex items-center justify-between cursor-pointer">
                            <span class="font-bold text-xs">Animasi Konfeti Perayaan</span>
                            <input type="checkbox" id="set-confetti" class="w-4 h-4 accent-emerald-400 cursor-pointer">
                        </label>
                        <label class="flex items-center justify-between cursor-pointer">
                            <span class="font-bold text-xs text-rose-300">Kunci Mode Siswa (Sembunyikan Kartu Guru)</span>
                            <input type="checkbox" id="set-lock-student" class="w-4 h-4 accent-rose-400 cursor-pointer">
                        </label>
                    </div>
                </div>
            </div>

            <!-- Bagian B: Koneksi Server Rekap Google Sheets -->
            <div class="space-y-3 pt-2 border-t border-white/15">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <h4 class="font-display text-base font-bold text-emerald-300 uppercase tracking-wider">
                        2. Koneksi Server Rekap Guru &amp; Siswa (Google Sheets)
                    </h4>
                    <button type="button" onclick="app.toggleAppsScriptGuide()" class="text-xs text-sky-300 hover:underline font-bold">
                        <i class="fa-solid fa-code"></i> Lihat Kode Google Apps Script (Code.gs)
                    </button>
                </div>

                <div class="flex flex-col sm:flex-row gap-2">
                    <input type="url" id="set-sync-url" placeholder="https://script.google.com/macros/s/...../exec"
                        class="flex-1 px-4 py-3 rounded-2xl bg-slate-800 border border-slate-700 text-xs sm:text-sm focus:outline-none focus:border-emerald-400">
                    <button type="button" onclick="app.testCloudSync()" class="btn-arcade bg-sky-500 hover:bg-sky-400 text-slate-950 px-4 py-3 rounded-2xl text-xs font-bold shrink-0">
                        <i class="fa-solid fa-plug-circle-check"></i> Uji Koneksi
                    </button>
                </div>

                <!-- Panduan & Kode Code.gs -->
                <div id="apps-script-guide" class="hidden bg-black/40 border border-white/15 rounded-2xl p-4 space-y-3">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold text-amber-300">Salin kode ini ke Google Sheets &rarr; Ekstensi &rarr; Apps Script &rarr; Deploy Web App (Akses: Anyone):</span>
                        <button type="button" onclick="app.copyAppsScriptCode()" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-slate-950 text-xs font-bold">
                            <i class="fa-solid fa-copy"></i> Salin Kode
                        </button>
                    </div>
                    <textarea id="apps-script-code" rows="8" readonly class="w-full bg-slate-950 text-emerald-300 font-mono text-[11px] p-3 rounded-xl border border-slate-800 focus:outline-none">function doGet(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheetNilai = ss.getSheetByName("RekapNilai") || ss.insertSheet("RekapNilai");
  var sheetPaket = ss.getSheetByName("PaketKuis") || ss.insertSheet("PaketKuis");
  if (sheetNilai.getLastRow() === 0) {
    sheetNilai.appendRow(["Waktu", "Nama Siswa", "Kelas", "Avatar", "Judul Kuis", "Mode", "Skor", "Benar", "Total", "Akurasi (%)", "Durasi (dtk)", "Percobaan 2x"]);
  }
  if (sheetPaket.getLastRow() === 0) {
    sheetPaket.appendRow(["WaktuUpdate", "Judul", "Tema", "PengaturanJSON", "SoalJSON"]);
  }
  var p = e && e.parameter ? e.parameter : {};
  if (p.action === "submit") {
    sheetNilai.appendRow([
      new Date(),
      p.player || "Siswa",
      p.kelas || "Umum",
      p.avatar || "🎒",
      p.quizTitle || "",
      p.mode || "",
      Number(p.score || 0),
      Number(p.correct || 0),
      Number(p.total || 0),
      Number(p.accuracy || 0),
      Number(p.duration || 0),
      Number(p.secondAttempts || 0)
    ]);
    return ContentService.createTextOutput(JSON.stringify({ status: "ok", message: "Tersimpan" }))
      .setMimeType(ContentService.MimeType.JSON);
  }
  if (p.action === "getQuiz") {
    var lastRow = sheetPaket.getLastRow();
    if (lastRow < 2) {
      return ContentService.createTextOutput(JSON.stringify({ status: "empty" }))
        .setMimeType(ContentService.MimeType.JSON);
    }
    var row = sheetPaket.getRange(lastRow, 1, 1, 5).getValues()[0];
    return ContentService.createTextOutput(JSON.stringify({
      status: "ok",
      updatedAt: row[0],
      title: row[1],
      theme: row[2],
      settings: JSON.parse(row[3] || "{}"),
      questions: JSON.parse(row[4] || "[]")
    })).setMimeType(ContentService.MimeType.JSON);
  }
  var rows = sheetNilai.getDataRange().getValues();
  var data = [];
  for (var i = rows.length - 1; i >= 1; i--) {
    data.push({
      date: Utilities.formatDate(new Date(rows[i][0]), Session.getScriptTimeZone(), "dd MMM HH:mm"),
      player: rows[i][1],
      kelas: rows[i][2],
      avatar: rows[i][3],
      quizTitle: rows[i][4],
      mode: rows[i][5],
      score: rows[i][6],
      correct: rows[i][7],
      total: rows[i][8],
      accuracy: rows[i][9],
      duration: rows[i][10],
      secondAttempts: rows[i][11]
    });
  }
  return ContentService.createTextOutput(JSON.stringify({ status: "ok", data: data }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheetPaket = ss.getSheetByName("PaketKuis") || ss.insertSheet("PaketKuis");
  if (sheetPaket.getLastRow() === 0) {
    sheetPaket.appendRow(["WaktuUpdate", "Judul", "Tema", "PengaturanJSON", "SoalJSON"]);
  }
  var payload = JSON.parse(e.postData.contents);
  if (payload.action === "publishQuiz") {
    sheetPaket.appendRow([
      new Date(),
      payload.title || "Kuis Interaktif",
      payload.theme || "kids",
      JSON.stringify(payload.settings || {}),
      JSON.stringify(payload.questions || [])
    ]);
    return ContentService.createTextOutput(JSON.stringify({ status: "ok", message: "Paket kuis diterbitkan" }))
      .setMimeType(ContentService.MimeType.JSON);
  }
  return ContentService.createTextOutput(JSON.stringify({ status: "error" }))
    .setMimeType(ContentService.MimeType.JSON);
}</textarea>
                </div>
            </div>

            <div class="flex justify-end gap-3 pt-2 border-t border-white/15">
                <button onclick="app.closeModal('modal-settings')" class="px-5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold">Batal</button>
                <button onclick="app.saveSettingsFromModal()" class="btn-arcade bg-emerald-400 hover:bg-emerald-300 text-slate-950 px-6 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
                    <i class="fa-solid fa-floppy-disk"></i> Simpan Pengaturan
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 3: IMPOR SOAL DARI MICROSOFT WORD (.DOCX) A–E                   -->
    <!-- ===================================================================== -->
    <div id="modal-word-import" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-blue-400/40 text-white rounded-3xl max-w-2xl w-full p-6 sm:p-8 shadow-2xl animate-pop max-h-[90vh] overflow-y-auto space-y-5">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-2xl bg-blue-600 flex items-center justify-center text-xl">
                        <i class="fa-solid fa-file-word"></i>
                    </div>
                    <div>
                        <h3 class="font-display text-xl font-bold">Impor Soal dari Microsoft Word (.docx)</h3>
                        <p id="word-file-status" class="text-xs text-slate-400">Mendukung dokumen Microsoft Word (.docx) dengan pilihan A–E</p>
                    </div>
                </div>
                <button onclick="app.closeModal('modal-word-import')" class="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Area Dropzone -->
            <div id="word-dropzone"
                ondragover="event.preventDefault(); this.classList.add('border-blue-400', 'bg-blue-500/10')"
                ondragleave="this.classList.remove('border-blue-400', 'bg-blue-500/10')"
                ondrop="app.handleWordDrop(event)"
                onclick="document.getElementById('word-file-input').click()"
                class="border-2 border-dashed border-slate-600 hover:border-blue-400 rounded-2xl p-6 text-center cursor-pointer transition space-y-2 bg-white/5">
                <i class="fa-solid fa-cloud-arrow-up text-3xl text-blue-400"></i>
                <div class="font-bold text-sm">Klik untuk memilih file .docx atau seret file ke sini</div>
                <div class="text-xs text-slate-400">Format: Nomor soal, opsi A–E, tandai jawaban benar dengan <b>*A.</b> atau baris <b>Jawaban: E</b></div>
                <input type="file" id="word-file-input" accept=".docx" onchange="app.handleWordFileSelect(event)" class="hidden">
            </div>

            <div class="flex justify-between items-center bg-white/5 p-3 rounded-xl border border-white/10">
                <span class="text-xs text-slate-300">Belum punya format dokumen Word?</span>
                <button type="button" onclick="app.downloadWordTemplate()" class="px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-500 text-xs font-bold flex items-center gap-1.5">
                    <i class="fa-solid fa-download"></i> Unduh Template Contoh (.doc)
                </button>
            </div>

            <!-- Pratinjau Soal Hasil Parsing -->
            <div id="word-preview-section" class="hidden space-y-3">
                <div id="word-preview-count" class="text-xs font-bold text-emerald-400"></div>
                <div id="word-preview-list" class="max-h-56 overflow-y-auto space-y-2 pr-1"></div>
            </div>

            <div class="flex flex-wrap justify-end gap-2 pt-2 border-t border-white/15">
                <button onclick="app.closeModal('modal-word-import')" class="px-4 py-2.5 rounded-xl bg-white/10 text-xs font-bold">Batal</button>
                <button id="btn-word-append" disabled onclick="app.applyWordImport(false)"
                    class="btn-arcade bg-sky-500 disabled:opacity-40 text-slate-950 px-4 py-2.5 rounded-xl text-xs font-bold">
                    Tambahkan ke Bank Soal
                </button>
                <button id="btn-word-replace" disabled onclick="app.applyWordImport(true)"
                    class="btn-arcade bg-amber-400 disabled:opacity-40 text-slate-950 px-4 py-2.5 rounded-xl text-xs font-bold">
                    Ganti Semua Soal
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 4: BAGIKAN LINK KUIS KE SISWA (SIAP GITHUB PAGES)               -->
    <!-- ===================================================================== -->
    <div id="modal-share" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-emerald-400/40 text-white rounded-3xl max-w-xl w-full p-6 sm:p-8 shadow-2xl animate-pop space-y-5">
            <div class="flex items-center justify-between">
                <h3 class="font-display text-xl font-bold text-emerald-300 flex items-center gap-2">
                    <i class="fa-solid fa-share-nodes"></i> Bagikan Link Kuis ke Siswa
                </h3>
                <button onclick="app.closeModal('modal-share')" class="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <p class="text-xs text-slate-300 leading-relaxed">
                Tautan di bawah sudah mengemas <b>Judul Kuis</b>, <b>Tema</b>, <b>Seluruh Soal (A–E)</b>, <b>Pengaturan 2x Jawab</b>, serta <b>URL Rekap Google Sheets</b> secara otomatis.
            </p>

            <div id="share-file-warning" class="hidden p-3 rounded-xl bg-amber-500/20 border border-amber-400/40 text-amber-200 text-xs">
                <i class="fa-solid fa-triangle-exclamation mr-1"></i> Anda sedang membuka file secara lokal (<code>file://</code>). Unggah file <code>index.html</code> ke <b>GitHub Pages</b> agar tautan dapat dibuka langsung oleh siswa di HP mereka.
            </div>

            <label class="flex items-center justify-between p-3.5 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
                <div>
                    <div class="font-bold text-xs sm:text-sm text-amber-300">Kunci ke Mode Siswa (Sembunyikan Kartu Guru)</div>
                    <div class="text-[11px] text-slate-400">Siswa langsung melihat Jendela Khusus Siswa tanpa tombol Login Guru.</div>
                </div>
                <input type="checkbox" id="share-student-mode" checked onchange="app.generateShareLink()" class="w-5 h-5 accent-emerald-400 cursor-pointer">
            </label>

            <div class="flex gap-2">
                <input type="text" id="share-url-input" readonly
                    class="flex-1 px-3.5 py-3 rounded-2xl bg-slate-950 border border-slate-700 text-xs font-mono text-emerald-300 focus:outline-none">
                <button onclick="app.copyShareLink()" class="btn-arcade bg-emerald-400 hover:bg-emerald-300 text-slate-950 px-5 py-3 rounded-2xl text-xs font-bold shrink-0 flex items-center gap-1.5">
                    <i class="fa-solid fa-copy"></i> Salin Link
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 5: PAPAN PERINGKAT (LEADERBOARD)                                -->
    <!-- ===================================================================== -->
    <div id="modal-leaderboard" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-amber-400/40 text-white rounded-3xl max-w-xl w-full p-6 sm:p-8 shadow-2xl animate-pop max-h-[88vh] flex flex-col space-y-4">
            <div class="flex items-center justify-between border-b border-white/15 pb-3">
                <h3 class="font-display text-xl font-bold text-amber-300 flex items-center gap-2">
                    <i class="fa-solid fa-trophy"></i> Papan Peringkat Tertinggi
                </h3>
                <button onclick="app.closeModal('modal-leaderboard')" class="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div id="leaderboard-list" class="flex-1 overflow-y-auto space-y-2.5 pr-1">
                <!-- Dirender JS -->
            </div>

            <div class="flex justify-between items-center pt-2 border-t border-white/15">
                <button onclick="app.clearLeaderboard()" class="text-xs text-rose-400 hover:underline font-bold">
                    <i class="fa-solid fa-trash-can"></i> Hapus Riwayat Lokal
                </button>
                <button onclick="app.closeModal('modal-leaderboard')" class="px-5 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold">
                    Tutup
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- SCRIPT UTAMA APLIKASI                                                 -->
    <!-- ===================================================================== -->
    <script>
        /**
         * ============================================================================
         * 1. SOUND ENGINE (WEB AUDIO API - TANPA FILE AUDIO EKSTERNAL)
         * ============================================================================
         */
        class SoundEffects {
            constructor() {
                this.muted = false;
                this.ctx = null;
            }

            ensureContext() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            playTone(freq, type = 'sine', duration = 0.15, vol = 0.15, delay = 0) {
                if (this.muted) return;
                try {
                    this.ensureContext();
                    if (!this.ctx) return;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime + delay);
                    gain.gain.setValueAtTime(vol, this.ctx.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + delay + duration);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(this.ctx.currentTime + delay);
                    osc.stop(this.ctx.currentTime + delay + duration);
                } catch (e) {}
            }

            click() { this.playTone(540, 'sine', 0.08, 0.12); }
            flip() { this.playTone(420, 'triangle', 0.12, 0.14); }
            tick() { this.playTone(760, 'square', 0.05, 0.06); }
            secondChance() {
                this.playTone(440, 'triangle', 0.12, 0.15, 0);
                this.playTone(554, 'triangle', 0.16, 0.15, 0.1);
            }
            correct() {
                this.playTone(523.25, 'triangle', 0.14, 0.18, 0);
                this.playTone(659.25, 'triangle', 0.14, 0.18, 0.1);
                this.playTone(783.99, 'triangle', 0.24, 0.2, 0.2);
            }
            wrong() {
                this.playTone(230, 'sawtooth', 0.18, 0.14, 0);
                this.playTone(175, 'sawtooth', 0.26, 0.14, 0.15);
            }
            win() {
                const notes = [523.25, 659.25, 783.99, 1046.5];
                notes.forEach((n, idx) => this.playTone(n, 'triangle', 0.25, 0.2, idx * 0.11));
            }
        }

        const sfx = new SoundEffects();

        /**
         * ============================================================================
         * 2. DATA BAWAAN, KONSTANTA AUTENTIKASI & AVATAR RAMAH ANAK
         * ============================================================================
         */
        const ADMIN_CREDENTIALS = {
            username: 'Admin',
            password: 'admin123'
        };
        const ADMIN_SESSION_KEY = 'kuis_pro_teacher_auth_v1';
        const STORAGE_KEY = 'kuis_interaktif_pro_state_v2';

        const AVATARS = ['🦁', '🐼', '🦊', '🐯', '🐸', '🐵', '🦄', '🐧', '🐨', '🦉', '🚀', '🤖'];

        const DEFAULT_QUESTIONS = [
            {
                id: 'q1',
                question: 'Persamaan dasar akuntansi yang benar dalam menyusun laporan posisi keuangan adalah...',
                options: [
                    'Aset = Liabilitas + Ekuitas',
                    'Aset = Pendapatan - Beban',
                    'Liabilitas = Aset + Ekuitas',
                    'Ekuitas = Aset + Liabilitas',
                    'Aset = Modal + Prive'
                ],
                correctIndex: 0,
                explanation: 'Aset perusahaan dibiayai dari kewajiban kepada pihak luar (Liabilitas) dan modal pemilik (Ekuitas).'
            },
            {
                id: 'q2',
                question: 'Laporan keuangan yang menyajikan informasi pendapatan dan beban selama satu periode tertentu disebut...',
                options: [
                    'Laporan Arus Kas',
                    'Laporan Laba Rugi',
                    'Laporan Perubahan Ekuitas',
                    'Neraca Saldo',
                    'Catatan atas Laporan Keuangan'
                ],
                correctIndex: 1,
                explanation: 'Laporan Laba Rugi mengukur kinerja profitabilitas perusahaan selama satu periode akuntansi.'
            },
            {
                id: 'q3',
                question: 'Saldo normal untuk akun Beban dan Prive dalam siklus akuntansi berada di sisi...',
                options: [
                    'Kredit',
                    'Neraca',
                    'Debit',
                    'Ekuitas',
                    'Pendapatan'
                ],
                correctIndex: 2,
                explanation: 'Akun Aset, Beban, dan Prive memiliki saldo normal di sisi Debit (bertambah di Debit).'
            },
            {
                id: 'q4',
                question: 'Bukti transaksi internal yang dibuat perusahaan untuk mencatat penyusutan aset tetap pada akhir periode adalah...',
                options: [
                    'Faktur Penjualan',
                    'Kuitansi',
                    'Nota Kredit',
                    'Bukti Memorial',
                    'Cek Tunai'
                ],
                correctIndex: 3,
                explanation: 'Bukti memorial digunakan sebagai dasar pencatatan jurnal penyesuaian di akhir periode.'
            },
            {
                id: 'q5',
                question: 'Dalam bisnis digital, model transaksi jual beli yang dilakukan langsung antara perusahaan kepada konsumen akhir disebut...',
                options: [
                    'B2B (Business to Business)',
                    'C2C (Consumer to Consumer)',
                    'G2C (Government to Citizen)',
                    'B2G (Business to Government)',
                    'B2C (Business to Consumer)'
                ],
                correctIndex: 4,
                explanation: 'B2C adalah model bisnis di mana pelaku usaha menjual produk atau layanan langsung ke konsumen individu.'
            },
            {
                id: 'q6',
                question: 'Jika perusahaan membeli perlengkapan kantor secara kredit senilai Rp2.500.000, maka jurnal umumnya adalah...',
                options: [
                    'Perlengkapan (D) Rp2.500.000; Utang Usaha (K) Rp2.500.000',
                    'Perlengkapan (D) Rp2.500.000; Kas (K) Rp2.500.000',
                    'Utang Usaha (D) Rp2.500.000; Perlengkapan (K) Rp2.500.000',
                    'Peralatan (D) Rp2.500.000; Piutang Usaha (K) Rp2.500.000',
                    'Beban Perlengkapan (D) Rp2.500.000; Kas (K) Rp2.500.000'
                ],
                correctIndex: 0,
                explanation: 'Pembelian secara kredit menambah aset Perlengkapan di Debit dan menambah kewajiban Utang Usaha di Kredit.'
            },
            {
                id: 'q7',
                question: 'Kolom referensi (Ref) pada Jurnal Umum diisi pada saat...',
                options: [
                    'Transaksi baru saja terjadi',
                    'Bukti transaksi diterima kasir',
                    'Akun telah diposting ke Buku Besar',
                    'Laporan keuangan selesai dicetak',
                    'Neraca saldo telah seimbang'
                ],
                correctIndex: 2,
                explanation: 'Nomor kode akun dituliskan di kolom Ref Jurnal Umum sebagai tanda bahwa nominal sudah dipindahkan (posting) ke Buku Besar.'
            },
            {
                id: 'q8',
                question: 'Metode pembayaran digital berbasis kode matriks dua dimensi yang distandarisasi Bank Indonesia adalah...',
                options: [
                    'RTGS',
                    'QRIS',
                    'SWIFT',
                    'KLIRING',
                    'GIRO'
                ],
                correctIndex: 1,
                explanation: 'QRIS (Quick Response Code Indonesian Standard) menyatukan berbagai penyelenggara jasa sistem pembayaran berbasis QR di Indonesia.'
            }
        ];

        /**
         * ============================================================================
         * 3. KONTROLER UTAMA APLIKASI (QuizApp)
         * ============================================================================
         */
        class QuizApp {
            constructor() {
                this.state = {
                    title: 'Kuis Akuntansi Dasar & Bisnis Digital',
                    theme: 'kids',
                    role: null, // 'student' | 'teacher' | null
                    isTeacherAuthenticated: sessionStorage.getItem(ADMIN_SESSION_KEY) === 'true',
                    playerName: '',
                    playerClass: '',
                    playerAvatar: '🦁',
                    currentView: 'portal',
                    questions: JSON.parse(JSON.stringify(DEFAULT_QUESTIONS)),
                    leaderboard: [],
                    cloudRecords: [],
                    lastResult: null,
                    settings: {
                        allowSecondChance: true,
                        secondChanceRatio: 0.5,
                        timePerQuestion: 20,
                        shuffleQuestions: false,
                        shuffleOptions: false,
                        showExplanation: true,
                        showLeaderboard: true,
                        enableConfetti: true,
                        lockStudentMode: false,
                        syncUrl: ''
                    }
                };

                this.pendingTeacherTarget = 'home';
                this.parsedWordQuestions = [];
                this.timerInterval = null;
                this.game = {};

                this.loadFromStorage();
                this.loadFromUrlHash();
                this.syncQuizFromCloud();
                this.applyTheme(this.state.theme);
                this.updateHeaderUI();
                this.renderPortal();

                window.addEventListener('resize', () => {
                    if (this.state.currentView === 'wheel') this.resizeAndDrawWheel();
                });
            }

            /**
             * Penyimpanan Lokal & Pemuatan Paket Soal dari Hash URL (#data=...)
             */
            saveToStorage() {
                try {
                    const toSave = {
                        title: this.state.title,
                        theme: this.state.theme,
                        playerName: this.state.playerName,
                        playerClass: this.state.playerClass,
                        playerAvatar: this.state.playerAvatar,
                        questions: this.state.questions,
                        leaderboard: this.state.leaderboard,
                        settings: this.state.settings
                    };
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(toSave));
                    this.updateHeaderUI();
                } catch (e) {
                    console.warn('Gagal menyimpan ke localStorage:', e);
                }
            }

            loadFromStorage() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY);
                    if (!raw) return;
                    const parsed = JSON.parse(raw);
                    if (parsed.title) this.state.title = parsed.title;
                    if (parsed.theme) this.state.theme = parsed.theme;
                    if (parsed.playerName) this.state.playerName = parsed.playerName;
                    if (parsed.playerClass) this.state.playerClass = parsed.playerClass;
                    if (parsed.playerAvatar) this.state.playerAvatar = parsed.playerAvatar;
                    if (Array.isArray(parsed.questions) && parsed.questions.length > 0) {
                        this.state.questions = parsed.questions;
                    }
                    if (Array.isArray(parsed.leaderboard)) {
                        this.state.leaderboard = parsed.leaderboard;
                    }
                    if (parsed.settings) {
                        this.state.settings = { ...this.state.settings, ...parsed.settings };
                    }
                } catch (e) {
                    console.warn('Gagal memuat localStorage:', e);
                }
            }

            loadFromUrlHash() {
                try {
                    const hash = window.location.hash;
                    if (!hash || !hash.includes('data=')) return;
                    const encoded = hash.split('data=')[1].split('&')[0];
                    const binary = atob(decodeURIComponent(encoded));
                    const bytes = new Uint8Array(binary.length);
                    for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i);
                    const jsonStr = new TextDecoder().decode(bytes);
                    const payload = JSON.parse(jsonStr);

                    if (payload.t) this.state.title = payload.t;
                    if (payload.th) this.state.theme = payload.th;
                    if (payload.s) {
                        this.state.settings = { ...this.state.settings, ...payload.s };
                    }
                    if (payload.sm === 1) {
                        this.state.settings.lockStudentMode = true;
                        this.state.isTeacherAuthenticated = false;
                        this.state.role = 'student';
                    }
                    if (Array.isArray(payload.q) && payload.q.length > 0) {
                        this.state.questions = payload.q.map((item, idx) => ({
                            id: `shared_${idx}`,
                            question: item[0],
                            options: item[1],
                            correctIndex: item[2],
                            explanation: item[3] || ''
                        }));
                    }
                } catch (e) {
                    console.warn('Hash URL tidak valid:', e);
                }
            }

            /**
             * Utilitas Umum & UI Header
             */
            escapeHtml(str) {
                return String(str ?? '')
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;')
                    .replace(/'/g, '&#039;');
            }

            shuffleArray(arr) {
                const copy = [...arr];
                for (let i = copy.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [copy[i], copy[j]] = [copy[j], copy[i]];
                }
                return copy;
            }

            clearTimers() {
                if (this.timerInterval) {
                    clearInterval(this.timerInterval);
                    this.timerInterval = null;
                }
            }

            closeModal(id) {
                const el = document.getElementById(id);
                if (el) {
                    el.classList.add('hidden');
                    el.classList.remove('flex');
                }
            }

            showToast(message, type = 'info') {
                const container = document.getElementById('toast-container');
                if (!container) return;
                const colors = {
                    success: 'bg-emerald-600 border-emerald-300 text-white',
                    error: 'bg-rose-600 border-rose-300 text-white',
                    warning: 'bg-amber-400 border-amber-200 text-slate-950',
                    info: 'bg-slate-800 border-slate-600 text-white'
                };
                const icons = {
                    success: 'fa-circle-check',
                    error: 'fa-circle-xmark',
                    warning: 'fa-bolt',
                    info: 'fa-circle-info'
                };

                const toast = document.createElement('div');
                toast.className = `${colors[type] || colors.info} border px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-bold flex items-center gap-2.5 animate-pop pointer-events-auto`;
                toast.innerHTML = `<i class="fa-solid ${icons[type] || icons.info} text-base"></i><span>${this.escapeHtml(message)}</span>`;
                container.appendChild(toast);

                setTimeout(() => {
                    toast.style.opacity = '0';
                    toast.style.transform = 'translateY(8px)';
                    toast.style.transition = 'all 0.25s ease';
                    setTimeout(() => toast.remove(), 260);
                }, 3200);
            }

            setTheme(themeName) {
                sfx.click();
                this.state.theme = themeName;
                this.applyTheme(themeName);
                this.saveToStorage();
                if (this.state.currentView === 'portal') this.renderPortal();
                else if (this.state.currentView === 'home') this.renderHome();
            }

            applyTheme(themeName) {
                document.body.className = `theme-${themeName} min-h-screen flex flex-col justify-between selection:bg-amber-300 selection:text-slate-950`;
                const sel = document.getElementById('theme-selector');
                if (sel) sel.value = themeName;
            }

            toggleMute() {
                sfx.muted = !sfx.muted;
                const icon = document.getElementById('audio-icon');
                if (icon) {
                    icon.className = sfx.muted
                        ? 'fa-solid fa-volume-xmark text-rose-400'
                        : 'fa-solid fa-volume-high text-emerald-300';
                }
                if (!sfx.muted) sfx.click();
            }

            updateHeaderUI() {
                const titleEl = document.getElementById('header-quiz-title');
                const countEl = document.getElementById('header-question-count');
                const roleBadge = document.getElementById('header-role-badge');
                const syncBadge = document.getElementById('header-sync-badge');
                const teacherControls = document.getElementById('teacher-nav-controls');
                const loginGuruBtn = document.getElementById('btn-header-login-guru');
                const editTitleIcon = document.getElementById('btn-edit-title-icon');
                const lbBtn = document.getElementById('btn-header-leaderboard');

                const isTeacher = this.state.isTeacherAuthenticated && this.state.role === 'teacher';

                if (titleEl) {
                    titleEl.textContent = this.state.title;
                    titleEl.classList.toggle('cursor-pointer', isTeacher);
                    titleEl.classList.toggle('hover:text-amber-300', isTeacher);
                }
                if (editTitleIcon) editTitleIcon.classList.toggle('hidden', !isTeacher);
                if (countEl) countEl.textContent = `${this.state.questions.length} Soal`;

                if (roleBadge) {
                    if (isTeacher) {
                        roleBadge.className = 'px-2.5 py-0.5 rounded-full bg-indigo-500 text-white';
                        roleBadge.innerHTML = `<i class="fa-solid fa-user-shield mr-1"></i> Mode Guru &amp; Admin`;
                    } else if (this.state.role === 'student' && this.state.playerName) {
                        roleBadge.className = 'px-2.5 py-0.5 rounded-full bg-amber-300 text-slate-950';
                        roleBadge.textContent = `${this.state.playerAvatar} ${this.state.playerName} • ${this.state.playerClass || 'Umum'}`;
                    } else {
                        roleBadge.className = 'px-2.5 py-0.5 rounded-full bg-amber-300 text-slate-950';
                        roleBadge.textContent = 'Portal Awal';
                    }
                }

                const hasCloud = Boolean(this.state.settings.syncUrl && this.state.settings.syncUrl.trim().startsWith('http'));
                if (syncBadge) {
                    syncBadge.classList.toggle('hidden', !hasCloud);
                    syncBadge.classList.toggle('inline-flex', hasCloud);
                }

                // Tampilkan menu khusus Guru hanya jika sudah terautentikasi sebagai Guru
                if (teacherControls) {
                    teacherControls.classList.toggle('hidden', !isTeacher);
                    teacherControls.classList.toggle('flex', isTeacher);
                }

                // Tampilkan tombol Login Guru hanya jika belum login & mode siswa tidak dikunci
                if (loginGuruBtn) {
                    const hideLogin = isTeacher || this.state.settings.lockStudentMode;
                    loginGuruBtn.classList.toggle('hidden', hideLogin);
                }

                if (lbBtn) {
                    lbBtn.classList.toggle('hidden', !this.state.settings.showLeaderboard && !isTeacher);
                }
            }

            promptEditTitle() {
                if (!this.state.isTeacherAuthenticated || this.state.role !== 'teacher') return;
                const titleEl = document.getElementById('header-quiz-title');
                if (!titleEl || titleEl.querySelector('input')) return;

                const currentTitle = this.state.title;
                titleEl.innerHTML = `
                    <input type="text" id="inline-title-input" value="${this.escapeHtml(currentTitle)}"
                        class="bg-slate-900/90 text-white border border-amber-300 rounded-xl px-3 py-1 text-sm sm:text-base font-bold focus:outline-none w-56 sm:w-80">
                `;
                const inp = document.getElementById('inline-title-input');
                inp.focus();
                inp.select();

                const commitTitle = () => {
                    const val = inp.value.trim();
                    if (val) this.state.title = val;
                    this.saveToStorage();
                    if (this.state.currentView === 'portal') this.renderPortal();
                };

                inp.addEventListener('blur', commitTitle);
                inp.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') commitTitle();
                    if (e.key === 'Escape') this.updateHeaderUI();
                });
            }

            goPortal() {
                sfx.click();
                this.clearTimers();
                this.state.currentView = 'portal';
                this.updateHeaderUI();
                this.renderPortal();
            }

            goHome() {
                sfx.click();
                this.clearTimers();
                this.state.currentView = 'home';
                this.updateHeaderUI();
                this.renderHome();
            }

            triggerConfetti() {
                if (!this.state.settings.enableConfetti) return;
                const canvas = document.getElementById('confetti-canvas');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;

                const colors = ['#fde047', '#34d399', '#60a5fa', '#f472b6', '#a78bfa', '#fb923c'];
                const pieces = Array.from({ length: 110 }, () => ({
                    x: Math.random() * canvas.width,
                    y: Math.random() * canvas.height - canvas.height,
                    w: 8 + Math.random() * 8,
                    h: 6 + Math.random() * 6,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    vy: 2.5 + Math.random() * 4,
                    vx: (Math.random() - 0.5) * 3,
                    rot: Math.random() * 360,
                    vrot: (Math.random() - 0.5) * 10
                }));

                let frame = 0;
                const render = () => {
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                    pieces.forEach(p => {
                        p.x += p.vx;
                        p.y += p.vy;
                        p.rot += p.vrot;
                        ctx.save();
                        ctx.translate(p.x, p.y);
                        ctx.rotate((p.rot * Math.PI) / 180);
                        ctx.fillStyle = p.color;
                        ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
                        ctx.restore();
                    });
                    frame++;
                    if (frame < 140) requestAnimationFrame(render);
                    else ctx.clearRect(0, 0, canvas.width, canvas.height);
                };
                requestAnimationFrame(render);
            }

            /**
             * ============================================================================
             * AUTENTIKASI ADMIN / GURU (Username: Admin, Password: admin123)
             * ============================================================================
             */
            openAdminLoginModal(target = 'home') {
                sfx.click();
                this.pendingTeacherTarget = target;
                if (this.state.isTeacherAuthenticated) {
                    this.state.role = 'teacher';
                    this.updateHeaderUI();
                    this.navigateTeacherTarget(target);
                    return;
                }

                const modal = document.getElementById('modal-admin-login');
                const errEl = document.getElementById('admin-login-error');
                const userInp = document.getElementById('admin-username');
                const passInp = document.getElementById('admin-password');
                if (errEl) errEl.classList.add('hidden');
                if (userInp) userInp.value = '';
                if (passInp) {
                    passInp.value = '';
                    passInp.type = 'password';
                }
                const eye = document.getElementById('admin-pass-eye');
                if (eye) eye.className = 'fa-solid fa-eye';

                modal.classList.remove('hidden');
                modal.classList.add('flex');
                setTimeout(() => userInp?.focus(), 80);
            }

            toggleAdminPasswordVisibility() {
                const inp = document.getElementById('admin-password');
                const eye = document.getElementById('admin-pass-eye');
                if (!inp) return;
                if (inp.type === 'password') {
                    inp.type = 'text';
                    if (eye) eye.className = 'fa-solid fa-eye-slash';
                } else {
                    inp.type = 'password';
                    if (eye) eye.className = 'fa-solid fa-eye';
                }
            }

            handleAdminLoginSubmit(e) {
                e.preventDefault();
                const username = document.getElementById('admin-username')?.value.trim() || '';
                const password = document.getElementById('admin-password')?.value || '';

                if (username === ADMIN_CREDENTIALS.username && password === ADMIN_CREDENTIALS.password) {
                    sfx.correct();
                    this.state.isTeacherAuthenticated = true;
                    this.state.role = 'teacher';
                    sessionStorage.setItem(ADMIN_SESSION_KEY, 'true');
                    this.closeModal('modal-admin-login');
                    this.updateHeaderUI();
                    this.showToast('Login berhasil! Selamat datang di Ruang Guru & Admin.', 'success');
                    this.navigateTeacherTarget(this.pendingTeacherTarget || 'home');
                } else {
                    sfx.wrong();
                    const errEl = document.getElementById('admin-login-error');
                    const boxEl = document.getElementById('admin-login-box');
                    if (errEl) errEl.classList.remove('hidden');
                    if (boxEl) {
                        boxEl.classList.add('animate-shake');
                        setTimeout(() => boxEl.classList.remove('animate-shake'), 450);
                    }
                }
            }

            navigateTeacherTarget(target) {
                if (target === 'editor') this.openEditor();
                else if (target === 'dashboard') this.openTeacherDashboard();
                else if (target === 'settings') {
                    this.goHome();
                    this.openSettingsModal();
                } else {
                    this.goHome();
                }
            }

            logoutTeacher() {
                sfx.click();
                this.state.isTeacherAuthenticated = false;
                this.state.role = null;
                sessionStorage.removeItem(ADMIN_SESSION_KEY);
                this.updateHeaderUI();
                this.showToast('Anda telah keluar dari sesi Admin / Guru.', 'info');
                this.renderPortal();
            }

            /**
             * ============================================================================
             * 3A. PORTAL AWAL MODERN & RAMAH ANAK (JENDELA SISWA & LOGIN GURU)
             * ============================================================================
             */
            renderPortal() {
                const main = document.getElementById('app-main');
                const isMinimal = this.state.theme === 'minimal';
                const subText = isMinimal ? 'text-slate-600' : 'text-white/85';
                const showTeacherCard = !this.state.settings.lockStudentMode;

                main.innerHTML = `
                    <div class="max-w-5xl mx-auto w-full space-y-7 animate-pop">
                        <!-- Hero Banner Portal Ceria -->
                        <div class="text-center space-y-3">
                            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-amber-300 text-slate-950 font-display font-bold text-xs sm:text-sm shadow-md">
                                <span>🌟</span> Selamat Datang di Arena Belajar Interaktif! <span>🎮</span>
                            </div>
                            <h2 class="font-display text-3xl sm:text-5xl font-bold tracking-tight drop-shadow">
                                ${this.escapeHtml(this.state.title)}
                            </h2>
                            <p class="text-sm sm:text-base ${subText} max-w-2xl mx-auto font-medium">
                                Pilih jendela masukmu: <b>Jendela Khusus Siswa</b> untuk mulai bermain &amp; belajar seru, atau <b>Ruang Guru / Admin</b> untuk mengelola soal dan rekap nilai.
                            </p>
                        </div>

                        <!-- Dua Jendela Utama: Jendela Khusus Siswa & Ruang Guru/Admin -->
                        <div class="grid grid-cols-1 ${showTeacherCard ? 'lg:grid-cols-12' : 'max-w-xl mx-auto'} gap-6 items-stretch">
                            <!-- KARTU 1: JENDELA KHUSUS SISWA (RAMAH ANAK) -->
                            <div class="${showTeacherCard ? 'lg:col-span-7' : 'w-full'} glass-panel rounded-[2rem] p-6 sm:p-8 border-2 border-amber-300/60 flex flex-col justify-between space-y-5">
                                <div class="space-y-4">
                                    <div class="flex items-center gap-3">
                                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-300 to-orange-500 text-slate-950 flex items-center justify-center text-3xl shadow-lg animate-float">
                                            🎒
                                        </div>
                                        <div>
                                            <span class="text-[11px] font-extrabold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-amber-300/25 text-amber-200">Jendela Khusus Siswa</span>
                                            <h3 class="font-display text-2xl sm:text-3xl font-bold">Masuk Ruang Bermain Siswa</h3>
                                        </div>
                                    </div>

                                    <!-- Pilih Avatar Karakter Lucu -->
                                    <div>
                                        <label class="block text-xs font-extrabold uppercase tracking-wider opacity-85 mb-2">
                                            1. Pilih Karakter Avatarmu:
                                        </label>
                                        <div class="grid grid-cols-6 gap-2">
                                            ${AVATARS.map(av => `
                                                <button type="button" onclick="app.selectAvatar('${av}')"
                                                    class="text-2xl sm:text-3xl py-2 rounded-2xl transition-all flex items-center justify-center ${this.state.playerAvatar === av ? 'bg-amber-300 text-slate-950 scale-110 shadow-lg ring-2 ring-white' : 'bg-white/10 hover:bg-white/25'}">
                                                    ${av}
                                                </button>
                                            `).join('')}
                                        </div>
                                    </div>

                                    <!-- Input Nama & Kelas -->
                                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                        <div>
                                            <label class="block text-xs font-extrabold uppercase tracking-wider opacity-85 mb-1">
                                                2. Nama Lengkap Siswa *
                                            </label>
                                            <input type="text" id="portal-student-name"
                                                value="${this.escapeHtml(this.state.playerName)}"
                                                placeholder="Contoh: Budi Santoso"
                                                class="w-full px-4 py-3 rounded-2xl bg-white/15 border border-white/25 focus:outline-none focus:ring-2 focus:ring-amber-300 font-bold text-sm placeholder:opacity-55">
                                        </div>
                                        <div>
                                            <label class="block text-xs font-extrabold uppercase tracking-wider opacity-85 mb-1">
                                                3. Kelas / Kelompok *
                                            </label>
                                            <input type="text" id="portal-student-class"
                                                value="${this.escapeHtml(this.state.playerClass)}"
                                                placeholder="Contoh: X Akuntansi 1"
                                                class="w-full px-4 py-3 rounded-2xl bg-white/15 border border-white/25 focus:outline-none focus:ring-2 focus:ring-amber-300 font-bold text-sm placeholder:opacity-55">
                                        </div>
                                    </div>
                                </div>

                                <button onclick="app.enterAsStudent()"
                                    class="btn-arcade w-full bg-gradient-to-r from-amber-300 via-amber-400 to-orange-400 hover:from-amber-200 hover:to-orange-300 text-slate-950 py-4 px-6 rounded-2xl font-display text-lg sm:text-xl font-bold flex items-center justify-center gap-3 shadow-xl">
                                    <span>Buka Jendela Siswa</span>
                                    <i class="fa-solid fa-rocket"></i>
                                </button>
                            </div>

                            <!-- KARTU 2: RUANG GURU / ADMIN (TERPROTEKSI LOGIN) -->
                            ${showTeacherCard ? `
                                <div class="lg:col-span-5 glass-panel rounded-[2rem] p-6 sm:p-8 border-2 border-indigo-300/40 flex flex-col justify-between space-y-5">
                                    <div class="space-y-4">
                                        <div class="flex items-center gap-3">
                                            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-indigo-500 to-purple-600 text-white flex items-center justify-center text-3xl shadow-lg">
                                                👩‍🏫
                                            </div>
                                            <div>
                                                <span class="text-[11px] font-extrabold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-indigo-400/25 text-indigo-200 flex items-center gap-1 w-fit">
                                                    <i class="fa-solid fa-lock text-[10px]"></i> Terproteksi Login
                                                </span>
                                                <h3 class="font-display text-2xl font-bold">Ruang Guru &amp; Admin</h3>
                                            </div>
                                        </div>

                                        <p class="text-xs sm:text-sm ${subText} leading-relaxed">
                                            Khusus Guru &amp; Administrator untuk menyusun bank soal manual atau impor <b>Word (.docx) A–E</b>, mengatur kesempatan menjawab 2 kali, membagikan link kelas, dan memantau rekap nilai siswa.
                                        </p>

                                        <div class="space-y-2 text-xs font-bold">
                                            <div class="flex items-center gap-2.5 bg-white/10 px-3.5 py-2.5 rounded-xl">
                                                <i class="fa-solid fa-file-word text-sky-300 text-base"></i>
                                                <span>Impor Word (.docx) Pilihan A sampai E</span>
                                            </div>
                                            <div class="flex items-center gap-2.5 bg-white/10 px-3.5 py-2.5 rounded-xl">
                                                <i class="fa-solid fa-sliders text-amber-300 text-base"></i>
                                                <span>Pengaturan Sistem &amp; Kesempatan 2x Jawab</span>
                                            </div>
                                            <div class="flex items-center gap-2.5 bg-white/10 px-3.5 py-2.5 rounded-xl">
                                                <i class="fa-solid fa-cloud-arrow-up text-emerald-300 text-base"></i>
                                                <span>Rekap Hasil Siswa Otomatis ke Google Sheets</span>
                                            </div>
                                        </div>
                                    </div>

                                    ${this.state.isTeacherAuthenticated ? `
                                        <div class="grid grid-cols-3 gap-2 pt-2">
                                            <button onclick="app.enterAsTeacher('editor')"
                                                class="btn-arcade bg-indigo-600 hover:bg-indigo-500 text-white py-3.5 px-3 rounded-2xl font-bold text-xs flex items-center justify-center gap-1.5">
                                                <i class="fa-solid fa-pen-to-square"></i> Soal
                                            </button>
                                            <button onclick="app.enterAsTeacher('dashboard')"
                                                class="btn-arcade bg-emerald-500 hover:bg-emerald-400 text-slate-950 py-3.5 px-3 rounded-2xl font-bold text-xs flex items-center justify-center gap-1.5">
                                                <i class="fa-solid fa-chart-column"></i> Rekap
                                            </button>
                                            <button onclick="app.enterAsTeacher('settings')"
                                                class="btn-arcade bg-amber-400 hover:bg-amber-300 text-slate-950 py-3.5 px-3 rounded-2xl font-bold text-xs flex items-center justify-center gap-1.5">
                                                <i class="fa-solid fa-gear"></i> Atur
                                            </button>
                                        </div>
                                    ` : `
                                        <button onclick="app.openAdminLoginModal('home')"
                                            class="btn-arcade w-full bg-indigo-600 hover:bg-indigo-500 text-white py-4 px-5 rounded-2xl font-display text-base sm:text-lg font-bold flex items-center justify-center gap-2.5 shadow-lg">
                                            <i class="fa-solid fa-key text-amber-300"></i>
                                            <span>Login Admin / Guru</span>
                                        </button>
                                    `}
                                </div>
                            ` : ''}
                        </div>
                    </div>
                `;
            }

            selectAvatar(av) {
                sfx.click();
                this.state.playerAvatar = av;
                this.saveToStorage();
                this.renderPortal();
            }

            enterAsStudent() {
                const nameVal = document.getElementById('portal-student-name')?.value.trim() || '';
                const classVal = document.getElementById('portal-student-class')?.value.trim() || '';
                if (!nameVal) {
                    this.showToast('Halo! Tuliskan namamu terlebih dahulu ya 😊', 'warning');
                    document.getElementById('portal-student-name')?.focus();
                    return;
                }
                sfx.correct();
                this.state.role = 'student';
                this.state.playerName = nameVal;
                this.state.playerClass = classVal || 'Umum';
                this.saveToStorage();
                this.goHome();
            }

            enterAsTeacher(target = 'home') {
                if (!this.state.isTeacherAuthenticated) {
                    this.openAdminLoginModal(target);
                    return;
                }
                sfx.click();
                this.state.role = 'teacher';
                this.saveToStorage();
                this.navigateTeacherTarget(target);
            }

            /**
             * ============================================================================
             * 3B. JENDELA KHUSUS SISWA & LOBI PERMAINAN (PILIH 5 MODE GAME)
             * ============================================================================
             */
            renderHome() {
                const main = document.getElementById('app-main');
                const isMinimal = this.state.theme === 'minimal';
                const cardSubText = isMinimal ? 'text-slate-600' : 'text-white/80';
                const isTeacher = this.state.isTeacherAuthenticated && this.state.role === 'teacher';

                const modes = [
                    {
                        id: 'quiz',
                        title: 'Kuis Pilihan Ganda',
                        subtitle: 'Quiz Show',
                        desc: this.state.settings.allowSecondChance
                            ? 'Jawab cepat dengan fitur Kesempatan Kedua (2x Coba) & kombo skor!'
                            : 'Jawab cepat sebelum waktu habis! Kumpulkan kombo beruntun untuk poin ekstra.',
                        icon: 'fa-bolt',
                        gradient: 'from-violet-600 to-indigo-600',
                        badge: this.state.settings.allowSecondChance ? '2x Kesempatan Aktif' : 'Populer'
                    },
                    {
                        id: 'box',
                        title: 'Kotak Misteri',
                        subtitle: 'Open the Box',
                        desc: 'Pilih dan buka kotak bernomor warna-warni satu per satu untuk mengungkap soal kejutan.',
                        icon: 'fa-box-open',
                        gradient: 'from-amber-400 to-orange-600',
                        badge: 'Seru di Kelas'
                    },
                    {
                        id: 'wheel',
                        title: 'Roda Acak',
                        subtitle: 'Random Wheel',
                        desc: 'Putar roda keberuntungan untuk menentukan pertanyaan atau giliran siswa secara acak.',
                        icon: 'fa-dharmachakra',
                        gradient: 'from-emerald-500 to-teal-600',
                        badge: 'Interaktif'
                    },
                    {
                        id: 'flashcards',
                        title: 'Kartu Balik 3D',
                        subtitle: 'Flip Tiles',
                        desc: 'Balik kartu untuk menguji ingatan, baca pembahasan, dan tandai materi yang sudah dikuasai.',
                        icon: 'fa-clone',
                        gradient: 'from-sky-500 to-blue-600',
                        badge: 'Belajar Mandiri'
                    },
                    {
                        id: 'matchup',
                        title: 'Mencocokkan Pasangan',
                        subtitle: 'Match Up',
                        desc: 'Hubungkan setiap pertanyaan di sisi kiri dengan jawaban yang tepat di sisi kanan secepat mungkin.',
                        icon: 'fa-puzzle-piece',
                        gradient: 'from-rose-500 to-pink-600',
                        badge: 'Tantangan Waktu'
                    }
                ];

                main.innerHTML = `
                    <div class="animate-pop space-y-7">
                        <!-- Banner Jendela Khusus Siswa / Ruang Guru -->
                        <div class="glass-panel rounded-3xl p-6 sm:p-7 flex flex-col lg:flex-row items-center justify-between gap-5 border-2 ${isTeacher ? 'border-indigo-400/50' : 'border-amber-300/50'}">
                            <div class="flex items-center gap-4 text-center sm:text-left">
                                <div class="w-16 h-16 rounded-3xl ${isTeacher ? 'bg-indigo-500 text-white' : 'bg-amber-300 text-slate-950'} flex items-center justify-center text-4xl shadow-lg shrink-0 animate-float">
                                    ${isTeacher ? '👩‍🏫' : this.state.playerAvatar}
                                </div>
                                <div class="space-y-1">
                                    <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2">
                                        <span class="px-3 py-0.5 rounded-full text-xs font-extrabold ${isTeacher ? 'bg-indigo-500 text-white' : 'bg-amber-300 text-slate-950'}">
                                            ${isTeacher ? 'Panel Kontrol Admin / Guru' : `Jendela Khusus Siswa • Kelas ${this.escapeHtml(this.state.playerClass)}`}
                                        </span>
                                        ${this.state.settings.allowSecondChance ? `
                                            <span class="px-3 py-0.5 rounded-full text-xs font-bold bg-emerald-500/25 border border-emerald-300/40 text-emerald-200">
                                                <i class="fa-solid fa-rotate-right"></i> Kesempatan 2x Jawab Aktif
                                            </span>
                                        ` : ''}
                                    </div>
                                    <h2 class="font-display text-2xl sm:text-3xl font-bold">
                                        Halo, ${isTeacher ? 'Admin / Bapak & Ibu Guru' : this.escapeHtml(this.state.playerName)}!
                                    </h2>
                                    <p class="text-xs sm:text-sm ${cardSubText}">
                                        ${isTeacher
                                            ? 'Anda dapat menguji coba semua mode permainan atau mengelola bank soal & rekap nilai siswa.'
                                            : `Selamat belajar! Pilih salah satu dari 5 permainan seru di bawah untuk mengerjakan <b>${this.escapeHtml(this.state.title)}</b>.`}
                                    </p>
                                </div>
                            </div>

                            <div class="flex flex-wrap items-center justify-center gap-2.5">
                                <button onclick="app.goPortal()" class="btn-arcade bg-white/15 hover:bg-white/25 px-4 py-2.5 rounded-2xl text-xs font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-user-pen text-amber-300"></i> ${isTeacher ? 'Ke Portal Awal' : 'Ganti Nama / Avatar'}
                                </button>
                                ${isTeacher ? `
                                    <button onclick="app.openEditor()" class="btn-arcade bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2.5 rounded-2xl text-xs font-bold flex items-center gap-2">
                                        <i class="fa-solid fa-pen-to-square"></i> Kelola Bank Soal
                                    </button>
                                    <button onclick="app.openSettingsModal()" class="btn-arcade bg-amber-400 hover:bg-amber-300 text-slate-950 px-4 py-2.5 rounded-2xl text-xs font-bold flex items-center gap-2">
                                        <i class="fa-solid fa-gear"></i> Pengaturan Sistem
                                    </button>
                                ` : ''}
                            </div>
                        </div>

                        <!-- Grid 5 Pilihan Mode Permainan -->
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <h3 class="font-display text-xl sm:text-2xl font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-shapes text-amber-300"></i> Pilih Mode Permainan
                                </h3>
                                <span class="text-xs opacity-80 font-bold">
                                    Timer: ${this.state.settings.timePerQuestion > 0 ? this.state.settings.timePerQuestion + ' dtk/soal' : 'Tanpa Batas Waktu'}
                                </span>
                            </div>

                            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                                ${modes.map(m => `
                                    <button onclick="app.startMode('${m.id}')"
                                        class="group text-left glass-panel rounded-3xl p-6 hover:border-amber-300 transition-all duration-300 hover:-translate-y-1.5 flex flex-col justify-between relative overflow-hidden">
                                        <div>
                                            <div class="flex items-start justify-between mb-4">
                                                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br ${m.gradient} text-white flex items-center justify-center text-2xl shadow-lg group-hover:scale-110 transition-transform">
                                                    <i class="fa-solid ${m.icon}"></i>
                                                </div>
                                                <span class="text-[11px] font-extrabold px-2.5 py-1 rounded-full bg-white/15 border border-white/20">
                                                    ${m.badge}
                                                </span>
                                            </div>
                                            <div class="text-xs font-extrabold uppercase tracking-wider text-amber-300 mb-0.5">${m.subtitle}</div>
                                            <h4 class="font-display text-xl font-bold mb-2 group-hover:text-amber-200 transition-colors">${m.title}</h4>
                                            <p class="text-xs sm:text-sm ${cardSubText} leading-relaxed mb-5">${m.desc}</p>
                                        </div>

                                        <div class="flex items-center justify-between pt-3 border-t border-white/15 text-sm font-extrabold text-emerald-300">
                                            <span>Mulai Bermain</span>
                                            <span class="w-8 h-8 rounded-full bg-emerald-400/20 flex items-center justify-center group-hover:translate-x-1 transition-transform">
                                                <i class="fa-solid fa-play text-xs"></i>
                                            </span>
                                        </div>
                                    </button>
                                `).join('')}
                            </div>
                        </div>
                    </div>
                `;
            }

            preparePlayableQuestions() {
                let list = JSON.parse(JSON.stringify(this.state.questions));
                if (this.state.settings.shuffleQuestions) {
                    list = this.shuffleArray(list);
                }
                if (this.state.settings.shuffleOptions) {
                    list = list.map(q => {
                        const correctText = q.options[q.correctIndex];
                        const shuffledOpts = this.shuffleArray(q.options);
                        return {
                            ...q,
                            options: shuffledOpts,
                            correctIndex: shuffledOpts.indexOf(correctText)
                        };
                    });
                }
                return list;
            }

            startMode(modeId) {
                if (this.state.questions.length === 0) {
                    this.showToast('Bank soal masih kosong! Hubungi Guru untuk menambahkan soal.', 'error');
                    if (this.state.isTeacherAuthenticated && this.state.role === 'teacher') this.openEditor();
                    return;
                }
                sfx.click();
                this.clearTimers();

                switch (modeId) {
                    case 'quiz': this.initQuizShow(); break;
                    case 'box': this.initOpenTheBox(); break;
                    case 'wheel': this.initRandomWheel(); break;
                    case 'flashcards': this.initFlashcards(); break;
                    case 'matchup': this.initMatchUp(); break;
                }
            }

            /**
             * ============================================================================
             * 4. MODE 1: KUIS PILIHAN GANDA (MENDUKUNG A–E & KESEMPATAN MENJAWAB 2 KALI)
             * ============================================================================
             */
            initQuizShow() {
                this.state.currentView = 'quiz';
                this.game = {
                    questions: this.preparePlayableQuestions(),
                    index: 0,
                    score: 0,
                    combo: 0,
                    maxCombo: 0,
                    correctCount: 0,
                    secondChanceUsedCount: 0,
                    attemptsOnCurrent: 0,
                    wrongTriedIndices: new Set(),
                    timeLeft: this.state.settings.timePerQuestion,
                    startTime: Date.now(),
                    answered: false
                };
                this.renderQuizQuestion();
            }

            renderQuizQuestion() {
                this.clearTimers();
                const q = this.game.questions[this.game.index];
                const hasTimer = this.state.settings.timePerQuestion > 0;
                this.game.timeLeft = this.state.settings.timePerQuestion;
                this.game.answered = false;
                this.game.attemptsOnCurrent = 0;
                this.game.wrongTriedIndices = new Set();

                const optionStyles = [
                    { label: 'A', bg: 'bg-rose-600 hover:bg-rose-500' },
                    { label: 'B', bg: 'bg-sky-600 hover:bg-sky-500' },
                    { label: 'C', bg: 'bg-amber-400 hover:bg-amber-300 text-slate-950' },
                    { label: 'D', bg: 'bg-emerald-600 hover:bg-emerald-500' },
                    { label: 'E', bg: 'bg-purple-600 hover:bg-purple-500' }
                ];

                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-4xl mx-auto w-full space-y-5 animate-pop">
                        <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
                            <button onclick="app.goHome()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                <i class="fa-solid fa-arrow-left"></i> Keluar
                            </button>

                            <div class="flex items-center gap-4 sm:gap-6">
                                <div class="text-center">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Soal</div>
                                    <div class="font-display text-lg font-bold">${this.game.index + 1} / ${this.game.questions.length}</div>
                                </div>
                                <div class="text-center">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Skor</div>
                                    <div id="quiz-score" class="font-display text-lg font-bold text-amber-300">${this.game.score}</div>
                                </div>
                                <div class="text-center">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Kombo</div>
                                    <div id="quiz-combo" class="font-display text-lg font-bold text-emerald-300">${this.game.combo}x 🔥</div>
                                </div>
                            </div>

                            <div class="flex items-center gap-2 bg-black/30 px-4 py-2 rounded-xl border border-white/15">
                                <i class="fa-solid fa-stopwatch text-amber-300"></i>
                                <span id="quiz-timer-text" class="font-display text-xl font-bold w-8 text-center">
                                    ${hasTimer ? this.game.timeLeft : '∞'}
                                </span>
                            </div>
                        </div>

                        ${hasTimer ? `
                            <div class="w-full h-2.5 bg-white/15 rounded-full overflow-hidden">
                                <div id="quiz-timer-bar" class="h-full bg-gradient-to-r from-emerald-400 via-amber-300 to-rose-500 transition-all duration-1000 linear" style="width: 100%"></div>
                            </div>
                        ` : ''}

                        <div id="quiz-card" class="glass-panel rounded-3xl p-6 sm:p-9 text-center shadow-2xl relative">
                            <div class="flex flex-wrap items-center justify-center gap-2 mb-4">
                                <span class="inline-block px-3 py-1 rounded-full bg-indigo-500/35 border border-indigo-300/40 text-xs font-extrabold">
                                    Pertanyaan #${this.game.index + 1}
                                </span>
                                <span id="quiz-attempt-badge" class="inline-block px-3 py-1 rounded-full bg-amber-300/20 border border-amber-300/40 text-amber-200 text-xs font-extrabold">
                                    ${this.state.settings.allowSecondChance ? '✨ Kesempatan: 2x Percobaan' : '1x Percobaan'}
                                </span>
                            </div>
                            <h2 class="font-display text-xl sm:text-3xl font-bold leading-snug">
                                ${this.escapeHtml(q.question)}
                            </h2>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
                            ${q.options.map((opt, idx) => {
                                const st = optionStyles[idx % 5];
                                const isLastOdd = (q.options.length % 2 === 1 && idx === q.options.length - 1);
                                return `
                                    <button id="quiz-opt-${idx}" onclick="app.handleQuizAnswer(${idx})"
                                        class="btn-arcade ${st.bg} ${isLastOdd ? 'md:col-span-2' : ''} p-4 sm:p-5 rounded-2xl text-left flex items-center gap-4 font-bold text-base sm:text-lg transition-all">
                                        <span class="w-10 h-10 rounded-xl bg-black/25 flex items-center justify-center shrink-0 font-display text-lg">
                                            ${st.label}
                                        </span>
                                        <span class="flex-1 leading-snug">${this.escapeHtml(opt)}</span>
                                    </button>
                                `;
                            }).join('')}
                        </div>

                        <div id="quiz-feedback" class="hidden glass-panel rounded-2xl p-5 border-l-4 border-amber-300 flex flex-col sm:flex-row items-center justify-between gap-4 animate-pop">
                            <div class="space-y-1 text-center sm:text-left">
                                <div id="quiz-feedback-title" class="font-display text-lg font-bold"></div>
                                <p id="quiz-feedback-exp" class="text-xs sm:text-sm opacity-90"></p>
                            </div>
                            <button onclick="app.nextQuizQuestion()" class="btn-arcade bg-amber-400 hover:bg-amber-300 text-slate-950 px-6 py-3 rounded-xl font-bold text-sm shrink-0 flex items-center gap-2">
                                <span>${this.game.index + 1 < this.game.questions.length ? 'Soal Berikutnya' : 'Lihat Hasil Akhir'}</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>
                    </div>
                `;

                if (hasTimer) {
                    this.timerInterval = setInterval(() => {
                        if (this.game.answered) return;
                        this.game.timeLeft--;
                        const timerEl = document.getElementById('quiz-timer-text');
                        const barEl = document.getElementById('quiz-timer-bar');
                        if (timerEl) timerEl.textContent = Math.max(0, this.game.timeLeft);
                        if (barEl) {
                            const pct = Math.max(0, (this.game.timeLeft / this.state.settings.timePerQuestion) * 100);
                            barEl.style.width = `${pct}%`;
                        }

                        if (this.game.timeLeft <= 5 && this.game.timeLeft > 0) sfx.tick();
                        if (this.game.timeLeft <= 0) this.handleQuizAnswer(-1, true);
                    }, 1000);
                }
            }

            handleQuizAnswer(selectedIdx, isTimeout = false) {
                if (this.game.answered) return;
                if (this.game.wrongTriedIndices.has(selectedIdx)) return;

                const q = this.game.questions[this.game.index];
                const isCorrect = selectedIdx === q.correctIndex;
                this.game.attemptsOnCurrent++;

                if (!isCorrect && !isTimeout && this.state.settings.allowSecondChance && this.game.attemptsOnCurrent === 1) {
                    sfx.secondChance();
                    this.game.wrongTriedIndices.add(selectedIdx);
                    this.game.secondChanceUsedCount++;

                    const wrongBtn = document.getElementById(`quiz-opt-${selectedIdx}`);
                    if (wrongBtn) {
                        wrongBtn.disabled = true;
                        wrongBtn.className = 'p-4 sm:p-5 rounded-2xl text-left flex items-center gap-4 font-bold text-base sm:text-lg bg-rose-900/70 text-rose-200 border border-rose-400/50 opacity-60 line-through animate-shake cursor-not-allowed';
                    }

                    const badge = document.getElementById('quiz-attempt-badge');
                    if (badge) {
                        badge.className = 'inline-block px-3 py-1 rounded-full bg-amber-400 text-slate-950 text-xs font-extrabold animate-bounce';
                        badge.innerHTML = '⚡ Kesempatan Kedua! Pilih jawaban yang lain';
                    }

                    this.showToast('Belum tepat! Kamu masih punya 1 kesempatan lagi 💪', 'warning');
                    return;
                }

                this.game.answered = true;
                this.clearTimers();

                q.options.forEach((_, idx) => {
                    const btn = document.getElementById(`quiz-opt-${idx}`);
                    if (!btn) return;
                    btn.disabled = true;
                    if (idx === q.correctIndex) {
                        btn.className = 'p-4 sm:p-5 rounded-2xl text-left flex items-center gap-4 font-bold text-base sm:text-lg bg-emerald-500 text-white ring-4 ring-emerald-200 scale-[1.01] transition-all';
                    } else if (idx === selectedIdx && !isCorrect) {
                        btn.className = 'p-4 sm:p-5 rounded-2xl text-left flex items-center gap-4 font-bold text-base sm:text-lg bg-rose-700 text-white opacity-90 animate-shake';
                    } else {
                        btn.classList.add('opacity-40');
                    }
                });

                const fbBox = document.getElementById('quiz-feedback');
                const fbTitle = document.getElementById('quiz-feedback-title');
                const fbExp = document.getElementById('quiz-feedback-exp');

                if (isCorrect) {
                    sfx.correct();
                    this.game.combo++;
                    if (this.game.combo > this.game.maxCombo) this.game.maxCombo = this.game.combo;
                    this.game.correctCount++;

                    const hasTimer = this.state.settings.timePerQuestion > 0;
                    const timeBonus = hasTimer ? Math.round((this.game.timeLeft / this.state.settings.timePerQuestion) * 50) : 25;
                    const comboBonus = (this.game.combo - 1) * 20;
                    const multiplier = (this.game.attemptsOnCurrent === 2) ? Number(this.state.settings.secondChanceRatio || 0.5) : 1;
                    const earned = Math.round((100 + timeBonus + comboBonus) * multiplier);
                    this.game.score += earned;

                    const attemptNote = this.game.attemptsOnCurrent === 2 ? ' (Percobaan ke-2)' : '';
                    fbTitle.innerHTML = `<span class="text-emerald-300"><i class="fa-solid fa-circle-check"></i> Tepat Sekali${attemptNote}! (+${earned} Poin)</span>`;
                } else {
                    sfx.wrong();
                    this.game.combo = 0;
                    const card = document.getElementById('quiz-card');
                    if (card) card.classList.add('animate-shake');
                    fbTitle.innerHTML = isTimeout
                        ? `<span class="text-amber-300"><i class="fa-solid fa-hourglass-end"></i> Waktu Habis!</span>`
                        : `<span class="text-rose-300"><i class="fa-solid fa-circle-xmark"></i> Kesempatan Habis!</span>`;
                }

                document.getElementById('quiz-score').textContent = this.game.score;
                document.getElementById('quiz-combo').textContent = `${this.game.combo}x 🔥`;

                if (this.state.settings.showExplanation) {
                    fbExp.textContent = q.explanation || `Jawaban yang benar adalah: ${q.options[q.correctIndex]}`;
                } else {
                    fbExp.textContent = `Jawaban yang benar: ${q.options[q.correctIndex]}`;
                }
                fbBox.classList.remove('hidden');
            }

            nextQuizQuestion() {
                sfx.click();
                this.game.index++;
                if (this.game.index < this.game.questions.length) {
                    this.renderQuizQuestion();
                } else {
                    const duration = Math.max(1, Math.round((Date.now() - this.game.startTime) / 1000));
                    this.recordScore(
                        'Kuis Pilihan Ganda',
                        this.game.score,
                        this.game.correctCount,
                        this.game.questions.length,
                        duration,
                        this.game.secondChanceUsedCount
                    );
                    this.renderResultScreen();
                }
            }

            /**
             * ============================================================================
             * 5. MODE 2: KOTAK MISTERI (OPEN THE BOX - MENDUKUNG A–E & 2x JAWAB)
             * ============================================================================
             */
            initOpenTheBox() {
                this.state.currentView = 'box';
                const prepared = this.preparePlayableQuestions();
                this.game = {
                    boxes: prepared.map((q, idx) => ({
                        number: idx + 1,
                        question: q,
                        opened: false,
                        isCorrect: null
                    })),
                    activeBoxIdx: null,
                    attemptsOnBox: 0,
                    secondChanceUsedCount: 0,
                    score: 0,
                    correctCount: 0,
                    startTime: Date.now()
                };
                this.renderBoxGrid();
            }

            renderBoxGrid() {
                const boxColors = [
                    'from-rose-500 to-red-600',
                    'from-amber-400 to-orange-500',
                    'from-emerald-400 to-teal-600',
                    'from-sky-400 to-blue-600',
                    'from-violet-500 to-purple-600',
                    'from-pink-500 to-rose-600'
                ];

                const openedCount = this.game.boxes.filter(b => b.opened).length;
                const total = this.game.boxes.length;

                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-5xl mx-auto w-full space-y-6 animate-pop">
                        <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
                            <button onclick="app.goHome()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                <i class="fa-solid fa-arrow-left"></i> Kembali
                            </button>
                            <div class="text-center">
                                <h2 class="font-display text-xl sm:text-2xl font-bold text-amber-300">
                                    <i class="fa-solid fa-box-open"></i> Kotak Misteri
                                </h2>
                                <p class="text-xs opacity-80">Klik salah satu kotak tertutup untuk membuka pertanyaan!</p>
                            </div>
                            <div class="flex items-center gap-4">
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Terbuka</div>
                                    <div class="font-display font-bold">${openedCount} / ${total}</div>
                                </div>
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Skor</div>
                                    <div class="font-display text-lg font-bold text-emerald-300">${this.game.score}</div>
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4 sm:gap-6">
                            ${this.game.boxes.map((box, idx) => {
                                const grad = boxColors[idx % boxColors.length];
                                if (box.opened) {
                                    return `
                                        <div class="opened glass-panel rounded-3xl aspect-square flex flex-col items-center justify-center p-4 text-center opacity-80 border-2 ${box.isCorrect ? 'border-emerald-300/60' : 'border-rose-400/60'}">
                                            <div class="w-12 h-12 rounded-2xl ${box.isCorrect ? 'bg-emerald-500/25 text-emerald-300' : 'bg-rose-500/25 text-rose-300'} flex items-center justify-center text-2xl mb-2">
                                                <i class="fa-solid ${box.isCorrect ? 'fa-check' : 'fa-xmark'}"></i>
                                            </div>
                                            <span class="font-display font-bold text-lg">Kotak #${box.number}</span>
                                            <span class="text-xs opacity-80">${box.isCorrect ? 'Berhasil' : 'Selesai'}</span>
                                        </div>
                                    `;
                                }
                                return `
                                    <button onclick="app.openSingleBox(${idx})"
                                        class="mystery-box btn-arcade bg-gradient-to-br ${grad} rounded-3xl aspect-square flex flex-col items-center justify-center p-4 text-white shadow-xl relative overflow-hidden group">
                                        <i class="fa-solid fa-gift text-3xl sm:text-4xl mb-2 opacity-90 group-hover:scale-110 transition-transform"></i>
                                        <span class="font-display text-4xl sm:text-5xl font-bold drop-shadow">${box.number}</span>
                                        <span class="text-[11px] font-bold uppercase tracking-wider mt-1 bg-black/25 px-2.5 py-0.5 rounded-full">Buka Kotak</span>
                                    </button>
                                `;
                            }).join('')}
                        </div>
                    </div>

                    <div id="box-question-modal" class="fixed inset-0 bg-black/80 backdrop-blur-md z-50 hidden items-center justify-center p-4">
                        <div id="box-modal-content" class="bg-slate-900 border border-white/20 text-white rounded-3xl max-w-2xl w-full p-6 sm:p-8 shadow-2xl animate-pop max-h-[90vh] overflow-y-auto">
                        </div>
                    </div>
                `;
            }

            openSingleBox(idx) {
                const box = this.game.boxes[idx];
                if (box.opened) return;
                sfx.flip();
                this.game.activeBoxIdx = idx;
                this.game.attemptsOnBox = 0;

                const modal = document.getElementById('box-question-modal');
                const content = document.getElementById('box-modal-content');
                const q = box.question;

                content.innerHTML = `
                    <div class="flex items-center justify-between mb-4">
                        <span class="px-3 py-1 rounded-full bg-amber-400/20 text-amber-300 border border-amber-300/30 text-xs font-bold">
                            <i class="fa-solid fa-box-open mr-1"></i> Kotak Misteri #${box.number}
                        </span>
                        <span id="box-attempt-info" class="text-xs text-slate-300 font-bold">
                            ${this.state.settings.allowSecondChance ? '✨ 2x Kesempatan' : 'Nilai: 150 Poin'}
                        </span>
                    </div>
                    <h3 class="font-display text-xl sm:text-2xl font-bold mb-5 leading-snug">${this.escapeHtml(q.question)}</h3>
                    <div class="space-y-2.5 mb-5">
                        ${q.options.map((opt, oIdx) => `
                            <button id="box-opt-${oIdx}" onclick="app.answerBoxQuestion(${oIdx})"
                                class="w-full text-left p-3.5 rounded-2xl bg-slate-800 hover:bg-indigo-600 border border-slate-700 font-semibold transition flex items-center gap-3 text-sm sm:text-base">
                                <span class="w-8 h-8 rounded-lg bg-black/35 flex items-center justify-center font-display font-bold text-amber-300 shrink-0">
                                    ${String.fromCharCode(65 + oIdx)}
                                </span>
                                <span>${this.escapeHtml(opt)}</span>
                            </button>
                        `).join('')}
                    </div>
                    <div id="box-feedback" class="hidden p-4 rounded-2xl bg-white/5 border border-white/10 space-y-3">
                        <div id="box-fb-status" class="font-display font-bold text-lg"></div>
                        <p class="text-xs sm:text-sm text-slate-300">${this.state.settings.showExplanation ? this.escapeHtml(q.explanation || '') : ''}</p>
                        <div class="flex justify-end">
                            <button onclick="app.closeBoxModal()" class="btn-arcade bg-amber-400 text-slate-950 px-5 py-2.5 rounded-xl font-bold text-sm">
                                Lanjutkan &rarr;
                            </button>
                        </div>
                    </div>
                `;

                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            answerBoxQuestion(selectedIdx) {
                const idx = this.game.activeBoxIdx;
                const box = this.game.boxes[idx];
                if (box.opened) return;

                const q = box.question;
                const isCorrect = selectedIdx === q.correctIndex;
                this.game.attemptsOnBox++;

                if (!isCorrect && this.state.settings.allowSecondChance && this.game.attemptsOnBox === 1) {
                    sfx.secondChance();
                    this.game.secondChanceUsedCount++;
                    const btn = document.getElementById(`box-opt-${selectedIdx}`);
                    if (btn) {
                        btn.disabled = true;
                        btn.className = 'w-full text-left p-3.5 rounded-2xl bg-rose-950 text-rose-300 border border-rose-500/40 font-semibold flex items-center gap-3 opacity-60 line-through';
                    }
                    const info = document.getElementById('box-attempt-info');
                    if (info) info.innerHTML = `<span class="text-amber-300">⚡ Kesempatan Kedua!</span>`;
                    this.showToast('Belum tepat! Coba pilih 1 jawaban lagi 💪', 'warning');
                    return;
                }

                box.opened = true;
                box.isCorrect = isCorrect;

                q.options.forEach((_, oIdx) => {
                    const btn = document.getElementById(`box-opt-${oIdx}`);
                    btn.disabled = true;
                    if (oIdx === q.correctIndex) {
                        btn.className = 'w-full text-left p-3.5 rounded-2xl bg-emerald-600 text-white border border-emerald-400 font-bold flex items-center gap-3';
                    } else if (oIdx === selectedIdx && !isCorrect) {
                        btn.className = 'w-full text-left p-3.5 rounded-2xl bg-rose-700 text-white border border-rose-500 font-bold flex items-center gap-3';
                    } else {
                        btn.classList.add('opacity-40');
                    }
                });

                const fbStatus = document.getElementById('box-fb-status');
                if (isCorrect) {
                    sfx.correct();
                    const mult = (this.game.attemptsOnBox === 2) ? Number(this.state.settings.secondChanceRatio || 0.5) : 1;
                    const pts = Math.round(150 * mult);
                    this.game.score += pts;
                    this.game.correctCount++;
                    fbStatus.innerHTML = `<span class="text-emerald-400"><i class="fa-solid fa-circle-check"></i> Benar! +${pts} Poin</span>`;
                } else {
                    sfx.wrong();
                    fbStatus.innerHTML = `<span class="text-rose-400"><i class="fa-solid fa-circle-xmark"></i> Belum Tepat!</span>`;
                }

                document.getElementById('box-feedback').classList.remove('hidden');
            }

            closeBoxModal() {
                sfx.click();
                this.closeModal('box-question-modal');
                const allOpened = this.game.boxes.every(b => b.opened);
                if (allOpened) {
                    const duration = Math.max(1, Math.round((Date.now() - this.game.startTime) / 1000));
                    this.recordScore('Kotak Misteri', this.game.score, this.game.correctCount, this.game.boxes.length, duration, this.game.secondChanceUsedCount);
                    this.renderResultScreen();
                } else {
                    this.renderBoxGrid();
                }
            }

            /**
             * ============================================================================
             * 6. MODE 3: RODA ACAK (RANDOM WHEEL)
             * ============================================================================
             */
            initRandomWheel() {
                this.state.currentView = 'wheel';
                const prepared = this.preparePlayableQuestions();
                this.game = {
                    items: prepared.map((q, idx) => ({
                        id: q.id,
                        label: `Soal #${idx + 1}`,
                        question: q
                    })),
                    angle: 0,
                    isSpinning: false,
                    selectedIndex: null,
                    score: 0,
                    answeredCount: 0,
                    correctCount: 0,
                    startTime: Date.now()
                };
                this.renderWheelView();
            }

            renderWheelView() {
                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-5xl mx-auto w-full space-y-6 animate-pop">
                        <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
                            <button onclick="app.goHome()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                <i class="fa-solid fa-arrow-left"></i> Kembali
                            </button>
                            <div class="text-center">
                                <h2 class="font-display text-xl sm:text-2xl font-bold text-emerald-300">
                                    <i class="fa-solid fa-dharmachakra"></i> Roda Acak Interaktif
                                </h2>
                                <p class="text-xs opacity-80">Putar roda untuk memilih pertanyaan secara acak!</p>
                            </div>
                            <div class="flex items-center gap-4">
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Sisa Item</div>
                                    <div id="wheel-remaining" class="font-display font-bold">${this.game.items.length}</div>
                                </div>
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Skor</div>
                                    <div id="wheel-score" class="font-display text-lg font-bold text-amber-300">${this.game.score}</div>
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                            <div class="lg:col-span-6 flex flex-col items-center justify-center relative">
                                <div class="relative w-full max-w-[360px] aspect-square flex items-center justify-center">
                                    <div class="absolute -top-3 z-20 text-amber-300 drop-shadow-[0_4px_6px_rgba(0,0,0,0.6)] text-4xl">
                                        <i class="fa-solid fa-caret-down"></i>
                                    </div>
                                    <canvas id="wheel-canvas" class="w-full h-full rounded-full shadow-2xl border-4 border-white/25"></canvas>
                                    <button id="btn-spin-center" onclick="app.spinWheel()"
                                        class="absolute w-20 h-20 rounded-full bg-slate-900 border-4 border-amber-300 text-amber-300 font-display font-bold text-sm shadow-xl hover:scale-105 active:scale-95 transition flex items-center justify-center">
                                        PUTAR
                                    </button>
                                </div>

                                <div class="flex flex-wrap justify-center gap-3 mt-6">
                                    <button id="btn-spin-main" onclick="app.spinWheel()" class="btn-arcade bg-emerald-400 hover:bg-emerald-300 text-slate-950 px-6 py-3 rounded-2xl font-bold flex items-center gap-2">
                                        <i class="fa-solid fa-rotate"></i> Putar Roda
                                    </button>
                                    <button id="btn-eliminate-item" onclick="app.eliminateWheelItem()" disabled
                                        class="btn-arcade bg-rose-600 disabled:opacity-40 text-white px-5 py-3 rounded-2xl font-bold flex items-center gap-2 text-sm">
                                        <i class="fa-solid fa-eraser"></i> Hilangkan Item Terpilih
                                    </button>
                                </div>
                            </div>

                            <div class="lg:col-span-6">
                                <div id="wheel-question-panel" class="glass-panel rounded-3xl p-6 min-h-[320px] flex flex-col justify-center">
                                    <div class="text-center space-y-3 opacity-85">
                                        <div class="w-16 h-16 rounded-2xl bg-amber-300/20 text-amber-300 flex items-center justify-center text-3xl mx-auto">
                                            <i class="fa-solid fa-hand-pointer"></i>
                                        </div>
                                        <h3 class="font-display text-xl font-bold">Siap Memutar?</h3>
                                        <p class="text-sm">Tekan tombol <b>Putar Roda</b> untuk menentukan soal berikutnya secara acak.</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                `;

                this.resizeAndDrawWheel();
            }

            resizeAndDrawWheel() {
                const canvas = document.getElementById('wheel-canvas');
                if (!canvas) return;
                const rect = canvas.parentElement.getBoundingClientRect();
                const size = Math.floor(rect.width);
                canvas.width = size;
                canvas.height = size;
                this.drawWheelCanvas();
            }

            drawWheelCanvas() {
                const canvas = document.getElementById('wheel-canvas');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                const size = canvas.width;
                const center = size / 2;
                const radius = center - 6;

                ctx.clearRect(0, 0, size, size);

                const items = this.game.items;
                if (items.length === 0) {
                    ctx.fillStyle = '#1e293b';
                    ctx.beginPath();
                    ctx.arc(center, center, radius, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.fillStyle = '#fff';
                    ctx.font = 'bold 18px Fredoka';
                    ctx.textAlign = 'center';
                    ctx.fillText('Semua item selesai!', center, center);
                    return;
                }

                const sliceColors = ['#ef4444', '#f59e0b', '#10b981', '#0ea5e9', '#8b5cf6', '#ec4899', '#14b8a6', '#f97316'];
                const arc = (Math.PI * 2) / items.length;

                items.forEach((item, i) => {
                    const startAngle = this.game.angle + i * arc;
                    const endAngle = startAngle + arc;

                    ctx.beginPath();
                    ctx.moveTo(center, center);
                    ctx.arc(center, center, radius, startAngle, endAngle);
                    ctx.closePath();
                    ctx.fillStyle = sliceColors[i % sliceColors.length];
                    ctx.fill();
                    ctx.lineWidth = 2;
                    ctx.strokeStyle = 'rgba(255,255,255,0.4)';
                    ctx.stroke();

                    ctx.save();
                    ctx.translate(center, center);
                    ctx.rotate(startAngle + arc / 2);
                    ctx.textAlign = 'right';
                    ctx.fillStyle = '#ffffff';
                    ctx.font = `bold ${Math.max(13, Math.floor(size / 22))}px Fredoka, sans-serif`;
                    ctx.shadowColor = 'rgba(0,0,0,0.5)';
                    ctx.shadowBlur = 4;
                    ctx.fillText(item.label, radius - 22, 5);
                    ctx.restore();
                });
            }

            spinWheel() {
                if (this.game.isSpinning || this.game.items.length === 0) return;
                sfx.click();
                this.game.isSpinning = true;
                this.game.selectedIndex = null;

                const elimBtn = document.getElementById('btn-eliminate-item');
                if (elimBtn) elimBtn.disabled = true;

                const spinDuration = 3000;
                const startAngle = this.game.angle;
                const extraRotations = (5 + Math.random() * 4) * Math.PI * 2;
                const targetAngle = startAngle + extraRotations;
                const startTime = performance.now();
                let lastTickSector = -1;

                const animateSpin = (now) => {
                    const elapsed = now - startTime;
                    const progress = Math.min(elapsed / spinDuration, 1);
                    const ease = 1 - Math.pow(1 - progress, 3);
                    this.game.angle = startAngle + (targetAngle - startAngle) * ease;
                    this.drawWheelCanvas();

                    const arc = (Math.PI * 2) / this.game.items.length;
                    const currentSector = Math.floor(((this.game.angle % (Math.PI * 2)) + Math.PI * 2) / arc);
                    if (currentSector !== lastTickSector) {
                        sfx.tick();
                        lastTickSector = currentSector;
                    }

                    if (progress < 1) {
                        requestAnimationFrame(animateSpin);
                    } else {
                        this.game.isSpinning = false;
                        const normalized = (this.game.angle % (Math.PI * 2) + Math.PI * 2) % (Math.PI * 2);
                        const pointerAngle = (Math.PI * 1.5 - normalized + Math.PI * 2) % (Math.PI * 2);
                        const chosenIdx = Math.floor(pointerAngle / arc) % this.game.items.length;

                        this.game.selectedIndex = chosenIdx;
                        if (elimBtn) elimBtn.disabled = false;
                        sfx.correct();
                        this.renderWheelSelectedQuestion(chosenIdx);
                    }
                };

                requestAnimationFrame(animateSpin);
            }

            renderWheelSelectedQuestion(idx) {
                const item = this.game.items[idx];
                if (!item) return;
                const q = item.question;
                const panel = document.getElementById('wheel-question-panel');

                panel.innerHTML = `
                    <div class="space-y-3.5 animate-pop">
                        <div class="flex items-center justify-between">
                            <span class="px-3 py-1 rounded-full bg-amber-300 text-slate-950 font-bold text-xs">
                                Terpilih: ${this.escapeHtml(item.label)}
                            </span>
                            <span class="text-xs opacity-80">+120 Poin</span>
                        </div>
                        <h3 class="font-display text-lg sm:text-xl font-bold leading-snug">
                            ${this.escapeHtml(q.question)}
                        </h3>
                        <div class="space-y-2">
                            ${q.options.map((opt, oIdx) => `
                                <button id="wheel-opt-${oIdx}" onclick="app.answerWheelQuestion(${oIdx})"
                                    class="w-full text-left p-3 rounded-xl bg-white/15 hover:bg-indigo-600 border border-white/20 text-xs sm:text-sm font-semibold transition flex items-center gap-3">
                                    <span class="w-7 h-7 rounded-lg bg-black/35 flex items-center justify-center font-display font-bold text-amber-300 shrink-0">
                                        ${String.fromCharCode(65 + oIdx)}
                                    </span>
                                    <span>${this.escapeHtml(opt)}</span>
                                </button>
                            `).join('')}
                        </div>
                        <div id="wheel-fb" class="hidden pt-1 text-xs sm:text-sm font-semibold"></div>
                    </div>
                `;
            }

            answerWheelQuestion(selectedIdx) {
                const idx = this.game.selectedIndex;
                if (idx === null) return;
                const item = this.game.items[idx];
                const q = item.question;
                const isCorrect = selectedIdx === q.correctIndex;

                q.options.forEach((_, oIdx) => {
                    const btn = document.getElementById(`wheel-opt-${oIdx}`);
                    if (!btn) return;
                    btn.disabled = true;
                    if (oIdx === q.correctIndex) {
                        btn.className = 'w-full text-left p-3 rounded-xl bg-emerald-600 text-white font-bold text-xs sm:text-sm flex items-center gap-3';
                    } else if (oIdx === selectedIdx && !isCorrect) {
                        btn.className = 'w-full text-left p-3 rounded-xl bg-rose-700 text-white font-bold text-xs sm:text-sm flex items-center gap-3';
                    } else {
                        btn.classList.add('opacity-40');
                    }
                });

                this.game.answeredCount++;
                const fb = document.getElementById('wheel-fb');
                if (isCorrect) {
                    sfx.correct();
                    this.game.score += 120;
                    this.game.correctCount++;
                    fb.innerHTML = `<span class="text-emerald-300"><i class="fa-solid fa-check-circle"></i> Tepat! Klik "Hilangkan Item Terpilih" agar tidak terputar lagi.</span>`;
                } else {
                    sfx.wrong();
                    fb.innerHTML = `<span class="text-rose-300"><i class="fa-solid fa-times-circle"></i> Kurang tepat! Jawaban benar: ${this.escapeHtml(q.options[q.correctIndex])}</span>`;
                }
                fb.classList.remove('hidden');
                document.getElementById('wheel-score').textContent = this.game.score;
            }

            eliminateWheelItem() {
                if (this.game.selectedIndex === null) return;
                sfx.click();
                this.game.items.splice(this.game.selectedIndex, 1);
                this.game.selectedIndex = null;
                document.getElementById('btn-eliminate-item').disabled = true;
                document.getElementById('wheel-remaining').textContent = this.game.items.length;
                this.drawWheelCanvas();

                if (this.game.items.length === 0) {
                    const duration = Math.max(1, Math.round((Date.now() - this.game.startTime) / 1000));
                    this.recordScore('Roda Acak', this.game.score, this.game.correctCount, this.state.questions.length, duration, 0);
                    this.renderResultScreen();
                } else {
                    this.showToast('Item dihilangkan dari roda!', 'info');
                    document.getElementById('wheel-question-panel').innerHTML = `
                        <div class="text-center space-y-3 opacity-85">
                            <i class="fa-solid fa-check-double text-3xl text-emerald-300"></i>
                            <h3 class="font-display text-xl font-bold">Item Dihilangkan!</h3>
                            <p class="text-sm">Tersisa <b>${this.game.items.length}</b> item di roda. Putar kembali!</p>
                        </div>
                    `;
                }
            }

            /**
             * ============================================================================
             * 7. MODE 4: KARTU BALIK 3D / FLASHCARDS (FLIP TILES)
             * ============================================================================
             */
            initFlashcards() {
                this.state.currentView = 'flashcards';
                const prepared = this.preparePlayableQuestions();
                this.game = {
                    deck: prepared.map((q, idx) => ({ ...q, num: idx + 1 })),
                    index: 0,
                    isFlipped: false,
                    masteredCount: 0,
                    startTime: Date.now()
                };
                this.renderFlashcardView();
            }

            renderFlashcardView() {
                const card = this.game.deck[this.game.index];
                const total = this.game.deck.length;

                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-3xl mx-auto w-full space-y-6 animate-pop">
                        <div class="glass-panel rounded-2xl p-4 flex items-center justify-between">
                            <button onclick="app.goHome()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                <i class="fa-solid fa-arrow-left"></i> Kembali
                            </button>
                            <div class="text-center">
                                <h2 class="font-display text-lg sm:text-xl font-bold text-sky-300">
                                    <i class="fa-solid fa-clone"></i> Kartu Balik 3D
                                </h2>
                                <p class="text-xs opacity-80">Kartu ${this.game.index + 1} dari ${total} • Paham: ${this.game.masteredCount}</p>
                            </div>
                            <span class="px-3 py-1 rounded-xl bg-sky-500/25 text-sky-200 font-bold text-xs">#${card.num}</span>
                        </div>

                        <div class="perspective-1000 w-full h-[340px] sm:h-[380px] cursor-pointer" onclick="app.flipCard()">
                            <div id="flashcard-el" class="flip-card w-full h-full ${this.game.isFlipped ? 'flipped' : ''}">
                                <div class="flip-card-inner shadow-2xl">
                                    <div class="flip-card-front glass-panel p-8 flex flex-col items-center justify-between text-center border-2 border-sky-300/40">
                                        <span class="px-3 py-1 rounded-full bg-sky-500/25 text-sky-200 text-xs font-bold uppercase tracking-wider">
                                            Sisi Depan • Pertanyaan
                                        </span>
                                        <h3 class="font-display text-xl sm:text-3xl font-bold leading-relaxed my-auto">
                                            ${this.escapeHtml(card.question)}
                                        </h3>
                                        <div class="text-xs opacity-75 flex items-center gap-2">
                                            <i class="fa-solid fa-rotate"></i> Klik kartu untuk membalik &amp; melihat jawaban
                                        </div>
                                    </div>

                                    <div class="flip-card-back bg-gradient-to-br from-indigo-900 to-slate-900 text-white p-8 flex flex-col items-center justify-between text-center border-2 border-emerald-400/50">
                                        <span class="px-3 py-1 rounded-full bg-emerald-500/25 text-emerald-300 text-xs font-bold uppercase tracking-wider">
                                            Sisi Belakang • Jawaban Benar (${String.fromCharCode(65 + card.correctIndex)})
                                        </span>
                                        <div class="my-auto space-y-4">
                                            <div class="font-display text-xl sm:text-2xl font-bold text-emerald-400">
                                                ${this.escapeHtml(card.options[card.correctIndex])}
                                            </div>
                                            ${card.explanation ? `
                                                <p class="text-xs sm:text-sm text-slate-300 bg-black/35 p-4 rounded-2xl border border-white/10 leading-relaxed">
                                                    <i class="fa-solid fa-lightbulb text-amber-400 mr-1"></i> ${this.escapeHtml(card.explanation)}
                                                </p>
                                            ` : ''}
                                        </div>
                                        <div class="text-xs text-slate-400">Tandai penguasaan Anda di tombol bawah</div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                            <button onclick="app.markFlashcard(false)" class="btn-arcade bg-amber-400 hover:bg-amber-300 text-slate-950 py-3.5 px-4 rounded-2xl font-bold text-sm flex items-center justify-center gap-2">
                                <i class="fa-solid fa-rotate-left"></i> Ulangi Nanti
                            </button>
                            <button onclick="app.flipCard()" class="btn-arcade bg-white/15 hover:bg-white/25 py-3.5 px-4 rounded-2xl font-bold text-sm flex items-center justify-center gap-2 col-span-2 sm:col-span-1 order-first sm:order-none">
                                <i class="fa-solid fa-repeat"></i> Balik Kartu
                            </button>
                            <button onclick="app.markFlashcard(true)" class="btn-arcade bg-emerald-400 hover:bg-emerald-300 text-slate-950 py-3.5 px-4 rounded-2xl font-bold text-sm flex items-center justify-center gap-2">
                                <i class="fa-solid fa-check"></i> Sudah Paham
                            </button>
                        </div>
                    </div>
                `;
            }

            flipCard() {
                sfx.flip();
                this.game.isFlipped = !this.game.isFlipped;
                const el = document.getElementById('flashcard-el');
                if (el) el.classList.toggle('flipped', this.game.isFlipped);
            }

            markFlashcard(understood) {
                if (understood) {
                    sfx.correct();
                    this.game.masteredCount++;
                    this.game.index++;
                } else {
                    sfx.click();
                    const current = this.game.deck.splice(this.game.index, 1)[0];
                    this.game.deck.push(current);
                    this.showToast('Kartu dijadwalkan ulang di akhir tumpukan', 'info');
                }

                this.game.isFlipped = false;

                if (this.game.index >= this.game.deck.length) {
                    const duration = Math.max(1, Math.round((Date.now() - this.game.startTime) / 1000));
                    const score = this.game.masteredCount * 100;
                    this.recordScore('Kartu Balik 3D', score, this.game.masteredCount, this.state.questions.length, duration, 0);
                    this.renderResultScreen();
                } else {
                    this.renderFlashcardView();
                }
            }

            /**
             * ============================================================================
             * 8. MODE 5: MENCOCOKKAN PASANGAN (MATCH UP)
             * ============================================================================
             */
            initMatchUp() {
                this.state.currentView = 'matchup';
                const subset = this.shuffleArray(this.state.questions).slice(0, 6);
                this.game = {
                    pairs: subset.map((q, idx) => ({
                        id: q.id || `m_${idx}`,
                        prompt: q.question,
                        answer: q.options[q.correctIndex]
                    })),
                    leftItems: [],
                    rightItems: [],
                    selectedLeftId: null,
                    matchedIds: new Set(),
                    mistakes: 0,
                    elapsedSec: 0
                };

                this.game.leftItems = this.shuffleArray(this.game.pairs.map(p => ({ id: p.id, text: p.prompt })));
                this.game.rightItems = this.shuffleArray(this.game.pairs.map(p => ({ id: p.id, text: p.answer })));

                this.renderMatchUpView();
                this.timerInterval = setInterval(() => {
                    this.game.elapsedSec++;
                    const el = document.getElementById('matchup-timer');
                    if (el) el.textContent = `${this.game.elapsedSec} dtk`;
                }, 1000);
            }

            renderMatchUpView() {
                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-6xl mx-auto w-full space-y-5 animate-pop">
                        <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-4">
                            <button onclick="app.goHome()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                <i class="fa-solid fa-arrow-left"></i> Kembali
                            </button>
                            <div class="text-center">
                                <h2 class="font-display text-xl sm:text-2xl font-bold text-rose-300">
                                    <i class="fa-solid fa-puzzle-piece"></i> Mencocokkan Pasangan
                                </h2>
                                <p class="text-xs opacity-80">Klik (atau seret) pertanyaan di kiri lalu klik jawaban pasangannya di kanan!</p>
                            </div>
                            <div class="flex items-center gap-4">
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Cocok</div>
                                    <div class="font-display font-bold text-emerald-300">${this.game.matchedIds.size} / ${this.game.pairs.length}</div>
                                </div>
                                <div class="text-right">
                                    <div class="text-[10px] uppercase opacity-75 font-bold">Waktu</div>
                                    <div id="matchup-timer" class="font-display font-bold text-amber-300">${this.game.elapsedSec} dtk</div>
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6">
                            <div class="space-y-3">
                                <div class="text-xs font-bold uppercase tracking-wider opacity-80 px-1">
                                    <i class="fa-solid fa-circle-question text-sky-300 mr-1"></i> 1. Pilih Pertanyaan / Istilah
                                </div>
                                ${this.game.leftItems.map(item => {
                                    const isMatched = this.game.matchedIds.has(item.id);
                                    const isSelected = this.game.selectedLeftId === item.id;
                                    let cls = 'glass-panel hover:border-amber-300 cursor-pointer';
                                    if (isMatched) cls = 'bg-emerald-500/25 border-2 border-emerald-300 opacity-65 cursor-default';
                                    else if (isSelected) cls = 'bg-amber-300 text-slate-950 border-2 border-white scale-[1.01] shadow-lg';

                                    return `
                                        <div draggable="${!isMatched}"
                                            ondragstart="app.onMatchDragStart(event, '${item.id}')"
                                            onclick="app.selectMatchLeft('${item.id}')"
                                            class="${cls} p-4 rounded-2xl transition-all flex items-center justify-between gap-3">
                                            <span class="text-xs sm:text-sm font-bold leading-snug">${this.escapeHtml(item.text)}</span>
                                            ${isMatched
                                                ? '<i class="fa-solid fa-circle-check text-emerald-300 text-lg shrink-0"></i>'
                                                : '<i class="fa-solid fa-grip-vertical opacity-45 shrink-0"></i>'}
                                        </div>
                                    `;
                                }).join('')}
                            </div>

                            <div class="space-y-3">
                                <div class="text-xs font-bold uppercase tracking-wider opacity-80 px-1">
                                    <i class="fa-solid fa-bullseye text-emerald-300 mr-1"></i> 2. Pasangkan dengan Jawaban
                                </div>
                                ${this.game.rightItems.map(item => {
                                    const isMatched = this.game.matchedIds.has(item.id);
                                    const cls = isMatched
                                        ? 'bg-emerald-500/25 border-2 border-emerald-300 opacity-65 cursor-default'
                                        : 'glass-panel hover:border-emerald-300 cursor-pointer';

                                    return `
                                        <div id="match-right-${item.id}"
                                            ondragover="event.preventDefault()"
                                            ondrop="app.onMatchDrop(event, '${item.id}')"
                                            onclick="app.selectMatchRight('${item.id}')"
                                            class="${cls} p-4 rounded-2xl transition-all flex items-center justify-between gap-3 min-h-[64px]">
                                            <span class="text-xs sm:text-sm font-bold leading-snug">${this.escapeHtml(item.text)}</span>
                                            ${isMatched
                                                ? '<span class="px-2 py-0.5 rounded-full bg-emerald-400 text-slate-950 text-[10px] font-extrabold shrink-0">Cocok</span>'
                                                : '<i class="fa-regular fa-circle opacity-45 shrink-0"></i>'}
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        </div>
                    </div>
                `;
            }

            onMatchDragStart(e, leftId) {
                this.game.selectedLeftId = leftId;
                if (e.dataTransfer) e.dataTransfer.setData('text/plain', leftId);
            }

            onMatchDrop(e, rightId) {
                e.preventDefault();
                const leftId = e.dataTransfer ? e.dataTransfer.getData('text/plain') : this.game.selectedLeftId;
                if (leftId) {
                    this.game.selectedLeftId = leftId;
                    this.selectMatchRight(rightId);
                }
            }

            selectMatchLeft(leftId) {
                if (this.game.matchedIds.has(leftId)) return;
                sfx.click();
                this.game.selectedLeftId = (this.game.selectedLeftId === leftId) ? null : leftId;
                this.renderMatchUpView();
            }

            selectMatchRight(rightId) {
                if (this.game.matchedIds.has(rightId)) return;
                if (!this.game.selectedLeftId) {
                    this.showToast('Pilih pertanyaan di kolom kiri terlebih dahulu!', 'info');
                    return;
                }

                if (this.game.selectedLeftId === rightId) {
                    sfx.correct();
                    this.game.matchedIds.add(rightId);
                    this.game.selectedLeftId = null;

                    if (this.game.matchedIds.size === this.game.pairs.length) {
                        this.clearTimers();
                        const baseScore = this.game.pairs.length * 100;
                        const penalty = this.game.mistakes * 15;
                        const speedBonus = Math.max(0, 120 - this.game.elapsedSec * 2);
                        const finalScore = Math.max(50, baseScore - penalty + speedBonus);

                        this.recordScore('Mencocokkan Pasangan', finalScore, this.game.pairs.length, this.game.pairs.length, this.game.elapsedSec, 0);
                        this.renderResultScreen();
                    } else {
                        this.renderMatchUpView();
                    }
                } else {
                    sfx.wrong();
                    this.game.mistakes++;
                    const targetEl = document.getElementById(`match-right-${rightId}`);
                    if (targetEl) {
                        targetEl.classList.add('animate-shake', 'border-rose-500');
                        setTimeout(() => targetEl.classList.remove('animate-shake', 'border-rose-500'), 450);
                    }
                    this.showToast('Pasangan belum tepat, coba lagi!', 'error');
                }
            }

            /**
             * ============================================================================
             * 9. PENCATATAN SKOR & SINKRONISASI OTOMATIS KE GURU (GOOGLE SHEETS)
             * ============================================================================
             */
            recordScore(modeName, score, correctCount, totalCount, durationSec, secondAttempts = 0) {
                const isTeacher = this.state.isTeacherAuthenticated && this.state.role === 'teacher';
                const name = this.state.playerName.trim() || (isTeacher ? 'Guru (Uji Coba)' : 'Siswa Tamu');
                const kelas = this.state.playerClass.trim() || 'Umum';
                const accuracy = totalCount > 0 ? Math.round((correctCount / totalCount) * 100) : 100;

                const entry = {
                    id: Date.now(),
                    player: name,
                    kelas: kelas,
                    avatar: isTeacher ? '👩‍🏫' : this.state.playerAvatar,
                    quizTitle: this.state.title,
                    mode: modeName,
                    score: Math.round(score),
                    correct: correctCount,
                    total: totalCount,
                    accuracy,
                    duration: durationSec,
                    secondAttempts,
                    synced: false,
                    date: new Date().toLocaleDateString('id-ID', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })
                };

                this.state.leaderboard.unshift(entry);
                this.state.leaderboard.sort((a, b) => b.score - a.score || a.duration - b.duration);
                this.state.leaderboard = this.state.leaderboard.slice(0, 60);
                this.state.lastResult = entry;
                this.saveToStorage();

                if (this.state.settings.syncUrl && this.state.settings.syncUrl.trim().startsWith('http')) {
                    this.sendScoreToCloud(entry);
                }
            }

            async sendScoreToCloud(entry) {
                const baseUrl = this.state.settings.syncUrl.trim();
                if (!baseUrl) return;
                try {
                    const params = new URLSearchParams({
                        action: 'submit',
                        player: entry.player,
                        kelas: entry.kelas,
                        avatar: entry.avatar,
                        quizTitle: entry.quizTitle,
                        mode: entry.mode,
                        score: String(entry.score),
                        correct: String(entry.correct),
                        total: String(entry.total),
                        accuracy: String(entry.accuracy),
                        duration: String(entry.duration),
                        secondAttempts: String(entry.secondAttempts || 0)
                    });
                    const sep = baseUrl.includes('?') ? '&' : '?';
                    await fetch(`${baseUrl}${sep}${params.toString()}`, { mode: 'no-cors' });
                    entry.synced = true;
                    this.saveToStorage();
                    const badge = document.getElementById('result-sync-status');
                    if (badge) {
                        badge.innerHTML = `<i class="fa-solid fa-cloud-check text-emerald-300"></i> Nilai berhasil terkirim ke rekap Guru!`;
                    }
                } catch (e) {
                    console.warn('Sinkronisasi cloud gagal:', e);
                }
            }

            async publishQuizToCloud() {
                const baseUrl = (this.state.settings.syncUrl || '').trim();
                if (!baseUrl || !baseUrl.startsWith('http')) {
                    this.showToast('Masukkan URL Google Apps Script di menu Pengaturan terlebih dahulu!', 'warning');
                    this.openSettingsModal();
                    return;
                }

                this.showToast('Menerbitkan paket soal & pengaturan ke server siswa...', 'info');
                try {
                    await fetch(baseUrl, {
                        method: 'POST',
                        mode: 'no-cors',
                        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                        body: JSON.stringify({
                            action: 'publishQuiz',
                            title: this.state.title,
                            theme: this.state.theme,
                            settings: this.state.settings,
                            questions: this.state.questions
                        })
                    });
                    sfx.correct();
                    this.showToast('Berhasil! Semua siswa yang membuka halaman akan otomatis mendapat soal terbaru.', 'success');
                } catch (e) {
                    sfx.wrong();
                    this.showToast('Gagal menerbitkan ke server. Periksa koneksi internet Anda.', 'error');
                }
            }

            async syncQuizFromCloud() {
                const baseUrl = (this.state.settings.syncUrl || '').trim();
                if (!baseUrl || !baseUrl.startsWith('http')) return;
                if (this.state.isTeacherAuthenticated) return;

                try {
                    const sep = baseUrl.includes('?') ? '&' : '?';
                    const res = await fetch(`${baseUrl}${sep}action=getQuiz`);
                    const json = await res.json();
                    if (json && json.status === 'ok' && Array.isArray(json.questions) && json.questions.length > 0) {
                        this.state.title = json.title || this.state.title;
                        this.state.theme = json.theme || this.state.theme;
                        this.state.settings = { ...this.state.settings, ...(json.settings || {}), syncUrl: baseUrl };
                        this.state.questions = json.questions;
                        this.saveToStorage();
                        this.applyTheme(this.state.theme);
                        this.updateHeaderUI();
                        if (this.state.currentView === 'portal') this.renderPortal();
                        if (this.state.currentView === 'home') this.renderHome();
                    }
                } catch (e) {
                    console.warn('Menggunakan cache soal lokal:', e);
                }
            }

            renderResultScreen() {
                this.state.currentView = 'result';
                sfx.win();
                this.triggerConfetti();

                const res = this.state.lastResult || {
                    player: this.state.playerName || 'Siswa',
                    kelas: this.state.playerClass || 'Umum',
                    avatar: this.state.playerAvatar,
                    mode: 'Kuis',
                    score: 0,
                    accuracy: 100,
                    duration: 10
                };

                const hasCloud = Boolean(this.state.settings.syncUrl && this.state.settings.syncUrl.trim().startsWith('http'));

                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-xl mx-auto w-full glass-panel rounded-[2rem] p-8 text-center space-y-6 animate-pop shadow-2xl border-2 border-amber-300/50">
                        <div class="w-20 h-20 rounded-3xl bg-gradient-to-br from-amber-300 to-orange-500 text-slate-950 flex items-center justify-center text-4xl mx-auto shadow-lg animate-float">
                            ${res.avatar || '🏆'}
                        </div>

                        <div>
                            <span class="px-3 py-1 rounded-full bg-emerald-400/25 text-emerald-200 text-xs font-extrabold uppercase tracking-wider">
                                Aktivitas Selesai • ${this.escapeHtml(res.mode)}
                            </span>
                            <h2 class="font-display text-3xl sm:text-4xl font-bold mt-2">
                                Hebat, ${this.escapeHtml(res.player)}!
                            </h2>
                            <p class="text-xs sm:text-sm opacity-80 mt-1">Kelas: <b>${this.escapeHtml(res.kelas)}</b></p>
                        </div>

                        <div class="grid grid-cols-3 gap-3 bg-black/25 p-4 rounded-2xl border border-white/15">
                            <div>
                                <div class="text-[11px] uppercase opacity-75 font-bold">Total Skor</div>
                                <div class="font-display text-2xl sm:text-3xl font-bold text-amber-300">${res.score}</div>
                            </div>
                            <div class="border-x border-white/15">
                                <div class="text-[11px] uppercase opacity-75 font-bold">Akurasi</div>
                                <div class="font-display text-2xl sm:text-3xl font-bold text-emerald-300">${res.accuracy}%</div>
                            </div>
                            <div>
                                <div class="text-[11px] uppercase opacity-75 font-bold">Waktu</div>
                                <div class="font-display text-2xl sm:text-3xl font-bold text-sky-300">${res.duration}d</div>
                            </div>
                        </div>

                        ${hasCloud ? `
                            <div id="result-sync-status" class="p-3 rounded-xl bg-emerald-500/20 border border-emerald-300/35 text-xs font-bold text-emerald-200">
                                <i class="fa-solid fa-spinner fa-spin mr-1"></i> Mengirimkan hasil ke lembar rekap Guru...
                            </div>
                        ` : `
                            <div class="p-3 rounded-xl bg-white/10 text-xs opacity-85">
                                <i class="fa-solid fa-circle-check text-emerald-300 mr-1"></i> Skor tersimpan di peringkat lokal perangkat ini.
                            </div>
                        `}

                        <div class="flex flex-col sm:flex-row gap-3 pt-1">
                            <button onclick="app.goHome()" class="btn-arcade flex-1 bg-indigo-600 hover:bg-indigo-500 text-white py-3.5 px-5 rounded-2xl font-bold text-sm flex items-center justify-center gap-2">
                                <i class="fa-solid fa-grip"></i> Pilih Mode Lain
                            </button>
                            ${this.state.settings.showLeaderboard ? `
                                <button onclick="app.openLeaderboardModal()" class="btn-arcade flex-1 bg-amber-400 hover:bg-amber-300 text-slate-950 py-3.5 px-5 rounded-2xl font-bold text-sm flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-ranking-star"></i> Papan Peringkat
                                </button>
                            ` : ''}
                        </div>
                    </div>
                `;
            }

            /**
             * ============================================================================
             * 10. EDITOR BANK SOAL (KHUSUS GURU TERAUTENTIKASI)
             * ============================================================================
             */
            openEditor() {
                if (!this.state.isTeacherAuthenticated) {
                    this.openAdminLoginModal('editor');
                    return;
                }
                sfx.click();
                this.clearTimers();
                this.state.role = 'teacher';
                this.state.currentView = 'editor';
                this.updateHeaderUI();
                this.renderEditor();
            }

            renderEditor() {
                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-5xl mx-auto w-full space-y-6 animate-pop">
                        <div class="glass-panel rounded-3xl p-6 flex flex-wrap items-center justify-between gap-4">
                            <div>
                                <h2 class="font-display text-2xl sm:text-3xl font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-pen-to-square text-amber-300"></i> Editor Konten &amp; Bank Soal (A–E)
                                </h2>
                                <p class="text-xs sm:text-sm opacity-80">Mendukung 4 atau 5 opsi jawaban (A sampai E) &amp; impor langsung dari Microsoft Word.</p>
                            </div>
                            <div class="flex flex-wrap gap-2">
                                <button onclick="app.openSettingsModal()" class="btn-arcade bg-slate-800 hover:bg-slate-700 text-white px-4 py-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-gear text-amber-300"></i> Pengaturan
                                </button>
                                <button onclick="app.publishQuizToCloud()" class="btn-arcade bg-sky-500 hover:bg-sky-400 text-slate-950 px-4 py-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-cloud-arrow-up"></i> Terbitkan ke Siswa
                                </button>
                                <button onclick="app.goHome()" class="btn-arcade bg-emerald-400 hover:bg-emerald-300 text-slate-950 px-5 py-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center gap-2">
                                    <i class="fa-solid fa-check"></i> Selesai &amp; Mainkan
                                </button>
                            </div>
                        </div>

                        <div class="glass-panel rounded-3xl p-5 flex flex-wrap items-center justify-between gap-3">
                            <div class="flex flex-wrap gap-2">
                                <button onclick="app.addNewQuestion()" class="btn-arcade bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-plus"></i> Tambah Soal Baru
                                </button>
                                <button onclick="app.openWordImportModal()" class="btn-arcade bg-blue-600 hover:bg-blue-500 text-white px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-file-word"></i> Impor Word (.docx)
                                </button>
                                <button onclick="app.toggleQuickImportBox()" class="btn-arcade bg-sky-600 hover:bg-sky-500 text-white px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-file-import"></i> Impor Teks / JSON
                                </button>
                            </div>

                            <div class="flex flex-wrap gap-2">
                                <button onclick="app.openShareModal()" class="px-3.5 py-2.5 rounded-xl bg-emerald-500/25 hover:bg-emerald-500/40 border border-emerald-300/40 text-emerald-200 text-xs font-bold flex items-center gap-1.5">
                                    <i class="fa-solid fa-share-nodes"></i> Bagikan Link
                                </button>
                                <button onclick="app.exportJSON()" class="px-3.5 py-2.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                    <i class="fa-solid fa-download text-amber-300"></i> Export JSON
                                </button>
                                <button onclick="app.exportCSV()" class="px-3.5 py-2.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1.5">
                                    <i class="fa-solid fa-file-csv text-emerald-300"></i> Export CSV
                                </button>
                                <button onclick="app.resetDefaultQuestions()" class="px-3.5 py-2.5 rounded-xl bg-rose-500/25 hover:bg-rose-500/35 text-rose-200 text-xs font-bold flex items-center gap-1.5">
                                    <i class="fa-solid fa-rotate-left"></i> Reset Default
                                </button>
                            </div>
                        </div>

                        <div id="quick-import-panel" class="hidden glass-panel rounded-3xl p-6 border border-sky-300/40 space-y-4 animate-pop">
                            <div class="flex items-center justify-between">
                                <h3 class="font-display text-lg font-bold text-sky-300">Import Soal Cepat (Hingga 5 Pilihan)</h3>
                                <button onclick="app.toggleQuickImportBox()" class="text-xs opacity-75 hover:opacity-100"><i class="fa-solid fa-xmark"></i> Tutup</button>
                            </div>
                            <p class="text-xs opacity-85 leading-relaxed">
                                Tempel format <b>JSON</b> hasil export, ATAU gunakan format teks sederhana per baris:<br>
                                <code class="bg-black/35 px-2 py-0.5 rounded text-amber-300">Pertanyaan | Jawaban Benar | Salah 1 | Salah 2 | Salah 3 | Salah 4 | Pembahasan</code>
                            </p>
                            <textarea id="import-textarea" rows="5" class="w-full p-4 rounded-2xl bg-black/35 border border-white/20 text-xs sm:text-sm font-mono focus:outline-none focus:border-sky-300"
                                placeholder="Contoh:&#10;Ibukota Provinsi Sulawesi Utara adalah... | Manado | Makassar | Palu | Gorontalo | Kendari | Manado terletak di ujung utara Pulau Sulawesi."></textarea>
                            <div class="flex justify-end gap-2">
                                <button onclick="app.processImport(false)" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold">Tambahkan ke Daftar</button>
                                <button onclick="app.processImport(true)" class="px-4 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-bold">Ganti Semua Soal</button>
                            </div>
                        </div>

                        <div id="editor-questions-list" class="space-y-4">
                            ${this.state.questions.map((q, idx) => this.renderEditorQuestionCard(q, idx)).join('')}
                        </div>
                    </div>
                `;
            }

            renderEditorQuestionCard(q, idx) {
                const opts = [...q.options];
                while (opts.length < 5) opts.push('');

                return `
                    <div class="glass-panel rounded-3xl p-5 sm:p-6 space-y-4 border border-white/20">
                        <div class="flex items-center justify-between gap-2">
                            <span class="px-3 py-1 rounded-full bg-amber-300 text-slate-950 font-display font-bold text-xs">
                                Soal #${idx + 1}
                            </span>
                            <button onclick="app.deleteQuestion(${idx})" class="text-xs text-rose-300 hover:text-rose-200 font-bold px-2.5 py-1 rounded-lg bg-rose-500/20">
                                <i class="fa-solid fa-trash"></i> Hapus
                            </button>
                        </div>

                        <div>
                            <label class="block text-[11px] font-bold uppercase opacity-75 mb-1">Teks Pertanyaan</label>
                            <input type="text" value="${this.escapeHtml(q.question)}"
                                oninput="app.updateQuestionField(${idx}, 'question', this.value)"
                                class="w-full px-4 py-2.5 rounded-xl bg-white/15 border border-white/20 text-sm font-bold focus:outline-none focus:border-amber-300">
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                            ${opts.map((opt, oIdx) => `
                                <div class="flex items-center gap-2 bg-black/25 p-2.5 rounded-xl border ${q.correctIndex === oIdx ? 'border-emerald-400' : 'border-white/15'} ${oIdx === 4 ? 'md:col-span-2' : ''}">
                                    <input type="radio" name="correct_${idx}" ${q.correctIndex === oIdx ? 'checked' : ''}
                                        onchange="app.updateQuestionCorrect(${idx}, ${oIdx})"
                                        class="w-4 h-4 accent-emerald-400 cursor-pointer" title="Tandai sebagai jawaban benar">
                                    <span class="font-display font-bold text-xs opacity-80">${String.fromCharCode(65 + oIdx)}.</span>
                                    <input type="text" value="${this.escapeHtml(opt)}"
                                        placeholder="Pilihan ${String.fromCharCode(65 + oIdx)}..."
                                        oninput="app.updateQuestionOption(${idx}, ${oIdx}, this.value)"
                                        class="flex-1 bg-transparent text-xs sm:text-sm font-semibold focus:outline-none">
                                </div>
                            `).join('')}
                        </div>

                        <div>
                            <label class="block text-[11px] font-bold uppercase opacity-75 mb-1">Pembahasan Singkat (Opsional)</label>
                            <input type="text" value="${this.escapeHtml(q.explanation || '')}"
                                oninput="app.updateQuestionField(${idx}, 'explanation', this.value)"
                                placeholder="Penjelasan yang muncul setelah siswa menjawab..."
                                class="w-full px-3.5 py-2 rounded-xl bg-white/10 border border-white/15 text-xs focus:outline-none focus:border-sky-300">
                        </div>
                    </div>
                `;
            }

            updateQuestionField(idx, field, value) {
                if (this.state.questions[idx]) {
                    this.state.questions[idx][field] = value;
                    this.saveToStorage();
                }
            }

            updateQuestionOption(qIdx, oIdx, value) {
                if (this.state.questions[qIdx]) {
                    while (this.state.questions[qIdx].options.length <= oIdx) {
                        this.state.questions[qIdx].options.push('');
                    }
                    this.state.questions[qIdx].options[oIdx] = value;
                    this.saveToStorage();
                }
            }

            updateQuestionCorrect(qIdx, oIdx) {
                if (this.state.questions[qIdx]) {
                    this.state.questions[qIdx].correctIndex = oIdx;
                    this.saveToStorage();
                    this.renderEditor();
                }
            }

            addNewQuestion() {
                sfx.click();
                this.state.questions.push({
                    id: 'q_' + Date.now(),
                    question: 'Pertanyaan baru...',
                    options: ['Pilihan A (Benar)', 'Pilihan B', 'Pilihan C', 'Pilihan D', 'Pilihan E'],
                    correctIndex: 0,
                    explanation: ''
                });
                this.saveToStorage();
                this.renderEditor();
                this.showToast('Soal baru (Pilihan A–E) ditambahkan!', 'success');
            }

            deleteQuestion(idx) {
                if (this.state.questions.length <= 1) {
                    this.showToast('Minimal harus tersisa 1 soal!', 'error');
                    return;
                }
                sfx.click();
                this.state.questions.splice(idx, 1);
                this.saveToStorage();
                this.renderEditor();
                this.showToast('Soal dihapus', 'info');
            }

            resetDefaultQuestions() {
                sfx.click();
                this.state.questions = JSON.parse(JSON.stringify(DEFAULT_QUESTIONS));
                this.saveToStorage();
                this.renderEditor();
                this.showToast('Bank soal dikembalikan ke 8 soal bawaan (A–E)!', 'success');
            }

            toggleQuickImportBox() {
                const box = document.getElementById('quick-import-panel');
                if (box) box.classList.toggle('hidden');
            }

            processImport(replaceAll) {
                const raw = document.getElementById('import-textarea').value.trim();
                if (!raw) {
                    this.showToast('Tempelkan data soal terlebih dahulu!', 'error');
                    return;
                }

                let imported = [];
                try {
                    const parsed = JSON.parse(raw);
                    const arr = Array.isArray(parsed) ? parsed : (parsed.questions || []);
                    imported = arr.filter(item => item && item.question && Array.isArray(item.options)).map((item, i) => ({
                        id: 'imp_' + Date.now() + '_' + i,
                        question: String(item.question),
                        options: item.options.slice(0, 5).map(String),
                        correctIndex: Number(item.correctIndex) || 0,
                        explanation: item.explanation ? String(item.explanation) : ''
                    }));
                } catch (e) {
                    const lines = raw.split('\n').map(l => l.trim()).filter(Boolean);
                    lines.forEach((line, i) => {
                        const parts = line.split('|').map(p => p.trim());
                        if (parts.length >= 3) {
                            const question = parts[0];
                            const correctAns = parts[1];
                            const wrongOpts = parts.slice(2, 6);
                            while (wrongOpts.length < 4) wrongOpts.push('-');
                            const explanation = parts[6] || '';

                            const allOpts = [correctAns, ...wrongOpts];
                            const shuffledOpts = this.shuffleArray(allOpts);
                            const correctIndex = shuffledOpts.indexOf(correctAns);

                            imported.push({
                                id: 'txt_' + Date.now() + '_' + i,
                                question,
                                options: shuffledOpts,
                                correctIndex,
                                explanation
                            });
                        }
                    });
                }

                if (imported.length === 0) {
                    this.showToast('Format tidak dikenali. Periksa contoh format di atas.', 'error');
                    return;
                }

                if (replaceAll) this.state.questions = imported;
                else this.state.questions.push(...imported);

                this.saveToStorage();
                this.renderEditor();
                this.showToast(`Berhasil mengimpor ${imported.length} soal!`, 'success');
            }

            exportJSON() {
                sfx.click();
                const payload = {
                    title: this.state.title,
                    settings: this.state.settings,
                    questions: this.state.questions
                };
                const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
                this.downloadBlob(blob, `${this.slugify(this.state.title)}.json`);
                this.showToast('File JSON berhasil diunduh!', 'success');
            }

            exportCSV() {
                sfx.click();
                const headers = ['No', 'Pertanyaan', 'Opsi A', 'Opsi B', 'Opsi C', 'Opsi D', 'Opsi E', 'Jawaban Benar', 'Pembahasan'];
                const rows = this.state.questions.map((q, idx) => [
                    idx + 1,
                    `"${(q.question || '').replace(/"/g, '""')}"`,
                    `"${(q.options[0] || '').replace(/"/g, '""')}"`,
                    `"${(q.options[1] || '').replace(/"/g, '""')}"`,
                    `"${(q.options[2] || '').replace(/"/g, '""')}"`,
                    `"${(q.options[3] || '').replace(/"/g, '""')}"`,
                    `"${(q.options[4] || '').replace(/"/g, '""')}"`,
                    String.fromCharCode(65 + (q.correctIndex || 0)),
                    `"${(q.explanation || '').replace(/"/g, '""')}"`
                ]);
                const csvContent = [headers.join(','), ...rows.map(r => r.join(','))].join('\n');
                const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
                this.downloadBlob(blob, `${this.slugify(this.state.title)}.csv`);
                this.showToast('File CSV (Pilihan A–E) berhasil diunduh!', 'success');
            }

            downloadBlob(blob, filename) {
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
            }

            slugify(text) {
                return text.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '') || 'kuis-interaktif';
            }

            /**
             * ============================================================================
             * 10B. IMPOR DARI MICROSOFT WORD (.DOCX) HINGGA PILIHAN E
             * ============================================================================
             */
            openWordImportModal() {
                sfx.click();
                this.parsedWordQuestions = [];
                const modal = document.getElementById('modal-word-import');
                const statusEl = document.getElementById('word-file-status');
                const previewSec = document.getElementById('word-preview-section');
                const fileInput = document.getElementById('word-file-input');

                if (statusEl) statusEl.textContent = 'Mendukung dokumen Microsoft Word (.docx) dengan pilihan A–E';
                if (previewSec) previewSec.classList.add('hidden');
                if (fileInput) fileInput.value = '';
                document.getElementById('btn-word-append').disabled = true;
                document.getElementById('btn-word-replace').disabled = true;

                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            handleWordDrop(e) {
                e.preventDefault();
                const dz = document.getElementById('word-dropzone');
                if (dz) dz.classList.remove('border-blue-400', 'bg-blue-500/10');
                const file = e.dataTransfer && e.dataTransfer.files ? e.dataTransfer.files[0] : null;
                if (file) this.processWordFile(file);
            }

            handleWordFileSelect(e) {
                const file = e.target && e.target.files ? e.target.files[0] : null;
                if (file) this.processWordFile(file);
            }

            async processWordFile(file) {
                if (!file.name.toLowerCase().endsWith('.docx')) {
                    this.showToast('Harap pilih file berformat .docx (Microsoft Word 2007+)', 'error');
                    return;
                }

                if (typeof mammoth === 'undefined') {
                    this.showToast('Pustaka pembaca Word belum termuat. Periksa koneksi internet Anda.', 'error');
                    return;
                }

                const statusEl = document.getElementById('word-file-status');
                statusEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin text-blue-400 mr-1"></i> Membaca dokumen <b>${this.escapeHtml(file.name)}</b>...`;

                try {
                    const arrayBuffer = await file.arrayBuffer();
                    const result = await mammoth.extractRawText({ arrayBuffer });
                    const rawText = result.value || '';
                    const parsed = this.parseWordQuestionText(rawText);

                    this.parsedWordQuestions = parsed;
                    if (parsed.length === 0) {
                        statusEl.innerHTML = `<span class="text-rose-400"><i class="fa-solid fa-circle-xmark"></i> Tidak ditemukan pola soal A/B/C/D/E di dalam dokumen ini.</span>`;
                        document.getElementById('word-preview-section').classList.add('hidden');
                        document.getElementById('btn-word-append').disabled = true;
                        document.getElementById('btn-word-replace').disabled = true;
                        return;
                    }

                    sfx.correct();
                    statusEl.innerHTML = `<span class="text-emerald-400"><i class="fa-solid fa-circle-check"></i> File <b>${this.escapeHtml(file.name)}</b> berhasil dibaca!</span>`;
                    document.getElementById('word-preview-count').textContent = `Ditemukan ${parsed.length} Soal (A–E) Siap Impor:`;

                    const previewList = document.getElementById('word-preview-list');
                    previewList.innerHTML = parsed.map((q, i) => `
                        <div class="bg-white/5 border border-white/10 rounded-xl p-3 text-xs space-y-1.5">
                            <div class="font-bold text-white">${i + 1}. ${this.escapeHtml(q.question)}</div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-1 text-[11px]">
                                ${q.options.map((opt, oIdx) => `
                                    <div class="${oIdx === q.correctIndex ? 'text-emerald-400 font-bold' : 'text-slate-400'}">
                                        ${String.fromCharCode(65 + oIdx)}. ${this.escapeHtml(opt)} ${oIdx === q.correctIndex ? '✓' : ''}
                                    </div>
                                `).join('')}
                            </div>
                            ${q.explanation ? `<div class="text-[11px] text-amber-300/90 italic">Pembahasan: ${this.escapeHtml(q.explanation)}</div>` : ''}
                        </div>
                    `).join('');

                    document.getElementById('word-preview-section').classList.remove('hidden');
                    document.getElementById('btn-word-append').disabled = false;
                    document.getElementById('btn-word-replace').disabled = false;
                } catch (err) {
                    console.error(err);
                    statusEl.innerHTML = `<span class="text-rose-400">Gagal memproses file Word. Pastikan file tidak rusak atau terenkripsi kata sandi.</span>`;
                }
            }

            parseWordQuestionText(rawText) {
                const lines = rawText
                    .split(/\r?\n/)
                    .map(l => l.trim())
                    .filter(Boolean);

                const questions = [];
                let current = null;

                const optionRegex = /^(\*)?\s*([A-Ea-e])[\.\)\-:]\s*(.+)$/;
                const answerLineRegex = /^(?:kunci\s*jawaban|kunci|jawaban|answer)\s*[:=\-]\s*\*?\s*([A-Ea-e])\b/i;
                const explanationRegex = /^(?:pembahasan|penjelasan|keterangan|explanation)\s*[:=\-]\s*(.+)$/i;
                const questionNumRegex = /^(?:soal\s*)?\d+[\.\)\-:]\s*(.+)$/i;

                const finalizeCurrent = () => {
                    if (!current || !current.question) return;
                    const hasE = Boolean(current.optMap['E']);
                    const letters = hasE ? ['A', 'B', 'C', 'D', 'E'] : ['A', 'B', 'C', 'D'];
                    const opts = letters.map(letter => current.optMap[letter] || '-');
                    const validCount = Object.keys(current.optMap).length;
                    if (validCount >= 2) {
                        questions.push({
                            id: 'word_' + Date.now() + '_' + questions.length,
                            question: current.question.trim(),
                            options: opts,
                            correctIndex: current.correctIndex >= 0 && current.correctIndex < opts.length ? current.correctIndex : 0,
                            explanation: current.explanation.trim()
                        });
                    }
                };

                for (const line of lines) {
                    const ansMatch = line.match(answerLineRegex);
                    if (ansMatch && current) {
                        const idx = ansMatch[1].toUpperCase().charCodeAt(0) - 65;
                        if (idx >= 0 && idx <= 4) current.correctIndex = idx;
                        continue;
                    }

                    const expMatch = line.match(explanationRegex);
                    if (expMatch && current) {
                        current.explanation = expMatch[1];
                        continue;
                    }

                    const optMatch = line.match(optionRegex);
                    if (optMatch && current) {
                        const leadingStar = Boolean(optMatch[1]);
                        const letter = optMatch[2].toUpperCase();
                        let text = optMatch[3].trim();
                        let trailingStar = false;

                        if (text.endsWith('*')) {
                            trailingStar = true;
                            text = text.slice(0, -1).trim();
                        }

                        current.optMap[letter] = text;
                        if (leadingStar || trailingStar) {
                            current.correctIndex = letter.charCodeAt(0) - 65;
                        }
                        continue;
                    }

                    const qNumMatch = line.match(questionNumRegex);
                    if (!current || Object.keys(current.optMap).length >= 2) {
                        finalizeCurrent();
                        current = {
                            question: qNumMatch ? qNumMatch[1] : line,
                            optMap: {},
                            correctIndex: 0,
                            explanation: ''
                        };
                    } else {
                        current.question += ' ' + line;
                    }
                }

                finalizeCurrent();
                return questions;
            }

            applyWordImport(replaceAll) {
                if (!this.parsedWordQuestions || this.parsedWordQuestions.length === 0) return;
                sfx.correct();

                if (replaceAll) this.state.questions = [...this.parsedWordQuestions];
                else this.state.questions.push(...this.parsedWordQuestions);

                const count = this.parsedWordQuestions.length;
                this.parsedWordQuestions = [];
                this.saveToStorage();
                this.closeModal('modal-word-import');
                this.renderEditor();
                this.showToast(`${count} soal dari Word berhasil dimasukkan!`, 'success');
            }

            downloadWordTemplate() {
                sfx.click();
                const htmlDoc = `
                    <html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
                    <head><meta charset='utf-8'><title>Template Soal Word A-E</title></head>
                    <body style="font-family: Calibri, Arial, sans-serif; line-height: 1.5;">
                        <h2>TEMPLATE BANK SOAL INTERAKTIF (PILIHAN A - E)</h2>
                        <p><i>Petunjuk: Tandai jawaban yang benar dengan tanda bintang (*) di depan opsi (contoh: *A. s.d. *E.) atau tulis baris "Jawaban: E" di bawah opsi E. Simpan file sebagai <b>.docx</b> sebelum diimpor ke aplikasi.</i></p>
                        <hr/>
                        <p>1. Persamaan dasar akuntansi yang benar dalam menyusun laporan posisi keuangan adalah...</p>
                        <p>*A. Aset = Liabilitas + Ekuitas</p>
                        <p>B. Aset = Pendapatan - Beban</p>
                        <p>C. Liabilitas = Aset + Ekuitas</p>
                        <p>D. Ekuitas = Aset + Liabilitas</p>
                        <p>E. Aset = Modal + Prive</p>
                        <p>Pembahasan: Aset perusahaan berasal dari kewajiban kepada pihak luar (Liabilitas) dan modal pemilik (Ekuitas).</p>
                        <br/>
                        <p>2. Laporan keuangan yang menyajikan informasi pendapatan dan beban selama satu periode tertentu disebut...</p>
                        <p>A. Laporan Arus Kas</p>
                        <p>B. Neraca Saldo</p>
                        <p>C. Laporan Perubahan Ekuitas</p>
                        <p>D. Catatan atas Laporan Keuangan</p>
                        <p>E. Laporan Laba Rugi</p>
                        <p>Jawaban: E</p>
                        <p>Pembahasan: Laporan Laba Rugi mengukur kinerja operasional perusahaan dalam satu periode akuntansi.</p>
                    </body>
                    </html>
                `;
                const blob = new Blob(['\ufeff', htmlDoc], { type: 'application/msword' });
                this.downloadBlob(blob, 'Template-Soal-Word-A-sampai-E.doc');
                this.showToast('Template Word (A–E) diunduh! Simpan ulang sebagai .docx setelah diisi.', 'info');
            }

            /**
             * ============================================================================
             * 11. MENU PENGATURAN SISTEM TERSENDIRI (KHUSUS GURU TERAUTENTIKASI)
             * ============================================================================
             */
            openSettingsModal() {
                if (!this.state.isTeacherAuthenticated) {
                    this.openAdminLoginModal('settings');
                    return;
                }
                sfx.click();
                const s = this.state.settings;
                document.getElementById('set-allow-second-chance').checked = Boolean(s.allowSecondChance);
                document.getElementById('set-second-chance-ratio').value = String(s.secondChanceRatio ?? 0.5);
                document.getElementById('set-timer-seconds').value = String(s.timePerQuestion ?? 20);
                document.getElementById('set-shuffle-questions').checked = Boolean(s.shuffleQuestions);
                document.getElementById('set-shuffle-options').checked = Boolean(s.shuffleOptions);
                document.getElementById('set-show-explanation').checked = Boolean(s.showExplanation);
                document.getElementById('set-show-leaderboard').checked = Boolean(s.showLeaderboard);
                document.getElementById('set-confetti').checked = Boolean(s.enableConfetti);
                document.getElementById('set-lock-student').checked = Boolean(s.lockStudentMode);
                document.getElementById('set-sync-url').value = s.syncUrl || '';

                const modal = document.getElementById('modal-settings');
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            saveSettingsFromModal() {
                sfx.correct();
                this.state.settings = {
                    allowSecondChance: document.getElementById('set-allow-second-chance').checked,
                    secondChanceRatio: parseFloat(document.getElementById('set-second-chance-ratio').value) || 0.5,
                    timePerQuestion: parseInt(document.getElementById('set-timer-seconds').value, 10),
                    shuffleQuestions: document.getElementById('set-shuffle-questions').checked,
                    shuffleOptions: document.getElementById('set-shuffle-options').checked,
                    showExplanation: document.getElementById('set-show-explanation').checked,
                    showLeaderboard: document.getElementById('set-show-leaderboard').checked,
                    enableConfetti: document.getElementById('set-confetti').checked,
                    lockStudentMode: document.getElementById('set-lock-student').checked,
                    syncUrl: document.getElementById('set-sync-url').value.trim()
                };

                this.saveToStorage();
                this.closeModal('modal-settings');
                this.showToast('Semua pengaturan sistem berhasil disimpan!', 'success');

                if (this.state.currentView === 'home') this.renderHome();
                if (this.state.currentView === 'portal') this.renderPortal();
            }

            toggleAppsScriptGuide() {
                const el = document.getElementById('apps-script-guide');
                if (el) el.classList.toggle('hidden');
            }

            copyAppsScriptCode() {
                const ta = document.getElementById('apps-script-code');
                if (!ta) return;
                ta.select();
                ta.setSelectionRange(0, 99999);
                try {
                    document.execCommand('copy');
                    sfx.correct();
                    this.showToast('Kode Code.gs disalin ke clipboard!', 'success');
                } catch (e) {
                    this.showToast('Silakan tekan Ctrl+C untuk menyalin kode.', 'info');
                }
            }

            async testCloudSync() {
                const url = document.getElementById('set-sync-url').value.trim();
                if (!url || !url.startsWith('http')) {
                    this.showToast('Masukkan URL Google Apps Script yang valid (diawali https://)', 'error');
                    return;
                }
                this.showToast('Menguji koneksi ke Google Sheets...', 'info');
                try {
                    const res = await fetch(url);
                    const data = await res.json();
                    if (data && data.status === 'ok') {
                        sfx.correct();
                        this.showToast(`Koneksi berhasil! Terbaca ${Array.isArray(data.data) ? data.data.length : 0} data siswa.`, 'success');
                    } else {
                        this.showToast('Respons diterima, pastikan akses Web App disetel ke "Anyone".', 'warning');
                    }
                } catch (e) {
                    this.showToast('Koneksi terkirim (pastikan Web App sudah di-deploy sebagai Anyone).', 'info');
                }
            }

            /**
             * ============================================================================
             * 12. DASHBOARD REKAP HASIL SISWA (KHUSUS GURU TERAUTENTIKASI)
             * ============================================================================
             */
            openTeacherDashboard() {
                if (!this.state.isTeacherAuthenticated) {
                    this.openAdminLoginModal('dashboard');
                    return;
                }
                sfx.click();
                this.clearTimers();
                this.state.role = 'teacher';
                this.state.currentView = 'dashboard';
                this.updateHeaderUI();
                this.renderTeacherDashboard();
                if (this.state.settings.syncUrl && this.state.settings.syncUrl.trim().startsWith('http')) {
                    this.fetchCloudResults();
                }
            }

            async fetchCloudResults() {
                const url = this.state.settings.syncUrl.trim();
                if (!url) return;
                const statusEl = document.getElementById('dash-sync-status');
                if (statusEl) statusEl.innerHTML = `<i class="fa-solid fa-spinner fa-spin text-amber-300"></i> Mengambil data terbaru dari Google Sheets...`;

                try {
                    const res = await fetch(url);
                    const json = await res.json();
                    if (json && json.status === 'ok' && Array.isArray(json.data)) {
                        this.state.cloudRecords = json.data;
                        if (statusEl) statusEl.innerHTML = `<span class="text-emerald-300"><i class="fa-solid fa-cloud-check"></i> Tersinkronisasi (${json.data.length} catatan siswa dari Google Sheets)</span>`;
                        this.renderDashboardTable();
                    }
                } catch (e) {
                    if (statusEl) statusEl.innerHTML = `<span class="text-amber-300"><i class="fa-solid fa-triangle-exclamation"></i> Menampilkan data lokal (periksa izin CORS / "Anyone" pada Google Apps Script).</span>`;
                }
            }

            renderTeacherDashboard() {
                const hasCloud = Boolean(this.state.settings.syncUrl && this.state.settings.syncUrl.trim().startsWith('http'));
                const main = document.getElementById('app-main');
                main.innerHTML = `
                    <div class="max-w-6xl mx-auto w-full space-y-6 animate-pop">
                        <div class="glass-panel rounded-3xl p-6 flex flex-wrap items-center justify-between gap-4">
                            <div>
                                <h2 class="font-display text-2xl sm:text-3xl font-bold flex items-center gap-2">
                                    <i class="fa-solid fa-users-viewfinder text-emerald-300"></i> Dashboard Rekap Nilai Siswa
                                </h2>
                                <p id="dash-sync-status" class="text-xs sm:text-sm opacity-85 mt-1">
                                    ${hasCloud
                                        ? '<i class="fa-solid fa-cloud text-emerald-300"></i> Terhubung ke Google Sheets Guru'
                                        : 'Menampilkan riwayat skor di perangkat ini (Hubungkan Google Sheets di Pengaturan untuk mengumpulkan nilai dari HP semua siswa)'}
                                </p>
                            </div>
                            <div class="flex flex-wrap gap-2">
                                ${hasCloud ? `
                                    <button onclick="app.fetchCloudResults()" class="btn-arcade bg-sky-500 hover:bg-sky-400 text-slate-950 px-4 py-2.5 rounded-xl text-xs font-bold flex items-center gap-1.5">
                                        <i class="fa-solid fa-rotate"></i> Segarkan Data
                                    </button>
                                ` : `
                                    <button onclick="app.openSettingsModal()" class="btn-arcade bg-amber-400 hover:bg-amber-300 text-slate-950 px-4 py-2.5 rounded-xl text-xs font-bold flex items-center gap-1.5">
                                        <i class="fa-solid fa-plug"></i> Hubungkan Google Sheets
                                    </button>
                                `}
                                <button onclick="app.exportResultsCSV()" class="btn-arcade bg-emerald-500 hover:bg-emerald-400 text-slate-950 px-4 py-2.5 rounded-xl text-xs font-bold flex items-center gap-1.5">
                                    <i class="fa-solid fa-file-excel"></i> Unduh Rekap CSV
                                </button>
                                <button onclick="app.goHome()" class="px-4 py-2.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold">
                                    Kembali
                                </button>
                            </div>
                        </div>

                        <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-filter text-amber-300"></i>
                                <span class="text-xs font-bold">Filter Kelas:</span>
                                <input type="text" id="dash-class-filter" oninput="app.renderDashboardTable()"
                                    placeholder="Ketik nama kelas (misal: X Akuntansi)..."
                                    class="bg-white/15 border border-white/20 rounded-xl px-3 py-1.5 text-xs font-semibold focus:outline-none focus:border-amber-300">
                            </div>
                            <div id="dash-summary-stats" class="text-xs font-bold opacity-85"></div>
                        </div>

                        <div class="glass-panel rounded-3xl p-4 sm:p-6 overflow-x-auto">
                            <table class="w-full text-left border-collapse text-xs sm:text-sm">
                                <thead>
                                    <tr class="border-b border-white/20 text-[11px] uppercase tracking-wider opacity-80">
                                        <th class="py-3 px-3">No</th>
                                        <th class="py-3 px-3">Siswa</th>
                                        <th class="py-3 px-3">Kelas</th>
                                        <th class="py-3 px-3">Mode</th>
                                        <th class="py-3 px-3">Skor</th>
                                        <th class="py-3 px-3">Akurasi</th>
                                        <th class="py-3 px-3">Waktu</th>
                                        <th class="py-3 px-3">2x Coba</th>
                                    </tr>
                                </thead>
                                <tbody id="dash-table-body" class="divide-y divide-white/10">
                                </tbody>
                            </table>
                        </div>
                    </div>
                `;
                this.renderDashboardTable();
            }

            getCombinedRecords() {
                return (this.state.cloudRecords && this.state.cloudRecords.length > 0)
                    ? this.state.cloudRecords
                    : this.state.leaderboard;
            }

            renderDashboardTable() {
                const tbody = document.getElementById('dash-table-body');
                const statsEl = document.getElementById('dash-summary-stats');
                if (!tbody) return;

                const filterVal = (document.getElementById('dash-class-filter')?.value || '').trim().toLowerCase();
                let records = this.getCombinedRecords();
                if (filterVal) {
                    records = records.filter(r => String(r.kelas || '').toLowerCase().includes(filterVal));
                }

                if (statsEl) {
                    const avgScore = records.length > 0
                        ? Math.round(records.reduce((acc, r) => acc + Number(r.score || 0), 0) / records.length)
                        : 0;
                    statsEl.innerHTML = `Total Peserta: <span class="text-amber-300">${records.length}</span> • Rata-rata Skor: <span class="text-emerald-300">${avgScore}</span>`;
                }

                if (records.length === 0) {
                    tbody.innerHTML = `
                        <tr>
                            <td colspan="8" class="py-10 text-center opacity-75">
                                Belum ada data pengerjaan siswa yang tercatat. Bagikan tautan kuis ke siswa untuk mulai mengumpulkan hasil!
                            </td>
                        </tr>
                    `;
                    return;
                }

                tbody.innerHTML = records.map((r, idx) => `
                    <tr class="hover:bg-white/5 transition">
                        <td class="py-3 px-3 font-bold">${idx + 1}</td>
                        <td class="py-3 px-3 font-bold flex items-center gap-2">
                            <span class="text-lg">${this.escapeHtml(r.avatar || '🎒')}</span>
                            <span>${this.escapeHtml(r.player)}</span>
                        </td>
                        <td class="py-3 px-3"><span class="px-2 py-0.5 rounded-lg bg-white/15 text-xs font-bold">${this.escapeHtml(r.kelas || 'Umum')}</span></td>
                        <td class="py-3 px-3 opacity-85">${this.escapeHtml(r.mode)}</td>
                        <td class="py-3 px-3 font-display font-bold text-amber-300 text-base">${r.score}</td>
                        <td class="py-3 px-3 font-bold text-emerald-300">${r.accuracy}%</td>
                        <td class="py-3 px-3 opacity-80">${r.duration} dtk</td>
                        <td class="py-3 px-3 opacity-80">${r.secondAttempts || 0}x</td>
                    </tr>
                `).join('');
            }

            exportResultsCSV() {
                const records = this.getCombinedRecords();
                if (records.length === 0) {
                    this.showToast('Belum ada data hasil siswa untuk diunduh.', 'warning');
                    return;
                }
                const headers = ['No', 'Nama Siswa', 'Kelas', 'Judul Kuis', 'Mode', 'Skor', 'Akurasi (%)', 'Durasi (dtk)', 'Percobaan 2x'];
                const rows = records.map((r, i) => [
                    i + 1,
                    `"${String(r.player || '').replace(/"/g, '""')}"`,
                    `"${String(r.kelas || 'Umum').replace(/"/g, '""')}"`,
                    `"${String(r.quizTitle || this.state.title).replace(/"/g, '""')}"`,
                    `"${String(r.mode || '').replace(/"/g, '""')}"`,
                    r.score || 0,
                    r.accuracy || 0,
                    r.duration || 0,
                    r.secondAttempts || 0
                ]);
                const csv = [headers.join(','), ...rows.map(row => row.join(','))].join('\n');
                const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
                this.downloadBlob(blob, `Rekap-Nilai-${this.slugify(this.state.title)}.csv`);
                this.showToast('File rekap nilai siswa berhasil diunduh!', 'success');
            }

            /**
             * ============================================================================
             * 13. BAGIKAN TAUTAN PAKET SOAL + PENGATURAN + URL SINKRONISASI GURU
             * ============================================================================
             */
            openShareModal() {
                if (!this.state.isTeacherAuthenticated) {
                    this.openAdminLoginModal();
                    return;
                }
                sfx.click();
                const modal = document.getElementById('modal-share');
                const warnEl = document.getElementById('share-file-warning');
                if (warnEl) {
                    if (window.location.protocol === 'file:') warnEl.classList.remove('hidden');
                    else warnEl.classList.add('hidden');
                }
                this.generateShareLink();
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            generateShareLink() {
                const studentOnly = document.getElementById('share-student-mode')?.checked ?? true;
                const sharedSettings = {
                    ...this.state.settings,
                    lockStudentMode: studentOnly
                };

                const compactPayload = {
                    t: this.state.title,
                    th: this.state.theme,
                    sm: studentOnly ? 1 : 0,
                    s: sharedSettings,
                    q: this.state.questions.map(q => [
                        q.question,
                        q.options,
                        q.correctIndex,
                        q.explanation || ''
                    ])
                };

                const jsonStr = JSON.stringify(compactPayload);
                const bytes = new TextEncoder().encode(jsonStr);
                let binary = '';
                for (let i = 0; i < bytes.length; i++) {
                    binary += String.fromCharCode(bytes[i]);
                }
                const base64 = encodeURIComponent(btoa(binary));
                const baseUrl = window.location.href.split('#')[0];
                const shareUrl = `${baseUrl}#data=${base64}`;

                const inputEl = document.getElementById('share-url-input');
                if (inputEl) inputEl.value = shareUrl;
            }

            copyShareLink() {
                const inputEl = document.getElementById('share-url-input');
                if (!inputEl) return;
                inputEl.select();
                inputEl.setSelectionRange(0, 99999);
                try {
                    document.execCommand('copy');
                    sfx.correct();
                    this.showToast('Tautan kuis disalin! Siap dibagikan ke siswa.', 'success');
                } catch (e) {
                    this.showToast('Gagal menyalin otomatis, silakan tekan Ctrl+C pada kotak link.', 'info');
                }
            }

            /**
             * ============================================================================
             * 14. PAPAN PERINGKAT LOKAL (LEADERBOARD)
             * ============================================================================
             */
            openLeaderboardModal() {
                sfx.click();
                const modal = document.getElementById('modal-leaderboard');
                const list = document.getElementById('leaderboard-list');
                const records = this.getCombinedRecords();

                if (records.length === 0) {
                    list.innerHTML = `
                        <div class="text-center py-10 opacity-70 space-y-2">
                            <i class="fa-solid fa-medal text-4xl text-amber-300"></i>
                            <p class="font-semibold">Belum ada riwayat skor tersimpan.</p>
                            <p class="text-xs">Selesaikan salah satu mode permainan untuk masuk ke peringkat!</p>
                        </div>
                    `;
                } else {
                    list.innerHTML = records.slice(0, 25).map((item, idx) => {
                        const medalColors = ['text-amber-400', 'text-slate-300', 'text-amber-600'];
                        const rankBadge = idx < 3
                            ? `<i class="fa-solid fa-trophy ${medalColors[idx]} text-lg"></i>`
                            : `<span class="font-display font-bold text-slate-400">#${idx + 1}</span>`;

                        return `
                            <div class="bg-white/5 border border-white/10 rounded-2xl p-3.5 flex items-center justify-between gap-3">
                                <div class="flex items-center gap-3 min-w-0">
                                    <div class="w-9 h-9 rounded-xl bg-black/30 flex items-center justify-center shrink-0">
                                        ${rankBadge}
                                    </div>
                                    <div class="min-w-0">
                                        <div class="font-bold text-sm truncate">${this.escapeHtml(item.avatar || '🎒')} ${this.escapeHtml(item.player)} <span class="text-[11px] font-normal text-slate-400">(${this.escapeHtml(item.kelas || 'Umum')})</span></div>
                                        <div class="text-[11px] text-slate-400 truncate">
                                            ${this.escapeHtml(item.mode)} • Akurasi ${item.accuracy}% • ${item.duration}d
                                        </div>
                                    </div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-display text-lg font-bold text-amber-300">${item.score}</div>
                                    <div class="text-[10px] text-slate-500">${item.date || ''}</div>
                                </div>
                            </div>
                        `;
                    }).join('');
                }

                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            clearLeaderboard() {
                sfx.click();
                this.state.leaderboard = [];
                this.saveToStorage();
                this.openLeaderboardModal();
                this.showToast('Riwayat papan peringkat lokal dibersihkan', 'info');
            }
        }

        let app;
        window.addEventListener('DOMContentLoaded', () => {
            app = new QuizApp();
        });
    </script>
</body>
</html>
