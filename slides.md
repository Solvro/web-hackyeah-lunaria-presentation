---
theme: default
title: Lunaria
author: Team Lunaria
keywords: health, privacy, menstrual health, HackYeah 2026
aspectRatio: 16/9
canvasWidth: 1280
colorSchema: light
fonts:
  sans: DM Sans
  serif: DM Serif Display
exportFilename: lunaria-hackyeah-2026
export:
  format: pdf
  withClicks: false
  timeout: 30000
---

<div class="cover-mark">◔<sup>+</sup></div>

# Lunaria

## Twój cykl. Twoje dane. Twoja decyzja.

<div class="cover-copy">Prywatny, otwarty kalendarz cyklu z przewidywaniami i udostępnianiem danych bliskiej osobie na własnych zasadach.</div>

<div class="meta">ImpactHer: Technology for Real Change · HackYeah 2026<br>Team Lunaria · Konrad Guzek</div>

---
layout: two-cols
class: problem
---

# Zdrowie nie powinno wymagać kompromisu

## Aplikacje pomagają przewidywać cykl, ale kosztują prywatność albo subskrypcję.

- Zaawansowane analizy i widok partnera często są za paywallem.
- Dane o menstruacji, płodności i intymności trafiają do komercyjnych chmur.
- Partner zwykle widzi za dużo albo nie można łatwo odwołać zgody.

::right::

<div class="quote-card">"Chcę wiedzieć, co dzieje się z moim ciałem, bez oddawania kontroli nad moimi danymi."</div>

<div class="stat-card"><strong>Wrażliwe dane</strong><br>nie są produktem ubocznym aplikacji. Są jej centrum.</div>

---
layout: two-cols-header
---

# Jedna aplikacja, trzy zasady

::left::

<div class="principle"><b>01</b><h3>Bez paywalla</h3><p>Zapisywanie cyklu i prognozy pozostają podstawową funkcją.</p></div>
<div class="principle"><b>02</b><h3>Własny hosting</h3><p>Open source pozwala zdecydować, gdzie przechowywane są dane.</p></div>

::right::

<div class="principle aqua"><b>03</b><h3>Zgoda, nie domysł</h3><p>Partner dostaje dostęp tylko do tego, co użytkowniczka wyraźnie wybierze.</p></div>
<div class="pill">tylko do odczytu</div> <div class="pill">zgoda do cofnięcia</div> <div class="pill">notatki zawsze prywatne</div>

---
layout: two-cols
class: product
---

# Kalendarz, który daje kontekst

<div class="feature-copy">

## Jedno spojrzenie zamiast dziesiątek wpisów

- historia okresu i intensywność krwawienia,
- prywatne notatki oraz wpisy o intymności,
- prognoza kolejnej miesiączki,
- jeden, wyraźny stan: **Przewidywana owulacja**.

Prognozy są oznaczone gęstą diagonalną fakturą, więc są czytelne i nie udają danych medycznych.

</div>

::right::

<img class="phone" src="../mobile-lunaria/screenshots/01-calendar.png" alt="Ekran startowy Lunarii" />

---
layout: two-cols
class: sharing
---

# Bliskość bez naruszania granic

## Partner widzi kalendarz Pauliny, nie jej prywatność.

- połączenie wymaga akceptacji,
- partner nie może niczego edytować,
- użytkowniczka przełącza: dni okresu, prognozy, intymność,
- notatki i intensywność krwawienia nigdy nie wychodzą poza konto.

::right::

<div class="privacy-stack">
  <div class="privacy-line active">Dni okresu <span>ON</span></div>
  <div class="privacy-line active">Prognozy <span>ON</span></div>
  <div class="privacy-line">Intymność <span>OFF</span></div>
  <div class="privacy-lock">🔒 Notatki i intensywność są zawsze prywatne.</div>
</div>

---
layout: two-cols
class: implementation
---

# Gotowe do użycia dziś

## Pełny przepływ od konta po usunięcie danych

- rejestracja z wyraźną zgodą na przetwarzanie danych zdrowotnych,
- bezpieczne logowanie i trwała baza PostgreSQL,
- eksport danych do JSON,
- usunięcie historii cyklu albo całego konta,
- lokalny seed: Paulina i Michał, połączeni w trybie partnera.

::right::

<div class="architecture">
  <div>Expo / React Native<br><small>iOS app</small></div>
  <i>→</i>
  <div>Rust / Axum<br><small>API</small></div>
  <i>→</i>
  <div>PostgreSQL<br><small>data ownership</small></div>
</div>

---
layout: two-cols-header
class: impact
---

# Wpływ, który można odczuć

::left::

<div class="impact-number">0 zł</div>
<p class="impact-label">za podstawowe funkcje</p>

<div class="impact-number">100%</div>
<p class="impact-label">decyzji o zakresie udostępniania po stronie użytkowniczki</p>

::right::

<div class="impact-copy">Lunaria usuwa trzy bariery naraz: koszt, niepewność i brak kontroli nad intymnymi danymi.</div>

<div class="impact-copy small">To praktyczne wsparcie dla codziennego zdrowia, relacji i świadomego korzystania z technologii.</div>

---
layout: center
class: roadmap
---

# Co dalej?

<div class="roadmap-row"><span>teraz</span><b>open-source MVP</b><span>następnie</span><b>self-hosted deployment</b><span>później</span><b>anonimowe insighty na urządzeniu</b></div>

## Budujemy narzędzie, które rośnie z potrzebami użytkowniczki, nie z wielkością jej subskrypcji.

---
layout: center
class: closing
---

<div class="cover-mark">◔<sup>+</sup></div>

# Lunaria

## Technologia, która oddaje kontrolę.

<div class="meta">Team Lunaria · Konrad Guzek<br>Open source · Self-hostable · Privacy-first</div>

<style>
:root { --berry: #b8325a; --ink: #2a1e2e; --cream: #fff8f6; --mauve: #dbbbf5; --aqua: #aef3e7; --green: #eaf2d7; }
.slidev-layout { background: var(--cream); color: var(--ink); padding: 64px 76px; font-family: 'DM Sans', sans-serif; }
h1 { font-family: 'DM Serif Display', Georgia, serif; color: var(--ink); font-size: 54px; line-height: 1; letter-spacing: -1.8px; margin: 0 0 24px; }
h2 { color: var(--berry); font-size: 26px; line-height: 1.25; max-width: 740px; margin: 0 0 24px; }
h3 { margin: 0 0 6px; font-size: 22px; color: var(--ink); }
.cover-mark { color: var(--berry); font-size: 88px; line-height: .8; font-family: Georgia, serif; margin-bottom: 34px; } .cover-mark sup { font: 700 34px 'DM Sans'; vertical-align: top; }
.cover h1, .closing h1 { font-size: 96px; margin-bottom: 14px; } .cover h2, .closing h2 { color: var(--berry); font-size: 32px; }
.cover-copy { width: 640px; font-size: 25px; line-height: 1.35; margin-top: 40px; } .meta { color: #6b5e6e; font-size: 16px; line-height: 1.5; margin-top: 48px; }
.quote-card, .stat-card { margin: 48px 0; padding: 30px; border-radius: 28px; font-size: 26px; line-height: 1.28; background: var(--mauve); } .stat-card { background: var(--green); font-size: 21px; }
.principle { padding: 22px 24px; border: 1px solid #eee2dd; border-radius: 24px; background: #fff; margin: 16px 0; } .principle b { color: var(--berry); font-size: 14px; } .principle p { font-size: 16px; margin: 0; } .principle.aqua { background: var(--aqua); } .pill { display: inline-block; margin: 12px 6px 0 0; padding: 8px 12px; border-radius: 99px; background: #fff; color: var(--berry); font-size: 14px; font-weight: 700; }
.phone { display: block; height: 570px; margin: -4px auto 0; border: 10px solid var(--ink); border-radius: 40px; box-shadow: 18px 20px 0 var(--mauve); object-fit: cover; object-position: top; }
.privacy-stack { margin-top: 48px; } .privacy-line { display: flex; justify-content: space-between; margin: 10px 0; padding: 18px 20px; border-radius: 16px; background: #f0e4e0; font-size: 20px; } .privacy-line.active { background: var(--aqua); } .privacy-line span { font-size: 13px; font-weight: 800; color: var(--berry); } .privacy-lock { margin-top: 18px; font-size: 16px; color: #6b5e6e; }
.architecture { display: flex; align-items: center; justify-content: center; height: 100%; gap: 18px; } .architecture div { padding: 24px 18px; border-radius: 20px; background: #fff; border: 1px solid #eee2dd; text-align: center; font-size: 20px; font-weight: 700; } .architecture small { color: #6b5e6e; font-size: 14px; font-weight: 400; } .architecture i { color: var(--berry); font-size: 32px; font-style: normal; }
.impact-number { color: var(--berry); font: 800 78px/1 'DM Serif Display'; } .impact-label { margin: 4px 0 28px; color: #6b5e6e; max-width: 290px; font-size: 18px; } .impact-copy { margin-top: 50px; font: 42px/1.14 'DM Serif Display'; } .impact-copy.small { font: 24px/1.3 'DM Sans'; color: #6b5e6e; }
.roadmap h1 { text-align: left; } .roadmap-row { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; margin: 70px 0; } .roadmap-row span { color: #6b5e6e; font-size: 14px; } .roadmap-row b { padding: 15px 18px; border-radius: 20px; background: var(--mauve); font-size: 18px; } .roadmap h2 { margin-top: 70px; font-size: 30px; text-align: left; }
.closing { text-align: center; } .closing .cover-mark { margin: 80px 0 28px; } .closing .meta { margin-top: 50px; }
</style>
