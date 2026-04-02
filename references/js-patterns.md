# JS Patterns Reference

Copy these exactly. Each pattern solves a specific browser bug or UX requirement.

---

## Tab Navigation (sessionStorage persistence)

Remembers the last active tab across page reloads.

```js
function activateTab(tabId) {
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  const tab = document.querySelector('.nav-tab[data-tab="' + tabId + '"]');
  const sec = document.getElementById('sec-' + tabId);
  if (tab) tab.classList.add('active');
  if (sec) sec.classList.add('active');
  sessionStorage.setItem('ip-active-tab', tabId);
}
document.querySelectorAll('.nav-tab').forEach(tab => {
  tab.addEventListener('click', () => activateTab(tab.dataset.tab));
});
const savedTab = sessionStorage.getItem('ip-active-tab');
if (savedTab && document.querySelector('.nav-tab[data-tab="' + savedTab + '"]')) {
  activateTab(savedTab);
}
```

---

## Countdown (handles past dates gracefully)

Replace `[ISO datetime with timezone]` with e.g. `2026-05-14T14:00:00+03:00`.

```js
function updateCountdown() {
  const interview = new Date('[ISO datetime with timezone]');
  const now = new Date();
  const diff = interview - now;
  const el = document.getElementById('countdown');
  if (!el) return;
  if (diff <= 0) {
    const daysPast = Math.floor(Math.abs(diff) / 86400000);
    el.textContent = daysPast === 0
      ? 'Interview day — go crush it!'
      : 'Interview was ' + daysPast + ' day' + (daysPast > 1 ? 's' : '') + ' ago';
    return;
  }
  const h = Math.floor(diff / 3600000);
  const m = Math.floor((diff % 3600000) / 60000);
  el.textContent = h + 'h ' + m + 'm until interview';
}
updateCountdown();
setInterval(updateCountdown, 60000);
```

---

## Flashcard Confidence (localStorage persistence + button restore)

Initialize before rendering cards. Call `rateFlashcard` from confidence buttons.

```js
// Before rendering:
let flashcardConfidence = JSON.parse(localStorage.getItem('ip-flashcard-conf') || '{}');

// After appending each card — restore saved button state:
if (flashcardConfidence[i]) {
  const ratingMap = { 1: '.c1', 3: '.c3', 5: '.c5' };
  const sel = ratingMap[flashcardConfidence[i]];
  if (sel) { const b = card.querySelector(sel); if (b) b.classList.add('active'); }
}

// Rate function:
function rateFlashcard(idx, rating, btn) {
  flashcardConfidence[idx] = rating;
  localStorage.setItem('ip-flashcard-conf', JSON.stringify(flashcardConfidence));
  btn.parentNode.querySelectorAll('.confidence-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
}
```

---

## Checklist (localStorage persistence)

```js
// Load:
const stored = JSON.parse(localStorage.getItem('ip-checklist') || '{}');

// Persist on toggle:
localStorage.setItem('ip-checklist', JSON.stringify(stored));
```

---

## TTS Button in Dynamic HTML — Avoid Quote Collision

**Never** embed the question string directly in an onclick attribute via `JSON.stringify`:

```html
<!-- ❌ BROKEN — JSON.stringify uses double quotes; onclick attr also uses double quotes -->
<button onclick="speakText(${JSON.stringify(question.text)})">🔊</button>

<!-- ✅ CORRECT — pass the array index; dereference at call time from a global array -->
<button onclick="speakText(questionsArray[${currentIdx}].q)">🔊</button>
```

The index is a plain integer — no quoting issues. Works because `questionsArray` is a global variable already in scope when the onclick fires.

---

## TTS — Text to Speech (Chrome async voice bug fix)

Chrome loads voices asynchronously. This pattern handles the race condition.
Pass `lang` as a BCP-47 tag (e.g. `'en-US'`, `'he-IL'`) — do not hardcode English.

```js
function speakText(text, lang) {
  if (!window.speechSynthesis) { alert('Voice not supported. Use Chrome or Edge.'); return; }
  window.speechSynthesis.cancel();
  const targetLang = lang || 'en-US';

  function doSpeak() {
    const utter = new SpeechSynthesisUtterance(text);
    utter.lang = targetLang;
    utter.rate = 0.9;
    const voices = window.speechSynthesis.getVoices();
    if (voices.length > 0) {
      const langCode = targetLang.split('-')[0];
      const pick = voices.find(v => v.lang.startsWith(langCode) && v.localService)
                || voices.find(v => v.lang.startsWith(langCode))
                || voices[0];
      if (pick) utter.voice = pick;
    }
    window.speechSynthesis.speak(utter);
  }

  const voices = window.speechSynthesis.getVoices();
  if (voices.length > 0) {
    doSpeak();
  } else {
    window.speechSynthesis.onvoiceschanged = function() {
      window.speechSynthesis.onvoiceschanged = null;
      doSpeak();
    };
    // Safety fallback if event never fires (some browsers)
    setTimeout(function() {
      if (!window.speechSynthesis.speaking && !window.speechSynthesis.pending) doSpeak();
    }, 600);
  }
}
```

---

## STT — Speech to Text (file:// protocol guard)

Microphone access fails silently on `file://`. Detect it early and give a useful error.

```js
function startVoiceAnswer() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) {
    alert('Speech recognition not available.\nUse Chrome or Edge.');
    return;
  }
  if (location.protocol === 'file:') {
    alert('Microphone needs a web server.\nRun: npx serve .\nThen open the URL shown.\n\nOr just type your answer instead.');
    return;
  }
  const recognition = new SR();
  recognition.lang = 'en-US'; // update to user's language if bilingual
  recognition.interimResults = true;
  recognition.continuous = true;
  recognition.onresult = (e) => {
    const textarea = document.getElementById('sim-answer');
    if (!textarea) return;
    let transcript = '';
    for (let i = 0; i < e.results.length; i++) transcript += e.results[i][0].transcript + ' ';
    textarea.value = transcript.trim();
  };
  recognition.onerror = (e) => {
    if (e.error === 'not-allowed') alert('Microphone permission denied. Click the lock icon in the address bar.');
    stopVoiceAnswer();
  };
  recognition.onend = () => { if (voiceActive) recognition.start(); };
  recognition.start();
}
```

---

## Language Toggle (bilingual sections)

**Critical**: Hebrew and RTL languages need `style.display = 'block'` not `''` (CSS `display:none` overrides empty string reset).

```js
function toggleLang(secId, lang) {
  const root = document.getElementById(secId) || document;
  root.querySelectorAll('.lang-btn').forEach(b => b.classList.toggle('active', b.dataset.lang === lang));
  root.querySelectorAll('.lang-en').forEach(el => el.style.display = lang === 'en' ? '' : 'none');
  root.querySelectorAll('.lang-alt').forEach(el => el.style.display = lang === 'alt' ? 'block' : 'none');
}
```

HTML structure:
```html
<div class="lang-toggle">
  <button class="lang-btn active" data-lang="en" onclick="toggleLang('sec-tmay', 'en')">EN</button>
  <button class="lang-btn" data-lang="alt" onclick="toggleLang('sec-tmay', 'alt')">HE</button>
</div>
<div class="lang-en">...English content...</div>
<div class="lang-alt" style="display:none;direction:rtl">...Hebrew content...</div>
```
