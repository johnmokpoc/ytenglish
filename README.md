<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="유튜브 영어 마스터" />
  <title>유튜브 영어 마스터 v1.7</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --ink: #0f172a;
      --muted: #64748b;
      --line: #e2e8f0;
      --accent: #2563eb;
    }
    html, body {
      background: var(--bg);
      color: var(--ink);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    .card-3d {
      perspective: 1200px;
    }
    .card-inner {
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
    }
    .card-inner.is-flipped {
      transform: rotateY(180deg);
    }
    .card-face {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .card-back {
      transform: rotateY(180deg);
    }
    .chip-active {
      background: #0f172a !important;
      color: #ffffff !important;
      border-color: #0f172a !important;
    }
    .listening-pulse {
      animation: pulseRing 1.2s infinite;
    }
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.45); }
      70% { box-shadow: 0 0 0 10px rgba(239, 68, 68, 0); }
      100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <!-- 상단 헤더 -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200">
    <div class="max-w-3xl mx-auto px-4 h-14 flex items-center justify-between gap-2">
      <button type="button" data-action="go-home" class="flex items-center gap-2 text-left min-w-0">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-slate-900 text-white text-xs font-bold shrink-0">YT</span>
        <span class="font-bold text-slate-900 truncate text-sm sm:text-base">유튜브 영어 마스터</span>
        <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-blue-50 text-blue-700 border border-blue-200 shrink-0">v1.7</span>
      </button>
      <div class="flex items-center gap-1.5 shrink-0">
        <button type="button" data-action="open-view" data-view="sentences" class="px-2.5 py-1.5 rounded-lg text-xs font-medium bg-slate-100 hover:bg-slate-200 text-slate-700">
          문장 <span id="header-count" class="font-bold text-blue-600">0</span>
        </button>
        <button type="button" data-action="open-api-modal" class="px-2.5 py-1.5 rounded-lg text-xs font-medium border border-slate-200 hover:bg-slate-50 text-slate-700">
          API
        </button>
      </div>
    </div>
  </header>

  <!-- 전역 에러 배너 -->
  <div id="error-banner" class="hidden max-w-3xl w-full mx-auto px-4 pt-3">
    <div class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-xs flex items-center justify-between gap-2">
      <span id="error-banner-text"></span>
      <button type="button" data-action="dismiss-error" class="font-bold underline shrink-0">닫기</button>
    </div>
  </div>

  <!-- 메인 콘텐츠 -->
  <main class="flex-1 max-w-3xl w-full mx-auto px-4 py-5 space-y-5">
    <!-- 홈 런처 -->
    <section id="view-home" class="space-y-4">
      <div class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h1 class="text-lg sm:text-xl font-bold text-slate-900">오늘의 영어 학습</h1>
          <p class="text-xs sm:text-sm text-slate-500 mt-0.5">저장된 문장 <strong id="home-total" class="text-slate-800">0</strong>개 · 오답 누적 <strong id="home-wrong" class="text-rose-600">0</strong>개</p>
        </div>
        <div class="flex items-center gap-2">
          <button type="button" data-action="open-yt-modal" class="px-3 py-2 rounded-xl text-xs font-semibold bg-blue-600 hover:bg-blue-700 text-white">
            + 유튜브 추가
          </button>
          <button type="button" data-action="open-add-modal" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-900 hover:bg-slate-800 text-white">
            + 문장 추가
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <button type="button" data-action="open-view" data-view="typing" class="p-4 rounded-2xl bg-white border border-slate-200 hover:border-blue-400 text-left transition">
          <div class="flex items-center justify-between">
            <span class="text-base font-bold text-slate-900">통문장 암기</span>
            <span class="text-xs px-2 py-0.5 rounded-md bg-blue-50 text-blue-700 font-medium">키보드 · STT</span>
          </div>
          <p class="text-xs text-slate-500 mt-1.5">한국어 뜻을 보고 영어 문장 전체를 입력하고 채점합니다.</p>
        </button>

        <button type="button" data-action="open-view" data-view="blank" class="p-4 rounded-2xl bg-white border border-slate-200 hover:border-blue-400 text-left transition">
          <div class="flex items-center justify-between">
            <span class="text-base font-bold text-slate-900">빈칸 퀴즈</span>
            <span class="text-xs px-2 py-0.5 rounded-md bg-indigo-50 text-indigo-700 font-medium">2~4 빈칸 · STT</span>
          </div>
          <p class="text-xs text-slate-500 mt-1.5">핵심 단어 2~4개를 타이핑 또는 음성으로 맞춥니다.</p>
        </button>

        <button type="button" data-action="open-view" data-view="review" class="p-4 rounded-2xl bg-white border border-slate-200 hover:border-rose-400 text-left transition">
          <div class="flex items-center justify-between">
            <span class="text-base font-bold text-slate-900">오답 복습</span>
            <span id="home-review-badge" class="text-xs px-2 py-0.5 rounded-md bg-rose-50 text-rose-700 font-medium">0문제</span>
          </div>
          <p class="text-xs text-slate-500 mt-1.5">틀린 문장을 가중치 순서로 다시 암기하고 해설을 봅니다.</p>
        </button>

        <button type="button" data-action="open-view" data-view="flashcard" class="p-4 rounded-2xl bg-white border border-slate-200 hover:border-emerald-400 text-left transition">
          <div class="flex items-center justify-between">
            <span class="text-base font-bold text-slate-900">플래시카드</span>
            <span class="text-xs px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-700 font-medium">한 → 영</span>
          </div>
          <p class="text-xs text-slate-500 mt-1.5">앞면 한국어 뜻을 보고 뒤집어 영어 문장을 확인합니다.</p>
        </button>

        <button type="button" data-action="open-view" data-view="sentences" class="sm:col-span-2 p-4 rounded-2xl bg-white border border-slate-200 hover:border-slate-400 text-left transition">
          <div class="flex items-center justify-between">
            <span class="text-base font-bold text-slate-900">전체 문장 관리</span>
            <span class="text-xs px-2 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">추가 · 삭제 · 백업</span>
          </div>
          <p class="text-xs text-slate-500 mt-1.5">출처별 일괄 삭제, 전체 삭제, JSON 백업 및 복원을 관리합니다.</p>
        </button>
      </div>
    </section>

    <!-- 통문장 암기 / 오답 복습 공용 학습 뷰 -->
    <section id="view-study" class="hidden space-y-4">
      <div class="flex items-center justify-between">
        <button type="button" data-action="go-home" class="text-xs font-semibold text-slate-600 hover:text-slate-900">← 홈으로</button>
        <span id="study-mode-title" class="text-sm font-bold text-slate-900">통문장 암기</span>
        <span id="study-progress" class="text-xs font-semibold text-slate-500">0 / 0</span>
      </div>

      <div id="study-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-8 text-center space-y-3">
        <p id="study-empty-msg" class="text-sm text-slate-600">학습할 문장이 없습니다.</p>
        <button type="button" data-action="open-view" data-view="sentences" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">
          전체 문장으로 이동
        </button>
      </div>

      <div id="study-card" class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-6 space-y-4">
        <div class="flex items-center justify-between gap-2 text-xs text-slate-500">
          <span id="study-source" class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">출처</span>
          <div class="flex items-center gap-1.5">
            <button type="button" data-action="speak-current" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-medium">🔊 듣기</button>
            <button type="button" data-action="toggle-hint" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-medium">정답 보기</button>
          </div>
        </div>

        <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
          <p class="text-[11px] font-semibold text-slate-400 mb-1">한국어 뜻</p>
          <p id="study-ko" class="text-base sm:text-lg font-bold text-slate-900 leading-relaxed"></p>
        </div>

        <div id="study-answer-box" class="hidden p-3 rounded-xl bg-blue-50 border border-blue-200 text-sm font-semibold text-blue-900"></div>

        <div class="space-y-2">
          <div class="flex items-center justify-between">
            <label for="typing-input" class="text-xs font-semibold text-slate-600">영어 문장 전체 입력</label>
            <button type="button" data-action="stt-typing" data-stt-btn="typing" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200">
              🎤 음성 입력
            </button>
          </div>
          <textarea id="typing-input" rows="3" placeholder="영어로 문장 전체를 입력하거나 음성으로 말해 보세요." class="w-full rounded-xl border border-slate-300 focus:border-blue-500 focus:outline-none p-3 text-sm"></textarea>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button type="button" data-action="check-typing" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-blue-600 hover:bg-blue-700 text-white">채점하기</button>
          <button type="button" data-action="clear-typing" class="px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">다시 입력</button>
          <button type="button" data-action="next-study" class="ml-auto px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 hover:bg-slate-800 text-white">다음 문제 →</button>
        </div>

        <div id="typing-feedback" class="hidden p-3.5 rounded-xl border text-sm space-y-1.5"></div>
      </div>

      <!-- 제미나이에게 물어보기 패널 (즉시 답변) -->
      <div id="gemini-panel" class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="text-sm font-bold text-slate-900">✨ 제미나이에게 물어보기</span>
            <span id="gemini-mode-badge" class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 font-medium">내장 즉시 분석</span>
          </div>
          <button type="button" data-action="copy-gemini-answer" class="text-xs font-semibold text-slate-600 hover:text-slate-900">답변 복사</button>
        </div>

        <div class="flex flex-wrap gap-1.5">
          <button type="button" data-action="ask-preset" data-preset="toeic" data-chip="toeic" class="px-3 py-1.5 rounded-full text-xs font-semibold border border-slate-300 bg-white hover:bg-slate-50 text-slate-700">
            1. 토익(TOEIC) 관련 설명
          </button>
          <button type="button" data-action="ask-preset" data-preset="memory" data-chip="memory" class="px-3 py-1.5 rounded-full text-xs font-semibold border border-slate-300 bg-white hover:bg-slate-50 text-slate-700">
            2. 쉽게 암기하는 법
          </button>
          <button type="button" data-action="ask-preset" data-preset="usage" data-chip="usage" class="px-3 py-1.5 rounded-full text-xs font-semibold border border-slate-300 bg-white hover:bg-slate-50 text-slate-700">
            3. 주로 쓰이는 상황 &amp; 다른 표현
          </button>
          <button type="button" data-action="ask-preset" data-preset="all" data-chip="all" class="px-3 py-1.5 rounded-full text-xs font-semibold border border-blue-300 bg-blue-50 hover:bg-blue-100 text-blue-800">
            3가지 한번에 보기
          </button>
        </div>

        <div class="flex gap-2">
          <input id="gemini-custom-input" type="text" placeholder="이 문장에 대해 궁금한 점을 바로 물어보세요 (Enter)" class="flex-1 rounded-xl border border-slate-300 focus:border-blue-500 focus:outline-none px-3 py-2 text-sm" />
          <button type="button" data-action="ask-custom" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 hover:bg-slate-800 text-white shrink-0">
            질문하기
          </button>
        </div>

        <div id="gemini-answer-box" class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 leading-relaxed whitespace-pre-line">
          위 질문 칩을 누르거나 질문을 입력하면 즉시 답변이 표시됩니다.
        </div>
      </div>
    </section>

    <!-- 빈칸 퀴즈 (2~4개 다중 빈칸 + 개별 STT) -->
    <section id="view-blank" class="hidden space-y-4">
      <div class="flex items-center justify-between">
        <button type="button" data-action="go-home" class="text-xs font-semibold text-slate-600 hover:text-slate-900">← 홈으로</button>
        <span class="text-sm font-bold text-slate-900">빈칸 퀴즈 (2~4개)</span>
        <span id="blank-progress" class="text-xs font-semibold text-slate-500">0 / 0</span>
      </div>

      <div id="blank-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-8 text-center space-y-3">
        <p class="text-sm text-slate-600">빈칸 퀴즈를 만들 문장이 없습니다.</p>
        <button type="button" data-action="open-view" data-view="sentences" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">
          전체 문장으로 이동
        </button>
      </div>

      <div id="blank-card" class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-6 space-y-4">
        <div class="flex items-center justify-between gap-2 text-xs text-slate-500">
          <span id="blank-source" class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">출처</span>
          <button type="button" data-action="speak-blank" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-medium">🔊 듣기</button>
        </div>

        <p id="blank-ko" class="text-base font-bold text-slate-900"></p>
        <div id="blank-sentence" class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-base sm:text-lg leading-relaxed flex flex-wrap items-center gap-1.5"></div>

        <div id="blank-inputs" class="space-y-2.5"></div>

        <div class="flex flex-wrap items-center gap-2">
          <button type="button" data-action="check-blank" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-indigo-600 hover:bg-indigo-700 text-white">채점하기</button>
          <button type="button" data-action="next-blank" class="ml-auto px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 hover:bg-slate-800 text-white">다음 문제 →</button>
        </div>

        <div id="blank-feedback" class="hidden p-3.5 rounded-xl border text-sm space-y-1"></div>
      </div>
    </section>

    <!-- 플래시카드 (한 -> 영) -->
    <section id="view-flashcard" class="hidden space-y-4">
      <div class="flex items-center justify-between">
        <button type="button" data-action="go-home" class="text-xs font-semibold text-slate-600 hover:text-slate-900">← 홈으로</button>
        <span class="text-sm font-bold text-slate-900">플래시카드 (한 → 영)</span>
        <span id="flash-progress" class="text-xs font-semibold text-slate-500">0 / 0</span>
      </div>

      <div id="flash-empty" class="hidden bg-white border border-slate-200 rounded-2xl p-8 text-center space-y-3">
        <p class="text-sm text-slate-600">플래시카드로 볼 문장이 없습니다.</p>
        <button type="button" data-action="open-view" data-view="sentences" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">
          전체 문장으로 이동
        </button>
      </div>

      <div id="flash-card-wrap" class="space-y-3">
        <div class="card-3d cursor-pointer" data-action="flip-flashcard">
          <div id="flash-inner" class="card-inner relative min-h-[240px]">
            <div class="card-face absolute inset-0 bg-white border border-slate-200 rounded-2xl p-6 flex flex-col justify-between">
              <div class="flex items-center justify-between text-xs text-slate-400">
                <span id="flash-source">출처</span>
                <span>앞면 · 한국어 (탭하여 뒤집기)</span>
              </div>
              <p id="flash-ko" class="text-xl sm:text-2xl font-bold text-slate-900 text-center leading-snug"></p>
              <div class="text-center text-xs text-slate-400">영어로 말해본 뒤 카드를 뒤집어 보세요</div>
            </div>

            <div class="card-face card-back absolute inset-0 bg-slate-900 text-white rounded-2xl p-6 flex flex-col justify-between">
              <div class="flex items-center justify-between text-xs text-slate-300">
                <span>뒷면 · 영어</span>
                <button type="button" data-action="speak-flash" class="px-2.5 py-1 rounded-lg bg-white/15 hover:bg-white/25 text-white font-medium">🔊 듣기</button>
              </div>
              <div class="text-center space-y-2">
                <p id="flash-en" class="text-lg sm:text-xl font-bold leading-snug"></p>
                <p id="flash-ko-back" class="text-xs text-slate-300"></p>
              </div>
              <div class="text-center text-xs text-slate-400">탭하여 앞면으로 돌아가기</div>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-3 gap-2">
          <button type="button" data-action="flash-wrong" class="py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200">
            헷갈림 (+오답)
          </button>
          <button type="button" data-action="flash-master" class="py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200">
            암기 완료
          </button>
          <button type="button" data-action="next-flash" class="py-2.5 rounded-xl text-xs sm:text-sm font-semibold bg-slate-900 hover:bg-slate-800 text-white">
            다음 카드 →
          </button>
        </div>
      </div>
    </section>

    <!-- 전체 문장 관리 -->
    <section id="view-sentences" class="hidden space-y-4">
      <div class="flex items-center justify-between">
        <button type="button" data-action="go-home" class="text-xs font-semibold text-slate-600 hover:text-slate-900">← 홈으로</button>
        <span class="text-sm font-bold text-slate-900">전체 문장 관리</span>
        <span id="sentences-total-label" class="text-xs font-semibold text-slate-500">0개</span>
      </div>

      <div class="bg-white border border-slate-200 rounded-2xl p-4 space-y-3">
        <div class="flex flex-wrap gap-2">
          <button type="button" data-action="open-add-modal" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">+ 문장 추가</button>
          <button type="button" data-action="open-yt-modal" class="px-3 py-2 rounded-xl text-xs font-semibold bg-blue-600 text-white">+ 유튜브 추가</button>
          <button type="button" data-action="export-json" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">JSON 백업</button>
          <label class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 cursor-pointer">
            JSON 복원
            <input id="import-json-input" type="file" accept="application/json" class="hidden" />
          </label>
          <button type="button" data-action="delete-all" class="ml-auto px-3 py-2 rounded-xl text-xs font-semibold bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200">
            전체 삭제
          </button>
        </div>

        <div id="source-chips" class="flex flex-wrap gap-1.5"></div>
      </div>

      <div id="sentences-list" class="space-y-2"></div>
    </section>
  </main>

  <footer class="max-w-3xl w-full mx-auto px-4 py-5 text-center text-xs text-slate-400">
    유튜브 영어 마스터 v1.7 · 로컬 저장소(yt_eng_master_v1_7)
  </footer>

  <!-- 단건/일괄 수동 추가 모달 -->
  <div id="modal-add" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-5 space-y-3 shadow-xl">
      <div class="flex items-center justify-between">
        <h2 id="add-modal-title" class="text-base font-bold text-slate-900">문장 추가</h2>
        <button type="button" data-action="close-modals" class="text-slate-400 hover:text-slate-700 text-lg font-bold">×</button>
      </div>
      <input id="edit-sentence-id" type="hidden" />
      <div>
        <label class="block text-xs font-semibold text-slate-600 mb-1">출처 (비우면 수동입력 v1, v2... 자동 부여)</label>
        <input id="add-source-input" type="text" placeholder="예: 수동입력 v1" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
      </div>
      <div>
        <label class="block text-xs font-semibold text-slate-600 mb-1">한 줄에 하나씩 "영어 문장 | 한국어 해석" 형식</label>
        <textarea id="add-bulk-input" rows="6" placeholder="I need to cut back on coffee. | 커피를 줄여야겠어.&#10;Let's wrap things up early. | 일찍 마무리하자." class="w-full rounded-xl border border-slate-300 p-3 text-sm"></textarea>
      </div>
      <div class="flex justify-end gap-2 pt-1">
        <button type="button" data-action="close-modals" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700">취소</button>
        <button type="button" data-action="save-manual-sentences" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">저장</button>
      </div>
    </div>
  </div>

  <!-- 유튜브 추가 모달 -->
  <div id="modal-yt" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-5 space-y-3 shadow-xl">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-bold text-slate-900">유튜브 문장 추가</h2>
        <button type="button" data-action="close-modals" class="text-slate-400 hover:text-slate-700 text-lg font-bold">×</button>
      </div>
      <div class="flex gap-2">
        <input id="yt-url-input" type="text" placeholder="유튜브 링크 붙여넣기 (youtu.be / watch?v=)" class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-sm" />
        <button type="button" data-action="yt-fetch-meta" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-800 shrink-0">제목 조회</button>
      </div>
      <div class="flex items-center justify-between text-xs text-slate-500">
        <span id="yt-source-preview">출처 자동 배정: 유튜브 v1</span>
        <button type="button" data-action="yt-copy-prompt" class="text-blue-600 font-semibold hover:underline">Gemini 프롬프트 복사</button>
      </div>
      <div>
        <label class="block text-xs font-semibold text-slate-600 mb-1">영어 문장 | 한국어 해석 (한 줄에 하나씩)</label>
        <textarea id="yt-lines-input" rows="6" placeholder="I came across a great deal. | 괜찮은 특가를 우연히 발견했어." class="w-full rounded-xl border border-slate-300 p-3 text-sm"></textarea>
      </div>
      <div class="flex justify-end gap-2 pt-1">
        <button type="button" data-action="close-modals" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700">취소</button>
        <button type="button" data-action="save-yt-sentences" class="px-4 py-2 rounded-xl text-xs font-semibold bg-blue-600 text-white">등록하기</button>
      </div>
    </div>
  </div>

  <!-- API 키 설정 모달 -->
  <div id="modal-api" class="hidden fixed inset-0 z-50 bg-slate-950/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-3 shadow-xl">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-bold text-slate-900">Gemini API 키 설정 (선택)</h2>
        <button type="button" data-action="close-modals" class="text-slate-400 hover:text-slate-700 text-lg font-bold">×</button>
      </div>
      <p class="text-xs text-slate-500 leading-relaxed">
        키가 없어도 내장 분석기가 즉시 답변합니다. 키를 저장하면 <code class="bg-slate-100 px-1 rounded">gemini-2.5-flash</code> 실시간 답변을 함께 사용합니다.
      </p>
      <input id="gemini-api-key-input" type="password" placeholder="AIza..." class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
      <div class="flex justify-between items-center pt-1">
        <button type="button" data-action="clear-api-key" class="text-xs text-rose-600 font-semibold hover:underline">키 삭제</button>
        <div class="flex gap-2">
          <button type="button" data-action="close-modals" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700">닫기</button>
          <button type="button" data-action="save-api-key" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white">저장</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'yt_eng_master_v1_7';
      const LEGACY_KEYS = ['yt_eng_master_v1_6', 'yt_eng_master_v1_5', 'yt_eng_master_v1_4'];
      const API_KEY_STORAGE = 'yt_eng_master_gemini_key';

      const state = {
        view: 'home',
        studyMode: 'typing',
        sentences: [],
        sourceFilter: 'ALL',
        studyQueue: [],
        studyIndex: 0,
        blankQueue: [],
        blankIndex: 0,
        blankTargets: [],
        flashQueue: [],
        flashIndex: 0,
        ytSourceMap: {},
        ytCounter: 0,
        manualCounter: 0,
        activeChip: null,
        lastGeminiAnswer: '',
        recognition: null,
        activeSttBtn: null
      };

      function showError(msg) {
        const banner = document.getElementById('error-banner');
        const text = document.getElementById('error-banner-text');
        if (banner && text) {
          text.textContent = msg;
          banner.classList.remove('hidden');
        }
      }

      window.onerror = function (message) {
        showError('오류가 발생했습니다: ' + message);
      };
      window.addEventListener('unhandledrejection', function (event) {
        showError('비동기 오류가 발생했습니다: ' + (event.reason && event.reason.message ? event.reason.message : event.reason));
      });

      function loadState() {
        let raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          for (const k of LEGACY_KEYS) {
            const old = localStorage.getItem(k);
            if (old) {
              raw = old;
              break;
            }
          }
        }
        if (raw) {
          try {
            const parsed = JSON.parse(raw);
            state.sentences = Array.isArray(parsed.sentences) ? parsed.sentences : [];
            state.ytSourceMap = parsed.ytSourceMap || {};
            state.ytCounter = Number(parsed.ytCounter) || 0;
            state.manualCounter = Number(parsed.manualCounter) || 0;
          } catch (_) {
            state.sentences = [];
          }
        }
      }

      function saveState() {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          sentences: state.sentences,
          ytSourceMap: state.ytSourceMap,
          ytCounter: state.ytCounter,
          manualCounter: state.manualCounter
        }));
        renderStats();
      }

      function uid() {
        return 's_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 7);
      }

      function normalizeText(s) {
        return (s || '').toLowerCase().replace(/[^a-z0-9'\s]/g, ' ').replace(/\s+/g, ' ').trim();
      }

      function extractVideoId(url) {
        if (!url) return '';
        const m = url.match(/(?:v=|youtu\.be\/|shorts\/|embed\/)([A-Za-z0-9_-]{6,})/);
        return m ? m[1] : '';
      }

      function getOrCreateYtSource(url) {
        const vid = extractVideoId(url) || url.trim();
        if (!vid) {
          state.ytCounter += 1;
          return '유튜브 v' + state.ytCounter;
        }
        if (state.ytSourceMap[vid]) return state.ytSourceMap[vid];
        state.ytCounter += 1;
        const label = '유튜브 v' + state.ytCounter;
        state.ytSourceMap[vid] = label;
        return label;
      }

      function getNextManualSource(customSource) {
        const trimmed = (customSource || '').trim();
        if (trimmed) return trimmed;
        state.manualCounter += 1;
        return '수동입력 v' + state.manualCounter;
      }

      function parseLines(rawText, source) {
        const lines = (rawText || '').split(/\r?\n/).map(l => l.trim()).filter(Boolean);
        const items = [];
        for (const line of lines) {
          const parts = line.split('|');
          if (parts.length < 2) continue;
          const en = parts[0].trim();
          const ko = parts.slice(1).join('|').trim();
          if (!en || !ko) continue;
          items.push({
            id: uid(),
            en,
            ko,
            source,
            wrongCount: 0,
            correctCount: 0
          });
        }
        return items;
      }

      function renderStats() {
        const total = state.sentences.length;
        const wrongItems = state.sentences.filter(s => (s.wrongCount || 0) > 0);
        const wrongSum = state.sentences.reduce((acc, s) => acc + (s.wrongCount || 0), 0);
        document.getElementById('header-count').textContent = total;
        document.getElementById('home-total').textContent = total;
        document.getElementById('home-wrong').textContent = wrongSum;
        document.getElementById('home-review-badge').textContent = wrongItems.length + '문제';
      }

      function switchView(viewName) {
        state.view = viewName;
        const map = {
          home: 'view-home',
          typing: 'view-study',
          review: 'view-study',
          blank: 'view-blank',
          flashcard: 'view-flashcard',
          sentences: 'view-sentences'
        };
        Object.values(map).forEach(id => document.getElementById(id).classList.add('hidden'));
        const targetId = map[viewName] || 'view-home';
        document.getElementById(targetId).classList.remove('hidden');

        if (viewName === 'typing' || viewName === 'review') {
          state.studyMode = viewName;
          initStudyQueue();
        } else if (viewName === 'blank') {
          initBlankQueue();
        } else if (viewName === 'flashcard') {
          initFlashQueue();
        } else if (viewName === 'sentences') {
          renderSentencesView();
        }
        renderStats();
      }

      function shuffle(arr) {
        const copy = arr.slice();
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [copy[i], copy[j]] = [copy[j], copy[i]];
        }
        return copy;
      }

      function currentStudyItem() {
        return state.studyQueue[state.studyIndex] || null;
      }

      function initStudyQueue() {
        const isReview = state.studyMode === 'review';
        document.getElementById('study-mode-title').textContent = isReview ? '오답 복습' : '통문장 암기';
        const pool = isReview
          ? state.sentences.filter(s => (s.wrongCount || 0) > 0).sort((a, b) => (b.wrongCount || 0) - (a.wrongCount || 0))
          : shuffle(state.sentences).slice(0, 7);

        state.studyQueue = pool;
        state.studyIndex = 0;

        if (!pool.length) {
          document.getElementById('study-empty').classList.remove('hidden');
          document.getElementById('study-card').classList.add('hidden');
          document.getElementById('gemini-panel').classList.add('hidden');
          document.getElementById('study-empty-msg').textContent = isReview
            ? '아직 오답으로 기록된 문장이 없습니다.'
            : '학습할 문장이 없습니다. 전체 문장에서 추가해 주세요.';
          document.getElementById('study-progress').textContent = '0 / 0';
          return;
        }

        document.getElementById('study-empty').classList.add('hidden');
        document.getElementById('study-card').classList.remove('hidden');
        document.getElementById('gemini-panel').classList.remove('hidden');
        renderStudyItem();
      }

      function renderStudyItem() {
        const item = currentStudyItem();
        if (!item) return;
        document.getElementById('study-progress').textContent = (state.studyIndex + 1) + ' / ' + state.studyQueue.length;
        document.getElementById('study-source').textContent = item.source || '수동입력';
        document.getElementById('study-ko').textContent = item.ko;
        document.getElementById('study-answer-box').classList.add('hidden');
        document.getElementById('study-answer-box').textContent = item.en;
        document.getElementById('typing-input').value = '';
        document.getElementById('typing-feedback').classList.add('hidden');
        state.activeChip = null;
        updateChipStyles();
        updateGeminiBadge();
      }

      function updateGeminiBadge() {
        const key = (localStorage.getItem(API_KEY_STORAGE) || '').trim();
        const badge = document.getElementById('gemini-mode-badge');
        if (key) {
          badge.textContent = 'Gemini 2.5 Flash 연동';
          badge.className = 'text-[11px] px-2 py-0.5 rounded-full bg-blue-50 text-blue-700 border border-blue-200 font-medium';
        } else {
          badge.textContent = '내장 즉시 분석';
          badge.className = 'text-[11px] px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 font-medium';
        }
      }

      function updateChipStyles() {
        document.querySelectorAll('[data-chip]').forEach(btn => {
          btn.classList.toggle('chip-active', btn.dataset.chip === state.activeChip);
        });
      }

      function buildLocalAnalysis(item, kind, customQuestion) {
        const en = item.en;
        const ko = item.ko;
        const words = en.replace(/[^A-Za-z'\s-]/g, '').split(/\s+/).filter(Boolean);
        const phrasal = en.match(/\b(cut back|cross out|go with|come out|come around|put up with|come across|bring out|get ahead|look down on|pick out|show off|set aside|hold off|give in|fall behind|figure out|do without|check out|check up on|get away with|look into|set apart|end up|work on|put together|top off|move on|catch up|count on|stand out|shop around|settle for|take up|take away|think over|find out|give away|blend in|fill out|fit in|get around|mix up|point out|stick around|tap into|get across|come up with|pass out|pick up|pay off|talk into|walk away|throw up|look up|go ahead|go for|pop up|set up|stop by|come down with|go around|mess up|bring up|rush into|rely on|care for|make out|run into|look after|miss out|turn around|get by|walk through|work out|look up to|wear out|turn out|pull off|take on|talk out of|fall for|turn down|get back|settle down|take off|wrap up|go through|go away|pass away|get to|carry on|get over|go against|hold back|run out|pass around|stock up|make up for|fall apart|get into|give up|stand up for|go over|take after|get along|make up|get together|call off|move up|stick to|go off|throw on|stand up to|leave out|keep up with|put off|sort out|throw away)\b/gi);
        const verbHint = phrasal && phrasal.length ? phrasal.join(', ') : words.slice(0, 3).join(' ');

        const toeicPart = [
          '1. 토익(TOEIC) 관련 설명',
          '• 핵심 표현: ' + verbHint,
          '• 문장 구조: "' + ko + '" 뜻을 전달하는 실무·회화형 구문으로, Part 5/6 빈칸이나 Part 2/3 대화 패러프레이징에 자주 등장합니다.',
          '• 포인트: 시제와 전치사/부사 결합을 통째로 묶어 기억하세요.'
        ].join('\n');

        const memoryPart = [
          '2. 쉽게 암기하는 법',
          '• 덩어리(Chunk) 분리: ' + en,
          '• 3단계 루틴: (1) 한국어 "' + ko + '"를 먼저 떠올리기 → (2) 🔊 듣기로 강세 1회 확인 → (3) 핵심 동사구(' + verbHint + ')만 입에 붙이기.'
        ].join('\n');

        const usagePart = [
          '3. 주로 쓰이는 상황 & 다른 표현',
          '• 활용 상황: 일상 대화, 동료와의 협업, 상황 공유 시 자연스럽게 쓸 수 있습니다.',
          '• 대체 뉘앙스: 문맥에 따라 격식을 높이려면 동사구를 단음절/라틴계 동사로 바꾸고, 구어에서는 축약형과 강세를 살려 말합니다.'
        ].join('\n');

        if (kind === 'toeic') return toeicPart;
        if (kind === 'memory') return memoryPart;
        if (kind === 'usage') return usagePart;
        if (kind === 'all') return [toeicPart, '', memoryPart, '', usagePart].join('\n');
        return [
          '질문: ' + customQuestion,
          '대상 문장: ' + en + ' (' + ko + ')',
          '• 핵심 요약: 이 문장은 "' + ko + '"라는 의미로, ' + verbHint + ' 표현의 쓰임새를 익히기에 좋습니다.',
          '• 실전 팁: 원어민 음성을 들으며 문장 끝 억양과 연결 발음을 함께 따라 해 보세요.'
        ].join('\n');
      }

      async function askGemini(kind, customQuestion) {
        const item = currentStudyItem();
        if (!item) return;
        const box = document.getElementById('gemini-answer-box');
        const instantText = buildLocalAnalysis(item, kind, customQuestion);
        state.lastGeminiAnswer = instantText;
        box.textContent = instantText;

        const apiKey = (localStorage.getItem(API_KEY_STORAGE) || '').trim();
        if (!apiKey) return;

        const promptMap = {
          toeic: '토익 관점에서 이 문장의 핵심 문법/어휘/출제 포인트를 짧고 명확하게 설명해줘.',
          memory: '이 문장을 쉽게 암기하는 법을 단계별로 알려줘.',
          usage: '이 문장이 주로 쓰이는 상황과 대체 표현을 알려줘.',
          all: '1. 토익 관련 설명, 2. 쉽게 암기하는 법, 3. 주로 쓰이는 상황 & 다른 표현을 순서대로 정리해줘.'
        };
        const instruction = customQuestion || promptMap[kind] || promptMap.all;

        try {
          const res = await fetch(
            'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=' + encodeURIComponent(apiKey),
            {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify({
                contents: [{
                  parts: [{
                    text: '영어 문장: ' + item.en + '\n한국어 뜻: ' + item.ko + '\n요청: ' + instruction
                  }]
                }]
              })
            }
          );
          if (!res.ok) return;
          const data = await res.json();
          const text = data && data.candidates && data.candidates[0] && data.candidates[0].content && data.candidates[0].content.parts
            ? data.candidates[0].content.parts.map(p => p.text || '').join('\n').trim()
            : '';
          if (text) {
            state.lastGeminiAnswer = text;
            box.textContent = text;
          }
        } catch (_) {
          // 내장 즉시 분석 답변 유지
        }
      }

      function speak(text) {
        if (!('speechSynthesis' in window) || !text) return;
        window.speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(text);
        u.lang = 'en-US';
        u.rate = 0.95;
        window.speechSynthesis.speak(u);
      }

      function startStt(target, inputEl, btnEl) {
        const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (!SpeechRec) {
          showError('이 브라우저는 음성 인식(STT)을 지원하지 않습니다.');
          return;
        }
        if (state.recognition) {
          try { state.recognition.stop(); } catch (_) {}
        }
        const rec = new SpeechRec();
        rec.lang = 'en-US';
        rec.interimResults = false;
        rec.maxAlternatives = 1;
        state.recognition = rec;
        state.activeSttBtn = btnEl;
        if (btnEl) btnEl.classList.add('listening-pulse');

        rec.onresult = function (ev) {
          const transcript = ev.results[0][0].transcript || '';
          if (target === 'typing') {
            inputEl.value = transcript;
          } else if (target === 'blank-word') {
            inputEl.value = transcript.trim();
          }
        };
        rec.onerror = function (ev) {
          showError('음성 인식 오류: ' + (ev.error || '다시 시도해 주세요.'));
        };
        rec.onend = function () {
          if (state.activeSttBtn) state.activeSttBtn.classList.remove('listening-pulse');
          state.activeSttBtn = null;
        };
        rec.start();
      }

      function checkTyping() {
        const item = currentStudyItem();
        if (!item) return;
        const userAns = document.getElementById('typing-input').value;
        const fb = document.getElementById('typing-feedback');
        const ok = normalizeText(userAns) === normalizeText(item.en);
        const target = state.sentences.find(s => s.id === item.id);

        if (ok) {
          if (target) target.correctCount = (target.correctCount || 0) + 1;
          fb.className = 'p-3.5 rounded-xl border bg-emerald-50 border-emerald-200 text-emerald-900 text-sm space-y-1';
          fb.innerHTML = '<div class="font-bold">정답입니다!</div><div>' + escapeHtml(item.en) + '</div>';
        } else {
          if (target) target.wrongCount = (target.wrongCount || 0) + 1;
          item.wrongCount = (item.wrongCount || 0) + 1;
          fb.className = 'p-3.5 rounded-xl border bg-rose-50 border-rose-200 text-rose-900 text-sm space-y-1';
          fb.innerHTML = '<div class="font-bold">다시 확인해 보세요. (오답 기록됨)</div><div>정답: ' + escapeHtml(item.en) + '</div>';
        }
        fb.classList.remove('hidden');
        saveState();
      }

      // 빈칸 퀴즈 (2~4개)
      function initBlankQueue() {
        const pool = shuffle(state.sentences).slice(0, 7);
        state.blankQueue = pool;
        state.blankIndex = 0;
        if (!pool.length) {
          document.getElementById('blank-empty').classList.remove('hidden');
          document.getElementById('blank-card').classList.add('hidden');
          document.getElementById('blank-progress').textContent = '0 / 0';
          return;
        }
        document.getElementById('blank-empty').classList.add('hidden');
        document.getElementById('blank-card').classList.remove('hidden');
        renderBlankItem();
      }

      function pickBlankIndices(tokens) {
        const candidateIdx = [];
        tokens.forEach((t, idx) => {
          const clean = t.replace(/[^A-Za-z']/g, '');
          if (clean.length >= 2) candidateIdx.push(idx);
        });
        if (!candidateIdx.length) return [0];
        const desired = Math.min(candidateIdx.length, Math.max(2, Math.min(4, Math.floor(candidateIdx.length / 2) || 2)));
        const step = candidateIdx.length / desired;
        const chosen = [];
        for (let i = 0; i < desired; i++) {
          const idx = candidateIdx[Math.min(candidateIdx.length - 1, Math.floor(i * step + (i % 2 === 0 ? 0 : 0.4)))];
          if (!chosen.includes(idx)) chosen.push(idx);
        }
        return chosen.slice(0, 4);
      }

      function renderBlankItem() {
        const item = state.blankQueue[state.blankIndex];
        if (!item) return;
        document.getElementById('blank-progress').textContent = (state.blankIndex + 1) + ' / ' + state.blankQueue.length;
        document.getElementById('blank-source').textContent = item.source || '수동입력';
        document.getElementById('blank-ko').textContent = item.ko;
        document.getElementById('blank-feedback').classList.add('hidden');

        const tokens = item.en.split(/\s+/);
        const indices = pickBlankIndices(tokens);
        state.blankTargets = indices.map((tokenIdx, i) => ({
          num: i + 1,
          tokenIdx,
          answer: tokens[tokenIdx].replace(/^[^A-Za-z0-9']+|[^A-Za-z0-9']+$/g, '')
        }));

        const sentenceEl = document.getElementById('blank-sentence');
        sentenceEl.innerHTML = tokens.map((tok, idx) => {
          const hit = state.blankTargets.find(t => t.tokenIdx === idx);
          if (hit) {
            return '<span class="px-2 py-0.5 rounded-md bg-indigo-100 text-indigo-900 font-bold border border-indigo-300">[' + hit.num + '] ____</span>';
          }
          return '<span>' + escapeHtml(tok) + '</span>';
        }).join(' ');

        const inputsEl = document.getElementById('blank-inputs');
        inputsEl.innerHTML = state.blankTargets.map(t => (
          '<div class="flex items-center gap-2">' +
            '<span class="text-xs font-bold text-indigo-700 w-14 shrink-0">빈칸 ' + t.num + '</span>' +
            '<input data-blank-num="' + t.num + '" type="text" placeholder="단어 입력" class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-sm" />' +
            '<button type="button" data-action="stt-blank" data-blank-num="' + t.num + '" class="px-3 py-2 rounded-xl text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200 shrink-0">🎤 말하기</button>' +
          '</div>'
        )).join('');
      }

      function checkBlank() {
        const item = state.blankQueue[state.blankIndex];
        if (!item) return;
        let allOk = true;
        const details = [];
        state.blankTargets.forEach(t => {
          const input = document.querySelector('[data-blank-num="' + t.num + '"]');
          const val = input ? input.value.trim() : '';
          const ok = normalizeText(val) === normalizeText(t.answer);
          if (!ok) allOk = false;
          details.push('빈칸 ' + t.num + ': ' + (ok ? '정답' : '오답 (정답: ' + t.answer + ')'));
        });

        const target = state.sentences.find(s => s.id === item.id);
        if (target) {
          if (allOk) target.correctCount = (target.correctCount || 0) + 1;
          else target.wrongCount = (target.wrongCount || 0) + 1;
        }
        saveState();

        const fb = document.getElementById('blank-feedback');
        fb.className = 'p-3.5 rounded-xl border text-sm space-y-1 ' + (allOk ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-rose-50 border-rose-200 text-rose-900');
        fb.innerHTML = '<div class="font-bold">' + (allOk ? '모두 정답입니다!' : '일부 빈칸이 틀렸습니다.') + '</div><div>' + escapeHtml(details.join(' · ')) + '</div><div class="text-xs opacity-80">전체 문장: ' + escapeHtml(item.en) + '</div>';
        fb.classList.remove('hidden');
      }

      // 플래시카드 (한 -> 영)
      function initFlashQueue() {
        state.flashQueue = shuffle(state.sentences);
        state.flashIndex = 0;
        if (!state.flashQueue.length) {
          document.getElementById('flash-empty').classList.remove('hidden');
          document.getElementById('flash-card-wrap').classList.add('hidden');
          document.getElementById('flash-progress').textContent = '0 / 0';
          return;
        }
        document.getElementById('flash-empty').classList.add('hidden');
        document.getElementById('flash-card-wrap').classList.remove('hidden');
        renderFlashItem();
      }

      function renderFlashItem() {
        const item = state.flashQueue[state.flashIndex];
        if (!item) return;
        document.getElementById('flash-inner').classList.remove('is-flipped');
        document.getElementById('flash-progress').textContent = (state.flashIndex + 1) + ' / ' + state.flashQueue.length;
        document.getElementById('flash-source').textContent = item.source || '수동입력';
        document.getElementById('flash-ko').textContent = item.ko;
        document.getElementById('flash-en').textContent = item.en;
        document.getElementById('flash-ko-back').textContent = item.ko;
      }

      // 전체 문장 관리
      function renderSentencesView() {
        const sources = Array.from(new Set(state.sentences.map(s => s.source || '수동입력')));
        const chipsEl = document.getElementById('source-chips');
        chipsEl.innerHTML = ['ALL', ...sources].map(src => {
          const active = state.sourceFilter === src;
          const label = src === 'ALL' ? '전체 (' + state.sentences.length + ')' : src;
          const delBtn = src !== 'ALL'
            ? ' <span data-action="delete-source" data-source="' + escapeAttr(src) + '" class="ml-1 text-rose-600 font-bold">×</span>'
            : '';
          return '<button type="button" data-action="filter-source" data-source="' + escapeAttr(src) + '" class="px-2.5 py-1 rounded-full text-xs font-semibold border ' +
            (active ? 'bg-slate-900 text-white border-slate-900' : 'bg-white text-slate-700 border-slate-300') + '">' +
            escapeHtml(label) + delBtn + '</button>';
        }).join('');

        const list = state.sourceFilter === 'ALL'
          ? state.sentences
          : state.sentences.filter(s => (s.source || '수동입력') === state.sourceFilter);

        document.getElementById('sentences-total-label').textContent = list.length + '개';
        const listEl = document.getElementById('sentences-list');
        if (!list.length) {
          listEl.innerHTML = '<div class="bg-white border border-slate-200 rounded-2xl p-6 text-center text-sm text-slate-500">등록된 문장이 없습니다. + 문장 추가 또는 + 유튜브 추가를 눌러 보세요.</div>';
          return;
        }
        listEl.innerHTML = list.map(s => (
          '<div class="bg-white border border-slate-200 rounded-xl p-3.5 flex items-start justify-between gap-3">' +
            '<div class="min-w-0 space-y-1">' +
              '<div class="flex items-center gap-2 text-[11px] text-slate-400">' +
                '<span class="px-1.5 py-0.5 rounded bg-slate-100 text-slate-600 font-medium">' + escapeHtml(s.source || '수동입력') + '</span>' +
                (s.wrongCount ? '<span class="text-rose-600 font-semibold">오답 ' + s.wrongCount + '</span>' : '') +
              '</div>' +
              '<p class="text-sm font-bold text-slate-900 break-words">' + escapeHtml(s.en) + '</p>' +
              '<p class="text-xs text-slate-600 break-words">' + escapeHtml(s.ko) + '</p>' +
            '</div>' +
            '<div class="flex items-center gap-1.5 shrink-0">' +
              '<button type="button" data-action="edit-sentence" data-id="' + escapeAttr(s.id) + '" class="px-2 py-1 rounded-lg text-xs bg-slate-100 hover:bg-slate-200 text-slate-700">수정</button>' +
              '<button type="button" data-action="delete-sentence" data-id="' + escapeAttr(s.id) + '" class="px-2 py-1 rounded-lg text-xs bg-rose-50 hover:bg-rose-100 text-rose-700">삭제</button>' +
            '</div>' +
          '</div>'
        )).join('');
      }

      function escapeHtml(str) {
        return String(str || '').replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
      }
      function escapeAttr(str) {
        return escapeHtml(str).replace(/`/g, '&#96;');
      }

      function closeModals() {
        ['modal-add', 'modal-yt', 'modal-api'].forEach(id => document.getElementById(id).classList.add('hidden'));
      }

      function openAddModal(editId) {
        closeModals();
        const editInput = document.getElementById('edit-sentence-id');
        const srcInput = document.getElementById('add-source-input');
        const bulkInput = document.getElementById('add-bulk-input');
        const titleEl = document.getElementById('add-modal-title');
        if (editId) {
          const item = state.sentences.find(s => s.id === editId);
          if (!item) return;
          titleEl.textContent = '문장 수정';
          editInput.value = item.id;
          srcInput.value = item.source || '';
          bulkInput.value = item.en + ' | ' + item.ko;
        } else {
          titleEl.textContent = '문장 추가';
          editInput.value = '';
          srcInput.value = '';
          bulkInput.value = '';
        }
        document.getElementById('modal-add').classList.remove('hidden');
      }

      function openYtModal() {
        closeModals();
        document.getElementById('yt-url-input').value = '';
        document.getElementById('yt-lines-input').value = '';
        document.getElementById('yt-source-preview').textContent = '출처 자동 배정: 유튜브 v' + (state.ytCounter + 1);
        document.getElementById('modal-yt').classList.remove('hidden');
      }

      function openApiModal() {
        closeModals();
        document.getElementById('gemini-api-key-input').value = localStorage.getItem(API_KEY_STORAGE) || '';
        document.getElementById('modal-api').classList.remove('hidden');
      }

      // 이벤트 위임
      document.addEventListener('click', function (e) {
        const btn = e.target.closest('[data-action]');
        if (!btn) return;
        const action = btn.dataset.action;

        switch (action) {
          case 'go-home':
            switchView('home');
            break;
          case 'open-view':
            switchView(btn.dataset.view || 'home');
            break;
          case 'dismiss-error':
            document.getElementById('error-banner').classList.add('hidden');
            break;
          case 'open-add-modal':
            openAddModal(null);
            break;
          case 'edit-sentence':
            openAddModal(btn.dataset.id);
            break;
          case 'open-yt-modal':
            openYtModal();
            break;
          case 'open-api-modal':
            openApiModal();
            break;
          case 'close-modals':
            closeModals();
            break;
          case 'save-api-key':
            localStorage.setItem(API_KEY_STORAGE, document.getElementById('gemini-api-key-input').value.trim());
            updateGeminiBadge();
            closeModals();
            break;
          case 'clear-api-key':
            localStorage.removeItem(API_KEY_STORAGE);
            document.getElementById('gemini-api-key-input').value = '';
            updateGeminiBadge();
            break;
          case 'save-manual-sentences': {
            const editId = document.getElementById('edit-sentence-id').value;
            const rawSrc = document.getElementById('add-source-input').value;
            const rawBulk = document.getElementById('add-bulk-input').value;
            if (editId) {
              const parsed = parseLines(rawBulk, rawSrc.trim() || '수동입력');
              const target = state.sentences.find(s => s.id === editId);
              if (target && parsed[0]) {
                target.en = parsed[0].en;
                target.ko = parsed[0].ko;
                target.source = rawSrc.trim() || target.source;
              }
            } else {
              const src = getNextManualSource(rawSrc);
              const added = parseLines(rawBulk, src);
              if (!added.length) {
                showError('형식을 확인해 주세요: "영어 문장 | 한국어 해석"');
                return;
              }
              state.sentences.unshift(...added);
            }
            saveState();
            closeModals();
            if (state.view === 'sentences') renderSentencesView();
            break;
          }
          case 'yt-fetch-meta': {
            const url = document.getElementById('yt-url-input').value.trim();
            const vid = extractVideoId(url);
            const existing = vid && state.ytSourceMap[vid];
            document.getElementById('yt-source-preview').textContent = '출처 자동 배정: ' + (existing || ('유튜브 v' + (state.ytCounter + 1)));
            break;
          }
          case 'yt-copy-prompt': {
            const url = document.getElementById('yt-url-input').value.trim();
            const prompt = '아래 유튜브 영상에서 핵심 영어 문장을 뽑아 한 줄에 하나씩 "영어 문장 | 한국어 해석" 형식으로만 출력해줘.\n' + url;
            if (navigator.clipboard && navigator.clipboard.writeText) {
              navigator.clipboard.writeText(prompt).catch(() => {});
            }
            break;
          }
          case 'save-yt-sentences': {
            const url = document.getElementById('yt-url-input').value.trim();
            const lines = document.getElementById('yt-lines-input').value;
            const src = getOrCreateYtSource(url);
            const added = parseLines(lines, src);
            if (!added.length) {
              showError('등록할 문장이 없습니다. "영어 문장 | 한국어 해석" 형식으로 입력해 주세요.');
              return;
            }
            state.sentences.unshift(...added);
            saveState();
            closeModals();
            if (state.view === 'sentences') renderSentencesView();
            break;
          }
          case 'delete-sentence': {
            const id = btn.dataset.id;
            state.sentences = state.sentences.filter(s => s.id !== id);
            saveState();
            renderSentencesView();
            break;
          }
          case 'delete-source': {
            e.stopPropagation();
            const src = btn.dataset.source;
            state.sentences = state.sentences.filter(s => (s.source || '수동입력') !== src);
            if (state.sourceFilter === src) state.sourceFilter = 'ALL';
            saveState();
            renderSentencesView();
            break;
          }
          case 'filter-source': {
            state.sourceFilter = btn.dataset.source || 'ALL';
            renderSentencesView();
            break;
          }
          case 'delete-all': {
            state.sentences = [];
            state.ytSourceMap = {};
            state.ytCounter = 0;
            state.manualCounter = 0;
            state.sourceFilter = 'ALL';
            saveState();
            renderSentencesView();
            break;
          }
          case 'export-json': {
            const blob = new Blob([JSON.stringify({
              version: '1.7',
              exportedAt: new Date().toISOString(),
              sentences: state.sentences,
              ytSourceMap: state.ytSourceMap,
              ytCounter: state.ytCounter,
              manualCounter: state.manualCounter
            }, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = 'youtube-english-master-v1.7-backup-' + new Date().toISOString().slice(0, 10) + '.json';
            a.click();
            URL.revokeObjectURL(a.href);
            break;
          }
          case 'speak-current': {
            const item = currentStudyItem();
            if (item) speak(item.en);
            break;
          }
          case 'toggle-hint':
            document.getElementById('study-answer-box').classList.toggle('hidden');
            break;
          case 'stt-typing':
            startStt('typing', document.getElementById('typing-input'), btn);
            break;
          case 'check-typing':
            checkTyping();
            break;
          case 'clear-typing':
            document.getElementById('typing-input').value = '';
            document.getElementById('typing-feedback').classList.add('hidden');
            break;
          case 'next-study':
            state.studyIndex = (state.studyIndex + 1) % state.studyQueue.length;
            renderStudyItem();
            break;
          case 'ask-preset': {
            const preset = btn.dataset.preset;
            state.activeChip = btn.dataset.chip || preset;
            updateChipStyles();
            askGemini(preset, '');
            break;
          }
          case 'ask-custom': {
            const q = document.getElementById('gemini-custom-input').value.trim();
            if (!q) return;
            state.activeChip = null;
            updateChipStyles();
            askGemini('custom', q);
            break;
          }
          case 'copy-gemini-answer':
            if (navigator.clipboard && navigator.clipboard.writeText && state.lastGeminiAnswer) {
              navigator.clipboard.writeText(state.lastGeminiAnswer).catch(() => {});
            }
            break;
          case 'speak-blank': {
            const item = state.blankQueue[state.blankIndex];
            if (item) speak(item.en);
            break;
          }
          case 'stt-blank': {
            const num = btn.dataset.blankNum;
            const input = document.querySelector('[data-blank-num="' + num + '"]');
            if (input) startStt('blank-word', input, btn);
            break;
          }
          case 'check-blank':
            checkBlank();
            break;
          case 'next-blank':
            state.blankIndex = (state.blankIndex + 1) % state.blankQueue.length;
            renderBlankItem();
            break;
          case 'flip-flashcard':
            document.getElementById('flash-inner').classList.toggle('is-flipped');
            break;
          case 'speak-flash': {
            e.stopPropagation();
            const item = state.flashQueue[state.flashIndex];
            if (item) speak(item.en);
            break;
          }
          case 'flash-wrong': {
            const item = state.flashQueue[state.flashIndex];
            if (item) {
              const target = state.sentences.find(s => s.id === item.id);
              if (target) target.wrongCount = (target.wrongCount || 0) + 1;
              saveState();
            }
            state.flashIndex = (state.flashIndex + 1) % state.flashQueue.length;
            renderFlashItem();
            break;
          }
          case 'flash-master': {
            const item = state.flashQueue[state.flashIndex];
            if (item) {
              const target = state.sentences.find(s => s.id === item.id);
              if (target) target.correctCount = (target.correctCount || 0) + 1;
              saveState();
            }
            state.flashIndex = (state.flashIndex + 1) % state.flashQueue.length;
            renderFlashItem();
            break;
          }
          case 'next-flash':
            state.flashIndex = (state.flashIndex + 1) % state.flashQueue.length;
            renderFlashItem();
            break;
        }
      });

      document.addEventListener('DOMContentLoaded', function () {
        loadState();
        renderStats();
        updateGeminiBadge();

        const customInput = document.getElementById('gemini-custom-input');
        if (customInput) {
          customInput.addEventListener('keydown', function (e) {
            if (e.key === 'Enter') {
              e.preventDefault();
              const q = customInput.value.trim();
              if (!q) return;
              state.activeChip = null;
              updateChipStyles();
              askGemini('custom', q);
            }
          });
        }

        const importInput = document.getElementById('import-json-input');
        if (importInput) {
          importInput.addEventListener('change', function (e) {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function () {
              try {
                const data = JSON.parse(String(reader.result || '{}'));
                if (Array.isArray(data.sentences)) {
                  state.sentences = data.sentences;
                  state.ytSourceMap = data.ytSourceMap || {};
                  state.ytCounter = Number(data.ytCounter) || 0;
                  state.manualCounter = Number(data.manualCounter) || 0;
                  saveState();
                  renderSentencesView();
                }
              } catch (_) {
                showError('JSON 파일을 불러오지 못했습니다.');
              }
            };
            reader.readAsText(file, 'utf-8');
            importInput.value = '';
          });
        }
      });
    })();
  </script>
</body>
</html>
