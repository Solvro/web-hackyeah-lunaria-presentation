---
theme: default
title: Lunaria
author: Solvro Londyn
keywords: health, privacy, menstrual health, HackYeah 2026
aspectRatio: 16/9
canvasWidth: 1280
colorSchema: light
layout: full
defaults:
  layout: full
fonts:
  sans: DM Sans
  serif: Fraunces
  weights: '400,500,600,700'
  italic: true
exportFilename: lunaria-hackyeah-2026
export:
  format: pdf
  withClicks: false
  timeout: 30000
---

<div class="slide hero">
  <header class="meta"><span class="brand"><img src="/lunaria-mark-light.svg" alt="" />Lunaria</span><span>HackYeah 2026 · ImpactHer</span></header>
  <div class="moon moon-a"></div>
  <div class="hero-copy">
    <div class="eyebrow">Technology for Real Change</div>
    <h1>Twój cykl.<br />Twoje dane.<br /><em>Twoje zasady.</em></h1>
    <p class="lead">Prywatny, otwarty kalendarz cyklu z prognozami i udostępnianiem danych na własnych warunkach.</p>
  </div>
  <img class="mock hero-phone" src="/mock-calendar-tilt.png" alt="Kalendarz Lunarii" />
  <footer class="hero-team"><b>Solvro Londyn</b><span>Konrad Guzek · Kamil Marczak · Michał Gęs · Bartosz Gotowski · Dawid Linek · Dominika Stefaniak</span></footer>
</div>

---

<div class="slide problem">
  <header class="meta"><span><i>01</i>Problem</span><span>Lunaria</span></header>
  <svg class="crescent" viewBox="0 0 29 29"><defs><mask id="crescent-cut"><rect width="29" height="29" fill="#fff" /><circle cx="23" cy="8" r="14" fill="#000" /></mask></defs><circle cx="14.5" cy="14.5" r="14.5" mask="url(#crescent-cut)" /></svg>
  <div class="copy">
    <div class="eyebrow">Dlaczego to ważne</div>
    <h2>Wiedza o własnym cyklu nie powinna kosztować <em>prywatności.</em></h2>
    <p class="lead">Popularne aplikacje dają prognozy, ale podstawowe funkcje i widok partnera zamykają za subskrypcją. Najbardziej osobiste dane trafiają przy tym do komercyjnych chmur.</p>
  </div>
  <div class="cards three">
    <article><span class="num">01</span><h3>Paywall</h3><p>Analizy i udostępnianie partnerowi tylko w płatnym planie.</p></article>
    <article><span class="num">02</span><h3>Za dużo danych</h3><p>Platforma albo bliska osoba widzi więcej, niż trzeba.</p></article>
    <article><span class="num">03</span><h3>Zamknięcie w aplikacji</h3><p>Vendor lock-in: dane trudno zabrać i przenieść gdzie indziej.</p></article>
  </div>
</div>

---

<div class="slide principles">
  <header class="meta"><span><i>02</i>Odpowiedź</span><span>Open source</span></header>
  <div class="copy">
    <div class="eyebrow">Lunaria</div>
    <h2>Trzy zasady.<br /><em>Zero kompromisów.</em></h2>
  </div>
  <div class="cards three tall">
    <article class="berry"><span class="num">01</span><h3>Bez paywalla</h3><p>Zapisywanie cyklu i prognozy są podstawą, nie płatnym dodatkiem.</p></article>
    <article class="aqua"><span class="num">02</span><h3>Twój serwer</h3><p>Open source i self-hosting pozwalają wybrać, gdzie mieszkają dane.</p></article>
    <article class="mauve"><span class="num">03</span><h3>Zgoda, nie domysł</h3><p>Partner widzi tylko to, co użytkowniczka świadomie wybierze.</p></article>
  </div>
</div>

---

<div class="slide calendar">
  <header class="meta"><span><i>03</i>Codzienność</span><span>Kalendarz</span></header>
  <div class="copy narrow">
    <div class="eyebrow">Jedno spojrzenie</div>
    <h2>Kalendarz, który <em>daje kontekst.</em></h2>
    <p class="lead">Historia, objawy i prywatne notatki spotykają się z czytelną prognozą. Zawsze wiadomo, co jest zapisanym faktem, a co estymacją.</p>
    <div class="legend"><span><i class="dot period"></i>okres</span><span><i class="dot fertile"></i>dni płodne</span><span><i class="dot predict"></i>prognoza</span></div>
    <div class="tags"><span>prosto</span><span>zrozumiale</span><span>bez oceniania</span></div>
  </div>
  <div class="halo aqua-halo"></div>
  <img class="mock side-phone" src="/mock-calendar.png" alt="Ekran kalendarza" />
</div>

---

<div class="slide sharing">
  <header class="meta"><span><i>04</i>Granice</span><span>Partner view</span></header>
  <div class="moon moon-c"></div>
  <div class="copy narrow">
    <div class="eyebrow">Partnerstwo na własnych zasadach</div>
    <h2>Bliskość nie wymaga rezygnacji z <em>prywatności.</em></h2>
    <ul class="checks">
      <li>Połączenie wymaga akceptacji obu osób</li>
      <li>Partner ma dostęp tylko do odczytu</li>
      <li>Widzi wyłącznie wybrany zakres danych</li>
      <li>Połączenie można zakończyć w każdej chwili</li>
    </ul>
  </div>
  <img class="mock side-phone" src="/mock-sharing.png" alt="Ustawienia udostępniania" />
</div>

---

<div class="slide system">
  <header class="meta"><span><i>05</i>Gotowe dziś</span><span>Kompletny przepływ</span></header>
  <div class="copy narrow">
    <div class="eyebrow">Od konta po usunięcie danych</div>
    <h2>Technologia, która <em>nie odbiera kontroli.</em></h2>
  </div>
  <div class="flow">
    <div><small>Klient</small><strong>Expo</strong><span>iOS i Android</span></div>
    <b>→</b>
    <div><small>API</small><strong>Rust · Axum</strong><span>bezpieczny backend</span></div>
    <b>→</b>
    <div><small>Dane</small><strong>PostgreSQL</strong><span>pod Twoją kontrolą</span></div>
  </div>
  <div class="export">
    <div class="export-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 4v11m0 0-4.5-4.5M12 15l4.5-4.5M5 19h14" /></svg></div>
    <div>
      <div class="export-tag">Koniec z vendor lock-in</div>
      <h3>Twoje dane zawsze możesz zabrać ze sobą.</h3>
      <p>Jednym przyciskiem pobierasz całą historię w otwartym formacie JSON i przenosisz ją do innej aplikacji, na własny serwer albo po prostu zachowujesz u siebie.</p>
    </div>
  </div>
  <div class="halo mauve-halo"></div>
  <img class="mock side-phone" src="/mock-settings.png" alt="Ekran Lunarii" />
</div>

---

<div class="slide impact">
  <header class="meta"><span><i>06</i>Wpływ</span><span>ImpactHer</span></header>
  <div class="copy">
    <div class="eyebrow">Technologia dla realnej zmiany</div>
    <h2>Usuwamy bariery, które <em>nie powinny istnieć.</em></h2>
  </div>
  <div class="metrics">
    <div><strong>0 zł</strong><span>za podstawowe funkcje i prognozy</span></div>
    <div><strong>100%</strong><span>decyzji o zakresie udostępniania po stronie użytkowniczki</span></div>
    <div><strong>1 klik</strong><span>do pobrania wszystkich danych, cofnięcia zgody lub usunięcia konta</span></div>
  </div>
  <p class="impact-footer">Więcej sprawczości w codziennym zdrowiu, mniej zależności od modelu subskrypcyjnego.</p>
</div>

---

<div class="slide roadmap">
  <header class="meta"><span><i>07</i>Co dalej</span><span>Plan rozwoju</span></header>
  <div class="copy">
    <div class="eyebrow">Rozwijamy świadomie</div>
    <h2>Produkt rośnie z potrzebami użytkowniczki, <em>nie z subskrypcją.</em></h2>
  </div>
  <div class="timeline">
    <div class="step now"><span class="when">Teraz</span><h3>Open-source MVP</h3><p>Kalendarz, prognozy, partner i pełna kontrola danych.</p></div>
    <div class="step"><span class="when">Następnie</span><h3>Self-hosted deployment</h3><p>Prosty własny serwer dla osób, które chcą go prowadzić.</p></div>
    <div class="step"><span class="when">Później</span><h3>Insighty na urządzeniu</h3><p>Lepsze zrozumienie wzorców bez oddawania danych.</p></div>
  </div>
</div>

---

<div class="slide team">
  <header class="meta"><span><i>08</i>Zespół</span><span>HackYeah 2026</span></header>
  <div class="team-copy">
    <div class="eyebrow">Kto za tym stoi</div>
    <h2>Solvro<br /><em>Londyn</em></h2>
    <p class="lead">Wierzymy, że prywatność w technologii zdrowotnej powinna być standardem, a nie opcją premium.</p>
  </div>
  <div class="members">
    <div><i>KG</i>Konrad Guzek</div>
    <div><i>KM</i>Kamil Marczak</div>
    <div><i>MG</i>Michał Gęs</div>
    <div><i>BG</i>Bartosz Gotowski</div>
    <div><i>DL</i>Dawid Linek</div>
    <div><i>DS</i>Dominika Stefaniak</div>
  </div>
</div>

---

<div class="slide closing">
  <header class="meta"><span class="brand"><img src="/lunaria-mark-light.svg" alt="" />Lunaria</span><span>Solvro Londyn · HackYeah 2026</span></header>
  <div class="moon moon-d"></div>
  <div class="closing-copy">
    <div class="closing-mark"><img src="/lunaria-mark.svg" alt="Lunaria" /></div>
    <h2>Technologia, która<br /><em>oddaje kontrolę.</em></h2>
    <div class="pills"><span>Open source</span><span>Self-hostable</span><span>Privacy-first</span></div>
  </div>
</div>
