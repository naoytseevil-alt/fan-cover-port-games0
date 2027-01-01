<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Спасибо, что скачали обложку!</title>
    <!-- Подключение Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Подключение шрифта Inter с поддержкой кириллицы -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        // Настройка конфигурации Tailwind
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    animation: {
                        'fade-in-up': 'fadeInUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                        'scale-in': 'scaleIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) 0.2s forwards',
                        'draw-check': 'drawCheck 0.6s ease-out 0.5s forwards',
                    },
                    keyframes: {
                        fadeInUp: {
                            '0%': { opacity: '0', transform: 'translateY(24px)' },
                            '100%': { opacity: '1', transform: 'translateY(0)' },
                        },
                        scaleIn: {
                            '0%': { opacity: '0', transform: 'scale(0.5)' },
                            '100%': { opacity: '1', transform: 'scale(1)' },
                        },
                        drawCheck: {
                            '0%': { strokeDashoffset: '48' },
                            '100%': { strokeDashoffset: '0' },
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="font-sans antialiased min-h-screen flex items-center justify-center p-4 sm:p-6 bg-gradient-to-br from-indigo-50 via-white to-purple-50 text-slate-800 selection:bg-indigo-100 selection:text-indigo-700 overflow-hidden relative">

    <!-- Декоративные размытые пятна на фоне для глубины -->
    <div class="absolute top-1/4 -left-20 w-72 h-72 bg-purple-200/40 rounded-full mix-blend-multiply filter blur-3xl opacity-70 pointer-events-none"></div>
    <div class="absolute bottom-1/4 -right-20 w-80 h-80 bg-indigo-200/40 rounded-full mix-blend-multiply filter blur-3xl opacity-70 pointer-events-none"></div>

    <!-- Главная карточка по центру экрана -->
    <main class="relative w-full max-w-md bg-white/80 backdrop-blur-xl rounded-3xl shadow-[0_20px_60px_-15px_rgba(0,0,0,0.07)] border border-white/60 p-8 sm:p-10 text-center opacity-0 animate-fade-in-up">
        
        <!-- Иконка успешного скачивания (галочка) -->
        <div class="mx-auto mb-6 w-20 h-20 rounded-full bg-emerald-50 border border-emerald-100 flex items-center justify-center opacity-0 animate-scale-in shadow-sm">
            <svg class="w-10 h-10 text-emerald-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <!-- Путь галочки с анимацией прорисовки -->
                <polyline points="20 6 9 17 4 12" style="stroke-dasharray: 48; stroke-dashoffset: 48;" class="animate-draw-check"></polyline>
            </svg>
        </div>

        <!-- Заголовок -->
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-slate-900 mb-3 leading-tight">
            Спасибо, что скачали обложку
        </h1>

        <!-- Подпись / описание -->
        <p class="text-slate-500 text-sm sm:text-base leading-relaxed mb-8">
            Надеемся, она вам понравится и пригодится в вашем проекте! Если файл не начал загружаться автоматически, нажмите кнопку ниже.
        </p>

        <!-- Кнопки действий -->
        <div class="flex flex-col sm:flex-row gap-3 justify-center">
            <!-- Кнопка «Скачать ещё раз» -->
            <button 
                id="downloadBtn"
                onclick="handleDownload()"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl bg-slate-900 text-white text-sm font-medium shadow-md shadow-slate-900/10 hover:bg-slate-800 hover:shadow-lg hover:-translate-y-0.5 active:translate-y-0 transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
            >
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                    <polyline points="7 10 12 15 17 10"></polyline>
                    <line x1="12" y1="15" x2="12" y2="3"></line>
                </svg>
                <span>Скачать ещё раз</span>
            </button>

            <!-- Кнопка «Вернуться назад» -->
            <button 
                onclick="handleGoBack()"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl bg-white text-slate-700 text-sm font-medium border border-slate-200 hover:bg-slate-50 hover:border-slate-300 hover:-translate-y-0.5 active:translate-y-0 transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-slate-200 focus:ring-offset-2"
            >
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="19" y1="12" x2="5" y2="12"></line>
                    <polyline points="12 19 5 12 12 5"></polyline>
                </svg>
                <span>Вернуться назад</span>
            </button>
        </div>
    </main>

    <!-- Ненавязчивое всплывающее уведомление (вместо alert) -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-slate-900/95 backdrop-blur-md text-white text-sm font-medium px-5 py-3 rounded-2xl shadow-xl flex items-center gap-2.5 opacity-0 pointer-events-none translate-y-4 transition-all duration-300 z-50">
        <svg class="w-4 h-4 text-emerald-400 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
        <span id="toastText">Загрузка началась снова</span>
    </div>

    <script>
        let toastTimeout;

        // Функция для показа аккуратного уведомления
        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastText = document.getElementById('toastText');
            
            toastText.textContent = message;
            toast.classList.remove('opacity-0', 'pointer-events-none', 'translate-y-4');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('opacity-0', 'pointer-events-none', 'translate-y-4');
                toast.classList.remove('opacity-100', 'translate-y-0');
            }, 3000);
        }

        // Обработка повторного скачивания
        function handleDownload() {
            showToast('Повторная загрузка обложки началась!');
            // Здесь можно указать реальную ссылку на файл, например:
            // window.location.href = 'cover.zip';
        }

        // Обработка кнопки «Вернуться назад»
        function handleGoBack() {
            if (window.history.length > 1) {
                window.history.back();
            } else {
                showToast('Возврат на предыдущую страницу...');
            }
        }
    </script>
</body>
</html>
