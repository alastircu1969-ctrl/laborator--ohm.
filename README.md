[intex.htm.html](https://github.com/user-attachments/files/36977975/intex.htm.html)
<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Test Rapid: Acordul Adjectivului – Clasa a IV-a</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Fredoka (titluri prietenoase) și Nunito (text foarte clar) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    body {
      font-family: 'Nunito', sans-serif;
      background-color: #fff9ed;
      background-image:
        radial-gradient(#fcd34d 1.5px, transparent 1.5px),
        radial-gradient(#f9a8d4 1.5px, #fff9ed 1.5px);
      background-size: 32px 32px;
      background-position: 0 0, 16px 16px;
      color: #1e293b;
    }

    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }

    @keyframes popIn {
      0% { transform: scale(0.93); opacity: 0; }
      70% { transform: scale(1.02); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }

    @keyframes bounceGentle {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }

    @keyframes shakeSoft {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-5px); }
      50% { transform: translateX(5px); }
      75% { transform: translateX(-3px); }
    }

    .animate-pop {
      animation: popIn 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .animate-bounce-gentle {
      animation: bounceGentle 2.8s ease-in-out infinite;
    }

    .animate-shake {
      animation: shakeSoft 0.35s ease-in-out;
    }

    .card-elevated {
      box-shadow: 0 12px 28px -6px rgba(245, 158, 11, 0.16), 0 4px 12px -4px rgba(15, 23, 42, 0.06);
    }

    .btn-press {
      transition: transform 0.12s ease, box-shadow 0.15s ease, background-color 0.15s ease;
    }
    .btn-press:active {
      transform: translateY(2px);
    }
  </style>
</head>
<body class="min-h-screen py-6 px-4 sm:py-10 selection:bg-amber-200 selection:text-amber-900">

  <!-- Notificare vizuală flotantă (înlocuiește alert) -->
  <div id="toastBox" class="fixed top-4 right-4 z-50 hidden max-w-xs sm:max-w-sm rounded-2xl bg-slate-900 text-white px-4 py-3 shadow-2xl border-2 border-amber-400 flex items-center gap-3 animate-pop">
    <span id="toastEmoji" class="text-2xl">✨</span>
    <p id="toastText" class="text-xs sm:text-sm font-bold leading-snug"></p>
  </div>

  <main class="max-w-3xl mx-auto space-y-6">

    <!-- ===================================================================== -->
    <!-- 1. ANTETUL DIDACTIC COMPACT                                           -->
    <!-- ===================================================================== -->
    <header class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-orange-500 via-amber-500 to-yellow-500 text-white p-6 sm:p-7 card-elevated border-4 border-white">
      <div class="absolute -right-8 -top-8 w-36 h-36 rounded-full bg-white/15 blur-xl pointer-events-none"></div>
      <div class="absolute -left-8 -bottom-10 w-36 h-36 rounded-full bg-rose-500/20 blur-xl pointer-events-none"></div>

      <div class="relative z-10 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div class="space-y-2">
          <div class="flex flex-wrap items-center gap-2">
            <span class="px-3 py-1 rounded-full bg-white text-orange-700 font-extrabold text-xs uppercase tracking-wider shadow-xs">
              📚 Limba și literatura română
            </span>
            <span class="px-3 py-1 rounded-full bg-slate-900/20 text-white font-extrabold text-xs uppercase tracking-wider">
              🎓 Clasa a IV-a
            </span>
          </div>

          <h1 class="font-display text-2xl sm:text-3xl font-bold leading-tight drop-shadow-xs">
            Adjectivul. Acordul adjectivului cu substantivul (în gen și număr)
          </h1>

          <p class="text-xs sm:text-sm text-amber-50 font-semibold leading-relaxed">
            <strong class="text-white">Unitatea de competență:</strong> Utilizarea formelor flexionare ale părților de vorbire în diferite contexte de comunicare orală și scrisă.
          </p>
        </div>

        <div class="self-start sm:self-center shrink-0 bg-white/20 backdrop-blur-xs border border-white/30 rounded-2xl p-3.5 text-center">
          <span class="text-4xl block animate-bounce-gentle">🎯</span>
          <span class="font-display text-xs font-bold uppercase tracking-wide block mt-1">Test Rapid</span>
          <span class="text-xs font-extrabold text-amber-100">5 întrebări</span>
        </div>
      </div>

      <!-- Instrucțiuni scurte + Câmp opțional pentru numele elevului -->
      <div class="relative z-10 mt-5 pt-4 border-t border-white/25 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <p class="text-xs sm:text-sm font-bold text-white flex items-center gap-2">
          <span class="text-lg">💡</span>
          <span>Citește cu atenție fiecare enunț și alege varianta corectă de acord!</span>
        </p>

        <div class="flex items-center gap-2 shrink-0">
          <label for="studentNameInput" class="text-xs font-extrabold text-amber-100 whitespace-nowrap">Nume elev:</label>
          <input
            type="text"
            id="studentNameInput"
            placeholder="Opțional (ex: Maria)"
            class="w-44 sm:w-48 px-3 py-1.5 rounded-xl bg-white/95 text-slate-800 placeholder-slate-400 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-slate-900/30 shadow-xs"
          />
        </div>
      </div>
    </header>

    <!-- ===================================================================== -->
    <!-- 2. BARA DE PROGRES ȘI SCOR LIVE                                       -->
    <!-- ===================================================================== -->
    <section id="progressSection" class="rounded-2xl bg-white p-4 sm:p-5 border-2 border-amber-200 card-elevated space-y-2.5">
      <div class="flex items-center justify-between text-xs sm:text-sm font-extrabold">
        <span id="progressLabel" class="text-slate-700">Întrebarea 1 din 5</span>
        <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-900">
          ⭐ Scor curent: <span id="liveScore" class="text-orange-600">0</span> / 5
        </span>
      </div>

      <div class="w-full h-3.5 bg-slate-100 rounded-full overflow-hidden p-0.5 border border-slate-200">
        <div
          id="progressBarFill"
          class="h-full rounded-full bg-gradient-to-r from-orange-400 via-amber-500 to-emerald-500 transition-all duration-500"
          style="width: 20%"
        ></div>
      </div>

      <!-- Buline indicator pentru cele 5 întrebări -->
      <div id="stepDots" class="flex items-center justify-center gap-2 pt-1">
        <!-- Generat dinamic din JS -->
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 3. CARDUL INTERACTIV AL ÎNTREBĂRII CURENTE                            -->
    <!-- ===================================================================== -->
    <section id="quizCard" class="rounded-3xl bg-white p-6 sm:p-8 border-2 border-sky-200 card-elevated animate-pop space-y-6">
      <!-- Eticheta categoriei gramaticale -->
      <div class="flex flex-wrap items-center justify-between gap-2">
        <span id="questionTopicBadge" class="px-3.5 py-1 rounded-full bg-sky-100 text-sky-800 font-extrabold text-xs">
          Tema întrebării
        </span>
        <span id="questionEmoji" class="text-3xl">🌸</span>
      </div>

      <!-- Enunțul întrebării -->
      <h2 id="questionText" class="font-display text-xl sm:text-2xl font-bold text-slate-800 leading-snug">
        Se încarcă întrebarea...
      </h2>

      <!-- Lista variantelor de răspuns (grilă) -->
      <div id="optionsContainer" class="grid grid-cols-1 gap-3">
        <!-- Generat dinamic din JS -->
      </div>

      <!-- Zona de feedback instantaneu -->
      <div id="feedbackBox" class="hidden rounded-2xl p-4 sm:p-5 border-2 animate-pop">
        <div class="flex items-start gap-3">
          <span id="feedbackIcon" class="text-2xl sm:text-3xl shrink-0">✅</span>
          <div>
            <h3 id="feedbackTitle" class="font-display text-lg font-bold">Bravo! Răspuns corect!</h3>
            <p id="feedbackExplanation" class="text-xs sm:text-sm font-semibold mt-1 leading-relaxed"></p>
          </div>
        </div>
      </div>

      <!-- Buton navigare la întrebarea următoare / Finalizare -->
      <div class="flex items-center justify-between pt-2 border-t border-slate-100">
        <button
          onclick="restartQuiz(true)"
          class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 font-extrabold text-xs cursor-pointer transition"
          title="Reîncepe testul de la prima întrebare"
        >
          ↺ Reîncepe
        </button>

        <button
          id="nextBtn"
          onclick="handleNextQuestion()"
          disabled
          class="btn-press px-6 py-3 rounded-2xl bg-gradient-to-r from-sky-500 to-indigo-600 disabled:from-slate-300 disabled:to-slate-300 text-white font-extrabold text-sm shadow-md disabled:shadow-none cursor-pointer disabled:cursor-not-allowed flex items-center gap-2"
        >
          <span id="nextBtnLabel">Următoarea întrebare</span>
          <span>➔</span>
        </button>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 4. ECRANUL DE FINAL CU CALIFICATIV, INSIGNĂ ȘI DOVADA REZULTATULUI    -->
    <!-- ===================================================================== -->
    <section id="resultScreen" class="hidden rounded-3xl bg-white p-6 sm:p-8 border-4 border-emerald-300 card-elevated animate-pop space-y-6">
      <div class="text-center space-y-3">
        <div id="finalBadgeIcon" class="w-24 h-24 mx-auto rounded-full bg-gradient-to-tr from-amber-400 via-orange-500 to-rose-500 text-white flex items-center justify-center text-5xl shadow-lg border-4 border-white animate-bounce-gentle">
          🏆
        </div>

        <span id="finalBadgeTitle" class="inline-block px-4 py-1 rounded-full bg-amber-100 text-amber-900 font-extrabold text-xs uppercase tracking-wider">
          Insigna: Maestru al Acordului Gramatical
        </span>

        <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-800">
          Felicitări, <span id="finalStudentName" class="text-orange-600">Exploratorule</span>!
        </h2>

        <p id="finalMessage" class="text-sm sm:text-base text-slate-600 max-w-xl mx-auto font-semibold">
          Ai finalizat testul rapid despre acordul adjectivului cu substantivul!
        </p>
      </div>

      <!-- Carduri statistice: Scor + Calificativ școlar -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div class="rounded-2xl bg-gradient-to-br from-sky-50 to-indigo-50 p-5 border-2 border-sky-200 text-center">
          <span class="text-xs font-extrabold uppercase text-sky-700 tracking-wider">Punctajul obținut</span>
          <div id="finalScoreValue" class="font-display text-4xl font-bold text-indigo-700 mt-1">5 / 5</div>
          <span id="finalPercentValue" class="text-xs font-bold text-slate-500">100% răspunsuri corecte</span>
        </div>

        <div class="rounded-2xl bg-gradient-to-br from-emerald-50 to-teal-50 p-5 border-2 border-emerald-200 text-center">
          <span class="text-xs font-extrabold uppercase text-emerald-700 tracking-wider">Calificativul școlar</span>
          <div id="finalGradeValue" class="font-display text-3xl sm:text-4xl font-bold text-emerald-700 mt-1">Foarte Bine</div>
          <span class="text-xs font-bold text-emerald-600">Evaluare clasa a IV-a</span>
        </div>
      </div>

      <!-- Recapitulare rapidă a celor 5 întrebări -->
      <div class="rounded-2xl bg-slate-50 p-4 sm:p-5 border border-slate-200 space-y-2.5">
        <h3 class="font-display text-base font-bold text-slate-800 flex items-center gap-2">
          <span>📋</span>
          <span>Recapitularea răspunsurilor tale:</span>
        </h3>
        <div id="reviewSummaryList" class="space-y-2 text-xs sm:text-sm">
          <!-- Generat dinamic din JS -->
        </div>
      </div>

      <!-- Previzualizare Dovadă + Butoane de acțiune -->
      <div class="rounded-2xl bg-amber-50/70 p-4 border border-amber-200 space-y-3">
        <p class="text-xs font-extrabold text-amber-900 uppercase">📜 Dovada rezultatului (pentru portofoliu / profesor):</p>
        <pre id="proofPreviewText" class="text-xs text-slate-700 bg-white p-3.5 rounded-xl border border-amber-200 whitespace-pre-wrap font-sans leading-relaxed"></pre>

        <div class="flex flex-wrap items-center justify-center gap-3 pt-1">
          <button
            onclick="copyProof()"
            class="btn-press px-5 py-3 rounded-2xl bg-gradient-to-r from-indigo-600 to-blue-600 hover:from-indigo-700 hover:to-blue-700 text-white font-extrabold text-xs sm:text-sm shadow-md cursor-pointer flex items-center gap-2"
          >
            <span>📋</span>
            <span>Copiază dovada</span>
          </button>

          <button
            onclick="downloadProofTxt()"
            class="btn-press px-5 py-3 rounded-2xl bg-white hover:bg-amber-100 text-amber-950 border-2 border-amber-300 font-extrabold text-xs sm:text-sm cursor-pointer flex items-center gap-2"
          >
            <span>💾</span>
            <span>Descarcă fișa (.txt)</span>
          </button>

          <button
            onclick="restartQuiz(true)"
            class="btn-press px-5 py-3 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-600 hover:to-teal-700 text-white font-extrabold text-xs sm:text-sm shadow-md cursor-pointer flex items-center gap-2"
          >
            <span>🔀</span>
            <span>Reîncepe testul (amestecat)</span>
          </button>
        </div>
      </div>
    </section>

  </main>

  <footer class="max-w-3xl mx-auto mt-8 text-center text-xs font-bold text-slate-500">
    Limba și literatura română • Clasa a IV-a • Exersare interactivă ✨
  </footer>

  <!-- ======================================================================= -->
  <!-- LOGICA JAVASCRIPT A TESTULUI INTERACTIV                                 -->
  <!-- ======================================================================= -->
  <script>
    // Cele 5 întrebări esențiale conform cerințelor didactice
    const QUESTIONS_BANK = [
      {
        id: 'q1',
        topic: '1. Substantiv feminin plural',
        emoji: '🌸',
        question: 'Alege forma corectă a adjectivului din paranteză: „În grădina bunicii au înflorit multe flori ... (parfumat).”',
        options: [
          'parfumat',
          'parfumată',
          'parfumați',
          'parfumate'
        ],
        correct: 'parfumate',
        explanation: 'Substantivul „flori” este de genul feminin (o floare – două flori) și la numărul plural, deci adjectivul primește forma „parfumate”.'
      },
      {
        id: 'q2',
        topic: '2. Caz limită: Substantiv neutru plural',
        emoji: '✏️',
        question: 'Cum realizăm corect acordul la plural pentru substantivul neutru „creion” (un creion – două creioane)?',
        options: [
          'două creioane colorați',
          'două creioane colorate',
          'doi creioane colorate',
          'două creioane colorat'
        ],
        correct: 'două creioane colorate',
        explanation: 'Substantivele neutre numără la singular ca masculinul (un creion colorat), dar la plural ca femininul (două creioane colorate)!'
      },
      {
        id: 'q3',
        topic: '3. Adjectivul înaintea substantivului',
        emoji: '📖',
        question: 'Completează enunțul când adjectivul stă înaintea substantivului: „... (frumos) povești ale copilăriei ne încântă mereu.”',
        options: [
          'Frumoasele',
          'Frumoasa',
          'Frumoșii',
          'Frumosul'
        ],
        correct: 'Frumoasele',
        explanation: 'Când adjectivul stă înaintea substantivului feminin plural „povești”, el preia articolul hotărât și devine „Frumoasele povești”.'
      },
      {
        id: 'q4',
        topic: '4. Adjectiv invariabil',
        emoji: '🎀',
        question: 'Care propoziție folosește CORECT adjectivul invariabil „roz”?',
        options: [
          'Ioana are două rochii roze și un balon roz.',
          'Ioana are două rochii rozuri și un balon roz.',
          'Ioana are două rochii roz și un balon roz.',
          'Ioana are două rochii roză și un balon roz.'
        ],
        correct: 'Ioana are două rochii roz și un balon roz.',
        explanation: 'Adjectivul „roz” este invariabil: nu își schimbă niciodată forma, indiferent dacă substantivul este la singular sau la plural!'
      },
      {
        id: 'q5',
        topic: '5. Scrierea adjectivelor terminate în -ii / -iii',
        emoji: '🏔️',
        question: 'Alege varianta scrisă corect la masculin plural: „Pe cărările de munte aleargă niște copii ... (zglobiu).”',
        options: [
          'zglobi',
          'zglobii',
          'zglobiii',
          'zglobie'
        ],
        correct: 'zglobii',
        explanation: 'Adjectivul „zglobiu” are un „i” în rădăcină, iar la plural (după substantivul „copii”) primește încă un „i”: „zglobii” (cu doi „i”).'
      }
    ];

    // Starea curentă a testului
    let quizState = {
      questions: [],
      currentIndex: 0,
      answers: [] // { questionObj, selectedOption, isCorrect }
    };

    // Funcție utilitară de amestecare Fisher-Yates
    function shuffleArray(array) {
      const copy = [...array];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    // Notificare vizuală scurtă
    let toastTimer = null;
    function showToast(emoji, text) {
      const box = document.getElementById('toastBox');
      document.getElementById('toastEmoji').textContent = emoji;
      document.getElementById('toastText').textContent = text;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3000);
    }

    // Inițializare / Reîncepere test
    function restartQuiz(shouldShuffle = false) {
      const preparedQuestions = (shouldShuffle ? shuffleArray(QUESTIONS_BANK) : [...QUESTIONS_BANK]).map(q => ({
        ...q,
        shuffledOptions: shouldShuffle ? shuffleArray(q.options) : [...q.options]
      }));

      quizState = {
        questions: preparedQuestions,
        currentIndex: 0,
        answers: new Array(preparedQuestions.length).fill(null)
      };

      document.getElementById('resultScreen').classList.add('hidden');
      document.getElementById('quizCard').classList.remove('hidden');
      document.getElementById('progressSection').classList.remove('hidden');

      renderQuestion();
      if (shouldShuffle) {
        showToast('🔀', 'Testul a reînceput cu întrebările și variantele amestecate!');
      }
    }

    // Randarea întrebării curente
    function renderQuestion() {
      const idx = quizState.currentIndex;
      const total = quizState.questions.length;
      const currentQ = quizState.questions[idx];
      const existingAnswer = quizState.answers[idx];

      // Actualizare bară progres și scor
      const currentScore = quizState.answers.filter(a => a && a.isCorrect).length;
      document.getElementById('liveScore').textContent = currentScore;
      document.getElementById('progressLabel').textContent = `Întrebarea ${idx + 1} din ${total}`;
      const progressPct = ((idx + (existingAnswer ? 1 : 0)) / total) * 100;
      document.getElementById('progressBarFill').style.width = `${Math.max(progressPct, 12)}%`;

      // Actualizare buline de progres
      const dotsContainer = document.getElementById('stepDots');
      dotsContainer.innerHTML = '';
      quizState.questions.forEach((_, dotIdx) => {
        const ans = quizState.answers[dotIdx];
        const dot = document.createElement('span');
        let dotClass = 'w-3 h-3 rounded-full transition-all ';
        if (dotIdx === idx) {
          dotClass += 'w-7 bg-orange-500 ring-2 ring-amber-300';
        } else if (ans) {
          dotClass += ans.isCorrect ? 'bg-emerald-500' : 'bg-rose-500';
        } else {
          dotClass += 'bg-slate-200';
        }
        dot.className = dotClass;
        dotsContainer.appendChild(dot);
      });

      // Populare conținut întrebare
      document.getElementById('questionTopicBadge').textContent = currentQ.topic;
      document.getElementById('questionEmoji').textContent = currentQ.emoji;
      document.getElementById('questionText').textContent = currentQ.question;

      // Populare variante de răspuns (A, B, C, D)
      const optionsContainer = document.getElementById('optionsContainer');
      optionsContainer.innerHTML = '';
      const letters = ['A', 'B', 'C', 'D'];

      currentQ.shuffledOptions.forEach((optionText, optIdx) => {
        const btn = document.createElement('button');
        const isAnswered = existingAnswer !== null;
        const isSelected = isAnswered && existingAnswer.selectedOption === optionText;
        const isRightOption = optionText === currentQ.correct;

        let cardStyle = 'bg-slate-50 hover:bg-amber-50 border-slate-200 hover:border-amber-400 text-slate-800';
        let badgeStyle = 'bg-white text-slate-700 border-slate-300';
        let statusIcon = '';

        if (isAnswered) {
          if (isRightOption) {
            cardStyle = 'bg-emerald-50 border-emerald-500 text-emerald-950 shadow-xs';
            badgeStyle = 'bg-emerald-500 text-white border-emerald-600';
            statusIcon = '<span class="text-xl ml-auto">✅</span>';
          } else if (isSelected) {
            cardStyle = 'bg-rose-50 border-rose-500 text-rose-950 animate-shake';
            badgeStyle = 'bg-rose-500 text-white border-rose-600';
            statusIcon = '<span class="text-xl ml-auto">❌</span>';
          } else {
            cardStyle = 'bg-slate-50/60 border-slate-200 text-slate-400 opacity-75';
          }
        }

        btn.disabled = isAnswered;
        btn.onclick = () => selectOption(optionText);
        btn.className = `w-full p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all flex items-center gap-3.5 ${
          isAnswered ? 'cursor-default' : 'cursor-pointer btn-press'
        } ${cardStyle}`;

        btn.innerHTML = `
          <span class="w-8 h-8 rounded-xl border-2 flex items-center justify-center font-display font-bold text-sm shrink-0 ${badgeStyle}">
            ${letters[optIdx]}
          </span>
          <span class="font-extrabold text-sm sm:text-base leading-snug">${optionText}</span>
          ${statusIcon}
        `;

        optionsContainer.appendChild(btn);
      });

      // Afișare sau ascundere feedback instantaneu
      const feedbackBox = document.getElementById('feedbackBox');
      const nextBtn = document.getElementById('nextBtn');
      const nextBtnLabel = document.getElementById('nextBtnLabel');

      if (existingAnswer) {
        feedbackBox.classList.remove('hidden');
        if (existingAnswer.isCorrect) {
          feedbackBox.className = 'rounded-2xl p-4 sm:p-5 border-2 border-emerald-300 bg-emerald-50 text-emerald-950 animate-pop';
          document.getElementById('feedbackIcon').textContent = '🌟';
          document.getElementById('feedbackTitle').textContent = 'Excelent! Răspuns corect!';
        } else {
          feedbackBox.className = 'rounded-2xl p-4 sm:p-5 border-2 border-rose-300 bg-rose-50 text-rose-950 animate-pop';
          document.getElementById('feedbackIcon').textContent = '💡';
          document.getElementById('feedbackTitle').textContent = `Aproape! Răspunsul corect este: „${currentQ.correct}”`;
        }
        document.getElementById('feedbackExplanation').textContent = currentQ.explanation;

        nextBtn.disabled = false;
        nextBtnLabel.textContent = idx === total - 1 ? 'Vezi rezultatul final' : 'Următoarea întrebare';
      } else {
        feedbackBox.classList.add('hidden');
        nextBtn.disabled = true;
        nextBtnLabel.textContent = idx === total - 1 ? 'Vezi rezultatul final' : 'Următoarea întrebare';
      }
    }

    // Selectarea unei variante de răspuns
    function selectOption(chosenText) {
      const idx = quizState.currentIndex;
      if (quizState.answers[idx] !== null) return;

      const currentQ = quizState.questions[idx];
      const isCorrect = chosenText === currentQ.correct;

      quizState.answers[idx] = {
        questionObj: currentQ,
        selectedOption: chosenText,
        isCorrect
      };

      renderQuestion();
    }

    // Trecerea la întrebarea următoare sau afișarea ecranului de final
    function handleNextQuestion() {
      if (quizState.currentIndex < quizState.questions.length - 1) {
        quizState.currentIndex++;
        const card = document.getElementById('quizCard');
        card.classList.remove('animate-pop');
        void card.offsetWidth; // Repornire animație
        card.classList.add('animate-pop');
        renderQuestion();
      } else {
        showFinalResults();
      }
    }

    // Afișarea ecranului final cu calificativ, insignă și dovadă
    function showFinalResults() {
      document.getElementById('quizCard').classList.add('hidden');
      document.getElementById('progressSection').classList.add('hidden');
      const resultScreen = document.getElementById('resultScreen');
      resultScreen.classList.remove('hidden');

      const total = quizState.questions.length;
      const score = quizState.answers.filter(a => a && a.isCorrect).length;
      const percent = Math.round((score / total) * 100);

      const rawName = document.getElementById('studentNameInput').value.trim();
      const displayName = rawName || 'Elev de clasa a IV-a';

      // Stabilirea calificativului școlar și a insignei
      let grade = 'Suficient';
      let badgeIcon = '🏅';
      let badgeTitle = 'Insigna: Ucenic Curajos al Gramaticii';
      let message = 'Ai parcurs toate întrebările! Recitește explicațiile și mai încearcă o dată pentru un scor și mai mare.';

      if (score >= 4) {
        grade = 'Foarte Bine';
        badgeIcon = '👑';
        badgeTitle = 'Insigna: Maestru al Acordului Gramatical';
        message = 'Minunat! Ai demonstrat că știi să acorzi impecabil adjectivul cu substantivul în gen și număr!';
      } else if (score === 3) {
        grade = 'Bine';
        badgeIcon = '🌟';
        badgeTitle = 'Insigna: Explorator al Cuvintelor';
        message = 'Te-ai descurcat bine! Mai ai doar un pas mic până la calificativul maxim.';
      }

      document.getElementById('finalBadgeIcon').textContent = badgeIcon;
      document.getElementById('finalBadgeTitle').textContent = badgeTitle;
      document.getElementById('finalStudentName').textContent = displayName;
      document.getElementById('finalMessage').textContent = message;
      document.getElementById('finalScoreValue').textContent = `${score} / ${total}`;
      document.getElementById('finalPercentValue').textContent = `${percent}% răspunsuri corecte`;
      document.getElementById('finalGradeValue').textContent = grade;

      // Recapitularea fiecărei întrebări
      const reviewList = document.getElementById('reviewSummaryList');
      reviewList.innerHTML = '';
      quizState.answers.forEach((ans, idx) => {
        const row = document.createElement('div');
        row.className = `p-3 rounded-xl border flex items-start justify-between gap-2 ${
          ans.isCorrect ? 'bg-emerald-50/80 border-emerald-200 text-emerald-950' : 'bg-rose-50/80 border-rose-200 text-rose-950'
        }`;
        row.innerHTML = `
          <div>
            <span class="font-extrabold">${idx + 1}. ${ans.questionObj.topic}</span>
            <p class="text-xs mt-0.5">
              Răspunsul tău: <strong>${ans.selectedOption}</strong>
              ${!ans.isCorrect ? ` • Corect: <strong>${ans.questionObj.correct}</strong>` : ''}
            </p>
          </div>
          <span class="text-base shrink-0">${ans.isCorrect ? '✅' : '❌'}</span>
        `;
        reviewList.appendChild(row);
      });

      // Generarea textului dovezii
      const today = new Date().toLocaleDateString('ro-RO', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric'
      });

      const proofText =
`DOVADĂ TEST RAPID – LIMBA ȘI LITERATURA ROMÂNĂ (CLASA A IV-A)
Tema: Adjectivul. Acordul adjectivului cu substantivul (în gen și număr)
Elev: ${rawName || 'Nespecificat'} | Data: ${today}
------------------------------------------------------------------
Scor obținut: ${score} / ${total} (${percent}%)
Calificativ: ${grade}
${badgeTitle}
------------------------------------------------------------------
Detalii răspunsuri:
${quizState.answers.map((a, i) => `${i + 1}. [${a.isCorrect ? 'CORECT' : 'GREȘIT'}] ${a.questionObj.topic} -> Ales: "${a.selectedOption}"`).join('\n')}`;

      document.getElementById('proofPreviewText').textContent = proofText;
    }

    // Copierea dovezii în clipboard
    function copyProof() {
      const text = document.getElementById('proofPreviewText').textContent;
      const tempTextarea = document.createElement('textarea');
      tempTextarea.value = text;
      tempTextarea.style.position = 'fixed';
      tempTextarea.style.opacity = '0';
      document.body.appendChild(tempTextarea);
      tempTextarea.select();
      try {
        document.execCommand('copy');
        showToast('📋', 'Dovada rezultatului a fost copiată!');
      } catch (e) {
        showToast('⚠️', 'Nu s-a putut copia automat. Selectează textul manual.');
      }
      document.body.removeChild(tempTextarea);
    }

    // Descărcarea dovezii ca fișier .txt
    function downloadProofTxt() {
      const text = document.getElementById('proofPreviewText').textContent;
      const rawName = document.getElementById('studentNameInput').value.trim();
      const safeName = rawName ? rawName.toLowerCase().replace(/[^a-z0-9]+/gi, '_') : 'elev_clasa_4';
      const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);

      const link = document.createElement('a');
      link.href = url;
      link.download = `dovada_acordul_adjectivului_${safeName}.txt`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);

      showToast('💾', 'Fișa cu rezultatul a fost descărcată!');
    }

    // Pornire automată la încărcarea paginii
    window.onload = function () {
      restartQuiz(false);
    };
  </script>
</body>
</html>
