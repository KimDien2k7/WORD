<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>WordChain VN - Nối Từ & Học Tiếng Anh</title>

    <!-- Cấu hình PWA để thêm ra màn hình chính như App thực thụ -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="WordChain">
    <meta name="theme-color" content="#0f172a">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%2338bdf8'/%3E%3Cstop offset='100%25' stop-color='%236366f1'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='100' height='100' rx='24' fill='url(%23g)'/%3E%3Ctext x='50' y='66' font-family='Arial,sans-serif' font-size='52' font-weight='900' fill='white' text-anchor='middle'%3EW%3C/text%3E%3C/svg%3E">
    <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%2338bdf8'/%3E%3Cstop offset='100%25' stop-color='%236366f1'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='100' height='100' rx='24' fill='url(%23g)'/%3E%3Ctext x='50' y='66' font-family='Arial,sans-serif' font-size='52' font-weight='900' fill='white' text-anchor='middle'%3EW%3C/text%3E%3C/svg%3E">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <style>
        :root {
            --safe-bottom: env(safe-area-inset-bottom, 0px);
        }
        * {
            -webkit-tap-highlight-color: transparent;
        }
        body {
            font-family: 'Inter', sans-serif;
            background: #0f172a;
            color: #f8fafc;
            overscroll-behavior-y: none;
        }

        /* Khung App chuẩn Mobile-First (căn giữa đẹp trên cả Desktop) */
        .app-shell {
            background: linear-gradient(180deg, #0f172a 0%, #1e1b4b 55%, #0f172a 100%);
            min-height: 100dvh;
            padding-bottom: calc(76px + var(--safe-bottom));
        }

        /* Hiệu ứng phát sáng cho chữ cái nối */
        @keyframes glowPulse {
            0%, 100% {
                box-shadow: 0 0 12px rgba(56, 189, 248, 0.45);
                transform: scale(1);
            }
            50% {
                box-shadow: 0 0 22px rgba(56, 189, 248, 0.85);
                transform: scale(1.06);
            }
        }
        .glow-letter {
            animation: glowPulse 2s infinite ease-in-out;
        }

        /* Hiệu ứng rung khi nhập sai */
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-7px); }
            40% { transform: translateX(7px); }
            60% { transform: translateX(-5px); }
            80% { transform: translateX(5px); }
        }
        .animate-shake {
            animation: shake 0.38s ease-in-out;
        }

        /* Hiệu ứng xuất hiện mượt */
        @keyframes popIn {
            0% { opacity: 0; transform: translateY(8px) scale(0.97); }
            100% { opacity: 1; transform: translateY(0) scale(1); }
        }
        .animate-pop {
            animation: popIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* Glassmorphism */
        .glass-card {
            background: rgba(30, 41, 59, 0.72);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.09);
        }

        /* Thanh cuộn tinh gọn */
        .custom-scrollbar::-webkit-scrollbar {
            width: 4px;
            height: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: transparent;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.3);
            border-radius: 9999px;
        }

        /* Đảm bảo input không bị iOS zoom khi focus */
        input, select, textarea {
            font-size: 16px !important;
        }
    </style>
</head>
<body class="antialiased selection:bg-sky-500 selection:text-white">

    <!-- Khung ứng dụng chính -->
    <div class="app-shell max-w-md mx-auto relative shadow-2xl shadow-black/60 flex flex-col">

        <!-- ================================================================
             HEADER CHUNG CỦA APP
             ================================================================ -->
        <header class="sticky top-0 z-30 bg-slate-900/85 backdrop-blur-md border-b border-white/10 px-4 py-3 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-400 to-indigo-600 flex items-center justify-center shadow-lg shadow-indigo-500/30 font-black text-lg text-white">
                    W
                </div>
                <div>
                    <h1 class="text-base font-extrabold tracking-tight text-white leading-tight">WordChain VN</h1>
                    <p id="headerSubtitle" class="text-[11px] text-sky-300 font-medium">Nối từ & Học Tiếng Anh</p>
                </div>
            </div>

            <div class="flex items-center gap-2">
                <!-- Kỷ lục -->
                <div class="flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-amber-500/15 border border-amber-400/25 text-amber-300 text-xs font-bold">
                    <span>🏆</span>
                    <span id="highScoreDisplay">0</span>
                </div>
                <!-- Nút Loa bật/tắt âm thanh nhanh -->
                <button id="quickMuteBtn" class="w-9 h-9 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 flex items-center justify-center text-base transition active:scale-95" title="Bật/Tắt âm thanh">
                    <span id="quickMuteIcon">🔊</span>
                </button>
            </div>
        </header>

        <!-- ================================================================
             TAB 1: CHƠI GAME
             ================================================================ -->
        <main id="tab-game" class="tab-content flex-1 px-3.5 py-3 flex flex-col gap-3">

            <!-- Thanh chỉ số: Điểm, Chuỗi, Thời gian -->
            <div class="grid grid-cols-3 gap-2">
                <div class="glass-card rounded-2xl p-2.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Điểm</div>
                    <div id="scoreDisplay" class="text-xl font-black text-sky-400 mt-0.5">0</div>
                </div>
                <div class="glass-card rounded-2xl p-2.5 text-center">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">Chuỗi 🔥</div>
                    <div id="streakDisplay" class="text-xl font-black text-amber-400 mt-0.5">0</div>
                </div>
                <div class="glass-card rounded-2xl p-2.5 text-center flex flex-col justify-between">
                    <div class="flex items-center justify-between text-[10px] text-slate-400 font-semibold px-0.5">
                        <span>Thời gian</span>
                        <span id="modeShortBadge" class="text-indigo-300">AI</span>
                    </div>
                    <div id="timerDisplay" class="text-xl font-black text-white leading-none my-0.5">30s</div>
                    <div class="w-full h-1.5 bg-slate-700 rounded-full overflow-hidden">
                        <div id="timerBar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-500 transition-all duration-300" style="width: 100%;"></div>
                    </div>
                </div>
            </div>

            <!-- Thẻ Từ Hiện Tại (Hiển thị đầy đủ Từ vựng, IPA, Từ loại, Nghĩa Tiếng Việt) -->
            <section class="glass-card rounded-3xl p-4 relative overflow-hidden">
                <!-- Nhãn lượt chơi & nút Chơi mới -->
                <div class="flex items-center justify-between mb-3">
                    <div id="turnIndicator" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-500/20 border border-sky-400/30 text-sky-300 text-xs font-bold">
                        <span class="w-2 h-2 rounded-full bg-sky-400 animate-ping"></span>
                        <span>Lượt của Bạn</span>
                    </div>
                    <button id="restartQuickBtn" class="text-xs font-semibold text-slate-300 hover:text-white bg-slate-800/80 px-2.5 py-1 rounded-xl border border-white/10 active:scale-95 transition">
                        🔄 Ván mới
                    </button>
                </div>

                <!-- Từ tiếng Anh + Nút phát âm -->
                <div class="flex items-center justify-center gap-3 my-1">
                    <div id="currentWordDisplay" class="text-3xl sm:text-4xl font-black tracking-wide text-center break-all">
                        <!-- Render bằng JS -->
                    </div>
                    <button id="speakCurrentBtn" class="w-10 h-10 shrink-0 rounded-2xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/30 text-sky-300 flex items-center justify-center text-lg transition active:scale-90" title="Nghe phát âm">
                        🔊
                    </button>
                </div>

                <!-- Phiên âm IPA & Nhãn Từ loại -->
                <div class="flex items-center justify-center flex-wrap gap-2 mt-2">
                    <span id="currentWordPos" class="px-2.5 py-0.5 rounded-lg text-xs font-bold border">Danh từ (n)</span>
                    <span id="currentWordIpa" class="text-xs text-slate-400 font-mono">/tuː/</span>
                </div>

                <!-- Nghĩa Tiếng Việt -->
                <div class="mt-2.5 bg-slate-900/60 border border-white/5 rounded-2xl px-3.5 py-2.5 text-center">
                    <span class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold block mb-0.5">Nghĩa Tiếng Việt</span>
                    <p id="currentWordVi" class="text-sm sm:text-base font-semibold text-emerald-300 leading-snug">
                        Đang tải...
                    </p>
                </div>

                <!-- Chữ cái bắt buộc tiếp theo -->
                <div class="mt-3 flex items-center justify-center gap-2.5">
                    <span class="text-xs text-slate-300 font-medium">Nối tiếp bằng chữ:</span>
                    <div id="requiredLetterBadge" class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-indigo-600 flex items-center justify-center text-xl font-black text-white uppercase glow-letter">
                        ?
                    </div>
                </div>
            </section>

            <!-- Khung nhập từ -->
            <section class="glass-card rounded-3xl p-3.5">
                <form id="wordForm" class="flex flex-col gap-2.5" autocomplete="off">
                    <div class="relative flex items-center">
                        <input
                            type="text"
                            id="wordInput"
                            placeholder="Nhập từ tiếng Anh..."
                            class="w-full bg-slate-900/90 border-2 border-slate-700 focus:border-sky-400 focus:outline-none rounded-2xl py-3 pl-4 pr-24 font-bold text-white placeholder-slate-500 transition"
                            spellcheck="false"
                            autocapitalize="none"
                            enterkeyhint="send"
                        >
                        <button
                            type="submit"
                            id="submitBtn"
                            class="absolute right-1.5 px-4 py-2 rounded-xl bg-gradient-to-r from-sky-500 to-indigo-600 hover:from-sky-400 hover:to-indigo-500 text-white font-bold text-sm shadow-lg shadow-indigo-500/30 transition active:scale-95 flex items-center gap-1.5"
                        >
                            <span id="submitBtnText">Gửi</span>
                            <span id="submitSpinner" class="hidden w-4 h-4 border-2 border-white/30 border-t-white rounded-full animate-spin"></span>
                        </button>
                    </div>

                    <!-- Thông báo lỗi / gợi ý -->
                    <div id="feedbackMsg" class="min-h-[20px] text-xs font-medium px-1"></div>

                    <!-- Nút Gợi ý & Kết thúc -->
                    <div class="flex items-center justify-between gap-2 pt-1 border-t border-white/10">
                        <button
                            type="button"
                            id="hintBtn"
                            class="flex-1 flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/30 text-amber-300 text-xs font-bold transition active:scale-95 disabled:opacity-40"
                        >
                            <span>💡 Gợi ý</span>
                            <span id="hintCountBadge" class="px-1.5 py-0.5 rounded-full bg-amber-500/30 text-[11px]">3</span>
                        </button>
                        <button
                            type="button"
                            id="giveUpBtn"
                            class="flex-1 flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-400/30 text-rose-300 text-xs font-bold transition active:scale-95"
                        >
                            <span>🏳️ Kết thúc ván</span>
                        </button>
                    </div>
                </form>
            </section>

            <!-- Lịch sử nối từ trong ván hiện tại -->
            <section class="glass-card rounded-3xl p-3.5 flex flex-col">
                <div class="flex items-center justify-between mb-2.5 pb-2 border-b border-white/10">
                    <h2 class="text-sm font-bold text-white flex items-center gap-1.5">
                        <span>📜</span> Lịch sử ván này
                    </h2>
                    <span id="wordCountBadge" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-slate-800 text-slate-300">0 từ</span>
                </div>
                <div id="historyList" class="space-y-2 max-h-64 overflow-y-auto custom-scrollbar pr-1">
                    <!-- Danh sách từ đã nối -->
                </div>
            </section>
        </main>

        <!-- ================================================================
             TAB 2: SỔ TỪ VỰNG (VOCABULARY NOTEBOOK)
             ================================================================ -->
        <main id="tab-vocab" class="tab-content hidden flex-1 px-3.5 py-3 flex flex-col gap-3">
            <div class="glass-card rounded-3xl p-4">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <h2 class="text-lg font-extrabold text-white flex items-center gap-2">
                            <span>📚</span> Sổ Từ Vựng
                        </h2>
                        <p class="text-xs text-slate-400">Tự động lưu các từ đã gặp để bạn ôn tập</p>
                    </div>
                    <span id="vocabTotalBadge" class="px-2.5 py-1 rounded-xl bg-indigo-500/20 border border-indigo-400/30 text-indigo-300 text-xs font-bold">
                        0 từ
                    </span>
                </div>

                <!-- Ô tìm kiếm -->
                <div class="relative mb-3">
                    <input
                        type="text"
                        id="vocabSearchInput"
                        placeholder="Tìm từ tiếng Anh hoặc nghĩa tiếng Việt..."
                        class="w-full bg-slate-900/80 border border-slate-700 focus:border-sky-400 focus:outline-none rounded-2xl py-2.5 pl-9 pr-4 text-sm text-white placeholder-slate-500"
                    >
                    <span class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-sm">🔍</span>
                </div>

                <!-- Bộ lọc Từ loại -->
                <div id="vocabFilterBar" class="flex items-center gap-1.5 overflow-x-auto custom-scrollbar pb-1">
                    <button data-pos="all" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-500 text-white transition">Tất cả</button>
                    <button data-pos="n" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 transition">Danh từ (n)</button>
                    <button data-pos="v" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 transition">Động từ (v)</button>
                    <button data-pos="adj" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 transition">Tính từ (adj)</button>
                    <button data-pos="adv" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 transition">Trạng từ (adv)</button>
                    <button data-pos="other" class="pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 text-slate-300 transition">Khác</button>
                </div>
            </div>

            <!-- Danh sách từ vựng đã lưu -->
            <div id="vocabList" class="space-y-2.5 flex-1">
                <!-- Render bằng JS -->
            </div>

            <!-- Nút xóa lịch sử sổ từ vựng -->
            <div class="pt-2 pb-2 text-center">
                <button id="clearVocabBtn" class="px-4 py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-400/30 text-rose-300 text-xs font-bold transition active:scale-95">
                    🗑️ Xóa toàn bộ sổ từ vựng
                </button>
            </div>
        </main>

        <!-- ================================================================
             TAB 3: CÀI ĐẶT & HƯỚNG DẪN CÀI LÊN ĐIỆN THOẠI
             ================================================================ -->
        <main id="tab-settings" class="tab-content hidden flex-1 px-3.5 py-3 flex flex-col gap-3">

            <!-- Cài đặt Gameplay -->
            <section class="glass-card rounded-3xl p-4 space-y-4">
                <h2 class="text-base font-extrabold text-white flex items-center gap-2">
                    <span>⚙️</span> Cài đặt trò chơi
                </h2>

                <!-- Chế độ chơi -->
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-2">Chế độ chơi</label>
                    <div class="grid grid-cols-2 gap-2">
                        <button type="button" data-mode="ai" class="mode-option py-2.5 px-3 rounded-2xl border-2 font-bold text-xs transition">
                            🤖 Đấu với Máy
                        </button>
                        <button type="button" data-mode="2p" class="mode-option py-2.5 px-3 rounded-2xl border-2 font-bold text-xs transition">
                            👥 2 Người chơi
                        </button>
                    </div>
                </div>

                <!-- Độ khó AI -->
                <div id="aiDifficultyGroup">
                    <label class="block text-xs font-semibold text-slate-400 mb-2">Độ khó của Máy (AI)</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" data-diff="easy" class="diff-option py-2 rounded-xl border-2 font-semibold text-xs transition">Dễ</button>
                        <button type="button" data-diff="medium" class="diff-option py-2 rounded-xl border-2 font-semibold text-xs transition">Trung bình</button>
                        <button type="button" data-diff="hard" class="diff-option py-2 rounded-xl border-2 font-semibold text-xs transition">Khó</button>
                    </div>
                </div>

                <!-- Thời gian mỗi lượt -->
                <div>
                    <label class="block text-xs font-semibold text-slate-400 mb-2">Thời gian mỗi lượt</label>
                    <div class="grid grid-cols-4 gap-1.5">
                        <button type="button" data-time="15" class="time-option py-2 rounded-xl border-2 font-semibold text-xs transition">15s</button>
                        <button type="button" data-time="30" class="time-option py-2 rounded-xl border-2 font-semibold text-xs transition">30s</button>
                        <button type="button" data-time="60" class="time-option py-2 rounded-xl border-2 font-semibold text-xs transition">60s</button>
                        <button type="button" data-time="0" class="time-option py-2 rounded-xl border-2 font-semibold text-xs transition">Tắt</button>
                    </div>
                </div>

                <!-- Bật/Tắt Âm thanh & Tự động đọc phát âm -->
                <div class="space-y-2.5 pt-2 border-t border-white/10">
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="text-sm font-semibold text-white">Hiệu ứng âm thanh</div>
                            <div class="text-[11px] text-slate-400">Âm báo đúng/sai khi chơi</div>
                        </div>
                        <button id="toggleSoundBtn" class="w-12 h-7 rounded-full bg-sky-500 p-1 transition flex items-center justify-end">
                            <span class="w-5 h-5 rounded-full bg-white shadow"></span>
                        </button>
                    </div>

                    <div class="flex items-center justify-between">
                        <div>
                            <div class="text-sm font-semibold text-white">Tự động đọc phát âm</div>
                            <div class="text-[11px] text-slate-400">Đọc giọng tiếng Anh (en-US) mỗi khi có từ mới</div>
                        </div>
                        <button id="toggleAutoSpeakBtn" class="w-12 h-7 rounded-full bg-sky-500 p-1 transition flex items-center justify-end">
                            <span class="w-5 h-5 rounded-full bg-white shadow"></span>
                        </button>
                    </div>
                </div>

                <button id="applySettingsBtn" class="w-full py-3 rounded-2xl bg-gradient-to-r from-sky-500 to-indigo-600 hover:from-sky-400 hover:to-indigo-500 text-white font-extrabold text-sm shadow-lg shadow-indigo-600/30 transition active:scale-95">
                    Lưu cài đặt & Chơi ván mới
                </button>
            </section>

            <!-- Hướng dẫn cài đặt như App trên điện thoại -->
            <section class="glass-card rounded-3xl p-4 space-y-3">
                <h2 class="text-base font-extrabold text-white flex items-center gap-2">
                    <span>📱</span> Cách cài lên Điện thoại như App
                </h2>
                <p class="text-xs text-slate-300 leading-relaxed">
                    Bạn có thể đưa trò chơi này ra màn hình chính điện thoại để mở toàn màn hình như một ứng dụng thực thụ mà không cần tải qua cửa hàng:
                </p>

                <!-- Android -->
                <div class="bg-slate-900/60 border border-white/10 rounded-2xl p-3">
                    <div class="text-xs font-bold text-emerald-400 mb-1.5 flex items-center gap-1.5">
                        <span>🤖</span> Trên điện thoại Android (Chrome)
                    </div>
                    <ol class="text-xs text-slate-300 space-y-1 list-decimal list-inside leading-relaxed">
                        <li>Mở trang web này bằng trình duyệt <strong>Google Chrome</strong>.</li>
                        <li>Nhấn vào biểu tượng <strong>3 chấm dọc (⋮)</strong> ở góc trên bên phải.</li>
                        <li>Chọn <strong>"Thêm vào màn hình chính"</strong> (Add to Home screen) ➔ Nhấn <strong>Thêm</strong>.</li>
                    </ol>
                </div>

                <!-- iPhone -->
                <div class="bg-slate-900/60 border border-white/10 rounded-2xl p-3">
                    <div class="text-xs font-bold text-sky-400 mb-1.5 flex items-center gap-1.5">
                        <span>🍎</span> Trên iPhone / iPad (Safari)
                    </div>
                    <ol class="text-xs text-slate-300 space-y-1 list-decimal list-inside leading-relaxed">
                        <li>Mở trang web này bằng trình duyệt <strong>Safari</strong>.</li>
                        <li>Nhấn vào nút <strong>Chia sẻ (biểu tượng ô vuông có mũi tên lên)</strong> ở thanh dưới cùng.</li>
                        <li>Cuộn xuống chọn <strong>"Thêm vào MH chính"</strong> (Add to Home Screen) ➔ Nhấn <strong>Thêm</strong>.</li>
                    </ol>
                </div>
            </section>
        </main>

        <!-- ================================================================
             THANH ĐIỀU HƯỚNG DƯỚI ĐÁY (BOTTOM NAVIGATION BAR)
             ================================================================ -->
        <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md z-40 bg-slate-900/95 backdrop-blur-lg border-t border-white/10 px-2 pt-2 pb-[calc(8px+var(--safe-bottom))] grid grid-cols-3 gap-1">
            <button data-tab="game" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-sky-400 bg-sky-500/15 transition">
                <span class="text-xl leading-none mb-1">🎮</span>
                <span class="text-[11px] font-bold">Chơi game</span>
            </button>
            <button data-tab="vocab" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slate-400 hover:text-slate-200 transition relative">
                <span class="text-xl leading-none mb-1">📚</span>
                <span class="text-[11px] font-bold">Sổ từ vựng</span>
                <span id="navVocabDot" class="hidden absolute top-1.5 right-6 w-2 h-2 rounded-full bg-emerald-400"></span>
            </button>
            <button data-tab="settings" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-slate-400 hover:text-slate-200 transition">
                <span class="text-xl leading-none mb-1">⚙️</span>
                <span class="text-[11px] font-bold">Cài đặt / App</span>
            </button>
        </nav>
    </div>

    <!-- ================================================================
         MODAL KẾT THÚC VÁN CHƠI (GAME OVER)
         ================================================================ -->
    <div id="gameOverModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-sm p-4">
        <div class="glass-card rounded-3xl max-w-sm w-full p-6 text-center shadow-2xl border border-slate-600/50 animate-pop">
            <div id="gameOverEmoji" class="text-5xl mb-2">🏁</div>
            <h2 id="gameOverTitle" class="text-xl font-black text-white mb-1">Kết thúc ván chơi!</h2>
            <p id="gameOverReason" class="text-xs text-slate-300 mb-5">Hết thời gian suy nghĩ.</p>

            <div class="grid grid-cols-3 gap-2 mb-5">
                <div class="bg-slate-900/70 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-[10px] text-slate-400">Điểm số</div>
                    <div id="finalScore" class="text-lg font-black text-sky-400 mt-0.5">0</div>
                </div>
                <div class="bg-slate-900/70 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-[10px] text-slate-400">Số từ</div>
                    <div id="finalWordCount" class="text-lg font-black text-amber-400 mt-0.5">0</div>
                </div>
                <div class="bg-slate-900/70 rounded-2xl p-2.5 border border-white/10">
                    <div class="text-[10px] text-slate-400">Từ dài nhất</div>
                    <div id="finalLongestWord" class="text-xs font-black text-emerald-400 mt-1.5 truncate">-</div>
                </div>
            </div>

            <div class="flex flex-col gap-2">
                <button id="playAgainBtn" class="w-full py-3 rounded-2xl bg-gradient-to-r from-sky-500 to-indigo-600 text-white font-extrabold text-sm shadow-lg active:scale-95 transition">
                    🔄 Chơi lại ngay
                </button>
                <button id="reviewVocabAfterGameBtn" class="w-full py-2.5 rounded-2xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-xs active:scale-95 transition">
                    📚 Xem lại Sổ từ vựng
                </button>
            </div>
        </div>
    </div>

    <!-- ================================================================
         MODAL XÁC NHẬN XÓA SỔ TỪ VỰNG (KHÔNG DÙNG confirm())
         ================================================================ -->
    <div id="confirmClearModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-sm p-4">
        <div class="glass-card rounded-3xl max-w-xs w-full p-5 text-center shadow-2xl border border-slate-600/50 animate-pop">
            <div class="text-4xl mb-2">🗑️</div>
            <h3 class="text-base font-extrabold text-white mb-1">Xóa sổ từ vựng?</h3>
            <p class="text-xs text-slate-300 mb-5">Tất cả các từ bạn đã lưu trong sổ từ vựng sẽ bị xóa vĩnh viễn.</p>
            <div class="grid grid-cols-2 gap-2">
                <button id="cancelClearBtn" class="py-2.5 rounded-xl bg-slate-800 text-slate-300 font-bold text-xs active:scale-95">Hủy</button>
                <button id="confirmClearBtn" class="py-2.5 rounded-xl bg-rose-600 text-white font-bold text-xs active:scale-95">Xóa hết</button>
            </div>
        </div>
    </div>

    <script>
        /**
         * ============================================================================
         * 1. TỪ ĐIỂN LỚP 1 (OFFLINE) - HƠN 280 TỪ TIẾNG ANH THÔNG DỤNG TỪ A ĐẾN Z
         * Định dạng: "word|pos|ipa|vi"
         * Giúp tra cứu tức thì không cần mạng, AI phản hồi siêu nhanh & chính xác.
         * ============================================================================
         */
        const OFFLINE_VOCAB_RAW = `
            apple|n|/ˈæp.əl/|quả táo
            ant|n|/ænt/|con kiến
            animal|n|/ˈæn.ɪ.məl/|động vật
            air|n|/eər/|không khí
            arm|n|/ɑːrm/|cánh tay
            art|n|/ɑːrt/|nghệ thuật
            ask|v|/æsk/|hỏi, yêu cầu
            angry|adj|/ˈæŋ.ɡri/|tức giận
            always|adv|/ˈɔːl.weɪz/|luôn luôn
            autumn|n|/ˈɔː.təm/|mùa thu
            airport|n|/ˈeə.pɔːrt/|sân bay
            answer|n|/ˈæn.sər/|câu trả lời
            amazing|adj|/əˈmeɪ.zɪŋ/|tuyệt vời, kinh ngạc
            ball|n|/bɔːl/|quả bóng
            banana|n|/bəˈnæn.ə/|quả chuối
            bear|n|/beər/|con gấu
            bird|n|/bɜːrd/|con chim
            book|n|/bʊk/|quyển sách
            boat|n|/boʊt/|con thuyền
            boy|n|/bɔɪ/|cậu bé
            bread|n|/bred/|bánh mì
            bridge|n|/brɪdʒ/|cây cầu
            bright|adj|/braɪt/|sáng sủa, thông minh
            build|v|/bɪld/|xây dựng
            busy|adj|/ˈbɪz.i/|bận rộn
            butter|n|/ˈbʌt.ər/|bơ
            beautiful|adj|/ˈbjuː.tə.fəl/|xinh đẹp
            cat|n|/kæt/|con mèo
            car|n|/kɑːr/|xe ô tô
            cake|n|/keɪk/|bánh ngọt
            city|n|/ˈsɪt.i/|thành phố
            cloud|n|/klaʊd/|đám mây
            clock|n|/klɒk/|đồng hồ
            chair|n|/tʃeər/|cái ghế
            child|n|/tʃaɪld/|đứa trẻ
            clean|adj|/kliːn/|sạch sẽ
            cold|adj|/koʊld/|lạnh lẽo
            cook|v|/kʊk/|nấu ăn
            coffee|n|/ˈkɒf.i/|cà phê
            color|n|/ˈkʌl.ər/|màu sắc
            computer|n|/kəmˈpjuː.tər/|máy tính
            dog|n|/dɒɡ/|con chó
            day|n|/deɪ/|ban ngày, ngày
            door|n|/dɔːr/|cánh cửa
            duck|n|/dʌk/|con vịt
            desk|n|/desk/|bàn làm việc
            dance|v|/dæns/|nhảy múa
            dark|adj|/dɑːrk/|tối tăm
            dream|n|/driːm/|giấc mơ
            drink|v|/drɪŋk/|uống
            drive|v|/draɪv/|lái xe
            doctor|n|/ˈdɒk.tər/|bác sĩ
            dolphin|n|/ˈdɒl.fɪn/|cá heo
            egg|n|/eɡ/|quả trứng
            ear|n|/ɪər/|cái tai
            eye|n|/aɪ/|đôi mắt
            eat|v|/iːt/|ăn
            earth|n|/ɜːrθ/|trái đất
            east|n|/iːst/|hướng đông
            easy|adj|/ˈiː.zi/|dễ dàng
            elephant|n|/ˈel.ɪ.fənt/|con voi
            energy|n|/ˈen.ər.dʒi/|năng lượng
            enjoy|v|/ɪnˈdʒɔɪ/|tận hưởng, thích thú
            evening|n|/ˈiːv.nɪŋ/|buổi tối
            excited|adj|/ɪkˈsaɪ.tɪd/|hào hứng
            fan|n|/fæn/|cái quạt, người hâm mộ
            fox|n|/fɒks/|con cáo
            frog|n|/frɒɡ/|con ếch
            fish|n|/fɪʃ/|con cá
            fire|n|/faɪər/|ngọn lửa
            flag|n|/flæɡ/|lá cờ
            flower|n|/ˈflaʊ.ər/|bông hoa
            fly|v|/flaɪ/|bay
            food|n|/fuːd/|thức ăn
            forest|n|/ˈfɒr.ɪst/|khu rừng
            friend|n|/frend/|người bạn
            fast|adj|/fæst/|nhanh chóng
            funny|adj|/ˈfʌn.i/|hài hước
            family|n|/ˈfæm.əl.i/|gia đình
            game|n|/ɡeɪm/|trò chơi
            girl|n|/ɡɜːrl/|cô gái
            goat|n|/ɡoʊt/|con dê
            gold|n|/ɡoʊld/|vàng
            good|adj|/ɡʊd/|tốt, giỏi
            green|adj|/ɡriːn/|màu xanh lá
            grass|n|/ɡræs/|bãi cỏ
            grape|n|/ɡreɪp/|quả nho
            gift|n|/ɡɪft/|món quà
            garden|n|/ˈɡɑːr.dən/|khu vườn
            guitar|n|/ɡɪˈtɑːr/|đàn ghi-ta
            grow|v|/ɡroʊ/|phát triển, lớn lên
            hat|n|/hæt/|cái mũ
            hand|n|/hænd/|bàn tay
            head|n|/hed/|cái đầu
            heart|n|/hɑːrt/|trái tim
            home|n|/hoʊm/|ngôi nhà, tổ ấm
            house|n|/haʊs/|ngôi nhà
            horse|n|/hɔːrs/|con ngựa
            happy|adj|/ˈhæp.i/|hạnh phúc, vui vẻ
            help|v|/help/|giúp đỡ
            hope|v|/hoʊp/|hy vọng
            honey|n|/ˈhʌn.i/|mật ong
            holiday|n|/ˈhɒl.ə.deɪ/|kỳ nghỉ lễ
            hungry|adj|/ˈhʌŋ.ɡri/|đói bụng
            ice|n|/aɪs/|nước đá, băng
            ink|n|/ɪŋk/|mực viết
            island|n|/ˈaɪ.lənd/|hòn đảo
            iron|n|/ˈaɪ.ərn/|sắt, bàn là
            idea|n|/aɪˈdɪə/|ý tưởng
            insect|n|/ˈɪn.sekt/|côn trùng
            inside|prep|/ɪnˈsaɪd/|ở bên trong
            invite|v|/ɪnˈvaɪt/|mời
            important|adj|/ɪmˈpɔːr.tənt/|quan trọng
            internet|n|/ˈɪn.tər.net/|mạng internet
            jam|n|/dʒæm/|mứt
            jar|n|/dʒɑːr/|cái lọ, hũ
            jump|v|/dʒʌmp/|nhảy lên
            jacket|n|/ˈdʒæk.ɪt/|áo khoác
            juice|n|/dʒuːs/|nước ép
            jungle|n|/ˈdʒʌŋ.ɡəl/|rừng rậm nhiệt đới
            job|n|/dʒɒb/|công việc
            joy|n|/dʒɔɪ/|niềm vui
            journey|n|/ˈdʒɜːr.ni/|hành trình
            key|n|/kiː/|chìa khóa
            kid|n|/kɪd/|đứa trẻ
            kite|n|/kaɪt/|con diều
            king|n|/kɪŋ/|nhà vua
            kiwi|n|/ˈkiː.wiː/|quả kiwi
            keep|v|/kiːp/|giữ, duy trì
            kind|adj|/kaɪnd/|tốt bụng
            kitchen|n|/ˈkɪtʃ.ən/|nhà bếp
            know|v|/noʊ/|biết
            kangaroo|n|/ˌkæŋ.ɡəˈruː/|chuột túi
            leg|n|/leɡ/|cái chân
            lion|n|/ˈlaɪ.ən/|sư tử
            lamp|n|/læmp/|cái đèn
            leaf|n|/liːf/|chiếc lá
            lemon|n|/ˈlem.ən/|quả chanh vàng
            lake|n|/leɪk/|cái hồ
            light|n|/laɪt/|ánh sáng
            love|v|/lʌv/|yêu thương
            learn|v|/lɜːrn/|học tập
            listen|v|/ˈlɪs.ən/|lắng nghe
            lucky|adj|/ˈlʌk.i/|may mắn
            library|n|/ˈlaɪ.brər.i/|thư viện
            man|n|/mæn/|người đàn ông
            map|n|/mæp/|bản đồ
            moon|n|/muːn/|mặt trăng
            milk|n|/mɪlk/|sữa
            mouse|n|/maʊs/|con chuột
            monkey|n|/ˈmʌŋ.ki/|con khỉ
            mango|n|/ˈmæŋ.ɡoʊ/|quả xoài
            music|n|/ˈmjuː.zɪk/|âm nhạc
            magic|n|/ˈmædʒ.ɪk/|phép thuật
            make|v|/meɪk/|làm, tạo ra
            morning|n|/ˈmɔːr.nɪŋ/|buổi sáng
            mountain|n|/ˈmaʊn.tən/|ngọn núi
            memory|n|/ˈmem.ər.i/|ký ức, trí nhớ
            net|n|/net/|tấm lưới
            nut|n|/nʌt/|hạt cứng
            nose|n|/noʊz/|cái mũi
            nest|n|/nest/|tổ chim
            name|n|/neɪm/|tên gọi
            night|n|/naɪt/|ban đêm
            nature|n|/ˈneɪ.tʃər/|thiên nhiên
            near|prep|/nɪər/|ở gần
            nice|adj|/naɪs/|đẹp, dễ thương
            never|adv|/ˈnev.ər/|không bao giờ
            notebook|n|/ˈnoʊt.bʊk/|quyển vở ghi chép
            owl|n|/aʊl/|con cú mèo
            oil|n|/ɔɪl/|dầu ăn, dầu mỏ
            orange|n|/ˈɒr.ɪndʒ/|quả cam, màu cam
            ocean|n|/ˈoʊ.ʃən/|đại dương
            open|v|/ˈoʊ.pən/|mở ra
            old|adj|/oʊld/|cũ kỹ, già
            onion|n|/ˈʌn.jən/|củ hành tây
            office|n|/ˈɒf.ɪs/|văn phòng
            often|adv|/ˈɒf.ən/|thường xuyên
            outside|adv|/ˌaʊtˈsaɪd/|ở bên ngoài
            pen|n|/pen/|cây bút mực
            pig|n|/pɪɡ/|con lợn
            pear|n|/peər/|quả lê
            peach|n|/piːtʃ/|quả đào
            pizza|n|/ˈpiːt.sə/|bánh pizza
            panda|n|/ˈpæn.də/|gấu trúc
            piano|n|/piˈæn.oʊ/|đàn dương cầm
            paper|n|/ˈpeɪ.pər/|tờ giấy
            park|n|/pɑːrk/|công viên
            party|n|/ˈpɑːr.ti/|bữa tiệc
            peace|n|/piːs/|hòa bình
            play|v|/pleɪ/|chơi đùa
            plant|n|/plænt/|cây cối
            pretty|adj|/ˈprɪt.i/|xinh xắn
            queen|n|/kwiːn/|nữ hoàng
            quiz|n|/kwɪz/|câu đố nhanh
            quick|adj|/kwɪk/|nhanh nhẹn
            quiet|adj|/ˈkwaɪ.ət/|yên tĩnh
            question|n|/ˈkwes.tʃən/|câu hỏi
            quality|n|/ˈkwɒl.ə.ti/|chất lượng
            rat|n|/ræt/|con chuột cống
            run|v|/rʌn/|chạy
            red|adj|/red/|màu đỏ
            rain|n|/reɪn/|cơn mưa
            ring|n|/rɪŋ/|chiếc nhẫn
            rose|n|/roʊz/|hoa hồng
            rock|n|/rɒk/|tảng đá
            road|n|/roʊd/|con đường
            river|n|/ˈrɪv.ər/|dòng sông
            rabbit|n|/ˈræb.ɪt/|con thỏ
            read|v|/riːd/|đọc sách
            rainbow|n|/ˈreɪn.boʊ/|cầu vồng
            robot|n|/ˈroʊ.bɒt/|người máy
            sun|n|/sʌn/|mặt trời
            sea|n|/siː/|biển cả
            sky|n|/skaɪ/|bầu trời
            star|n|/stɑːr/|ngôi sao
            sand|n|/sænd/|cát
            snow|n|/snoʊ/|tuyết
            song|n|/sɒŋ/|bài hát
            smile|v|/smaɪl/|mỉm cười
            snake|n|/sneɪk/|con rắn
            school|n|/skuːl/|trường học
            sugar|n|/ˈʃʊɡ.ər/|đường ngọt
            summer|n|/ˈsʌm.ər/|mùa hè
            sweet|adj|/swiːt/|ngọt ngào
            swim|v|/swɪm/|bơi lội
            strong|adj|/strɒŋ/|mạnh mẽ
            sleep|v|/sliːp/|ngủ
            too|adv|/tuː/|cũng vậy, quá mức
            top|n|/tɒp/|đỉnh, phía trên
            tea|n|/tiː/|trà
            toy|n|/tɔɪ/|đồ chơi
            tree|n|/triː/|cái cây
            train|n|/treɪn/|tàu hỏa
            tiger|n|/ˈtaɪ.ɡər/|con hổ
            table|n|/ˈteɪ.bəl/|cái bàn
            turtle|n|/ˈtɜːr.təl/|con rùa
            tomato|n|/təˈmɑː.toʊ/|quả cà chua
            time|n|/taɪm/|thời gian
            think|v|/θɪŋk/|suy nghĩ
            travel|v|/ˈtræv.əl/|du lịch
            teacher|n|/ˈtiː.tʃər/|giáo viên
            umbrella|n|/ʌmˈbrel.ə/|cái ô, cái dù
            uncle|n|/ˈʌŋ.kəl/|chú, bác, cậu
            under|prep|/ˈʌn.dər/|ở bên dưới
            understand|v|/ˌʌn.dərˈstænd/|hiểu rõ
            useful|adj|/ˈjuːs.fəl/|hữu ích
            unique|adj|/juːˈniːk/|độc đáo
            universe|n|/ˈjuː.nɪ.vɜːrs/|vũ trụ
            van|n|/væn/|xe tải nhỏ
            vase|n|/veɪs/|lọ hoa
            violin|n|/ˌvaɪ.əˈlɪn/|đàn vĩ cầm
            volcano|n|/vɒlˈkeɪ.noʊ/|núi lửa
            vacation|n|/veɪˈkeɪ.ʃən/|kỳ nghỉ
            village|n|/ˈvɪl.ɪdʒ/|ngôi làng
            visit|v|/ˈvɪz.ɪt/|ghé thăm
            voice|n|/vɔɪs/|giọng nói
            vegetable|n|/ˈvedʒ.tə.bəl/|rau củ
            water|n|/ˈwɔː.tər/|nước
            wind|n|/wɪnd/|gió
            wood|n|/wʊd/|gỗ
            wolf|n|/wʊlf/|con sói
            walk|v|/wɔːk/|đi bộ
            watch|v|/wɒtʃ/|xem, đồng hồ đeo tay
            window|n|/ˈwɪn.doʊ/|cửa sổ
            winter|n|/ˈwɪn.tər/|mùa đông
            white|adj|/waɪt/|màu trắng
            whale|n|/weɪl/|cá voi
            world|n|/wɜːrld/|thế giới
            write|v|/raɪt/|viết
            warm|adj|/wɔːrm/|ấm áp
            xray|n|/ˈeks.reɪ/|tia X
            xylophone|n|/ˈzaɪ.lə.foʊn/|đàn mộc cầm
            yak|n|/jæk/|bò Tây Tạng
            yard|n|/jɑːrd/|cái sân
            year|n|/jɪər/|năm
            yellow|adj|/ˈjel.oʊ/|màu vàng
            yes|adv|/jes/|có, vâng
            young|adj|/jʌŋ/|trẻ tuổi
            yogurt|n|/ˈjoʊ.ɡərt/|sữa chua
            zebra|n|/ˈziː.brə/|ngựa vằn
            zero|n|/ˈzɪə.roʊ/|số không
            zoo|n|/zuː/|sở thú
            zone|n|/zoʊn/|khu vực, vùng
            zipper|n|/ˈzɪp.ər/|khóa kéo
        `;

        // Parse từ điển offline vào Map (O(1)) và nhóm theo chữ cái đầu
        const OFFLINE_DICT = new Map();
        const DICT_BY_LETTER = {};
        for (let c = 97; c <= 122; c++) {
            DICT_BY_LETTER[String.fromCharCode(c)] = [];
        }

        OFFLINE_VOCAB_RAW.trim().split('\n').forEach(line => {
            const parts = line.trim().split('|');
            if (parts.length >= 4) {
                const word = parts[0].trim().toLowerCase();
                const pos = parts[1].trim().toLowerCase();
                const ipa = parts[2].trim();
                const vi = parts[3].trim();
                if (!OFFLINE_DICT.has(word)) {
                    OFFLINE_DICT.set(word, { word, pos, ipa, vi });
                    if (DICT_BY_LETTER[word[0]]) {
                        DICT_BY_LETTER[word[0]].push(word);
                    }
                }
            }
        });

        /**
         * Định dạng nhãn Từ loại (Part of Speech) với màu sắc trực quan
         */
        function getPosMeta(posRaw) {
            const p = (posRaw || '').toLowerCase();
            if (p === 'n' || p === 'noun') {
                return { code: 'n', label: 'Danh từ (n)', cls: 'bg-sky-500/20 text-sky-300 border-sky-400/30' };
            }
            if (p === 'v' || p === 'verb') {
                return { code: 'v', label: 'Động từ (v)', cls: 'bg-emerald-500/20 text-emerald-300 border-emerald-400/30' };
            }
            if (p === 'adj' || p === 'adjective') {
                return { code: 'adj', label: 'Tính từ (adj)', cls: 'bg-amber-500/20 text-amber-300 border-amber-400/30' };
            }
            if (p === 'adv' || p === 'adverb') {
                return { code: 'adv', label: 'Trạng từ (adv)', cls: 'bg-purple-500/20 text-purple-300 border-purple-400/30' };
            }
            if (p === 'prep' || p === 'preposition') {
                return { code: 'prep', label: 'Giới từ (prep)', cls: 'bg-rose-500/20 text-rose-300 border-rose-400/30' };
            }
            if (p === 'pron' || p === 'pronoun') {
                return { code: 'other', label: 'Đại từ (pron)', cls: 'bg-pink-500/20 text-pink-300 border-pink-400/30' };
            }
            if (p === 'conj' || p === 'conjunction') {
                return { code: 'other', label: 'Liên từ (conj)', cls: 'bg-teal-500/20 text-teal-300 border-teal-400/30' };
            }
            return { code: 'other', label: posRaw ? `${posRaw}` : 'Từ vựng', cls: 'bg-slate-700/60 text-slate-300 border-slate-500/40' };
        }

        /**
         * ============================================================================
         * 2. ÂM THANH (WEB AUDIO API) & PHÁT ÂM CHUẨN (WEB SPEECH API)
         * ============================================================================
         */
        class SoundManager {
            constructor() {
                this.ctx = null;
                this.muted = false;
            }
            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }
            playTone(freq, type = 'sine', duration = 0.14, offset = 0, vol = 0.1) {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                const now = this.ctx.currentTime + offset;
                osc.type = type;
                osc.frequency.setValueAtTime(freq, now);
                gain.gain.setValueAtTime(vol, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + duration);
            }
            playCorrect() {
                this.playTone(523.25, 'sine', 0.12, 0, 0.1);
                this.playTone(659.25, 'sine', 0.16, 0.08, 0.1);
            }
            playAI() {
                this.playTone(440, 'triangle', 0.11, 0, 0.08);
                this.playTone(554.37, 'triangle', 0.13, 0.07, 0.08);
            }
            playWrong() {
                this.playTone(200, 'sawtooth', 0.15, 0, 0.08);
                this.playTone(150, 'sawtooth', 0.18, 0.09, 0.08);
            }
            playHint() {
                this.playTone(783.99, 'sine', 0.12, 0, 0.09);
                this.playTone(1046.5, 'sine', 0.18, 0.08, 0.09);
            }
            playGameOver() {
                this.playTone(392, 'triangle', 0.16, 0, 0.1);
                this.playTone(349.23, 'triangle', 0.16, 0.14, 0.1);
                this.playTone(261.63, 'triangle', 0.3, 0.28, 0.1);
            }
        }
        const sound = new SoundManager();

        function speakWord(word) {
            if (!('speechSynthesis' in window) || !word) return;
            try {
                window.speechSynthesis.cancel();
                const utter = new SpeechSynthesisUtterance(word);
                utter.lang = 'en-US';
                utter.rate = 0.92;
                window.speechSynthesis.speak(utter);
            } catch (err) {
                // Bỏ qua nếu trình duyệt không hỗ trợ
            }
        }

        /**
         * ============================================================================
         * 3. TRẠNG THÁI TRÒ CHƠI & SỔ TỪ VỰNG (LOCALSTORAGE)
         * ============================================================================
         */
        const state = {
            mode: 'ai',          // 'ai' | '2p'
            difficulty: 'medium',// 'easy' | 'medium' | 'hard'
            timeLimit: 30,       // 15 | 30 | 60 | 0
            autoSpeak: true,

            currentWordObj: null,
            requiredLetter: '',
            usedWords: new Set(),
            history: [],         // [{ word, pos, ipa, vi, player }]

            turn: 'player1',     // 'player1' | 'ai' | 'player2'
            score: 0,
            streak: 0,
            highScore: parseInt(localStorage.getItem('wc_highScore') || '0', 10),
            hintsLeft: 3,

            timeLeft: 30,
            timerInterval: null,
            isGameOver: false,
            isValidating: false,

            vocabFilter: 'all',
            vocabSearch: ''
        };

        // Đọc Sổ từ vựng từ localStorage
        let savedVocab = [];
        try {
            savedVocab = JSON.parse(localStorage.getItem('wc_vocabNotebook') || '[]');
            if (!Array.isArray(savedVocab)) savedVocab = [];
        } catch {
            savedVocab = [];
        }

        function saveToVocabNotebook(entry) {
            if (!entry || !entry.word) return;
            const existsIdx = savedVocab.findIndex(v => v.word === entry.word);
            if (existsIdx !== -1) {
                // Đưa từ mới gặp lên đầu danh sách
                const existing = savedVocab.splice(existsIdx, 1)[0];
                savedVocab.unshift({ ...existing, ...entry });
            } else {
                savedVocab.unshift({
                    word: entry.word,
                    pos: entry.pos || 'n',
                    ipa: entry.ipa || '',
                    vi: entry.vi || 'Chưa có nghĩa tiếng Việt',
                    savedAt: Date.now()
                });
                document.getElementById('navVocabDot').classList.remove('hidden');
            }
            localStorage.setItem('wc_vocabNotebook', JSON.stringify(savedVocab));
        }

        // Tham chiếu DOM
        const el = {
            highScoreDisplay: document.getElementById('highScoreDisplay'),
            quickMuteBtn: document.getElementById('quickMuteBtn'),
            quickMuteIcon: document.getElementById('quickMuteIcon'),

            scoreDisplay: document.getElementById('scoreDisplay'),
            streakDisplay: document.getElementById('streakDisplay'),
            timerDisplay: document.getElementById('timerDisplay'),
            timerBar: document.getElementById('timerBar'),
            modeShortBadge: document.getElementById('modeShortBadge'),

            turnIndicator: document.getElementById('turnIndicator'),
            currentWordDisplay: document.getElementById('currentWordDisplay'),
            speakCurrentBtn: document.getElementById('speakCurrentBtn'),
            currentWordPos: document.getElementById('currentWordPos'),
            currentWordIpa: document.getElementById('currentWordIpa'),
            currentWordVi: document.getElementById('currentWordVi'),
            requiredLetterBadge: document.getElementById('requiredLetterBadge'),

            wordForm: document.getElementById('wordForm'),
            wordInput: document.getElementById('wordInput'),
            submitBtn: document.getElementById('submitBtn'),
            submitBtnText: document.getElementById('submitBtnText'),
            submitSpinner: document.getElementById('submitSpinner'),
            feedbackMsg: document.getElementById('feedbackMsg'),

            hintBtn: document.getElementById('hintBtn'),
            hintCountBadge: document.getElementById('hintCountBadge'),
            giveUpBtn: document.getElementById('giveUpBtn'),
            restartQuickBtn: document.getElementById('restartQuickBtn'),

            historyList: document.getElementById('historyList'),
            wordCountBadge: document.getElementById('wordCountBadge'),

            vocabTotalBadge: document.getElementById('vocabTotalBadge'),
            vocabSearchInput: document.getElementById('vocabSearchInput'),
            vocabList: document.getElementById('vocabList'),
            clearVocabBtn: document.getElementById('clearVocabBtn'),

            aiDifficultyGroup: document.getElementById('aiDifficultyGroup'),
            toggleSoundBtn: document.getElementById('toggleSoundBtn'),
            toggleAutoSpeakBtn: document.getElementById('toggleAutoSpeakBtn'),
            applySettingsBtn: document.getElementById('applySettingsBtn'),

            gameOverModal: document.getElementById('gameOverModal'),
            gameOverEmoji: document.getElementById('gameOverEmoji'),
            gameOverTitle: document.getElementById('gameOverTitle'),
            gameOverReason: document.getElementById('gameOverReason'),
            finalScore: document.getElementById('finalScore'),
            finalWordCount: document.getElementById('finalWordCount'),
            finalLongestWord: document.getElementById('finalLongestWord'),
            playAgainBtn: document.getElementById('playAgainBtn'),
            reviewVocabAfterGameBtn: document.getElementById('reviewVocabAfterGameBtn'),

            confirmClearModal: document.getElementById('confirmClearModal'),
            cancelClearBtn: document.getElementById('cancelClearBtn'),
            confirmClearBtn: document.getElementById('confirmClearBtn')
        };

        /**
         * ============================================================================
         * 4. HỆ THỐNG TỪ ĐIỂN LỚP 2 (ONLINE: FREE DICTIONARY + MYMEMORY TRANSLATE)
         * ============================================================================
         */
        async function lookupWordOnline(word) {
            try {
                // 1. Xác thực từ & lấy từ loại, phiên âm IPA qua Free Dictionary API
                const dictRes = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${encodeURIComponent(word)}`);
                if (!dictRes.ok) {
                    return { valid: false, networkError: false };
                }
                const dictData = await dictRes.json();
                const entry = Array.isArray(dictData) ? dictData[0] : null;
                if (!entry) return { valid: false, networkError: false };

                const posRaw = entry.meanings?.[0]?.partOfSpeech || 'noun';
                let ipa = entry.phonetic || '';
                if (!ipa && Array.isArray(entry.phonetics)) {
                    const found = entry.phonetics.find(p => p.text);
                    if (found) ipa = found.text;
                }

                // 2. Dịch nghĩa Tiếng Việt qua MyMemory Translation API
                let vi = '';
                try {
                    const transRes = await fetch(`https://api.mymemory.translated.net/get?q=${encodeURIComponent(word)}&langpair=en|vi`);
                    if (transRes.ok) {
                        const transData = await transRes.json();
                        const translated = transData?.responseData?.translatedText;
                        if (translated && translated.toLowerCase() !== word.toLowerCase()) {
                            vi = translated;
                        }
                    }
                } catch {
                    // Nếu lỗi dịch thì dự phòng nghĩa tiếng Anh ngắn
                }

                if (!vi) {
                    vi = entry.meanings?.[0]?.definitions?.[0]?.definition || 'Từ tiếng Anh hợp lệ';
                }

                return {
                    valid: true,
                    networkError: false,
                    data: { word, pos: posRaw, ipa: ipa || '', vi }
                };
            } catch (err) {
                return { valid: false, networkError: true };
            }
        }

        /**
         * ============================================================================
         * 5. LOGIC TRÒ CHƠI CHÍNH
         * ============================================================================
         */
        const STARTER_POOL = ['too', 'apple', 'orange', 'music', 'happy', 'world', 'tiger', 'green', 'smile', 'river', 'dream', 'water', 'plant', 'house'];

        function startNewGame() {
            clearInterval(state.timerInterval);

            state.usedWords.clear();
            state.history = [];
            state.score = 0;
            state.streak = 0;
            state.hintsLeft = 3;
            state.isGameOver = false;
            state.isValidating = false;
            state.turn = 'player1';

            const starterKey = STARTER_POOL[Math.floor(Math.random() * STARTER_POOL.length)];
            const starterObj = OFFLINE_DICT.get(starterKey) || { word: 'too', pos: 'adv', ipa: '/tuː/', vi: 'cũng vậy, quá mức' };

            state.currentWordObj = starterObj;
            state.requiredLetter = starterObj.word[starterObj.word.length - 1];
            state.usedWords.add(starterObj.word);
            state.history.push({ ...starterObj, player: 'system' });
            saveToVocabNotebook(starterObj);

            el.gameOverModal.classList.add('hidden');
            el.gameOverModal.classList.remove('flex');

            el.wordInput.value = '';
            el.wordInput.disabled = false;
            setFeedback('', 'neutral');

            updateModeBadge();
            updateStatsUI();
            renderCurrentWordCard();
            renderHistory();
            updateTurnUI();
            startTimer();
        }

        function updateModeBadge() {
            if (state.mode === '2p') {
                el.modeShortBadge.textContent = '2P';
            } else {
                const map = { easy: 'AI Dễ', medium: 'AI TB', hard: 'AI Khó' };
                el.modeShortBadge.textContent = map[state.difficulty];
            }
        }

        function updateStatsUI() {
            el.scoreDisplay.textContent = state.score;
            el.streakDisplay.textContent = state.streak;
            el.highScoreDisplay.textContent = state.highScore;
            el.hintCountBadge.textContent = state.hintsLeft;
            el.hintBtn.disabled = state.hintsLeft <= 0 || state.isGameOver || state.turn === 'ai';
            el.wordCountBadge.textContent = `${state.history.length} từ`;
        }

        function updateTurnUI() {
            if (state.turn === 'player1') {
                const label = state.mode === 'ai' ? 'Lượt của Bạn' : 'Lượt Người chơi 1';
                el.turnIndicator.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-500/20 border border-sky-400/30 text-sky-300 text-xs font-bold';
                el.turnIndicator.innerHTML = `<span class="w-2 h-2 rounded-full bg-sky-400 animate-ping"></span><span>${label}</span>`;
                el.wordInput.disabled = false;
                el.wordInput.placeholder = `Nhập từ bắt đầu bằng "${state.requiredLetter.toUpperCase()}"...`;
            } else if (state.turn === 'player2') {
                el.turnIndicator.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/30 text-emerald-300 text-xs font-bold';
                el.turnIndicator.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span><span>Lượt Người chơi 2</span>`;
                el.wordInput.disabled = false;
                el.wordInput.placeholder = `Người 2 nhập từ bắt đầu bằng "${state.requiredLetter.toUpperCase()}"...`;
            } else {
                el.turnIndicator.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-purple-500/20 border border-purple-400/30 text-purple-300 text-xs font-bold';
                el.turnIndicator.innerHTML = `<span class="w-2 h-2 rounded-full bg-purple-400 animate-pulse"></span><span>Máy đang suy nghĩ...</span>`;
                el.wordInput.disabled = true;
            }
        }

        function renderCurrentWordCard() {
            const obj = state.currentWordObj;
            if (!obj) return;
            const w = obj.word;
            const first = w[0];
            const middle = w.slice(1, -1);
            const last = w[w.length - 1];

            el.currentWordDisplay.innerHTML = `<span class="text-amber-400">${first}</span><span class="text-white">${middle}</span><span class="text-sky-400 underline decoration-sky-400/70 decoration-4 underline-offset-4">${last}</span>`;

            const posMeta = getPosMeta(obj.pos);
            el.currentWordPos.textContent = posMeta.label;
            el.currentWordPos.className = `px-2.5 py-0.5 rounded-lg text-xs font-bold border ${posMeta.cls}`;

            el.currentWordIpa.textContent = obj.ipa || '';
            el.currentWordIpa.style.display = obj.ipa ? 'inline' : 'none';

            el.currentWordVi.textContent = obj.vi || 'Đang cập nhật nghĩa...';
            el.requiredLetterBadge.textContent = state.requiredLetter.toUpperCase();
        }

        function renderHistory() {
            el.historyList.innerHTML = '';
            const reversed = [...state.history].reverse();

            reversed.forEach((item, idx) => {
                const w = item.word;
                const first = w[0];
                const middle = w.slice(1, -1);
                const last = w[w.length - 1];
                const posMeta = getPosMeta(item.pos);

                let playerBadge = 'Khởi đầu';
                let playerCls = 'bg-slate-700 text-slate-300';
                if (item.player === 'player1') {
                    playerBadge = state.mode === 'ai' ? 'Bạn' : 'Người 1';
                    playerCls = 'bg-sky-500/20 text-sky-300';
                } else if (item.player === 'player2') {
                    playerBadge = 'Người 2';
                    playerCls = 'bg-emerald-500/20 text-emerald-300';
                } else if (item.player === 'ai') {
                    playerBadge = '🤖 Máy';
                    playerCls = 'bg-purple-500/20 text-purple-300';
                }

                const card = document.createElement('div');
                card.className = `p-3 rounded-2xl bg-slate-900/65 border border-white/10 ${idx === 0 ? 'animate-pop border-sky-500/30' : ''}`;
                card.innerHTML = `
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <button type="button" data-speak="${w}" class="speak-inline-btn w-7 h-7 shrink-0 rounded-lg bg-slate-800 hover:bg-slate-700 text-sky-300 flex items-center justify-center text-xs active:scale-90">🔊</button>
                            <div class="text-base font-extrabold tracking-wide truncate">
                                <span class="text-amber-400">${first}</span><span class="text-white">${middle}</span><span class="text-sky-400">${last}</span>
                            </div>
                            <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-md border ${posMeta.cls}">${posMeta.code}</span>
                        </div>
                        <span class="text-[10px] font-bold px-2 py-0.5 rounded-full shrink-0 ${playerCls}">${playerBadge}</span>
                    </div>
                    <div class="mt-1 pl-9 flex items-center justify-between gap-2 text-xs">
                        <span class="text-emerald-300 font-medium">${item.vi || ''}</span>
                        ${item.ipa ? `<span class="text-[11px] text-slate-400 font-mono shrink-0">${item.ipa}</span>` : ''}
                    </div>
                `;
                el.historyList.appendChild(card);
            });

            el.historyList.querySelectorAll('.speak-inline-btn').forEach(btn => {
                btn.addEventListener('click', () => speakWord(btn.dataset.speak));
            });
        }

        function setFeedback(msg, type = 'neutral') {
            el.feedbackMsg.textContent = msg;
            el.feedbackMsg.className = 'min-h-[20px] text-xs font-medium px-1 ';
            if (type === 'error') el.feedbackMsg.classList.add('text-rose-400');
            else if (type === 'success') el.feedbackMsg.classList.add('text-emerald-400');
            else if (type === 'hint') el.feedbackMsg.classList.add('text-amber-300');
            else el.feedbackMsg.classList.add('text-slate-400');
        }

        function shakeInput() {
            el.wordInput.classList.remove('animate-shake');
            void el.wordInput.offsetWidth;
            el.wordInput.classList.add('animate-shake');
        }

        /**
         * Đồng hồ đếm ngược
         */
        function startTimer() {
            clearInterval(state.timerInterval);
            if (state.timeLimit === 0) {
                el.timerDisplay.textContent = '∞';
                el.timerDisplay.className = 'text-xl font-black text-white leading-none my-0.5';
                el.timerBar.style.width = '100%';
                return;
            }
            state.timeLeft = state.timeLimit;
            updateTimerUI();

            state.timerInterval = setInterval(() => {
                if (state.isGameOver || state.isValidating || state.turn === 'ai') return;
                state.timeLeft--;
                updateTimerUI();
                if (state.timeLeft <= 0) {
                    clearInterval(state.timerInterval);
                    const reason = state.mode === 'ai'
                        ? 'Bạn đã hết thời gian suy nghĩ!'
                        : (state.turn === 'player1' ? 'Người chơi 1 hết giờ! Người chơi 2 thắng!' : 'Người chơi 2 hết giờ! Người chơi 1 thắng!');
                    endGame(reason, state.mode === '2p' ? '🏆' : '⏰');
                }
            }, 1000);
        }

        function updateTimerUI() {
            el.timerDisplay.textContent = `${state.timeLeft}s`;
            const pct = Math.max(0, (state.timeLeft / state.timeLimit) * 100);
            el.timerBar.style.width = `${pct}%`;

            if (state.timeLeft <= 5) {
                el.timerDisplay.className = 'text-xl font-black text-rose-400 leading-none my-0.5';
                el.timerBar.className = 'h-full bg-rose-500 transition-all duration-300';
            } else if (state.timeLeft <= 10) {
                el.timerDisplay.className = 'text-xl font-black text-amber-400 leading-none my-0.5';
                el.timerBar.className = 'h-full bg-amber-400 transition-all duration-300';
            } else {
                el.timerDisplay.className = 'text-xl font-black text-white leading-none my-0.5';
                el.timerBar.className = 'h-full bg-gradient-to-r from-sky-400 to-indigo-500 transition-all duration-300';
            }
        }

        /**
         * Xử lý gửi từ của người chơi
         */
        async function handleWordSubmit(e) {
            e.preventDefault();
            if (state.isGameOver || state.isValidating || state.turn === 'ai') return;

            const raw = el.wordInput.value.trim().toLowerCase();
            if (!raw) return;

            if (!/^[a-z]+$/.test(raw)) {
                sound.playWrong();
                shakeInput();
                setFeedback('Chỉ nhập chữ cái tiếng Anh (A-Z), không dấu cách.', 'error');
                return;
            }
            if (raw.length < 2) {
                sound.playWrong();
                shakeInput();
                setFeedback('Từ phải có ít nhất 2 chữ cái.', 'error');
                return;
            }
            if (raw[0] !== state.requiredLetter) {
                sound.playWrong();
                shakeInput();
                setFeedback(`Từ phải bắt đầu bằng chữ "${state.requiredLetter.toUpperCase()}"!`, 'error');
                return;
            }
            if (state.usedWords.has(raw)) {
                sound.playWrong();
                shakeInput();
                setFeedback(`Từ "${raw}" đã dùng rồi! Hãy chọn từ khác.`, 'error');
                return;
            }

            // Lớp 1: Kiểm tra từ điển Offline
            if (OFFLINE_DICT.has(raw)) {
                acceptWord(OFFLINE_DICT.get(raw), state.turn);
                return;
            }

            // Lớp 2: Kiểm tra Online (Free Dictionary + MyMemory Translate)
            state.isValidating = true;
            el.submitBtnText.textContent = 'Tra...';
            el.submitSpinner.classList.remove('hidden');
            el.submitBtn.disabled = true;

            const res = await lookupWordOnline(raw);

            state.isValidating = false;
            el.submitBtnText.textContent = 'Gửi';
            el.submitSpinner.classList.add('hidden');
            el.submitBtn.disabled = false;

            if (res.valid) {
                acceptWord(res.data, state.turn);
            } else if (res.networkError) {
                sound.playWrong();
                shakeInput();
                setFeedback('Mất kết nối mạng và từ này không có trong từ điển offline.', 'error');
            } else {
                sound.playWrong();
                shakeInput();
                setFeedback(`"${raw}" không phải là từ tiếng Anh hợp lệ.`, 'error');
            }
        }

        function acceptWord(wordObj, player) {
            state.usedWords.add(wordObj.word);
            state.currentWordObj = wordObj;
            state.requiredLetter = wordObj.word[wordObj.word.length - 1];
            state.history.push({ ...wordObj, player });

            // Lưu tự động vào Sổ từ vựng
            saveToVocabNotebook(wordObj);

            if (player === 'player1' || player === 'player2') {
                sound.playCorrect();
                state.streak++;
                const points = 10 + Math.max(0, wordObj.word.length - 3) * 2 + Math.min(state.streak, 10);
                state.score += points;
                if (state.score > state.highScore) {
                    state.highScore = state.score;
                    localStorage.setItem('wc_highScore', String(state.highScore));
                }
                setFeedback(`Chính xác! +${points} điểm`, 'success');
            } else {
                sound.playAI();
                setFeedback(`Máy nối từ "${wordObj.word}" (${wordObj.vi})`, 'neutral');
            }

            if (state.autoSpeak) {
                speakWord(wordObj.word);
            }

            el.wordInput.value = '';
            renderCurrentWordCard();
            renderHistory();
            updateStatsUI();

            if (state.mode === 'ai') {
                if (player === 'player1') {
                    state.turn = 'ai';
                    updateTurnUI();
                    updateStatsUI();
                    setTimeout(aiMakeMove, 850 + Math.random() * 450);
                } else {
                    state.turn = 'player1';
                    updateTurnUI();
                    updateStatsUI();
                    startTimer();
                    el.wordInput.focus();
                }
            } else {
                state.turn = player === 'player1' ? 'player2' : 'player1';
                updateTurnUI();
                updateStatsUI();
                startTimer();
                el.wordInput.focus();
            }
        }

        function aiMakeMove() {
            if (state.isGameOver) return;
            const candidates = (DICT_BY_LETTER[state.requiredLetter] || []).filter(w => !state.usedWords.has(w));
            if (candidates.length === 0) {
                endGame('Máy đã cạn từ! Bạn chiến thắng xuất sắc!', '🎉');
                return;
            }

            let chosen = '';
            if (state.difficulty === 'easy') {
                const shortW = candidates.filter(w => w.length <= 5);
                const pool = shortW.length ? shortW : candidates;
                chosen = pool[Math.floor(Math.random() * pool.length)];
            } else if (state.difficulty === 'medium') {
                chosen = candidates[Math.floor(Math.random() * candidates.length)];
            } else {
                const tricky = new Set(['x', 'y', 'z', 'k', 'w', 'q', 'j', 'v']);
                const hardW = candidates.filter(w => tricky.has(w[w.length - 1]) || w.length >= 6);
                const pool = hardW.length ? hardW : candidates;
                chosen = pool[Math.floor(Math.random() * pool.length)];
            }

            acceptWord(OFFLINE_DICT.get(chosen), 'ai');
        }

        function useHint() {
            if (state.isGameOver || state.hintsLeft <= 0 || state.turn === 'ai') return;
            const candidates = (DICT_BY_LETTER[state.requiredLetter] || []).filter(w => !state.usedWords.has(w));
            if (!candidates.length) {
                setFeedback('Không còn từ gợi ý nào trong từ điển offline!', 'error');
                return;
            }
            const pick = OFFLINE_DICT.get(candidates[Math.floor(Math.random() * candidates.length)]);
            state.hintsLeft--;
            sound.playHint();
            updateStatsUI();

            el.wordInput.value = pick.word;
            el.wordInput.focus();
            setFeedback(`💡 Gợi ý: "${pick.word}" (${pick.vi}) — Nhấn Gửi để dùng`, 'hint');
        }

        function endGame(reason, emoji = '🏁') {
            state.isGameOver = true;
            clearInterval(state.timerInterval);
            el.wordInput.disabled = true;
            sound.playGameOver();

            let longest = '-';
            state.history.forEach(item => {
                if (longest === '-' || item.word.length > longest.length) longest = item.word;
            });

            el.gameOverEmoji.textContent = emoji;
            el.gameOverTitle.textContent = (emoji === '🎉' || emoji === '🏆') ? 'Chiến thắng!' : 'Kết thúc ván chơi!';
            el.gameOverReason.textContent = reason;
            el.finalScore.textContent = state.score;
            el.finalWordCount.textContent = state.history.length;
            el.finalLongestWord.textContent = longest;

            el.gameOverModal.classList.remove('hidden');
            el.gameOverModal.classList.add('flex');
        }

        /**
         * ============================================================================
         * 6. RENDER SỔ TỪ VỰNG (TAB 2)
         * ============================================================================
         */
        function renderVocabNotebook() {
            el.vocabTotalBadge.textContent = `${savedVocab.length} từ`;
            el.vocabList.innerHTML = '';

            const query = state.vocabSearch.trim().toLowerCase();
            const filtered = savedVocab.filter(item => {
                const posCode = getPosMeta(item.pos).code;
                const matchPos = state.vocabFilter === 'all' || posCode === state.vocabFilter;
                const matchQuery = !query || item.word.toLowerCase().includes(query) || (item.vi || '').toLowerCase().includes(query);
                return matchPos && matchQuery;
            });

            if (filtered.length === 0) {
                el.vocabList.innerHTML = `
                    <div class="glass-card rounded-3xl p-8 text-center text-slate-400">
                        <div class="text-4xl mb-2">📖</div>
                        <p class="text-sm font-semibold text-slate-300">Chưa có từ vựng nào khớp</p>
                        <p class="text-xs mt-1">Hãy chơi game để tự động tích lũy từ mới nhé!</p>
                    </div>
                `;
                return;
            }

            filtered.forEach(item => {
                const posMeta = getPosMeta(item.pos);
                const card = document.createElement('div');
                card.className = 'glass-card rounded-2xl p-3.5 flex items-center justify-between gap-3';
                card.innerHTML = `
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center gap-2 flex-wrap">
                            <span class="text-base font-extrabold text-white">${item.word}</span>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded-md border ${posMeta.cls}">${posMeta.label}</span>
                            ${item.ipa ? `<span class="text-xs text-slate-400 font-mono">${item.ipa}</span>` : ''}
                        </div>
                        <p class="text-sm text-emerald-300 font-medium mt-1">${item.vi || ''}</p>
                    </div>
                    <button type="button" data-speak="${item.word}" class="vocab-speak-btn w-10 h-10 shrink-0 rounded-xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/30 text-sky-300 flex items-center justify-center text-base active:scale-90 transition">
                        🔊
                    </button>
                `;
                el.vocabList.appendChild(card);
            });

            el.vocabList.querySelectorAll('.vocab-speak-btn').forEach(btn => {
                btn.addEventListener('click', () => speakWord(btn.dataset.speak));
            });
        }

        /**
         * ============================================================================
         * 7. ĐIỀU HƯỚNG TAB (BOTTOM NAVIGATION) & CÀI ĐẶT
         * ============================================================================
         */
        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(elTab => {
                elTab.classList.add('hidden');
            });
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                const active = btn.dataset.tab === tabName;
                btn.className = `nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition relative ${
                    active ? 'text-sky-400 bg-sky-500/15' : 'text-slate-400 hover:text-slate-200'
                }`;
            });

            if (tabName === 'vocab') {
                document.getElementById('navVocabDot').classList.add('hidden');
                renderVocabNotebook();
            } else if (tabName === 'settings') {
                syncSettingsUI();
            }
        }

        document.querySelectorAll('.nav-btn').forEach(btn => {
            btn.addEventListener('click', () => switchTab(btn.dataset.tab));
        });

        // Biến tạm cho tab cài đặt
        let tempMode = state.mode;
        let tempDiff = state.difficulty;
        let tempTime = state.timeLimit;

        function syncSettingsUI() {
            document.querySelectorAll('.mode-option').forEach(btn => {
                const active = btn.dataset.mode === tempMode;
                btn.className = `mode-option py-2.5 px-3 rounded-2xl border-2 font-bold text-xs transition ${
                    active ? 'border-sky-400 bg-sky-500/20 text-white' : 'border-slate-700 bg-slate-800/60 text-slate-300'
                }`;
            });
            el.aiDifficultyGroup.style.display = tempMode === 'ai' ? 'block' : 'none';

            document.querySelectorAll('.diff-option').forEach(btn => {
                const active = btn.dataset.diff === tempDiff;
                btn.className = `diff-option py-2 rounded-xl border-2 font-semibold text-xs transition ${
                    active ? 'border-indigo-400 bg-indigo-500/20 text-white' : 'border-slate-700 bg-slate-800/60 text-slate-300'
                }`;
            });

            document.querySelectorAll('.time-option').forEach(btn => {
                const active = parseInt(btn.dataset.time, 10) === tempTime;
                btn.className = `time-option py-2 rounded-xl border-2 font-semibold text-xs transition ${
                    active ? 'border-emerald-400 bg-emerald-500/20 text-white' : 'border-slate-700 bg-slate-800/60 text-slate-300'
                }`;
            });

            updateToggleVisual(el.toggleSoundBtn, !sound.muted);
            updateToggleVisual(el.toggleAutoSpeakBtn, state.autoSpeak);
        }

        function updateToggleVisual(btn, isOn) {
            btn.className = `w-12 h-7 rounded-full p-1 transition flex items-center ${isOn ? 'bg-sky-500 justify-end' : 'bg-slate-700 justify-start'}`;
        }

        // Gán sự kiện cài đặt
        document.querySelectorAll('.mode-option').forEach(btn => {
            btn.addEventListener('click', () => { tempMode = btn.dataset.mode; syncSettingsUI(); });
        });
        document.querySelectorAll('.diff-option').forEach(btn => {
            btn.addEventListener('click', () => { tempDiff = btn.dataset.diff; syncSettingsUI(); });
        });
        document.querySelectorAll('.time-option').forEach(btn => {
            btn.addEventListener('click', () => { tempTime = parseInt(btn.dataset.time, 10); syncSettingsUI(); });
        });

        el.toggleSoundBtn.addEventListener('click', () => {
            sound.muted = !sound.muted;
            el.quickMuteIcon.textContent = sound.muted ? '🔇' : '🔊';
            syncSettingsUI();
        });

        el.quickMuteBtn.addEventListener('click', () => {
            sound.muted = !sound.muted;
            el.quickMuteIcon.textContent = sound.muted ? '🔇' : '🔊';
            updateToggleVisual(el.toggleSoundBtn, !sound.muted);
        });

        el.toggleAutoSpeakBtn.addEventListener('click', () => {
            state.autoSpeak = !state.autoSpeak;
            syncSettingsUI();
        });

        el.applySettingsBtn.addEventListener('click', () => {
            state.mode = tempMode;
            state.difficulty = tempDiff;
            state.timeLimit = tempTime;
            switchTab('game');
            startNewGame();
        });

        // Sự kiện Sổ từ vựng
        el.vocabSearchInput.addEventListener('input', (e) => {
            state.vocabSearch = e.target.value;
            renderVocabNotebook();
        });

        document.querySelectorAll('.pos-filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                state.vocabFilter = btn.dataset.pos;
                document.querySelectorAll('.pos-filter-btn').forEach(b => {
                    const active = b.dataset.pos === state.vocabFilter;
                    b.className = `pos-filter-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold transition ${
                        active ? 'bg-sky-500 text-white' : 'bg-slate-800 text-slate-300'
                    }`;
                });
                renderVocabNotebook();
            });
        });

        el.clearVocabBtn.addEventListener('click', () => {
            el.confirmClearModal.classList.remove('hidden');
            el.confirmClearModal.classList.add('flex');
        });
        el.cancelClearBtn.addEventListener('click', () => {
            el.confirmClearModal.classList.add('hidden');
            el.confirmClearModal.classList.remove('flex');
        });
        el.confirmClearBtn.addEventListener('click', () => {
            savedVocab = [];
            localStorage.removeItem('wc_vocabNotebook');
            el.confirmClearModal.classList.add('hidden');
            el.confirmClearModal.classList.remove('flex');
            renderVocabNotebook();
        });

        // Sự kiện Gameplay
        el.wordForm.addEventListener('submit', handleWordSubmit);
        el.hintBtn.addEventListener('click', useHint);
        el.restartQuickBtn.addEventListener('click', startNewGame);
        el.playAgainBtn.addEventListener('click', startNewGame);
        el.speakCurrentBtn.addEventListener('click', () => {
            if (state.currentWordObj) speakWord(state.currentWordObj.word);
        });
        el.giveUpBtn.addEventListener('click', () => {
            if (!state.isGameOver) endGame('Bạn đã kết thúc ván chơi.', '🏳️');
        });
        el.reviewVocabAfterGameBtn.addEventListener('click', () => {
            el.gameOverModal.classList.add('hidden');
            el.gameOverModal.classList.remove('flex');
            switchTab('vocab');
        });

        // Khởi chạy ứng dụng
        window.onload = () => {
            syncSettingsUI();
            startNewGame();
        };
    </script>
</body>
</html>