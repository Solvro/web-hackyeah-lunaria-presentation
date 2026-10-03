---
theme: default
title: Lunaria
author: Solvro Londyn
keywords: health, privacy, menstrual health, HackYeah 2026
aspectRatio: 16/9
canvasWidth: 1280
colorSchema: light
fonts:
  sans: DM Sans
  serif: Fraunces
exportFilename: lunaria-hackyeah-2026
export:
  format: pdf
  withClicks: false
  timeout: 30000
---

<div class="slide hero-slide">
  <div class="slide-meta"><span>Solvro Londyn</span><span>HackYeah 2026</span></div>
  <div class="hero-word">LUNARIA</div>
  <div class="hero-copy">
    <img class="hero-mark" src="/lunaria-mark.svg" alt="Lunaria" />
    <div>
      <div class="eyebrow light">ImpactHer: Technology for Real Change</div>
      <h1>Twój cykl.<br /><em>Twoje dane.</em><br />Twoje zasady.</h1>
      <p>Prywatny, otwarty kalendarz cyklu z prognozami i udostępnianiem danych na własnych warunkach.</p>
    </div>
  </div>
  <img class="hero-phone" src="/calendar.png" alt="Kalendarz Lunarii" />
  <div class="team-line">Konrad Guzek · Kamil Marczak · Michał Gęs · Bartosz Gotowski · Dawid Linek · Dominika Stefaniak</div>
</div>

---

<div class="slide problem-slide">
  <div class="slide-meta"><span>01 / Problem</span><span>Lunaria</span></div>
  <div class="background-word">KOMPROMIS</div>
  <div class="problem-copy">
    <div class="eyebrow">Dlaczego to ważne</div>
    <h2>Wiedza o własnym cyklu nie powinna kosztować <em>prywatności.</em></h2>
    <p>Popularne aplikacje dają prognozy, ale podstawowe funkcje i widok partnera zamykają za subskrypcją. Najbardziej osobiste dane trafiają przy tym do komercyjnych chmur.</p>
  </div>
  <div class="problem-notes">
    <div><b>Paywall</b><span>za analizy i udostępnianie partnerowi</span></div>
    <div><b>Za dużo danych</b><span>dla platformy albo bliskiej osoby</span></div>
    <div><b>Brak wyjścia</b><span>bez realnej kontroli nad hostingiem</span></div>
  </div>
</div>

---

<div class="slide principles-slide">
  <div class="slide-meta"><span>02 / Odpowiedź</span><span>Open source</span></div>
  <div class="section-intro"><div class="eyebrow">Lunaria</div><h2>Trzy zasady.<br /><em>Zero kompromisów.</em></h2></div>
  <div class="principles-grid">
    <article class="principle-card berry"><span>01</span><h3>Bez paywalla</h3><p>Zapisywanie cyklu i prognozy są podstawą, nie płatnym dodatkiem.</p></article>
    <article class="principle-card aqua"><span>02</span><h3>Twój serwer</h3><p>Open source i self-hosting pozwalają wybrać, gdzie mieszkają dane.</p></article>
    <article class="principle-card violet"><span>03</span><h3>Zgoda, nie domysł</h3><p>Partner widzi tylko to, co użytkowniczka świadomie wybierze.</p></article>
  </div>
</div>

---

<div class="slide calendar-slide">
  <div class="slide-meta"><span>03 / Codzienność</span><span>Kalendarz</span></div>
  <div class="calendar-copy"><div class="eyebrow">Jedno spojrzenie</div><h2>Kalendarz, który <em>daje kontekst.</em></h2><p>Historia, objawy i prywatne notatki spotykają się z czytelną prognozą. Zawsze wiadomo, co jest zapisanym faktem, a co estymacją.</p><div class="legend"><span class="period-dot"></span> okres <span class="fertile-dot"></span> dni płodne <span class="predict-dot"></span> prognoza</div></div>
  <div class="phone-halo"></div>
  <img class="calendar-phone" src="/calendar.png" alt="Ekran kalendarza" />
  <div class="feature-stamp">prosto<br />zrozumiale<br />bez oceniania</div>
</div>

---

<div class="slide sharing-slide">
  <div class="slide-meta"><span>04 / Granice</span><span>Partner view</span></div>
  <div class="sharing-word">ZGODA</div>
  <div class="sharing-copy"><div class="eyebrow light">Partnerstwo na własnych zasadach</div><h2>Bliskość nie wymaga rezygnacji z prywatności.</h2><p>Połączenie wymaga akceptacji obu osób. Partner otrzymuje dostęp tylko do odczytu i tylko do wybranego zakresu danych.</p></div>
  <img class="sharing-phone" src="/sharing.png" alt="Ustawienia udostępniania" />
  <div class="permission-card"><div><span>Dni miesiączki</span><b>WŁ.</b></div><div><span>Prognozy cyklu</span><b>WŁ.</b></div><div><span>Intymność</span><i>WYŁ.</i></div><footer>Notatki i intensywność krwawienia są zawsze prywatne.</footer></div>
</div>

---

<div class="slide system-slide">
  <div class="slide-meta"><span>05 / Gotowe dziś</span><span>Kompletny przepływ</span></div>
  <div class="system-copy"><div class="eyebrow">Od konta po usunięcie danych</div><h2>Technologia, która <em>nie odbiera kontroli.</em></h2></div>
  <div class="system-flow"><div class="flow-node"><strong>Expo</strong><span>aplikacja iOS / Android</span></div><b>+</b><div class="flow-node"><strong>Rust / Axum</strong><span>bezpieczne API</span></div><b>+</b><div class="flow-node"><strong>PostgreSQL</strong><span>dane pod kontrolą</span></div></div>
  <div class="system-list"><span>✓ rejestracja i zgody</span><span>✓ trwały zapis cyklu</span><span>✓ eksport JSON</span><span>✓ usuwanie danych i konta</span></div>
  <img class="system-phone" src="/settings.png" alt="Ustawienia Lunarii" />
</div>

---

<div class="slide impact-slide">
  <div class="slide-meta"><span>06 / Wpływ</span><span>ImpactHer</span></div>
  <div class="impact-copy"><div class="eyebrow">Technologia dla realnej zmiany</div><h2>Usuwamy bariery, które nie powinny istnieć.</h2></div>
  <div class="impact-grid"><div><strong>0 zł</strong><span>za podstawowe funkcje i prognozy</span></div><div><strong>100%</strong><span>decyzji o zakresie udostępniania po stronie użytkowniczki</span></div><div><strong>1 klik</strong><span>do cofnięcia zgody, usunięcia historii lub całego konta</span></div></div>
  <div class="impact-footer">Więcej sprawczości w codziennym zdrowiu, mniej zależności od modelu subskrypcyjnego.</div>
</div>

---

<div class="slide roadmap-slide">
  <div class="slide-meta"><span>07 / Co dalej</span><span>Plan rozwoju</span></div>
  <div class="roadmap-copy"><div class="eyebrow">Rozwijamy świadomie</div><h2>Produkt rośnie z potrzebami użytkowniczki, nie z wielkością subskrypcji.</h2></div>
  <div class="roadmap"><div><span>teraz</span><strong>Open-source MVP</strong><p>Kalendarz, prognozy, partner i pełna kontrola danych.</p></div><div><span>następnie</span><strong>Self-hosted deployment</strong><p>Prosty własny serwer dla osób, które chcą go prowadzić.</p></div><div><span>później</span><strong>Insighty na urządzeniu</strong><p>Lepsze zrozumienie wzorców bez oddawania danych.</p></div></div>
</div>

---

<div class="slide team-slide">
  <div class="slide-meta"><span>08 / Zespół</span><span>HackYeah 2026</span></div>
  <img class="team-mark" src="/lunaria-mark.svg" alt="Lunaria" />
  <div class="team-title">Solvro<br /><em>Londyn</em></div>
  <div class="team-members"><span>Konrad Guzek</span><span>Kamil Marczak</span><span>Michał Gęs</span><span>Bartosz Gotowski</span><span>Dawid Linek</span><span>Dominika Stefaniak</span></div>
  <p>Budujemy Lunarię jako zespół, który wierzy, że prywatność w technologii zdrowotnej powinna być standardem.</p>
</div>

---

<div class="slide closing-slide">
  <div class="slide-meta"><span>Solvro Londyn</span><span>HackYeah 2026</span></div>
  <div class="closing-word">LUNARIA</div>
  <img class="closing-mark" src="/lunaria-mark.svg" alt="Lunaria" />
  <h2>Technologia, która oddaje kontrolę.</h2>
  <p>Open source · Self-hostable · Privacy-first</p>
</div>

<style>
:root { --berry:#B8325A; --berry-soft:#FBE7EC; --ink:#2A1E2E; --surface:#FFF8F6; --soft:#F7EEEA; --line:#EEE2DD; --muted:#6B5E6E; --aqua:#AEF3E7; --teal:#2E7F79; --violet:#7B5EA7; --mauve:#DBBBF5; --beige:#EAF2D7; }
.slidev-layout { padding:0 !important; color:var(--ink); font-family:'DM Sans',sans-serif; background:var(--surface); }
.slide { position:relative; box-sizing:border-box; width:100%; height:100%; overflow:hidden; padding:58px 72px; background:var(--surface); }
.slide-meta { position:relative; z-index:5; display:flex; justify-content:space-between; font-size:14px; font-weight:700; letter-spacing:-.2px; color:var(--muted); }.slide-meta span:last-child { color:var(--berry); }
.eyebrow { color:var(--berry); text-transform:uppercase; letter-spacing:1.8px; font-size:11px; font-weight:800; margin-bottom:14px; }.eyebrow.light { color:#F8C6D5; }
h1,h2,h3,p { margin:0; } h1,h2,h3 { font-family:Fraunces,serif; letter-spacing:-2.5px; } h2 { font-size:55px; line-height:1.02; } h2 em,h1 em { font-style:normal; color:var(--berry); } p { font-size:17px; line-height:1.5; color:var(--muted); }
.hero-slide,.sharing-slide,.closing-slide { background:var(--berry); color:white; }.hero-slide .slide-meta,.sharing-slide .slide-meta,.closing-slide .slide-meta { color:#FAD9E3; }.hero-slide .slide-meta span:last-child,.sharing-slide .slide-meta span:last-child,.closing-slide .slide-meta span:last-child { color:white; }
.hero-word { position:absolute; z-index:0; left:-12px; bottom:-76px; color:rgba(255,255,255,.12); font-size:205px; font-weight:800; letter-spacing:-16px; line-height:.8; }.hero-copy { position:relative; z-index:2; display:flex; gap:22px; width:610px; margin-top:100px; }.hero-mark { width:52px; height:52px; background:var(--surface); border-radius:50%; padding:10px; }.hero-copy h1 { color:white; font-size:68px; line-height:.96; }.hero-copy h1 em { color:#FAD9E3; }.hero-copy p { width:470px; margin-top:22px; color:#FFE9F0; font-size:19px; }.hero-phone { position:absolute; z-index:2; width:285px; right:185px; bottom:-82px; border:10px solid var(--ink); border-radius:42px; box-shadow:24px 24px 0 var(--mauve); transform:rotate(5deg); }.team-line { position:absolute; z-index:2; bottom:34px; left:72px; font-size:12px; font-weight:700; color:#FAD9E3; }
.problem-slide { background:var(--surface); }.background-word { position:absolute; right:-35px; top:60px; color:var(--berry-soft); font-size:165px; line-height:1; font-weight:800; letter-spacing:-11px; }.problem-copy { position:relative; z-index:2; width:790px; margin-top:85px; }.problem-copy h2 { font-size:67px; }.problem-copy p { margin-top:28px; width:650px; font-size:19px; }.problem-notes { position:absolute; z-index:3; right:72px; bottom:52px; display:flex; width:630px; gap:12px; }.problem-notes div { width:100%; min-height:130px; padding:18px; border-radius:20px; background:#fff; border:1px solid var(--line); box-shadow:0 12px 24px rgba(42,30,46,.05); }.problem-notes div:nth-child(2) { background:var(--beige); border-color:var(--beige); }.problem-notes div:nth-child(3) { background:var(--aqua); border-color:var(--aqua); }.problem-notes b { display:block; margin-bottom:8px; font-size:16px; }.problem-notes span { font-size:13px; color:var(--muted); line-height:1.3; }
.principles-slide { background:linear-gradient(120deg,var(--surface) 0%,var(--surface) 62%,var(--berry-soft) 62%); }.section-intro { margin-top:70px; }.section-intro h2 { font-size:68px; }.principles-grid { position:absolute; left:72px; right:72px; bottom:58px; display:grid; grid-template-columns:repeat(3,1fr); gap:18px; }.principle-card { min-height:250px; padding:26px; border-radius:28px; }.principle-card span { font-size:14px; font-weight:800; }.principle-card h3 { margin:56px 0 10px; font-size:30px; }.principle-card p { font-size:15px; color:var(--ink); }.principle-card.berry { background:var(--berry); color:white; }.principle-card.berry p { color:#FFE8EF; }.principle-card.aqua { background:var(--aqua); }.principle-card.violet { background:var(--mauve); }
.calendar-slide { background:var(--surface); }.calendar-copy { position:relative; z-index:2; width:570px; margin-top:88px; }.calendar-copy p { margin-top:24px; width:470px; }.legend { display:flex; align-items:center; gap:8px; margin-top:38px; font-size:13px; font-weight:700; color:var(--muted); }.period-dot,.fertile-dot,.predict-dot { display:inline-block; width:11px; height:11px; border-radius:50%; margin-left:9px; }.period-dot { background:var(--berry); }.fertile-dot { background:var(--teal); }.predict-dot { background:var(--mauve); }.phone-halo { position:absolute; right:130px; top:92px; width:445px; height:445px; border-radius:50%; background:var(--aqua); }.calendar-phone { position:absolute; right:180px; top:104px; z-index:2; height:532px; border:10px solid var(--ink); border-radius:42px; box-shadow:25px 28px 0 var(--berry-soft); transform:rotate(4deg); }.feature-stamp { position:absolute; right:68px; bottom:53px; padding:16px 20px; border-radius:18px; background:var(--berry); color:white; font-size:14px; font-weight:700; line-height:1.22; transform:rotate(-5deg); }
.sharing-word { position:absolute; top:48px; right:-45px; color:rgba(255,255,255,.09); font-size:225px; font-weight:800; letter-spacing:-16px; }.sharing-copy { position:relative; z-index:2; width:610px; margin-top:72px; }.sharing-copy h2 { color:white; font-size:60px; }.sharing-copy p { margin-top:26px; width:500px; color:#FFE2EB; }.sharing-phone { position:absolute; right:170px; top:106px; z-index:3; height:518px; border:9px solid var(--ink); border-radius:39px; transform:rotate(4deg); box-shadow:22px 25px 0 var(--ink); }.permission-card { position:absolute; z-index:4; right:43px; bottom:41px; width:318px; padding:17px 19px; border-radius:20px; background:#fff; color:var(--ink); box-shadow:0 15px 30px rgba(42,30,46,.22); }.permission-card div { display:flex; justify-content:space-between; padding:9px 0; border-bottom:1px solid var(--line); font-size:13px; font-weight:700; }.permission-card b { color:var(--berry); font-size:11px; }.permission-card i { color:var(--muted); font-size:11px; font-style:normal; }.permission-card footer { margin-top:12px; color:var(--muted); font-size:11px; line-height:1.3; }
.system-slide { background:var(--beige); }.system-copy { position:relative; z-index:3; width:620px; margin-top:58px; }.system-copy h2 { font-size:58px; }.system-flow { position:relative; z-index:3; display:flex; align-items:center; gap:14px; margin-top:54px; }.flow-node { width:165px; min-height:120px; padding:18px; border:1px solid rgba(42,30,46,.12); border-radius:20px; background:white; }.flow-node strong { display:block; font-size:19px; }.flow-node span { display:block; margin-top:10px; color:var(--muted); font-size:12px; line-height:1.25; }.system-flow > b { color:var(--berry); font-size:27px; }.system-list { position:relative; z-index:3; display:grid; grid-template-columns:repeat(2,1fr); gap:12px; width:555px; margin-top:45px; }.system-list span { padding:11px 14px; border-radius:999px; background:rgba(255,255,255,.75); font-size:13px; font-weight:700; }.system-list span::first-letter { color:var(--berry); }.system-phone { position:absolute; right:125px; bottom:-100px; height:620px; border:10px solid var(--ink); border-radius:43px; box-shadow:25px 28px 0 var(--mauve); transform:rotate(5deg); }
.impact-slide { background:var(--ink); color:white; }.impact-slide .slide-meta { color:#BDAFBD; }.impact-slide .slide-meta span:last-child { color:#F8C6D5; }.impact-copy { margin-top:74px; width:810px; }.impact-copy h2 { color:white; font-size:66px; }.impact-grid { position:absolute; left:72px; right:72px; bottom:125px; display:grid; grid-template-columns:repeat(3,1fr); border-top:1px solid rgba(255,255,255,.2); }.impact-grid div { min-height:170px; padding:27px 28px 0 0; border-right:1px solid rgba(255,255,255,.2); }.impact-grid div:not(:first-child) { padding-left:28px; }.impact-grid div:last-child { border-right:0; }.impact-grid strong { display:block; color:#F7A7BB; font-family:Fraunces,serif; font-size:66px; line-height:1; letter-spacing:-3px; }.impact-grid span { display:block; width:200px; margin-top:14px; color:#E2D8E1; font-size:14px; line-height:1.35; }.impact-footer { position:absolute; bottom:53px; width:800px; font-size:17px; color:#C9BDCA; }
.roadmap-slide { background:linear-gradient(135deg,var(--berry-soft),var(--surface) 48%,var(--aqua)); }.roadmap-copy { width:800px; margin-top:62px; }.roadmap-copy h2 { font-size:56px; }.roadmap { position:absolute; left:72px; right:72px; bottom:54px; display:grid; grid-template-columns:repeat(3,1fr); gap:18px; }.roadmap div { min-height:215px; padding:25px; border-radius:24px; background:#fff; box-shadow:0 14px 28px rgba(42,30,46,.07); }.roadmap div:nth-child(2) { background:var(--berry); color:white; }.roadmap div:nth-child(2) p { color:#FFE4EC; }.roadmap span { display:block; margin-bottom:45px; color:var(--berry); font-size:11px; font-weight:800; text-transform:uppercase; letter-spacing:1.5px; }.roadmap div:nth-child(2) span { color:#F8C6D5; }.roadmap strong { display:block; font-family:Fraunces,serif; font-size:27px; letter-spacing:-1px; }.roadmap p { margin-top:12px; font-size:14px; }
.team-slide { background:var(--surface); }.team-mark { position:absolute; top:145px; left:72px; width:78px; }.team-title { position:absolute; left:72px; top:235px; font-family:Fraunces,serif; font-size:102px; font-weight:700; line-height:.82; letter-spacing:-7px; }.team-title em { color:var(--berry); font-style:normal; }.team-members { position:absolute; top:185px; left:620px; right:72px; display:grid; grid-template-columns:repeat(2,1fr); gap:0; border-top:1px solid var(--line); }.team-members span { padding:24px 0; border-bottom:1px solid var(--line); font-size:19px; font-weight:700; }.team-members span:nth-child(even) { padding-left:30px; border-left:1px solid var(--line); }.team-slide p { position:absolute; left:72px; bottom:64px; width:450px; font-size:17px; }
.closing-slide { text-align:center; }.closing-word { position:absolute; left:0; right:0; top:143px; color:rgba(255,255,255,.1); font-size:184px; font-weight:800; letter-spacing:-13px; }.closing-mark { position:relative; z-index:2; width:76px; margin-top:126px; border-radius:50%; background:var(--surface); padding:14px; }.closing-slide h2 { position:relative; z-index:2; margin-top:25px; color:white; font-size:61px; }.closing-slide p { position:relative; z-index:2; margin-top:30px; color:#FBDCE5; font-size:17px; font-weight:700; }
</style>
