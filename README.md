[index.html](https://github.com/user-attachments/files/36999747/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>강릉 여행 플래너 | 우리만의 강릉 커플 여행</title>
    
    <!-- Pretendard Font -->
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Pretendard Variable"', 'Pretendard', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
                    },
                    colors: {
                        ocean: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                        },
                        sand: {
                            50: '#faf9f6',
                            100: '#f4f1ea',
                            200: '#e8e2d5',
                        }
                    }
                }
            }
        }
    </script>

    <!-- Leaflet CSS & JS (Interactive Map) -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body {
            background-color: #faf9f6;
            color: #1e293b;
            -webkit-font-smoothing: antialiased;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        /* Map container height */
        #map {
            width: 100%;
            height: 100%;
            z-index: 10;
        }

        /* Custom Leaflet Marker */
        .custom-pin {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 30px;
            height: 30px;
            border-radius: 50% 50% 50% 0;
            transform: rotate(-45deg);
            color: white;
            font-weight: 700;
            font-size: 13px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.25);
            border: 2.5px solid white;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .custom-pin span {
            transform: rotate(45deg);
            display: block;
        }
        .custom-pin.active {
            transform: rotate(-45deg) scale(1.25);
            box-shadow: 0 0 0 4px rgba(14, 165, 233, 0.35), 0 6px 14px rgba(0,0,0,0.3);
            z-index: 999 !important;
        }
        .hotel-pin {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: linear-gradient(135deg, #6366f1, #8b5cf6);
            color: white;
            font-size: 16px;
            border: 3px solid white;
            box-shadow: 0 6px 16px rgba(99, 102, 241, 0.45);
        }

        /* Highlight animation for card */
        @keyframes cardPulse {
            0% { box-shadow: 0 0 0 0 rgba(14, 165, 233, 0.4); }
            70% { box-shadow: 0 0 0 8px rgba(14, 165, 233, 0); }
            100% { box-shadow: 0 0 0 0 rgba(14, 165, 233, 0); }
        }
        .card-highlight {
            border-color: #0ea5e9 !important;
            background-color: #f0f9ff !important;
            animation: cardPulse 1.2s ease-out;
        }

        /* Leaflet popup styling */
        .leaflet-popup-content-wrapper {
            border-radius: 14px;
            padding: 4px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.12);
        }
        .leaflet-popup-content {
            margin: 10px 12px;
            font-family: "Pretendard Variable", sans-serif;
        }
    </style>
</head>
<body class="h-[100dvh] flex flex-col overflow-hidden overflow-x-hidden">

    <!-- ==================== ROOM CODE LOCK OVERLAY ==================== -->
    <div id="roomLockOverlay" class="fixed inset-0 z-[2000] bg-gradient-to-br from-sky-50 via-white to-indigo-50 flex items-center justify-center p-5">
        <div class="w-full max-w-sm bg-white rounded-3xl shadow-2xl border border-slate-200/80 p-6 text-center space-y-5">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-gradient-to-br from-ocean-500 to-cyan-400 flex items-center justify-center text-white shadow-md">
                <i data-lucide="lock" class="w-7 h-7"></i>
            </div>
            <div>
                <h2 class="text-xl font-bold text-slate-800">강릉 여행 플래너</h2>
                <p class="text-xs text-slate-500 mt-1.5 leading-relaxed">
                    소영 & 경준 전용 플래너입니다.<br>
                    입장하려면 초대 코드를 입력해 주세요.
                </p>
            </div>
            <form onsubmit="unlockRoom(event)" class="space-y-3">
                <input id="lockCodeInput" type="text" autocomplete="off" placeholder="초대 코드 입력"
                    class="w-full text-center font-mono uppercase tracking-wider text-sm rounded-xl border border-slate-200 px-4 py-3 focus:ring-2 focus:ring-ocean-500 focus:border-ocean-500 outline-none bg-slate-50">
                <p id="lockErrorMsg" class="hidden text-xs font-semibold text-rose-500">초대 코드가 일치하지 않습니다. 다시 확인해 주세요!</p>
                <button type="submit" class="w-full py-3 rounded-xl bg-ocean-500 hover:bg-ocean-600 active:scale-[0.99] text-white font-bold text-sm shadow-sm transition">
                    플래너 입장하기
                </button>
            </form>
            <p class="text-[11px] text-slate-400">우리 둘만 아는 초대 코드로 안전하게 열람할 수 있어요.</p>
        </div>
    </div>

    <!-- ==================== HEADER ==================== -->
    <header class="bg-white border-b border-slate-200/80 px-3 sm:px-4 py-2.5 sm:py-3 flex items-center justify-between gap-2 shrink-0 z-30 shadow-sm">
        <div class="flex items-center gap-2 min-w-0">
            <div class="w-8 h-8 rounded-xl bg-gradient-to-br from-ocean-500 to-cyan-400 flex items-center justify-center text-white shrink-0 shadow-sm">
                <i data-lucide="compass" class="w-4 h-4"></i>
            </div>
            <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                    <h1 class="font-bold text-slate-800 text-sm sm:text-base truncate">강릉 여행 플래너</h1>
                    <span class="hidden sm:inline text-[10px] font-bold px-2 py-0.5 rounded-full bg-sky-100 text-sky-700">1/6~1/8</span>
                </div>
                <div class="flex items-center gap-1.5 text-[10px] text-slate-500">
                    <span id="syncStatusDot" class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                    <span id="syncStatusText" class="truncate">로컬 자동 저장 중</span>
                </div>
            </div>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
            <button onclick="openShareModal()" class="flex items-center gap-1 px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-medium transition">
                <i data-lucide="users" class="w-3.5 h-3.5 text-ocean-600"></i>
                <span class="hidden md:inline">공유</span>
            </button>
            <button onclick="openImportModal()" class="flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200/80 text-xs sm:text-sm font-medium transition">
                <i data-lucide="file-input" class="w-4 h-4"></i>
                <span class="hidden sm:inline">예약 불러오기</span>
            </button>
            <button onclick="openItemModal()" class="flex items-center gap-1 px-3 py-1.5 rounded-lg bg-ocean-500 hover:bg-ocean-600 text-white text-xs sm:text-sm font-semibold shadow-sm transition">
                <i data-lucide="plus" class="w-4 h-4"></i>
                <span>일정 추가</span>
            </button>
        </div>
    </header>

    <!-- ==================== MOBILE VIEW TOGGLE ==================== -->
    <div class="lg:hidden bg-white border-b border-slate-200 px-3 py-2 flex items-center justify-center gap-2 shrink-0 z-20">
        <button id="mobileTabList" onclick="setMobileView('list')" class="flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-ocean-500 text-white shadow-sm transition flex items-center justify-center gap-1.5">
            <i data-lucide="list" class="w-4 h-4"></i> 일정·체크리스트
        </button>
        <button id="mobileTabMap" onclick="setMobileView('map')" class="flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-600 transition flex items-center justify-center gap-1.5">
            <i data-lucide="map" class="w-4 h-4"></i> 지도 보기
        </button>
    </div>

    <!-- ==================== MAIN SPLIT LAYOUT ==================== -->
    <main class="flex-1 flex overflow-hidden relative">
        <!-- LEFT PANEL: Itinerary / Checklist / Budget -->
        <section id="leftPanel" class="w-full lg:w-[460px] xl:w-[500px] h-full flex flex-col bg-sand-50 border-r border-slate-200/80 shrink-0 overflow-hidden">
            <!-- Primary Panel Tabs (일정표 / 여행 체크리스트) -->
            <div class="px-4 pt-3 pb-2 bg-white border-b border-slate-200/70 shrink-0">
                <div class="flex items-center gap-2">
                    <div class="flex-1 grid grid-cols-2 p-1 bg-slate-100 rounded-xl">
                        <button id="tabBtnItinerary" onclick="switchMainTab('itinerary')" class="py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-ocean-600 shadow-sm transition flex items-center justify-center gap-1.5">
                            <i data-lucide="calendar-days" class="w-4 h-4"></i> 일정표 & 동선
                        </button>
                        <button id="tabBtnChecklist" onclick="switchMainTab('checklist')" class="py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-500 hover:text-slate-700 transition flex items-center justify-center gap-1.5">
                            <i data-lucide="check-square" class="w-4 h-4"></i> 여행 체크리스트
                        </button>
                    </div>
                    <!-- Subtle/Hidden Budget & Settlement Button -->
                    <button id="tabBtnBudget" onclick="switchMainTab('budget')" class="hidden shrink-0 px-2.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200/80 text-slate-500 hover:text-slate-700 text-[11px] font-semibold transition flex items-center gap-1" title="경비 & 정산 (관리자 전용)">
                        <i data-lucide="wallet" class="w-3.5 h-3.5"></i>
                        <span class="hidden sm:inline">경비</span>
                    </button>
                </div>
            </div>

            <!-- ---------- TAB 1: ITINERARY ---------- -->
            <div id="itineraryView" class="flex-1 overflow-y-auto pb-20">
                <!-- D-Day & 1월 강릉 날씨 배너 -->
                <div class="mx-4 mt-3 px-3.5 py-2.5 rounded-2xl bg-gradient-to-r from-sky-500 to-cyan-500 text-white shadow-sm flex items-center justify-between gap-2">
                    <div class="flex items-center gap-2 min-w-0">
                        <span id="ddayBadge" class="text-[11px] font-extrabold bg-white/25 backdrop-blur-xs px-2 py-0.5 rounded-full shrink-0">D-7</span>
                        <span class="text-xs font-semibold truncate">2027.01.06(수) 강릉 출발!</span>
                    </div>
                    <div class="flex items-center gap-1.5 text-[11px] font-medium shrink-0 bg-white/15 px-2 py-0.5 rounded-full">
                        <i data-lucide="snowflake" class="w-3.5 h-3.5"></i>
                        <span>-3°~5° · 대관령 강풍 주의</span>
                    </div>
                </div>

                <!-- Confirmed Accommodation Banner (Scrolls naturally with content) -->
                <div class="mx-4 mt-2.5 bg-gradient-to-br from-indigo-50 via-purple-50 to-white border border-indigo-200/80 rounded-2xl p-3 shadow-xs">
                    <div class="flex items-start justify-between gap-2">
                        <div class="min-w-0">
                            <div class="flex items-center gap-1.5 flex-wrap">
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-indigo-600 text-white">확정 숙소</span>
                                <span class="text-[10px] font-bold text-amber-600">★ 9.5</span>
                                <span class="text-[10px] font-semibold text-indigo-700">2박 3일</span>
                            </div>
                            <h3 class="font-bold text-slate-800 text-sm mt-1 truncate">강릉 란타나 호텔 강릉역점</h3>
                            <p class="text-[11px] text-slate-500 mt-0.5 truncate">강원 강릉시 옥천로 72-7 · 강릉역/중앙시장 도보 5분</p>
                            <p class="text-[10px] text-indigo-700 mt-1">체크인 1/6(수) 15:00 · 체크아웃 1/8(금) 12:00</p>
                        </div>
                        <button type="button" onclick="focusHotelOnMap()" class="shrink-0 w-9 h-9 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white flex items-center justify-center shadow-sm transition" title="지도에서 숙소 보기">
                            <i data-lucide="bed-double" class="w-4 h-4"></i>
                        </button>
                    </div>
                    <div class="flex items-center gap-1.5 mt-2.5 pt-2 border-t border-indigo-100/80 flex-wrap">
                        <a href="https://www.yeogi.com/share?type=domestic&productId=50383&checkIn=2027-01-06&checkOut=2027-01-08&personal=2&categoryId=1" target="_blank" rel="noopener noreferrer" class="text-[11px] font-semibold px-2 py-1 rounded-lg bg-rose-500 hover:bg-rose-600 text-white transition flex items-center gap-1">
                            <i data-lucide="external-link" class="w-3 h-3"></i> 여기어때
                        </a>
                        <a href="https://map.naver.com/p/search/%EA%B0%95%EB%A6%89%20%EB%9E%80%ED%83%80%EB%82%98%20%ED%98%B8%ED%85%94%20%EA%B0%95%EB%A6%89%EC%97%AD%EC%A0%90" target="_blank" rel="noopener noreferrer" class="text-[11px] font-semibold px-2 py-1 rounded-lg bg-[#03C75A] hover:bg-[#02b350] text-white transition">
                            네이버지도
                        </a>
                        <a href="https://map.kakao.com/link/search/%EA%B0%95%EB%A6%89%20%EB%9E%80%ED%83%80%EB%82%98%20%ED%98%B8%ED%85%94%20%EA%B0%95%EB%A6%89%EC%97%AD%EC%A0%90" target="_blank" rel="noopener noreferrer" class="text-[11px] font-semibold px-2 py-1 rounded-lg bg-[#FEE500] hover:bg-[#f2da00] text-slate-900 transition">
                            카카오맵
                        </a>
                        <span class="text-[10px] text-slate-400 ml-auto">주차 약 12대 가능</span>
                    </div>
                </div>

                <!-- Overall Checklist Progress (Scrolls naturally with content) -->
                <div class="mx-4 mt-2 px-3 py-2 rounded-xl bg-white border border-slate-200/80">
                    <div class="flex items-center justify-between text-[11px] font-semibold text-slate-600 mb-1">
                        <span class="flex items-center gap-1"><i data-lucide="check-square" class="w-3.5 h-3.5 text-emerald-500"></i> 전체 여행 체크리스트</span>
                        <span id="overallProgressText" class="text-emerald-600">0/0 완료 (0%)</span>
                    </div>
                    <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden">
                        <div id="overallProgressBar" class="h-full bg-emerald-500 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Day Tabs & Transport Mode Toggle (Compact sticky bar) -->
                <div class="sticky top-0 z-10 px-4 py-2 mt-2 bg-white/95 backdrop-blur-sm border-y border-slate-200/70 flex items-center justify-between gap-2">
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar" id="dayTabsContainer">
                        <!-- Rendered by JS -->
                    </div>
                    <button id="transportToggle" onclick="toggleTransportMode()" class="shrink-0 flex items-center gap-1 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 transition" title="이동 수단 변경">
                        <i data-lucide="car" class="w-3.5 h-3.5 text-ocean-600"></i>
                        <span id="transportModeLabel">자동차</span>
                    </button>
                </div>

                <!-- Day Summary Bar (Total Distance / Time / Cost) -->
                <div id="daySummaryBar" class="mx-4 mt-2.5 px-3.5 py-2.5 rounded-xl bg-white border border-slate-200/80 shadow-sm flex items-center justify-between text-xs">
                    <!-- Rendered by JS -->
                </div>

                <!-- Timeline Cards List -->
                <div id="itineraryList" class="px-4 py-3 space-y-2">
                    <!-- Rendered by JS -->
                </div>

                <!-- 자차 여행 주차 · 비상 메모 카드 -->
                <div class="mx-4 mt-1 mb-4 bg-white border border-slate-200/80 rounded-2xl p-3.5 shadow-xs space-y-2.5">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-bold text-slate-700 flex items-center gap-1.5">
                            <i data-lucide="parking-circle" class="w-4 h-4 text-ocean-600"></i> 자차 주차 · 자주 찾는 정보
                        </h3>
                        <span class="text-[10px] text-slate-400">터치하여 주소 복사</span>
                    </div>
                    <div class="grid grid-cols-1 gap-1.5 text-[11px]">
                        <button type="button" onclick="copyText('강원 강릉시 옥천로 72-7', '호텔 주소가 복사되었습니다!')" class="w-full text-left px-2.5 py-2 rounded-xl bg-slate-50 hover:bg-ocean-50 border border-slate-100 flex items-center justify-between gap-2 transition">
                            <span class="truncate"><strong class="text-indigo-700">숙소</strong> 란타나 호텔 (주차 약 12대) · 옥천로 72-7</span>
                            <i data-lucide="copy" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                        </button>
                        <button type="button" onclick="copyText('강원 강릉시 금성로 21', '중앙시장 주소가 복사되었습니다!')" class="w-full text-left px-2.5 py-2 rounded-xl bg-slate-50 hover:bg-ocean-50 border border-slate-100 flex items-center justify-between gap-2 transition">
                            <span class="truncate"><strong class="text-orange-600">주차</strong> 강릉중앙시장 공영주차장 · 금성로 21</span>
                            <i data-lucide="copy" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                        </button>
                        <button type="button" onclick="copyText('강원 강릉시 창해로14번길 20-1', '안목해변 주소가 복사되었습니다!')" class="w-full text-left px-2.5 py-2 rounded-xl bg-slate-50 hover:bg-ocean-50 border border-slate-100 flex items-center justify-between gap-2 transition">
                            <span class="truncate"><strong class="text-sky-600">주차</strong> 안목해변 공영주차장 · 창해로14번길 20-1</span>
                            <i data-lucide="copy" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                        </button>
                        <button type="button" onclick="copyText('강원 평창군 대관령면 꽃밭양지길 708-9', '삼양라운드힐 주소가 복사되었습니다!')" class="w-full text-left px-2.5 py-2 rounded-xl bg-slate-50 hover:bg-ocean-50 border border-slate-100 flex items-center justify-between gap-2 transition">
                            <span class="truncate"><strong class="text-emerald-600">주의</strong> 삼양라운드힐 (겨울철 눈길·체인 확인)</span>
                            <i data-lucide="copy" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- ---------- TAB 2: TRAVEL CHECKLIST ---------- -->
            <div id="checklistView" class="hidden flex-1 overflow-y-auto px-4 py-3 pb-24 space-y-3">
                <div class="bg-white rounded-2xl border border-slate-200/80 p-3.5 shadow-xs space-y-2">
                    <div class="flex items-center justify-between text-xs font-bold text-slate-700">
                        <span class="flex items-center gap-1.5"><i data-lucide="check-square" class="w-4 h-4 text-emerald-500"></i> 체크리스트 달성률</span>
                        <span id="prepProgressText" class="text-emerald-600">0/0 완료 (0%)</span>
                    </div>
                    <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                        <div id="prepProgressBar" class="h-full bg-emerald-500 rounded-full transition-all duration-300" style="width:0%"></div>
                    </div>
                </div>

                <form onsubmit="addPrepItem(event)" class="bg-white rounded-2xl border border-slate-200/80 p-3 shadow-xs flex items-center gap-2">
                    <select id="newPrepCategory" class="rounded-xl border border-slate-200 bg-slate-50 px-2 py-2 text-xs font-semibold outline-none focus:ring-2 focus:ring-ocean-500">
                        <option value="준비물">준비물(비공개)</option>
                        <option value="예약">예약(공유)</option>
                        <option value="확인">확인(공유)</option>
                    </select>
                    <input id="newPrepText" type="text" placeholder="새 항목을 입력하세요" required class="flex-1 min-w-0 rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:ring-2 focus:ring-ocean-500">
                    <button type="submit" class="shrink-0 px-3 py-2 rounded-xl bg-ocean-500 hover:bg-ocean-600 text-white text-xs font-bold transition">추가</button>
                </form>

                <div id="prepChecklistContainer" class="space-y-3">
                    <!-- Rendered by JS -->
                </div>
            </div>

            <!-- ---------- TAB 3: BUDGET & SETTLEMENT (ADMIN ONLY) ---------- -->
            <div id="budgetView" class="hidden flex-1 overflow-y-auto px-4 py-3 pb-24 space-y-3">
                <div class="bg-gradient-to-br from-slate-900 to-slate-800 text-white rounded-2xl p-4 shadow-md space-y-3">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <p class="text-[11px] text-slate-300">총 실제 지출 금액</p>
                            <h3 id="budgetSpentTotal" class="text-2xl font-extrabold tracking-tight mt-0.5">0원</h3>
                        </div>
                        <button type="button" onclick="editTotalBudget()" class="text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 transition">목표 수정</button>
                    </div>
                    <div>
                        <div class="flex justify-between text-[11px] text-slate-300 mb-1">
                            <span id="budgetTargetText">목표 600,000원</span>
                            <span>실제 결제 기준</span>
                        </div>
                        <div class="w-full h-2 bg-white/15 rounded-full overflow-hidden">
                            <div id="budgetProgressBar" class="h-full bg-cyan-400 rounded-full transition-all duration-300" style="width:0%"></div>
                        </div>
                    </div>
                    <div class="grid grid-cols-3 gap-2 pt-2 border-t border-white/10 text-center">
                        <div>
                            <div class="text-[10px] text-slate-300">소영 결제</div>
                            <div id="paidMe" class="text-xs font-bold mt-0.5">0원</div>
                        </div>
                        <div>
                            <div class="text-[10px] text-slate-300">경준 결제</div>
                            <div id="paidBf" class="text-xs font-bold mt-0.5">0원</div>
                        </div>
                        <div>
                            <div class="text-[10px] text-slate-300">공동 결제</div>
                            <div id="paidJoint" class="text-xs font-bold mt-0.5">0원</div>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-3.5 shadow-xs space-y-2.5">
                    <div class="flex items-center justify-between text-xs font-bold text-slate-700">
                        <span>정산 비율 설정</span>
                        <span id="ratioLabelText" class="text-ocean-600">소영 50% : 경준 50%</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <input id="myRatioSlider" type="range" min="0" max="100" step="5" value="50" oninput="updateSplitRatio(this.value)" class="flex-1 accent-sky-500">
                        <span id="myRatioValue" class="text-xs font-bold text-slate-700 w-9 text-right">50%</span>
                    </div>
                    <div id="settlementResult" class="text-xs bg-ocean-50 text-slate-700 rounded-xl p-2.5 text-center font-medium">
                        개인 결제 내역을 입력하면 비율에 맞게 자동 계산됩니다.
                    </div>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-3.5 shadow-xs space-y-2.5">
                    <h4 class="text-xs font-bold text-slate-700">카테고리별 지출</h4>
                    <div id="categoryBreakdownList" class="space-y-2"></div>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200/80 p-3.5 shadow-xs space-y-2">
                    <h4 class="text-xs font-bold text-slate-700">실제 지출 내역</h4>
                    <div id="expenseDetailList" class="divide-y divide-slate-100 text-xs"></div>
                </div>
            </div>
        </section>

        <!-- RIGHT PANEL: Interactive Leaflet Map -->
        <section id="mapPanel" class="hidden lg:block flex-1 h-full relative bg-slate-100">
            <div id="map"></div>

            <!-- External Map Quick Links (Top Right) -->
            <div class="absolute top-3 right-3 z-[400] flex items-center gap-1.5 bg-white/95 backdrop-blur-sm px-2.5 py-1.5 rounded-xl shadow-md border border-slate-200/80">
                <a href="https://map.naver.com/p/search/%EA%B0%95%EB%A6%89" target="_blank" rel="noopener noreferrer" class="text-[11px] font-bold px-2 py-1 rounded-lg bg-[#03C75A] hover:bg-[#02b350] text-white transition">
                    네이버지도 열기
                </a>
                <a href="https://map.kakao.com/link/search/%EA%B0%95%EB%A6%89" target="_blank" rel="noopener noreferrer" class="text-[11px] font-bold px-2 py-1 rounded-lg bg-[#FEE500] hover:bg-[#f2da00] text-slate-900 transition">
                    카카오맵 열기
                </a>
            </div>

            <!-- Map Floating Legend (Clickable Day Filter) -->
            <div class="absolute bottom-5 left-4 right-4 sm:right-auto z-[400] bg-white/95 backdrop-blur-sm rounded-2xl px-2.5 py-2 shadow-lg border border-slate-200/80 flex items-center gap-1.5 text-xs font-semibold text-slate-700 overflow-x-auto no-scrollbar">
                <button id="legendBtn-1" onclick="filterMapDay(1)" class="shrink-0 flex items-center gap-1.5 px-2.5 py-1 rounded-full transition border border-transparent hover:bg-slate-100">
                    <span class="w-2.5 h-2.5 rounded-full bg-[#0ea5e9]"></span> 1일차
                </button>
                <button id="legendBtn-2" onclick="filterMapDay(2)" class="shrink-0 flex items-center gap-1.5 px-2.5 py-1 rounded-full transition border border-transparent hover:bg-slate-100">
                    <span class="w-2.5 h-2.5 rounded-full bg-[#f43f5e]"></span> 2일차
                </button>
                <button id="legendBtn-3" onclick="filterMapDay(3)" class="shrink-0 flex items-center gap-1.5 px-2.5 py-1 rounded-full transition border border-transparent hover:bg-slate-100">
                    <span class="w-2.5 h-2.5 rounded-full bg-[#10b981]"></span> 3일차
                </button>
                <button onclick="focusHotelOnMap()" class="shrink-0 flex items-center gap-1.5 px-2.5 py-1 rounded-full transition border border-transparent hover:bg-indigo-50 text-indigo-700">
                    <span class="w-2.5 h-2.5 rounded-full bg-indigo-500"></span> 숙소
                </button>
                <button id="legendBtn-all" onclick="filterMapDay('all')" class="shrink-0 ml-0.5 pl-2.5 border-l border-slate-200 text-ocean-600 hover:bg-ocean-50 px-2.5 py-1 rounded-full transition flex items-center gap-1">
                    <i data-lucide="maximize-2" class="w-3.5 h-3.5"></i> 전체 보기
                </button>
            </div>

            <!-- Triple-style Bottom Sheet (Map Drawer) -->
            <div id="mapBottomSheet" class="hidden absolute inset-x-0 bottom-0 z-[500] bg-white rounded-t-3xl shadow-[0_-10px_30px_rgba(0,0,0,0.16)] border-t border-slate-200/80 max-h-[62%] lg:max-h-[58%] flex flex-col transition-all duration-300">
                <div class="flex items-center justify-between px-5 pt-3 pb-2.5 border-b border-slate-100 shrink-0">
                    <div class="flex items-center gap-2">
                        <span id="sheetDayBadge" class="text-[11px] font-bold text-white px-2 py-0.5 rounded-full bg-ocean-500">DAY 1</span>
                        <h3 id="sheetDayTitle" class="font-bold text-slate-800 text-sm">1일차 동선 & 일정</h3>
                    </div>
                    <button onclick="closeMapSheet()" class="p-1.5 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-500 transition" title="닫기">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
                <div id="mapSheetList" class="overflow-y-auto px-4 py-3 space-y-2 pb-6">
                    <!-- Rendered by JS -->
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== MODAL: ADD / EDIT ITEM ==================== -->
    <div id="itemModal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-[1000] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl w-full max-w-md shadow-2xl overflow-hidden flex flex-col max-h-[90vh]">
            <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
                <h2 id="itemModalTitle" class="font-bold text-slate-800 text-base">새 일정 추가</h2>
                <button onclick="closeItemModal()" class="p-1 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form id="itemForm" onsubmit="saveItem(event)" class="p-5 space-y-3.5 overflow-y-auto text-sm">
                <input type="hidden" id="editItemId">
                
                <!-- Quick Preset Picker -->
                <div class="bg-ocean-50/70 p-2.5 rounded-xl border border-ocean-100">
                    <label class="block text-[11px] font-semibold text-ocean-700 mb-1">강릉 인기 명소 빠른 선택</label>
                    <select id="presetSpotSelect" onchange="applyPresetSpot(this.value)" class="w-full rounded-lg border-slate-200 bg-white px-2.5 py-1.5 text-xs focus:ring-2 focus:ring-ocean-500 outline-none border">
                        <option value="">-- 직접 입력하거나 명소를 선택하세요 --</option>
                    </select>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">일차</label>
                        <select id="itemDay" required class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                            <option value="1">1일차 (Day 1)</option>
                            <option value="2">2일차 (Day 2)</option>
                            <option value="3">3일차 (Day 3)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">시간</label>
                        <input type="time" id="itemTime" required value="12:00" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">장소 / 일정명</label>
                    <input type="text" id="itemTitle" required placeholder="예: 안목해변 보사노바 커피" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">카테고리</label>
                        <select id="itemCategory" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                            <option value="관광">관광</option>
                            <option value="맛집">맛집</option>
                            <option value="카페">카페</option>
                            <option value="숙소">숙소</option>
                            <option value="교통">교통</option>
                            <option value="기타">기타</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">결제자</label>
                        <select id="itemPayer" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                            <option value="공동">공동 (함께)</option>
                            <option value="소영">소영</option>
                            <option value="경준">경준</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">실제 결제 비용 (원)</label>
                        <input type="number" id="itemCost" min="0" step="100" value="0" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">주소 / 위치 메모</label>
                        <input type="text" id="itemAddress" placeholder="예: 강원 강릉시 창해로" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none">
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">위도 (Latitude)</label>
                        <input type="number" id="itemLat" step="any" required value="37.7731" class="w-full rounded-xl border border-slate-200 px-3 py-2 text-xs font-mono focus:ring-2 focus:ring-ocean-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-600 mb-1">경도 (Longitude)</label>
                        <input type="number" id="itemLng" step="any" required value="128.9472" class="w-full rounded-xl border border-slate-200 px-3 py-2 text-xs font-mono focus:ring-2 focus:ring-ocean-500 outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">메모 / 팁</label>
                    <textarea id="itemNotes" rows="2" placeholder="예약 번호, 추천 메뉴, 주차 정보 등" class="w-full rounded-xl border border-slate-200 px-3 py-2 focus:ring-2 focus:ring-ocean-500 outline-none resize-none"></textarea>
                </div>

                <div class="pt-2 flex items-center justify-end gap-2">
                    <button type="button" onclick="closeItemModal()" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-medium">취소</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-ocean-500 hover:bg-ocean-600 text-white font-semibold shadow-sm">저장하기</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL: IMPORT RESERVATIONS ==================== -->
    <div id="importModal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-[1000] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl w-full max-w-lg shadow-2xl overflow-hidden flex flex-col max-h-[90vh]">
            <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
                <h2 class="font-bold text-slate-800 text-base flex items-center gap-2">
                    <i data-lucide="file-input" class="w-5 h-5 text-amber-500"></i> 예약 내역 스마트 불러오기
                </h2>
                <button onclick="closeImportModal()" class="p-1 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div class="p-5 space-y-4 overflow-y-auto text-sm">
                <p class="text-slate-600 text-xs leading-relaxed">
                    호텔, 맛집, 액티비티 예약 문자나 이메일 내용을 그대로 붙여넣으세요. 시간, 예약명, 금액을 자동으로 인식해 일정과 경비에 추가해 드립니다.
                </p>

                <div class="flex items-center justify-between">
                    <span class="text-xs font-semibold text-slate-700">예약 문자 / 텍스트 입력</span>
                    <button type="button" onclick="pasteSampleReservation()" class="text-xs font-semibold text-ocean-600 bg-ocean-50 hover:bg-ocean-100 px-2.5 py-1 rounded-lg transition">
                        ✨ 샘플 예약 내역 붙여넣기
                    </button>
                </div>

                <textarea id="importTextArea" rows="6" placeholder="[예약 확정] 강릉 세인트존스호텔&#10;일시: 1일차 15:00 체크인&#10;결제금액: 185,000원&#10;주소: 강원 강릉시 창해로 307" class="w-full rounded-xl border border-slate-200 p-3 text-xs leading-relaxed focus:ring-2 focus:ring-ocean-500 outline-none"></textarea>

                <div class="flex items-center justify-between border-t border-slate-100 pt-3">
                    <label class="cursor-pointer flex items-center gap-1.5 text-xs font-medium text-slate-600 hover:text-ocean-600">
                        <i data-lucide="upload" class="w-4 h-4"></i> JSON/CSV 파일 업로드
                        <input type="file" accept=".json,.csv,.txt" onchange="handleFileImport(event)" class="hidden">
                    </label>
                    <div class="flex gap-2">
                        <button onclick="closeImportModal()" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-medium text-xs">취소</button>
                        <button onclick="parseAndImportText()" class="px-4 py-2 rounded-xl bg-ocean-500 hover:bg-ocean-600 text-white font-semibold text-xs shadow-sm">자동 인식 후 추가</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: SHARE & COLLAB ==================== -->
    <div id="shareModal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-[1000] flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl overflow-hidden">
            <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
                <h2 class="font-bold text-slate-800 text-base flex items-center gap-2">
                    <i data-lucide="users" class="w-5 h-5 text-ocean-500"></i> 실시간 공동 편집 & 공유
                </h2>
                <button onclick="closeShareModal()" class="p-1 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-slate-600"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div class="p-5 space-y-4 text-sm">
                <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 flex items-center gap-2.5 text-emerald-800 text-xs">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 shrink-0 animate-pulse"></span>
                    <span id="shareModalStatus">현재 로컬/실시간 자동 저장 모드로 동작 중입니다.</span>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">여행 초대 코드 (Room ID)</label>
                    <div class="flex gap-2">
                        <input id="roomCodeInput" type="text" value="1225" class="flex-1 rounded-xl border border-slate-200 px-3 py-2 font-mono text-sm uppercase focus:ring-2 focus:ring-ocean-500 outline-none">
                        <button onclick="changeRoomCode()" class="px-3 py-2 rounded-xl bg-slate-800 text-white text-xs font-semibold hover:bg-slate-700">입장</button>
                    </div>
                </div>

                <button onclick="copyShareLink()" class="w-full py-2.5 rounded-xl bg-ocean-500 hover:bg-ocean-600 text-white font-semibold shadow-sm flex items-center justify-center gap-2 transition">
                    <i data-lucide="copy" class="w-4 h-4"></i> 공유 링크 / 초대 코드 복사
                </button>

                <!-- JSON Backup & Restore -->
                <div class="pt-3 border-t border-slate-100 space-y-2">
                    <div class="text-[11px] font-semibold text-slate-500">데이터 백업 · 기기 간 이동</div>
                    <div class="grid grid-cols-2 gap-2">
                        <button type="button" onclick="exportTripData()" class="py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold flex items-center justify-center gap-1.5 transition">
                            <i data-lucide="download" class="w-3.5 h-3.5"></i> 백업 저장
                        </button>
                        <label class="cursor-pointer py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold flex items-center justify-center gap-1.5 transition">
                            <i data-lucide="upload" class="w-3.5 h-3.5"></i> 백업 복구
                            <input type="file" accept=".json" onchange="importTripData(event)" class="hidden">
                        </label>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== TOAST ==================== -->
    <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-[1100] bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl flex items-center gap-2">
        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400"></i>
        <span id="toastMessage">알림</span>
    </div>

    <script>
        const DAY_COLORS = { 1: '#0ea5e9', 2: '#f43f5e', 3: '#10b981' };

        const DEFAULT_PREP_CHECKLIST = [
            // 예약 (공유)
            { id: 'prep-1', category: '예약', text: '강릉 란타나 호텔 강릉역점 예약 확인 (1/6~1/8)', done: true },
            { id: 'prep-2', category: '예약', text: '자차 점검 (엔진오일·워셔액·타이어 공기압 / 겨울철 스노우체인)', done: false },
            { id: 'prep-3', category: '예약', text: '아르떼뮤지엄 강릉 입장권 예매 (네이버/야놀자 사전 예매 할인)', done: false },
            { id: 'prep-4', category: '예약', text: '런닝맨 강릉점 예매 (네이버 예약/현장 발권, 17시 이전 입장 권장)', done: false },
            // 확인 (공유)
            { id: 'prep-5', category: '확인', text: '곰돌이왕만두 영업시간 현장 확인', done: false },
            { id: 'prep-6', category: '확인', text: '이모네생선찜 목요일 17:00~19:00 타임 전화 예약 확인', done: false },
            { id: 'prep-7', category: '확인', text: '삼양라운드힐 겨울철 도로·입장 마감(16:30) 확인', done: false },
            // 준비물 (개인별 분리: owner가 'admin' 또는 'guest')
            { id: 'prep-8', category: '준비물', owner: 'admin', text: '신분증, 운전면허증, 하이패스 카드, 결제 카드', done: false },
            { id: 'prep-9', category: '준비물', owner: 'admin', text: '두꺼운 외투, 목도리, 장갑, 핫팩 (1월 강릉·대관령)', done: false },
            { id: 'prep-10', category: '준비물', owner: 'admin', text: '보조배터리, 차량용 충전기, 세면도구', done: false },
            { id: 'prep-11', category: '준비물', owner: 'guest', text: '신분증, 운전면허증, 하이패스 카드, 결제 카드', done: false },
            { id: 'prep-12', category: '준비물', owner: 'guest', text: '두꺼운 외투, 목도리, 장갑, 핫팩 (1월 강릉·대관령)', done: false },
            { id: 'prep-13', category: '준비물', owner: 'guest', text: '보조배터리, 차량용 충전기, 세면도구', done: false }
        ];

        const CATEGORY_STYLE = {
            '관광': { bg: 'bg-sky-50', text: 'text-sky-700', border: 'border-sky-200', icon: 'camera' },
            '맛집': { bg: 'bg-orange-50', text: 'text-orange-700', border: 'border-orange-200', icon: 'utensils' },
            '카페': { bg: 'bg-amber-50', text: 'text-amber-700', border: 'border-amber-200', icon: 'coffee' },
            '숙소': { bg: 'bg-indigo-50', text: 'text-indigo-700', border: 'border-indigo-200', icon: 'bed-double' },
            '교통': { bg: 'bg-slate-100', text: 'text-slate-700', border: 'border-slate-300', icon: 'train-front' },
            '기타': { bg: 'bg-pink-50', text: 'text-pink-700', border: 'border-pink-200', icon: 'sparkles' }
        };

        const PRESET_SPOTS = [
            { title: '강릉 란타나 호텔 강릉역점', category: '숙소', address: '강원 강릉시 옥천로 72-7 (교동 138-14)', lat: 37.7615, lng: 128.8980, cost: 0 },
            { title: '강릉역 (KTX)', category: '교통', address: '강원 강릉시 용지로 176', lat: 37.7636, lng: 128.8989, cost: 0 },
            { title: '강릉 중앙시장', category: '맛집', address: '강원 강릉시 금성로 21', lat: 37.7541, lng: 128.8986, cost: 35000 },
            { title: '초당순두부마을 (동화가든 본점)', category: '맛집', address: '강원 강릉시 초당순두부길77번길 15', lat: 37.7912, lng: 128.9145, cost: 32000 },
            { title: '안목해변 커피거리', category: '카페', address: '강원 강릉시 창해로14번길 20-1', lat: 37.7726, lng: 128.9472, cost: 18000 },
            { title: '아르떼뮤지엄 강릉', category: '관광', address: '강원 강릉시 난설헌로 131', lat: 37.7897, lng: 128.9022, cost: 34000 },
            { title: '경포대 & 경포해변', category: '관광', address: '강원 강릉시 경포로 365', lat: 37.7955, lng: 128.8965, cost: 0 },
            { title: '삼양라운드힐 (삼양목장)', category: '관광', address: '강원 평창군 대관령면 꽃밭양지길 708-9', lat: 37.7282, lng: 128.7429, cost: 24000 }
        ];

        const HOTEL_INFO = {
            title: '강릉 란타나 호텔 강릉역점',
            address: '강원특별자치도 강릉시 옥천로 72-7 (교동 138-14)',
            lat: 37.7615,
            lng: 128.8980,
            yeogiUrl: 'https://www.yeogi.com/share?type=domestic&productId=50383&checkIn=2027-01-06&checkOut=2027-01-08&personal=2&categoryId=1'
        };

        const DEFAULT_ITEMS = [
            // 1일차 · 2027-01-06(수)
            { id: 'd1-1', day: 1, time: '10:00', title: '자차 출발 (서울 → 강릉)', category: '교통', address: '서울 출발 → 영동고속도로 → 강릉', lat: 37.7636, lng: 128.8989, cost: 0, payer: '공동', completed: false, notes: '[예상 약 35,000원] 자차 이동(약 3시간~3시간 30분 소요). 통행료·주유비 포함. 강릉중앙시장 공영주차장 이용 권장' },
            { id: 'd1-2', day: 1, time: '13:30', title: '강릉중앙시장 도착 및 시장 먹거리 탐방', category: '맛집', address: '강원 강릉시 금성로 21', lat: 37.7541, lng: 128.8986, cost: 0, payer: '공동', completed: false, notes: '[예상 약 35,000원] 영업 08:00~19:00 | 추천: 배니닭강정(새우/닭강정), 중화짬뽕빵, 오징어순대, 아이스크림호떡 | 예약 불필요(현장 줄서기)' },
            { id: 'd1-3', day: 1, time: '14:00', title: '곰돌이왕만두 방문', category: '맛집', address: '강원 강릉시 중앙시장 내', lat: 37.7538, lng: 128.8990, cost: 0, payer: '공동', completed: false, notes: '[예상 약 12,000원] 추천: 고기왕만두, 김치왕만두, 찐빵 | 예약 불필요(포장 위주, 영업시간 현장 확인 권장)' },
            { id: 'd1-4', day: 1, time: '15:30', title: '안목해변 산책 및 카페 휴식', category: '카페', address: '강원 강릉시 창해로14번길 20-1', lat: 37.7726, lng: 128.9472, cost: 0, payer: '공동', completed: false, notes: '[예상 약 18,000원] 추천: 보사노바·AM브레드&커피 오션뷰 카페(아메리카노·소금빵·베이커리) | 예약 불필요, 해변 공영주차장 이용' },
            { id: 'd1-5', day: 1, time: '17:30', title: '강릉김밥 방문 및 저녁·야식용 포장', category: '맛집', address: '강원 강릉시 중앙시장 일대', lat: 37.7549, lng: 128.8975, cost: 0, payer: '공동', completed: false, notes: '[예상 약 15,000원] 16:00~익일 01:00 운영 | 추천: 매운오징어김밥, 꼬막김밥 | 예약 불필요(전화 주문 후 픽업 가능 여부 현장 확인)' },
            { id: 'd1-6', day: 1, time: '19:00', title: '엄지네포장마차 본점 저녁 식사', category: '맛집', address: '강원 강릉시 경강로2255번길 21', lat: 37.7689, lng: 128.9056, cost: 0, payer: '공동', completed: false, notes: '[예상 약 37,000원] 11:00~23:00 운영 | 추천: 꼬막무침비빔밥, 육사시미 | 예약: 현장 웨이팅/테이블링 확인 권장(포장 시 대기 단축)' },
            { id: 'd1-7', day: 1, time: '21:00', title: '숙소 복귀 및 휴식 (강릉 란타나 호텔 강릉역점)', category: '숙소', address: HOTEL_INFO.address, lat: HOTEL_INFO.lat, lng: HOTEL_INFO.lng, cost: 130000, payer: '경준', completed: false, notes: '실제 결제: 총 130,000원 (경준 결제 완료) | 주차 약 12대 가능(만차 시 인근 공영주차장)' },

            // 2일차 · 2027-01-07(목)
            { id: 'd2-1', day: 2, time: '11:00', title: '기상 및 준비 (강릉 란타나 호텔 강릉역점)', category: '숙소', address: HOTEL_INFO.address, lat: HOTEL_INFO.lat, lng: HOTEL_INFO.lng, cost: 0, payer: '공동', completed: false, notes: '무료 간편조식(1층 라운지 07:00~09:00) | 동화가든 웨이팅이 길다면 10:30쯤 테이블링 원격줄서기 먼저 걸기!' },
            { id: 'd2-2', day: 2, time: '12:00', title: '동화가든 본점 점심 식사', category: '맛집', address: '강원 강릉시 초당순두부길77번길 15', lat: 37.7912, lng: 128.9145, cost: 0, payer: '공동', completed: false, notes: '[예상 약 32,000원] 목요일 07:00~16:00, 17:00~19:00 | 추천: 원조 짬순(짬뽕순두부), 초두부, 모두부 | 예약: 테이블링 앱 원격줄서기 필수' },
            { id: 'd2-3', day: 2, time: '13:30', title: '순두부젤라또 1호점 방문', category: '카페', address: '강원 강릉시 초당순두부길 95-5', lat: 37.7905, lng: 128.9149, cost: 0, payer: '공동', completed: false, notes: '[예상 약 10,000원] 09:20~19:30 운영 | 추천: 순두부젤라또, 인절미젤라또, 흑임자젤라또 | 예약 불필요(동화가든 바로 인근)' },
            { id: 'd2-4', day: 2, time: '14:30', title: '런닝맨 강릉점 체험', category: '관광', address: '강원 강릉시 창해로 307', lat: 37.7924, lng: 128.9209, cost: 0, payer: '공동', completed: false, notes: '[예상 약 32,000원] 10:00~18:00 운영(마감 전 입장 확인) | 예약: 네이버 예약/야놀자 사전 예매 할인 가능, 세인트존스호텔 지하 주차' },
            { id: 'd2-5', day: 2, time: '16:00', title: '강릉치즈감옥 방문', category: '맛집', address: '강원 강릉시 경포·초당 일대', lat: 37.7942, lng: 128.9090, cost: 0, payer: '공동', completed: false, notes: '[예상 약 15,000원] 목요일 12:00~20:30 운영 | 추천: 치즈감옥(치즈 듬뿍 감자/빵 디저트) | 예약 불필요(현장 구매, 포장/간식 30분 여유)' },
            { id: 'd2-6', day: 2, time: '17:00', title: '이모네생선찜 저녁 식사', category: '맛집', address: '강원 강릉시 교동광장로100번길 19', lat: 37.7672, lng: 128.8825, cost: 0, payer: '공동', completed: false, notes: '[예상 약 45,000원] 목요일 17:00~19:00 오픈 정각 입장(재료소진 주의) | 추천: 가오리찜, 생선모듬찜(감자 추가 필수) | 예약: 당일 오전 전화 예약 권장' },
            { id: 'd2-7', day: 2, time: '18:30', title: '아르떼뮤지엄 강릉 관람', category: '관광', address: '강원 강릉시 난설헌로 131', lat: 37.7897, lng: 128.9022, cost: 0, payer: '공동', completed: false, notes: '[예상 약 34,000원] 10:00~20:00(입장마감 19:00 전 여유롭게 도착!) | 예약: 네이버/야놀자 사전 예매 권장 | 주차장 넓음' },
            { id: 'd2-8', day: 2, time: '21:00', title: '숙소 복귀 (강릉 란타나 호텔 강릉역점)', category: '숙소', address: HOTEL_INFO.address, lat: HOTEL_INFO.lat, lng: HOTEL_INFO.lng, cost: 0, payer: '공동', completed: false, notes: '동일장칼국수는 목요일 휴무라 3일차 점심으로 배치 OK' },

            // 3일차 · 2027-01-08(금)
            { id: 'd3-1', day: 3, time: '11:00', title: '기상 및 체크아웃 (강릉 란타나 호텔 강릉역점)', category: '숙소', address: HOTEL_INFO.address, lat: HOTEL_INFO.lat, lng: HOTEL_INFO.lng, cost: 0, payer: '공동', completed: false, notes: '12:00 퇴실 완료하기 · 짐은 차 트렁크에 보관' },
            { id: 'd3-2', day: 3, time: '12:00', title: '동일장칼국수 점심 식사', category: '맛집', address: '강원 강릉시 임영로141번길 4-3', lat: 37.7524, lng: 128.8955, cost: 0, payer: '공동', completed: false, notes: '[예상 약 20,000원] 금요일 10:00~20:20 운영 | 추천: 장칼국수, 감자전, 공깃밥 말아먹기 | 예약 불필요(현장 대기)' },
            { id: 'd3-3', day: 3, time: '13:30', title: '삼양라운드힐(삼양목장) 이동 및 관람', category: '관광', address: '강원 평창군 대관령면 꽃밭양지길 708-9', lat: 37.7282, lng: 128.7429, cost: 0, payer: '공동', completed: false, notes: '[예상 약 24,000원] 09:00~16:30 운영(겨울철 입장 마감·도로 통제 사전 확인) | 예약: 네이버/야놀자 사전 예매 할인 | 대관령 눈길 주의' },
            { id: 'd3-4', day: 3, time: '17:00', title: '강릉 시내 복귀 및 간식·기념품 정리', category: '기타', address: '강원 강릉시 중앙시장·시내', lat: 37.7541, lng: 128.8986, cost: 0, payer: '공동', completed: false, notes: '[예상 약 30,000원] 추천 기념품: 강릉샌드, 순두부과자, 커피빵, 만석/배니닭강정 포장' },
            { id: 'd3-5', day: 3, time: '19:00', title: '자차 귀가 출발 (강릉 → 서울)', category: '교통', address: '강릉IC → 영동고속도로 → 서울', lat: 37.7636, lng: 128.8989, cost: 0, payer: '공동', completed: false, notes: '[예상 약 35,000원] 금요일 저녁 고속도로 정체 체크 후 안전 운전 귀가!' }
        ];

        // ---- STATE ----
        let state = {
            roomCode: new URLSearchParams(window.location.search).get('room') || '1225',
            totalBudget: 600000,
            mySplitRatio: 50,
            items: JSON.parse(JSON.stringify(DEFAULT_ITEMS)),
            prepChecklist: JSON.parse(JSON.stringify(DEFAULT_PREP_CHECKLIST))
        };
        let isAdminMode = false; // 0520: 소영(관리자, 경비 열람 가능), 1225: 일반(경비 제외)
        let currentDay = 1;
        let mapFilterMode = 1; // 1 | 2 | 3 | 'all'
        let selectedItemId = null;
        let transportMode = 'car';
        let map = null;
        let mapMarkers = [];
        let mapPolylines = [];
        let isFirebaseActive = false;
        let db = null;
        let auth = null;
        let unsubscribeRoom = null;

        // ---- ROOM LOCK (초대 코드 잠금: 0520 관리자 / 1225 일반) ----
        const ADMIN_CODE = '0520';
        const GUEST_CODE = '1225';

        function applyRoleUI() {
            const btnBudget = document.getElementById('tabBtnBudget');
            if (btnBudget) {
                btnBudget.classList.toggle('hidden', !isAdminMode);
            }
            if (!isAdminMode) {
                const budgetView = document.getElementById('budgetView');
                if (budgetView && !budgetView.classList.contains('hidden')) {
                    switchMainTab('itinerary');
                }
            }
        }

        window.unlockRoom = function(e) {
            e.preventDefault();
            const input = document.getElementById('lockCodeInput');
            const errMsg = document.getElementById('lockErrorMsg');
            const entered = (input ? input.value : '').trim();

            if (entered === ADMIN_CODE) {
                isAdminMode = true;
            } else if (entered === GUEST_CODE) {
                isAdminMode = false;
            } else {
                if (errMsg) errMsg.classList.remove('hidden');
                if (input) input.focus();
                return;
            }

            if (errMsg) errMsg.classList.add('hidden');
            try {
                sessionStorage.setItem('gng_unlocked', 'true');
                sessionStorage.setItem('gng_role', isAdminMode ? 'admin' : 'guest');
            } catch (err) {}
            const overlay = document.getElementById('roomLockOverlay');
            if (overlay) overlay.classList.add('hidden');
            applyRoleUI();
            renderAll();
            setTimeout(() => { if (map) map.invalidateSize(); }, 150);
            showToast(isAdminMode ? '관리자 모드로 입장했습니다.' : '환영합니다!');
        };

        // ---- INITIALIZE ----
        window.addEventListener('DOMContentLoaded', async () => {
            lucide.createIcons();
            updateDdayBadge();
            try {
                if (sessionStorage.getItem('gng_unlocked') === 'true') {
                    isAdminMode = sessionStorage.getItem('gng_role') === 'admin';
                    const overlay = document.getElementById('roomLockOverlay');
                    if (overlay) overlay.classList.add('hidden');
                }
            } catch (err) {}
            applyRoleUI();
            populatePresetSelect();
            initMap();
            await initStorage();
            renderAll();
        });

        function populatePresetSelect() {
            const sel = document.getElementById('presetSpotSelect');
            PRESET_SPOTS.forEach((spot, idx) => {
                const opt = document.createElement('option');
                opt.value = idx;
                opt.textContent = `[${spot.category}] ${spot.title}`;
                sel.appendChild(opt);
            });
        }

        // ---- FIREBASE / LOCALSTORAGE SYNC ----
        async function initStorage() {
            const headerCodeEl = document.getElementById('headerRoomCode');
            if (headerCodeEl) headerCodeEl.textContent = state.roomCode;
            const roomInputEl = document.getElementById('roomCodeInput');
            if (roomInputEl) roomInputEl.value = state.roomCode;

            try {
                if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }

                    isFirebaseActive = true;
                    subscribeToRoom(state.roomCode);
                    updateSyncBadge(true, '실시간 동기화 중');
                    return;
                }
            } catch (err) {
                console.warn('Firebase init skipped, using localStorage:', err);
            }

            // Fallback to localStorage
            isFirebaseActive = false;
            loadFromLocalStorage();
            updateSyncBadge(true, '로컬 자동 저장 중');
        }

        function updateSyncBadge(online, text) {
            const dot = document.getElementById('syncStatusDot');
            const label = document.getElementById('syncStatusText');
            const modalStatus = document.getElementById('shareModalStatus');
            if (dot) dot.className = `w-2 h-2 rounded-full ${online ? 'bg-emerald-500 animate-pulse' : 'bg-amber-500'}`;
            if (label) label.textContent = text;
            if (modalStatus) modalStatus.textContent = isFirebaseActive
                ? `실시간 클라우드 동기화 활성 (${state.roomCode})`
                : `현재 브라우저 자동 저장 모드 (${state.roomCode})`;
        }

        function subscribeToRoom(roomCode) {
            if (!db || !auth.currentUser) return;
            if (unsubscribeRoom) unsubscribeRoom();
            const roomRef = doc(db, 'artifacts', appId, 'public', 'data', 'trips', roomCode);
            unsubscribeRoom = onSnapshot(roomRef, (snap) => {
                if (snap.exists()) {
                    const data = snap.data();
                    if (Array.isArray(data.items)) {
                        state.items = data.items;
                        state.totalBudget = data.totalBudget || 600000;
                        if (typeof data.mySplitRatio === 'number') state.mySplitRatio = data.mySplitRatio;
                        if (Array.isArray(data.prepChecklist)) state.prepChecklist = data.prepChecklist;
                        renderAll();
                    }
                } else {
                    persistState();
                }
            }, (err) => {
                console.error('Firestore snapshot error:', err);
                loadFromLocalStorage();
                renderAll();
            });
        }

        async function persistState() {
            const storageKey = `gangneung_trip_${state.roomCode}`;
            try { localStorage.setItem(storageKey, JSON.stringify({ items: state.items, totalBudget: state.totalBudget, mySplitRatio: state.mySplitRatio, prepChecklist: state.prepChecklist })); } catch (e) {}

            if (isFirebaseActive && db && auth.currentUser) {
                try {
                    const roomRef = doc(db, 'artifacts', appId, 'public', 'data', 'trips', state.roomCode);
                    await setDoc(roomRef, {
                        items: state.items,
                        totalBudget: state.totalBudget,
                        mySplitRatio: state.mySplitRatio,
                        prepChecklist: state.prepChecklist,
                        updatedAt: Date.now()
                    });
                } catch (err) {
                    console.error('Firestore save error:', err);
                }
            }
        }

        function loadFromLocalStorage() {
            try {
                const raw = localStorage.getItem(`gangneung_trip_${state.roomCode}`);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed.items)) state.items = parsed.items;
                    if (parsed.totalBudget) state.totalBudget = parsed.totalBudget;
                    if (typeof parsed.mySplitRatio === 'number') state.mySplitRatio = parsed.mySplitRatio;
                    if (Array.isArray(parsed.prepChecklist)) state.prepChecklist = parsed.prepChecklist;
                }
            } catch (e) {}
        }

        // ---- MAP (LEAFLET) ----
        function initMap() {
            map = L.map('map', { zoomControl: true }).setView([37.775, 128.91], 12);
            L.tileLayer('https://mt1.google.com/vt/lyrs=m&hl=ko&x={x}&y={y}&z={z}', {
                attribution: '&copy; Google Maps',
                maxZoom: 19
            }).addTo(map);
        }

        function renderMap() {
            if (!map) return;
            mapMarkers.forEach(m => map.removeLayer(m));
            mapPolylines.forEach(p => map.removeLayer(p));
            mapMarkers = [];
            mapPolylines = [];

            const days = mapFilterMode === 'all' ? [1, 2, 3] : [Number(mapFilterMode)];

            days.forEach(day => {
                const dayItems = getDayItems(day);
                const coords = [];
                const color = DAY_COLORS[day] || '#0ea5e9';
                const isCurrentDay = mapFilterMode === 'all' || day === Number(mapFilterMode);

                dayItems.forEach((item, idx) => {
                    const latlng = [Number(item.lat), Number(item.lng)];
                    if (isNaN(latlng[0]) || isNaN(latlng[1])) return;
                    coords.push(latlng);

                    const iconHtml = `<div class="custom-pin ${selectedItemId === item.id ? 'active' : ''}" style="background-color:${color}; opacity:${isCurrentDay ? 1 : 0.45}"><span>${idx + 1}</span></div>`;
                    const marker = L.marker(latlng, {
                        icon: L.divIcon({
                            html: iconHtml,
                            className: '',
                            iconSize: [30, 30],
                            iconAnchor: [15, 30],
                            popupAnchor: [0, -28]
                        }),
                        zIndexOffset: isCurrentDay ? 100 : 1
                    }).addTo(map);

                    marker.bindPopup(`
                        <div class="min-w-[160px]">
                            <div class="text-[11px] font-bold" style="color:${color}">DAY ${day} · ${item.time}</div>
                            <div class="font-bold text-slate-800 text-sm mt-0.5">${escapeHtml(item.title)}</div>
                            <div class="text-[11px] text-slate-500 mt-0.5">${escapeHtml(item.address || '')}</div>
                            ${isAdminMode && item.cost > 0 ? `<div class="text-xs font-semibold text-ocean-600 mt-1">${formatKRW(item.cost)} (${item.payer})</div>` : ''}
                        </div>
                    `);

                    marker.on('click', () => {
                        selectedItemId = item.id;
                        if (currentDay !== day) {
                            currentDay = day;
                        }
                        renderItinerary();
                        openMapSheet(day, item.id);
                    });

                    mapMarkers.push(marker);
                });

                if (coords.length > 1) {
                    const line = L.polyline(coords, {
                        color: color,
                        weight: 4,
                        opacity: 0.85
                    }).addTo(map);
                    line.on('click', () => {
                        openMapSheet(day, null);
                    });
                    mapPolylines.push(line);
                }
            });

            // Dedicated Hotel Pin Marker
            const hotelMarker = L.marker([HOTEL_INFO.lat, HOTEL_INFO.lng], {
                icon: L.divIcon({
                    html: `<div class="hotel-pin" title="${HOTEL_INFO.title}">🏨</div>`,
                    className: '',
                    iconSize: [36, 36],
                    iconAnchor: [18, 18],
                    popupAnchor: [0, -18]
                }),
                zIndexOffset: 500
            }).addTo(map);

            hotelMarker.bindPopup(`
                <div class="min-w-[190px]">
                    <div class="text-[10px] font-bold text-indigo-600">확정 숙소 · ★9.5</div>
                    <div class="font-bold text-slate-800 text-sm mt-0.5">${HOTEL_INFO.title}</div>
                    <div class="text-[11px] text-slate-500 mt-0.5">${HOTEL_INFO.address}</div>
                    <div class="text-[10px] text-indigo-700 mt-1">1/6(수) 15:00 입실 · 1/8(금) 12:00 퇴실</div>
                    <div class="flex gap-1.5 mt-2">
                        <a href="${HOTEL_INFO.yeogiUrl}" target="_blank" rel="noopener noreferrer" class="text-[10px] font-semibold px-2 py-1 rounded bg-rose-500 text-white">여기어때</a>
                        <a href="https://map.naver.com/p/search/${encodeURIComponent(HOTEL_INFO.title)}" target="_blank" rel="noopener noreferrer" class="text-[10px] font-semibold px-2 py-1 rounded bg-[#03C75A] text-white">네이버</a>
                        <a href="https://map.kakao.com/link/search/${encodeURIComponent(HOTEL_INFO.title)}" target="_blank" rel="noopener noreferrer" class="text-[10px] font-semibold px-2 py-1 rounded bg-[#FEE500] text-slate-900">카카오</a>
                    </div>
                </div>
            `);
            mapMarkers.push(hotelMarker);
            updateLegendActiveState();
        }

        function updateLegendActiveState() {
            [1, 2, 3].forEach(d => {
                const btn = document.getElementById(`legendBtn-${d}`);
                if (!btn) return;
                const isActive = mapFilterMode === d;
                btn.className = `shrink-0 flex items-center gap-1.5 px-2.5 py-1 rounded-full transition border ${isActive ? 'bg-slate-900 text-white border-slate-900 shadow-sm' : 'border-transparent hover:bg-slate-100 text-slate-700'}`;
            });
            const allBtn = document.getElementById('legendBtn-all');
            if (allBtn) {
                const isAll = mapFilterMode === 'all';
                allBtn.className = `shrink-0 ml-0.5 pl-2.5 border-l border-slate-200 px-2.5 py-1 rounded-full transition flex items-center gap-1 ${isAll ? 'bg-ocean-500 text-white' : 'text-ocean-600 hover:bg-ocean-50'}`;
            }
        }

        window.filterMapDay = function(mode) {
            mapFilterMode = mode;
            if (mode !== 'all') {
                currentDay = Number(mode);
            }
            renderAll();
            fitMapToCurrentDay();
            if (mode !== 'all') {
                openMapSheet(Number(mode), null);
            } else {
                closeMapSheet();
            }
        };

        window.fitMapToCurrentDay = function() {
            if (!map) return;
            const targetItems = mapFilterMode === 'all' ? state.items : getDayItems(mapFilterMode);
            const bounds = targetItems
                .filter(i => !isNaN(Number(i.lat)) && !isNaN(Number(i.lng)))
                .map(i => [Number(i.lat), Number(i.lng)]);
            if (bounds.length > 0) {
                map.fitBounds(bounds, { padding: [55, 55], maxZoom: 15 });
            }
        };

        // ---- TRIPLE-STYLE MAP BOTTOM SHEET ----
        window.openMapSheet = function(day, focusId) {
            const sheet = document.getElementById('mapBottomSheet');
            const badge = document.getElementById('sheetDayBadge');
            const title = document.getElementById('sheetDayTitle');
            const listEl = document.getElementById('mapSheetList');
            if (!sheet || !listEl) return;

            const dayItems = getDayItems(day);
            const color = DAY_COLORS[day] || '#0ea5e9';
            const dayDates = { 1: '1/6(수)', 2: '1/7(목)', 3: '1/8(금)' };

            badge.textContent = `DAY ${day}`;
            badge.style.backgroundColor = color;
            title.textContent = `${day}일차 · ${dayDates[day] || ''} 동선 (${dayItems.length}곳)`;

            let html = '';
            dayItems.forEach((item, idx) => {
                const isSelected = focusId === item.id;
                if (idx > 0) {
                    const prev = dayItems[idx - 1];
                    const km = haversineKm(Number(prev.lat), Number(prev.lng), Number(item.lat), Number(item.lng));
                    const min = estimateMinutes(km);
                    html += `
                        <div class="flex items-center gap-2 pl-3 py-0.5 text-[11px] text-slate-500">
                            <div class="w-0.5 h-3.5 bg-slate-200 rounded-full ml-2"></div>
                            <span class="font-medium text-slate-400">↓ ${km.toFixed(1)}km · 약 ${min}분</span>
                        </div>
                    `;
                }
                html += `
                    <div id="sheet-card-${item.id}" onclick="focusItemOnMap('${item.id}')" class="flex items-start gap-2.5 p-3 rounded-2xl border transition cursor-pointer ${isSelected ? 'border-ocean-500 bg-ocean-50/70 shadow-sm' : 'border-slate-200/80 bg-white hover:border-ocean-300'}">
                        <div class="w-6 h-6 rounded-full text-white text-[11px] font-bold flex items-center justify-center shrink-0 mt-0.5" style="background-color:${item.category === '숙소' ? '#6366f1' : color}">${idx + 1}</div>
                        <div class="flex-1 min-w-0">
                            <div class="flex items-center justify-between gap-2">
                                <span class="text-[11px] font-bold text-slate-500 font-mono">${item.time} · ${item.category}</span>
                                ${isAdminMode && item.cost > 0 ? `<span class="text-[11px] font-bold text-ocean-600">${formatKRW(item.cost)}</span>` : ''}
                            </div>
                            <div class="font-bold text-slate-800 text-sm truncate mt-0.5">${escapeHtml(item.title)}</div>
                            ${item.notes ? `<div class="text-[11px] text-slate-500 truncate mt-0.5">${escapeHtml(item.notes)}</div>` : ''}
                        </div>
                    </div>
                `;
            });

            listEl.innerHTML = html;
            sheet.classList.remove('hidden');
            lucide.createIcons();

            if (focusId) {
                setTimeout(() => {
                    const card = document.getElementById(`sheet-card-${focusId}`);
                    if (card) card.scrollIntoView({ behavior: 'smooth', block: 'center' });
                }, 120);
            }
        };

        window.closeMapSheet = function() {
            const sheet = document.getElementById('mapBottomSheet');
            if (sheet) sheet.classList.add('hidden');
        };

        // ---- DISTANCE & TIME CALCULATION ----
        function haversineKm(lat1, lon1, lat2, lon2) {
            const R = 6371;
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat / 2) ** 2 +
                      Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                      Math.sin(dLon / 2) ** 2;
            const straight = R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
            return straight * 1.28; // Estimated road factor
        }

        function estimateMinutes(km) {
            if (transportMode === 'car') return Math.max(3, Math.round((km / 38) * 60));
            if (transportMode === 'transit') return Math.max(5, Math.round((km / 20) * 60) + 6);
            return Math.max(2, Math.round((km / 4.5) * 60));
        }

        function getDayItems(day) {
            return state.items.filter(i => Number(i.day) === Number(day));
        }

        function renderDayTabs() {
            const container = document.getElementById('dayTabsContainer');
            if (!container) return;
            const dayDates = { 1: '1/6(수)', 2: '1/7(목)', 3: '1/8(금)' };
            container.innerHTML = [1, 2, 3].map(day => {
                const items = getDayItems(day);
                const done = items.filter(i => i.completed).length;
                const active = Number(currentDay) === day;
                return `
                    <button type="button" onclick="selectDay(${day})" class="shrink-0 flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-bold transition ${active ? 'bg-slate-900 text-white shadow-sm' : 'bg-white border border-slate-200 text-slate-600 hover:bg-slate-50'}">
                        <span class="w-2 h-2 rounded-full" style="background-color:${DAY_COLORS[day]}"></span>
                        <span>${day}일차 ${dayDates[day]}</span>
                        <span class="text-[10px] ${active ? 'text-slate-300' : 'text-slate-400'}">${done}/${items.length}</span>
                    </button>
                `;
            }).join('');
        }

        window.selectDay = function(day) {
            currentDay = Number(day);
            mapFilterMode = Number(day);
            renderAll();
            fitMapToCurrentDay();
        };

        function renderAll() {
            renderDayTabs();
            renderItinerary();
            renderMap();
            const checklistView = document.getElementById('checklistView');
            if (checklistView && !checklistView.classList.contains('hidden')) {
                renderPrepChecklist();
            }
            if (isAdminMode) {
                renderBudget();
            }
        }

        function updateDdayBadge() {
            const badge = document.getElementById('ddayBadge');
            if (!badge) return;
            const target = new Date('2027-01-06T00:00:00+09:00');
            const now = new Date();
            const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
            const diffDays = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
            if (diffDays > 0) badge.textContent = `D-${diffDays}`;
            else if (diffDays === 0) badge.textContent = 'D-DAY!';
            else badge.textContent = `D+${Math.abs(diffDays)}`;
        }

        window.sortDayByTime = function() {
            const dayItems = state.items.filter(i => Number(i.day) === Number(currentDay));
            const otherItems = state.items.filter(i => Number(i.day) !== Number(currentDay));
            dayItems.sort((a, b) => (a.time || '').localeCompare(b.time || ''));
            state.items = [...otherItems, ...dayItems];
            persistState();
            renderAll();
            showToast(`${currentDay}일차 일정을 시간순으로 정렬했습니다!`);
        };

        window.moveItem = function(id, dir) {
            const dayItems = getDayItems(currentDay);
            const idx = dayItems.findIndex(i => i.id === id);
            const targetIdx = idx + dir;
            if (idx < 0 || targetIdx < 0 || targetIdx >= dayItems.length) return;

            const idxA = state.items.findIndex(i => i.id === dayItems[idx].id);
            const idxB = state.items.findIndex(i => i.id === dayItems[targetIdx].id);
            const temp = state.items[idxA];
            state.items[idxA] = state.items[idxB];
            state.items[idxB] = temp;

            persistState();
            renderAll();
        };

        window.copyText = function(text, msg) {
            const temp = document.createElement('input');
            temp.value = text;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast(msg || '복사되었습니다!');
        };

        window.exportTripData = function() {
            const data = {
                roomCode: state.roomCode,
                totalBudget: state.totalBudget,
                mySplitRatio: state.mySplitRatio,
                items: state.items,
                prepChecklist: state.prepChecklist,
                exportedAt: new Date().toISOString()
            };
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `gangneung_trip_backup_${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('백업 파일(JSON)이 저장되었습니다!');
        };

        window.importTripData = function(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(reader.result);
                    if (Array.isArray(parsed.items)) {
                        state.items = parsed.items;
                        if (typeof parsed.totalBudget === 'number') state.totalBudget = parsed.totalBudget;
                        if (typeof parsed.mySplitRatio === 'number') state.mySplitRatio = parsed.mySplitRatio;
                        if (Array.isArray(parsed.prepChecklist)) state.prepChecklist = parsed.prepChecklist;
                        persistState();
                        renderAll();
                        closeShareModal();
                        showToast('백업 데이터를 성공적으로 복구했습니다!');
                    } else {
                        showToast('올바른 플래너 백업 파일이 아닙니다.');
                    }
                } catch (err) {
                    showToast('백업 파일을 읽는 중 오류가 발생했습니다.');
                }
            };
            reader.readAsText(file);
            e.target.value = '';
        };

        window.toggleTransportMode = function() {
            const order = ['car', 'transit', 'walk'];
            const labels = { car: '자동차', transit: '대중교통', walk: '도보' };
            const nextIdx = (order.indexOf(transportMode) + 1) % order.length;
            transportMode = order[nextIdx];
            const labelEl = document.getElementById('transportModeLabel');
            if (labelEl) labelEl.textContent = labels[transportMode];
            renderItinerary();
        };

        window.focusHotelOnMap = function() {
            if (!map) return;
            if (window.innerWidth < 1024) setMobileView('map');
            map.setView([HOTEL_INFO.lat, HOTEL_INFO.lng], 15, { animate: true });
        };

        window.focusItemOnMap = function(id) {
            const item = state.items.find(i => i.id === id);
            if (!item || !map) return;
            selectedItemId = id;
            if (window.innerWidth < 1024) setMobileView('map');
            map.setView([Number(item.lat), Number(item.lng)], 15, { animate: true });
            renderItinerary();
            renderMap();
        };

        function renderItinerary() {
            const listEl = document.getElementById('itineraryList');
            const summaryEl = document.getElementById('daySummaryBar');
            if (!listEl) return;

            // Update overall checklist progress bar
            const totalItems = state.items.length;
            const totalDone = state.items.filter(i => i.completed).length;
            const pct = totalItems > 0 ? Math.round((totalDone / totalItems) * 100) : 0;
            const oText = document.getElementById('overallProgressText');
            const oBar = document.getElementById('overallProgressBar');
            if (oText) oText.textContent = `${totalDone}/${totalItems} 완료 (${pct}%)`;
            if (oBar) oBar.style.width = `${pct}%`;

            const dayItems = getDayItems(currentDay);
            let totalKm = 0;
            let totalMin = 0;
            let totalCost = 0;

            let html = '';
            dayItems.forEach((item, idx) => {
                totalCost += Number(item.cost || 0);
                if (idx > 0) {
                    const prev = dayItems[idx - 1];
                    const km = haversineKm(Number(prev.lat), Number(prev.lng), Number(item.lat), Number(item.lng));
                    const min = estimateMinutes(km);
                    totalKm += km;
                    totalMin += min;
                    html += `
                        <div class="flex items-center gap-2 pl-5 py-0.5 text-[11px] text-slate-400">
                            <span class="w-0.5 h-3.5 bg-slate-200 rounded-full"></span>
                            <span>이동 약 ${km.toFixed(1)}km · ${min}분</span>
                        </div>
                    `;
                }

                const cat = CATEGORY_STYLE[item.category] || CATEGORY_STYLE['기타'];
                const naverUrl = `https://map.naver.com/p/search/${encodeURIComponent(item.title)}`;
                const kakaoUrl = `https://map.kakao.com/link/search/${encodeURIComponent(item.title)}`;
                const isSelected = selectedItemId === item.id;

                html += `
                    <div id="card-${item.id}" class="bg-white rounded-2xl p-3 border transition shadow-xs ${isSelected ? 'border-ocean-500 bg-ocean-50/40' : 'border-slate-200/80 hover:border-ocean-300'} ${item.completed ? 'opacity-65' : ''}">
                        <div class="flex items-start gap-2.5">
                            <button onclick="toggleItemCompleted('${item.id}')" class="mt-0.5 shrink-0 w-5 h-5 rounded-md border-2 flex items-center justify-center transition ${item.completed ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-300 bg-white hover:border-emerald-400'}" title="완료 체크">
                                ${item.completed ? '<i data-lucide="check" class="w-3.5 h-3.5"></i>' : ''}
                            </button>
                            <div class="flex-1 min-w-0 cursor-pointer" onclick="focusItemOnMap('${item.id}')">
                                <div class="flex items-center justify-between gap-2">
                                    <div class="flex items-center gap-1.5 flex-wrap">
                                        <span class="text-[11px] font-bold text-white px-1.5 py-0.5 rounded-md" style="background-color:${DAY_COLORS[currentDay]}">${idx + 1}</span>
                                        <span class="text-xs font-bold text-slate-700 font-mono">${item.time}</span>
                                        <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded-md border ${cat.bg} ${cat.text} ${cat.border}">${item.category}</span>
                                    </div>
                                    ${isAdminMode && item.cost > 0 ? `<span class="text-[11px] font-bold text-ocean-600 shrink-0">${formatKRW(item.cost)}</span>` : ''}
                                </div>
                                <h4 class="font-bold text-slate-800 text-sm mt-1 ${item.completed ? 'line-through text-slate-400' : ''}">${escapeHtml(item.title)}</h4>
                                ${item.address ? `<p class="text-[11px] text-slate-500 mt-0.5 truncate">${escapeHtml(item.address)}</p>` : ''}
                                ${item.notes ? `<p class="text-[11px] text-slate-600 bg-slate-50 rounded-lg px-2 py-1 mt-1.5">${escapeHtml(item.notes)}</p>` : ''}
                            </div>
                        </div>
                        <div class="flex items-center justify-between gap-2 mt-2.5 pt-2 border-t border-slate-100">
                            <div class="flex items-center gap-1.5">
                                <a href="${naverUrl}" target="_blank" rel="noopener noreferrer" class="text-[10px] font-bold px-2 py-1 rounded-lg bg-[#03C75A] text-white hover:bg-[#02b350] transition">네이버지도</a>
                                <a href="${kakaoUrl}" target="_blank" rel="noopener noreferrer" class="text-[10px] font-bold px-2 py-1 rounded-lg bg-[#FEE500] text-slate-900 hover:bg-[#f2da00] transition">카카오맵</a>
                            </div>
                            <div class="flex items-center gap-0.5">
                                <button onclick="moveItem('${item.id}', -1)" ${idx === 0 ? 'disabled' : ''} class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-slate-700 disabled:opacity-25 transition" title="위로 이동"><i data-lucide="chevron-up" class="w-3.5 h-3.5"></i></button>
                                <button onclick="moveItem('${item.id}', 1)" ${idx === dayItems.length - 1 ? 'disabled' : ''} class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-slate-700 disabled:opacity-25 transition" title="아래로 이동"><i data-lucide="chevron-down" class="w-3.5 h-3.5"></i></button>
                                <button onclick="editItem('${item.id}')" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-400 hover:text-ocean-600 transition" title="수정"><i data-lucide="pencil" class="w-3.5 h-3.5"></i></button>
                                <button onclick="deleteItem('${item.id}')" class="p-1.5 rounded-lg hover:bg-rose-50 text-slate-400 hover:text-rose-500 transition" title="삭제"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                            </div>
                        </div>
                    </div>
                `;
            });

            if (dayItems.length === 0) {
                html = '<div class="text-center py-10 text-xs text-slate-400">등록된 일정이 없습니다. 우측 상단에서 일정을 추가해 보세요!</div>';
            }
            listEl.innerHTML = html;

            if (summaryEl) {
                summaryEl.innerHTML = `
                    <span class="font-bold text-slate-700">총 ${dayItems.length}곳</span>
                    <span class="text-slate-500">이동 <strong class="text-slate-800">${totalKm.toFixed(1)}km</strong> · 약 <strong class="text-slate-800">${totalMin}분</strong></span>
                    <div class="flex items-center gap-1.5">
                        ${isAdminMode ? `<span class="font-bold text-ocean-600">${formatKRW(totalCost)}</span>` : ``}
                        <button type="button" onclick="sortDayByTime()" class="text-[10px] font-semibold px-2 py-0.5 rounded-md bg-slate-100 hover:bg-ocean-50 text-slate-600 hover:text-ocean-600 transition" title="시간순 정렬">시간순</button>
                    </div>
                `;
            }
            lucide.createIcons();
        }

        window.updateSplitRatio = function(val) {
            state.mySplitRatio = Number(val);
            persistState();
            renderBudget();
        };

        function renderBudget() {
            const paidMe = state.items.filter(i => i.payer === '소영').reduce((s, i) => s + Number(i.cost || 0), 0);
            const paidBf = state.items.filter(i => i.payer === '경준').reduce((s, i) => s + Number(i.cost || 0), 0);
            const paidJoint = state.items.filter(i => i.payer === '공동').reduce((s, i) => s + Number(i.cost || 0), 0);
            const spentTotal = paidMe + paidBf + paidJoint;

            const spentEl = document.getElementById('budgetSpentTotal');
            const targetEl = document.getElementById('budgetTargetText');
            const barEl = document.getElementById('budgetProgressBar');
            if (spentEl) spentEl.textContent = formatKRW(spentTotal);
            if (targetEl) targetEl.textContent = `목표 ${formatKRW(state.totalBudget)}`;
            if (barEl) {
                const pct = state.totalBudget > 0 ? Math.min(100, Math.round((spentTotal / state.totalBudget) * 100)) : 0;
                barEl.style.width = `${pct}%`;
            }

            const paidMeEl = document.getElementById('paidMe');
            const paidBfEl = document.getElementById('paidBf');
            const paidJointEl = document.getElementById('paidJoint');
            if (paidMeEl) paidMeEl.textContent = formatKRW(paidMe);
            if (paidBfEl) paidBfEl.textContent = formatKRW(paidBf);
            if (paidJointEl) paidJointEl.textContent = formatKRW(paidJoint);

            // Ratio-based settlement calculation
            const myRatio = Number(state.mySplitRatio ?? 50);
            const bfRatio = 100 - myRatio;
            const slider = document.getElementById('myRatioSlider');
            const rLabel = document.getElementById('ratioLabelText');
            const rVal = document.getElementById('myRatioValue');
            if (slider) slider.value = myRatio;
            if (rLabel) rLabel.textContent = `소영 ${myRatio}% : 경준 ${bfRatio}%`;
            if (rVal) rVal.textContent = `${myRatio}%`;

            const personalTotal = paidMe + paidBf;
            const myTarget = personalTotal * (myRatio / 100);
            const diff = paidMe - myTarget;
            const settleEl = document.getElementById('settlementResult');
            if (settleEl) {
                if (personalTotal === 0) {
                    settleEl.textContent = '개인 결제 내역을 입력하면 비율에 맞게 자동 계산됩니다.';
                } else if (Math.abs(diff) < 100) {
                    settleEl.textContent = `🎉 설정 비율(${myRatio}:${bfRatio})에 딱 맞게 정산되었어요!`;
                } else if (diff > 0) {
                    settleEl.innerHTML = `경준이 소영에게 <strong class="text-ocean-600">${formatKRW(Math.round(diff))}</strong> 보내면 정산 끝!`;
                } else {
                    settleEl.innerHTML = `소영이 경준에게 <strong class="text-ocean-600">${formatKRW(Math.round(Math.abs(diff)))}</strong> 보내면 정산 끝!`;
                }
            }

            // Category breakdown
            const catEl = document.getElementById('categoryBreakdownList');
            if (catEl) {
                const cats = {};
                state.items.forEach(i => {
                    const c = i.category || '기타';
                    cats[c] = (cats[c] || 0) + Number(i.cost || 0);
                });
                catEl.innerHTML = Object.entries(cats)
                    .sort((a, b) => b[1] - a[1])
                    .map(([cat, amt]) => {
                        const pct = spentTotal > 0 ? Math.round((amt / spentTotal) * 100) : 0;
                        return `
                            <div>
                                <div class="flex justify-between text-xs font-medium text-slate-600 mb-1">
                                    <span>${cat}</span>
                                    <span>${formatKRW(amt)} (${pct}%)</span>
                                </div>
                                <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden">
                                    <div class="h-full bg-ocean-500 rounded-full" style="width:${pct}%"></div>
                                </div>
                            </div>
                        `;
                    }).join('');
            }

            // Expense detail list
            const detailEl = document.getElementById('expenseDetailList');
            if (detailEl) {
                const paidItems = state.items.filter(i => Number(i.cost || 0) > 0);
                detailEl.innerHTML = paidItems.length === 0
                    ? '<div class="py-4 text-center text-slate-400">비용이 등록된 일정이 없습니다.</div>'
                    : paidItems.map(i => `
                        <div class="py-2 flex items-center justify-between gap-2">
                            <div class="min-w-0">
                                <div class="font-semibold text-slate-700 truncate">${escapeHtml(i.title)}</div>
                                <div class="text-[11px] text-slate-400">${i.day}일차 · ${i.category} · ${i.payer}</div>
                            </div>
                            <span class="font-bold text-slate-800 shrink-0">${formatKRW(i.cost)}</span>
                        </div>
                    `).join('');
            }
        }

        window.deletePrepItem = function(id) {
            state.prepChecklist = state.prepChecklist.filter(i => i.id !== id);
            persistState();
            renderPrepChecklist();
        };

        // ---- MAIN TABS (일정표 / 여행 체크리스트 / 경비·정산) ----
        window.switchMainTab = function(tab) {
            if (tab === 'budget' && !isAdminMode) {
                showToast('경비·정산은 관리자 전용 메뉴입니다.');
                return;
            }
            const views = {
                itinerary: document.getElementById('itineraryView'),
                checklist: document.getElementById('checklistView'),
                budget: document.getElementById('budgetView')
            };
            Object.entries(views).forEach(([key, el]) => {
                if (el) el.classList.toggle('hidden', key !== tab);
            });

            const btnIt = document.getElementById('tabBtnItinerary');
            const btnCl = document.getElementById('tabBtnChecklist');
            const btnBg = document.getElementById('tabBtnBudget');

            const activeClass = 'py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-ocean-600 shadow-sm transition flex items-center justify-center gap-1.5';
            const inactiveClass = 'py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-500 hover:text-slate-700 transition flex items-center justify-center gap-1.5';

            if (btnIt) btnIt.className = tab === 'itinerary' ? activeClass : inactiveClass;
            if (btnCl) btnCl.className = tab === 'checklist' ? activeClass : inactiveClass;
            if (btnBg) {
                if (!isAdminMode) {
                    btnBg.classList.add('hidden');
                } else {
                    btnBg.className = tab === 'budget'
                        ? 'shrink-0 px-2.5 py-2 rounded-xl bg-ocean-500 text-white text-[11px] font-semibold transition flex items-center gap-1 shadow-sm'
                        : 'shrink-0 px-2.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200/80 text-slate-500 hover:text-slate-700 text-[11px] font-semibold transition flex items-center gap-1';
                }
            }

            if (tab === 'checklist') renderPrepChecklist();
            if (tab === 'budget') renderBudget();
            lucide.createIcons();
        };

        // ---- TRAVEL PREP CHECKLIST (준비물 · 예약 · 확인) ----
        function getCurrentOwnerKey() {
            return isAdminMode ? 'admin' : 'guest';
        }

        function getVisiblePrepList() {
            const list = Array.isArray(state.prepChecklist) ? state.prepChecklist : [];
            const myOwner = getCurrentOwnerKey();
            return list.filter(item => {
                if (item.category !== '준비물') return true; // 예약·확인은 공동 공유
                return !item.owner || item.owner === myOwner; // 준비물은 본인 것만 표시
            });
        }

        function renderPrepChecklist() {
            const container = document.getElementById('prepChecklistContainer');
            const progressText = document.getElementById('prepProgressText');
            const progressBar = document.getElementById('prepProgressBar');
            if (!container) return;

            const list = getVisiblePrepList();
            const total = list.length;
            const done = list.filter(i => i.done).length;
            const pct = total > 0 ? Math.round((done / total) * 100) : 0;

            if (progressText) progressText.textContent = `${done}/${total} 완료 (${pct}%)`;
            if (progressBar) progressBar.style.width = `${pct}%`;

            const categories = ['예약', '확인', '준비물'];
            const catMeta = {
                '예약': { badge: 'bg-indigo-50 text-indigo-700 border-indigo-200', icon: 'ticket', label: '예약 (공유)' },
                '확인': { badge: 'bg-amber-50 text-amber-700 border-amber-200', icon: 'alert-circle', label: '확인 (공유)' },
                '준비물': { badge: 'bg-emerald-50 text-emerald-700 border-emerald-200', icon: 'backpack', label: '내 준비물 (비공개)' }
            };

            let html = '';
            categories.forEach(cat => {
                const items = list.filter(i => i.category === cat);
                if (items.length === 0) return;
                const meta = catMeta[cat];
                const catDone = items.filter(i => i.done).length;

                html += `
                    <div class="bg-white rounded-2xl border border-slate-200/80 p-3 shadow-xs">
                        <div class="flex items-center justify-between mb-2">
                            <span class="inline-flex items-center gap-1.5 text-xs font-bold px-2 py-0.5 rounded-lg border ${meta.badge}">
                                <i data-lucide="${meta.icon}" class="w-3.5 h-3.5"></i> ${meta.label}
                            </span>
                            <span class="text-[11px] font-semibold text-slate-400">${catDone}/${items.length}</span>
                        </div>
                        <div class="space-y-1.5">
                            ${items.map(item => `
                                <div class="flex items-center gap-2.5 px-2 py-1.5 rounded-xl hover:bg-slate-50 transition">
                                    <button onclick="togglePrepItem('${item.id}')" class="shrink-0 w-5 h-5 rounded-md border-2 flex items-center justify-center transition ${item.done ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-300 bg-white hover:border-emerald-400'}">
                                        ${item.done ? '<i data-lucide="check" class="w-3.5 h-3.5"></i>' : ''}
                                    </button>
                                    <span onclick="togglePrepItem('${item.id}')" class="flex-1 text-xs cursor-pointer ${item.done ? 'line-through text-slate-400' : 'text-slate-700 font-medium'}">${escapeHtml(item.text)}</span>
                                    <button onclick="deletePrepItem('${item.id}')" class="p-1 rounded-lg text-slate-300 hover:text-rose-500 hover:bg-rose-50 transition" title="삭제">
                                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                                    </button>
                                </div>
                            `).join('')}
                        </div>
                        <form onsubmit="addPrepItemInline(event, '${cat}')" class="mt-2.5 pt-2 border-t border-slate-100 flex items-center gap-1.5">
                            <input type="text" name="prepText" placeholder="${meta.label} 추가..." required
                                class="flex-1 min-w-0 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-2.5 py-1.5 text-xs outline-none focus:ring-2 focus:ring-ocean-500 transition">
                            <button type="submit" class="shrink-0 w-7 h-7 rounded-xl bg-slate-100 hover:bg-ocean-500 text-slate-600 hover:text-white flex items-center justify-center transition" title="${meta.label} 추가">
                                <i data-lucide="plus" class="w-4 h-4"></i>
                            </button>
                        </form>
                    </div>
                `;
            });

            if (list.length === 0) {
                html = '<div class="text-center py-10 text-xs text-slate-400">체크리스트 항목을 추가해 보세요!</div>';
            }

            container.innerHTML = html;
            lucide.createIcons();
        }

        window.togglePrepItem = function(id) {
            const item = state.prepChecklist.find(i => i.id === id);
            if (!item) return;
            item.done = !item.done;
            persistState();
            renderPrepChecklist();
        };

        window.addPrepItem = function(e) {
            e.preventDefault();
            const catEl = document.getElementById('newPrepCategory');
            const textEl = document.getElementById('newPrepText');
            const text = textEl ? textEl.value.trim() : '';
            if (!text) return;

            const category = catEl ? catEl.value : '준비물';
            const newItem = {
                id: `prep-${Date.now()}`,
                category,
                text,
                done: false
            };
            if (category === '준비물') {
                newItem.owner = getCurrentOwnerKey();
            }

            state.prepChecklist.push(newItem);
            if (textEl) textEl.value = '';
            persistState();
            renderPrepChecklist();
            showToast(category === '준비물' ? '내 비공개 준비물에 추가했습니다!' : '공유 체크리스트 항목을 추가했습니다!');
        };

        window.addPrepItemInline = function(e, category) {
            e.preventDefault();
            const input = e.target.querySelector('input[name="prepText"]');
            const text = input ? input.value.trim() : '';
            if (!text) return;

            const newItem = {
                id: `prep-${Date.now()}`,
                category,
                text,
                done: false
            };
            if (category === '준비물') {
                newItem.owner = getCurrentOwnerKey();
            }

            state.prepChecklist.push(newItem);
            persistState();
            renderPrepChecklist();
            showToast(category === '준비물' ? '내 비공개 준비물에 추가했습니다!' : '공유 체크리스트 항목을 추가했습니다!');
        };

        window.setMobileView = function(view) {
            const isList = view === 'list';
            const leftPanel = document.getElementById('leftPanel');
            const mapPanel = document.getElementById('mapPanel');
            if (leftPanel) leftPanel.classList.toggle('hidden', !isList);
            if (mapPanel) mapPanel.classList.toggle('hidden', isList);
            document.getElementById('mobileTabList').className = isList
                ? 'flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-ocean-500 text-white shadow-sm transition flex items-center justify-center gap-1.5'
                : 'flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-600 transition flex items-center justify-center gap-1.5';
            document.getElementById('mobileTabMap').className = !isList
                ? 'flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-ocean-500 text-white shadow-sm transition flex items-center justify-center gap-1.5'
                : 'flex-1 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-600 transition flex items-center justify-center gap-1.5';
            if (!isList && map) setTimeout(() => { map.invalidateSize(); fitMapToCurrentDay(); }, 150);
        };

        // ---- CRUD ITEMS ----
        window.openItemModal = function(dayOverride) {
            document.getElementById('itemForm').reset();
            document.getElementById('editItemId').value = '';
            document.getElementById('itemModalTitle').textContent = '새 일정 추가';
            document.getElementById('itemDay').value = dayOverride || currentDay;
            document.getElementById('itemModal').classList.remove('hidden');
        };

        window.closeItemModal = function() {
            document.getElementById('itemModal').classList.add('hidden');
        };

        window.applyPresetSpot = function(idx) {
            if (idx === '') return;
            const spot = PRESET_SPOTS[Number(idx)];
            if (!spot) return;
            document.getElementById('itemTitle').value = spot.title;
            document.getElementById('itemCategory').value = spot.category;
            document.getElementById('itemAddress').value = spot.address;
            document.getElementById('itemLat').value = spot.lat;
            document.getElementById('itemLng').value = spot.lng;
            document.getElementById('itemCost').value = spot.cost;
        };

        window.editItem = function(id) {
            const item = state.items.find(i => i.id === id);
            if (!item) return;
            document.getElementById('editItemId').value = item.id;
            document.getElementById('itemModalTitle').textContent = '일정 수정';
            document.getElementById('itemDay').value = item.day;
            document.getElementById('itemTime').value = item.time;
            document.getElementById('itemTitle').value = item.title;
            document.getElementById('itemCategory').value = item.category;
            document.getElementById('itemPayer').value = item.payer;
            document.getElementById('itemCost').value = item.cost || 0;
            document.getElementById('itemAddress').value = item.address || '';
            document.getElementById('itemLat').value = item.lat;
            document.getElementById('itemLng').value = item.lng;
            document.getElementById('itemNotes').value = item.notes || '';
            document.getElementById('itemModal').classList.remove('hidden');
        };

        window.saveItem = function(e) {
            e.preventDefault();
            const id = document.getElementById('editItemId').value || `item-${Date.now()}`;
            const newItem = {
                id,
                day: Number(document.getElementById('itemDay').value),
                time: document.getElementById('itemTime').value,
                title: document.getElementById('itemTitle').value.trim(),
                category: document.getElementById('itemCategory').value,
                payer: document.getElementById('itemPayer').value,
                cost: Number(document.getElementById('itemCost').value || 0),
                address: document.getElementById('itemAddress').value.trim(),
                lat: Number(document.getElementById('itemLat').value),
                lng: Number(document.getElementById('itemLng').value),
                notes: document.getElementById('itemNotes').value.trim()
            };

            const existingIdx = state.items.findIndex(i => i.id === id);
            if (existingIdx >= 0) state.items[existingIdx] = newItem;
            else state.items.push(newItem);

            currentDay = newItem.day;
            persistState();
            renderAll();
            closeItemModal();
            showToast(existingIdx >= 0 ? '일정이 수정되었습니다.' : '새 일정이 추가되었습니다!');
        };

        window.deleteItem = function(id) {
            state.items = state.items.filter(i => i.id !== id);
            persistState();
            renderAll();
            showToast('일정이 삭제되었습니다.');
        };

        window.toggleItemCompleted = function(id) {
            const item = state.items.find(i => i.id === id);
            if (!item) return;
            item.completed = !item.completed;
            persistState();
            renderDayTabs();
            renderItinerary();
        };

        window.editTotalBudget = function() {
            const input = prompt('총 여행 예산을 입력하세요 (원 단위):', state.totalBudget);
            if (input !== null && !isNaN(Number(input)) && Number(input) > 0) {
                state.totalBudget = Number(input);
                persistState();
                renderBudget();
                showToast('총 예산이 업데이트되었습니다.');
            }
        };

        // ---- IMPORT RESERVATIONS ----
        window.openImportModal = () => document.getElementById('importModal').classList.remove('hidden');
        window.closeImportModal = () => document.getElementById('importModal').classList.add('hidden');

        window.pasteSampleReservation = function() {
            document.getElementById('importTextArea').value =
`[예약 확정] 강릉 테라로사 커피공장 베이커리 클래스
일시: 2일차 16:30
결제금액: 28,000원
주소: 강원 강릉시 구정면 현천길 25

[예약 확정] 강릉 엄지네포장마차 꼬막비빔밥
일시: 1일차 19:00
결제금액: 37,000원
주소: 강원 강릉시 경강로2255번길 21`;
        };

        window.parseAndImportText = function() {
            const raw = document.getElementById('importTextArea').value.trim();
            if (!raw) return showToast('붙여넣을 예약 내역이 없습니다.');

            const blocks = raw.split(/\n\s*\n/);
            let added = 0;

            blocks.forEach((block, idx) => {
                const titleMatch = block.match(/\[.*?\]\s*(.+)/) || block.match(/^(.+)/);
                const dayMatch = block.match(/([1-3])일차/);
                const timeMatch = block.match(/(\d{1,2}:\d{2})/);
                const costMatch = block.match(/([\d,]+)\s*원/);
                const addrMatch = block.match(/주소\s*[:：]\s*(.+)/);

                const title = titleMatch ? titleMatch[1].trim() : `예약 일정 ${idx + 1}`;
                const day = dayMatch ? Number(dayMatch[1]) : currentDay;
                const time = timeMatch ? timeMatch[1].padStart(5, '0') : '14:00';
                const cost = costMatch ? Number(costMatch[1].replace(/,/g, '')) : 0;
                const address = addrMatch ? addrMatch[1].trim() : '강원 강릉시';

                // Simple keyword coord matching
                let lat = 37.754 + (Math.random() - 0.5) * 0.03;
                let lng = 128.898 + (Math.random() - 0.5) * 0.03;
                if (title.includes('테라로사')) { lat = 37.6947; lng = 128.8942; }
                else if (title.includes('세인트존스')) { lat = 37.7924; lng = 128.9209; }
                else if (title.includes('안목')) { lat = 37.7726; lng = 128.9472; }
                else if (title.includes('엄지네')) { lat = 37.7689; lng = 128.9056; }

                state.items.push({
                    id: `imp-${Date.now()}-${idx}`,
                    day,
                    time,
                    title,
                    category: title.includes('호텔') || title.includes('숙소') ? '숙소' : (title.includes('커피') || title.includes('카페') ? '카페' : '맛집'),
                    address,
                    lat,
                    lng,
                    cost,
                    payer: '공동',
                    notes: '예약 내역 자동 불러오기'
                });
                added++;
            });

            if (added > 0) {
                persistState();
                renderAll();
                closeImportModal();
                showToast(`${added}개의 예약 내역을 일정에 추가했습니다!`);
            }
        };

        window.handleFileImport = function(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    if (file.name.endsWith('.json')) {
                        const arr = JSON.parse(reader.result);
                        if (Array.isArray(arr)) {
                            state.items = state.items.concat(arr);
                            persistState();
                            renderAll();
                            closeImportModal();
                            showToast('JSON 예약 내역을 불러왔습니다!');
                        }
                    } else {
                        document.getElementById('importTextArea').value = reader.result;
                    }
                } catch (err) {
                    showToast('파일 형식을 확인해 주세요.');
                }
            };
            reader.readAsText(file);
        };

        // ---- SHARE MODAL ----
        window.openShareModal = () => document.getElementById('shareModal').classList.remove('hidden');
        window.closeShareModal = () => document.getElementById('shareModal').classList.add('hidden');

        window.changeRoomCode = function() {
            const code = document.getElementById('roomCodeInput').value.trim().toUpperCase();
            if (!code) return;
            state.roomCode = code;
            const headerCodeEl = document.getElementById('headerRoomCode');
            if (headerCodeEl) headerCodeEl.textContent = code;
            if (isFirebaseActive) subscribeToRoom(code);
            else { loadFromLocalStorage(); renderAll(); }
            updateSyncBadge(true, isFirebaseActive ? '실시간 동기화 중' : '로컬 자동 저장 중');
            closeShareModal();
            showToast(`여행 코드 [${code}]로 이동했습니다.`);
        };

        window.copyShareLink = function() {
            const url = `${window.location.origin}${window.location.pathname}?room=${state.roomCode}`;
            const temp = document.createElement('input');
            temp.value = url;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast(`초대 링크가 복사되었습니다! (코드: ${state.roomCode})`);
        };

        // ---- HELPERS ----
        function formatKRW(num) {
            return Number(num || 0).toLocaleString('ko-KR') + '원';
        }

        function escapeHtml(str) {
            return String(str).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
        }

        let toastTimer;
        function showToast(msg) {
            const el = document.getElementById('toast');
            document.getElementById('toastMessage').textContent = msg;
            el.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => el.classList.add('hidden'), 2600);
        }
    </script>
</body>
</html>
