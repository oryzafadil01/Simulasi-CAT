<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulasi CAT CPNS Interaktif - TWK, TIU, TKP &amp; Bank Soal PDF</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- PDF.js CDN (Non-blocking) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js" defer></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #e2e8f0;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #64748b;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-blue-600 selection:text-white">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Confirmation Modal -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-md w-full p-6 space-y-4">
      <div class="flex items-start gap-3">
        <div id="modal-icon-wrap" class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 font-bold text-lg">!</div>
        <div class="space-y-1">
          <h3 id="modal-title" class="text-base font-bold text-slate-900">Konfirmasi</h3>
          <p id="modal-message" class="text-sm text-slate-600 leading-relaxed">Apakah Anda yakin?</p>
        </div>
      </div>
      <div class="flex justify-end gap-2.5 pt-2">
        <button type="button" onclick="window.closeConfirmModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-sm font-semibold hover:bg-slate-100 transition">
          Batal
        </button>
        <button type="button" id="modal-confirm-btn" class="px-4 py-2 rounded-xl bg-blue-600 text-white text-sm font-semibold hover:bg-blue-700 transition shadow-sm">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- Top Navigation Header -->
  <header class="bg-[#0B1120] text-white sticky top-0 z-40 border-b border-slate-800/90 shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <button type="button" onclick="window.navigateTo('home')" class="flex items-center gap-3 text-left group">
        <div class="w-10 h-10 rounded-xl bg-blue-600 group-hover:bg-blue-500 transition flex items-center justify-center font-extrabold text-sm tracking-tight text-white shadow-inner">
          CAT
        </div>
        <div>
          <span class="block text-sm sm:text-base font-extrabold tracking-wide text-white leading-tight">SIMULASI CAT CPNS</span>
          <span class="block text-[11px] text-slate-400 leading-tight">Sistem Latihan Seleksi Kompetensi Dasar</span>
        </div>
      </button>

      <nav class="flex items-center gap-2">
        <button type="button" id="pwa-install-btn" onclick="window.installPwaApp()"
          class="hidden px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition bg-emerald-600 hover:bg-emerald-500 text-white shadow-xs items-center gap-1.5">
          <span>Install App</span>
        </button>
        <button type="button" id="nav-btn-home" onclick="window.navigateTo('home')"
          class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-blue-600 text-white shadow-xs">
          Beranda
        </button>
        <button type="button" id="nav-btn-bank" onclick="window.navigateTo('bank')"
          class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition text-slate-300 hover:text-white hover:bg-slate-800/80 flex items-center gap-2">
          <span>Bank Soal</span>
          <span id="header-bank-count" class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-slate-800 text-slate-200 border border-slate-700">0</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- MAIN CONTAINER -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- =================================================================== -->
    <!-- VIEW 1: BERANDA (HOME)                                              -->
    <!-- =================================================================== -->
    <section id="view-home" class="space-y-6">

      <!-- Hero Banner Gelap Elegan -->
      <div class="bg-[#0B1120] text-white rounded-3xl p-6 sm:p-8 border border-slate-800 shadow-xl">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <!-- Kiri: Judul & Aksi Cepat Upload/Manual -->
          <div class="lg:col-span-7 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-900 border border-slate-700/80 text-xs font-semibold text-slate-200">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span>Standar Penilaian SKD BKN</span>
            </div>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-white leading-snug">
              Persiapkan Diri Menghadapi Seleksi CAT CPNS
            </h1>
            <p class="text-sm text-slate-300 leading-relaxed max-w-2xl">
              Latih kecepatan dan ketepatan mengerjakan soal TWK, TIU, dan TKP (Reguler &amp; HOTS) dengan simulasi waktu nyata, pengacakan soal otomatis, serta import soal dari file PDF.
            </p>
            <div class="flex flex-wrap items-center gap-2.5 pt-1">
              <button type="button" onclick="window.openBankTab('pdf')"
                class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white text-xs sm:text-sm font-bold transition shadow-sm flex items-center gap-2">
                <span>Upload PDF Soal</span>
              </button>
              <button type="button" onclick="window.openBankTab('manual')"
                class="px-4 py-2.5 rounded-xl bg-[#162032] hover:bg-slate-800 border border-slate-700 text-slate-200 text-xs sm:text-sm font-bold transition flex items-center gap-1.5">
                <span>+ Input Manual</span>
              </button>
              <button type="button" onclick="window.resetSeenQuestions()"
                class="px-3.5 py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 text-slate-300 text-xs font-semibold transition"
                title="Reset daftar soal yang sudah pernah muncul agar semua soal diacak ulang">
                Reset Soal Terlihat (<span id="seen-counter-badge">0/0</span>)
              </button>
            </div>
          </div>

          <!-- Kanan: Pengaturan Peserta & Durasi -->
          <div class="lg:col-span-5 bg-[#121B2E] border border-slate-800 rounded-2xl p-5 space-y-4">
            <div>
              <label for="participant-name" class="block text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-1.5">
                Nama Peserta Ujian
              </label>
              <input id="participant-name" type="text" value="Peserta CPNS 2026"
                class="w-full px-3.5 py-2.5 rounded-xl bg-[#0B1120] border border-slate-700 text-sm font-semibold text-white placeholder-slate-500 focus:outline-none focus:border-blue-500" />
            </div>

            <div>
              <label for="duration-mode" class="block text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-1.5">
                Pengaturan Durasi Waktu
              </label>
              <select id="duration-mode" onchange="window.updateAllCardEstimates()"
                class="w-full px-3.5 py-2.5 rounded-xl bg-[#0B1120] border border-slate-700 text-sm font-semibold text-white focus:outline-none focus:border-blue-500">
                <option value="auto">Otomatis (Proporsional ~55 detik/soal, min. 5 mnt)</option>
                <option value="5">5 Menit (Latihan Cepat)</option>
                <option value="10">10 Menit</option>
                <option value="15">15 Menit</option>
                <option value="30">30 Menit</option>
                <option value="45">45 Menit</option>
                <option value="60">60 Menit</option>
                <option value="100">100 Menit (Standar SKD BKN)</option>
              </select>
            </div>
          </div>
        </div>
      </div>

      <!-- Header Bagian Mode Latihan -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pt-1">
        <h2 class="text-lg font-extrabold text-slate-900">Pilih Mode Latihan / Tryout</h2>
        <div class="flex items-center gap-2 text-xs text-slate-500">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 font-semibold border border-emerald-200">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
            Soal Diacak Otomatis (Prioritas Soal Baru)
          </span>
        </div>
      </div>

      <!-- Grid 4 Kolom Sejajar: SKD, TWK, TIU, TKP -->
      <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-5 items-stretch">

        <!-- KARTU 1: TRYOUT SKD LENGKAP -->
        <div class="relative bg-white rounded-2xl border-2 border-blue-600 p-5 shadow-sm flex flex-col justify-between space-y-5">
          <div class="absolute -top-3 right-4 px-2.5 py-0.5 rounded-md bg-blue-600 text-white text-[10px] font-extrabold tracking-wider uppercase shadow-xs">
            Rekomendasi
          </div>
          <div class="space-y-3">
            <div class="w-10 h-10 rounded-xl bg-blue-50 text-blue-600 font-extrabold text-xs flex items-center justify-center border border-blue-100">
              SKD
            </div>
            <div>
              <h3 class="text-base font-extrabold text-slate-900">Tryout SKD Lengkap</h3>
              <p class="text-xs text-slate-500 leading-relaxed mt-1">
                Gabungan paket soal TWK, TIU, dan TKP (Reguler &amp; HOTS) secara berurutan layaknya ujian resmi BKN.
              </p>
            </div>
            <div class="pt-2 border-t border-slate-100 space-y-2 text-xs">
              <div class="flex justify-between">
                <span class="text-slate-500">Total Bank Soal:</span>
                <span id="skd-total-badge" class="font-bold text-blue-600">0 Soal</span>
              </div>
              <div class="flex justify-between">
                <span class="text-slate-500">Komposisi HOTS:</span>
                <span id="skd-hots-badge" class="font-bold text-purple-600">0 HOTS</span>
              </div>
              <div class="flex justify-between">
                <span class="text-slate-500">Estimasi Waktu:</span>
                <span id="skd-duration-badge" class="font-bold text-slate-800">~30 Menit</span>
              </div>
            </div>
          </div>

          <button type="button" onclick="window.startTryoutSKD()"
            class="w-full py-3 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-bold transition shadow-sm flex items-center justify-center gap-1.5">
            <span>Mulai Tryout SKD</span>
            <span>&rarr;</span>
          </button>
        </div>

        <!-- KARTU 2: TWK -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs flex flex-col justify-between space-y-4">
          <div class="space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 font-extrabold text-xs border border-rose-100">TWK</span>
              <span id="twk-stock-badge" class="px-2.5 py-1 rounded-full bg-rose-50/70 text-rose-700 font-semibold text-[11px]">0 Soal</span>
            </div>
            <div>
              <h3 class="text-base font-extrabold text-slate-900">Tes Wawasan Kebangsaan</h3>
              <p class="text-xs text-slate-500 leading-relaxed mt-1">
                Nasionalisme, Integritas, Bela Negara, Empat Konsensus Kebangsaan, &amp; Bahasa Indonesia.
              </p>
            </div>

            <div class="space-y-2.5 pt-1">
              <div>
                <label for="twk-topic" class="block text-[11px] font-bold text-slate-600 mb-1">Jenis Materi:</label>
                <select id="twk-topic" onchange="window.updateCardEstimate('TWK')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Materi TWK</option>
                  <option value="Nasionalisme">Nasionalisme</option>
                  <option value="Integritas">Integritas</option>
                  <option value="Bela negara">Bela negara</option>
                  <option value="Empat konsensus kebangsaan">Empat konsensus kebangsaan</option>
                  <option value="Bahasa Indonesia">Bahasa Indonesia</option>
                </select>
              </div>

              <div>
                <label for="twk-count" class="block text-[11px] font-bold text-slate-600 mb-1">Jumlah Soal Dikerjakan:</label>
                <select id="twk-count" onchange="window.updateCardEstimate('TWK')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="5">5 Soal</option>
                  <option value="10" selected>10 Soal</option>
                  <option value="15">15 Soal</option>
                  <option value="20">20 Soal</option>
                  <option value="30">30 Soal</option>
                  <option value="50">50 Soal</option>
                  <option value="ALL">Semua Soal Tersedia</option>
                </select>
              </div>

              <div>
                <label for="twk-level" class="block text-[11px] font-bold text-slate-600 mb-1">Tingkat Kesulitan:</label>
                <select id="twk-level" onchange="window.updateCardEstimate('TWK')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Level (Reguler + HOTS)</option>
                  <option value="HOTS">Khusus Soal HOTS</option>
                  <option value="Reguler">Reguler Saja</option>
                </select>
              </div>

              <div class="flex items-center justify-between text-[11px] pt-1">
                <span class="text-slate-500">Tersedia / Durasi:</span>
                <span id="twk-estimate" class="font-bold text-rose-700">0 soal &bull; ~5 mnt</span>
              </div>
            </div>
          </div>

          <button type="button" onclick="window.startSubtest('TWK')"
            class="w-full py-3 px-4 rounded-xl bg-[#162032] hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition shadow-xs">
            Mulai Latihan TWK
          </button>
        </div>

        <!-- KARTU 3: TIU -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs flex flex-col justify-between space-y-4">
          <div class="space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 font-extrabold text-xs border border-amber-100">TIU</span>
              <span id="tiu-stock-badge" class="px-2.5 py-1 rounded-full bg-amber-50/70 text-amber-700 font-semibold text-[11px]">0 Soal</span>
            </div>
            <div>
              <h3 class="text-base font-extrabold text-slate-900">Tes Intelegensia Umum</h3>
              <p class="text-xs text-slate-500 leading-relaxed mt-1">
                Kemampuan Verbal, Kemampuan Numerik, dan Kemampuan Figural (Serial, Analogi, Matriks).
              </p>
            </div>

            <div class="space-y-2.5 pt-1">
              <div>
                <label for="tiu-topic" class="block text-[11px] font-bold text-slate-600 mb-1">Jenis Materi:</label>
                <select id="tiu-topic" onchange="window.updateCardEstimate('TIU')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Materi TIU</option>
                  <optgroup label="Kemampuan Verbal">
                    <option value="Kemampuan verbal: Silogisme">Silogisme</option>
                    <option value="Kemampuan verbal: Penalaran induktif">Penalaran induktif</option>
                    <option value="Kemampuan verbal: Penalaran analitis">Penalaran analitis</option>
                  </optgroup>
                  <optgroup label="Kemampuan Numerik">
                    <option value="Kemampuan numerik: Berhitung">Berhitung</option>
                    <option value="Kemampuan numerik: Deret angka">Deret angka</option>
                    <option value="Kemampuan numerik: Perbandingan kuantitatif">Perbandingan kuantitatif</option>
                    <option value="Kemampuan numerik: Soal cerita">Soal cerita</option>
                  </optgroup>
                  <optgroup label="Kemampuan Figural">
                    <option value="Kemampuan figural: Serial">Serial</option>
                    <option value="Kemampuan figural: Analogi gambar">Analogi gambar</option>
                    <option value="Kemampuan figural: Penalaran matriks">Penalaran matriks</option>
                  </optgroup>
                </select>
              </div>

              <div>
                <label for="tiu-count" class="block text-[11px] font-bold text-slate-600 mb-1">Jumlah Soal Dikerjakan:</label>
                <select id="tiu-count" onchange="window.updateCardEstimate('TIU')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="5">5 Soal</option>
                  <option value="10" selected>10 Soal</option>
                  <option value="15">15 Soal</option>
                  <option value="20">20 Soal</option>
                  <option value="30">30 Soal</option>
                  <option value="50">50 Soal</option>
                  <option value="ALL">Semua Soal Tersedia</option>
                </select>
              </div>

              <div>
                <label for="tiu-level" class="block text-[11px] font-bold text-slate-600 mb-1">Tingkat Kesulitan:</label>
                <select id="tiu-level" onchange="window.updateCardEstimate('TIU')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Level (Reguler + HOTS)</option>
                  <option value="HOTS">Khusus Soal HOTS</option>
                  <option value="Reguler">Reguler Saja</option>
                </select>
              </div>

              <div class="flex items-center justify-between text-[11px] pt-1">
                <span class="text-slate-500">Tersedia / Durasi:</span>
                <span id="tiu-estimate" class="font-bold text-amber-700">0 soal &bull; ~5 mnt</span>
              </div>
            </div>
          </div>

          <button type="button" onclick="window.startSubtest('TIU')"
            class="w-full py-3 px-4 rounded-xl bg-[#162032] hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition shadow-xs">
            Mulai Latihan TIU
          </button>
        </div>

        <!-- KARTU 4: TKP -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs flex flex-col justify-between space-y-4">
          <div class="space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 font-extrabold text-xs border border-emerald-100">TKP</span>
              <span id="tkp-stock-badge" class="px-2.5 py-1 rounded-full bg-emerald-50/70 text-emerald-700 font-semibold text-[11px]">0 Soal</span>
            </div>
            <div>
              <h3 class="text-base font-extrabold text-slate-900">Tes Karakteristik Pribadi</h3>
              <p class="text-xs text-slate-500 leading-relaxed mt-1">
                Pelayanan Publik, Jejaring Kerja, Sosial Budaya, Adaptasi TIK, Profesionalisme, &amp; Antiradikalisme.
              </p>
            </div>

            <div class="space-y-2.5 pt-1">
              <div>
                <label for="tkp-topic" class="block text-[11px] font-bold text-slate-600 mb-1">Jenis Materi:</label>
                <select id="tkp-topic" onchange="window.updateCardEstimate('TKP')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Materi TKP</option>
                  <option value="Pelayanan publik">Pelayanan publik</option>
                  <option value="Jejaring kerja">Jejaring kerja</option>
                  <option value="Sosial budaya">Sosial budaya</option>
                  <option value="Adaptasi terhadap perkembangan TIK">Adaptasi terhadap perkembangan TIK</option>
                  <option value="Profesionalisme">Profesionalisme</option>
                  <option value="Antiradikalisme">Antiradikalisme</option>
                </select>
              </div>

              <div>
                <label for="tkp-count" class="block text-[11px] font-bold text-slate-600 mb-1">Jumlah Soal Dikerjakan:</label>
                <select id="tkp-count" onchange="window.updateCardEstimate('TKP')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="5">5 Soal</option>
                  <option value="10" selected>10 Soal</option>
                  <option value="15">15 Soal</option>
                  <option value="20">20 Soal</option>
                  <option value="30">30 Soal</option>
                  <option value="50">50 Soal</option>
                  <option value="ALL">Semua Soal Tersedia</option>
                </select>
              </div>

              <div>
                <label for="tkp-level" class="block text-[11px] font-bold text-slate-600 mb-1">Tingkat Kesulitan:</label>
                <select id="tkp-level" onchange="window.updateCardEstimate('TKP')"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 focus:outline-none focus:border-blue-500">
                  <option value="ALL">Semua Level (Reguler + HOTS)</option>
                  <option value="HOTS">Khusus Soal HOTS</option>
                  <option value="Reguler">Reguler Saja</option>
                </select>
              </div>

              <div class="flex items-center justify-between text-[11px] pt-1">
                <span class="text-slate-500">Tersedia / Durasi:</span>
                <span id="tkp-estimate" class="font-bold text-emerald-700">0 soal &bull; ~5 mnt</span>
              </div>
            </div>
          </div>

          <button type="button" onclick="window.startSubtest('TKP')"
            class="w-full py-3 px-4 rounded-xl bg-[#162032] hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition shadow-xs">
            Mulai Latihan TKP
          </button>
        </div>
      </div>

      <!-- RIWAYAT HASIL LATIHAN & ANALISIS -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center font-extrabold text-sm">
              &#9776;
            </div>
            <div>
              <h2 class="text-base font-extrabold text-slate-900">Riwayat &amp; Analisis Hasil Latihan</h2>
              <p class="text-xs text-slate-500">Statistik akurasi, progres per subtes, serta evaluasi materi terkuat &amp; terlemah</p>
            </div>
          </div>
          <button type="button" id="btn-clear-history" onclick="window.clearHistory()"
            class="hidden px-3 py-1.5 rounded-xl border border-slate-200 text-xs font-semibold text-slate-600 hover:bg-rose-50 hover:text-rose-600 hover:border-rose-200 transition">
            Hapus Riwayat
          </button>
        </div>

        <div id="history-container">
          <div class="border border-dashed border-slate-300 rounded-2xl py-8 px-4 text-center text-xs sm:text-sm text-slate-500">
            Belum ada riwayat latihan. Pilih salah satu mode ujian di atas untuk mulai berlatih!
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- VIEW 2: ANTAMUKA UJIAN CAT                                          -->
    <!-- =================================================================== -->
    <section id="view-exam" class="hidden space-y-5">
      <!-- Bar Status Atas Ujian -->
      <div class="bg-[#0B1120] text-white rounded-2xl p-4 sm:px-6 flex flex-wrap items-center justify-between gap-4 shadow-md border border-slate-800">
        <div class="flex items-center gap-3">
          <span id="exam-subtest-badge" class="px-3 py-1 rounded-xl bg-blue-600 text-white text-xs font-extrabold tracking-wider uppercase">
            TWK
          </span>
          <div>
            <p id="exam-mode-title" class="text-sm font-extrabold text-white">Latihan Subtes TWK</p>
            <p id="exam-participant-label" class="text-xs text-slate-400">Peserta: Peserta CPNS 2026</p>
          </div>
        </div>

        <div class="flex items-center gap-3 sm:gap-4">
          <div id="exam-timer-box" class="px-4 py-2 rounded-xl bg-[#162032] border border-slate-700 text-center">
            <span class="block text-[10px] font-bold uppercase tracking-wider text-slate-400">Sisa Waktu</span>
            <span id="exam-timer-text" class="text-base sm:text-lg font-extrabold font-mono text-emerald-400">10:00</span>
          </div>
          <button type="button" onclick="window.promptFinishExam()"
            class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs sm:text-sm font-bold transition shadow-sm">
            Selesai Ujian
          </button>
        </div>
      </div>

      <!-- Konten Utama Ujian: Area Soal + Navigasi Nomor -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Area Soal (8 Kolom) -->
        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 p-5 sm:p-7 shadow-xs space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100">
            <div class="flex flex-wrap items-center gap-2">
              <span id="q-number-badge" class="text-sm font-extrabold text-slate-900">Soal No. 1 dari 10</span>
              <span id="q-category-pill" class="px-2.5 py-0.5 rounded-lg bg-blue-50 text-blue-700 text-xs font-bold">TWK</span>
              <span id="q-materi-pill" class="px-2.5 py-0.5 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold">Nasionalisme</span>
              <span id="q-hots-pill" class="hidden px-2.5 py-0.5 rounded-lg bg-purple-100 text-purple-700 text-xs font-extrabold">&#9733; HOTS</span>
            </div>
            <span id="q-scoring-info" class="text-[11px] font-semibold text-slate-500">Benar +5 | Salah 0</span>
          </div>

          <!-- Teks Soal -->
          <div id="q-text" class="text-sm sm:text-base text-slate-800 leading-relaxed whitespace-pre-line font-medium">
            Memuat pertanyaan...
          </div>

          <!-- Gambar Soal (Untuk soal figural / diagram dari PDF) -->
          <div id="q-image-wrap" class="hidden">
            <img id="q-image" src="" alt="Ilustrasi Soal" class="w-full max-w-2xl rounded-xl border border-slate-200 shadow-xs bg-white" />
          </div>

          <!-- Pilihan Ganda A - E -->
          <div id="q-options-container" class="space-y-2.5 pt-2"></div>

          <!-- Tombol Navigasi Bawah Soal -->
          <div class="flex flex-wrap items-center justify-between gap-2.5 pt-4 border-t border-slate-100">
            <div class="flex items-center gap-2">
              <button type="button" onclick="window.prevQuestion()"
                class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 hover:bg-slate-50 text-xs sm:text-sm font-bold transition">
                &larr; Sebelumnya
              </button>
              <button type="button" onclick="window.toggleDoubtful()"
                class="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs sm:text-sm font-bold transition shadow-xs">
                Ragu-ragu
              </button>
            </div>
            <button type="button" onclick="window.saveAndNext()"
              class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-bold transition shadow-sm">
              Simpan &amp; Lanjutkan &rarr;
            </button>
          </div>
        </div>

        <!-- Sidebar Navigasi Nomor Soal (4 Kolom) -->
        <div class="lg:col-span-4 bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-extrabold text-slate-900">Navigasi Nomor Soal</h3>
            <span id="exam-progress-text" class="text-xs font-bold text-blue-600">0/0 Dijawab</span>
          </div>

          <div id="question-nav-grid" class="grid grid-cols-5 sm:grid-cols-6 lg:grid-cols-5 gap-2 max-h-80 overflow-y-auto pr-1"></div>

          <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-3 text-[11px] font-semibold text-slate-600">
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-emerald-600 inline-block"></span>
              <span>Sudah Dijawab</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-amber-400 inline-block"></span>
              <span>Ragu-ragu</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-white border border-slate-300 inline-block"></span>
              <span>Belum Dijawab</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- VIEW 3: HASIL UJIAN & PEMBAHASAN                                    -->
    <!-- =================================================================== -->
    <section id="view-result" class="hidden space-y-6">
      <div class="bg-[#0B1120] text-white rounded-3xl p-6 sm:p-8 border border-slate-800 shadow-xl flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div class="space-y-2">
          <div id="result-status-badge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-xs font-extrabold">
            LULUS PASSING GRADE
          </div>
          <h2 id="result-title" class="text-2xl sm:text-3xl font-extrabold text-white">Hasil Evaluasi Latihan</h2>
          <p id="result-subtitle" class="text-xs sm:text-sm text-slate-300">Peserta: Peserta CPNS 2026</p>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <button type="button" onclick="window.retrySameModeRandomized()"
            class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white text-xs sm:text-sm font-bold transition shadow-sm">
            Kerjakan Lagi (Soal Acak Baru)
          </button>
          <button type="button" onclick="window.navigateTo('home')"
            class="px-4 py-2.5 rounded-xl bg-[#162032] hover:bg-slate-800 border border-slate-700 text-slate-200 text-xs sm:text-sm font-bold transition">
            Kembali ke Beranda
          </button>
        </div>
      </div>

      <!-- Kartu Skor Ringkas -->
      <div id="result-score-cards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>

      <!-- Pembahasan Soal -->
      <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3 pb-3 border-b border-slate-100">
          <h3 class="text-base font-extrabold text-slate-900">Pembahasan &amp; Kunci Jawaban</h3>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="window.filterReview('ALL')" id="rev-filter-ALL"
              class="px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-600 text-white">Semua</button>
            <button type="button" onclick="window.filterReview('WRONG')" id="rev-filter-WRONG"
              class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200">Perlu Evaluasi</button>
            <button type="button" onclick="window.filterReview('HOTS')" id="rev-filter-HOTS"
              class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200">&#9733; Khusus HOTS</button>
          </div>
        </div>

        <div id="review-list" class="space-y-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- VIEW 4: MANAJEMEN BANK SOAL (DAFTAR, MANUAL, UPLOAD PDF)            -->
    <!-- =================================================================== -->
    <section id="view-bank" class="hidden space-y-5">
      <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
        <!-- Tab Header Bank Soal -->
        <div class="bg-[#0B1120] text-white px-5 py-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-base sm:text-lg font-extrabold">Manajemen Bank Soal CPNS</h2>
            <p class="text-xs text-slate-400">Kelola soal bawaan, input soal manual, atau ekstrak soal teks &amp; figural dari file PDF</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" id="tab-bank-list" onclick="window.switchBankTab('list')"
              class="px-3.5 py-2 rounded-xl text-xs font-bold bg-blue-600 text-white">
              Daftar Soal (<span id="bank-tab-count">0</span>)
            </button>
            <button type="button" id="tab-bank-manual" onclick="window.switchBankTab('manual')"
              class="px-3.5 py-2 rounded-xl text-xs font-bold bg-[#162032] text-slate-300 hover:text-white">
              + Input Manual
            </button>
            <button type="button" id="tab-bank-pdf" onclick="window.switchBankTab('pdf')"
              class="px-3.5 py-2 rounded-xl text-xs font-bold bg-[#162032] text-slate-300 hover:text-white">
              Upload PDF Soal
            </button>
          </div>
        </div>

        <!-- TAB 1: DAFTAR BANK SOAL -->
        <div id="panel-bank-list" class="p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              <select id="bank-filter-cat" onchange="window.renderBankList()"
                class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
                <option value="ALL">Semua Subtes</option>
                <option value="TWK">TWK</option>
                <option value="TIU">TIU</option>
                <option value="TKP">TKP</option>
              </select>
              <select id="bank-filter-level" onchange="window.renderBankList()"
                class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
                <option value="ALL">Semua Level</option>
                <option value="HOTS">HOTS</option>
                <option value="Reguler">Reguler</option>
              </select>
            </div>
            <button type="button" onclick="window.resetDefaultBank()"
              class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold text-slate-600 hover:bg-slate-100">
              Reset ke Soal Bawaan
            </button>
          </div>

          <div id="bank-questions-list" class="space-y-3 max-h-[36rem] overflow-y-auto pr-1"></div>
        </div>

        <!-- TAB 2: INPUT MANUAL SOAL -->
        <div id="panel-bank-manual" class="hidden p-5 sm:p-6">
          <form onsubmit="window.handleManualSubmit(event)" class="space-y-4 max-w-3xl">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Subtes</label>
                <select id="manual-category" onchange="window.onManualCategoryChange()"
                  class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white">
                  <option value="TWK">TWK</option>
                  <option value="TIU">TIU</option>
                  <option value="TKP">TKP</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Jenis Materi</label>
                <select id="manual-materi"
                  class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white"></select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Tingkat Kesulitan</label>
                <select id="manual-level"
                  class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white">
                  <option value="Reguler">Reguler</option>
                  <option value="HOTS">HOTS</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Teks Pertanyaan</label>
              <textarea id="manual-question" rows="3" required placeholder="Tuliskan soal lengkap di sini..."
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-blue-500"></textarea>
            </div>

            <div class="space-y-2.5">
              <label class="block text-xs font-bold text-slate-700">Pilihan Jawaban (A - E)</label>
              <div class="grid grid-cols-1 gap-2">
                <input id="manual-opt-0" type="text" required placeholder="Opsi A" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                <input id="manual-opt-1" type="text" required placeholder="Opsi B" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                <input id="manual-opt-2" type="text" required placeholder="Opsi C" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                <input id="manual-opt-3" type="text" required placeholder="Opsi D" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
                <input id="manual-opt-4" type="text" required placeholder="Opsi E" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
              </div>
            </div>

            <!-- Kunci Jawaban TWK/TIU -->
            <div id="manual-key-wrap">
              <label class="block text-xs font-bold text-slate-700 mb-1">Kunci Jawaban Benar (+5 Poin)</label>
              <select id="manual-correct-index" class="w-full sm:w-48 px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
                <option value="0">Opsi A</option>
                <option value="1">Opsi B</option>
                <option value="2">Opsi C</option>
                <option value="3">Opsi D</option>
                <option value="4">Opsi E</option>
              </select>
            </div>

            <!-- Bobot Nilai TKP -->
            <div id="manual-tkp-weights-wrap" class="hidden space-y-2">
              <label class="block text-xs font-bold text-slate-700">Bobot Nilai Tiap Opsi TKP (1 - 5 Poin)</label>
              <div class="grid grid-cols-5 gap-2">
                <div>
                  <span class="block text-[11px] font-bold text-slate-500 mb-1">Opsi A</span>
                  <input id="manual-score-0" type="number" min="1" max="5" value="5" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
                </div>
                <div>
                  <span class="block text-[11px] font-bold text-slate-500 mb-1">Opsi B</span>
                  <input id="manual-score-1" type="number" min="1" max="5" value="4" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
                </div>
                <div>
                  <span class="block text-[11px] font-bold text-slate-500 mb-1">Opsi C</span>
                  <input id="manual-score-2" type="number" min="1" max="5" value="3" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
                </div>
                <div>
                  <span class="block text-[11px] font-bold text-slate-500 mb-1">Opsi D</span>
                  <input id="manual-score-3" type="number" min="1" max="5" value="2" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
                </div>
                <div>
                  <span class="block text-[11px] font-bold text-slate-500 mb-1">Opsi E</span>
                  <input id="manual-score-4" type="number" min="1" max="5" value="1" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
                </div>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Pembahasan / Penjelasan</label>
              <textarea id="manual-explanation" rows="2" placeholder="Jelaskan alasan jawaban yang benar..."
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-blue-500"></textarea>
            </div>

            <button type="submit" class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-bold transition shadow-sm">
              Simpan ke Bank Soal
            </button>
          </form>
        </div>

        <!-- TAB 3: UPLOAD PDF SOAL -->
        <div id="panel-bank-pdf" class="hidden p-5 sm:p-6 space-y-5">
          <div class="bg-blue-50/70 border border-blue-200 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="space-y-1">
              <h3 class="text-sm font-extrabold text-blue-950">Import Soal Otomatis dari Dokumen PDF (Teks &amp; Figural/Gambar)</h3>
              <p class="text-xs text-blue-800">Mendukung soal teks pilihan ganda (A–E), soal bergambar/figural TIU, serta pencocokan otomatis Kunci Jawaban &amp; Pembahasan di bagian akhir PDF.</p>
            </div>
            <button type="button" onclick="window.downloadPdfTemplate()"
              class="px-3.5 py-2 rounded-xl bg-white border border-blue-300 text-blue-700 hover:bg-blue-100 text-xs font-bold transition shrink-0">
              Download Template Format
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Kategori Default</label>
              <select id="pdf-default-category" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold bg-white">
                <option value="TWK">TWK</option>
                <option value="TIU" selected>TIU</option>
                <option value="TKP">TKP</option>
              </select>
            </div>
            <div class="sm:col-span-2">
              <label class="block text-xs font-bold text-slate-700 mb-1">Pilih File PDF Soal (.pdf)</label>
              <input id="pdf-file-input" type="file" accept=".pdf" onchange="window.handlePdfUpload(event)"
                class="w-full text-xs text-slate-600 file:mr-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-blue-600 file:text-white hover:file:bg-blue-700 border border-slate-300 rounded-xl p-1.5 bg-white" />
            </div>
          </div>

          <div id="pdf-loading-indicator" class="hidden py-6 text-center space-y-1 bg-slate-50 rounded-2xl border border-slate-200">
            <p id="pdf-loading-text" class="text-xs font-bold text-blue-700">Sedang mengekstrak teks &amp; gambar soal dari file PDF, mohon tunggu...</p>
            <p class="text-[11px] text-slate-500">Untuk PDF figural berisi banyak gambar, proses pemotongan diagram membutuhkan beberapa detik.</p>
          </div>

          <div id="pdf-preview-section" class="hidden space-y-4 pt-3 border-t border-slate-200">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h4 class="text-sm font-extrabold text-slate-900">
                Preview Hasil Ekstrak (<span id="pdf-detected-count">0</span> Soal Terdeteksi)
              </h4>
              <button type="button" onclick="window.saveParsedPdfQuestions()"
                class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition shadow-sm">
                Simpan Semua ke Bank Soal
              </button>
            </div>
            <div id="pdf-preview-list" class="space-y-3 max-h-[34rem] overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer class="bg-white border-t border-slate-200 py-4 px-4 text-center text-xs text-slate-500">
    Simulasi CAT CPNS Interaktif &bull; Latihan TWK, TIU, TKP &amp; Manajemen Bank Soal PDF (PWA)
  </footer>

  <!-- ===================================================================== -->
  <!-- LOGIKA APLIKASI UTAMA + PWA MANIFEST & SERVICE WORKER                -->
  <!-- ===================================================================== -->
  <script>
    (function () {
      'use strict';

      // =====================================================================
      // 0. INISIALISASI PWA (MANIFEST DINAMIS + SERVICE WORKER + INSTALL PROMPT)
      // =====================================================================
      let deferredInstallPrompt = null;

      function createAppIconDataUrl(size) {
        const c = document.createElement('canvas');
        c.width = size;
        c.height = size;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#0B1120';
        ctx.fillRect(0, 0, size, size);

        const pad = Math.round(size * 0.14);
        const rad = Math.round(size * 0.22);
        ctx.fillStyle = '#2563EB';
        ctx.beginPath();
        ctx.roundRect(pad, pad, size - pad * 2, size - pad * 2, rad);
        ctx.fill();

        ctx.fillStyle = '#FFFFFF';
        ctx.font = `800 ${Math.round(size * 0.28)}px Inter, Arial, sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('CAT', size / 2, size / 2 + Math.round(size * 0.02));
        return c.toDataURL('image/png');
      }

      function setupPwaManifestAndWorker() {
        try {
          const icon192 = createAppIconDataUrl(192);
          const icon512 = createAppIconDataUrl(512);

          const appleLink = document.createElement('link');
          appleLink.rel = 'apple-touch-icon';
          appleLink.href = icon192;
          document.head.appendChild(appleLink);

          const manifestObj = {
            name: 'Simulasi CAT CPNS Interaktif',
            short_name: 'CAT CPNS',
            description: 'Latihan SKD CPNS (TWK, TIU, TKP Reguler & HOTS) dengan import soal PDF.',
            start_url: window.location.href,
            scope: './',
            display: 'standalone',
            background_color: '#0B1120',
            theme_color: '#0B1120',
            icons: [
              { src: icon192, sizes: '192x192', type: 'image/png', purpose: 'any maskable' },
              { src: icon512, sizes: '512x512', type: 'image/png', purpose: 'any maskable' }
            ]
          };

          const manifestBlob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
          const manifestUrl = URL.createObjectURL(manifestBlob);
          const manifestLink = document.createElement('link');
          manifestLink.rel = 'manifest';
          manifestLink.href = manifestUrl;
          document.head.appendChild(manifestLink);

          if ('serviceWorker' in navigator && (window.location.protocol === 'https:' || window.location.hostname === 'localhost' || window.location.hostname === '127.0.0.1')) {
            const swCode = `
              const CACHE_NAME = 'cat-cpns-pwa-v1';
              self.addEventListener('install', (event) => {
                self.skipWaiting();
              });
              self.addEventListener('activate', (event) => {
                event.waitUntil(self.clients.claim());
              });
              self.addEventListener('fetch', (event) => {
                if (event.request.method !== 'GET') return;
                event.respondWith(
                  caches.match(event.request).then((cached) => {
                    return cached || fetch(event.request).then((resp) => {
                      const copy = resp.clone();
                      caches.open(CACHE_NAME).then((cache) => cache.put(event.request, copy)).catch(() => {});
                      return resp;
                    }).catch(() => cached);
                  })
                );
              });
            `;
            const swBlob = new Blob([swCode], { type: 'application/javascript' });
            const swUrl = URL.createObjectURL(swBlob);
            navigator.serviceWorker.register(swUrl).catch(() => {});
          }
        } catch (e) {}
      }

      window.addEventListener('beforeinstallprompt', (e) => {
        e.preventDefault();
        deferredInstallPrompt = e;
        const btn = document.getElementById('pwa-install-btn');
        if (btn) btn.classList.remove('hidden');
      });

      window.addEventListener('appinstalled', () => {
        deferredInstallPrompt = null;
        const btn = document.getElementById('pwa-install-btn');
        if (btn) btn.classList.add('hidden');
        showToast('Aplikasi CAT CPNS berhasil diinstal ke perangkat!', 'success');
      });

      async function installPwaApp() {
        if (!deferredInstallPrompt) {
          showToast('Buka menu browser (⋮ / Share) lalu pilih "Tambahkan ke Layar Utama" atau "Install App".', 'info');
          return;
        }
        deferredInstallPrompt.prompt();
        const choice = await deferredInstallPrompt.userChoice;
        deferredInstallPrompt = null;
        const btn = document.getElementById('pwa-install-btn');
        if (btn) btn.classList.add('hidden');
        if (choice && choice.outcome === 'accepted') {
          showToast('Instalasi aplikasi dimulai...', 'success');
        }
      }

      // =====================================================================
      // 1. DAFTAR MATERI & BANK SOAL BAWAAN (REGULER + HOTS)
      // =====================================================================
      const SUBTEST_TOPICS = {
        TWK: [
          'Nasionalisme',
          'Integritas',
          'Bela negara',
          'Empat konsensus kebangsaan',
          'Bahasa Indonesia'
        ],
        TIU: [
          'Kemampuan verbal: Silogisme',
          'Kemampuan verbal: Penalaran induktif',
          'Kemampuan verbal: Penalaran analitis',
          'Kemampuan numerik: Berhitung',
          'Kemampuan numerik: Deret angka',
          'Kemampuan numerik: Perbandingan kuantitatif',
          'Kemampuan numerik: Soal cerita',
          'Kemampuan figural: Serial',
          'Kemampuan figural: Analogi gambar',
          'Kemampuan figural: Penalaran matriks'
        ],
        TKP: [
          'Pelayanan publik',
          'Jejaring kerja',
          'Sosial budaya',
          'Adaptasi terhadap perkembangan TIK',
          'Profesionalisme',
          'Antiradikalisme'
        ]
      };

      const DEFAULT_QUESTIONS = [
        {
          id: 'twk-1',
          category: 'TWK',
          materi: 'Empat konsensus kebangsaan',
          level: 'Reguler',
          question: 'Semboyan Bhinneka Tunggal Ika yang tertulis pada pita burung Garuda Pancasila berasal dari kitab Sutasoma karya...',
          options: ['Mpu Prapanca', 'Mpu Tantular', 'Mpu Sedah', 'Mpu Panuluh', 'Mpu Gandring'],
          correctIndex: 1,
          explanation: 'Semboyan Bhinneka Tunggal Ika terdapat dalam Kakawin Sutasoma karangan Mpu Tantular pada masa Kerajaan Majapahit.'
        },
        {
          id: 'twk-2',
          category: 'TWK',
          materi: 'Empat konsensus kebangsaan',
          level: 'Reguler',
          question: 'Pasal 1 ayat (3) UUD Negara Republik Indonesia Tahun 1945 hasil amandemen menegaskan bahwa...',
          options: [
            'Kedaulatan berada di tangan rakyat',
            'Negara Indonesia adalah negara hukum',
            'Negara Indonesia ialah negara kesatuan yang berbentuk republik',
            'Presiden memegang kekuasaan pemerintahan',
            'Bahasa Negara ialah Bahasa Indonesia'
          ],
          correctIndex: 1,
          explanation: 'Pasal 1 ayat (3) UUD NRI 1945 berbunyi: "Negara Indonesia adalah negara hukum."'
        },
        {
          id: 'twk-3',
          category: 'TWK',
          materi: 'Nasionalisme',
          level: 'Reguler',
          question: 'Organisasi pergerakan nasional pertama di Indonesia yang didirikan pada tanggal 20 Mei 1908 oleh Dr. Sutomo bersama para mahasiswa STOVIA adalah...',
          options: ['Sarekat Islam', 'Indische Partij', 'Budi Utomo', 'Perhimpunan Indonesia', 'Taman Siswa'],
          correctIndex: 2,
          explanation: 'Budi Utomo didirikan pada 20 Mei 1908 dan diperingati setiap tahun sebagai Hari Kebangkitan Nasional.'
        },
        {
          id: 'twk-4',
          category: 'TWK',
          materi: 'Integritas',
          level: 'Reguler',
          question: 'Nilai dasar integritas yang menuntut seorang ASN untuk berani menyatakan kebenaran meskipun menghadapi tekanan dari rekan kerja maupun atasan disebut...',
          options: ['Peduli', 'Mandiri', 'Disiplin', 'Keberanian', 'Sederhana'],
          correctIndex: 3,
          explanation: 'Keberanian adalah salah satu dari 9 nilai integritas KPK untuk menegakkan kebenaran dan keadilan tanpa takut risiko.'
        },
        {
          id: 'twk-5',
          category: 'TWK',
          materi: 'Bela negara',
          level: 'Reguler',
          question: 'Wujud keikutsertaan warga negara dalam upaya bela negara di lingkungan profesi masing-masing dapat dilakukan melalui...',
          options: [
            'Mengikuti wajib militer secara sukarela di luar negeri',
            'Pengabdian sesuai profesi secara profesional dan bertanggung jawab',
            'Membentuk milisi sipil di tingkat kelurahan',
            'Mengutamakan produk luar negeri demi efisiensi',
            'Menolak seluruh kerja sama internasional'
          ],
          correctIndex: 1,
          explanation: 'Sesuai UU No. 3 Tahun 2002 tentang Pertahanan Negara, salah satu bentuk bela negara adalah pengabdian sesuai dengan profesi.'
        },
        {
          id: 'twk-6',
          category: 'TWK',
          materi: 'Bahasa Indonesia',
          level: 'Reguler',
          question: 'Penulisan kata baku sesuai EYD V (Ejaan yang Disempurnakan Edisi Kelima) yang tepat di bawah ini adalah...',
          options: [
            'Resiko, apotik, analisa',
            'Risiko, apotek, analisis',
            'Risiko, apotik, analisa',
            'Resiko, apotek, analisis',
            'Risiko, apotek, analisa'
          ],
          correctIndex: 1,
          explanation: 'Bentuk baku dalam KBBI adalah risiko, apotek, dan analisis.'
        },
        {
          id: 'twk-7',
          category: 'TWK',
          materi: 'Nasionalisme',
          level: 'HOTS',
          question: 'Fenomena digitalisasi sering memicu polarisasi identitas berbasis algoritma media sosial yang menggerus kohesi kebangsaan generasi muda. Strategi penguatan nasionalisme yang paling relevan dan transformatif menghadapi kondisi tersebut adalah...',
          options: [
            'Membatasi akses internet secara menyeluruh pada jam kerja',
            'Mengharuskan seluruh konten digital mendapatkan izin sensor sebelum diunggah',
            'Mengarusutamakan literasi digital berbasis nilai Pancasila dan ruang dialog lintas budaya yang inklusif',
            'Menghapus seluruh perbedaan budaya lokal agar tercipta keseragaman nasional',
            'Melarang penggunaan bahasa asing di seluruh platform digital'
          ],
          correctIndex: 2,
          explanation: 'Nasionalisme modern menuntut penguatan literasi digital kritis berlandaskan Pancasila dan dialog inklusif tanpa memberangus kebebasan sipil.'
        },
        {
          id: 'twk-8',
          category: 'TWK',
          materi: 'Integritas',
          level: 'HOTS',
          question: 'Seorang pejabat pembuat komitmen menemukan bahwa vendor pemenang tender pengadaan alat kesehatan merupakan perusahaan milik kerabat dekat atasannya, namun seluruh dokumen administrasi vendor tersebut tampak lengkap secara formal. Sikap berintegritas tertinggi yang harus diambil adalah...',
          options: [
            'Tetap menandatangani kontrak karena secara administratif sudah memenuhi syarat',
            'Menunda pencairan anggaran tanpa memberikan penjelasan tertulis',
            'Melaporkan potensi benturan kepentingan (conflict of interest) secara tertulis kepada unit kepatuhan/inspektorat dan meminta reviu objektif',
            'Mengundurkan diri secara diam-diam agar tidak terlibat masalah hukum',
            'Meminta vendor tersebut memberikan potongan harga sebagai kompensasi'
          ],
          correctIndex: 2,
          explanation: 'Integritas publik menuntut pencegahan conflict of interest secara transparan melalui pelaporan resmi ke mekanisme pengawasan internal.'
        },
        {
          id: 'twk-9',
          category: 'TWK',
          materi: 'Bela negara',
          level: 'HOTS',
          question: 'Ancaman nirmiliter di bidang ketahanan pangan dan alih fungsi lahan pertanian produktif dapat melemahkan kedaulatan negara dalam jangka panjang. Implementasi nilai bela negara oleh ASN perencana pembangunan daerah adalah...',
          options: [
            'Mengizinkan konversi lahan sawah irigasi teknis demi mengejar PAD jangka pendek',
            'Menyusun kebijakan tata ruang berkelanjutan yang melindungi Lahan Pertanian Pangan Berkelanjutan (LP2B) dan memberdayakan petani lokal',
            'Mengandalkan impor beras sepenuhnya karena harganya lebih murah di pasar global',
            'Menyerahkan seluruh kebijakan tata ruang kepada mekanisme pasar bebas',
            'Mengalihkan anggaran pertanian untuk pembangunan gedung perkantoran baru'
          ],
          correctIndex: 1,
          explanation: 'Perlindungan LP2B dan kemandirian pangan merupakan manifestasi bela negara dalam menghadapi ancaman ketahanan nasional.'
        },
        {
          id: 'twk-10',
          category: 'TWK',
          materi: 'Empat konsensus kebangsaan',
          level: 'HOTS',
          question: 'Dalam sistem ketatanegaraan Indonesia pasca-amandemen UUD 1945, mekanisme checks and balances antara Presiden dan DPR dalam pembentukan undang-undang tercermin dari ketentuan bahwa...',
          options: [
            'Presiden dapat membubarkan DPR apabila RUU tidak disetujui',
            'Setiap rancangan undang-undang dibahas oleh DPR dan Presiden untuk mendapat persetujuan bersama',
            'DPR berhak memberhentikan Presiden kapan saja tanpa melalui Mahkamah Konstitusi',
            'Mahkamah Agung berwenang membatalkan undang-undang terhadap UUD 1945',
            'Presiden berhak menetapkan APBN tanpa persetujuan DPR'
          ],
          correctIndex: 1,
          explanation: 'Pasal 20 ayat (2) UUD 1945 menyatakan setiap RUU dibahas oleh DPR dan Presiden untuk mendapat persetujuan bersama sebagai wujud checks and balances.'
        },
        {
          id: 'twk-11',
          category: 'TWK',
          materi: 'Bahasa Indonesia',
          level: 'HOTS',
          question: 'Cermati kalimat berikut: "Dalam rapat koordinasi kemarin membahas tentang strategi percepatan reformasi birokrasi di lingkungan kementerian." Perbaikan kalimat tersebut agar menjadi kalimat efektif sesuai kaidah Bahasa Indonesia adalah...',
          options: [
            'Dalam rapat koordinasi kemarin membahas strategi percepatan reformasi birokrasi di lingkungan kementerian.',
            'Rapat koordinasi kemarin membahas tentang strategi percepatan reformasi birokrasi di lingkungan kementerian.',
            'Rapat koordinasi kemarin membahas strategi percepatan reformasi birokrasi di lingkungan kementerian.',
            'Pada rapat koordinasi kemarin dibahas tentang strategi percepatan reformasi birokrasi di lingkungan kementerian.',
            'Di dalam rapat koordinasi kemarin membahas strategi percepatan reformasi birokrasi.'
          ],
          correctIndex: 2,
          explanation: 'Preposisi "dalam" di awal kalimat menghilangkan fungsi subjek, sedangkan verba transitif "membahas" tidak boleh diikuti preposisi "tentang".'
        },
        {
          id: 'tiu-1',
          category: 'TIU',
          materi: 'Kemampuan verbal: Silogisme',
          level: 'Reguler',
          question: 'Semua peserta seleksi CPNS wajib membawa kartu ujian. Sebagian mahasiswa tingkat akhir adalah peserta seleksi CPNS. Simpulan yang paling tepat adalah...',
          options: [
            'Semua mahasiswa tingkat akhir wajib membawa kartu ujian',
            'Sebagian mahasiswa tingkat akhir wajib membawa kartu ujian',
            'Semua yang membawa kartu ujian adalah mahasiswa tingkat akhir',
            'Tidak ada mahasiswa tingkat akhir yang membawa kartu ujian',
            'Sebagian peserta seleksi CPNS tidak membawa kartu ujian'
          ],
          correctIndex: 1,
          explanation: 'Premis 1: Semua A adalah B. Premis 2: Sebagian C adalah A. Simpulan sah: Sebagian C adalah B.'
        },
        {
          id: 'tiu-2',
          category: 'TIU',
          materi: 'Kemampuan numerik: Deret angka',
          level: 'Reguler',
          question: 'Tentukan angka yang tepat untuk melengkapi deret berikut:\n4, 7, 12, 19, 28, ...',
          options: ['37', '39', '41', '43', '45'],
          correctIndex: 1,
          explanation: 'Selisih antar suku adalah bilangan ganjil berurutan: +3, +5, +7, +9, sehingga berikutnya +11 -> 28 + 11 = 39.'
        },
        {
          id: 'tiu-3',
          category: 'TIU',
          materi: 'Kemampuan numerik: Berhitung',
          level: 'Reguler',
          question: 'Hasil dari 37,5% dari 240 ditambah 0,25 × 160 adalah...',
          options: ['110', '120', '130', '140', '150'],
          correctIndex: 2,
          explanation: '37,5% = 3/8, maka (3/8) × 240 = 90. Sedangkan 0,25 × 160 = 40. Total = 90 + 40 = 130.'
        },
        {
          id: 'tiu-4',
          category: 'TIU',
          materi: 'Kemampuan numerik: Perbandingan kuantitatif',
          level: 'Reguler',
          question: 'Diketahui x adalah harga barang setelah diskon 20% dari harga awal Rp250.000, sedangkan y = Rp205.000. Hubungan antara x dan y yang tepat adalah...',
          options: ['x > y', 'x < y', 'x = y', '2x = y', 'Hubungan x dan y tidak dapat ditentukan'],
          correctIndex: 1,
          explanation: 'x = 80% × Rp250.000 = Rp200.000. Karena y = Rp205.000, maka x < y.'
        },
        {
          id: 'tiu-5',
          category: 'TIU',
          materi: 'Kemampuan verbal: Penalaran induktif',
          level: 'Reguler',
          question: 'Data menunjukkan bahwa dalam lima tahun terakhir, kota-kota yang memperluas jalur transportasi publik terintegrasi mengalami penurunan tingkat kemacetan rata-rata sebesar 28% serta peningkatan kualitas udara. Pernyataan yang paling didukung oleh data tersebut adalah...',
          options: [
            'Kemacetan kota hanya disebabkan oleh kurangnya jalan tol',
            'Pengembangan transportasi publik terintegrasi berkorelasi positif dengan kelancaran lalu lintas dan kualitas udara',
            'Seluruh warga kota sudah meninggalkan kendaraan pribadi',
            'Kualitas udara tidak dipengaruhi oleh volume kendaraan bermotor',
            'Kota tanpa transportasi publik pasti tidak memiliki polusi udara'
          ],
          correctIndex: 1,
          explanation: 'Penalaran induktif menarik generalisasi yang selaras langsung dengan fakta empiris pada premis.'
        },
        {
          id: 'tiu-6',
          category: 'TIU',
          materi: 'Kemampuan figural: Serial',
          level: 'Reguler',
          question: 'Perhatikan pola barisan simbol berikut:\n[▲]  ->  [▲■]  ->  [▲■●]  ->  [▲■●◆]  ->  [ ? ]\nJika setiap langkah menambah 1 bangun di kanan dan menggeser bangun paling kiri ke ujung kanan setelah langkah ke-4, maka susunan ke-5 adalah...',
          options: ['■●◆▲★', '▲■●◆★', '★▲■●◆', '◆●■▲★', '■▲●◆★'],
          correctIndex: 0,
          explanation: 'Langkah ke-4 menghasilkan ▲■●◆. Menambah ★ di kanan menjadi ▲■●◆★, lalu menggeser bangun paling kiri (▲) ke ujung kanan menghasilkan ■●◆▲★.'
        },
        {
          id: 'tiu-7',
          category: 'TIU',
          materi: 'Kemampuan verbal: Penalaran analitis',
          level: 'HOTS',
          question: 'Lima peserta wawancara (A, B, C, D, E) dijadwalkan secara berurutan dari pukul 08.00 hingga 12.00 (masing-masing 1 jam). Diketahui: (1) C diwawancarai tepat sebelum E; (2) A tidak berada di urutan pertama maupun terakhir; (3) B diwawancarai pada pukul 08.00; (4) D berada di urutan setelah E. Siapakah yang diwawancarai pada pukul 10.00?',
          options: ['A', 'B', 'C', 'D', 'E'],
          correctIndex: 4,
          explanation: 'Urutan jam: 08.00 = B. Karena C tepat sebelum E dan D setelah E, serta A bukan terakhir, susunan satu-satunya yang memenuhi adalah: 08.00 (B), 09.00 (C), 10.00 (E), 11.00 (A), 12.00 (D).'
        },
        {
          id: 'tiu-8',
          category: 'TIU',
          materi: 'Kemampuan numerik: Soal cerita',
          level: 'HOTS',
          question: 'Sebuah proyek digitalisasi arsip dapat diselesaikan oleh Tim A dalam 12 hari dan Tim B dalam 18 hari. Kedua tim bekerja bersama selama 4 hari, kemudian Tim A dialihkan ke tugas lain sehingga sisa pekerjaan diselesaikan oleh Tim B seorang diri. Total waktu yang dibutuhkan hingga seluruh arsip selesai didigitalisasi adalah...',
          options: ['10 hari', '11 hari', '12 hari', '13 hari', '14 hari'],
          correctIndex: 2,
          explanation: 'Dalam 4 hari bersama: 4 × (1/12 + 1/18) = 4 × (5/36) = 20/36 = 5/9 bagian. Sisa pekerjaan = 4/9 bagian. Waktu Tim B sendiri = (4/9) ÷ (1/18) = 8 hari. Total = 4 + 8 = 12 hari.'
        },
        {
          id: 'tiu-9',
          category: 'TIU',
          materi: 'Kemampuan figural: Penalaran matriks',
          level: 'HOTS',
          question: 'Perhatikan matriks pola angka dan simbol 3×3 berikut:\nBaris 1: [2●]   [4■]   [6▲]\nBaris 2: [3■]   [6▲]   [9●]\nBaris 3: [5▲]   [10●]  [ ? ]\nElemen yang paling tepat untuk mengisi tanda tanya (?) pada baris ke-3 kolom ke-3 adalah...',
          options: ['15■', '15●', '15▲', '12■', '20■'],
          correctIndex: 0,
          explanation: 'Pola angka tiap baris adalah kelipatan 1×, 2×, dan 3× dari kolom pertama (5 × 3 = 15). Pola simbol pada setiap baris memuat tiga simbol berbeda (●, ■, ▲); baris ke-3 sudah memiliki ▲ dan ●, sehingga kolom ke-3 adalah ■ -> 15■.'
        },
        {
          id: 'tiu-10',
          category: 'TIU',
          materi: 'Kemampuan figural: Analogi gambar',
          level: 'HOTS',
          question: 'Analogi Pola Transformasi:\n[Panah Atas Hitam + Titik Kiri Bawah]  :  [Panah Kanan Putih + Titik Kiri Atas]  =\n[Segitiga Bawah Putih + Titik Kanan Atas]  :  [ ? ]\nAturan transformasi dari elemen pertama ke kedua adalah rotasi 90° searah jarum jam dan pembalikan warna isi bangun utama (hitam <-> putih). Hasil yang tepat adalah...',
          options: [
            'Segitiga Kiri Hitam + Titik Kanan Bawah',
            'Segitiga Kanan Hitam + Titik Kiri Bawah',
            'Segitiga Kiri Putih + Titik Kanan Bawah',
            'Segitiga Atas Hitam + Titik Kiri Atas',
            'Segitiga Kiri Hitam + Titik Kiri Atas'
          ],
          correctIndex: 0,
          explanation: 'Rotasi 90° searah jarum jam mengubah arah Bawah menjadi Kiri, titik Kanan Atas berpindah ke Kanan Bawah, dan warna Putih berbalik menjadi Hitam.'
        },
        {
          id: 'tiu-11',
          category: 'TIU',
          materi: 'Kemampuan numerik: Perbandingan kuantitatif',
          level: 'HOTS',
          question: 'Sebuah tangki air terisi 3/5 bagian. Setelah diambil 24 liter air, tangki tersebut tersisa 1/3 bagian. Jika P adalah kapasitas penuh tangki (dalam liter) dan Q = 95 liter, maka...',
          options: ['P > Q', 'P < Q', 'P = Q', 'P + Q = 180', 'Tidak dapat ditentukan'],
          correctIndex: 1,
          explanation: '(3/5 - 1/3) P = 24 -> (4/15) P = 24 -> P = 24 × 15 / 4 = 90 liter. Karena Q = 95 liter, maka P < Q.'
        },
        {
          id: 'tkp-1',
          category: 'TKP',
          materi: 'Pelayanan publik',
          level: 'Reguler',
          question: 'Seorang warga lansia datang ke loket pelayanan dengan berkas permohonan yang kurang satu lampiran fotokopi KTP, sementara rumahnya cukup jauh dari kantor pelayanan. Sikap Anda sebagai petugas loket adalah...',
          options: [
            'Membantu memfotokopikan KTP warga tersebut di fasilitas kantor agar permohonannya segera diproses',
            'Meminta warga tersebut pulang mengambil fotokopi KTP sesuai prosedur',
            'Menolak berkasnya dan menyuruh datang kembali minggu depan',
            'Meminta warga mencari tempat fotokopi sendiri di luar gedung',
            'Menerima berkas tanpa KTP dan membiarkannya menumpuk di meja'
          ],
          scores: [5, 3, 1, 4, 2],
          explanation: 'Pelayanan publik yang responsif dan berempati memberikan kemudahan solusi nyata bagi kelompok rentan/lansia tanpa melanggar aturan.'
        },
        {
          id: 'tkp-2',
          category: 'TKP',
          materi: 'Jejaring kerja',
          level: 'Reguler',
          question: 'Tim Anda ditugaskan berkolaborasi dengan divisi lain yang memiliki ritme kerja berbeda untuk menyelesaikan laporan lintas unit dalam waktu singkat. Langkah pertama yang Anda lakukan adalah...',
          options: [
            'Menginisiasi rapat penyelarasan target, pembagian peran, dan jadwal komunikasi rutin antar-divisi',
            'Mengerjakan bagian divisi sendiri saja agar tidak terhambat divisi lain',
            'Menunggu divisi lain menghubungi terlebih dahulu',
            'Melaporkan kepada atasan bahwa kerja sama lintas divisi sulit dilakukan',
            'Menyerahkan seluruh penyusunan laporan kepada divisi mitra'
          ],
          scores: [5, 3, 2, 1, 2],
          explanation: 'Jejaring kerja yang efektif dibangun melalui komunikasi proaktif, penyelarasan ekspektasi, dan pembagian peran yang jelas.'
        },
        {
          id: 'tkp-3',
          category: 'TKP',
          materi: 'Sosial budaya',
          level: 'Reguler',
          question: 'Anda ditempatkan di unit kerja daerah yang memiliki adat istiadat dan bahasa daerah yang sangat berbeda dengan daerah asal Anda. Cara terbaik agar cepat beradaptasi adalah...',
          options: [
            'Mempelajari nilai budaya setempat, menghormati tradisi lokal, serta berkomunikasi dengan ramah dan terbuka',
            'Hanya bergaul dengan rekan kerja yang berasal dari daerah yang sama',
            'Meminta mutasi kembali ke daerah asal secepat mungkin',
            'Menganggap budaya daerah asal jauh lebih modern daripada budaya setempat',
            'Bekerja secara kaku tanpa berinteraksi sosial dengan masyarakat sekitar'
          ],
          scores: [5, 2, 1, 1, 3],
          explanation: 'Kompetensi sosial budaya menuntut kepekaan, penghormatan terhadap kearifan lokal, dan kemampuan membangun harmoni.'
        },
        {
          id: 'tkp-4',
          category: 'TKP',
          materi: 'Adaptasi terhadap perkembangan TIK',
          level: 'Reguler',
          question: 'Instansi Anda meluncurkan aplikasi persuratan elektronik baru untuk menggantikan proses manual. Beberapa rekan senior kesulitan mengoperasikannya. Tindakan Anda adalah...',
          options: [
            'Mempelajari aplikasi tersebut hingga mahir lalu membuat panduan ringkas dan mendampingi rekan senior menggunakannya',
            'Menggunakan aplikasi tersebut untuk diri sendiri tanpa peduli kesulitan rekan lain',
            'Tetap menggunakan surat kertas manual karena lebih terbiasa',
            'Mengeluhkan sistem baru tersebut di grup percakapan kantor',
            'Meminta bagian IT mengerjakan seluruh input surat milik divisi Anda'
          ],
          scores: [5, 3, 1, 1, 2],
          explanation: 'Adaptasi TIK mencakup kemauan belajar cepat serta berbagi pengetahuan guna mendorong transformasi digital organisasi.'
        },
        {
          id: 'tkp-5',
          category: 'TKP',
          materi: 'Profesionalisme',
          level: 'Reguler',
          question: 'Menjelang jam pulang kantor, atasan meminta Anda merevisi data laporan penting yang akan dipresentasikan besok pagi pukul 08.00. Sikap Anda adalah...',
          options: [
            'Menyelesaikan revisi laporan tersebut dengan teliti hingga tuntas sebelum pulang agar siap dipresentasikan tepat waktu',
            'Menolak dengan alasan jam kerja sudah berakhir',
            'Mengerjakannya secara terburu-buru tanpa memeriksa ulang keakuratan data',
            'Menunda pengerjaan hingga besok pagi pukul 07.45',
            'Melimpahkan pekerjaan tersebut kepada rekan magang'
          ],
          scores: [5, 1, 3, 2, 1],
          explanation: 'Profesionalisme tercermin dari komitmen tanggung jawab terhadap kualitas dan ketepatan waktu penyelesaian tugas penting.'
        },
        {
          id: 'tkp-6',
          category: 'TKP',
          materi: 'Antiradikalisme',
          level: 'Reguler',
          question: 'Di grup percakapan alumni, seorang anggota membagikan tautan artikel yang berisi ujaran kebencian terhadap kelompok tertentu dan mengajak menolak ideologi Pancasila. Respon Anda adalah...',
          options: [
            'Memberikan klarifikasi berbasis fakta, mengingatkan pentingnya menjaga persatuan dan nilai Pancasila, serta melaporkan konten berbahaya jika berlanjut',
            'Ikut menyebarkan tautan tersebut ke grup lain untuk melihat reaksi orang',
            'Mendukung ajakan tersebut karena merasa bebas berpendapat',
            'Diam saja dan menyimpan artikel tersebut untuk konsumsi pribadi',
            'Membalas dengan kata-kata kasar dan memprovokasi perdebatan panjang'
          ],
          scores: [5, 1, 1, 3, 2],
          explanation: 'Sikap antiradikalisme menuntut ketegasan menolak paham intoleran/anti-Pancasila secara edukatif, bijak, dan sesuai koridor hukum.'
        },
        {
          id: 'tkp-7',
          category: 'TKP',
          materi: 'Pelayanan publik',
          level: 'HOTS',
          question: 'Sistem antrean daring di unit pelayanan publik mengalami gangguan server selama 45 menit sehingga puluhan pemohon mulai marah dan mengeluh di ruang tunggu. Sebagai koordinator pelayanan lapangan, langkah paling strategis yang Anda ambil adalah...',
          options: [
            'Segera menyampaikan permohonan maaf secara terbuka, menjelaskan estimasi pemulihan server, membuka pencatatan antrean manual sementara bagi pemohon prioritas, dan berkoordinasi intensif dengan tim IT',
            'Menutup pintu ruang pelayanan hingga server kembali normal agar petugas tidak dimarahi warga',
            'Menyalahkan vendor penyedia jaringan internet di hadapan seluruh pemohon',
            'Meminta seluruh pemohon pulang dan mendaftar ulang di hari berikutnya',
            'Tetap duduk di balik meja loket tanpa memberikan penjelasan apa pun sampai sistem pulih'
          ],
          scores: [5, 1, 2, 2, 1],
          explanation: 'Penanganan krisis pelayanan publik membutuhkan komunikasi empatik, transparansi informasi, mitigasi operasional sementara, dan koordinasi teknis.'
        },
        {
          id: 'tkp-8',
          category: 'TKP',
          materi: 'Adaptasi terhadap perkembangan TIK',
          level: 'HOTS',
          question: 'Anda menerima email resmi yang mengatasnamakan admin pusat kepegawaian meminta Anda segera mengklik tautan eksternal untuk memperbarui kata sandi akun portal kepegawaian karena alasan pemeliharaan sistem. Langkah pengamanan siber yang paling tepat adalah...',
          options: [
            'Tidak mengklik tautan tersebut, memverifikasi keaslian informasi melalui saluran resmi tim keamanan informasi/IT instansi, dan melaporkan indikasi phishing tersebut',
            'Segera mengklik tautan dan memasukkan kata sandi lama agar akun tidak terblokir',
            'Meneruskan email tersebut ke seluruh rekan kerja agar mereka juga segera memperbarui kata sandi',
            'Membalas email pengirim dengan menanyakan nama lengkap petugas admin',
            'Mengabaikan email tersebut tanpa memberi tahu unit IT meskipun berpotensi menyerang rekan lain'
          ],
          scores: [5, 1, 1, 2, 3],
          explanation: 'Kesadaran keamanan siber (cybersecurity awareness) meliputi verifikasi out-of-band dan pelaporan insiden phishing demi melindungi sistem organisasi.'
        },
        {
          id: 'tkp-9',
          category: 'TKP',
          materi: 'Antiradikalisme',
          level: 'HOTS',
          question: 'Anda mengetahui seorang rekan kerja baru sering mengadakan diskusi tertutup di ruang arsip setelah jam kerja yang materinya mendiskreditkan kebijakan negara yang sah serta melabeli rekan kerja lain yang berbeda pandangan sebagai musuh. Pendekatan paling tepat yang Anda lakukan adalah...',
          options: [
            'Mengumpulkan informasi objektif secara hati-hati, mengajak dialog persuasif berlandaskan nilai kebangsaan, serta melaporkan indikasi penyebaran paham intoleran kepada atasan langsung dan unit pembinaan SDM',
            'Langsung menuduhnya sebagai teroris di depan seluruh pegawai saat apel pagi',
            'Ikut menghadiri diskusi tersebut agar dianggap solid oleh rekan kerja baru',
            'Membiarkannya sepenuhnya karena menganggap hal itu urusan pribadi di luar jam kerja',
            'Menyebarkan rumor tentang rekan tersebut ke media sosial'
          ],
          scores: [5, 2, 1, 2, 1],
          explanation: 'Deteksi dini radikalisme di lingkungan ASN dilakukan secara terukur, persuasif, berbasis bukti, dan melalui jalur pembinaan kelembagaan.'
        },
        {
          id: 'tkp-10',
          category: 'TKP',
          materi: 'Jejaring kerja',
          level: 'HOTS',
          question: 'Dalam sebuah proyek lintas kementerian, terjadi perbedaan penafsiran indikator kinerja utama antara tim Anda dan kementerian mitra yang berpotensi menunda penandatanganan nota kesepahaman. Sebagai perwakilan tim teknis, sikap Anda adalah...',
          options: [
            'Memfasilitasi pertemuan teknis berbasis data, memetakan titik temu tujuan bersama, dan menyusun rumusan indikator kompromi yang terukur untuk disepakati kedua belah pihak',
            'Memaksakan seluruh indikator versi instansi Anda tanpa ruang negosiasi',
            'Mengundurkan diri dari tim proyek karena merasa mitra terlalu kaku',
            'Menyetujui seluruh usulan mitra meskipun tidak dapat diukur kinerjanya',
            'Menunda komunikasi selama beberapa minggu hingga mitra mengalah'
          ],
          scores: [5, 2, 1, 2, 1],
          explanation: 'Kolaborasi strategis menuntut kemampuan negosiasi berbasis solusi (win-win) dan orientasi pada pencapaian target bersama.'
        },
        {
          id: 'tkp-11',
          category: 'TKP',
          materi: 'Profesionalisme',
          level: 'HOTS',
          question: 'Saat melakukan audit internal, Anda menemukan kekeliruan input anggaran pada dokumen yang telah ditandatangani oleh senior yang sangat dihormati di kantor Anda. Jika diperbaiki sekarang, proses pencairan akan mundur dua hari, namun laporan menjadi akurat. Tindakan Anda adalah...',
          options: [
            'Menyampaikan temuan kekeliruan tersebut secara santun dan berbasis data kepada senior serta atasan untuk segera dilakukan revisi resmi sebelum pencairan',
            'Membiarkan angka tersebut karena selisihnya dianggap tidak terlalu besar',
            'Mengubah angka pada dokumen tanpa sepengetahuan senior dan atasan',
            'Menunggu sampai auditor eksternal menemukan kesalahan tersebut tahun depan',
            'Meminta staf administrasi menanggung kesalahan input tersebut'
          ],
          scores: [5, 1, 2, 1, 1],
          explanation: 'Profesionalisme dan akuntabilitas mengutamakan kebenaran data dan kepatuhan prosedur secara etis dan komunikatif.'
        }
      ];

      // =====================================================================
      // 2. PENYIMPANAN AMAN SANDBOX (INDEXEDDB + LOCALSTORAGE + MEMORI)
      // =====================================================================
      const STORAGE_KEY_BANK = 'cat_cpns_questions_v4';
      const STORAGE_KEY_HISTORY = 'cat_cpns_history_v4';
      const STORAGE_KEY_SEEN_IDS = 'cat_cpns_seen_ids_v4';
      const IDB_NAME = 'cat_cpns_storage_db_v4';
      const IDB_STORE = 'keyval';

      let inMemoryQuestions = null;
      let inMemoryHistory = [];
      let inMemorySeenIds = [];

      function safeGetStorage(key) {
        try {
          return window.localStorage.getItem(key);
        } catch (err) {
          return null;
        }
      }

      function safeSetStorage(key, val) {
        try {
          window.localStorage.setItem(key, val);
          return true;
        } catch (err) {
          return false;
        }
      }

      function openIndexedDb() {
        return new Promise((resolve) => {
          if (!window.indexedDB) {
            resolve(null);
            return;
          }
          try {
            const req = window.indexedDB.open(IDB_NAME, 1);
            req.onupgradeneeded = (e) => {
              const db = e.target.result;
              if (!db.objectStoreNames.contains(IDB_STORE)) {
                db.createObjectStore(IDB_STORE);
              }
            };
            req.onsuccess = (e) => resolve(e.target.result);
            req.onerror = () => resolve(null);
          } catch (e) {
            resolve(null);
          }
        });
      }

      async function saveToIndexedDb(key, value) {
        const db = await openIndexedDb();
        if (!db) return;
        try {
          const tx = db.transaction(IDB_STORE, 'readwrite');
          tx.objectStore(IDB_STORE).put(value, key);
        } catch (e) {}
      }

      async function loadFromIndexedDb(key) {
        const db = await openIndexedDb();
        if (!db) return null;
        return new Promise((resolve) => {
          try {
            const tx = db.transaction(IDB_STORE, 'readonly');
            const req = tx.objectStore(IDB_STORE).get(key);
            req.onsuccess = () => resolve(req.result || null);
            req.onerror = () => resolve(null);
          } catch (e) {
            resolve(null);
          }
        });
      }

      function loadBankQuestions() {
        if (inMemoryQuestions && Array.isArray(inMemoryQuestions) && inMemoryQuestions.length > 0) {
          return inMemoryQuestions;
        }
        const raw = safeGetStorage(STORAGE_KEY_BANK);
        if (raw) {
          try {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed) && parsed.length > 0) {
              inMemoryQuestions = parsed;
              return parsed;
            }
          } catch (e) {}
        }
        const initial = JSON.parse(JSON.stringify(DEFAULT_QUESTIONS));
        inMemoryQuestions = initial;
        safeSetStorage(STORAGE_KEY_BANK, JSON.stringify(initial));
        return initial;
      }

      function saveBankQuestions(list) {
        inMemoryQuestions = list;
        const serialized = JSON.stringify(list);
        const savedLocal = safeSetStorage(STORAGE_KEY_BANK, serialized);
        if (!savedLocal) {
          try {
            window.localStorage.removeItem(STORAGE_KEY_BANK);
          } catch (e) {}
        }
        saveToIndexedDb(STORAGE_KEY_BANK, list);
      }

      function loadHistory() {
        if (inMemoryHistory.length > 0) return inMemoryHistory;
        const raw = safeGetStorage(STORAGE_KEY_HISTORY);
        if (raw) {
          try {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) {
              inMemoryHistory = parsed;
              return parsed;
            }
          } catch (e) {}
        }
        return inMemoryHistory;
      }

      function saveHistory(list) {
        inMemoryHistory = list;
        safeSetStorage(STORAGE_KEY_HISTORY, JSON.stringify(list));
      }

      function loadSeenIds() {
        if (inMemorySeenIds.length > 0) return inMemorySeenIds;
        const raw = safeGetStorage(STORAGE_KEY_SEEN_IDS);
        if (raw) {
          try {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) {
              inMemorySeenIds = parsed;
              return parsed;
            }
          } catch (e) {}
        }
        return inMemorySeenIds;
      }

      function saveSeenIds(ids) {
        inMemorySeenIds = ids;
        safeSetStorage(STORAGE_KEY_SEEN_IDS, JSON.stringify(ids));
      }

      let bankQuestions = loadBankQuestions();

      // =====================================================================
      // 3. UTILITAS UMUM (TOAST, MODAL, ESCAPE HTML, SHUFFLE)
      // =====================================================================
      function escapeHtml(str) {
        if (str === null || str === undefined) return '';
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function showToast(message, type = 'info') {
        const container = document.getElementById('toast-container');
        if (!container) return;

        const colors = {
          success: 'bg-slate-900 border-emerald-500/60 text-white',
          error: 'bg-slate-900 border-rose-500/70 text-white',
          info: 'bg-slate-900 border-blue-500/60 text-white'
        };
        const badgeColors = {
          success: 'bg-emerald-500/20 text-emerald-400',
          error: 'bg-rose-500/20 text-rose-400',
          info: 'bg-blue-500/20 text-blue-400'
        };
        const icons = {
          success: '✓',
          error: '!',
          info: 'i'
        };

        const el = document.createElement('div');
        el.className = `pointer-events-auto flex items-center gap-3 px-4 py-3.5 rounded-2xl border shadow-xl text-xs sm:text-sm font-semibold transition-all duration-300 ${colors[type] || colors.info}`;
        el.innerHTML = `
          <span class="w-6 h-6 rounded-full flex items-center justify-center font-extrabold text-xs shrink-0 ${badgeColors[type] || badgeColors.info}">${icons[type] || 'i'}</span>
          <span class="leading-snug">${escapeHtml(message)}</span>
        `;
        container.appendChild(el);

        setTimeout(() => {
          el.style.opacity = '0';
          el.style.transform = 'translateY(8px)';
          setTimeout(() => {
            if (el.parentNode) el.parentNode.removeChild(el);
          }, 300);
        }, 3800);
      }

      let pendingModalAction = null;

      function openConfirmModal(title, message, confirmLabel, onConfirm) {
        document.getElementById('modal-title').textContent = title;
        document.getElementById('modal-message').textContent = message;
        const btn = document.getElementById('modal-confirm-btn');
        btn.textContent = confirmLabel || 'Ya, Lanjutkan';
        pendingModalAction = onConfirm;
        const modal = document.getElementById('confirm-modal');
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }

      function closeConfirmModal() {
        const modal = document.getElementById('confirm-modal');
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        pendingModalAction = null;
      }

      document.getElementById('modal-confirm-btn').addEventListener('click', () => {
        const fn = pendingModalAction;
        closeConfirmModal();
        if (typeof fn === 'function') fn();
      });

      function fisherYatesShuffle(arr) {
        const copy = arr.slice();
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          const temp = copy[i];
          copy[i] = copy[j];
          copy[j] = temp;
        }
        return copy;
      }

      function pickSmartRandomizedQuestions(pool, desiredCount) {
        const seenSet = new Set(loadSeenIds());
        const unseen = fisherYatesShuffle(pool.filter(q => !seenSet.has(q.id)));
        const seen = fisherYatesShuffle(pool.filter(q => seenSet.has(q.id)));

        const targetLen = desiredCount === 'ALL' ? pool.length : Math.min(pool.length, parseInt(desiredCount, 10) || pool.length);
        let selected = [];

        if (unseen.length >= targetLen) {
          selected = unseen.slice(0, targetLen);
        } else {
          selected = unseen.concat(seen.slice(0, targetLen - unseen.length));
        }

        const updatedSeen = new Set(seenSet);
        selected.forEach(q => updatedSeen.add(q.id));
        if (updatedSeen.size >= bankQuestions.length) {
          saveSeenIds(selected.map(q => q.id));
        } else {
          saveSeenIds(Array.from(updatedSeen));
        }
        updateSeenCounterUI();

        return fisherYatesShuffle(selected);
      }

      function resetSeenQuestions() {
        saveSeenIds([]);
        updateSeenCounterUI();
        showToast('Riwayat soal terlihat telah di-reset. Semua soal siap diacak ulang!', 'success');
      }

      // =====================================================================
      // 4. NAVIGASI ANTAR HALAMAN
      // =====================================================================
      let examState = null;

      function navigateTo(viewName) {
        if (examState && examState.active && viewName !== 'exam') {
          openConfirmModal(
            'Tinggalkan Ujian Aktif?',
            'Ujian sedang berlangsung. Jika Anda keluar sekarang, progres ujian saat ini tidak akan disimpan.',
            'Ya, Keluar Ujian',
            () => {
              stopExamTimer();
              examState = null;
              executeNavigation(viewName);
            }
          );
          return;
        }
        executeNavigation(viewName);
      }

      function executeNavigation(viewName) {
        ['home', 'exam', 'result', 'bank'].forEach(v => {
          const el = document.getElementById(`view-${v}`);
          if (el) el.classList.add('hidden');
        });
        const target = document.getElementById(`view-${viewName}`);
        if (target) target.classList.remove('hidden');

        const navHome = document.getElementById('nav-btn-home');
        const navBank = document.getElementById('nav-btn-bank');
        if (navHome && navBank) {
          if (viewName === 'bank') {
            navBank.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-blue-600 text-white flex items-center gap-2 shadow-xs';
            navHome.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition text-slate-300 hover:text-white hover:bg-slate-800/80';
          } else {
            navHome.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-blue-600 text-white shadow-xs';
            navBank.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition text-slate-300 hover:text-white hover:bg-slate-800/80 flex items-center gap-2';
          }
        }

        if (viewName === 'home') {
          updateDashboardCounts();
          updateAllCardEstimates();
          renderHistory();
        } else if (viewName === 'bank') {
          renderBankList();
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      function openBankTab(tabName) {
        executeNavigation('bank');
        switchBankTab(tabName);
      }

      // =====================================================================
      // 5. UPDATE STATISTIK BERANDA & ESTIMASI DURASI KARTU
      // =====================================================================
      function updateSeenCounterUI() {
        const seen = loadSeenIds().filter(id => bankQuestions.some(q => q.id === id));
        const badge = document.getElementById('seen-counter-badge');
        if (badge) {
          badge.textContent = `${seen.length}/${bankQuestions.length}`;
        }
      }

      function updateDashboardCounts() {
        bankQuestions = loadBankQuestions();
        const total = bankQuestions.length;
        const hotsTotal = bankQuestions.filter(q => q.level === 'HOTS').length;

        const headerBadge = document.getElementById('header-bank-count');
        if (headerBadge) headerBadge.textContent = total;
        const bankTabBadge = document.getElementById('bank-tab-count');
        if (bankTabBadge) bankTabBadge.textContent = total;

        const skdTotal = document.getElementById('skd-total-badge');
        const skdHots = document.getElementById('skd-hots-badge');
        if (skdTotal) skdTotal.textContent = `${total} Soal`;
        if (skdHots) skdHots.textContent = `${hotsTotal} HOTS`;

        ['TWK', 'TIU', 'TKP'].forEach(cat => {
          const catList = bankQuestions.filter(q => q.category === cat);
          const catHots = catList.filter(q => q.level === 'HOTS').length;
          const stockEl = document.getElementById(`${cat.toLowerCase()}-stock-badge`);
          if (stockEl) {
            stockEl.textContent = `${catList.length} Soal (${catHots} HOTS)`;
          }
        });

        updateSeenCounterUI();
      }

      function filterSubtestPool(category, topic, level) {
        return bankQuestions.filter(q => {
          if (q.category !== category) return false;
          if (topic && topic !== 'ALL' && (q.materi || '') !== topic) return false;
          if (level && level !== 'ALL' && (q.level || 'Reguler') !== level) return false;
          return true;
        });
      }

      function computeDurationMinutes(questionCount) {
        const mode = document.getElementById('duration-mode').value;
        if (mode === 'auto') {
          return Math.max(5, Math.round((questionCount * 55) / 60));
        }
        return parseInt(mode, 10) || 10;
      }

      function updateCardEstimate(category) {
        const lower = category.toLowerCase();
        const topic = document.getElementById(`${lower}-topic`).value;
        const countVal = document.getElementById(`${lower}-count`).value;
        const level = document.getElementById(`${lower}-level`).value;

        const pool = filterSubtestPool(category, topic, level);
        const actualCount = countVal === 'ALL' ? pool.length : Math.min(pool.length, parseInt(countVal, 10) || 0);
        const mins = computeDurationMinutes(actualCount);

        const estEl = document.getElementById(`${lower}-estimate`);
        if (estEl) {
          estEl.textContent = `${actualCount} soal • ~${mins} mnt`;
        }
      }

      function updateAllCardEstimates() {
        ['TWK', 'TIU', 'TKP'].forEach(updateCardEstimate);
        const skdMins = computeDurationMinutes(bankQuestions.length);
        const skdDurEl = document.getElementById('skd-duration-badge');
        if (skdDurEl) {
          skdDurEl.textContent = `~${skdMins} Menit`;
        }
      }

      // =====================================================================
      // 6. MEMULAI UJIAN (TRYOUT SKD & LATIHAN SUBTES)
      // =====================================================================
      let lastLaunchConfig = null;

      function startTryoutSKD() {
        bankQuestions = loadBankQuestions();
        const twk = fisherYatesShuffle(bankQuestions.filter(q => q.category === 'TWK'));
        const tiu = fisherYatesShuffle(bankQuestions.filter(q => q.category === 'TIU'));
        const tkp = fisherYatesShuffle(bankQuestions.filter(q => q.category === 'TKP'));
        const combined = [...twk, ...tiu, ...tkp];

        if (combined.length === 0) {
          showToast('Bank soal masih kosong. Tambahkan soal terlebih dahulu.', 'error');
          return;
        }

        lastLaunchConfig = { type: 'SKD' };
        const durationMins = computeDurationMinutes(combined.length);
        launchExamSession('SKD', 'Tryout SKD Lengkap (TWK + TIU + TKP)', combined, durationMins);
      }

      function startSubtest(category) {
        bankQuestions = loadBankQuestions();
        const lower = category.toLowerCase();
        const topic = document.getElementById(`${lower}-topic`).value;
        const countVal = document.getElementById(`${lower}-count`).value;
        const level = document.getElementById(`${lower}-level`).value;

        const pool = filterSubtestPool(category, topic, level);
        if (pool.length === 0) {
          showToast(`Tidak ada soal ${category} untuk filter materi/level yang dipilih.`, 'error');
          return;
        }

        const picked = pickSmartRandomizedQuestions(pool, countVal);
        const durationMins = computeDurationMinutes(picked.length);
        const topicLabel = topic === 'ALL' ? 'Semua Materi' : topic;

        lastLaunchConfig = { type: 'SUBTEST', category, topic, countVal, level };
        launchExamSession(category, `Latihan ${category} (${topicLabel})`, picked, durationMins);
      }

      function retrySameModeRandomized() {
        if (!lastLaunchConfig) {
          navigateTo('home');
          return;
        }
        if (lastLaunchConfig.type === 'SKD') {
          startTryoutSKD();
        } else {
          startSubtest(lastLaunchConfig.category);
        }
      }

      function launchExamSession(modeCode, title, questionsList, durationMinutes) {
        const participant = (document.getElementById('participant-name').value || '').trim() || 'Peserta CPNS 2026';

        examState = {
          active: true,
          modeCode,
          title,
          participant,
          questions: questionsList,
          currentIndex: 0,
          answers: new Array(questionsList.length).fill(null),
          doubtful: new Array(questionsList.length).fill(false),
          remainingSeconds: durationMinutes * 60,
          totalSeconds: durationMinutes * 60,
          timerId: null
        };

        document.getElementById('exam-subtest-badge').textContent = modeCode;
        document.getElementById('exam-mode-title').textContent = title;
        document.getElementById('exam-participant-label').textContent = `Peserta: ${participant}`;

        executeNavigation('exam');
        renderQuestionGrid();
        renderCurrentQuestion();
        startExamTimer();
      }

      function startExamTimer() {
        stopExamTimer();
        updateTimerDisplay();
        examState.timerId = setInterval(() => {
          if (!examState || !examState.active) {
            stopExamTimer();
            return;
          }
          examState.remainingSeconds -= 1;
          updateTimerDisplay();

          if (examState.remainingSeconds <= 0) {
            stopExamTimer();
            showToast('Waktu ujian telah habis! Jawaban otomatis dikumpulkan.', 'info');
            finishExam();
          }
        }, 1000);
      }

      function stopExamTimer() {
        if (examState && examState.timerId) {
          clearInterval(examState.timerId);
          examState.timerId = null;
        }
      }

      function updateTimerDisplay() {
        if (!examState) return;
        const sec = Math.max(0, examState.remainingSeconds);
        const mins = Math.floor(sec / 60);
        const rem = sec % 60;
        const formatted = `${String(mins).padStart(2, '0')}:${String(rem).padStart(2, '0')}`;

        const textEl = document.getElementById('exam-timer-text');
        const boxEl = document.getElementById('exam-timer-box');
        textEl.textContent = formatted;

        if (sec <= 60) {
          textEl.className = 'text-base sm:text-lg font-extrabold font-mono text-rose-400 animate-pulse';
          boxEl.className = 'px-4 py-2 rounded-xl bg-rose-950/70 border border-rose-500 text-center';
        } else {
          textEl.className = 'text-base sm:text-lg font-extrabold font-mono text-emerald-400';
          boxEl.className = 'px-4 py-2 rounded-xl bg-[#162032] border border-slate-700 text-center';
        }
      }

      // =====================================================================
      // 7. RENDER SOAL & NAVIGASI CAT
      // =====================================================================
      function renderCurrentQuestion() {
        if (!examState) return;
        const idx = examState.currentIndex;
        const q = examState.questions[idx];
        const total = examState.questions.length;

        document.getElementById('q-number-badge').textContent = `Soal No. ${idx + 1} dari ${total}`;
        document.getElementById('q-category-pill').textContent = q.category;
        document.getElementById('q-materi-pill').textContent = q.materi || 'Umum';

        const hotsPill = document.getElementById('q-hots-pill');
        if (q.level === 'HOTS') {
          hotsPill.classList.remove('hidden');
        } else {
          hotsPill.classList.add('hidden');
        }

        document.getElementById('q-scoring-info').textContent =
          q.category === 'TKP' ? 'Skala Poin: 1 s.d. 5 Poin' : 'Benar +5 | Salah 0';

        document.getElementById('q-text').textContent = q.question;

        const imgWrap = document.getElementById('q-image-wrap');
        const imgEl = document.getElementById('q-image');
        if (imgWrap && imgEl) {
          if (q.imageUrl) {
            imgEl.src = q.imageUrl;
            imgWrap.classList.remove('hidden');
          } else {
            imgEl.src = '';
            imgWrap.classList.add('hidden');
          }
        }

        const optionsContainer = document.getElementById('q-options-container');
        const letters = ['A', 'B', 'C', 'D', 'E'];
        const chosenIdx = examState.answers[idx];

        optionsContainer.innerHTML = q.options.map((opt, optIdx) => {
          const isSelected = chosenIdx === optIdx;
          const wrapClass = isSelected
            ? 'border-blue-600 bg-blue-50/80 ring-1 ring-blue-600'
            : 'border-slate-200 bg-white hover:border-blue-300 hover:bg-slate-50';
          const badgeClass = isSelected
            ? 'bg-blue-600 text-white border-blue-600'
            : 'bg-slate-100 text-slate-700 border-slate-300';

          return `
            <button type="button" onclick="window.selectOption(${optIdx})"
              class="w-full text-left p-3.5 rounded-xl border transition flex items-start gap-3.5 ${wrapClass}">
              <span class="w-7 h-7 rounded-lg border flex items-center justify-center text-xs font-extrabold shrink-0 ${badgeClass}">
                ${letters[optIdx]}
              </span>
              <span class="text-sm text-slate-800 leading-relaxed pt-0.5">${escapeHtml(opt)}</span>
            </button>
          `;
        }).join('');

        updateProgressCounter();
      }

      function renderQuestionGrid() {
        if (!examState) return;
        const grid = document.getElementById('question-nav-grid');
        grid.innerHTML = examState.questions.map((_, i) => {
          const isCurrent = i === examState.currentIndex;
          const isDoubt = examState.doubtful[i];
          const isAnswered = examState.answers[i] !== null;

          let colorClass = 'bg-white text-slate-700 border-slate-300 hover:bg-slate-50';
          if (isDoubt) {
            colorClass = 'bg-amber-400 text-slate-950 border-amber-500';
          } else if (isAnswered) {
            colorClass = 'bg-emerald-600 text-white border-emerald-700';
          }

          const ringClass = isCurrent ? 'ring-2 ring-blue-600 ring-offset-1' : '';

          return `
            <button type="button" onclick="window.jumpToQuestion(${i})"
              class="h-10 rounded-xl border text-xs font-extrabold transition ${colorClass} ${ringClass}">
              ${i + 1}
            </button>
          `;
        }).join('');
      }

      function updateProgressCounter() {
        if (!examState) return;
        const answeredCount = examState.answers.filter(a => a !== null).length;
        document.getElementById('exam-progress-text').textContent =
          `${answeredCount}/${examState.questions.length} Dijawab`;
      }

      function selectOption(optIdx) {
        if (!examState) return;
        examState.answers[examState.currentIndex] = optIdx;
        renderCurrentQuestion();
        renderQuestionGrid();
      }

      function toggleDoubtful() {
        if (!examState) return;
        const idx = examState.currentIndex;
        examState.doubtful[idx] = !examState.doubtful[idx];
        renderQuestionGrid();
      }

      function jumpToQuestion(idx) {
        if (!examState) return;
        if (idx >= 0 && idx < examState.questions.length) {
          examState.currentIndex = idx;
          renderCurrentQuestion();
          renderQuestionGrid();
        }
      }

      function prevQuestion() {
        if (!examState) return;
        if (examState.currentIndex > 0) {
          examState.currentIndex -= 1;
          renderCurrentQuestion();
          renderQuestionGrid();
        }
      }

      function saveAndNext() {
        if (!examState) return;
        if (examState.currentIndex < examState.questions.length - 1) {
          examState.currentIndex += 1;
          renderCurrentQuestion();
          renderQuestionGrid();
        } else {
          promptFinishExam();
        }
      }

      function promptFinishExam() {
        if (!examState) return;
        const unanswered = examState.answers.filter(a => a === null).length;
        const msg = unanswered > 0
          ? `Masih ada ${unanswered} soal yang belum dijawab. Apakah Anda yakin ingin mengakhiri ujian sekarang?`
          : 'Seluruh soal telah dijawab. Apakah Anda yakin ingin mengakhiri ujian dan melihat hasil?';

        openConfirmModal('Selesaikan Ujian?', msg, 'Ya, Kumpulkan Jawaban', () => {
          finishExam();
        });
      }

      // =====================================================================
      // 8. PENILAIAN STANDAR BKN, PEMBAHASAN & ANALISIS RIWAYAT
      // =====================================================================
      let lastCompletedSession = null;

      function finishExam() {
        if (!examState) return;
        stopExamTimer();
        examState.active = false;

        const breakdown = {
          TWK: { score: 0, maxScore: 0, correct: 0, count: 0, pg: 65 },
          TIU: { score: 0, maxScore: 0, correct: 0, count: 0, pg: 80 },
          TKP: { score: 0, maxScore: 0, correct: 0, count: 0, pg: 166 }
        };

        const topicStats = {};

        examState.questions.forEach((q, idx) => {
          const chosen = examState.answers[idx];
          const cat = q.category;
          const topicKey = `${cat} • ${q.materi || 'Umum'}`;

          if (!topicStats[topicKey]) {
            topicStats[topicKey] = { category: cat, materi: q.materi || 'Umum', earned: 0, max: 0, count: 0 };
          }

          breakdown[cat].count += 1;
          topicStats[topicKey].count += 1;

          if (cat === 'TKP') {
            const weights = Array.isArray(q.scores) ? q.scores : [5, 4, 3, 2, 1];
            const earned = chosen !== null ? (weights[chosen] || 0) : 0;
            breakdown.TKP.score += earned;
            breakdown.TKP.maxScore += 5;
            if (earned === 5) breakdown.TKP.correct += 1;

            topicStats[topicKey].earned += earned;
            topicStats[topicKey].max += 5;
          } else {
            const isRight = chosen !== null && chosen === q.correctIndex;
            const earned = isRight ? 5 : 0;
            breakdown[cat].score += earned;
            breakdown[cat].maxScore += 5;
            if (isRight) breakdown[cat].correct += 1;

            topicStats[topicKey].earned += earned;
            topicStats[topicKey].max += 5;
          }
        });

        const totalScore = breakdown.TWK.score + breakdown.TIU.score + breakdown.TKP.score;
        const totalMax = breakdown.TWK.maxScore + breakdown.TIU.maxScore + breakdown.TKP.maxScore;

        let passed = true;
        ['TWK', 'TIU', 'TKP'].forEach(cat => {
          if (breakdown[cat].count > 0) {
            const ratio = breakdown[cat].score / breakdown[cat].maxScore;
            const targetRatio = cat === 'TWK' ? (65 / 150) : cat === 'TIU' ? (80 / 175) : (166 / 225);
            if (ratio < targetRatio) passed = false;
          }
        });

        const sessionRecord = {
          id: `hist-${Date.now()}`,
          date: new Date().toLocaleString('id-ID', { dateStyle: 'medium', timeStyle: 'short' }),
          participant: examState.participant,
          modeCode: examState.modeCode,
          title: examState.title,
          totalQuestions: examState.questions.length,
          totalScore,
          totalMax,
          passed,
          breakdown,
          topicStats
        };

        const historyList = loadHistory();
        historyList.unshift(sessionRecord);
        if (historyList.length > 30) historyList.pop();
        saveHistory(historyList);

        lastCompletedSession = {
          session: sessionRecord,
          questions: examState.questions,
          answers: examState.answers
        };

        examState = null;
        renderResultView();
        executeNavigation('result');
      }

      function renderResultView() {
        if (!lastCompletedSession) return;
        const { session } = lastCompletedSession;

        const statusBadge = document.getElementById('result-status-badge');
        if (session.passed) {
          statusBadge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-xs font-extrabold';
          statusBadge.textContent = 'MEMENUHI AMBANG BATAS (LULUS)';
        } else {
          statusBadge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-500/20 border border-rose-400/40 text-rose-300 text-xs font-extrabold';
          statusBadge.textContent = 'BELUM MEMENUHI AMBANG BATAS';
        }

        document.getElementById('result-title').textContent = `Hasil: ${session.title}`;
        document.getElementById('result-subtitle').textContent = `Peserta: ${session.participant} • ${session.date}`;

        const cardsEl = document.getElementById('result-score-cards');
        const subtests = ['TWK', 'TIU', 'TKP'];

        let cardsHtml = `
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs">
            <span class="text-xs font-bold text-slate-500">Total Skor Akhir</span>
            <div class="text-2xl font-extrabold text-blue-600 mt-1">${session.totalScore} <span class="text-xs font-semibold text-slate-400">/ ${session.totalMax}</span></div>
            <p class="text-[11px] text-slate-500 mt-1">Akurasi Poin: ${session.totalMax > 0 ? Math.round((session.totalScore / session.totalMax) * 100) : 0}%</p>
          </div>
        `;

        subtests.forEach(cat => {
          const b = session.breakdown[cat];
          cardsHtml += `
            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs">
              <div class="flex items-center justify-between">
                <span class="text-xs font-extrabold text-slate-700">Subtes ${cat}</span>
                <span class="text-[11px] font-semibold text-slate-400">${b.count} Soal</span>
              </div>
              <div class="text-2xl font-extrabold text-slate-900 mt-1">${b.score} <span class="text-xs font-semibold text-slate-400">/ ${b.maxScore}</span></div>
              <p class="text-[11px] text-slate-500 mt-1">${cat === 'TKP' ? `Poin Maksimal (5): ${b.correct} soal` : `Jawaban Benar: ${b.correct} dari ${b.count}`}</p>
            </div>
          `;
        });

        cardsEl.innerHTML = cardsHtml;
        filterReview('ALL');
      }

      function filterReview(mode) {
        if (!lastCompletedSession) return;
        ['ALL', 'WRONG', 'HOTS'].forEach(m => {
          const btn = document.getElementById(`rev-filter-${m}`);
          if (btn) {
            btn.className = m === mode
              ? 'px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-600 text-white'
              : 'px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200';
          }
        });

        const { questions, answers } = lastCompletedSession;
        const letters = ['A', 'B', 'C', 'D', 'E'];
        const listEl = document.getElementById('review-list');

        const filtered = questions
          .map((q, idx) => ({ q, idx, chosen: answers[idx] }))
          .filter(item => {
            if (mode === 'HOTS') return item.q.level === 'HOTS';
            if (mode === 'WRONG') {
              if (item.q.category === 'TKP') {
                const weights = item.q.scores || [5, 4, 3, 2, 1];
                const pts = item.chosen !== null ? (weights[item.chosen] || 0) : 0;
                return pts < 5;
              }
              return item.chosen !== item.q.correctIndex;
            }
            return true;
          });

        if (filtered.length === 0) {
          listEl.innerHTML = '<div class="py-6 text-center text-xs text-slate-500">Tidak ada soal pada kategori filter ini.</div>';
          return;
        }

        listEl.innerHTML = filtered.map(({ q, idx, chosen }) => {
          const isTkp = q.category === 'TKP';
          const weights = isTkp ? (q.scores || [5, 4, 3, 2, 1]) : null;
          const isCorrect = isTkp
            ? (chosen !== null && (weights[chosen] || 0) === 5)
            : (chosen !== null && chosen === q.correctIndex);

          const statusTag = isTkp
            ? `<span class="px-2.5 py-0.5 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-bold">Poin Anda: ${chosen !== null ? (weights[chosen] || 0) : 0}/5</span>`
            : (isCorrect
              ? '<span class="px-2.5 py-0.5 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-bold">Benar (+5)</span>'
              : '<span class="px-2.5 py-0.5 rounded-lg bg-rose-50 text-rose-700 text-xs font-bold">Salah / Kosong (0)</span>');

          const optionsHtml = q.options.map((opt, optIdx) => {
            const isUserChoice = chosen === optIdx;
            const isKeyChoice = !isTkp && q.correctIndex === optIdx;
            let rowStyle = 'border-slate-200 bg-white text-slate-700';
            if (isKeyChoice || (isTkp && weights[optIdx] === 5)) {
              rowStyle = 'border-emerald-400 bg-emerald-50/70 text-emerald-950 font-semibold';
            } else if (isUserChoice) {
              rowStyle = 'border-rose-300 bg-rose-50/70 text-rose-900';
            }

            const extraLabel = isTkp
              ? `<span class="ml-auto text-[11px] font-bold text-slate-500">[Bobot: ${weights[optIdx]}]</span>`
              : (isKeyChoice ? '<span class="ml-auto text-[11px] font-bold text-emerald-700">Kunci Jawaban</span>' : '');

            return `
              <div class="px-3 py-2 rounded-xl border text-xs flex items-center gap-2 ${rowStyle}">
                <span class="font-extrabold">${letters[optIdx]}.</span>
                <span>${escapeHtml(opt)}</span>
                ${isUserChoice ? '<span class="px-1.5 py-0.5 rounded bg-slate-800 text-white text-[10px] font-bold">Pilihan Anda</span>' : ''}
                ${extraLabel}
              </div>
            `;
          }).join('');

          return `
            <div class="p-4 sm:p-5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="text-xs font-extrabold text-slate-900">No. ${idx + 1}</span>
                  <span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 text-[11px] font-bold">${q.category}</span>
                  <span class="px-2 py-0.5 rounded bg-slate-200 text-slate-700 text-[11px] font-semibold">${escapeHtml(q.materi || 'Umum')}</span>
                  ${q.level === 'HOTS' ? '<span class="px-2 py-0.5 rounded bg-purple-100 text-purple-700 text-[11px] font-extrabold">&#9733; HOTS</span>' : ''}
                </div>
                ${statusTag}
              </div>
              <p class="text-sm text-slate-800 whitespace-pre-line leading-relaxed">${escapeHtml(q.question)}</p>
              ${q.imageUrl ? `<img src="${q.imageUrl}" alt="Gambar Soal" class="w-full max-w-xl rounded-xl border border-slate-200 bg-white" />` : ''}
              <div class="space-y-1.5">${optionsHtml}</div>
              <div class="p-3 rounded-xl bg-blue-50/70 border border-blue-200 text-xs text-slate-700 leading-relaxed">
                <strong class="text-blue-900">Pembahasan:</strong> ${escapeHtml(q.explanation || '-')}
              </div>
            </div>
          `;
        }).join('');
      }

      function renderHistory() {
        const history = loadHistory();
        const container = document.getElementById('history-container');
        const clearBtn = document.getElementById('btn-clear-history');

        if (!history || history.length === 0) {
          if (clearBtn) clearBtn.classList.add('hidden');
          container.innerHTML = `
            <div class="border border-dashed border-slate-300 rounded-2xl py-8 px-4 text-center text-xs sm:text-sm text-slate-500">
              Belum ada riwayat latihan. Pilih salah satu mode ujian di atas untuk mulai berlatih!
            </div>
          `;
          return;
        }

        if (clearBtn) clearBtn.classList.remove('hidden');

        let totalSessions = history.length;
        let totalQuestionsSolved = 0;
        let sumAccuracy = 0;
        let passCount = 0;
        let tkpEarnedSum = 0;
        let tkpQuestionSum = 0;

        const subAgg = {
          TWK: { earned: 0, max: 0 },
          TIU: { earned: 0, max: 0 },
          TKP: { earned: 0, max: 0 }
        };
        const topicAgg = {};

        history.forEach(item => {
          totalQuestionsSolved += item.totalQuestions || 0;
          const acc = item.totalMax > 0 ? (item.totalScore / item.totalMax) * 100 : 0;
          sumAccuracy += acc;
          if (item.passed) passCount += 1;

          ['TWK', 'TIU', 'TKP'].forEach(cat => {
            if (item.breakdown && item.breakdown[cat]) {
              subAgg[cat].earned += item.breakdown[cat].score || 0;
              subAgg[cat].max += item.breakdown[cat].maxScore || 0;
            }
          });

          if (item.breakdown && item.breakdown.TKP && item.breakdown.TKP.count > 0) {
            tkpEarnedSum += item.breakdown.TKP.score || 0;
            tkpQuestionSum += item.breakdown.TKP.count || 0;
          }

          if (item.topicStats) {
            Object.entries(item.topicStats).forEach(([key, st]) => {
              if (!topicAgg[key]) {
                topicAgg[key] = { category: st.category, materi: st.materi, earned: 0, max: 0 };
              }
              topicAgg[key].earned += st.earned || 0;
              topicAgg[key].max += st.max || 0;
            });
          }
        });

        const avgAccuracy = Math.round(sumAccuracy / totalSessions);
        const passRate = Math.round((passCount / totalSessions) * 100);
        const avgTkpPerQ = tkpQuestionSum > 0 ? (tkpEarnedSum / tkpQuestionSum).toFixed(2) : '-';

        const topicEntries = Object.values(topicAgg)
          .filter(t => t.max > 0)
          .map(t => ({ ...t, pct: Math.round((t.earned / t.max) * 100) }))
          .sort((a, b) => b.pct - a.pct);

        const strongest = topicEntries[0] || null;
        const weakest = topicEntries.length > 0 ? topicEntries[topicEntries.length - 1] : null;

        const subBarsHtml = ['TWK', 'TIU', 'TKP'].map(cat => {
          const pct = subAgg[cat].max > 0 ? Math.round((subAgg[cat].earned / subAgg[cat].max) * 100) : 0;
          const barColor = cat === 'TWK' ? 'bg-rose-500' : cat === 'TIU' ? 'bg-amber-500' : 'bg-emerald-500';
          return `
            <div class="space-y-1">
              <div class="flex justify-between text-xs font-bold">
                <span class="text-slate-700">${cat}</span>
                <span class="text-slate-600">${pct}% (${subAgg[cat].earned}/${subAgg[cat].max} poin)</span>
              </div>
              <div class="w-full h-2 rounded-full bg-slate-100 overflow-hidden">
                <div class="h-full ${barColor} rounded-full" style="width: ${pct}%"></div>
              </div>
            </div>
          `;
        }).join('');

        const recentRowsHtml = history.slice(0, 6).map(h => `
          <div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/70 flex flex-wrap items-center justify-between gap-3">
            <div>
              <div class="flex items-center gap-2">
                <span class="px-2 py-0.5 rounded bg-slate-800 text-white text-[10px] font-extrabold">${h.modeCode}</span>
                <span class="text-xs sm:text-sm font-bold text-slate-900">${escapeHtml(h.title)}</span>
              </div>
              <p class="text-[11px] text-slate-500 mt-0.5">${escapeHtml(h.participant)} &bull; ${escapeHtml(h.date)} &bull; ${h.totalQuestions} Soal</p>
            </div>
            <div class="flex items-center gap-3">
              <span class="text-sm font-extrabold text-blue-700">${h.totalScore}/${h.totalMax}</span>
              <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold ${h.passed ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">
                ${h.passed ? 'Lulus PG' : 'Evaluasi'}
              </span>
            </div>
          </div>
        `).join('');

        container.innerHTML = `
          <div class="space-y-5">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3.5">
              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                <span class="text-[11px] font-bold text-slate-500">Total Sesi &amp; Soal</span>
                <p class="text-lg font-extrabold text-slate-900 mt-1">${totalSessions} Sesi <span class="text-xs font-semibold text-slate-500">(${totalQuestionsSolved} soal)</span></p>
              </div>
              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                <span class="text-[11px] font-bold text-slate-500">Rata-Rata Akurasi</span>
                <p class="text-lg font-extrabold text-blue-600 mt-1">${avgAccuracy}%</p>
              </div>
              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                <span class="text-[11px] font-bold text-slate-500">Tingkat Kelulusan PG</span>
                <p class="text-lg font-extrabold text-emerald-600 mt-1">${passRate}% <span class="text-xs font-semibold text-slate-500">(${passCount}/${totalSessions})</span></p>
              </div>
              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                <span class="text-[11px] font-bold text-slate-500">Rata-Rata Poin TKP/Soal</span>
                <p class="text-lg font-extrabold text-purple-600 mt-1">${avgTkpPerQ} <span class="text-xs font-semibold text-slate-500">/ 5.00</span></p>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
              <div class="lg:col-span-7 p-4 rounded-2xl border border-slate-200 space-y-3">
                <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-600">Capaian Akumulatif Per Subtes</h4>
                ${subBarsHtml}
              </div>
              <div class="lg:col-span-5 p-4 rounded-2xl border border-slate-200 bg-slate-50/60 flex flex-col justify-between gap-3">
                <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200">
                  <span class="block text-[10px] font-extrabold uppercase text-emerald-700">Materi Terkuat</span>
                  <p class="text-xs font-bold text-slate-900 mt-0.5">${strongest ? `${escapeHtml(strongest.category)} - ${escapeHtml(strongest.materi)} (${strongest.pct}%)` : '-'}</p>
                </div>
                <div class="p-3 rounded-xl bg-amber-50 border border-amber-200">
                  <span class="block text-[10px] font-extrabold uppercase text-amber-700">Prioritas Evaluasi</span>
                  <p class="text-xs font-bold text-slate-900 mt-0.5">${weakest ? `${escapeHtml(weakest.category)} - ${escapeHtml(weakest.materi)} (${weakest.pct}%)` : '-'}</p>
                </div>
              </div>
            </div>

            <div class="space-y-2">
              <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-600">Log Sesi Latihan Terakhir</h4>
              ${recentRowsHtml}
            </div>
          </div>
        `;
      }

      function clearHistory() {
        openConfirmModal(
          'Hapus Riwayat Latihan?',
          'Seluruh data statistik dan riwayat skor latihan akan dihapus permanen.',
          'Ya, Hapus Semua',
          () => {
            saveHistory([]);
            renderHistory();
            showToast('Riwayat latihan berhasil dihapus.', 'success');
          }
        );
      }

      // =====================================================================
      // 9. MANAJEMEN BANK SOAL (DAFTAR & INPUT MANUAL)
      // =====================================================================
      function switchBankTab(tabName) {
        ['list', 'manual', 'pdf'].forEach(t => {
          const panel = document.getElementById(`panel-bank-${t}`);
          const btn = document.getElementById(`tab-bank-${t}`);
          if (panel) panel.classList.add('hidden');
          if (btn) {
            btn.className = t === tabName
              ? 'px-3.5 py-2 rounded-xl text-xs font-bold bg-blue-600 text-white'
              : 'px-3.5 py-2 rounded-xl text-xs font-bold bg-[#162032] text-slate-300 hover:text-white';
          }
        });
        const activePanel = document.getElementById(`panel-bank-${tabName}`);
        if (activePanel) activePanel.classList.remove('hidden');

        if (tabName === 'list') renderBankList();
        if (tabName === 'manual') onManualCategoryChange();
      }

      function renderBankList() {
        bankQuestions = loadBankQuestions();
        const catFilter = document.getElementById('bank-filter-cat').value;
        const levelFilter = document.getElementById('bank-filter-level').value;
        const listEl = document.getElementById('bank-questions-list');

        const filtered = bankQuestions.filter(q => {
          if (catFilter !== 'ALL' && q.category !== catFilter) return false;
          if (levelFilter !== 'ALL' && (q.level || 'Reguler') !== levelFilter) return false;
          return true;
        });

        if (filtered.length === 0) {
          listEl.innerHTML = '<div class="py-8 text-center text-xs text-slate-500">Tidak ada soal yang sesuai filter.</div>';
          return;
        }

        listEl.innerHTML = filtered.map((q, idx) => `
          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60 flex items-start justify-between gap-4">
            <div class="space-y-1.5 flex-1">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-xs font-extrabold text-slate-700">#${idx + 1}</span>
                <span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 text-[11px] font-bold">${q.category}</span>
                <span class="px-2 py-0.5 rounded bg-slate-200 text-slate-700 text-[11px] font-semibold">${escapeHtml(q.materi || 'Umum')}</span>
                ${q.level === 'HOTS' ? '<span class="px-2 py-0.5 rounded bg-purple-100 text-purple-700 text-[11px] font-extrabold">&#9733; HOTS</span>' : ''}
              </div>
              <p class="text-xs sm:text-sm text-slate-800 line-clamp-2">${escapeHtml(q.question)}</p>
              ${q.imageUrl ? '<span class="inline-block text-[11px] font-semibold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">Dilengkapi Gambar Figural</span>' : ''}
            </div>
            <button type="button" onclick="window.deleteBankQuestion('${q.id}')"
              class="px-3 py-1.5 rounded-lg border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-bold shrink-0">
              Hapus
            </button>
          </div>
        `).join('');
      }

      function deleteBankQuestion(id) {
        bankQuestions = bankQuestions.filter(q => q.id !== id);
        saveBankQuestions(bankQuestions);
        updateDashboardCounts();
        updateAllCardEstimates();
        renderBankList();
        showToast('Soal berhasil dihapus dari bank soal.', 'success');
      }

      function resetDefaultBank() {
        openConfirmModal(
          'Reset Bank Soal ke Bawaan?',
          'Soal tambahan manual maupun hasil import PDF akan diganti kembali ke 33 soal bawaan aplikasi.',
          'Ya, Reset Bank Soal',
          () => {
            const fresh = JSON.parse(JSON.stringify(DEFAULT_QUESTIONS));
            saveBankQuestions(fresh);
            bankQuestions = fresh;
            updateDashboardCounts();
            updateAllCardEstimates();
            renderBankList();
            showToast('Bank soal berhasil dikembalikan ke pengaturan awal.', 'success');
          }
        );
      }

      function onManualCategoryChange() {
        const cat = document.getElementById('manual-category').value;
        const materiSelect = document.getElementById('manual-materi');
        const topics = SUBTEST_TOPICS[cat] || ['Umum'];
        materiSelect.innerHTML = topics.map(t => `<option value="${escapeHtml(t)}">${escapeHtml(t)}</option>`).join('');

        const keyWrap = document.getElementById('manual-key-wrap');
        const tkpWrap = document.getElementById('manual-tkp-weights-wrap');
        if (cat === 'TKP') {
          keyWrap.classList.add('hidden');
          tkpWrap.classList.remove('hidden');
        } else {
          keyWrap.classList.remove('hidden');
          tkpWrap.classList.add('hidden');
        }
      }

      function handleManualSubmit(event) {
        event.preventDefault();
        const category = document.getElementById('manual-category').value;
        const materi = document.getElementById('manual-materi').value;
        const level = document.getElementById('manual-level').value;
        const question = document.getElementById('manual-question').value.trim();
        const options = [0, 1, 2, 3, 4].map(i => document.getElementById(`manual-opt-${i}`).value.trim());
        const explanation = document.getElementById('manual-explanation').value.trim() || 'Ditambahkan secara manual.';

        const newItem = {
          id: `manual-${Date.now()}`,
          category,
          materi,
          level,
          question,
          options,
          explanation
        };

        if (category === 'TKP') {
          newItem.scores = [0, 1, 2, 3, 4].map(i => {
            const val = parseInt(document.getElementById(`manual-score-${i}`).value, 10);
            return Math.min(5, Math.max(1, isNaN(val) ? 1 : val));
          });
        } else {
          newItem.correctIndex = parseInt(document.getElementById('manual-correct-index').value, 10) || 0;
        }

        bankQuestions.unshift(newItem);
        saveBankQuestions(bankQuestions);
        updateDashboardCounts();
        updateAllCardEstimates();

        event.target.reset();
        onManualCategoryChange();
        switchBankTab('list');
        showToast('Soal baru berhasil ditambahkan ke Bank Soal!', 'success');
      }

      // =====================================================================
      // 10. PARSER PDF CERDAS (SOAL TEKS & SOAL FIGURAL / BERGAMBAR)
      // =====================================================================
      let parsedPdfCandidates = [];

      function downloadPdfTemplate() {
        const sampleText = [
          'FORMAT PENULISAN SOAL CAT CPNS UNTUK IMPORT PDF',
          '==================================================',
          '',
          '1. Lambang negara Indonesia adalah Garuda Pancasila dengan semboyan Bhinneka Tunggal Ika yang berasal dari kitab...',
          'A. Negarakertagama',
          'B. Sutasoma',
          'C. Arjunawiwaha',
          'D. Bharatayuddha',
          'E. Pararaton',
          'Kunci: B',
          'Pembahasan: Semboyan Bhinneka Tunggal Ika dikutip dari kitab Sutasoma karangan Mpu Tantular.',
          '',
          '2. Jika semua ASN berintegritas dan sebagian pegawai di instansi X adalah ASN, maka...',
          'A. Semua pegawai instansi X berintegritas',
          'B. Sebagian pegawai instansi X berintegritas',
          'C. Tidak ada pegawai instansi X yang berintegritas',
          'D. Semua yang berintegritas adalah pegawai instansi X',
          'E. Tidak dapat ditarik kesimpulan',
          'Kunci: B',
          'Pembahasan: Menggunakan silogisme partikular afirmatif.'
        ].join('\n');

        const blob = new Blob([sampleText], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'Template_Format_Soal_CAT_CPNS.txt';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      function groupPageTextIntoLines(textItems) {
        const sorted = (textItems || [])
          .filter(it => it && it.str && it.str.trim().length > 0)
          .map(it => ({
            str: it.str,
            x: it.transform ? it.transform[4] : 0,
            y: it.transform ? it.transform[5] : 0,
            w: it.width || 0
          }))
          .sort((a, b) => {
            if (Math.abs(b.y - a.y) > 4.5) return b.y - a.y;
            return a.x - b.x;
          });

        const lines = [];
        sorted.forEach(item => {
          const last = lines[lines.length - 1];
          if (last && Math.abs(last.y - item.y) <= 4.5) {
            const gap = item.x - last.endX;
            last.text += (gap > 2 ? ' ' : '') + item.str;
            last.endX = Math.max(last.endX, item.x + item.w);
            last.minX = Math.min(last.minX, item.x);
          } else {
            lines.push({
              y: item.y,
              minX: item.x,
              endX: item.x + item.w,
              text: item.str
            });
          }
        });

        return lines.map(l => ({
          y: l.y,
          x: l.minX,
          text: l.text.replace(/\s+/g, ' ').trim()
        }));
      }

      function extractAnswerKeyMapFromLines(allLines) {
        const keyMap = {};
        const letterMap = { A: 0, B: 1, C: 2, D: 3, E: 4 };
        let currentNum = null;

        allLines.forEach(line => {
          const txt = line.text;
          const m = txt.match(/^(?:No\.?\s*)?(\d{1,3})\s*[\.\)]\s*([A-E])(?:\s*[\(\[\-\:\.](.*))?$/i);
          if (m) {
            currentNum = parseInt(m[1], 10);
            const letter = m[2].toUpperCase();
            const rest = (m[3] || '').trim();
            let subType = '';
            let explanation = rest;

            const typeMatch = txt.match(/^\d{1,3}\s*[\.\)]\s*[A-E]\s*\(([^)]+)\)\s*[-–:]?\s*(.*)$/i);
            if (typeMatch) {
              subType = typeMatch[1].trim();
              explanation = typeMatch[2].trim();
            }

            keyMap[currentNum] = {
              correctIndex: letterMap[letter] !== undefined ? letterMap[letter] : 0,
              subType,
              explanation
            };
          } else if (currentNum !== null && keyMap[currentNum]) {
            if (!/^(?:halaman|latihan|bagian|kunci)/i.test(txt)) {
              keyMap[currentNum].explanation = (keyMap[currentNum].explanation + ' ' + txt).trim();
            }
          }
        });

        return keyMap;
      }

      function inferTopicAndLevel(questionText, keyInfo, defaultCategory, fullDocTitle) {
        const titleLower = (fullDocTitle || '').split('\n').slice(0, 6).join(' ').toLowerCase();
        const combined = `${titleLower} ${questionText} ${(keyInfo && keyInfo.subType) || ''} ${(keyInfo && keyInfo.explanation) || ''}`.toLowerCase();
        const isHots = combined.includes('hots') || combined.includes('dua aturan') || combined.includes('dua perubahan');
        const level = isHots ? 'HOTS' : 'Reguler';

        let category = defaultCategory;
        if (/\b(tkp|tes karakteristik pribadi|jejaring kerja|pelayanan publik|sosial budaya|antiradikalisme|anti radikalisme|profesionalisme|perkembangan tik)\b/i.test(titleLower)) {
          category = 'TKP';
        } else if (/\b(tiu|tes intelegensia umum|figural|serial gambar|analogi gambar|ketidaksamaan gambar|silogisme|deret angka|numerik|verbal)\b/i.test(titleLower)) {
          category = 'TIU';
        } else if (/\b(twk|tes wawasan kebangsaan|nasionalisme|integritas|bela negara|konsensus kebangsaan|pilar negara|bahasa indonesia)\b/i.test(titleLower)) {
          category = 'TWK';
        }

        const topicKeywords = {
          TWK: [
            { materi: 'Nasionalisme', keys: ['nasionalisme', 'kebangsaan', 'persatuan', 'pergerakan nasional'] },
            { materi: 'Integritas', keys: ['integritas', 'kejujuran', 'antikorupsi', 'anti korupsi', 'benturan kepentingan'] },
            { materi: 'Bela negara', keys: ['bela negara', 'pertahanan', 'kedaulatan', 'ancaman'] },
            { materi: 'Empat konsensus kebangsaan', keys: ['empat konsensus', 'konsensus kebangsaan', 'pilar negara', 'pancasila', 'uud 1945', 'bhinneka', 'nkri'] },
            { materi: 'Bahasa Indonesia', keys: ['bahasa indonesia', 'bahasa negara', 'eyd', 'kalimat efektif', 'kata baku'] }
          ],
          TIU: [
            { materi: 'Kemampuan figural: Serial', keys: ['serial gambar', 'melanjutkan pola', 'figural: serial'] },
            { materi: 'Kemampuan figural: Analogi gambar', keys: ['analogi gambar', 'hubungan yang sama'] },
            { materi: 'Kemampuan figural: Penalaran matriks', keys: ['penalaran matriks', 'ketidaksamaan gambar', 'tidak sesuai dengan pola'] },
            { materi: 'Kemampuan verbal: Silogisme', keys: ['silogisme', 'premis', 'simpulan'] },
            { materi: 'Kemampuan verbal: Penalaran induktif', keys: ['penalaran induktif', 'generalisasi'] },
            { materi: 'Kemampuan verbal: Penalaran analitis', keys: ['penalaran analitis', 'urutan', 'jadwal'] },
            { materi: 'Kemampuan numerik: Berhitung', keys: ['berhitung', 'pecahan', 'persen'] },
            { materi: 'Kemampuan numerik: Deret angka', keys: ['deret angka', 'barisan bilangan'] },
            { materi: 'Kemampuan numerik: Perbandingan kuantitatif', keys: ['perbandingan kuantitatif', 'hubungan antara x dan y', 'hubungan p dan q'] },
            { materi: 'Kemampuan numerik: Soal cerita', keys: ['soal cerita', 'kecepatan', 'perbandingan'] }
          ],
          TKP: [
            { materi: 'Jejaring kerja', keys: ['jejaring kerja', 'kemitraan', 'kolaborasi', 'lintas unit', 'lintas sektor', 'sinergi', 'mitra'] },
            { materi: 'Pelayanan publik', keys: ['pelayanan publik', 'pemohon', 'loket', 'masyarakat', 'warga', 'layanan'] },
            { materi: 'Sosial budaya', keys: ['sosial budaya', 'adat istiadat', 'kearifan lokal', 'keberagaman', 'budaya'] },
            { materi: 'Adaptasi terhadap perkembangan TIK', keys: ['perkembangan tik', 'teknologi informasi', 'digital', 'aplikasi', 'elektronik', 'siber', 'phishing'] },
            { materi: 'Profesionalisme', keys: ['profesionalisme', 'tanggung jawab', 'tenggat waktu', 'integritas kerja', 'kompetensi'] },
            { materi: 'Antiradikalisme', keys: ['antiradikalisme', 'anti radikalisme', 'radikalisme', 'intoleran', 'ekstremisme', 'ujaran kebencian'] }
          ]
        };

        const candidates = topicKeywords[category] || [];
        let bestMateri = (SUBTEST_TOPICS[category] && SUBTEST_TOPICS[category][0]) || 'Umum';
        let bestScore = 0;

        candidates.forEach(item => {
          let score = 0;
          item.keys.forEach(kw => {
            if (titleLower.includes(kw)) score += 10;
            if (combined.includes(kw)) score += 2;
          });
          if (score > bestScore) {
            bestScore = score;
            bestMateri = item.materi;
          }
        });

        return { category, materi: bestMateri, level };
      }

      function parseTkpScoreString(rawBlock) {
        const scoreLineMatch = rawBlock.match(/Skor\s*:\s*([^\n]+)/i);
        if (!scoreLineMatch) return null;

        const segment = scoreLineMatch[1].replace(/\$/g, '');
        const pairRegex = /([A-E])\s*\(\s*([1-5])\s*\)/gi;
        const weights = [1, 1, 1, 1, 1];
        const letterMap = { A: 0, B: 1, C: 2, D: 3, E: 4 };
        let found = 0;
        let match;

        while ((match = pairRegex.exec(segment)) !== null) {
          const idx = letterMap[match[1].toUpperCase()];
          const val = parseInt(match[2], 10);
          if (idx !== undefined && val >= 1 && val <= 5) {
            weights[idx] = val;
            found += 1;
          }
        }

        return found >= 3 ? weights : null;
      }

      async function handlePdfUpload(event) {
        const file = event.target.files && event.target.files[0];
        if (!file) return;

        if (typeof window.pdfjsLib === 'undefined') {
          showToast('Library PDF.js sedang dimuat. Silakan coba beberapa detik lagi.', 'error');
          return;
        }

        const loadingEl = document.getElementById('pdf-loading-indicator');
        const loadingText = document.getElementById('pdf-loading-text');
        const previewSec = document.getElementById('pdf-preview-section');
        loadingEl.classList.remove('hidden');
        previewSec.classList.add('hidden');

        try {
          window.pdfjsLib.GlobalWorkerOptions.workerSrc =
            'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

          const arrayBuffer = await file.arrayBuffer();
          const pdf = await window.pdfjsLib.getDocument({ data: arrayBuffer }).promise;
          const catSelect = document.getElementById('pdf-default-category');
          let defaultCat = (catSelect && catSelect.value) || 'TIU';

          const pagesData = [];
          let answerKeyLines = [];
          let inAnswerKeySection = false;
          let fullDocText = (file.name || '').replace(/[-_]/g, ' ');

          for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
            if (loadingText) {
              loadingText.textContent = `Membaca halaman ${pageNum} dari ${pdf.numPages}...`;
            }
            const page = await pdf.getPage(pageNum);
            const viewport = page.getViewport({ scale: 1.0 });
            const textContent = await page.getTextContent();
            const rawLines = groupPageTextIntoLines(textContent.items);

            const lines = rawLines.filter(l => {
              const t = l.text.trim();
              if (/^Page\s+\d+\s+of\s+\d+$/i.test(t)) return false;
              if (/^Bank Soal TKP HOTS Seri \d+/i.test(t) && l.y < 80) return false;
              return true;
            });

            const pageStr = lines.map(l => l.text).join('\n');
            if (pageNum <= 2) {
              fullDocText += '\n' + pageStr;
            }

            const summaryIdx = lines.findIndex(l =>
              /^Bagian\s+[B-Z]\s*:\s*(?:Ringkasan|Strategi|Rangkuman)/i.test(l.text)
            );
            const effectiveLines = summaryIdx !== -1 ? lines.slice(0, summaryIdx) : lines;

            const keyStartIdx = effectiveLines.findIndex(l =>
              /^(?:kunci\s+jawaban|kunci\s+dan\s+pembahasan|jawaban\s+dan\s+pembahasan)/i.test(l.text)
            );
            if (keyStartIdx !== -1) {
              inAnswerKeySection = true;
            }

            if (inAnswerKeySection) {
              if (keyStartIdx > 0) {
                pagesData.push({
                  pageNum,
                  page,
                  viewport,
                  lines: effectiveLines.slice(0, keyStartIdx)
                });
                answerKeyLines.push(...effectiveLines.slice(keyStartIdx + 1));
              } else if (keyStartIdx === 0) {
                answerKeyLines.push(...effectiveLines.slice(1));
              } else {
                answerKeyLines.push(...effectiveLines);
              }
            } else {
              pagesData.push({ pageNum, page, viewport, lines: effectiveLines });
            }

            if (summaryIdx !== -1) break;
          }

          const detectedHeaderMeta = inferTopicAndLevel('', null, defaultCat, fullDocText);
          defaultCat = detectedHeaderMeta.category;
          if (catSelect) catSelect.value = defaultCat;

          const endKeyMap = extractAnswerKeyMapFromLines(answerKeyLines);

          const questionOnlyText = pagesData.map(p => p.lines.map(l => l.text).join('\n')).join('\n');
          const textParsed = parseRawQuestionsText(questionOnlyText, defaultCat, endKeyMap, fullDocText);

          if (textParsed.length > 0) {
            parsedPdfCandidates = textParsed;
          } else {
            parsedPdfCandidates = await parseFiguralPdfPages(pagesData, defaultCat, endKeyMap, fullDocText, loadingText);
          }

          loadingEl.classList.add('hidden');
          if (parsedPdfCandidates.length === 0) {
            showToast('Tidak ditemukan soal bernomor di dalam file PDF ini.', 'error');
            return;
          }

          renderPdfPreview();
          previewSec.classList.remove('hidden');
          showToast(
            `Berhasil mengekstrak ${parsedPdfCandidates.length} soal (${parsedPdfCandidates[0].category} - ${parsedPdfCandidates[0].materi})!`,
            'success'
          );
        } catch (err) {
          loadingEl.classList.add('hidden');
          showToast('Gagal memproses file PDF. Pastikan file valid dan tidak terkunci password.', 'error');
        }
      }

      async function parseFiguralPdfPages(pagesData, defaultCategory, endKeyMap, fullDocText, loadingText) {
        const results = [];
        const scale = 1.4;

        for (let pIdx = 0; pIdx < pagesData.length; pIdx++) {
          const { pageNum, page, viewport, lines } = pagesData[pIdx];
          const qHeaders = [];

          lines.forEach((line, lIdx) => {
            const m = line.text.match(/^(?:No\.?\s*)?(\d{1,3})\s*[\.\)]\s+(.+)$/i);
            if (m && line.x < viewport.width * 0.45) {
              const num = parseInt(m[1], 10);
              const isReference = /(detikNews|CNN Indonesia|Bisnis\.com|Kepmenpan-RB|detikFinance|Pojoksatu)/i.test(m[2]);
              if (!isReference && num >= 1 && num <= 250) {
                qHeaders.push({
                  num,
                  titleText: m[2].trim(),
                  yPdf: line.y,
                  lineIdx: lIdx
                });
              }
            }
          });

          if (qHeaders.length === 0) continue;

          if (loadingText) {
            loadingText.textContent = `Memotong gambar diagram soal pada halaman ${pageNum}...`;
          }

          const scaledViewport = page.getViewport({ scale });
          const canvas = document.createElement('canvas');
          canvas.width = Math.max(100, Math.floor(scaledViewport.width));
          canvas.height = Math.max(100, Math.floor(scaledViewport.height));
          const ctx = canvas.getContext('2d');
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(0, 0, canvas.width, canvas.height);
          await page.render({ canvasContext: ctx, viewport: scaledViewport }).promise;

          for (let i = 0; i < qHeaders.length; i++) {
            const curr = qHeaders[i];
            const next = qHeaders[i + 1];

            let fullPrompt = curr.titleText;
            for (let k = curr.lineIdx + 1; k < lines.length; k++) {
              const nextLine = lines[k];
              if (next && nextLine.y <= next.yPdf + 4) break;
              if (
                nextLine.text.length > 14 &&
                !/^[A-E\?\•LΔΟ▣□■●○\s]+$/i.test(nextLine.text) &&
                !/^Latihan TIU/i.test(nextLine.text)
              ) {
                fullPrompt += ' ' + nextLine.text;
              } else {
                break;
              }
            }

            const topPdfY = Math.min(viewport.height - 4, curr.yPdf + 20);
            let bottomPdfY = 34;
            if (next) {
              bottomPdfY = Math.max(34, next.yPdf + 16);
            } else {
              const bottomLabel = lines
                .filter(l => l.y < curr.yPdf && /^[A-E]$/.test(l.text))
                .sort((a, b) => a.y - b.y)[0];
              if (bottomLabel) {
                bottomPdfY = Math.max(28, bottomLabel.y - 14);
              }
            }

            const cropY = Math.max(0, Math.floor((viewport.height - topPdfY) * scale));
            const cropBottom = Math.min(canvas.height, Math.ceil((viewport.height - bottomPdfY) * scale));
            const cropH = Math.max(60, cropBottom - cropY);

            const cropCanvas = document.createElement('canvas');
            cropCanvas.width = canvas.width;
            cropCanvas.height = cropH;
            const cropCtx = cropCanvas.getContext('2d');
            cropCtx.fillStyle = '#ffffff';
            cropCtx.fillRect(0, 0, cropCanvas.width, cropCanvas.height);
            cropCtx.drawImage(canvas, 0, cropY, canvas.width, cropH, 0, 0, canvas.width, cropH);

            const imageUrl = cropCanvas.toDataURL('image/jpeg', 0.8);
            const keyInfo = endKeyMap[curr.num] || null;
            const meta = inferTopicAndLevel(fullPrompt, keyInfo, defaultCategory, fullDocText);

            results.push({
              id: `pdf-fig-${Date.now()}-${curr.num}-${pIdx}`,
              category: meta.category,
              materi: meta.materi,
              level: meta.level,
              question: `${curr.num}. ${fullPrompt}`,
              imageUrl,
              options: ['Gambar A', 'Gambar B', 'Gambar C', 'Gambar D', 'Gambar E'],
              correctIndex: keyInfo ? keyInfo.correctIndex : 0,
              explanation: keyInfo && keyInfo.explanation
                ? `${keyInfo.subType ? '[' + keyInfo.subType + '] ' : ''}${keyInfo.explanation}`
                : 'Soal figural diimpor dari dokumen PDF.'
            });
          }
        }

        return results;
      }

      function parseRawQuestionsText(rawText, defaultCategory, endKeyMap = {}, fullDocText = '') {
        const normalized = rawText
          .replace(/\r/g, '\n')
          .replace(/(?:^|\n)\s*(?:No\.?\s*)?(\d{1,3})\s*[\.\)]\s+/g, '\n$1. ')
          .replace(/\s+(?=\(?[A-E]\)?[\.\)]\s)/g, '\n')
          .replace(/\s+(?=Skor\s*:|Kunci\s*:|Jawaban\s*:|Pembahasan\s*:)/gi, '\n');

        const blocks = normalized.split(/\n(?=\d{1,3}\.\s)/);
        const results = [];
        const letterMap = { A: 0, B: 1, C: 2, D: 3, E: 4 };

        blocks.forEach((block, idx) => {
          const numMatch = block.match(/^(\d{1,3})\.\s/);
          const qNum = numMatch ? parseInt(numMatch[1], 10) : (idx + 1);

          const qMatch = block.match(/^\d{1,3}\.\s*([\s\S]*?)(?=\n\(?A\)?[\.\)]\s)/i);
          const optA = block.match(/\n\(?A\)?[\.\)]\s*([\s\S]*?)(?=\n\(?B\)?[\.\)]\s)/i);
          const optB = block.match(/\n\(?B\)?[\.\)]\s*([\s\S]*?)(?=\n\(?C\)?[\.\)]\s)/i);
          const optC = block.match(/\n\(?C\)?[\.\)]\s*([\s\S]*?)(?=\n\(?D\)?[\.\)]\s)/i);
          const optD = block.match(/\n\(?D\)?[\.\)]\s*([\s\S]*?)(?=\n\(?E\)?[\.\)]\s)/i);
          const optE = block.match(/\n\(?E\)?[\.\)]\s*([\s\S]*?)(?=\n(?:Skor|Kunci|Jawaban|Pembahasan)\s*:|$)/i);

          if (qMatch && optA && optB && optC && optD && optE) {
            const keyMatch = block.match(/(?:Kunci|Jawaban)\s*:\s*([A-E])/i);
            const expMatch = block.match(/Pembahasan\s*:\s*([\s\S]*)$/i);
            const tkpWeights = parseTkpScoreString(block);
            const endKey = endKeyMap[qNum] || null;

            const correctIdx = keyMatch
              ? (letterMap[keyMatch[1].toUpperCase()] !== undefined ? letterMap[keyMatch[1].toUpperCase()] : 0)
              : (endKey ? endKey.correctIndex : 0);

            const meta = inferTopicAndLevel(qMatch[1], endKey, defaultCategory, fullDocText);
            if (tkpWeights) {
              meta.category = 'TKP';
            }

            const cleanExp = expMatch
              ? expMatch[1].replace(/Skor\s*:[^\n]*/gi, '').replace(/\s+/g, ' ').trim()
              : (endKey && keyInfoExplanation(endKey) ? keyInfoExplanation(endKey) : 'Diimpor dari dokumen PDF.');

            const item = {
              id: `pdf-${Date.now()}-${qNum}-${idx}`,
              category: meta.category,
              materi: meta.materi,
              level: meta.level,
              question: qMatch[1].replace(/\s+/g, ' ').trim(),
              options: [
                optA[1].replace(/\s+/g, ' ').trim(),
                optB[1].replace(/\s+/g, ' ').trim(),
                optC[1].replace(/\s+/g, ' ').trim(),
                optD[1].replace(/\s+/g, ' ').trim(),
                optE[1].replace(/\s+/g, ' ').trim()
              ],
              explanation: cleanExp
            };

            if (meta.category === 'TKP') {
              item.scores = tkpWeights || [5, 4, 3, 2, 1];
            } else {
              item.correctIndex = correctIdx;
            }

            results.push(item);
          }
        });

        return results;
      }

      function keyInfoExplanation(endKey) {
        if (!endKey || !endKey.explanation) return '';
        return `${endKey.subType ? '[' + endKey.subType + '] ' : ''}${endKey.explanation}`;
      }

      function renderPdfPreview() {
        document.getElementById('pdf-detected-count').textContent = parsedPdfCandidates.length;
        const container = document.getElementById('pdf-preview-list');
        const letters = ['A', 'B', 'C', 'D', 'E'];

        container.innerHTML = parsedPdfCandidates.map((q, idx) => `
          <div class="p-4 rounded-xl border border-slate-200 bg-slate-50 space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-xs font-extrabold text-blue-700">Soal #${idx + 1} (${q.category})</span>
                <span class="px-2 py-0.5 rounded text-[11px] font-semibold bg-blue-100 text-blue-800">${escapeHtml(q.materi || 'Umum')}</span>
                ${q.level === 'HOTS' ? '<span class="px-2 py-0.5 rounded text-[11px] font-bold bg-purple-100 text-purple-700">&#9733; HOTS</span>' : ''}
              </div>
              <span class="text-xs font-bold text-emerald-700">
                ${q.category === 'TKP'
                  ? 'Bobot TKP: ' + (q.scores || [5, 4, 3, 2, 1]).map((s, i) => `${letters[i]}(${s})`).join(' ')
                  : 'Kunci Terdeteksi: ' + letters[q.correctIndex]}
              </span>
            </div>
            <p class="text-xs sm:text-sm text-slate-800 font-medium">${escapeHtml(q.question)}</p>
            ${q.imageUrl ? `<img src="${q.imageUrl}" alt="Preview Soal ${idx + 1}" class="w-full max-w-lg rounded-lg border border-slate-300 bg-white" />` : ''}
            <div class="grid grid-cols-1 sm:grid-cols-5 gap-1.5 text-xs text-slate-600">
              ${q.options.map((o, i) => `<div class="px-2 py-1 rounded bg-white border border-slate-200"><strong>${letters[i]}.</strong> ${escapeHtml(o)}</div>`).join('')}
            </div>
            <p class="text-[11px] text-slate-600 bg-white p-2 rounded-lg border border-slate-200">
              <strong>Pembahasan:</strong> ${escapeHtml(q.explanation)}
            </p>
          </div>
        `).join('');
      }

      function saveParsedPdfQuestions() {
        if (!parsedPdfCandidates || parsedPdfCandidates.length === 0) return;
        bankQuestions = parsedPdfCandidates.concat(bankQuestions);
        saveBankQuestions(bankQuestions);
        updateDashboardCounts();
        updateAllCardEstimates();

        const count = parsedPdfCandidates.length;
        parsedPdfCandidates = [];
        document.getElementById('pdf-preview-section').classList.add('hidden');
        const fileInput = document.getElementById('pdf-file-input');
        if (fileInput) fileInput.value = '';

        switchBankTab('list');
        showToast(`${count} soal dari PDF berhasil disimpan ke Bank Soal!`, 'success');
      }

      // =====================================================================
      // 11. REGISTRASI GLOBAL & INISIALISASI
      // =====================================================================
      window.installPwaApp = installPwaApp;
      window.navigateTo = navigateTo;
      window.openBankTab = openBankTab;
      window.closeConfirmModal = closeConfirmModal;
      window.resetSeenQuestions = resetSeenQuestions;
      window.updateCardEstimate = updateCardEstimate;
      window.updateAllCardEstimates = updateAllCardEstimates;
      window.startTryoutSKD = startTryoutSKD;
      window.startSubtest = startSubtest;
      window.retrySameModeRandomized = retrySameModeRandomized;
      window.selectOption = selectOption;
      window.toggleDoubtful = toggleDoubtful;
      window.jumpToQuestion = jumpToQuestion;
      window.prevQuestion = prevQuestion;
      window.saveAndNext = saveAndNext;
      window.promptFinishExam = promptFinishExam;
      window.filterReview = filterReview;
      window.clearHistory = clearHistory;
      window.switchBankTab = switchBankTab;
      window.renderBankList = renderBankList;
      window.deleteBankQuestion = deleteBankQuestion;
      window.resetDefaultBank = resetDefaultBank;
      window.onManualCategoryChange = onManualCategoryChange;
      window.handleManualSubmit = handleManualSubmit;
      window.downloadPdfTemplate = downloadPdfTemplate;
      window.handlePdfUpload = handlePdfUpload;
      window.saveParsedPdfQuestions = saveParsedPdfQuestions;

      async function initApp() {
        setupPwaManifestAndWorker();
        const idbQuestions = await loadFromIndexedDb(STORAGE_KEY_BANK);
        if (Array.isArray(idbQuestions) && idbQuestions.length > 0) {
          inMemoryQuestions = idbQuestions;
          bankQuestions = idbQuestions;
        }
        updateDashboardCounts();
        updateAllCardEstimates();
        renderHistory();
        onManualCategoryChange();
      }

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', initApp);
      } else {
        initApp();
      }
    })();
  </script>
</body>
</html>
