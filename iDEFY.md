# iDEFY

Koden på idefy.global, som den står i Squarespace: Header code, Footer code og kodeblokkene på siderne.

## 1. Header code

Står i Squarespace under Code Injection, feltet Header, og indlæses på alle sider. Koden indlæses i toppen af hver side, før indholdet vises. Her står sitets data til søgemaskiner og AI, skrifttypen, al CSS og den kode, der viser priserne for det område, kunden har valgt.

### 1.1 Strukturerede data (JSON-LD): organisation, brand og website

Strukturerede data, som søgemaskiner og AI-tjenester læser for at forstå sitet. Her står virksomheden bag iDEFY (AIKON Media), brandet, grundlæggeren, kontaktoplysningerne, returpolitikken og websitet med dets søgefunktion. Blokken ligger i sidehovedet og er derfor med på alle sider.

```
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"Organization","@id":"https://www.idefy.global/#organization","name":"AIKON Media","url":"https://aikon.media/","email":"tl@aikon.nu","telephone":"+45 31 48 81 97","taxID":"27655343","address":{"@type":"PostalAddress","streetAddress":"Hvidemosevej 13A","postalCode":"4070","addressLocality":"Kirke Hyllinge","addressCountry":"DK"},"founder":{"@type":"Person","name":"Thomas Larsen"},"brand":{"@id":"https://www.idefy.global/#brand"},"contactPoint":{"@type":"ContactPoint","contactType":"customer service","url":"https://www.idefy.global/contact","email":"tl@aikon.nu","availableLanguage":"English"},"hasMerchantReturnPolicy":{"@type":"MerchantReturnPolicy","merchantReturnLink":"https://www.idefy.global/refunds-and-returns","returnPolicyCategory":"https://schema.org/MerchantReturnFiniteReturnWindow","merchantReturnDays":14,"returnMethod":"https://schema.org/ReturnByMail","returnFees":"https://schema.org/ReturnFeesCustomerResponsibility","refundType":"https://schema.org/FullRefund","returnPolicyCountry":"DK"}},{"@type":"Brand","@id":"https://www.idefy.global/#brand","name":"iDEFY","url":"https://www.idefy.global/","logo":"https://images.squarespace-cdn.com/content/v1/6aeeeecb0756137545022120/dc9180a4-88db-465a-bbb8-5c99bda414b8/iDEFY_logo_sort_checkout.png","slogan":"Enough is enough","description":"A movement of people who defy injustice in an intelligent, non-violent way, manifested in casual apparel."},{"@type":"WebSite","@id":"https://www.idefy.global/#website","url":"https://www.idefy.global/","name":"iDEFY","description":"A movement of people who defy injustice in an intelligent, non-violent way, manifested in casual apparel.","inLanguage":"en","publisher":{"@id":"https://www.idefy.global/#organization"},"potentialAction":{"@type":"SearchAction","target":{"@type":"EntryPoint","urlTemplate":"https://www.idefy.global/search?q={search_term_string}"},"query-input":"required name=search_term_string"}}]}</script>
```

### 1.2 Beskrivelse ved deling (og:description)

Den tekst, der vises under linket, når en side deles på fx Facebook, X eller Snapchat. Den står i sidehovedet og kommer derfor med på alle sider.

```
<meta property="og:description" content="iDEFY is a movement - a statement manifested in clothing. It’s an intelligent, quiet way of being defiant about all the injustice going on around the world.">
```

### 1.3 Beskrivelse på kategorisiderne

Squarespace giver kategorisiderne i shoppen en tom meta description. Det lille script giver dem sitets beskrivelse, så de også har en tekst i søgeresultaterne.

```
<script>(function(){var m=document.querySelector('meta[name="description"]');if(!m){m=document.createElement('meta');m.name='description';document.head.appendChild(m);}if(!m.content.trim())m.content='iDEFY is a movement - a statement manifested in clothing. It’s an intelligent, quiet way of being defiant about all the injustice going on around the world.';})();</script>
```

### 1.4 Skrifttypen Space Grotesk fra Google Fonts

Henter skrifttypen Space Grotesk fra Google Fonts i vægtene 400, 500 og 700. De to preconnect-linjer åbner forbindelsen til Googles servere tidligt, så skriften kommer hurtigere frem.

```
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap" rel="stylesheet">
```

### 1.5 CSS for hele sitet

Al styling på sitet: farver, typografi, afstande, knapper og alle tilstande (hover, fokus, aktiv osv.) efter Style Tile og Figma. Alle mål skalerer flydende med skærmens bredde, på mobil ud fra en skærm på 390 px og fra 1025 px ud fra en skærm på 1280 px. CSS'en skjuler også Squarespaces eget sidehoved og sidefod, så sitets egne bruges i stedet.

```
<style>
html { font-size: 100% !important; }
:root {
--w: 100vw;
--x: tan(atan2(var(--w), 1px));
--t: 0;
--ua: calc(max(var(--x), 320) / 390 * (1 - var(--t)) * 0.0625rem);
--ub: calc(var(--t) * var(--x) / 1280 * 0.0625rem);
--c-black: #000000;
--c-black-2: #0A0A0A;
--c-grey: #737373;
--c-grey-dark: #4C4546;
--c-grey-light: #E2E2E2;
--c-grey-mid: #C6C6C6;
--c-white: #FFFFFF;
--c-bg: #F9F9F9;
--c-line: #E5E5E5;
--c-search-line: #CFC4C5;
--font: "Space Grotesk", sans-serif;
}
@media (min-width: 1025px) { :root { --t: 1; } }
#header, .header, #footer-sections, footer.sections { display: none !important; }
body { background: var(--c-bg); }
#siteWrapper { min-height: 0 !important; }
body, .idf, .idf * { font-family: var(--font); }
.idf, .idf * { box-sizing: border-box; margin: 0; padding: 0; }
.idf { color: var(--c-black); -webkit-font-smoothing: antialiased; font-kerning: normal; }
.idf ul { list-style: none; }
.idf a { color: inherit; text-decoration: none; }
.idf :is(h1, h2, h3, h4) { color: inherit; }
.idf svg { display: block; fill: currentColor; }
:where(.idf) button { font: inherit; color: inherit; background: none; border: 0; cursor: pointer; }
#siteWrapper, .idf { letter-spacing: 0; }
.idf :where(h1, h2, h3, h4, h5, h6) { letter-spacing: 0; }
.page-section:has(.idf-page) { padding: 0 !important; min-height: 0 !important; background: var(--c-bg) !important; }
.page-section:has(.idf-page) .content-wrapper,
.page-section:has(.idf-page) .content,
.page-section:has(.idf-page) .fluid-engine,
.page-section:has(.idf-page) .fe-block,
.page-section:has(.idf-page) .sqs-block,
.page-section:has(.idf-page) .sqs-block-content,
.page-section:has(.idf-page) .sqs-code-container {
display: block !important; padding: 0 !important; margin: 0 !important;
max-width: none !important; width: 100% !important; min-height: 0 !important;
grid-template-columns: none !important; grid-template-rows: none !important;
}
.page-section:has(.idf-page) .section-background { display: none !important; }
.page-section:has(.idf-page) .section-border { background: var(--c-bg) !important; }
.idf :is(.preFade, .fadeIn, .preScale, .scaleIn, .preSlide, .slideIn, .preClip, .clipIn, .preFlex, .flexIn, .animation-segment-parent-hidden) { opacity: 1 !important; transform: none !important; transition: none !important; animation: none !important; visibility: visible !important; }
.idf-sr { position: absolute !important; width: 1px; height: 1px; margin: -1px; padding: 0; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0; }
.idf-sr { color: var(--c-black); background: var(--c-white); }
.idf-skip { position: absolute; left: calc(8 * var(--ua) + 24 * var(--ub)); top: 0; z-index: 1000; transform: translateY(-120%); background: var(--c-black); color: var(--c-white); padding: calc(8 * var(--ua) + 16 * var(--ub)); font: 700 calc(12 * var(--ua) + 20 * var(--ub))/calc(16 * var(--ua) + 28 * var(--ub)) var(--font); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; }
.idf-skip:focus { transform: none; }
.idf :focus-visible, .idf-skip:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media (prefers-reduced-motion: reduce) { .idf * { transition: none !important; } }
.idf-header { position: relative; z-index: 900; background: var(--c-white); border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); display: grid; grid-template-columns: auto 1fr auto; grid-template-areas: "logo . icons" "sub sub sub"; align-items: center; row-gap: calc(4 * var(--ua) + 0 * var(--ub)); padding: calc(4.1 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(3 * var(--ua) + 22 * var(--ub)); }
html:not(.idf-on) body::before { content: ""; display: block; height: calc(92.65 * var(--ua) + 96 * var(--ub)); }
.idf-logo { grid-area: logo; display: block; width: calc(162.5 * var(--ua) + 187.5 * var(--ub)); height: calc(39 * var(--ua) + 45 * var(--ub)); }
.idf-logo svg { width: 100%; height: 100%; }
.idf-header__sub { grid-area: sub; text-align: center; font-weight: 700; font-size: calc(11.25 * var(--ua) + 18 * var(--ub)); line-height: calc(16.875 * var(--ua) + 33.4 * var(--ub)); letter-spacing: calc(0.44 * var(--ua) + 2 * var(--ub)); text-transform: uppercase; }
.idf-header__sub br { display: none; }
.idf-icons { grid-area: icons; display: flex; gap: calc(0 * var(--ua) + 8 * var(--ub)); }
.idf-icon { display: block; width: calc(46.8 * var(--ua) + 54 * var(--ub)); height: calc(46.8 * var(--ua) + 54 * var(--ub)); }
.idf-icon svg { width: 100%; height: 100%; }
.idf-icon--basket { display: flex; align-items: center; width: auto; }
.idf-icon--basket svg { flex: none; width: calc(46.8 * var(--ua) + 54 * var(--ub)); height: calc(46.8 * var(--ua) + 54 * var(--ub)); }
.idf-icon__n { padding-right: calc(4 * var(--ua) + 9 * var(--ub)); font-family: var(--font); font-weight: 700; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(20 * var(--ua) + 28 * var(--ub)); }
.idf-icon__n:empty { display: none; }
@media (max-width: 1024px) {
.idf-icon--basket { position: relative; }
.idf-icon__n { position: absolute; left: calc(32.5 * var(--ua) + 32.5 * var(--ub)); top: calc(3.65 * var(--ua) + 3.65 * var(--ub)); display: flex; align-items: center; justify-content: center; box-sizing: border-box; min-width: calc(18.7 * var(--ua) + 18.7 * var(--ub)); height: calc(18.7 * var(--ua) + 18.7 * var(--ub)); padding: 0 calc(4 * var(--ua) + 4 * var(--ub)); border-radius: calc(9.35 * var(--ua) + 9.35 * var(--ub)); background: var(--c-black); color: var(--c-white); font-size: calc(14 * var(--ua) + 14 * var(--ub)); line-height: 1; }
@media not all and (pointer: coarse) {
.idf-icon--basket:hover .idf-icon__n { background: var(--c-white); color: var(--c-black); }
.idf-icon--basket:active .idf-icon__n { background: var(--c-white); color: var(--c-black); }
.idf-icon--basket:active .idf-icon__n { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-icon--basket.idf-p:not(#idf-p0) .idf-icon__n { background: var(--c-white); color: var(--c-black); }
}
}
.idf-icon[aria-expanded="true"] { background: var(--c-black); color: var(--c-white); }
@media not all and (pointer: coarse) {
.idf-icon:hover { background: var(--c-black); color: var(--c-white); }
.idf-icon:active { background: var(--c-black); color: var(--c-white); }
.idf-icon:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-icon.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-totop { position: fixed; right: calc(8 * var(--ua) + 24 * var(--ub)); bottom: calc(8 * var(--ua) + 24 * var(--ub)); z-index: 800; display: block; width: calc(49.5 * var(--ua) + 74 * var(--ub)); height: calc(49.5 * var(--ua) + 74 * var(--ub)); padding: 0; border: 0; border-radius: 0; background: var(--c-black); color: var(--c-white); opacity: 0.42; cursor: pointer; }
.idf-totop[hidden] { display: none; }
.idf-totop.idf-totop--off { visibility: hidden; }
.idf-totop svg { display: block; width: 100%; height: 100%; fill: currentColor; }
.idf-totop:focus-visible, .idf-totop:active { opacity: 1; }
@media not all and (pointer: coarse) {
.idf-totop:hover { opacity: 1; }
.idf-totop:active { opacity: 1; }
.idf-totop:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-totop.idf-p:not(#idf-p0) { opacity: 1; }
}
@media print { .idf-totop { display: none; } }
.idf-share { position: fixed; right: calc(8 * var(--ua) + 24 * var(--ub)); bottom: calc(calc(8 * var(--ua) + 24 * var(--ub)) + calc(49.5 * var(--ua) + 74 * var(--ub)) + calc(12.375 * var(--ua) + 18.5 * var(--ub))); z-index: 800; display: block; width: calc(49.5 * var(--ua) + 74 * var(--ub)); height: calc(49.5 * var(--ua) + 74 * var(--ub)); padding: 0; border: 0; border-radius: 0; background: var(--c-black); color: var(--c-white); opacity: 0.42; cursor: pointer; }
.idf-share.idf-share--off { visibility: hidden; }
.idf-share svg { display: block; width: 100%; height: 100%; fill: currentColor; }
.idf-share:focus-visible, .idf-share:active, .idf-share[aria-expanded="true"] { opacity: 1; }
@media not all and (pointer: coarse) {
.idf-share:hover { opacity: 1; }
.idf-share:active { opacity: 1; }
.idf-share:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-share.idf-p:not(#idf-p0) { opacity: 1; }
}
@media print { .idf-share, .idf-sharebox { display: none !important; } }
.idf-sharebox[hidden] { display: none; }
.idf-sharebox__veil { position: fixed; inset: 0; z-index: 790; background: rgba(0, 0, 0, 0.4); }
.idf-sharebox__panel { position: fixed; left: 0; right: 0; bottom: 0; z-index: 900; box-sizing: border-box; padding: calc(16 * var(--ua) + 24 * var(--ub)) calc(16 * var(--ua) + 24 * var(--ub)) calc(38 * var(--ua) + 46 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-bg); color: var(--c-black); font-family: var(--font); }
.idf-sharebox__head { display: flex; align-items: center; justify-content: space-between; gap: calc(8 * var(--ua) + 16 * var(--ub)); margin-bottom: calc(16 * var(--ua) + 24 * var(--ub)); padding-bottom: calc(8 * var(--ua) + 16 * var(--ub)); border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf .idf-sharebox__head h2 { margin: 0; font-family: var(--font); font-weight: 700; font-size: calc(16 * var(--ua) + 24 * var(--ub)); line-height: calc(24 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(1.2 * var(--ua) + 1.9 * var(--ub)); text-transform: uppercase; color: var(--c-black); }
.idf-sharebox__close { display: flex; align-items: center; justify-content: center; flex: none; width: calc(32 * var(--ua) + 48 * var(--ub)); height: calc(32 * var(--ua) + 48 * var(--ub)); margin: 0; padding: 0; border: 0; border-radius: 0; background: transparent; color: var(--c-black); cursor: pointer; }
.idf-sharebox__close svg { display: block; width: calc(18 * var(--ua) + 22 * var(--ub)); height: calc(18 * var(--ua) + 22 * var(--ub)); fill: currentColor; }
.idf-sharebox__close:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-sharebox__list { display: grid; grid-template-columns: 1fr; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf .idf-sharebox__btn { display: flex; align-items: center; justify-content: center; gap: 8px; box-sizing: border-box; width: 100%; height: calc(48 * var(--ua) + 64 * var(--ub)); margin: 0; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); border-radius: 0; background: var(--c-white); color: var(--c-black); font-family: var(--font); font-weight: 700; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(20 * var(--ua) + 28 * var(--ub)); letter-spacing: 0; text-transform: uppercase; text-decoration: none; white-space: nowrap; cursor: pointer; }
.idf-sharebox__btn svg { display: block; flex: none; width: calc(20 * var(--ua) + 28 * var(--ub)); height: calc(20 * var(--ua) + 28 * var(--ub)); fill: currentColor; }
.idf-sharebox__btn:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf .idf-sharebox__btn:hover { background: var(--c-black); color: var(--c-white); }
.idf .idf-sharebox__btn:active { background: var(--c-black); color: var(--c-white); }
.idf .idf-sharebox__btn:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf .idf-sharebox__btn.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-scrolling .idf-totop:not(:focus-visible), .idf-scrolling .idf-share:not(:focus-visible):not([aria-expanded="true"]) { visibility: hidden; }
@media (max-width: 1024px) {
.idf-totop, .idf-share { transform: translateY(calc(-1 * var(--idf-lift, 0px))); }
}
@media (min-width: 1025px) {
.idf-sharebox__panel { left: auto; right: calc(calc(8 * var(--ua) + 24 * var(--ub)) + 2px); bottom: calc(calc(8 * var(--ua) + 24 * var(--ub)) + 2 * calc(33 * var(--ua) + 74 * var(--ub)) + calc(0 * var(--ua) + 18.5 * var(--ub)) + calc(0 * var(--ua) + 16 * var(--ub))); width: calc(0 * var(--ua) + 440 * var(--ub)); }
.idf-sharebox__list { grid-template-columns: 1fr 1fr; }
.idf-totop, .idf-share, .idf-sharebox__panel { transform: translateY(calc(-1 * var(--idf-lift, 0px))); transition: transform 0.3s ease-out; }
}
@media (min-width: 1025px) and (prefers-reduced-motion: reduce) {
.idf-totop, .idf-share, .idf-sharebox__panel { transition: none; }
}
.idf-panel { position: absolute; top: calc(100% + calc(1 * var(--ua) + 2 * var(--ub))); right: 0; width: min(100%, calc(390 * var(--ua) + 390 * var(--ub))); background: var(--c-white); padding: calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 14 * var(--ub)); border-left: calc(0 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf-panel[hidden] { display: none; }
.idf-menu { border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); padding-bottom: calc(7 * var(--ua) + 14 * var(--ub)); }
.idf-search { border-bottom: calc(0 * var(--ua) + 2 * var(--ub)) solid var(--c-black); padding-bottom: calc(8 * var(--ua) + 14 * var(--ub)); }
.idf-menu ul { box-shadow: inset 0 calc(1 * var(--ua) + 2 * var(--ub)) 0 var(--c-black); }
.idf-menu li a { display: flex; align-items: center; min-height: calc(44 * var(--ua) + 72 * var(--ub)); padding: calc(8 * var(--ua) + 16 * var(--ub)) 0 calc(7 * var(--ua) + 14 * var(--ub)); border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); font-weight: 700; font-size: calc(20 * var(--ua) + 32 * var(--ub)); line-height: calc(28 * var(--ua) + 40 * var(--ub)); text-transform: uppercase; }
.idf-menu li a[aria-current="page"] { background: var(--c-black); color: var(--c-white); }
@media not all and (pointer: coarse) {
.idf-menu li a:hover { background: var(--c-black); color: var(--c-white); }
.idf-menu li a:active { background: var(--c-black); color: var(--c-white); }
.idf-menu li a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-menu li a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-search form { display: flex; align-items: center; gap: calc(4 * var(--ua) + 8 * var(--ub)); height: calc(40 * var(--ua) + 64 * var(--ub)); padding: 0 calc(7 * var(--ua) + 14 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line); background: var(--c-white); }
.idf-search svg { flex: none; width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); pointer-events: none; }
.idf-search input { flex: 1; min-width: 0; height: 100%; border: 0; background: transparent; padding: 0; font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font); color: var(--c-black); border-radius: 0; -webkit-appearance: none; appearance: none; }
.idf-search input::placeholder { color: var(--c-grey); opacity: 1; }
.idf-search form:has(input:focus-visible) { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf .idf-search input:focus-visible { outline: 0; }
@media (max-width: 1024px) {
.idf-icons { align-items: center; min-height: calc(46.8 * var(--ua) + 54 * var(--ub)); }
.idf-icon, .idf-icon--basket svg { width: calc(37.44 * var(--ua) + 54 * var(--ub)); height: calc(37.44 * var(--ua) + 54 * var(--ub)); }
.idf-icon--basket { width: auto; }
.idf-icon__n { left: calc(24.16 * var(--ua) + 24.16 * var(--ub)); top: calc(1.06 * var(--ua) + 1.06 * var(--ub)); }
}
.idf-region li a[aria-current="true"] { background: var(--c-black); color: var(--c-white); }
@media not all and (pointer: coarse) {
.idf-region li a:hover { background: var(--c-black); color: var(--c-white); }
.idf-region li a:active { background: var(--c-black); color: var(--c-white); }
.idf-region li a:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-region li a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-regbox[hidden] { display: none; }
html.idf-regopen, html.idf-regopen body { overflow: hidden; }
.idf-regbox__veil { position: fixed; inset: 0; z-index: 990; background: rgba(0, 0, 0, 0.4); }
.idf-regbox__panel { --hm: 877; --hd: 1136; --vh: tan(atan2(100dvh, 1px)); }
.idf-regbox__panel:has(.idf-regbox__need:not([hidden])) { --hm: 915; --hd: 1182; }
.idf-regbox__panel {
--ua: min(calc(max(var(--x), 320) / 390 * (1 - var(--t)) * 0.0625rem), calc(var(--vh) / var(--hm) * (1 - var(--t)) * 0.0625rem));
--ub: min(calc(var(--t) * var(--x) / 1280 * 0.0625rem), calc(var(--t) * var(--vh) / var(--hd) * 0.0625rem));
}
.idf-regbox__panel { position: fixed; left: 50%; top: 50%; z-index: 1000; box-sizing: border-box; width: calc(390 * var(--ua) + 440 * var(--ub)); max-width: 100%; transform: translate(-50%, -50%); overflow: hidden; padding: calc(16 * var(--ua) + 24 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-bg); color: var(--c-black); font-family: var(--font); }
.idf .idf-regbox__panel h2 { display: flex; align-items: center; box-sizing: content-box; min-height: calc(32 * var(--ua) + 48 * var(--ub)); margin: 0 0 calc(16 * var(--ua) + 24 * var(--ub)); padding: 0 0 calc(8 * var(--ua) + 16 * var(--ub)); border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); font-family: var(--font); font-weight: 700; font-size: calc(16 * var(--ua) + 24 * var(--ub)); line-height: calc(24 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(1.2 * var(--ua) + 1.9 * var(--ub)); text-transform: uppercase; color: var(--c-black); }
.idf .idf-regbox__text { margin: 0 0 calc(16 * var(--ua) + 24 * var(--ub)); font-family: var(--font); font-weight: 400; font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(24 * var(--ua) + 24 * var(--ub)); color: var(--c-black); }
.idf .idf-regbox__micro, .idf .idf-regbox__need { margin: 0 0 calc(16 * var(--ua) + 24 * var(--ub)); font-family: var(--font); font-weight: 400; font-size: calc(14 * var(--ua) + 14 * var(--ub)); line-height: calc(22 * var(--ua) + 22 * var(--ub)); color: var(--c-black); }
.idf .idf-regbox__need { font-weight: 700; }
.idf-regbox__need[hidden] { display: none; }
.idf-regbox__list { display: grid; grid-template-columns: 1fr; gap: calc(8 * var(--ua) + 16 * var(--ub)); margin: 0 0 calc(16 * var(--ua) + 24 * var(--ub)); padding: 0; border: 0; min-width: 0; }
.idf-regbox__list label { position: relative; display: block; margin: 0; cursor: pointer; }
.idf-regbox__list input { position: absolute; inset: 0; width: 100%; height: 100%; margin: 0; opacity: 0; cursor: pointer; }
.idf-regbox__list label > span { display: flex; align-items: center; justify-content: center; box-sizing: border-box; height: calc(48 * var(--ua) + 64 * var(--ub)); padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-white); color: var(--c-black); font-weight: 700; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(20 * var(--ua) + 28 * var(--ub)); text-transform: uppercase; white-space: nowrap; }
.idf-regbox__list input:checked + span { background: var(--c-black); color: var(--c-white); }
.idf-regbox__list input:focus-visible + span { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf-regbox__list label:hover > span { background: var(--c-black); color: var(--c-white); }
.idf-regbox__list label:active > span { background: var(--c-black); color: var(--c-white); }
.idf-regbox__list label:active > span { font-weight: 700; } }
@media (pointer: coarse) {
.idf-regbox__list label.idf-p:not(#idf-p0) > span { background: var(--c-black); color: var(--c-white); }
}
.idf-regbox__btns { display: grid; grid-template-columns: 1fr 1fr; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf .idf-regbox__btn { display: flex; align-items: center; justify-content: space-between; box-sizing: border-box; width: 100%; height: calc(55.6667 * var(--ua) + 64 * var(--ub)); margin: 0; padding: 0 calc(9 * var(--ua) + 18 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); border-radius: 0; background: var(--c-white); color: var(--c-black); font: 700 calc(16 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font); letter-spacing: 0; text-transform: uppercase; white-space: nowrap; cursor: pointer; }
.idf .idf-regbox__btn--yes { background: var(--c-black); color: var(--c-white); }
.idf-regbox__btn svg { display: block; flex: none; width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); fill: currentColor; }
@media (max-width: 1024px) { .idf-regbox__btn > span { flex: 1 1 auto; margin-right: calc(25 * var(--ua) + 0 * var(--ub)); text-align: center; } }
.idf .idf-regbox__btn:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf .idf-regbox__btn:hover { background: var(--c-black); color: var(--c-white); }
.idf .idf-regbox__btn:active { background: var(--c-black); color: var(--c-white); }
.idf .idf-regbox__btn:active { font-weight: 700; }
.idf .idf-regbox__btn--yes:hover { background: var(--c-white); color: var(--c-black); }
.idf .idf-regbox__btn--yes:active { background: var(--c-white); color: var(--c-black); }
.idf .idf-regbox__btn--yes:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf .idf-regbox__btn.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
.idf .idf-regbox__btn--yes.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); }
}
@media (min-width: 1025px) {
.idf-regbox__panel { --hd: 824; width: calc(390 * var(--ua) + 880 * var(--ub)); }
.idf-regbox__panel:has(.idf-regbox__need:not([hidden])) { --hd: 876; }
.idf .idf-regbox__panel h2 { min-height: calc(32 * var(--ua) + 56 * var(--ub)); font-size: calc(16 * var(--ua) + 32 * var(--ub)); line-height: calc(24 * var(--ua) + 40 * var(--ub)); letter-spacing: calc(1.2 * var(--ua) + 2.5 * var(--ub)); }
.idf .idf-regbox__text { font-size: calc(16 * var(--ua) + 20 * var(--ub)); line-height: calc(24 * var(--ua) + 30 * var(--ub)); }
.idf .idf-regbox__micro, .idf .idf-regbox__need { font-size: calc(14 * var(--ua) + 18 * var(--ub)); line-height: calc(22 * var(--ua) + 28 * var(--ub)); }
.idf-regbox__list { grid-template-columns: 1fr 1fr; }
.idf-regbox__list label > span { height: calc(48 * var(--ua) + 72 * var(--ub)); font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); }
.idf .idf-regbox__btn { height: calc(55.6667 * var(--ua) + 72 * var(--ub)); padding: 0 calc(9 * var(--ua) + 24 * var(--ub)); font-size: calc(16 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); }
.idf-regbox__btn svg { width: calc(24 * var(--ua) + 36 * var(--ub)); height: calc(24 * var(--ua) + 36 * var(--ub)); }
}
@media (min-width: 1025px) {
.idf-header { grid-template-columns: auto 1fr auto; grid-template-areas: "logo sub icons"; height: calc(72 * var(--ua) + 96 * var(--ub)); padding: 0 calc(8 * var(--ua) + 24 * var(--ub)); border-bottom-color: var(--c-line); }
.idf-header__sub br { display: inline; }
}
.idf-footer { background: var(--c-white); border-top: max(1px, calc(1 * var(--ua) + 1 * var(--ub))) solid var(--c-line); padding: calc(40 * var(--ua) + 71 * var(--ub)) calc(8 * var(--ua) + 52 * var(--ub)) calc(32 * var(--ua) + 56 * var(--ub)) calc(8 * var(--ua) + 53 * var(--ub)); }
.idf-footer__logo { display: block; width: calc(134 * var(--ua) + 134 * var(--ub)); height: calc(48.68 * var(--ua) + 48.68 * var(--ub)); }
.idf-footer__logo svg { width: 100%; height: 100%; }
.idf-footer__est { margin-top: calc(3.59 * var(--ua) + 7.59 * var(--ub)); margin-left: -0.078em; font-weight: 400; font-size: calc(14 * var(--ua) + 14 * var(--ub)); line-height: calc(22 * var(--ua) + 22 * var(--ub)); color: var(--c-grey-dark); }
.idf-footer__cols { display: grid; grid-template-columns: 1fr 1fr; column-gap: calc(16 * var(--ua) + 16 * var(--ub)); margin-top: calc(32 * var(--ua) + 32 * var(--ub)); }
.idf-footer__col h2 { font-weight: 700; font-size: calc(12 * var(--ua) + 12 * var(--ub)); line-height: calc(16 * var(--ua) + 16 * var(--ub)); letter-spacing: calc(0.96 * var(--ua) + 0.96 * var(--ub)); text-transform: uppercase; }
.idf-footer__col ul { margin-top: calc(15 * var(--ua) + 19 * var(--ub)); }
.idf-footer__col li { display: flex; }
.idf-footer__col li + li { margin-top: calc(6 * var(--ua) + 11 * var(--ub)); }
.idf-footer__col a { display: inline-block; font-weight: 400; font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(24 * var(--ua) + 24 * var(--ub)); }
@media not all and (pointer: coarse) {
.idf-footer__col a:hover { background: var(--c-black); color: var(--c-white); }
.idf-footer__col a:active { background: var(--c-black); color: var(--c-white); }
.idf-footer__col a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-footer__col a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-footer__col a[aria-current="page"] { background: var(--c-black); color: var(--c-white); font-weight: 700; }
.idf-footer__col--legal { grid-column: 1 / -1; margin-top: calc(27 * var(--ua) + 27 * var(--ub)); }
.idf-footer__copy { margin-top: calc(35 * var(--ua) + 62 * var(--ub)); border-top: max(1px, calc(1 * var(--ua) + 1 * var(--ub))) solid var(--c-line); padding-top: calc(20 * var(--ua) + 26 * var(--ub)); font-weight: 400; font-size: calc(12 * var(--ua) + 12 * var(--ub)); line-height: calc(16 * var(--ua) + 16 * var(--ub)); color: var(--c-grey-dark); }
.idf-footer__copy p + p { margin-top: calc(6 * var(--ua) + 6 * var(--ub)); }
.idf-footer__copy a { text-decoration: underline; text-underline-offset: 0.2em; }
@media not all and (pointer: coarse) {
.idf-footer__copy a:hover { background: var(--c-black); color: var(--c-white); }
.idf-footer__copy a:active { background: var(--c-black); color: var(--c-white); }
.idf-footer__copy a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-footer__copy a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
@media (min-width: 1025px) {
.idf-footer { display: grid; grid-template-columns: 1fr calc(666 * var(--ua) + 666 * var(--ub)); grid-template-rows: auto auto auto 1fr auto; }
.idf-footer__logo, .idf-footer__est { grid-column: 1; }
.idf-footer__cols { grid-column: 2; grid-row: 1 / 5; grid-template-columns: calc(200 * var(--ua) + 200 * var(--ub)) calc(200 * var(--ua) + 200 * var(--ub)) calc(199 * var(--ua) + 199 * var(--ub)); column-gap: 0; justify-content: space-between; margin-top: 0; align-self: start; }
.idf-footer__col--legal { grid-column: auto; margin-top: 0; }
.idf-footer__copy { grid-column: 1 / -1; display: flex; justify-content: space-between; gap: calc(16 * var(--ua) + 16 * var(--ub)); }
.idf-footer__copy p + p { margin-top: 0; }
}
.idf-top { background: var(--c-white); border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)); }
.idf-top__kicker { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; color: var(--c-grey); }
.idf-top h1 { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 700; font-size: calc(28 * var(--ua) + 48 * var(--ub)); line-height: calc(36 * var(--ua) + 56 * var(--ub)); letter-spacing: calc(-2.6 * var(--ua) + -4.3 * var(--ub)); text-transform: uppercase; overflow-wrap: anywhere; }
.idf-top__intro { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 400; font-size: calc(16 * var(--ua) + 32 * var(--ub)); line-height: calc(24 * var(--ua) + 40 * var(--ub)); color: var(--c-grey-dark); }
.idf-sections { padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)); }
.idf-sec { background: var(--c-white); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); }
.idf-sec + .idf-sec { margin-top: calc(4 * var(--ua) + 16 * var(--ub)); }
.idf-sec summary { list-style: none; cursor: pointer; display: flex; align-items: center; gap: calc(4 * var(--ua) + 16 * var(--ub)); min-height: calc(38 * var(--ua) + 80 * var(--ub)); padding: calc(7 * var(--ua) + 16 * var(--ub)); }
.idf-sec summary::-webkit-details-marker { display: none; }
.idf-sec__num { flex: none; font-weight: 700; font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); color: var(--c-grey); }
.idf-sec h2 { flex: 1; font-weight: 700; font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); text-transform: uppercase; }
.idf-sec__icon { flex: none; width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); }
.idf-sec__icon svg { width: 100%; height: 100%; }
@media not all and (pointer: coarse) {
.idf-sec summary:hover h2 { background: var(--c-black); color: var(--c-white); }
.idf-sec summary:active h2 { background: var(--c-black); color: var(--c-white); }
.idf-sec summary:active h2 { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-sec summary.idf-p:not(#idf-p0) h2 { background: var(--c-black); color: var(--c-white); }
}
.idf-ready .idf-sec[open] summary { display: block; min-height: 0; padding: calc(7 * var(--ua) + 16 * var(--ub)) calc(7 * var(--ua) + 16 * var(--ub)) 0; }
.idf-ready .idf-sec[open] .idf-sec__num { display: inline-block; vertical-align: top; background: var(--c-black); color: var(--c-white); padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); }
.idf-ready .idf-sec[open] h2 { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-ready .idf-sec[open] .idf-sec__icon { display: none; }
html:not(.idf-ready) details[open] > :not(summary) { display: none !important; }
.idf-sec__body { padding: 0 calc(7 * var(--ua) + 16 * var(--ub)) calc(7 * var(--ua) + 16 * var(--ub)); }
.idf-sec__body > * { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-sec__body p, .idf-sec__body li, .idf-sec__body h3, .idf-sec__body .idf-kv { font-weight: 400; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 30 * var(--ub)); }
.idf-sec__body h3, .idf-sec__body strong { font-weight: 700; }
.idf-sec__body ul { padding-left: calc(18 * var(--ua) + 36 * var(--ub)); list-style: disc; }
.idf-sec__body .idf-kv { display: grid; grid-template-columns: max-content minmax(0, 1fr); column-gap: 0.257em; }
.idf-sec__body .idf-kv dt, .idf-sec__body .idf-kv dd { margin: 0; font: inherit; }
.idf-sec__body .idf-kv dd { overflow-wrap: anywhere; }
.idf-sec__body a, .idf-top__intro a, .tweak-global-animations-animation-type-flex .sqs-block :is(.idf-sec__body, .idf-top__intro) :is(p, h1, h2, h3, h4, h5, h6) a { text-decoration: underline; text-underline-offset: 0.2em; background-image: none; transition: none; animation: none; }
@media not all and (pointer: coarse) {
.idf-sec__body a:hover, .idf-top__intro a:hover, .tweak-global-animations-animation-type-flex .sqs-block :is(.idf-sec__body, .idf-top__intro) :is(p, h1, h2, h3, h4, h5, h6) a:hover { background: var(--c-black); color: var(--c-white); animation: none; }
.idf-sec__body a:active, .idf-top__intro a:active, .tweak-global-animations-animation-type-flex .sqs-block :is(.idf-sec__body, .idf-top__intro) :is(p, h1, h2, h3, h4, h5, h6) a:active { background: var(--c-black); color: var(--c-white); animation: none; }
.idf-sec__body a:active, .idf-top__intro a:active, .tweak-global-animations-animation-type-flex .sqs-block :is(.idf-sec__body, .idf-top__intro) :is(p, h1, h2, h3, h4, h5, h6) a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-sec__body a.idf-p:not(#idf-p0), .idf-top__intro a.idf-p:not(#idf-p0), .tweak-global-animations-animation-type-flex .sqs-block :is(.idf-sec__body, .idf-top__intro) :is(p, h1, h2, h3, h4, h5, h6) a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); animation: none; }
}
.idf-sec__body .idf-sc__name { margin-top: calc(16 * var(--ua) + 32 * var(--ub)); display: flex; flex-wrap: wrap; align-items: baseline; column-gap: calc(8 * var(--ua) + 16 * var(--ub)); text-transform: uppercase; }
.idf-sc__model { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); color: var(--c-grey); }
.idf-sec__body .idf-sc__sub { font-weight: 700; font-size: calc(10 * var(--ua) + 14 * var(--ub)); line-height: calc(14 * var(--ua) + 22 * var(--ub)); }
.idf-sc { display: grid; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-sc__fig { width: calc(200 * var(--ua) + 344 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); background: var(--c-white); }
.idf-sc__fig img { display: block; width: 100%; height: auto; }
.idf-sc__tables { display: grid; gap: calc(8 * var(--ua) + 16 * var(--ub)); min-width: 0; }
.idf-sc__scroll { overflow-x: auto; }
.idf-sc__scroll:focus-visible { outline: calc(2 * var(--ua) + 2 * var(--ub)) solid var(--c-black); outline-offset: calc(2 * var(--ua) + 2 * var(--ub)); }
.idf-sc__table { border-collapse: collapse; width: 100%; font-variant-numeric: tabular-nums; }
.idf-sc__table :is(th, td) { border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); padding: calc(4 * var(--ua) + 8 * var(--ub)) calc(2 * var(--ua) + 10 * var(--ub)); font-weight: 400; font-size: calc(9 * var(--ua) + 18 * var(--ub)); line-height: calc(12 * var(--ua) + 24 * var(--ub)); text-align: left; white-space: nowrap; }
.idf-sc__table td { white-space: normal; }
.idf-sc__table thead th { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); font-weight: 700; text-transform: uppercase; }
.idf-sc__table tbody th { font-weight: 700; }
.idf-sc__table--9 :is(th, td) { font-size: calc(8 * var(--ua) + 16 * var(--ub)); }
@media (min-width: 1025px) {
.idf-sc { grid-template-columns: auto 1fr; align-items: start; }
}
.idf-brand { text-transform: none; }
.idf-hero { position: relative; height: calc(224 * var(--ua) + 544 * var(--ub)); background: var(--c-black); overflow: hidden; color: var(--c-white); }
.idf-hero__media, .idf-hero__good { position: absolute; inset: 0; }
.idf-hero__img { position: absolute; left: 0; top: 0; width: 100%; height: 100%; object-fit: cover; display: block; }
.idf-hero__shade { position: absolute; left: 0; right: 0; bottom: 0; height: calc(94 * var(--ua) + 192 * var(--ub)); background: linear-gradient(to bottom, rgb(0 0 0 / 0), rgb(0 0 0 / 0.85)); }
.idf-hero__text { position: absolute; left: 0; right: 0; bottom: 0; height: calc(94 * var(--ua) + 192 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)); pointer-events: none; }
.idf-hero__tag { display: block; width: fit-content; background: var(--c-white); color: var(--c-black); padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 700; font-size: calc(10 * var(--ua) + 16 * var(--ub)); line-height: calc(14 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1 * var(--ua) + 1.7 * var(--ub)); text-transform: uppercase; }
.idf-hero h1 { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 700; font-size: calc(28 * var(--ua) + 48 * var(--ub)); line-height: calc(36 * var(--ua) + 56 * var(--ub)); letter-spacing: calc(-0.6 * var(--ua) + -1 * var(--ub)); text-transform: uppercase; }
.idf-hero__est { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 500; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1 * var(--ua) + 1.7 * var(--ub)); text-transform: uppercase; color: var(--c-grey-light); }
.idf .idf-hero__pause { position: absolute; right: calc(8 * var(--ua) + 24 * var(--ub)); bottom: calc(8 * var(--ua) + 40 * var(--ub)); z-index: 3; width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); padding: 0; border: 0; background: transparent; color: var(--c-white); cursor: pointer; }
@media not all and (pointer: coarse) {
.idf .idf-hero__pause:hover { background: var(--c-white); color: var(--c-black); }
.idf .idf-hero__pause:active { background: var(--c-white); color: var(--c-black); }
.idf .idf-hero__pause:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf .idf-hero__pause.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); }
}
.idf .idf-hero__pause:focus-visible { outline-color: var(--c-white); }
.idf-hero__ico, .idf-hero__ico svg { display: block; width: 100%; height: 100%; }
.idf-hero__ico[hidden] { display: none; }
.idf-home__content { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 24 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)); }
.idf .idf-cta { display: flex; align-items: center; justify-content: space-between; gap: calc(8 * var(--ua) + 0 * var(--ub)); background: var(--c-black); color: var(--c-white); padding: calc(8 * var(--ua) + 16 * var(--ub)); box-shadow: calc(4 * var(--ua) + 8 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) 0 var(--c-grey); }
.idf-cta__text { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-cta__kicker { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 2.5 * var(--ub)); text-transform: uppercase; color: var(--c-grey-mid); }
.idf-cta__title { font-weight: 700; font-size: calc(18 * var(--ua) + 32 * var(--ub)); line-height: calc(24 * var(--ua) + 40 * var(--ub)); letter-spacing: calc(-0.3 * var(--ua) + -0.5 * var(--ub)); text-transform: uppercase; }
.idf-cta__icon { flex: none; width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); }
.idf-cta__icon svg { width: 100%; height: 100%; }
@media not all and (pointer: coarse) {
.idf a.idf-cta:hover { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(1 * var(--ua) + 2 * var(--ub)) var(--c-white), calc(4 * var(--ua) + 8 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) 0 var(--c-grey); }
.idf a.idf-cta:active { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(1 * var(--ua) + 2 * var(--ub)) var(--c-white), calc(4 * var(--ua) + 8 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) 0 var(--c-grey); }
.idf a.idf-cta:active { font-weight: 700; }
.idf a.idf-cta:hover .idf-cta__kicker { color: var(--c-black); }
.idf a.idf-cta:active .idf-cta__kicker { color: var(--c-black); }
.idf a.idf-cta:active .idf-cta__kicker { font-weight: 700; }
}
@media (pointer: coarse) {
.idf a.idf-cta.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(1 * var(--ua) + 2 * var(--ub)) var(--c-white), calc(4 * var(--ua) + 8 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) 0 var(--c-grey); }
.idf a.idf-cta.idf-p:not(#idf-p0) .idf-cta__kicker { color: var(--c-black); }
}
.idf-home__colls { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 16 * var(--ub)); padding-top: calc(8 * var(--ua) + 8 * var(--ub)); }
.idf-home__head { display: flex; justify-content: space-between; align-items: baseline; }
.idf-home__head h2 { font-weight: 700; font-size: calc(24 * var(--ua) + 40 * var(--ub)); line-height: calc(32 * var(--ua) + 48 * var(--ub)); text-transform: uppercase; }
.idf-home__head p { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; color: var(--c-grey); }
.idf-coll { position: relative; background: var(--c-white); border: calc(2 * var(--ua) + 4 * var(--ub)) solid var(--c-black); }
.idf-coll__bar { display: flex; flex-direction: column; gap: calc(2 * var(--ua) + 4 * var(--ub)); background: var(--c-black); color: var(--c-white); padding: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-coll__bar h3 { display: flex; align-items: flex-start; gap: calc(8 * var(--ua) + 16 * var(--ub)); font-weight: 700; font-size: calc(24 * var(--ua) + 40 * var(--ub)); line-height: calc(32 * var(--ua) + 48 * var(--ub)); text-transform: uppercase; }
.idf-coll__bar h3 > span:first-child { flex: none; width: calc(44 * var(--ua) + 72 * var(--ub)); }
.idf-coll__logo { display: block; flex: none; }
.idf-coll__logo svg { width: 100%; height: 100%; }
.idf-coll--embroid .idf-coll__logo { width: calc(90.3 * var(--ua) + 150 * var(--ub)); height: calc(17.5 * var(--ua) + 29 * var(--ub)); margin-top: calc(6.9 * var(--ua) + 9.5 * var(--ub)); }
.idf-coll--graphid .idf-coll__logo { width: calc(88.52 * var(--ua) + 146.43 * var(--ub)); height: calc(22.13 * var(--ua) + 36.61 * var(--ub)); margin-top: calc(7.2 * var(--ua) + 8.91 * var(--ub)); }
.idf-coll__bar p { font-weight: 500; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(8.7 * var(--ua) + 14.4 * var(--ub)); text-transform: uppercase; color: var(--c-grey-mid); }
.idf-coll__grid { display: grid; grid-template-columns: repeat(4, 1fr); height: calc(95 * var(--ua) + 328 * var(--ub)); }
.idf-coll__grid li { position: relative; overflow: hidden; }
.idf-coll__grid li + li { border-left: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf-coll__grid img { display: block; width: 100%; height: 100%; object-fit: cover; }
.idf-coll__grid span { position: absolute; left: calc(4 * var(--ua) + 8 * var(--ub)); bottom: calc(4 * var(--ua) + 8 * var(--ub)); background: var(--c-black); color: var(--c-white); padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 700; font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.54 * var(--ub)); text-transform: uppercase; }
.idf .idf-coll__link { display: flex; justify-content: space-between; align-items: center; height: calc(24 * var(--ua) + 84 * var(--ub)); border-top: calc(2 * var(--ua) + 4 * var(--ub)) solid var(--c-black); padding: calc(6 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)); font-weight: 500; font-size: calc(14 * var(--ua) + 32 * var(--ub)); line-height: calc(22 * var(--ua) + 40 * var(--ub)); }
.idf-coll__link svg { flex: none; width: calc(20 * var(--ua) + 48 * var(--ub)); height: calc(20 * var(--ua) + 48 * var(--ub)); }
.idf-coll__link::after { content: ""; position: absolute; inset: 0; }
@media not all and (pointer: coarse) {
.idf-coll:hover .idf-coll__link { background: var(--c-black); color: var(--c-white); }
.idf-coll:active .idf-coll__link { background: var(--c-black); color: var(--c-white); }
.idf-coll:active .idf-coll__link { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-coll.idf-p:not(#idf-p0) .idf-coll__link { background: var(--c-black); color: var(--c-white); }
}
.idf-home__boxes { display: grid; gap: calc(8 * var(--ua) + 24 * var(--ub)); }
.idf-box { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); border: calc(2 * var(--ua) + 4 * var(--ub)) solid var(--c-black); padding: calc(6 * var(--ua) + 16 * var(--ub)); }
.idf-box--philosophy { background: var(--c-white); box-shadow: calc(4 * var(--ua) + 8 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) 0 var(--c-black); }
.idf-box--donate { background: var(--c-black); color: var(--c-grey-light); }
.idf-box h2 { font-weight: 700; font-size: calc(24 * var(--ua) + 40 * var(--ub)); line-height: calc(32 * var(--ua) + 48 * var(--ub)); }
.idf-box__text { font-weight: 400; font-size: calc(16 * var(--ua) + 32 * var(--ub)); line-height: calc(24 * var(--ua) + 40 * var(--ub)); }
.idf-box__more { font-weight: 700; font-size: calc(20 * var(--ua) + 32 * var(--ub)); line-height: calc(28 * var(--ua) + 40 * var(--ub)); }
.idf-box--donate .idf-box__more { color: var(--c-white); }
.idf-box__more a, .tweak-global-animations-animation-type-flex .sqs-block .idf-box__more a { text-decoration: underline; text-underline-offset: 0.15em; background-image: none; transition: none; }
@media not all and (pointer: coarse) {
.idf-box--philosophy .idf-box__more a:hover, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--philosophy .idf-box__more a:hover { background: var(--c-black); color: var(--c-white); -webkit-text-fill-color: var(--c-white); }
.idf-box--philosophy .idf-box__more a:active, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--philosophy .idf-box__more a:active { background: var(--c-black); color: var(--c-white); -webkit-text-fill-color: var(--c-white); }
.idf-box--philosophy .idf-box__more a:active, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--philosophy .idf-box__more a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-box--philosophy .idf-box__more a.idf-p:not(#idf-p0), .tweak-global-animations-animation-type-flex .sqs-block .idf-box--philosophy .idf-box__more a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); -webkit-text-fill-color: var(--c-white); }
}
@media not all and (pointer: coarse) {
.idf-box--donate .idf-box__more a:hover, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--donate .idf-box__more a:hover { background: var(--c-white); color: var(--c-black); -webkit-text-fill-color: var(--c-black); }
.idf-box--donate .idf-box__more a:active, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--donate .idf-box__more a:active { background: var(--c-white); color: var(--c-black); -webkit-text-fill-color: var(--c-black); }
.idf-box--donate .idf-box__more a:active, .tweak-global-animations-animation-type-flex .sqs-block .idf-box--donate .idf-box__more a:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-box--donate .idf-box__more a.idf-p:not(#idf-p0), .tweak-global-animations-animation-type-flex .sqs-block .idf-box--donate .idf-box__more a.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); -webkit-text-fill-color: var(--c-black); }
}
.idf-box--donate a:focus-visible { outline-color: var(--c-white); }
@media (min-width: 1025px) {
.idf-home__boxes { grid-template-columns: 1fr 1fr; }
}
.idf-shop .page-section.product-list-section { padding: 0 !important; min-height: 0 !important; background: var(--c-bg) !important; }
.idf-shop .product-list-section :is(.section-background, .section-border) { display: none !important; }
.idf-shop .product-list-section ~ .page-section:not(:has(.sqs-block, .fe-block)) { display: none !important; }
.idf-shop .product-list-section :is(.content-wrapper, .content) { max-width: none !important; width: 100% !important; padding: 0 !important; margin: 0 !important; }
.idf-shop .product-list :is(.product-list-header, .product-list-result-count-container, .product-list-category-subnav-container, .product-list-category-select-container, .product-list-filters-container, .product-list-filters-drawer-open-button-container, .nested-category-title) { display: none !important; }
.idf-shop .product-list { padding: 0 calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)) !important; }
.idf-shop .product-list :is(.preFade, .fadeIn, .preScale, .scaleIn, .preSlide, .slideIn, .preClip, .clipIn, .preFlex, .flexIn) { opacity: 1 !important; transform: none !important; transition: none !important; }
.idf-shop .product-list-layout-container:not(.idf-shop__grid) { display: block !important; }
.idf-shop .product-list-container { padding: 0 !important; margin: 0 !important; }
.idf-shopnav { padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) 0; background: var(--c-bg); }
.idf-shopnav ul { display: grid; grid-template-columns: 1fr 1fr; gap: calc(8 * var(--ua) + 24 * var(--ub)); }
.idf-shopnav a { display: block; height: 100%; color: var(--c-white); }
.idf-shopnav .idf-coll__bar { height: 100%; }
.idf-shopnav .idf-coll__logo svg * { fill: currentColor; }
@media not all and (pointer: coarse) {
.idf-shopnav a:hover .idf-coll__bar { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(2 * var(--ua) + 4 * var(--ub)) var(--c-black); }
.idf-shopnav a:active .idf-coll__bar { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(2 * var(--ua) + 4 * var(--ub)) var(--c-black); }
.idf-shopnav a:active .idf-coll__bar { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-shopnav a.idf-p:not(#idf-p0) .idf-coll__bar { background: var(--c-white); color: var(--c-black); box-shadow: inset 0 0 0 calc(2 * var(--ua) + 4 * var(--ub)) var(--c-black); }
}
.idf-shopnav a[aria-current="page"] { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-coll__h { display: flex; align-items: flex-start; gap: calc(8 * var(--ua) + 16 * var(--ub)); font-weight: 700; font-size: calc(24 * var(--ua) + 40 * var(--ub)); line-height: calc(32 * var(--ua) + 48 * var(--ub)); text-transform: uppercase; }
.idf-coll__h > span:first-child { flex: none; width: calc(44 * var(--ua) + 72 * var(--ub)); }
.idf-coll__sub { font-weight: 500; font-size: calc(7 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(5 * var(--ua) + 14.4 * var(--ub)); text-transform: uppercase; color: var(--c-grey-mid); }
@media not all and (pointer: coarse) {
.idf-shopnav a:hover .idf-coll__sub { color: inherit; }
.idf-shopnav a:active .idf-coll__sub { color: inherit; }
.idf-shopnav a:active .idf-coll__sub { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-shopnav a.idf-p:not(#idf-p0) .idf-coll__sub { color: inherit; }
}
.idf-shop .idf-shop__grid { display: grid !important; grid-template-columns: repeat(4, minmax(0, 1fr)) !important; gap: calc(4 * var(--ua) + 16 * var(--ub)) !important; margin: calc(8 * var(--ua) + 24 * var(--ub)) 0 0 !important; padding: 0 !important; width: 100% !important; }
.idf-shop .idf-shop__grid .product-list-item { position: relative; display: flex !important; flex-direction: column; width: auto !important; min-width: 0; margin: 0 !important; padding: 0 !important; background: var(--c-white); }
.idf-shop .product-list-item-link { display: flex; flex-direction: column; flex: 1 1 auto; color: var(--c-black) !important; text-decoration: none !important; }
@supports (grid-template-rows: subgrid) {
.idf-shop .idf-shop__grid .product-list-item { display: grid !important; grid-row: span 2; grid-template-rows: subgrid; row-gap: 0 !important; }
.idf-shop .idf-shop__grid .product-list-item > .product-list-item-link { grid-row: 1; }
.idf-shop .idf-shop__grid .product-list-item > .product-list-item-add-to-cart { grid-row: 2; margin-top: 0 !important; }
.idf-shop .idf-shop__grid .product-list-item > .product-list-item-add-to-cart > :last-child { margin-top: auto !important; }
}
.idf-shop .product-list-image-wrapper { position: relative; height: auto !important; aspect-ratio: 1 / 1 !important; overflow: hidden; margin: 0 !important; padding: 0 !important; }
.idf-shop .product-list-image-wrapper :is(figure, .grid-image-wrapper) { position: absolute !important; inset: 0; width: 100% !important; height: 100% !important; margin: 0 !important; padding: 0 !important; }
.idf-shop .product-list-image-wrapper img { width: 100% !important; height: 100% !important; object-fit: cover !important; }
.idf-shop__tag { position: absolute; left: calc(4 * var(--ua) + 8 * var(--ub)); bottom: calc(4 * var(--ua) + 8 * var(--ub)); z-index: 2; background: var(--c-black); color: var(--c-white); padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); font-family: var(--font); font-weight: 700; font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.54 * var(--ub)); text-transform: uppercase; }
.idf-shop .product-list-item .idf-shop__tag { left: calc(2.45 * var(--ua) + 8 * var(--ub)); bottom: calc(2.45 * var(--ua) + 8 * var(--ub)); padding: calc(1.2 * var(--ua) + 4 * var(--ub)) calc(2.45 * var(--ua) + 8 * var(--ub)); font-size: calc(7.34 * var(--ua) + 24 * var(--ub)); line-height: calc(9.8 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.47 * var(--ua) + 1.54 * var(--ub)); }
.idf-shop .product-list-item-meta { display: flex !important; flex-direction: column; flex: 1 1 auto; margin: 0 !important; padding: 0 !important; }
.idf-shop .product-list-title-price { display: flex !important; flex-direction: column; flex: 1 1 auto; margin: 0 !important; }
.idf-shop .product-list-title-price .product-list-item-title { flex: 1 0 auto; }
.idf-shop .product-list-item-title { margin: 0 !important; padding: calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) 0 !important; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(10 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(14 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(0.75 * var(--ua) + 1.58 * var(--ub)) !important; text-transform: uppercase !important; color: var(--c-black) !important; overflow-wrap: anywhere; }
.idf-shop .product-list-item-price { margin: 0 !important; padding: calc(4 * var(--ua) + 8 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) !important; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(11 * var(--ua) + 24 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 32 * var(--ub)) !important; letter-spacing: 0 !important; color: var(--c-black) !important; }
.idf-shop .product-list-item-price * { font: inherit !important; color: inherit !important; letter-spacing: inherit !important; }
.idf-shop .product-list-item-status { margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) !important; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
.idf-shop .product-list-item-status:is(:empty, :not(:has(*))) { display: none !important; }
@media not all and (pointer: coarse) {
.idf-shop .product-list-item-link:hover { background: var(--c-black); }
.idf-shop .product-list-item-link:active { background: var(--c-black); }
.idf-shop .product-list-item-link:active { font-weight: 700; }
.idf-shop .product-list-item-link:hover :is(.product-list-item-title, .product-list-item-price, .product-list-item-status) { color: var(--c-white) !important; }
.idf-shop .product-list-item-link:active :is(.product-list-item-title, .product-list-item-price, .product-list-item-status) { color: var(--c-white) !important; }
.idf-shop .product-list-item-link:active :is(.product-list-item-title, .product-list-item-price, .product-list-item-status) { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-shop .product-list-item-link.idf-p:not(#idf-p0) { background: var(--c-black); }
.idf-shop .product-list-item-link.idf-p:not(#idf-p0) :is(.product-list-item-title, .product-list-item-price, .product-list-item-status) { color: var(--c-white) !important; }
}
.idf-shop .product-list-item-add-to-cart { display: flex !important; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); margin-top: auto !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) !important; }
.idf-shop .product-list-item-add-to-cart * { font-family: var(--font) !important; }
.idf-shop .product-list-item-add-to-cart :is(.form-wrapper, .form-inner-wrapper, .field-list, fieldset, .variant-select-wrapper) { margin: 0 !important; padding: 0 !important; border: 0 !important; width: 100% !important; min-width: 0; }
.idf-shop .product-list-item-add-to-cart .variant-select-wrapper { position: relative; }
.idf-shop .product-list .product-list-item-add-to-cart .variant-select-wrapper select.variant-select { display: block; width: 100% !important; height: calc(40 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(31 * var(--ua) + 62 * var(--ub)) 0 calc(7 * var(--ua) + 14 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line) !important; border-radius: 0 !important; background: var(--c-white) url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M480-345%20240-585l56-56%20184%20184%20184-184%2056%2056-240%20240Z%22%2F%3E%3C%2Fsvg%3E") no-repeat right calc(3 * var(--ua) + 14 * var(--ub)) center / calc(24 * var(--ua) + 32 * var(--ub)) calc(24 * var(--ua) + 32 * var(--ub)) !important; box-shadow: none !important; color: var(--c-black) !important; font-weight: 400 !important; font-size: calc(16 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 28 * var(--ub)) !important; cursor: pointer; -webkit-appearance: none; appearance: none; }
.idf-shop .product-list .product-list-item-add-to-cart .variant-select-wrapper select.variant-select:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
.idf-shop .product-list-item-add-to-cart :is(.form-input-effects, .variant-select-icon) { display: none !important; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button-wrapper { margin: 0 !important; padding: 0 !important; width: 100% !important; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button { display: flex !important; align-items: center; justify-content: center; width: 100% !important; height: calc(24 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(4 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; box-shadow: none !important; transform: none !important; opacity: 1 !important; font-weight: 700 !important; font-size: calc(6.5 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase !important; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button-inner { display: flex !important; align-items: center; gap: calc(2 * var(--ua) + 8 * var(--ub)); font: inherit !important; color: inherit !important; -webkit-text-fill-color: currentColor; }
.idf-shop .product-list-item-add-to-cart .add-to-cart-text { flex: none !important; white-space: nowrap; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button-inner::before { content: ""; flex: none; width: calc(14 * var(--ua) + 24 * var(--ub)); height: calc(14 * var(--ua) + 24 * var(--ub)); background: currentColor; -webkit-mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M240-80q-33%200-56.5-23.5T160-160v-480q0-33%2023.5-56.5T240-720h80q0-66%2047-113t113-47q66%200%20113%2047t47%20113h80q33%200%2056.5%2023.5T800-640v480q0%2033-23.5%2056.5T720-80H240Zm0-80h480v-480h-80v80q0%2017-11.5%2028.5T600-520q-17%200-28.5-11.5T560-560v-80H400v80q0%2017-11.5%2028.5T360-520q-17%200-28.5-11.5T320-560v-80h-80v480Zm160-560h160q0-33-23.5-56.5T480-800q-33%200-56.5%2023.5T400-720ZM240-160v-480%20480Z%22%2F%3E%3C%2Fsvg%3E") center / contain no-repeat; mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M240-80q-33%200-56.5-23.5T160-160v-480q0-33%2023.5-56.5T240-720h80q0-66%2047-113t113-47q66%200%20113%2047t47%20113h80q33%200%2056.5%2023.5T800-640v480q0%2033-23.5%2056.5T720-80H240Zm0-80h480v-480h-80v80q0%2017-11.5%2028.5T600-520q-17%200-28.5-11.5T560-560v-80H400v80q0%2017-11.5%2028.5T360-520q-17%200-28.5-11.5T320-560v-80h-80v480Zm160-560h160q0-33-23.5-56.5T480-800q-33%200-56.5%2023.5T400-720ZM240-160v-480%20480Z%22%2F%3E%3C%2Fsvg%3E") center / contain no-repeat; }
.idf-shop .product-list .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button { min-height: 0 !important; max-height: none !important; }
@media not all and (pointer: coarse) {
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
.idf-shop__sec + .idf-shop__sec { margin-top: calc(16 * var(--ua) + 48 * var(--ub)); }
.idf-shop__secs { padding-top: calc(8 * var(--ua) + 24 * var(--ub)); }
.idf-cta--head .idf-cta__title { margin: 0; color: var(--c-white); font-size: calc(17 * var(--ua) + 32 * var(--ub)); }
@media not all and (pointer: coarse) {
.idf .idf-cta--head:hover .idf-cta__title { text-decoration: none; }
.idf .idf-cta--head:active .idf-cta__title { text-decoration: none; }
.idf .idf-cta--head:active .idf-cta__title { font-weight: 700; }
}
@media (pointer: coarse) {
.idf .idf-cta--head.idf-p:not(#idf-p0) .idf-cta__title { text-decoration: none; }
}
.idf-shop .idf-shop__sec > .idf-shop__grid { border-top: max(1px, calc(1 * var(--ua) + 1 * var(--ub))) solid var(--c-line) !important; padding-top: calc(8 * var(--ua) + 24 * var(--ub)) !important; }
.idf-shop .product-list-item-add-to-cart fieldset.idf-has-sizes .variant-select-wrapper { display: none !important; }
.idf-more { display: none; }
@media (max-width: 1024px) {
.idf-shop .idf-shop__grid { grid-template-columns: repeat(2, minmax(0, 1fr)) !important; }
.idf-shop--front .product-list-item.idf-more-hide { display: none !important; }
.idf-more { display: flex; justify-content: center; margin-top: calc(8 * var(--ua) + 24 * var(--ub)); overflow-anchor: none; }
.idf-more[hidden] { display: none; }
}
.idf .idf-more__btn { display: flex; align-items: center; justify-content: center; box-sizing: border-box; width: calc(184 * var(--ua) + 217 * var(--ub)); height: calc(48 * var(--ua) + 64 * var(--ub)); margin: 0; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); border-radius: 0; background: var(--c-black); color: var(--c-white); font: 700 calc(16 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font); letter-spacing: 0; text-transform: uppercase; cursor: pointer; }
.idf .idf-more__btn:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf .idf-more__btn:hover { background: var(--c-white); color: var(--c-black); }
.idf .idf-more__btn:active { background: var(--c-white); color: var(--c-black); }
.idf .idf-more__btn:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf .idf-more__btn.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); }
}
@media (max-width: 1024px) {
.idf-shop--front .idf-shopnav .idf-coll__bar { container-type: inline-size; }
.idf-shop--front .idf-shopnav .idf-coll__h { align-items: baseline; gap: 0; height: auto; }
.idf-shop--front .idf-shopnav .idf-coll__h > span:first-child { flex: none; width: auto; margin: 0 5.6173cqw 0 -0.2633cqw; font-size: 16.852cqw; line-height: 1; }
.idf-shop--front .idf-shopnav .idf-coll__h > .idf-coll__logo { flex: none; height: 12.0861cqw; margin: 0 0 3.3852cqw; overflow: visible; }
.idf-shop--front .idf-shopnav .idf-coll__logo svg { display: block; width: 100%; height: auto; overflow: visible; }
.idf-shop--front .idf-shopnav .idf-coll--embroid .idf-coll__h > .idf-coll__logo { width: 64.346cqw; }
.idf-shop--front .idf-shopnav .idf-coll--graphid .idf-coll__h > .idf-coll__logo { width: 61.9088cqw; }
}
@media (max-width: 1024px) {
.idf-shop--front .idf-shopnav .idf-coll__sub { font-size: 5.0681cqw; line-height: 1.3333; letter-spacing: 0.6em; white-space: nowrap; color: #ffffff; }
@media not all and (pointer: coarse) {
.idf-shop--front .idf-shopnav a:hover .idf-coll__sub { color: inherit; }
.idf-shop--front .idf-shopnav a:active .idf-coll__sub { color: inherit; }
.idf-shop--front .idf-shopnav a:active .idf-coll__sub { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-shop--front .idf-shopnav a.idf-p:not(#idf-p0) .idf-coll__sub { color: inherit; }
}
}
@media (max-width: 1024px) {
.idf-shop.idf-shop .product-list-item > .idf-heart { width: calc(25.831 * var(--ua) + 48 * var(--ub)); height: calc(25.831 * var(--ua) + 48 * var(--ub)); }
.idf-shop.idf-shop .product-list-item .idf-shop__tag { left: calc(2.45 * var(--ua) + 8 * var(--ub)); bottom: calc(2.45 * var(--ua) + 8 * var(--ub)); padding: calc(1.5972 * var(--ua) + 4 * var(--ub)) calc(3.26095 * var(--ua) + 8 * var(--ub)); font-size: calc(9.76954 * var(--ua) + 24 * var(--ub)); line-height: calc(13.0438 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.62557 * var(--ua) + 1.54 * var(--ub)); }
.idf-shop.idf-shop .idf-sizes { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: calc(8 * var(--ua) + 8 * var(--ub)); margin-bottom: calc(12 * var(--ua) + 8 * var(--ub)); }
.idf-shop.idf-shop .idf-sizes:has(> button:nth-child(2):last-child) > button:first-child { grid-column: auto; }
.idf-shop.idf-shop .idf-sizes span { height: calc(39.6 * var(--ua) + 64 * var(--ub)); font-size: calc(14 * var(--ua) + 24 * var(--ub)); }
.idf-shop.idf-shop .idf-sizes .idf-sizes__one { grid-column: 1 / -1; justify-self: center; width: calc((100% - calc(8 * var(--ua) + 8 * var(--ub))) / 2); }
.idf-shop.idf-shop .product-list .product-list-item-add-to-cart .sqs-add-to-cart-button.sqs-add-to-cart-button { height: calc(39.6 * var(--ua) + 64 * var(--ub)) !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; }
.idf-shop.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button-inner::before { width: calc(17 * var(--ua) + 24 * var(--ub)); height: calc(17 * var(--ua) + 24 * var(--ub)); }
.idf-shop.idf-shop .product-list-item-add-to-cart .sqs-add-to-cart-button-inner { gap: calc(4 * var(--ua) + 8 * var(--ub)); }
}
.idf-sizes { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); align-content: start; gap: calc(2 * var(--ua) + 8 * var(--ub)); margin: 0 0 calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-sizes--one { align-content: end; }
.idf-sizes:has(> button:nth-child(2):last-child) > button:first-child { grid-column: 2; }
.idf-sizes__one { grid-column: 2 / span 2; background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; text-transform: uppercase; }
.idf-sizes button { display: block; width: 100%; margin: 0; padding: 0; border: 0; background: none; cursor: pointer; }
.idf-sizes span { display: flex; box-sizing: border-box; align-items: center; justify-content: center; height: calc(20 * var(--ua) + 64 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); background: var(--c-white); color: var(--c-black); font-family: var(--font); font-weight: 700; font-size: calc(6 * var(--ua) + 24 * var(--ub)); line-height: calc(6 * var(--ua) + 32 * var(--ub)); letter-spacing: 0; white-space: nowrap; overflow: hidden; }
.idf-sizes [aria-checked="true"] span { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
.idf-sizes button:focus { outline: none; }
.idf-sizes button:focus-visible span { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf-sizes button:hover span { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
.idf-sizes button:active span { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
.idf-sizes button:active span { font-weight: 700; } }
@media (pointer: coarse) {
.idf-sizes button.idf-p:not(#idf-p0) span { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
}
.idf-product .product-detail-section .content-wrapper { padding: 0 !important; max-width: none !important; }
.idf-product .product-detail { padding: 0 !important; margin: 0 !important; max-width: none !important; }
.idf-product .product-detail > :not(.idf-pdp) { display: none !important; }
.idf-product :is(.product-nav, .product-detail-breadcrumbs, .ProductItem-nav) { display: none !important; }
.idf-pdp { background: var(--c-bg); font-family: var(--font); color: var(--c-black); }
.idf-pdp * { box-sizing: border-box; }
.idf-pdp :is(h1, h2, p) { margin: 0; }
.idf-pdp__media { display: flex; flex-direction: column; }
.idf-pdp__pic { position: relative; aspect-ratio: 1; background: var(--c-white); overflow: hidden; }
.idf-pdp__pic { touch-action: pan-y pinch-zoom; }
.idf-pdp__pic img { display: block; width: 100%; height: 100%; object-fit: cover; }
.idf-pdp__badge { position: absolute; left: calc(16 * var(--ua) + 16 * var(--ub)); top: calc(16 * var(--ua) + 16 * var(--ub)); display: flex; align-items: center; background: var(--c-black); padding: calc(5.8 * var(--ua) + 9.6 * var(--ub)) calc(9.9 * var(--ua) + 16.5 * var(--ub)); }
.idf-pdp__badge svg { display: block; width: calc(67.3 * var(--ua) + 112.2 * var(--ub)); height: calc(12.9 * var(--ua) + 21.5 * var(--ub)); fill: var(--c-white); }
.idf-pdp__next { position: absolute; right: calc(16 * var(--ua) + 16 * var(--ub)); display: flex; align-items: center; justify-content: center; padding: 0; border: 0; background: none; color: var(--c-black); cursor: pointer; }
.idf-pdp__next { top: 50%; transform: translateY(-50%); width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); border-radius: 50%; background: var(--c-white); border: calc(0.5 * var(--ua) + 1.5 * var(--ub)) solid var(--c-line); }
.idf-pdp__next svg { width: calc(12 * var(--ua) + 24 * var(--ub)); height: calc(12 * var(--ua) + 24 * var(--ub)); }
@media not all and (pointer: coarse) {
.idf-pdp__next:hover { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
.idf-pdp__next:active { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
.idf-pdp__next:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-pdp__next.idf-p:not(#idf-p0) { background: var(--c-black); border-color: var(--c-black); color: var(--c-white); }
}
.idf-pdp__tabs { display: flex; gap: calc(4 * var(--ua) + 8 * var(--ub)); padding: calc(4 * var(--ua) + 8 * var(--ub)); background: var(--c-white); }
.idf-pdp__tab { flex: 1 1 0; max-width: calc((100% - 5 * calc(4 * var(--ua) + 8 * var(--ub))) / 6); height: calc(36 * var(--ua) + 48 * var(--ub)); padding: 0; border: 0; background: #E8E8E8; color: var(--c-black); font: 700 calc(10 * var(--ua) + 16 * var(--ub))/calc(14 * var(--ua) + 20 * var(--ub)) var(--font); letter-spacing: calc(0.8 * var(--ua) + 1.38 * var(--ub)); cursor: pointer; }
.idf-pdp__tab[aria-pressed="true"] { background: var(--c-black); color: var(--c-white); }
.idf-pdp :is(.idf-pdp__next, .idf-pdp__tab, .idf-pdp__guide, .idf-pdp__all, .idf-fold__sum, select):focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-pdp__info { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 12 * var(--ub)); padding: calc(8 * var(--ua) + 0 * var(--ub)); }
.idf-pdp__row { display: flex; justify-content: space-between; align-items: center; }
.idf-pdp__fit, .idf-pdp__label, .idf-pdp__guide, .idf-pdp__chip { font-weight: 700; font-size: calc(10 * var(--ua) + 16 * var(--ub)); line-height: calc(14 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)); text-transform: uppercase; color: var(--c-black); }
.idf-pdp__chip { background: #E8E8E8; padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-pdp .idf-pdp__guide { text-decoration: underline; text-underline-offset: 0.15em; }
.idf-pdp__title { font-weight: 700 !important; font-size: calc(24 * var(--ua) + 32 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 40 * var(--ub)) !important; letter-spacing: calc(-0.5 * var(--ua) + -0.88 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; overflow-wrap: anywhere; }
.idf-pdp__price { display: flex; justify-content: space-between; align-items: center; padding-bottom: calc(2 * var(--ua) + 4 * var(--ub)); }
.idf-pdp__amount { display: flex; align-items: baseline; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-pdp__amount .product-price { margin: 0 !important; font: 700 calc(24 * var(--ua) + 40 * var(--ub))/calc(32 * var(--ua) + 48 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; color: var(--c-black) !important; }
.idf-pdp__amount .product-price * { font: inherit !important; color: inherit !important; }
.idf-pdp__vat { font-weight: 400; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(22 * var(--ua) + 28 * var(--ub)); color: var(--c-grey-dark); }
.idf-pdp__sizehead { padding-top: calc(2 * var(--ua) + 4 * var(--ub)); }
.idf-fold > summary { list-style: none; }
.idf-fold > summary::-webkit-details-marker { display: none; }
.idf-fold__sum { display: flex; align-items: center; gap: calc(4 * var(--ua) + 16 * var(--ub)); cursor: pointer; }
.idf-fold__t { flex: 1; min-width: 0; }
.idf-fold__arrow, .idf-fold__ico { flex: none; display: flex; width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); }
.idf-fold__arrow svg, .idf-fold__ico svg { width: 100%; height: 100%; }
.idf-fold[open] > summary .idf-fold__arrow { transform: rotate(180deg); }
.idf-fold__body p { font-weight: 400; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(22 * var(--ua) + 30 * var(--ub)); }
.idf-fold--note .idf-fold__sum { background: #E8E8E8; padding: calc(4 * var(--ua) + 8 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)); font-weight: 700; font-size: calc(10 * var(--ua) + 16 * var(--ub)); line-height: calc(14 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)); text-transform: uppercase; }
.idf-fold--note .idf-fold__body { padding: calc(8 * var(--ua) + 16 * var(--ub)) 0 0; }
.idf-fold--trace .idf-fold__sum { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); color: var(--c-grey-dark); }
.idf-fold--trace .idf-fold__body { padding: calc(4 * var(--ua) + 8 * var(--ub)) 0 0; }
.idf-fold--trace .idf-fold__body { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 12 * var(--ub)); }
.idf-fold--trace .idf-fold__body a { color: inherit; text-decoration: underline; }
.idf-trace__countries { display: flex; flex-wrap: wrap; gap: calc(4 * var(--ua) + 8 * var(--ub)) calc(16 * var(--ua) + 24 * var(--ub)); margin: 0; padding: 0; list-style: none; }
.idf-trace__countries li { display: flex; align-items: center; gap: calc(6 * var(--ua) + 8 * var(--ub)); font-weight: 400; font-size: calc(14 * var(--ua) + 20 * var(--ub)); line-height: calc(22 * var(--ua) + 30 * var(--ub)); }
.idf-trace__countries li::before { content: ""; flex: none; width: calc(8 * var(--ua) + 10 * var(--ub)); height: calc(8 * var(--ua) + 10 * var(--ub)); border-radius: 50%; background: var(--c-black); }
.idf-trace__logo { display: block; width: calc(96 * var(--ua) + 160 * var(--ub)); height: auto; }
.idf-trace__home { display: block; align-self: flex-start; }
@media not all and (pointer: coarse) {
.idf-fold__sum:hover { background: var(--c-black) !important; color: var(--c-white) !important; }
.idf-fold__sum:active { background: var(--c-black) !important; color: var(--c-white) !important; }
.idf-fold__sum:active { font-weight: 700; }
.idf-pdp .idf-pdp__guide:hover, .idf-pdp .idf-pdp__all:hover { background: var(--c-black); color: var(--c-white); }
.idf-pdp .idf-pdp__guide:active, .idf-pdp .idf-pdp__all:active { background: var(--c-black); color: var(--c-white); }
.idf-pdp .idf-pdp__guide:active, .idf-pdp .idf-pdp__all:active { font-weight: 700; }
.idf-fold--trace .idf-fold__body a:not(.idf-trace__home):hover, .idf-fold--mtrace .idf-fold__body a:not(.idf-trace__home):hover { background: var(--c-black); color: var(--c-white); }
.idf-fold--trace .idf-fold__body a:not(.idf-trace__home):active, .idf-fold--mtrace .idf-fold__body a:not(.idf-trace__home):active { background: var(--c-black); color: var(--c-white); }
.idf-fold--trace .idf-fold__body a:not(.idf-trace__home):active, .idf-fold--mtrace .idf-fold__body a:not(.idf-trace__home):active { font-weight: 700; }
.idf-pdp__tab:hover { background: var(--c-black); color: var(--c-white); }
.idf-pdp__tab:active { background: var(--c-black); color: var(--c-white); }
.idf-pdp__tab:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-fold__sum.idf-p:not(#idf-p0) { background: var(--c-black) !important; color: var(--c-white) !important; }
.idf-pdp .idf-pdp__guide.idf-p:not(#idf-p0), .idf-pdp .idf-pdp__all.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
.idf-fold--trace .idf-fold__body a:not(.idf-trace__home).idf-p:not(#idf-p0), .idf-fold--mtrace .idf-fold__body a:not(.idf-trace__home).idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
.idf-pdp__tab.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-pdp__variants, .idf-pdp__variants :is(.form-wrapper, .form-inner-wrapper, .field-list, fieldset) { margin: 0 !important; padding: 0 !important; border: 0 !important; min-width: 0; }
.idf-pdp__variants :is(.variant-select-wrapper, .form-input-effects) { display: none !important; }
.idf-pdp__variants :is(.variant-option-title, legend) { position: absolute !important; width: 1px !important; height: 1px !important; margin: 0 !important; padding: 0 !important; overflow: hidden !important; clip-path: inset(50%) !important; white-space: nowrap !important; }
.idf-pdp__variants :is(.variant-radiobtn-wrapper, .variant-radio-wrapper, [class*=radiobtn], [class*=radio-wrapper]) { display: grid !important; grid-template-columns: repeat(8, minmax(0, 1fr)) !important; gap: calc(4 * var(--ua) + 8 * var(--ub)) !important; flex: 1 1 100% !important; width: 100% !important; margin: 0 !important; padding: 0 !important; }
.idf-pdp__variants .option { margin: 0 !important; padding: 0 !important; min-width: 0; }
.idf-pdp__variants label.radio-button-outer-label { position: relative; display: block !important; margin: 0 !important; padding: 0 !important; cursor: pointer; }
.idf-pdp__variants input.radio-button-input { position: absolute !important; inset: 0; width: 100% !important; height: 100% !important; margin: 0 !important; opacity: 0 !important; cursor: pointer; }
.idf-pdp .idf-pdp__variants span.radio-label.radio-label { display: flex !important; align-items: center; justify-content: center; height: calc(40 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line) !important; border-radius: 0 !important; background: var(--c-white) !important; color: var(--c-black) !important; font: 700 calc(14 * var(--ua) + 24 * var(--ub))/calc(20 * var(--ua) + 32 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; white-space: nowrap; }
.idf-pdp__variants input.radio-button-input:checked + .radio-label { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
.idf-pdp__variants input.radio-button-input:focus-visible + .radio-label { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (pointer: coarse) {
.idf-pdp__variants label.radio-button-outer-label:hover .radio-label { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
.idf-pdp__variants label.radio-button-outer-label:active .radio-label { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
.idf-pdp__variants label.radio-button-outer-label:active .radio-label { font-weight: 700; } }
@media (pointer: coarse) {
.idf-pdp__variants label.radio-button-outer-label.idf-p:not(#idf-p0) .radio-label { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
}
.idf-pdp__one { display: grid; grid-template-columns: repeat(8, minmax(0, 1fr)); gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-pdp__one span { grid-column: span 2; display: flex; align-items: center; justify-content: center; height: calc(40 * var(--ua) + 64 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-black); color: var(--c-white); font: 700 calc(14 * var(--ua) + 24 * var(--ub))/calc(20 * var(--ua) + 32 * var(--ub)) var(--font); text-transform: uppercase; white-space: nowrap; }
.idf-pdp__buy { position: relative; display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: calc(4 * var(--ua) + 8 * var(--ub)); padding-top: calc(0 * var(--ua) + 1 * var(--ub)); }
.idf-pdp__atc { display: contents !important; }
.idf-pdp .form-input-effects { display: none !important; }
.idf-pdp .product-quantity-input { position: absolute !important; width: 1px !important; height: 1px !important; margin: 0 !important; padding: 0 !important; overflow: hidden !important; clip-path: inset(50%) !important; white-space: nowrap; }
.idf-pdp__atc .product-quantity-input .form-input-effects { display: none !important; }
.idf-sr-keep { position: absolute !important; width: 1px !important; height: 1px !important; overflow: hidden !important; clip: rect(0 0 0 0) !important; }
.idf-pdp__qty { position: relative; height: calc(48 * var(--ua) + 64 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); background: var(--c-white); }
.idf-pdp__qty select { width: 100%; height: 100%; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: 0; background: transparent; color: var(--c-black); font: 700 calc(14 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font); text-align: center; text-align-last: center; -webkit-appearance: none; appearance: none; cursor: pointer; }
.idf-pdp__qty-ico { position: absolute; left: calc(50% + calc(8 * var(--ua) + 14 * var(--ub))); top: 50%; transform: translateY(-50%); width: calc(20 * var(--ua) + 32 * var(--ub)); height: calc(20 * var(--ua) + 32 * var(--ub)); pointer-events: none; }
.idf-pdp__qty-ico svg { width: 100%; height: 100%; }
.idf-pdp__add, .idf-pdp__add .sqs-add-to-cart-button { margin: 0 !important; padding: 0 !important; width: 100% !important; }
.idf-pdp__add .sqs-add-to-cart-button { display: flex !important; align-items: center; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; min-height: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; box-shadow: none !important; transform: none !important; font: 700 calc(14 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; text-transform: uppercase !important; }
.idf-pdp__add .sqs-add-to-cart-button-inner { display: flex !important; align-items: center; justify-content: flex-start; width: 100%; font: inherit !important; color: inherit !important; -webkit-text-fill-color: currentColor; }
.idf-pdp__basket { display: flex; margin-left: auto; width: calc(20 * var(--ua) + 32 * var(--ub)); height: calc(20 * var(--ua) + 32 * var(--ub)); }
.idf-pdp__basket svg { width: 100%; height: 100%; fill: currentColor; }
@media not all and (pointer: coarse) {
.idf-pdp__add .sqs-add-to-cart-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
.idf-pdp__add .sqs-add-to-cart-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
.idf-pdp__add .sqs-add-to-cart-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf-pdp__add .sqs-add-to-cart-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
.idf-pdp__add .sqs-add-to-cart-button:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
@media not all and (min-width: 1025px) {
.idf-pdp__top { display: grid; grid-template-columns: minmax(0, 1fr); row-gap: 0; padding: calc(8 * var(--ua) + 8 * var(--ub)); align-items: start; }
.idf-pdp__top::before { content: ""; grid-column: 1; grid-row: 3 / 8; align-self: stretch; background: var(--c-white); }
.idf-pdp__info { display: contents; }
.idf-pdp__top > *, .idf-pdp__info > * { grid-column: 1; }
.idf-pdp__info > .idf-pdp__row:first-child { display: none; }
.idf-pdp__title { grid-row: 2; margin-bottom: calc(8 * var(--ua) + 8 * var(--ub)) !important; }
.idf-pdp__media { grid-row: 3; }
.idf-pdp__tabs { justify-content: space-between; gap: calc(8 * var(--ua) + 8 * var(--ub)); padding: calc(8 * var(--ua) + 8 * var(--ub)) 0; }
.idf-pdp__tab { max-width: calc((100% - 5 * calc(8 * var(--ua) + 8 * var(--ub))) / 6); height: auto; aspect-ratio: 1 / 1; font-size: calc(20 * var(--ua) + 20 * var(--ub)); line-height: calc(28 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.725 * var(--ua) + 1.725 * var(--ub)); }
.idf-pdp__badge { left: calc(14.4891 * var(--ua) + 14.4891 * var(--ub)); top: calc(14.4891 * var(--ua) + 14.4891 * var(--ub)); padding: calc(8.6935 * var(--ua) + 8.6935 * var(--ub)) calc(14.9419 * var(--ua) + 14.9419 * var(--ub)); }
.idf-pdp__badge svg { width: calc(101.6048 * var(--ua) + 101.6048 * var(--ub)); height: calc(19.4697 * var(--ua) + 19.4697 * var(--ub)); }
.idf-pdp__pic--alt .idf-pdp__badge { display: none; }
.idf-pdp .idf-pdp__pic .idf-heart { right: calc(14.4891 * var(--ua) + 14.4891 * var(--ub)); top: calc(14.4891 * var(--ua) + 14.4891 * var(--ub)); width: calc(25.831 * var(--ua) + 25.831 * var(--ub)); height: calc(25.831 * var(--ua) + 25.831 * var(--ub)); }
.idf-pdp__next { right: calc(14.4891 * var(--ua) + 14.4891 * var(--ub)); width: calc(43.4673 * var(--ua) + 43.4673 * var(--ub)); height: calc(43.4673 * var(--ua) + 43.4673 * var(--ub)); border-width: calc(1.3584 * var(--ua) + 1.3584 * var(--ub)); }
.idf-pdp__next svg { width: calc(21.7337 * var(--ua) + 21.7337 * var(--ub)); height: calc(21.7337 * var(--ua) + 21.7337 * var(--ub)); }
.idf-pdp__top .idf-pdp__price { grid-row: 4; display: grid; grid-template-columns: auto auto; justify-content: start; align-items: center; column-gap: calc(16 * var(--ua) + 16 * var(--ub)); margin: 0 0 calc(8 * var(--ua) + 8 * var(--ub)); padding: 0; }
.idf-pdp__top .idf-pdp__amount { display: contents; }
.idf-pdp .idf-pdp__top .idf-pdp__amount .product-price { grid-column: 1; grid-row: 1; white-space: nowrap; font-size: calc(40 * var(--ua) + 40 * var(--ub)) !important; line-height: calc(48 * var(--ua) + 48 * var(--ub)) !important; }
.idf-pdp__top .idf-pdp__price { align-items: baseline; }
.idf-pdp .idf-pdp__top .idf-pdp__amount .product-price { align-self: baseline; }
.idf-pdp__top .idf-pdp__vat { grid-column: 2; grid-row: 1; align-self: baseline; position: relative; top: calc(-16.875 * var(--ua) + -16.875 * var(--ub)); font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); color: var(--c-black); }
.idf-pdp__top .idf-pdp__price > .idf-pdp__chip { grid-column: 2; grid-row: 1; align-self: baseline; position: relative; top: calc(0.375 * var(--ua) + 0.375 * var(--ub)); padding: 0; background: none; font-weight: 400; font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-pdp__top .idf-pdp__sizehead { grid-row: 5; margin: 0 0 calc(8 * var(--ua) + 8 * var(--ub)); padding: 0; }
.idf-pdp__top .idf-pdp__sizehead :is(.idf-pdp__label, .idf-pdp__guide) { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-pdp__top .idf-pdp__variants { grid-row: 6; width: auto !important; min-width: 0 !important; margin: 0 0 calc(8 * var(--ua) + 8 * var(--ub)) !important; }
.idf-pdp__variants :is(.variant-radiobtn-wrapper, .variant-radio-wrapper, [class*=radiobtn], [class*=radio-wrapper]) { grid-template-columns: repeat(4, minmax(0, 1fr)) !important; gap: calc(8 * var(--ua) + 8 * var(--ub)) !important; }
.idf-pdp .idf-pdp__top .idf-pdp__variants span.radio-label.radio-label { height: calc(72 * var(--ua) + 72 * var(--ub)) !important; font-size: calc(24 * var(--ua) + 24 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 32 * var(--ub)) !important; }
.idf-pdp__one { grid-template-columns: repeat(4, minmax(0, 1fr)); gap: calc(8 * var(--ua) + 8 * var(--ub)); }
.idf-pdp__one span { height: calc(72 * var(--ua) + 72 * var(--ub)); font-size: calc(24 * var(--ua) + 24 * var(--ub)); line-height: calc(32 * var(--ua) + 32 * var(--ub)); }
.idf-pdp__top .idf-fold--note { grid-row: 7; margin: 0 0 calc(8 * var(--ua) + 8 * var(--ub)); }
.idf-pdp__top .idf-fold--note .idf-fold__sum { height: calc(55.6666667 * var(--ua) + 55.6666667 * var(--ub)); padding: 0 calc(8 * var(--ua) + 8 * var(--ub)) 0 calc(16 * var(--ua) + 16 * var(--ub)); font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-pdp__top .idf-fold--note .idf-fold__arrow { width: calc(40 * var(--ua) + 40 * var(--ub)); height: calc(40 * var(--ua) + 40 * var(--ub)); }
.idf-pdp__top .idf-fold--trace { display: none; }
.idf-pdp__buy { grid-row: 8; margin-top: calc(8 * var(--ua) + 8 * var(--ub)); }
.idf-pdp__top .idf-pdp__qty { height: calc(55.6666667 * var(--ua) + 55.6666667 * var(--ub)); }
.idf-pdp .idf-pdp__top .idf-pdp__add .sqs-add-to-cart-button { height: calc(55.6666667 * var(--ua) + 55.6666667 * var(--ub)) !important; }
.idf-pdp .idf-pdp__top .idf-pdp__add .sqs-add-to-cart-button { font-size: calc(16 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 20 * var(--ub)) !important; }
.idf-pdp__top .idf-pdp__basket { width: calc(24 * var(--ua) + 24 * var(--ub)); height: calc(24 * var(--ua) + 24 * var(--ub)); }
}
@media (min-width: 1025px) { .idf-fold--mtrace { display: none; } }
.idf-fold--mtrace .idf-fold__body a { color: inherit; text-decoration: underline; }
.idf-pdp__more { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 16 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)); }
.idf-pdp__h2 { font-weight: 700 !important; font-size: calc(24 * var(--ua) + 40 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 48 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.15 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
.idf-pdp__folds { display: grid; grid-template-columns: minmax(0, 1fr); }
.idf-pdp__folds .idf-fold { border-bottom: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); padding: calc(8 * var(--ua) + 16 * var(--ub)) 0; }
.idf-pdp__folds .idf-fold:first-child { border-top: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf-pdp__folds .idf-fold__t { font-weight: 700; font-size: calc(20 * var(--ua) + 32 * var(--ub)); line-height: calc(28 * var(--ua) + 40 * var(--ub)); text-transform: uppercase; }
.idf-pdp__folds .idf-fold__body { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); padding-top: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-fold__label, .idf-scale__label { font-weight: 700 !important; font-size: calc(10 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(14 * var(--ua) + 20 * var(--ub)) !important; letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)); text-transform: uppercase; }
.idf-scale { display: flex; flex-direction: column; margin-bottom: calc(4 * var(--ua) + 16 * var(--ub)); }
.idf-scale__bar { position: relative; height: 6px; height: calc(6 * var(--ua) + 6 * var(--ub)); margin-top: calc(14 * var(--ua) + 8 * var(--ub)); background: var(--c-line); }
.idf-scale__bar span { position: absolute; left: 0; top: 0; bottom: 0; background: var(--c-black); }
.idf-scale__ends { display: flex; justify-content: space-between; margin-top: calc(8 * var(--ua) + 8 * var(--ub)) !important; font-weight: 400 !important; font-size: calc(12 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 24 * var(--ub)) !important; color: var(--c-grey); }
@media not all and (min-width: 1025px) {
.idf-pdp .idf-fold__body p:not(.idf-fold__label):not(.idf-scale__label), .idf-pdp .idf-trace__countries li { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(24 * var(--ua) + 24 * var(--ub)); }
.idf-pdp :is(.idf-fold__label, .idf-scale__label) { font-size: calc(16 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 20 * var(--ub)) !important; letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-pdp .idf-scale__ends { font-size: calc(16 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 24 * var(--ub)) !important; }
.idf-pdp .idf-scale__bar { height: calc(12 * var(--ua) + 12 * var(--ub)); }
.idf-pdp .idf-fold__body > .idf-trace__logo, .idf-pdp .idf-trace__home { width: 50%; }
.idf-pdp .idf-trace__home .idf-trace__logo { width: 100%; }
}
.idf-pdp__rel { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 16 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)); }
.idf-pdp__relhead { display: flex; justify-content: space-between; align-items: center; }
.idf-pdp__rel .idf-pdp__h2 { letter-spacing: 0 !important; }
.idf-pdp .idf-pdp__all { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.15 * var(--ub)); text-transform: uppercase; text-decoration: underline; text-underline-offset: 0.15em; color: var(--c-black); }
.idf-pdp__cards { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: calc(4 * var(--ua) + 16 * var(--ub)); margin: 0; padding: 0; list-style: none; }
.idf-pdp__rel .idf-pdp__card:nth-child(n+3) { display: none; }
.idf-pdp__card { display: flex; }
.idf-pdp__card a { flex: 1 1 auto; display: flex; flex-direction: column; background: var(--c-white); color: var(--c-black); text-decoration: none; }
.idf-pdp__cardimg { position: relative; display: block; aspect-ratio: 150 / 173; overflow: hidden; }
.idf-pdp__cardimg img { display: block; width: 100%; height: 100%; object-fit: cover; }
.idf-pdp__card .idf-shop__tag { font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.6 * var(--ua) + 0.98 * var(--ub)); }
.idf-pdp__cardname { flex: 1 0 auto; padding: calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) 0; font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.58 * var(--ub)); text-transform: uppercase; overflow-wrap: anywhere; }
.idf-pdp__cardprice { padding: calc(4 * var(--ua) + 8 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)) calc(8 * var(--ua) + 16 * var(--ub)); font-weight: 700; font-size: calc(14 * var(--ua) + 24 * var(--ub)); line-height: calc(20 * var(--ua) + 32 * var(--ub)); }
@media not all and (pointer: coarse) {
.idf-pdp__card a:hover { background: var(--c-black); color: var(--c-white); }
.idf-pdp__card a:active { background: var(--c-black); color: var(--c-white); }
.idf-pdp__card a:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-pdp__card a.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-pdp__card a:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media (max-width: 1024px) {
.idf .idf-pdp__card > .idf-heart { width: calc(25.831 * var(--ua) + 48 * var(--ub)); height: calc(25.831 * var(--ua) + 48 * var(--ub)); }
.idf-pdp__card .idf-shop__tag { padding: calc(1.5972 * var(--ua) + 4 * var(--ub)) calc(3.26095 * var(--ua) + 8 * var(--ub)); font-size: calc(9.76954 * var(--ua) + 24 * var(--ub)); line-height: calc(13.0438 * var(--ua) + 32 * var(--ub)); letter-spacing: calc(0.62557 * var(--ua) + 1.54 * var(--ub)); }
}
@media (min-width: 1025px) {
.idf-pdp__top { display: grid; grid-template-columns: calc(0 * var(--ua) + 413 * var(--ub)) minmax(0, 1fr); gap: calc(0 * var(--ua) + 24 * var(--ub)); padding: calc(0 * var(--ua) + 24 * var(--ub)); align-items: start; }
.idf-pdp__top > .idf-pdp__info { align-self: stretch; padding-bottom: 0; }
.idf-pdp__info > .idf-pdp__buy { margin-top: auto; }
.idf-pdp__folds { grid-template-columns: repeat(2, minmax(0, 1fr)); column-gap: calc(0 * var(--ua) + 24 * var(--ub)); }
.idf-pdp__folds .idf-fold:nth-child(2) { border-top: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf-pdp__cards { grid-template-columns: repeat(4, minmax(0, 1fr)); }
.idf-pdp__rel .idf-pdp__card:nth-child(n+3) { display: flex; }
}
.system-page { max-width: none !important; padding-left: calc(8 * var(--ua) + 24 * var(--ub)) !important; padding-right: calc(8 * var(--ua) + 24 * var(--ub)) !important; }
.system-page:has(#sqs-cart-root) { max-width: none !important; padding: 0 calc(8 * var(--ua) + 24 * var(--ub)) calc(16 * var(--ua) + 48 * var(--ub)) !important; }
#sqs-cart-root, #sqs-cart-root * { font-family: var(--font) !important; letter-spacing: 0; }
#sqs-cart-root > div { padding-top: calc(8 * var(--ua) + 24 * var(--ub)) !important; }
#sqs-cart-container > div { min-height: 0 !important; }
#sqs-cart-root .cart-title { margin: 0 0 calc(8 * var(--ua) + 24 * var(--ub)) !important; font-weight: 700 !important; font-size: calc(24 * var(--ua) + 40 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 48 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.15 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
#sqs-cart-root .cart-container { border-top: max(1px, calc(1 * var(--ua) + 2 * var(--ub))) solid var(--c-black); }
#sqs-cart-root .cart-row { align-items: center !important; gap: calc(8 * var(--ua) + 24 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)) 0 !important; margin: 0 !important; border-bottom: max(1px, calc(1 * var(--ua) + 2 * var(--ub))) solid var(--c-black) !important; }
#sqs-cart-root .cart-row-img-wrapper { flex: none !important; width: calc(80 * var(--ua) + 160 * var(--ub)) !important; max-width: none !important; margin: 0 !important; }
#sqs-cart-root .cart-row-img-wrapper { height: auto !important; align-self: flex-start; }
#sqs-cart-root .cart-row-img { width: 100% !important; height: 0 !important; padding-bottom: 100% !important; background-color: var(--c-white) !important; background-size: cover !important; background-position: center !important; }
#sqs-cart-root div:has(> .cart-summary) { width: auto !important; max-width: none !important; margin-left: calc(-1 * calc(8 * var(--ua) + 24 * var(--ub))) !important; margin-right: calc(-1 * calc(8 * var(--ua) + 24 * var(--ub))) !important; padding-left: calc(8 * var(--ua) + 24 * var(--ub)) !important; padding-right: calc(8 * var(--ua) + 24 * var(--ub)) !important; box-sizing: border-box !important; background: var(--c-bg, #F8F8F8) !important; }
#sqs-cart-root .cart-row-title { white-space: normal !important; overflow: visible !important; text-overflow: clip !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(0.9 * var(--ua) + 1.58 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; text-decoration: none !important; overflow-wrap: anywhere; }
@media not all and (pointer: coarse) {
#sqs-cart-root .cart-row-title:hover { background: var(--c-black); color: var(--c-white) !important; }
#sqs-cart-root .cart-row-title:active { background: var(--c-black); color: var(--c-white) !important; }
#sqs-cart-root .cart-row-title:active { font-weight: 700; } }
@media (pointer: coarse) {
#sqs-cart-root .cart-row-title.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white) !important; }
}
#sqs-cart-root .cart-row-variant { margin: calc(4 * var(--ua) + 8 * var(--ub)) 0 0 !important; font-weight: 700 !important; font-size: calc(10 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(14 * var(--ua) + 20 * var(--ub)) !important; letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)) !important; text-transform: uppercase; color: var(--c-grey-dark) !important; }
#sqs-cart-root .cart-row-desc:not(:has(.cart-row-variant))::after { content: "Size: One size"; display: block; margin: calc(4 * var(--ua) + 8 * var(--ub)) 0 0; font-weight: 700; font-size: calc(10 * var(--ua) + 16 * var(--ub)); line-height: calc(14 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)); text-transform: uppercase; color: var(--c-grey-dark); }
#sqs-cart-root .cart-row-qty > div > div { display: flex !important; align-items: center; height: calc(40 * var(--ua) + 64 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line) !important; border-radius: 0 !important; background: var(--c-white) !important; }
#sqs-cart-root .cart-row-qty button { display: flex !important; align-items: center; justify-content: center; width: calc(40 * var(--ua) + 64 * var(--ub)) !important; height: 100% !important; padding: 0 !important; border: 0 !important; background: transparent !important; color: var(--c-black) !important; cursor: pointer; }
#sqs-cart-root .cart-row-qty button svg { width: calc(14 * var(--ua) + 20 * var(--ub)) !important; height: calc(14 * var(--ua) + 20 * var(--ub)) !important; stroke: currentColor !important; }
#sqs-cart-root .cart-row-qty-input { width: calc(32 * var(--ua) + 48 * var(--ub)) !important; height: 100% !important; padding: 0 !important; border: 0 !important; background: transparent !important; color: var(--c-black) !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; text-align: center; }
#sqs-cart-root .cart-row-price { font-weight: 700 !important; font-size: calc(14 * var(--ua) + 24 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 32 * var(--ub)) !important; color: var(--c-black) !important; white-space: nowrap; }
#sqs-cart-root .cart-row > div:has(> .cart-row-remove) { flex: 0 0 auto !important; }
#sqs-cart-root .cart-row-remove { flex: 0 0 auto !important; display: flex !important; align-items: center; justify-content: center; width: calc(32 * var(--ua) + 48 * var(--ub)) !important; height: calc(32 * var(--ua) + 48 * var(--ub)) !important; padding: 0 !important; margin: 0 !important; color: var(--c-black) !important; }
#sqs-cart-root .cart-row-remove svg { display: none !important; }
#sqs-cart-root .cart-row-remove > span { display: flex !important; }
#sqs-cart-root .cart-row-remove > span::before { content: ""; flex: none; width: calc(22 * var(--ua) + 22 * var(--ub)); height: calc(22 * var(--ua) + 22 * var(--ub)); background: currentColor; -webkit-mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M280-120q-33%200-56.5-23.5T200-200v-520h-40v-80h200v-40h240v40h200v80h-40v520q0%2033-23.5%2056.5T680-120H280Zm400-600H280v520h400v-520ZM360-280h80v-360h-80v360Zm160%200h80v-360h-80v360ZM280-720v520-520Z%22%2F%3E%3C%2Fsvg%3E") center / contain no-repeat; mask: url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M280-120q-33%200-56.5-23.5T200-200v-520h-40v-80h200v-40h240v40h200v80h-40v520q0%2033-23.5%2056.5T680-120H280Zm400-600H280v520h400v-520ZM360-280h80v-360h-80v360Zm160%200h80v-360h-80v360ZM280-720v520-520Z%22%2F%3E%3C%2Fsvg%3E") center / contain no-repeat; }
#sqs-cart-root :is(.cart-row-qty button, .cart-row-qty-input, .cart-row-remove, .cart-checkout-button):focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
@media not all and (pointer: coarse) {
#sqs-cart-root :is(.cart-row-qty button, .cart-row-remove):hover { background: var(--c-black) !important; color: var(--c-white) !important; }
#sqs-cart-root :is(.cart-row-qty button, .cart-row-remove):active { background: var(--c-black) !important; color: var(--c-white) !important; }
#sqs-cart-root :is(.cart-row-qty button, .cart-row-remove):active { font-weight: 700; } }
@media (pointer: coarse) {
#sqs-cart-root :is(.cart-row-qty button, .cart-row-remove).idf-p:not(#idf-p0) { background: var(--c-black) !important; color: var(--c-white) !important; }
}
#sqs-cart-root .cart-summary { margin: 0 0 0 auto !important; padding-top: calc(8 * var(--ua) + 24 * var(--ub)) !important; }
#sqs-cart-root .cart-subtotal { align-items: baseline !important; margin: 0 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; }
#sqs-cart-root .cart-subtotal-label { font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.15 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
#sqs-cart-root .cart-subtotal-price { font-weight: 700 !important; font-size: calc(24 * var(--ua) + 40 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 48 * var(--ub)) !important; color: var(--c-black) !important; }
#sqs-cart-root .cart-checkout-button { display: flex !important; align-items: center; justify-content: center; width: 100% !important; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase; text-decoration: none !important; }
@media not all and (pointer: coarse) {
#sqs-cart-root .cart-checkout-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
#sqs-cart-root .cart-checkout-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
#sqs-cart-root .cart-checkout-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
#sqs-cart-root .cart-checkout-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
:is(#sqs-cart-root, .commerce-mini-cart-dialog) :is(a, button)::before { display: none !important; content: none !important; }
#sqs-cart-root .empty-message { margin: 0 0 calc(16 * var(--ua) + 32 * var(--ub)) !important; color: var(--c-black) !important; font-family: var(--font) !important; font-weight: 400 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; }
#sqs-cart-root a.cart-continue-button { display: inline-flex !important; box-sizing: border-box !important; align-items: center; justify-content: center; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase !important; text-decoration: none !important; }
@media not all and (pointer: coarse) {
#sqs-cart-root a.cart-continue-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
#sqs-cart-root a.cart-continue-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
#sqs-cart-root a.cart-continue-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
#sqs-cart-root a.cart-continue-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
#sqs-cart-root a.cart-continue-button:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
#sqs-cart-root a:not(.cart-row-title):not(.cart-checkout-button), #sqs-cart-root button:not([class*=cart-row]) { border-radius: 0 !important; }
#sqs-cart-root p:not([class]) { font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(22 * var(--ua) + 30 * var(--ub)) !important; color: var(--c-black) !important; }
@media not all and (min-width: 1025px) {
#sqs-cart-root .cart-row { display: grid !important; grid-template-columns: 40% minmax(0, 1fr) auto; grid-template-rows: auto 1fr auto auto; column-gap: calc(8 * var(--ua) + 8 * var(--ub)); row-gap: 0; align-items: start !important; }
#sqs-cart-root .cart-row-img-wrapper { grid-column: 1; grid-row: 1 / 5; width: 100% !important; }
#sqs-cart-root .cart-row-desc { grid-column: 2; grid-row: 1; min-width: 0; margin: 0 !important; padding: 0 !important; text-box: trim-start cap alphabetic; }
@supports (text-box: trim-start cap alphabetic) { #sqs-cart-root .cart-row-desc { margin-top: calc(0.0375 * var(--ua) + 0.0375 * var(--ub)) !important; } }
#sqs-cart-root .cart-row-price { grid-column: 2; grid-row: 3; margin: 0 !important; padding: 0 !important; text-align: left !important; font-size: calc(20 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(26 * var(--ua) + 26 * var(--ub)) !important; }
#sqs-cart-root .cart-row-price::after { content: "Incl. VAT"; display: block; font-weight: 400; font-size: calc(10 * var(--ua) + 10 * var(--ub)); line-height: calc(14 * var(--ua) + 14 * var(--ub)); color: var(--c-grey-dark); white-space: normal; }
html.idf-noneu #sqs-cart-root .cart-row-price::after { visibility: hidden; }
#sqs-cart-root .cart-row-qty { grid-column: 2; grid-row: 4; justify-self: start; margin: 0 !important; padding: 0 !important; }
#sqs-cart-root .cart-row-qty, #sqs-cart-root .cart-row-qty > div { width: auto !important; min-width: 0 !important; justify-content: flex-start !important; }
#sqs-cart-root .cart-row-qty > div > div { box-sizing: border-box !important; height: calc(32 * var(--ua) + 32 * var(--ub)); padding: 0 !important; }
#sqs-cart-root .cart-row-qty button { flex: none !important; width: calc(31.3333333 * var(--ua) + 31.3333333 * var(--ub)) !important; height: 100% !important; margin: 0 !important; }
#sqs-cart-root .cart-row-qty-input { flex: none !important; width: calc(31.3333333 * var(--ua) + 31.3333333 * var(--ub)) !important; margin: 0 !important; }
#sqs-cart-root .cart-row > div:has(> .cart-row-remove) { grid-column: 3; grid-row: 1 / 5; align-self: center; display: flex; margin: 0 calc(-1 * calc(3.6666667 * var(--ua) + 3.6666667 * var(--ub))) 0 0 !important; }
#sqs-cart-root .cart-row-remove { justify-content: flex-end !important; opacity: 1 !important; }
}
@supports not (text-box: trim-start cap alphabetic) {
@media not all and (min-width: 1025px) { #sqs-cart-root .cart-row-desc { margin-top: calc(-1 * calc(3.7145 * var(--ua) + 3.7145 * var(--ub))) !important; } }
}
.commerce-mini-cart-dialog { border-radius: 0 !important; }
@media (min-width: 1025px) { .commerce-mini-cart-dialog { width: calc(0 * var(--ua) + 440 * var(--ub)) !important; max-width: none !important; } }
.commerce-mini-cart-dialog.commerce-cart-section-theme { box-sizing: border-box !important; overflow-x: hidden !important; padding: calc(16 * var(--ua) + 24 * var(--ub)) !important; border: max(1px, calc(1 * var(--ua) + 2 * var(--ub))) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-bg) !important; color: var(--c-black) !important; font-family: var(--font) !important; box-shadow: none !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-header { padding: 0 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; align-items: center !important; border-bottom: max(1px, calc(1 * var(--ua) + 2 * var(--ub))) solid var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-header-title { font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(16 * var(--ua) + 24 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 32 * var(--ub)) !important; letter-spacing: calc(1.2 * var(--ua) + 1.9 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-header-title * { color: inherit !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-close-button { display: flex !important; align-items: center; justify-content: center; flex: 0 0 auto !important; width: calc(32 * var(--ua) + 48 * var(--ub)) !important; height: calc(32 * var(--ua) + 48 * var(--ub)) !important; padding: 0 !important; border-radius: 0 !important; border: 0 !important; background: transparent !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-close-icon { width: calc(18 * var(--ua) + 22 * var(--ub)) !important; height: calc(18 * var(--ua) + 22 * var(--ub)) !important; background-color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-details { gap: calc(11 * var(--ua) + 11 * var(--ub)) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-image-container { flex: 0 0 auto !important; width: calc(60 * var(--ua) + 60 * var(--ub)) !important; height: auto !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-image-container img { width: 100% !important; height: auto !important; aspect-ratio: 1 / 1; object-fit: cover; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-info { gap: calc(6 * var(--ua) + 6 * var(--ub)) !important; min-width: 0; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-name-section { gap: calc(11 * var(--ua) + 11 * var(--ub)) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-meta { gap: calc(6 * var(--ua) + 6 * var(--ub)) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-details { padding: calc(8 * var(--ua) + 16 * var(--ub)) 0 !important; border-bottom: max(1px, calc(1 * var(--ua) + 2 * var(--ub))) solid var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-image-container img { border-radius: 0 !important; background: var(--c-white); }
.commerce-mini-cart-dialog :is(.commerce-mini-cart-item-name, .commerce-mini-cart-item-price) { font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(0.9 * var(--ua) + 1.58 * var(--ub)) !important; text-transform: uppercase; color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-price { font-size: calc(14 * var(--ua) + 24 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 32 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: none !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-price * { font: inherit !important; letter-spacing: inherit !important; text-transform: inherit !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-meta { font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(10 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(14 * var(--ua) + 20 * var(--ub)) !important; letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)) !important; text-transform: uppercase; color: var(--c-grey-dark) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-meta * { color: inherit !important; font: inherit !important; letter-spacing: inherit !important; }
.commerce-mini-cart-dialog :is(.commerce-mini-cart-variant-delimiter, .commerce-mini-cart-item-quantity) { display: none !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-variant::before { content: "Size: "; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-meta:not(:has(.commerce-mini-cart-item-variant))::before { content: "Size: One size"; }
.commerce-mini-cart-dialog .commerce-mini-cart-footer { padding-top: calc(16 * var(--ua) + 24 * var(--ub)) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-action-buttons { padding: 0 !important; gap: calc(8 * var(--ua) + 16 * var(--ub)) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-price { flex: 0 0 auto !important; width: auto !important; max-width: none !important; white-space: nowrap !important; text-align: right; }
.commerce-mini-cart-dialog .commerce-mini-cart-item-name { flex: 1 1 auto !important; min-width: 0; width: auto !important; max-width: none !important; }
.commerce-mini-cart-dialog :is(.commerce-mini-cart-view-cart-button, .commerce-mini-cart-checkout-button) { display: flex !important; flex: 1 1 auto !important; min-width: 0 !important; align-items: center; justify-content: center; width: 100% !important; box-sizing: border-box !important; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; min-height: calc(48 * var(--ua) + 64 * var(--ub)) !important; max-height: none !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; white-space: nowrap; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase !important; cursor: pointer; }
.commerce-mini-cart-dialog .commerce-mini-cart-view-cart-button { background: var(--c-white) !important; color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-checkout-button { background: var(--c-black) !important; color: var(--c-white) !important; }
@media not all and (min-width: 1025px) { .commerce-mini-cart-dialog :is(.commerce-mini-cart-view-cart-button, .commerce-mini-cart-checkout-button) { font-size: calc(16 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 20 * var(--ub)) !important; } }
.commerce-mini-cart-dialog .commerce-mini-cart-button-text, .commerce-mini-cart-dialog .commerce-mini-cart-button-text * { font: inherit !important; color: inherit !important; letter-spacing: 0 !important; text-transform: inherit !important; }
@media not all and (pointer: coarse) {
.commerce-mini-cart-dialog .commerce-mini-cart-view-cart-button:hover { background: var(--c-black) !important; color: var(--c-white) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-view-cart-button:active { background: var(--c-black) !important; color: var(--c-white) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-view-cart-button:active { font-weight: 700; }
.commerce-mini-cart-dialog .commerce-mini-cart-checkout-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-checkout-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-checkout-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
.commerce-mini-cart-dialog .commerce-mini-cart-view-cart-button.idf-p:not(#idf-p0) { background: var(--c-black) !important; color: var(--c-white) !important; }
.commerce-mini-cart-dialog .commerce-mini-cart-checkout-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
.commerce-mini-cart-dialog :is(button, a):focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
.page-section:has(.idf-contact) .fluid-engine { display: flex !important; flex-direction: column; }
.page-section:has(.idf-contact) .fe-block:has(.idf-contact) { order: -1; }
.page-section:has(.idf-contact) .sqs-block-form { box-sizing: border-box !important; padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)) !important; }
.page-section:has(.idf-contact) .sqs-block-form { min-height: calc(454 * var(--ua) + 776 * var(--ub)) !important; }
.sqs-block-form:is(.page-section:has(.idf-contact) *) * { font-family: var(--font) !important; }
.page-section:has(.idf-contact) .sqs-block-form form { margin: 0 !important; }
.page-section:has(.idf-contact) .field-list { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.page-section:has(.idf-contact) .sqs-block-form .field-list > .form-item.form-item { margin: 0 !important; padding: 0 !important; border: 0 !important; min-width: 0; width: 100% !important; }
.page-section:has(.idf-contact) .form-item legend { padding: 0; }
.page-section:has(.idf-contact) .form-item .title,
.page-section:has(.idf-contact) .form-item .title * { margin: 0 !important; color: var(--c-black) !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)) !important; text-transform: uppercase; }
.page-section:has(.idf-contact) .form-item .title { display: block; margin-bottom: calc(4 * var(--ua) + 8 * var(--ub)) !important; }
.page-section:has(.idf-contact) .form-item .title .description { margin-left: calc(4 * var(--ua) + 8 * var(--ub)) !important; color: var(--c-grey) !important; opacity: 1 !important; }
.page-section:has(.idf-contact) .form-item.name .caption-text { position: absolute !important; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
.page-section:has(.idf-contact) .form-item.name:has(input[required], input[aria-required="true"]) legend .title span::after { content: "(required)" / ""; margin-left: calc(4 * var(--ua) + 8 * var(--ub)); color: var(--c-grey); }
.page-section:has(.idf-contact) .form-item.name .field { margin: 0 !important; padding: 0 !important; width: 100% !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item :is(input, select, textarea) { display: block; width: 100% !important; height: calc(40 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(7 * var(--ua) + 14 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line) !important; border-radius: 0 !important; background: var(--c-white) !important; box-shadow: none !important; color: var(--c-black) !important; font-weight: 400 !important; font-size: calc(16 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 28 * var(--ub)) !important; -webkit-appearance: none; appearance: none; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item textarea { height: calc(160 * var(--ua) + 256 * var(--ub)) !important; padding: calc(7 * var(--ua) + 14 * var(--ub)) !important; resize: vertical; }
.page-section:has(.idf-contact) .form-item :is(input, textarea)::placeholder { color: var(--c-grey); opacity: 1; }
.page-section:has(.idf-contact) .form-item .form-input-effects { display: none !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item input { box-shadow: inset 0 0 0 100vmax var(--c-white) !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item :is(input, select, textarea):focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
.page-section:has(.idf-contact) .form-item.select > div { position: relative; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item select { padding-right: calc(39 * var(--ua) + 62 * var(--ub)) !important; cursor: pointer; background: var(--c-white) url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20height%3D%2224%22%20viewBox%3D%220%20-960%20960%20960%22%20width%3D%2224%22%3E%3Cpath%20d%3D%22M480-345%20240-585l56-56%20184%20184%20184-184%2056%2056-240%20240Z%22%2F%3E%3C%2Fsvg%3E") no-repeat right calc(7 * var(--ua) + 14 * var(--ub)) center / calc(24 * var(--ua) + 32 * var(--ub)) calc(24 * var(--ua) + 32 * var(--ub)) !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-item.form-item select.show-placeholder { color: var(--c-grey) !important; }
.page-section:has(.idf-contact) .form-item select option { color: var(--c-black); }
.page-section:has(.idf-contact) .form-item.select svg { display: none !important; }
.page-section:has(.idf-contact) .form-button-wrapper { margin: calc(8 * var(--ua) + 16 * var(--ub)) 0 0 !important; padding: 0 !important; }
.page-section:has(.idf-contact) .form-submit-button { display: flex !important; align-items: center; justify-content: center; width: 100% !important; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; box-sizing: border-box !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase !important; }
.page-section:has(.idf-contact) .form-submit-button * { font: inherit !important; color: inherit !important; letter-spacing: inherit !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:is(:focus, :active) { background: var(--c-black) !important; color: var(--c-white) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; box-shadow: none !important; transform: none !important; opacity: 1 !important; }
@media not all and (pointer: coarse) {
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:hover { background: var(--c-black) !important; color: var(--c-white) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; box-shadow: none !important; transform: none !important; opacity: 1 !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:active { background: var(--c-black) !important; color: var(--c-white) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; box-shadow: none !important; transform: none !important; opacity: 1 !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:active { font-weight: 700; }
}
@media (pointer: coarse) {
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button.idf-p:not(#idf-p0) { background: var(--c-black) !important; color: var(--c-white) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; box-shadow: none !important; transform: none !important; opacity: 1 !important; }
}
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px !important; }
@media not all and (pointer: coarse) {
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:active { background: var(--c-white) !important; color: var(--c-black) !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button:active { font-weight: 700; } }
@media (pointer: coarse) {
.page-section:has(.idf-contact) .sqs-block-form .form-button-wrapper .form-submit-button.form-submit-button.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
.page-section:has(.idf-contact) .sqs-block-form .form-field-error.form-field-error { display: block !important; width: fit-content !important; max-width: 100%; margin: 0 0 calc(4 * var(--ua) + 8 * var(--ub)) !important; padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)) !important; border: 0 !important; border-radius: 0 !important; box-shadow: none !important; background: var(--c-black) !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-field-error.form-field-error, .page-section:has(.idf-contact) .sqs-block-form .form-field-error.form-field-error * { color: var(--c-white) !important; font-family: var(--font) !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)) !important; text-transform: uppercase !important; }
.page-section:has(.idf-contact) .sqs-block-form .form-field-error.form-field-error svg { display: none !important; }
.page-section:has(.idf-contact) .sqs-block-form :is(.form-submission-text, .form-submission-text *) { font-weight: 400 !important; font-size: calc(16 * var(--ua) + 32 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 40 * var(--ub)) !important; color: var(--c-black) !important; }
@media (min-width: 1025px) {
.page-section:has(.idf-contact) .fe-block .sqs-block-form.sqs-block-form { width: 50% !important; margin: 0 auto !important; }
}
body#not-found .system-page, .system-page:has(.idf-srch) { padding: 0 !important; max-width: none !important; }
.system-page > .idf { padding-top: 0 !important; }
.idf-sys__body { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 16 * var(--ub)); padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)); }
.idf-field { display: flex; align-items: center; gap: calc(4 * var(--ua) + 8 * var(--ub)); height: calc(40 * var(--ua) + 64 * var(--ub)); padding: 0 calc(7 * var(--ua) + 14 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line); background: var(--c-white); }
.idf-field svg { flex: none; width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); pointer-events: none; }
.idf .idf-field input { flex: 1; min-width: 0; height: 100%; margin: 0; border: 0; background: transparent; padding: 0; font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font); color: var(--c-black); border-radius: 0; box-shadow: none; -webkit-appearance: none; appearance: none; }
.idf-field input::placeholder { color: var(--c-grey); opacity: 1; }
.idf-field input::-webkit-search-cancel-button { display: none; }
.idf-field:has(input:focus-visible) { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf .idf-field input:focus-visible { outline: 0; }
.idf .idf-cta[hidden] { display: none; }
.system-page:has(.idf-srch) .sqs-search-page-notice { display: none !important; }
.system-page:has(.idf-srch) .sqs-search-page-content { box-sizing: border-box; width: 100% !important; display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 16 * var(--ub)); margin: 0 !important; padding: calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 24 * var(--ub)) calc(8 * var(--ua) + 32 * var(--ub)) !important; max-width: none !important; }
.system-page:has(.idf-srch) :is(.sqs-search-container, .sqs-search-page-input, .sqs-search-page-output, .sqs-search-page-result, .sqs-search-container-list) { margin: 0 !important; padding: 0 !important; border: 0 !important; max-width: none !important; width: auto !important; }
.system-page:has(.idf-srch) .sqs-search-page-input .spinner-wrapper { display: none !important; }
.system-page:has(.idf-srch) .sqs-search-page-input form.idf-field { margin: 0 !important; box-sizing: border-box; }
.system-page:has(.idf-srch) .sqs-search-page-input form.idf-field input { flex: 1; min-width: 0; width: auto !important; height: 100% !important; margin: 0 !important; padding: 0 !important; border: 0 !important; border-radius: 0 !important; background: transparent !important; box-shadow: none !important; font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; color: var(--c-black) !important; -webkit-appearance: none; appearance: none; }
.system-page:has(.idf-srch) .sqs-search-page-input form.idf-field input:focus { outline: 0 !important; }
.system-page:has(.idf-srch) .sqs-search-page-input::before, .system-page:has(.idf-srch) .sqs-search-page-input form::before { display: none !important; content: none !important; }
.system-page:has(.idf-srch) .sqs-search-page-output:is(.idf-own, .idf-wait) > :not(.idf-rs) { display: none !important; }
.system-page:has(.idf-srch) .search-results { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 16 * var(--ub)); margin: 0 !important; padding: 0 !important; border: 0 !important; }
.system-page:has(.idf-srch) .search-result { display: block; margin: 0 !important; padding: calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line) !important; border-radius: 0 !important; background: var(--c-white) !important; color: var(--c-black) !important; cursor: pointer; }
.system-page:has(.idf-srch) .search-result .sqs-search-container-item { display: flex !important; align-items: flex-start; gap: calc(8 * var(--ua) + 24 * var(--ub)); margin: 0 !important; padding: 0 !important; border: 0 !important; }
.system-page:has(.idf-srch) .search-result .sqs-main-image-container { flex: none !important; float: none !important; width: calc(80 * var(--ua) + 160 * var(--ub)) !important; height: calc(80 * var(--ua) + 160 * var(--ub)) !important; margin: 0 !important; padding: 0 !important; }
.system-page:has(.idf-srch) .search-result :is(.sqs-main-image-intrinsic, .sqs-main-image) { position: relative !important; width: 100% !important; height: 100% !important; margin: 0 !important; padding: 0 !important; background: var(--c-white); }
.system-page:has(.idf-srch) .search-result .sqs-main-image img { position: absolute !important; left: 0 !important; top: 0 !important; width: 100% !important; height: 100% !important; object-fit: cover; }
.system-page:has(.idf-srch) .search-result .sqs-search-container-item > .sqs-content { flex: 1 1 auto; min-width: 0; display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); margin: 0 !important; padding: 0 !important; }
.system-page:has(.idf-srch) .search-result .sqs-title { margin: 0 !important; padding: 0 !important; font: 700 calc(12 * var(--ua) + 20 * var(--ub))/calc(16 * var(--ua) + 28 * var(--ub)) var(--font) !important; letter-spacing: calc(0.9 * var(--ua) + 1.58 * var(--ub)) !important; text-transform: uppercase; color: inherit !important; overflow-wrap: anywhere; }
.system-page:has(.idf-srch) .search-result .sqs-content .sqs-content { margin: 0 !important; padding: 0 !important; font: 400 calc(14 * var(--ua) + 20 * var(--ub))/calc(22 * var(--ua) + 30 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; color: inherit !important; }
.system-page:has(.idf-srch) .search-result em { font-style: normal; font-weight: 700; }
.system-page:has(.idf-srch) .search-result:focus { outline: none; }
.system-page:has(.idf-srch) .search-result:focus-visible { outline: 2px solid var(--c-black) !important; outline-offset: 3px; }
@media not all and (pointer: coarse) {
.system-page:has(.idf-srch) .search-result:hover { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
.system-page:has(.idf-srch) .search-result:active { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
.system-page:has(.idf-srch) .search-result:active { font-weight: 700; } }
@media (pointer: coarse) {
.system-page:has(.idf-srch) .search-result.idf-p:not(#idf-p0) { background: var(--c-black) !important; border-color: var(--c-black) !important; color: var(--c-white) !important; }
}
.system-page:has(.idf-srch) .sqs-search-page-more-wrapper { margin: calc(8 * var(--ua) + 16 * var(--ub)) 0 0 !important; padding: 0 !important; }
.system-page:has(.idf-srch) .sqs-search-page-more-wrapper.hide, .system-page:has(.idf-srch) .sqs-search-page-more.hide { display: none !important; }
.system-page:has(.idf-srch) .sqs-search-page-more { display: flex !important; align-items: center; justify-content: center; width: 100% !important; box-sizing: border-box; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black) !important; border-radius: 0 !important; background: var(--c-black) !important; color: var(--c-white) !important; font: 700 calc(14 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font) !important; letter-spacing: 0 !important; text-transform: uppercase !important; cursor: pointer; }
.system-page:has(.idf-srch) .sqs-search-page-more * { font: inherit !important; color: inherit !important; letter-spacing: 0 !important; }
.system-page:has(.idf-srch) .sqs-search-page-more::before { display: none !important; content: none !important; }
@media not all and (pointer: coarse) {
.system-page:has(.idf-srch) .sqs-search-page-more:hover { background: var(--c-white) !important; color: var(--c-black) !important; }
.system-page:has(.idf-srch) .sqs-search-page-more:active { background: var(--c-white) !important; color: var(--c-black) !important; }
.system-page:has(.idf-srch) .sqs-search-page-more:active { font-weight: 700; } }
@media (pointer: coarse) {
.system-page:has(.idf-srch) .sqs-search-page-more.idf-p:not(#idf-p0) { background: var(--c-white) !important; color: var(--c-black) !important; }
}
html:is(.idf-acct-wait, .idf-acct-on) main > :not(.idf-acct) { display: none !important; }
html:is(.idf-acct-root, .idf-acct-leave) iframe[src*="/account/frame"] { display: none !important; }
html.idf-acct-root body { overflow: auto !important; }
.idf-acct .idf-sec__body ul:is(.idf-acct__plain, .idf-acct__items, .idf-pdp__cards) { padding-left: 0; list-style: none; }
.idf-acct__grp + .idf-acct__grp { margin-top: calc(16 * var(--ua) + 32 * var(--ub)); padding-top: calc(8 * var(--ua) + 16 * var(--ub)); border-top: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); }
.idf-acct__grp > * + * { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__dl { display: grid; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__dl > div { display: flex; flex-wrap: wrap; align-items: baseline; column-gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-sec__body .idf-acct__dl dt, .idf-acct__label { flex: none; width: calc(176 * var(--ua) + 300 * var(--ub)); font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; color: var(--c-grey); }
.idf-sec__body .idf-acct__dl dd { flex: 1 1 calc(160 * var(--ua) + 300 * var(--ub)); min-width: 0; font-weight: 400; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 30 * var(--ub)); overflow-wrap: anywhere; }
.idf-sec__body .idf-acct__links { display: flex; flex-wrap: wrap; gap: calc(4 * var(--ua) + 8 * var(--ub)) calc(16 * var(--ua) + 32 * var(--ub)); }
.idf-sec__body .idf-acct__note { font-size: calc(10 * var(--ua) + 14 * var(--ub)); line-height: calc(14 * var(--ua) + 22 * var(--ub)); color: var(--c-grey-dark); }
.idf-acct__order { background: var(--c-white); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); padding: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__order > * + * { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__order + .idf-acct__order { margin-top: calc(4 * var(--ua) + 16 * var(--ub)); }
.idf-acct__ohead { display: flex; justify-content: space-between; align-items: center; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__chip { flex: none; background: var(--c-black); color: var(--c-white); padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); font-weight: 700; font-size: calc(10 * var(--ua) + 16 * var(--ub)); line-height: calc(14 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.5 * var(--ub)); text-transform: uppercase; }
.idf-sec__body .idf-acct__ometa { display: flex; flex-wrap: wrap; justify-content: space-between; column-gap: calc(8 * var(--ua) + 16 * var(--ub)); color: var(--c-grey-dark); }
.idf-sec__body .idf-acct__ometa span { font-weight: 700; color: var(--c-black); }
.idf-acct__items { display: grid; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-sec__body .idf-acct__items li { display: flex; align-items: center; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__items img, .idf-acct__noimg { flex: none; display: block; width: calc(64 * var(--ua) + 120 * var(--ub)); height: calc(64 * var(--ua) + 120 * var(--ub)); object-fit: cover; background: var(--c-line); }
.idf-acct__items li > span { display: flex; flex-direction: column; min-width: 0; }
.idf-acct__iname { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(0.9 * var(--ua) + 1.58 * var(--ub)); text-transform: uppercase; overflow-wrap: anywhere; }
.idf-acct__iinfo { font-size: calc(10 * var(--ua) + 14 * var(--ub)); line-height: calc(14 * var(--ua) + 22 * var(--ub)); color: var(--c-grey-dark); }
.idf-acct__filter { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); max-width: calc(374 * var(--ua) + 604 * var(--ub)); }
.idf-acct__filter .idf-acct__label { width: auto; }
.idf-acct__select { position: relative; height: calc(40 * var(--ua) + 64 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line); background: var(--c-white); }
.idf-acct__select select { display: block; width: 100%; height: 100%; margin: 0; padding: 0 calc(31 * var(--ua) + 62 * var(--ub)) 0 calc(7 * var(--ua) + 14 * var(--ub)); border: 0; border-radius: 0; background: transparent; color: var(--c-black); font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font); -webkit-appearance: none; appearance: none; cursor: pointer; }
.idf-acct__select > span { position: absolute; right: calc(7 * var(--ua) + 14 * var(--ub)); top: 50%; transform: translateY(-50%); width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); pointer-events: none; }
.idf-acct__select > span svg { width: 100%; height: 100%; }
.idf-acct__select:has(select:focus-visible) { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf .idf-acct__select select:focus-visible { outline: 0; }
.idf-acct__olist { margin-top: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__favs { margin-top: calc(8 * var(--ua) + 16 * var(--ub)) !important; }
.idf-acct__favs .idf-pdp__card { position: relative; }
.idf-acct__favs .idf-pdp__card a { flex: 1 1 auto; }
.idf-acct__favs .idf-pdp__card a { border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); }
.idf-acct__foot { margin-top: calc(8 * var(--ua) + 24 * var(--ub)); }
.idf .idf-acct__out { display: flex; align-items: center; justify-content: center; width: 100%; height: calc(48 * var(--ua) + 64 * var(--ub)); padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-black); color: var(--c-white); font: 700 calc(14 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font); text-transform: uppercase; cursor: pointer; }
@media not all and (pointer: coarse) {
.idf .idf-acct__out:hover { background: var(--c-white); color: var(--c-black); }
.idf .idf-acct__out:active { background: var(--c-white); color: var(--c-black); }
.idf .idf-acct__out:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf .idf-acct__out.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); }
}
.idf .idf-acct__out:disabled { cursor: wait; }
@media (min-width: 1025px) {
.idf-acct__olist { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: calc(0 * var(--ua) + 16 * var(--ub)) calc(0 * var(--ua) + 24 * var(--ub)); align-items: start; }
.idf-acct__order + .idf-acct__order { margin-top: 0; }
}
.idf .idf-acct__lnk { padding: 0; border: 0; background: none; color: var(--c-black); font: inherit; text-decoration: underline; text-underline-offset: 0.15em; cursor: pointer; }
@media not all and (pointer: coarse) {
.idf .idf-acct__lnk:hover { background: var(--c-black); color: var(--c-white); }
.idf .idf-acct__lnk:active { background: var(--c-black); color: var(--c-white); }
.idf .idf-acct__lnk:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf .idf-acct__lnk.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf .idf-acct__lnk:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-sec__body .idf-acct__links > span { font-weight: 700; }
.idf-sec__body .idf-acct__msg:empty { display: none; }
.idf-sec__body .idf-acct__msg { font-weight: 700; }
.idf-acct__list { display: grid; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__list > li { display: flex; flex-direction: column; align-items: flex-start; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__list > li + li { padding-top: calc(8 * var(--ua) + 16 * var(--ub)); border-top: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); }
.idf-acct__pending { margin-top: calc(8 * var(--ua) + 16 * var(--ub)); padding: calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); }
.idf-acct__pending > * + * { margin-top: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__form { display: flex; flex-direction: column; gap: calc(8 * var(--ua) + 16 * var(--ub)); max-width: calc(374 * var(--ua) + 604 * var(--ub)); margin-top: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__field { display: flex; flex-direction: column; gap: calc(4 * var(--ua) + 8 * var(--ub)); }
.idf-acct__field > label { font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; color: var(--c-black); }
.idf-acct__req { color: var(--c-grey); }
.idf-sec__body .idf-acct__err { width: fit-content; max-width: 100%; margin: 0; padding: calc(2 * var(--ua) + 4 * var(--ub)) calc(4 * var(--ua) + 8 * var(--ub)); background: var(--c-black); color: var(--c-white); font-weight: 700; font-size: calc(12 * var(--ua) + 20 * var(--ub)); line-height: calc(16 * var(--ua) + 28 * var(--ub)); letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)); text-transform: uppercase; }
.idf-sec__body .idf-acct__err[hidden] { display: none; }
.idf .idf-acct__field input { display: block; width: 100%; height: calc(40 * var(--ua) + 64 * var(--ub)); margin: 0; padding: 0 calc(7 * var(--ua) + 14 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line); border-radius: 0; background: var(--c-white); box-shadow: none; color: var(--c-black); font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font); -webkit-appearance: none; appearance: none; }
.idf .idf-acct__field input:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-acct__stripe { display: flex; flex-direction: column; justify-content: center; width: 100%; height: calc(40 * var(--ua) + 64 * var(--ub)); padding: 0 calc(7 * var(--ua) + 14 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-search-line); background: var(--c-white); font: 400 calc(16 * var(--ua) + 20 * var(--ub))/calc(24 * var(--ua) + 28 * var(--ub)) var(--font); box-sizing: border-box; }
.idf-acct__stripe > * { width: 100%; }
.idf-acct__stripe.StripeElement--focus { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-acct__field > label[data-sf] { cursor: default; }
.idf-sec__body .idf-acct__hint { margin-top: calc(-1 * calc(4 * var(--ua) + 8 * var(--ub))); font-size: calc(10 * var(--ua) + 14 * var(--ub)); line-height: calc(14 * var(--ua) + 22 * var(--ub)); color: var(--c-grey-dark); }
.idf-acct__check { display: flex; align-items: center; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf .idf-acct__check input { flex: none; width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); margin: 0; accent-color: var(--c-black); cursor: pointer; }
.idf .idf-acct__check input:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-acct__check label { cursor: pointer; }
.idf-acct__acts { display: flex; flex-direction: column; align-items: center; gap: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf .idf-acct__btn { display: flex; align-items: center; justify-content: center; width: 100%; height: calc(48 * var(--ua) + 64 * var(--ub)); padding: 0 calc(8 * var(--ua) + 16 * var(--ub)); border: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-black); background: var(--c-black); color: var(--c-white); font: 700 calc(14 * var(--ua) + 20 * var(--ub))/calc(20 * var(--ua) + 28 * var(--ub)) var(--font); text-transform: uppercase; cursor: pointer; }
@media not all and (pointer: coarse) {
.idf .idf-acct__btn:hover { background: var(--c-white); color: var(--c-black); }
.idf .idf-acct__btn:active { background: var(--c-white); color: var(--c-black); }
.idf .idf-acct__btn:active { font-weight: 700; }
}
@media (pointer: coarse) {
.idf .idf-acct__btn.idf-p:not(#idf-p0) { background: var(--c-white); color: var(--c-black); }
}
.idf .idf-acct__btn:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf .idf-acct__btn:disabled { cursor: wait; }
.idf-acct__det { margin-top: calc(8 * var(--ua) + 16 * var(--ub)); padding-top: calc(8 * var(--ua) + 16 * var(--ub)); border-top: calc(1 * var(--ua) + 2 * var(--ub)) solid var(--c-line); }
.idf-acct__det[hidden] { display: none; }
.idf-acct__det .idf-acct__dl + .idf-acct__dl { margin-top: calc(8 * var(--ua) + 16 * var(--ub)); }
.idf-acct__order:focus { outline: none; }
.idf-acct__order:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
@media not all and (min-width: 1025px) {
.idf-acct .idf-top__kicker { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-acct .idf-sec .idf-sec__num, .idf-ready .idf-acct .idf-sec[open] .idf-sec__num, .idf-acct .idf-sec h2 { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-acct .idf-sec__body :is(p, li, h3):not(.idf-acct__form *), .idf-acct .idf-sec__body .idf-acct__dl dd { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(24 * var(--ua) + 24 * var(--ub)); }
.idf-acct .idf-sec__body .idf-acct__dl dt { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-acct .idf-sec__body p.idf-acct__note { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); }
.idf.idf-acct .idf-acct__out { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); }
}
@media not all and (min-width: 1025px) {
.idf-sec:not(.idf-acct .idf-sec) .idf-sec__num, .idf-ready .idf-sec[open]:not(.idf-acct .idf-sec) .idf-sec__num, .idf-sec:not(.idf-acct .idf-sec) h2 { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-sec:not(.idf-acct .idf-sec) .idf-sec__body :is(p, li, h3, .idf-kv) { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(24 * var(--ua) + 24 * var(--ub)); }
.idf-sec__body .idf-sc__model { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); letter-spacing: calc(1.5 * var(--ua) + 1.5 * var(--ub)); }
.idf-sec__body .idf-sc__sub { font-size: calc(16 * var(--ua) + 16 * var(--ub)); line-height: calc(20 * var(--ua) + 20 * var(--ub)); }
}
.idf-shop .product-list-item, .idf-pdp__card { position: relative; }
.idf-shop .product-list-item > .idf-heart { position: absolute; right: calc(4.9 * var(--ua) + 16 * var(--ub)); top: calc(4.9 * var(--ua) + 16 * var(--ub)); z-index: 3; display: flex; align-items: center; justify-content: center; width: calc(14.7 * var(--ua) + 48 * var(--ub)); height: calc(14.7 * var(--ua) + 48 * var(--ub)); padding: 0; border: 0; background: none; color: var(--c-black); cursor: pointer; }
.idf-shop .product-list-item > .idf-heart svg { width: 100%; height: 100%; fill: currentColor; }
@media not all and (pointer: coarse) {
.idf-shop .product-list-item > .idf-heart:hover { background: var(--c-black); color: var(--c-white); }
.idf-shop .product-list-item > .idf-heart:active { background: var(--c-black); color: var(--c-white); }
.idf-shop .product-list-item > .idf-heart:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf-shop .product-list-item > .idf-heart.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf-shop .product-list-item > .idf-heart:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf .idf-heart { position: absolute; right: calc(16 * var(--ua) + 16 * var(--ub)); top: calc(16 * var(--ua) + 16 * var(--ub)); z-index: 3; display: flex; align-items: center; justify-content: center; width: calc(24 * var(--ua) + 48 * var(--ub)); height: calc(24 * var(--ua) + 48 * var(--ub)); padding: 0; border: 0; background: none; color: var(--c-black); cursor: pointer; }
.idf .idf-heart svg { width: 100%; height: 100%; fill: currentColor; }
@media not all and (pointer: coarse) {
.idf .idf-heart:hover { background: var(--c-black); color: var(--c-white); }
.idf .idf-heart:active { background: var(--c-black); color: var(--c-white); }
.idf .idf-heart:active { font-weight: 700; } }
@media (pointer: coarse) {
.idf .idf-heart.idf-p:not(#idf-p0) { background: var(--c-black); color: var(--c-white); }
}
.idf .idf-heart:focus-visible { outline: 2px solid var(--c-black); outline-offset: 3px; }
.idf-heart { min-width: 24px; min-height: 24px; }
@media (pointer: coarse) { html, html * { -webkit-tap-highlight-color: transparent !important; } }
html.idf-vat-wait :is(.product-price, .product-list-item-price, .idf-pdp__cardprice, #sqs-cart-root, .commerce-mini-cart, .idf-pdp__vat) { visibility: hidden !important; }
html.idf-noneu .idf-pdp__vat { display: none !important; }
</style>
```

### 1.6 Områder, priser og moms

iDEFY har otte områder med hver sin butiksside og egne priser: EU, Storbritannien, USA, Canada, Australien, Japan, Brasilien og resten af verden. Koden husker kundens valg i en cookie og lægger 25 % moms på priserne i EU. Priserne er skjult, indtil momsen er lagt på, så kunden aldrig ser en forkert pris.

```
<script>
(function () {
  var R = [
    ['eu', 'EU', 'The European Union', '/shop-eu', 'EU (European Union)'],
    ['gbr', 'GBR', 'The United Kingdom', '/shop-gbr', 'Great Britain'],
    ['usa', 'USA', 'The United States of America', '/shop-usa', 'United States of America'],
    ['can', 'CAN', 'Canada', '/shop-can', 'Canada'],
    ['aus', 'AUS', 'Australia', '/shop-aus', 'Australia'],
    ['jpn', 'JPN', 'Japan', '/shop-jpn', 'Japan'],
    ['bra', 'BRA', 'Brazil', '/shop-bra', 'Brazil'],
    ['row', 'Rest of the world', 'Rest of the world', '/shop-rest-of-the-world', 'Rest of the world']
  ];
  var OLD = '/shop';
  var KEEP = 34560000;
  var SEL = '.product-price, .product-list-item-price, .idf-pdp__cardprice, #sqs-cart-root, .commerce-mini-cart';
  var RE = /(€|EUR)(\s?)(\d{1,3}(?:,\d{3})+|\d+)\.(\d{2})/g;
  var root = document.documentElement, eu = null, seen = new WeakMap();
  root.classList.add('idf-vat-wait');
  function find(c) { for (var i = 0; i < R.length; i++) if (R[i][0] === c) return R[i]; return null; }
  var SHOP_RE = new RegExp('^(' + R.map(function (r) { return r[3]; }).concat(OLD).sort(function (a, b) { return b.length - a.length; }).join('|') + ')(?=/|$)');
  var reg = window.idfRegion = {
    list: R, cur: null, keep: false,
    base: function () { return find(reg.cur || 'eu')[3]; },
    url: function (path) {
      var m = String(path).match(SHOP_RE);
      return m ? reg.base() + path.slice(m[1].length) : path;
    },
    of: function (path) {
      var m = String(path).match(SHOP_RE);
      if (!m) return null;
      if (m[1] === OLD) return 'eu';
      for (var i = 0; i < R.length; i++) if (R[i][3] === m[1]) return R[i][0];
      return null;
    },
    set: function (code, keep) {
      if (!find(code)) return;
      document.cookie = 'idf-region=' + code + '.' + (keep ? 1 : 0) + '; path=/; SameSite=Lax; Secure' + (keep ? '; max-age=' + KEEP : '');
      reg.cur = code; reg.keep = !!keep;
      done();
      try { document.dispatchEvent(new CustomEvent('idf-region', { detail: code })); } catch (e) {}
    }
  };
  var m = document.cookie.match(/(?:^|;\s*)idf-region=([a-z]+)\.([01])(?:;|$)/);
  if (m && find(m[1])) { reg.cur = m[1]; reg.keep = m[2] === '1'; }
  function fmt(c) { return String(Math.floor(c / 100)).replace(/\B(?=(\d{3})+(?!\d))/g, ',') + '.' + ('0' + c % 100).slice(-2); }
  function conv(n) {
    var v = n.nodeValue;
    if (seen.get(n) === v || !RE.test(v)) return;
    RE.lastIndex = 0;
    var out = v.replace(RE, function (m, cur, sp, i, d) { var c = parseInt(i.replace(/,/g, ''), 10) * 100 + parseInt(d, 10); return fmt(eu ? Math.round(c * 1.25) : c) + ' EUR'; });
    seen.set(n, out);
    n.nodeValue = out;
  }
  function run() {
    if (eu === null) return;
    document.querySelectorAll(SEL).forEach(function (box) {
      var w = document.createTreeWalker(box, NodeFilter.SHOW_TEXT), n;
      while ((n = w.nextNode())) conv(n);
    });
  }
  function ready() {
    if (eu !== null || !reg.cur) return;
    var page = reg.of(location.pathname);
    eu = (page || reg.cur) === 'eu';
    if (!eu) root.classList.add('idf-noneu');
    run();
    root.classList.remove('idf-vat-wait');
    new MutationObserver(run).observe(root, { childList: true, subtree: true, characterData: true });
  }
  function done() { if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', ready); else ready(); }
  if (reg.cur) done();
})();
</script>
```

## 2. Footer code

Står i Squarespace under Code Injection, feltet Footer, og indlæses på alle sider. Her står sitets eget sidehoved og sidefod, som erstatter Squarespaces, og al den JavaScript, der styrer menuer, søgning, shoppen, produktsiderne, kontosiden og kurven.

### 2.1 Sidehovedet (HTML): logo, søgefelt, områdevælger, kurv, konto og menu

Sitets eget sidehoved med logoet, sloganet og ikonerne for søg, område, kurv, konto og menu. Søgefeltet, områdevælgeren og menuen ligger klar som skjulte paneler. HTML'en står i en template og sættes ind på siden af JavaScript (2.7).

```
<template id="idf-header-tpl">
<svg xmlns="http://www.w3.org/2000/svg" style="position:absolute;width:0;height:0;overflow:hidden" aria-hidden="true" focusable="false"><symbol id="idf-s-logo" viewBox="159 163.9167 4996.0117 1195.0324"><g fill="rgb(1,1,1)"><path d="M2919.4 1038.3V1358.9H1924.3V164.0H2919.4V488.7H2286.5V601.1H2919.4V925.9H2286.5V1038.3H2919.4ZM3040.2 164.0H3943.7V488.7H3402.4V601.1H3943.7V925.9H3402.4V1358.9H3040.2ZM4730.5 794.7 4730.6 1358.9H4393.3V789.0L4332.4 694.0C4264.0 587.3 4270.7 597.6 4110.2 353.4C4045.5 254.9 3991.7 172.0 3990.6 169.1C3988.9 164.9 4028.5 164.1 4185.5 164.9L4382.5 166.0L4444.7 266.0C4478.9 320.9 4521.2 389.1 4538.7 417.5C4556.2 445.8 4572.1 469.3 4574.2 469.5C4576.2 469.8 4621.4 401.6 4674.5 318.0L4771.2 166.0L4963.1 164.9L5155.0 163.9L5041.6 332.4C4979.3 425.1 4883.8 567.0 4829.4 647.8L4730.5 794.7ZM1187.1 1351.1C1208.1 1356.9 1203.7 1358.6 917.8 1358.7L650.3 1358.9V164.0H958.1C1247.6 164.0 1266.0 164.4 1268.0 171.2C1277.4 203.1 1346.7 502.6 1354.1 542.8C1360.4 577.6 1360.6 627.6 1354.5 649.5C1351.9 658.9 1342.3 675.0 1333.2 685.4C1299.7 723.5 1253.2 732.4 1206.1 710.0C1177.9 696.6 1143.6 662.9 1129.1 634.6C1117.4 611.5 1100.8 546.5 1097.6 510.4C1095.6 488.3 1095.1 478.9 1090.8 476.4C1087.6 474.7 1082.4 476.5 1073.3 479.7C1072.2 480.0 1071.2 480.4 1070.1 480.8C1057.9 485.0 1040.7 488.5 1031.9 488.6C1014.9 488.7 967.7 471.8 949.4 459.0C943.3 454.7 937.5 451.2 936.4 451.2C935.3 451.2 933.4 491.0 932.2 539.7C930.5 610.5 927.9 639.0 919.5 682.3C881.4 879.3 812.7 1078.8 733.2 1223.7C723.8 1240.8 718.0 1254.8 720.4 1254.8C726.9 1254.8 779.2 1194.9 800.6 1162.9C851.9 1086.1 900.7 960.6 930.9 828.0C934.5 812.0 941.9 782.3 947.3 762.0L957.0 725.1L967.9 743.6C982.0 767.8 1019.4 805.5 1047.9 824.5C1061.1 833.2 1069.5 841.5 1067.9 844.2C1066.4 846.8 1059.8 856.8 1053.2 866.5C1033.7 895.3 1028.1 915.8 1027.9 959.2C1027.7 1006.6 1037.3 1035.8 1062.4 1064.3L1078.7 1082.8L1062.0 1099.1C1052.9 1108.0 1040.3 1125.6 1034.2 1138.2C1018.9 1169.4 1018.3 1217.2 1032.8 1249.4C1039.6 1264.7 1051.4 1279.9 1066.8 1294.2C1093.3 1318.5 1135.1 1336.7 1187.1 1351.1ZM1729.5 1113.1C1721.0 1115.4 1711.3 1117.2 1707.8 1116.9C1704.3 1116.6 1662.2 1113.0 1614.1 1108.8C1566.0 1104.6 1470.5 1096.3 1401.8 1090.4C1108.5 1065.0 1118.7 1066.7 1092.9 1041.7C1043.3 993.8 1053.2 890.0 1110.1 860.4C1113.6 858.6 1116.3 857.0 1119.1 855.7C1137.2 847.0 1160.0 848.3 1426.5 862.7C1443.0 863.6 1460.4 864.6 1478.8 865.6C1546.4 869.2 1635.5 873.6 1676.9 875.3C1740.6 878.0 1754.4 879.8 1766.4 886.7C1788.3 899.4 1795.2 917.4 1795.2 961.3C1794.9 1055.8 1775.8 1100.2 1729.5 1113.1ZM1776.2 832.0C1765.2 839.2 1716.0 839.8 1616.2 833.9C1585.3 832.1 1476.6 826.6 1374.7 821.8C1272.8 817.0 1172.7 810.2 1152.3 806.7C1091.6 796.5 1047.9 774.9 1015.6 739.1C994.5 715.8 983.8 693.1 976.9 656.9C971.7 629.8 971.8 619.1 977.3 571.0C980.9 540.8 984.3 515.5 985.0 514.9C1003.2 521.8 1022.4 527.2 1031.9 527.1C1040.7 527.0 1057.9 523.5 1070.1 519.3C1070.7 519.1 1071.3 518.9 1071.9 518.6L1069.4 543.9C1061.3 612.9 1115.1 702.4 1184.1 734.7C1212.3 747.9 1217.3 748.9 1256.1 748.9C1293.0 748.9 1300.1 747.6 1318.8 737.8C1357.9 717.2 1384.0 679.5 1393.0 630.8L1398.1 601.1L1590.3 601.1L1782.5 601.1L1789.9 612.4C1796.4 622.3 1797.3 634.3 1797.3 711.3C1797.3 805.4 1794.8 819.8 1776.2 832.0ZM1523.4 1348.2C1494.2 1354.2 1408.6 1356.4 1372.6 1351.9C1212.8 1332.4 1116.0 1302.7 1081.8 1262.8C1038.6 1212.3 1050.1 1141.0 1106.1 1112.3C1127.5 1101.3 1138.8 1101.6 1306.0 1117.6C1388.7 1125.5 1578.1 1142.7 1644.5 1148.3C1716.7 1154.5 1730.5 1158.9 1735.2 1177.4C1739.5 1194.8 1717.7 1233.1 1685.2 1265.2C1640.0 1309.9 1593.8 1333.6 1523.4 1348.2ZM1773.1 479.7C1763.5 488.7 1762.6 488.7 1583.7 488.7H1404.0L1391.3 477.3C1380.3 467.4 1377.2 459.4 1368.1 417.9C1362.4 391.6 1353.1 350.4 1347.6 326.3C1332.3 260.3 1321.3 209.5 1318.5 191.8C1317.1 183.0 1314.8 172.9 1313.5 169.4C1311.2 163.6 1320.3 163.1 1398.0 165.2C1495.6 167.7 1528.8 173.2 1580.1 195.1C1663.9 231.1 1718.6 281.4 1756.8 357.6C1784.1 412.1 1790.9 462.9 1773.1 479.7Z"/><path d="M159.0 620.7H521.2V1358.9H159.0V620.7Z"/><path d="M340.1 521.7Q264.0 521.7 211.5 472.5Q159.0 423.3 159.0 342.8Q159.0 262.3 211.5 213.1Q264.0 164.0 340.1 164.0Q418.3 164.0 469.8 213.1Q521.2 262.3 521.2 342.8Q521.2 423.3 469.8 472.5Q418.3 521.7 340.1 521.7Z"/></g></symbol><symbol id="idf-s-payoff" viewBox="159 163.9167 4996.0117 1814.7994"><g fill="rgb(1,1,1)"><path d="M2919.4 1038.3V1358.9H1924.3V164.0H2919.4V488.7H2286.5V601.1H2919.4V925.9H2286.5V1038.3H2919.4ZM3040.2 164.0H3943.7V488.7H3402.4V601.1H3943.7V925.9H3402.4V1358.9H3040.2ZM4730.5 794.7 4730.6 1358.9H4393.3V789.0L4332.4 694.0C4264.0 587.3 4270.7 597.6 4110.2 353.4C4045.5 254.9 3991.7 172.0 3990.6 169.1C3988.9 164.9 4028.5 164.1 4185.5 164.9L4382.5 166.0L4444.7 266.0C4478.9 320.9 4521.2 389.1 4538.7 417.5C4556.2 445.8 4572.1 469.3 4574.2 469.5C4576.2 469.8 4621.4 401.6 4674.5 318.0L4771.2 166.0L4963.1 164.9L5155.0 163.9L5041.6 332.4C4979.3 425.1 4883.8 567.0 4829.4 647.8L4730.5 794.7ZM1187.1 1351.1C1208.1 1356.9 1203.7 1358.6 917.8 1358.7L650.3 1358.9V164.0H958.1C1247.6 164.0 1266.0 164.4 1268.0 171.2C1277.4 203.1 1346.7 502.6 1354.1 542.8C1360.4 577.6 1360.6 627.6 1354.5 649.5C1351.9 658.9 1342.3 675.0 1333.2 685.4C1299.7 723.5 1253.2 732.4 1206.1 710.0C1177.9 696.6 1143.6 662.9 1129.1 634.6C1117.4 611.5 1100.8 546.5 1097.6 510.4C1095.6 488.3 1095.1 478.9 1090.8 476.4C1087.6 474.7 1082.4 476.5 1073.3 479.7C1072.2 480.0 1071.2 480.4 1070.1 480.8C1057.9 485.0 1040.7 488.5 1031.9 488.6C1014.9 488.7 967.7 471.8 949.4 459.0C943.3 454.7 937.5 451.2 936.4 451.2C935.3 451.2 933.4 491.0 932.2 539.7C930.5 610.5 927.9 639.0 919.5 682.3C881.4 879.3 812.7 1078.8 733.2 1223.7C723.8 1240.8 718.0 1254.8 720.4 1254.8C726.9 1254.8 779.2 1194.9 800.6 1162.9C851.9 1086.1 900.7 960.6 930.9 828.0C934.5 812.0 941.9 782.3 947.3 762.0L957.0 725.1L967.9 743.6C982.0 767.8 1019.4 805.5 1047.9 824.5C1061.1 833.2 1069.5 841.5 1067.9 844.2C1066.4 846.8 1059.8 856.8 1053.2 866.5C1033.7 895.3 1028.1 915.8 1027.9 959.2C1027.7 1006.6 1037.3 1035.8 1062.4 1064.3L1078.7 1082.8L1062.0 1099.1C1052.9 1108.0 1040.3 1125.6 1034.2 1138.2C1018.9 1169.4 1018.3 1217.2 1032.8 1249.4C1039.6 1264.7 1051.4 1279.9 1066.8 1294.2C1093.3 1318.5 1135.1 1336.7 1187.1 1351.1ZM1729.5 1113.1C1721.0 1115.4 1711.3 1117.2 1707.8 1116.9C1704.3 1116.6 1662.2 1113.0 1614.1 1108.8C1566.0 1104.6 1470.5 1096.3 1401.8 1090.4C1108.5 1065.0 1118.7 1066.7 1092.9 1041.7C1043.3 993.8 1053.2 890.0 1110.1 860.4C1113.6 858.6 1116.3 857.0 1119.1 855.7C1137.2 847.0 1160.0 848.3 1426.5 862.7C1443.0 863.6 1460.4 864.6 1478.8 865.6C1546.4 869.2 1635.5 873.6 1676.9 875.3C1740.6 878.0 1754.4 879.8 1766.4 886.7C1788.3 899.4 1795.2 917.4 1795.2 961.3C1794.9 1055.8 1775.8 1100.2 1729.5 1113.1ZM1776.2 832.0C1765.2 839.2 1716.0 839.8 1616.2 833.9C1585.3 832.1 1476.6 826.6 1374.7 821.8C1272.8 817.0 1172.7 810.2 1152.3 806.7C1091.6 796.5 1047.9 774.9 1015.6 739.1C994.5 715.8 983.8 693.1 976.9 656.9C971.7 629.8 971.8 619.1 977.3 571.0C980.9 540.8 984.3 515.5 985.0 514.9C1003.2 521.8 1022.4 527.2 1031.9 527.1C1040.7 527.0 1057.9 523.5 1070.1 519.3C1070.7 519.1 1071.3 518.9 1071.9 518.6L1069.4 543.9C1061.3 612.9 1115.1 702.4 1184.1 734.7C1212.3 747.9 1217.3 748.9 1256.1 748.9C1293.0 748.9 1300.1 747.6 1318.8 737.8C1357.9 717.2 1384.0 679.5 1393.0 630.8L1398.1 601.1L1590.3 601.1L1782.5 601.1L1789.9 612.4C1796.4 622.3 1797.3 634.3 1797.3 711.3C1797.3 805.4 1794.8 819.8 1776.2 832.0ZM1523.4 1348.2C1494.2 1354.2 1408.6 1356.4 1372.6 1351.9C1212.8 1332.4 1116.0 1302.7 1081.8 1262.8C1038.6 1212.3 1050.1 1141.0 1106.1 1112.3C1127.5 1101.3 1138.8 1101.6 1306.0 1117.6C1388.7 1125.5 1578.1 1142.7 1644.5 1148.3C1716.7 1154.5 1730.5 1158.9 1735.2 1177.4C1739.5 1194.8 1717.7 1233.1 1685.2 1265.2C1640.0 1309.9 1593.8 1333.6 1523.4 1348.2ZM1773.1 479.7C1763.5 488.7 1762.6 488.7 1583.7 488.7H1404.0L1391.3 477.3C1380.3 467.4 1377.2 459.4 1368.1 417.9C1362.4 391.6 1353.1 350.4 1347.6 326.3C1332.3 260.3 1321.3 209.5 1318.5 191.8C1317.1 183.0 1314.8 172.9 1313.5 169.4C1311.2 163.6 1320.3 163.1 1398.0 165.2C1495.6 167.7 1528.8 173.2 1580.1 195.1C1663.9 231.1 1718.6 281.4 1756.8 357.6C1784.1 412.1 1790.9 462.9 1773.1 479.7Z"/><path d="M159.0 620.7H521.2V1358.9H159.0V620.7Z"/><path d="M340.1 521.7Q264.0 521.7 211.5 472.5Q159.0 423.3 159.0 342.8Q159.0 262.3 211.5 213.1Q264.0 164.0 340.1 164.0Q418.3 164.0 469.8 213.1Q521.2 262.3 521.2 342.8Q521.2 423.3 469.8 472.5Q418.3 521.7 340.1 521.7Z"/><path d="M159.0 1865.8V1471.0H402.1V1513.8H206.3V1645.8H386.3V1688.7H206.3V1823.0H404.9V1865.8ZM478.2 1865.8V1590.0H521.7V1636.8H529.6Q538.6 1617.1 560.3 1601.0Q582.0 1584.9 624.4 1584.9Q655.4 1584.9 679.9 1597.9Q704.5 1610.9 719.1 1636.2Q733.8 1661.6 733.8 1698.9V1865.8H689.2V1702.2Q689.2 1661.1 668.6 1642.4Q648.0 1623.8 613.1 1623.8Q573.0 1623.8 547.9 1649.8Q522.8 1675.7 522.8 1727.1V1865.8ZM951.6 1873.7Q909.8 1873.7 877.9 1856.3Q846.1 1838.8 828.3 1806.9Q810.5 1775.0 810.5 1731.6V1724.2Q810.5 1681.4 828.3 1649.2Q846.1 1617.1 877.9 1599.6Q909.8 1582.1 951.6 1582.1Q993.3 1582.1 1025.2 1599.6Q1057.0 1617.1 1074.8 1649.2Q1092.6 1681.4 1092.6 1724.2V1731.6Q1092.6 1775.0 1074.8 1806.9Q1057.0 1838.8 1025.2 1856.3Q993.3 1873.7 951.6 1873.7ZM951.6 1833.7Q995.6 1833.7 1021.8 1805.8Q1048.0 1777.8 1048.0 1730.4V1725.4Q1048.0 1678.0 1021.8 1650.1Q995.6 1622.1 951.6 1622.1Q908.1 1622.1 881.6 1650.1Q855.1 1678.0 855.1 1725.4V1730.4Q855.1 1777.8 881.6 1805.8Q908.1 1833.7 951.6 1833.7ZM1278.2 1870.9Q1248.3 1870.9 1223.2 1857.9Q1198.1 1845.0 1183.7 1819.3Q1169.3 1793.6 1169.3 1757.0V1590.0H1213.9V1753.6Q1213.9 1794.8 1234.5 1813.4Q1255.1 1832.0 1290.0 1832.0Q1329.5 1832.0 1354.9 1806.0Q1380.3 1780.1 1380.3 1728.8V1590.0H1424.9V1865.8H1381.4V1819.0H1373.5Q1364.5 1838.8 1342.5 1854.8Q1320.5 1870.9 1278.2 1870.9ZM1504.4 1729.3V1721.4Q1504.4 1678.0 1521.9 1647.0Q1539.4 1615.9 1569.3 1599.0Q1599.2 1582.1 1634.7 1582.1Q1678.1 1582.1 1701.6 1598.7Q1725.0 1615.4 1736.3 1635.7H1744.2V1590.0H1786.5V1930.2Q1786.5 1952.7 1774.1 1965.7Q1761.6 1978.7 1737.9 1978.7H1550.7V1939.2H1726.1Q1743.0 1939.2 1743.0 1922.3V1817.3H1735.1Q1728.4 1829.7 1715.9 1841.6Q1703.5 1853.4 1683.8 1861.0Q1664.0 1868.7 1634.7 1868.7Q1599.2 1868.7 1569.3 1851.7Q1539.4 1834.8 1521.9 1803.5Q1504.4 1772.2 1504.4 1729.3ZM1646.6 1829.2Q1689.4 1829.2 1716.2 1802.1Q1743.0 1775.0 1743.0 1727.6V1723.1Q1743.0 1675.2 1716.2 1648.4Q1689.4 1621.6 1646.6 1621.6Q1604.2 1621.6 1576.9 1648.4Q1549.5 1675.2 1549.5 1723.1V1727.6Q1549.5 1775.0 1576.9 1802.1Q1604.2 1829.2 1646.6 1829.2ZM1880.1 1865.8V1471.0H1924.7V1634.0H1932.6Q1938.2 1621.6 1949.8 1610.6Q1961.3 1599.6 1979.7 1592.2Q1998.0 1584.9 2026.2 1584.9Q2057.2 1584.9 2081.8 1598.2Q2106.3 1611.4 2121.0 1636.5Q2135.7 1661.6 2135.7 1698.9V1865.8H2091.1V1702.2Q2091.1 1661.1 2070.5 1642.4Q2049.9 1623.8 2014.9 1623.8Q1974.9 1623.8 1949.8 1649.8Q1924.7 1675.7 1924.7 1727.1V1865.8ZM2370.9 1865.8V1590.0H2415.5V1865.8ZM2393.4 1547.1Q2383.8 1547.1 2377.3 1540.8Q2370.9 1534.6 2370.9 1525.0Q2370.9 1515.1 2377.3 1508.8Q2383.8 1502.5 2393.4 1502.5Q2402.9 1502.5 2409.2 1508.8Q2415.5 1515.1 2415.5 1525.0Q2415.5 1534.6 2409.2 1540.8Q2402.9 1547.1 2393.4 1547.1ZM2620.2 1873.7Q2568.9 1873.7 2533.7 1850.0Q2498.4 1826.4 2491.1 1775.0L2533.4 1765.4Q2537.9 1792.5 2550.3 1808.0Q2562.7 1823.5 2581.0 1830.0Q2599.4 1836.5 2620.2 1836.5Q2651.3 1836.5 2669.3 1824.1Q2687.4 1811.7 2687.4 1790.8Q2687.4 1769.4 2670.2 1760.6Q2653.0 1751.9 2623.1 1746.2L2599.9 1742.3Q2573.4 1737.8 2551.4 1728.2Q2529.4 1718.6 2516.4 1702.2Q2503.5 1685.9 2503.5 1661.1Q2503.5 1623.8 2532.2 1603.0Q2561.0 1582.1 2608.4 1582.1Q2655.2 1582.1 2684.3 1603.2Q2713.3 1624.4 2721.8 1662.8L2680.0 1673.5Q2675.0 1643.6 2655.8 1631.4Q2636.6 1619.3 2608.4 1619.3Q2580.2 1619.3 2563.8 1629.8Q2547.5 1640.2 2547.5 1660.5Q2547.5 1680.2 2563.0 1689.6Q2578.5 1698.9 2604.4 1703.4L2627.6 1707.3Q2656.9 1712.4 2680.3 1721.1Q2703.7 1729.9 2717.6 1746.2Q2731.4 1762.6 2731.4 1789.1Q2731.4 1829.7 2701.2 1851.7Q2671.0 1873.7 2620.2 1873.7ZM3077.8 1873.7Q3036.0 1873.7 3004.4 1856.0Q2972.8 1838.2 2955.3 1806.0Q2937.8 1773.9 2937.8 1731.6V1724.8Q2937.8 1681.9 2955.3 1649.8Q2972.8 1617.6 3003.9 1599.9Q3034.9 1582.1 3074.9 1582.1Q3113.9 1582.1 3143.8 1598.7Q3173.7 1615.4 3190.6 1646.4Q3207.5 1677.4 3207.5 1719.2V1739.5H2982.4Q2984.1 1784.0 3011.2 1809.1Q3038.3 1834.2 3078.9 1834.2Q3114.4 1834.2 3133.6 1817.9Q3152.8 1801.5 3162.9 1779.0L3201.3 1797.6Q3192.8 1815.1 3177.9 1832.6Q3162.9 1850.0 3139.0 1861.9Q3115.0 1873.7 3077.8 1873.7ZM2983.0 1702.8H3162.4Q3160.1 1664.4 3136.1 1643.0Q3112.2 1621.6 3074.9 1621.6Q3037.1 1621.6 3012.9 1643.0Q2988.6 1664.4 2983.0 1702.8ZM3285.4 1865.8V1590.0H3328.8V1636.8H3336.7Q3345.7 1617.1 3367.4 1601.0Q3389.2 1584.9 3431.5 1584.9Q3462.5 1584.9 3487.0 1597.9Q3511.6 1610.9 3526.2 1636.2Q3540.9 1661.6 3540.9 1698.9V1865.8H3496.3V1702.2Q3496.3 1661.1 3475.7 1642.4Q3455.2 1623.8 3420.2 1623.8Q3380.1 1623.8 3355.0 1649.8Q3329.9 1675.7 3329.9 1727.1V1865.8ZM3758.7 1873.7Q3716.9 1873.7 3685.0 1856.3Q3653.2 1838.8 3635.4 1806.9Q3617.6 1775.0 3617.6 1731.6V1724.2Q3617.6 1681.4 3635.4 1649.2Q3653.2 1617.1 3685.0 1599.6Q3716.9 1582.1 3758.7 1582.1Q3800.4 1582.1 3832.3 1599.6Q3864.1 1617.1 3881.9 1649.2Q3899.7 1681.4 3899.7 1724.2V1731.6Q3899.7 1775.0 3881.9 1806.9Q3864.1 1838.8 3832.3 1856.3Q3800.4 1873.7 3758.7 1873.7ZM3758.7 1833.7Q3802.7 1833.7 3828.9 1805.8Q3855.1 1777.8 3855.1 1730.4V1725.4Q3855.1 1678.0 3828.9 1650.1Q3802.7 1622.1 3758.7 1622.1Q3715.2 1622.1 3688.7 1650.1Q3662.2 1678.0 3662.2 1725.4V1730.4Q3662.2 1777.8 3688.7 1805.8Q3715.2 1833.7 3758.7 1833.7ZM4085.3 1870.9Q4055.4 1870.9 4030.3 1857.9Q4005.2 1845.0 3990.8 1819.3Q3976.4 1793.6 3976.4 1757.0V1590.0H4021.0V1753.6Q4021.0 1794.8 4041.6 1813.4Q4062.2 1832.0 4097.1 1832.0Q4136.6 1832.0 4162.0 1806.0Q4187.4 1780.1 4187.4 1728.8V1590.0H4232.0V1865.8H4188.5V1819.0H4180.6Q4171.6 1838.8 4149.6 1854.8Q4127.6 1870.9 4085.3 1870.9ZM4311.5 1729.3V1721.4Q4311.5 1678.0 4329.0 1647.0Q4346.5 1615.9 4376.4 1599.0Q4406.3 1582.1 4441.8 1582.1Q4485.3 1582.1 4508.7 1598.7Q4532.1 1615.4 4543.4 1635.7H4551.3V1590.0H4593.6V1930.2Q4593.6 1952.7 4581.2 1965.7Q4568.7 1978.7 4545.1 1978.7H4357.8V1939.2H4533.2Q4550.1 1939.2 4550.1 1922.3V1817.3H4542.2Q4535.5 1829.7 4523.1 1841.6Q4510.6 1853.4 4490.9 1861.0Q4471.2 1868.7 4441.8 1868.7Q4406.3 1868.7 4376.4 1851.7Q4346.5 1834.8 4329.0 1803.5Q4311.5 1772.2 4311.5 1729.3ZM4453.7 1829.2Q4496.5 1829.2 4523.3 1802.1Q4550.1 1775.0 4550.1 1727.6V1723.1Q4550.1 1675.2 4523.3 1648.4Q4496.5 1621.6 4453.7 1621.6Q4411.4 1621.6 4384.0 1648.4Q4356.6 1675.2 4356.6 1723.1V1727.6Q4356.6 1775.0 4384.0 1802.1Q4411.4 1829.2 4453.7 1829.2ZM4687.2 1865.8V1471.0H4731.8V1634.0H4739.7Q4745.3 1621.6 4756.9 1610.6Q4768.4 1599.6 4786.8 1592.2Q4805.1 1584.9 4833.3 1584.9Q4864.4 1584.9 4888.9 1598.2Q4913.4 1611.4 4928.1 1636.5Q4942.8 1661.6 4942.8 1698.9V1865.8H4898.2V1702.2Q4898.2 1661.1 4877.6 1642.4Q4857.0 1623.8 4822.0 1623.8Q4782.0 1623.8 4756.9 1649.8Q4731.8 1675.7 4731.8 1727.1V1865.8Z"/></g></symbol></svg>
<a class="idf-skip idf" href="#idf-main">Skip to content</a>
<header class="idf idf-header" id="idf-header">
  <a class="idf-logo" href="/" aria-label="iDEFY, home"><svg aria-hidden="true" focusable="false" viewBox="0 0 4996.0117 1195.0324" preserveAspectRatio="xMinYMid meet"><use href="#idf-s-logo"/></svg></a>
  <p class="idf-header__sub">A movement of people who defy injustice in an intelligent,<br> non-violent way, manifested in casual apparel.</p>
  <div class="idf-icons">
    <button class="idf-icon" type="button" aria-label="Search" aria-expanded="false" aria-controls="idf-search"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M784-120 532-372q-30 24-69 38t-83 14q-109 0-184.5-75.5T120-580q0-109 75.5-184.5T380-840q109 0 184.5 75.5T640-580q0 44-14 83t-38 69l252 252-56 56ZM380-400q75 0 127.5-52.5T560-580q0-75-52.5-127.5T380-760q-75 0-127.5 52.5T200-580q0 75 52.5 127.5T380-400Z"/></svg></button>
    <button class="idf-icon" type="button" aria-label="Region" aria-expanded="false" aria-controls="idf-region"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M324-111.5Q251-143 197-197t-85.5-127Q80-397 80-480t31.5-156Q143-709 197-763t127-85.5Q397-880 480-880t156 31.5Q709-817 763-763t85.5 127Q880-563 880-480t-31.5 156Q817-251 763-197t-127 85.5Q563-80 480-80t-156-31.5ZM440-162v-78q-33 0-56.5-23.5T360-320v-40L168-552q-3 18-5.5 36t-2.5 36q0 121 79.5 212T440-162Zm276-102q41-45 62.5-100.5T800-480q0-98-54.5-179T600-776v16q0 33-23.5 56.5T520-680h-80v80q0 17-11.5 28.5T400-560h-80v80h240q17 0 28.5 11.5T600-440v120h40q26 0 47 15.5t29 40.5Z"/></svg></button>
    <a class="idf-icon" href="/cart" aria-label="Basket"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M240-80q-33 0-56.5-23.5T160-160v-480q0-33 23.5-56.5T240-720h80q0-66 47-113t113-47q66 0 113 47t47 113h80q33 0 56.5 23.5T800-640v480q0 33-23.5 56.5T720-80H240Zm0-80h480v-480h-80v80q0 17-11.5 28.5T600-520q-17 0-28.5-11.5T560-560v-80H400v80q0 17-11.5 28.5T360-520q-17 0-28.5-11.5T320-560v-80h-80v480Zm160-560h160q0-33-23.5-56.5T480-800q-33 0-56.5 23.5T400-720ZM240-160v-480 480Z"/></svg></a>
    <a class="idf-icon" href="/account" aria-label="Account"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-480q-66 0-113-47t-47-113q0-66 47-113t113-47q66 0 113 47t47 113q0 66-47 113t-113 47ZM160-160v-112q0-34 17.5-62.5T224-378q62-31 126-46.5T480-440q66 0 130 15.5T736-378q29 15 46.5 43.5T800-272v112H160Zm80-80h480v-32q0-11-5.5-20T700-306q-54-27-109-40.5T480-360q-56 0-111 13.5T260-306q-9 5-14.5 14t-5.5 20v32Zm240-320q33 0 56.5-23.5T560-640q0-33-23.5-56.5T480-720q-33 0-56.5 23.5T400-640q0 33 23.5 56.5T480-560Zm0-80Zm0 400Z"/></svg></a>
    <button class="idf-icon" type="button" aria-label="Menu" aria-expanded="false" aria-controls="idf-menu"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M120-240v-80h720v80H120Zm0-200v-80h720v80H120Zm0-200v-80h720v80H120Z"/></svg></button>
  </div>
  <div class="idf-panel idf-search" id="idf-search" hidden>
    <form role="search" action="/search" method="get">
      <svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M784-120 532-372q-30 24-69 38t-83 14q-109 0-184.5-75.5T120-580q0-109 75.5-184.5T380-840q109 0 184.5 75.5T640-580q0 44-14 83t-38 69l252 252-56 56ZM380-400q75 0 127.5-52.5T560-580q0-75-52.5-127.5T380-760q-75 0-127.5 52.5T200-580q0 75 52.5 127.5T380-400Z"/></svg>
      <label class="idf-sr" for="idf-q">Search</label>
      <input id="idf-q" type="search" name="q" placeholder="Search" autocomplete="off">
    </form>
  </div>
  <nav class="idf-panel idf-menu" id="idf-menu" aria-label="Main" hidden>
    <ul>
      <li><a href="/shop">Shop</a></li>
      <li><a href="/manifesto">Manifesto</a></li>
      <li><a href="/responsibility">Responsibility</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
  <nav class="idf-panel idf-menu idf-region" id="idf-region" aria-label="Region" hidden>
    <ul></ul>
  </nav>
</header>
</template>
```

### 2.2 Sidefoden (HTML)

Sitets egen sidefod med payoff-logoet, "Est. 2015 in Denmark." og tre kolonner med links: Support, About og Legal. Nederst står copyright-linjen og links til AIKON Media og Stripe.

```
<template id="idf-footer-tpl">
<footer class="idf idf-footer">
  <a class="idf-footer__logo" href="/" aria-label="iDEFY, home"><svg aria-hidden="true" focusable="false" viewBox="0 0 4996.0117 1814.7994" preserveAspectRatio="xMinYMid meet"><use href="#idf-s-payoff"/></svg></a>
  <p class="idf-sr">Enough is enough</p>
  <p class="idf-footer__est">Est. 2015 in Denmark.</p>
  <div class="idf-footer__cols">
    <nav class="idf-footer__col" aria-labelledby="idf-f-support">
      <h2 id="idf-f-support">Support</h2>
      <ul>
        <li><a href="/order-status">Order status</a></li>
        <li><a href="/contact">Contact us</a></li>
        <li><a href="/refunds-and-returns">Refunds &amp; returns</a></li>
        <li><a href="/shipping-info">Shipping info</a></li>
        <li><a href="/size-charts">Size charts</a></li>
      </ul>
    </nav>
    <nav class="idf-footer__col" aria-labelledby="idf-f-about">
      <h2 id="idf-f-about">About</h2>
      <ul>
        <li><a href="/founder-story">Founder story</a></li>
        <li><a href="/manifesto">Manifesto</a></li>
        <li><a href="/accessibility">Accessibility</a></li>
        <li><a href="/responsibility">Social responsibility</a></li>
      </ul>
    </nav>
    <nav class="idf-footer__col idf-footer__col--legal" aria-labelledby="idf-f-legal">
      <h2 id="idf-f-legal">Legal</h2>
      <ul>
        <li><a href="/privacy">Privacy policy</a></li>
        <li><a href="/terms-of-use">Terms of use</a></li>
        <li><a href="/legal-notice">Legal notice</a></li>
      </ul>
    </nav>
  </div>
  <div class="idf-footer__copy">
    <p>Copyright © <span class="idf-year">2026</span> iDEFY. All rights reserved.</p>
    <p>Built in Denmark by <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a>. Payments handled by <a href="https://stripe.com/" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>.</p>
  </div>
</footer>
```

### 2.3 Til toppen-pilen og Del-knappen med deledialogen (HTML)

Knappen, der sender én tilbage til toppen af siden, og Del-knappen lige over den. Del åbner sitets egen dialog med Facebook, X, Snapchat og More.

```
<button class="idf idf-totop" id="idf-totop" type="button" aria-label="Back to top" hidden><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M440-160v-487L216-423l-56-57 320-320 320 320-56 57-224-224v487h-80Z"/></svg></button>
<button class="idf idf-share" id="idf-share" type="button" aria-label="Share this page" aria-haspopup="dialog" aria-controls="idf-sharebox" aria-expanded="false"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M680-80q-50 0-85-35t-35-85q0-6 3-28L282-392q-16 15-37 23.5t-45 8.5q-50 0-85-35t-35-85q0-50 35-85t85-35q24 0 45 8.5t37 23.5l281-164q-2-7-2.5-13.5T560-760q0-50 35-85t85-35q50 0 85 35t35 85q0 50-35 85t-85 35q-24 0-45-8.5T598-672L317-508q2 7 2.5 13.5t.5 14.5q0 8-.5 14.5T317-452l281 164q16-15 37-23.5t45-8.5q50 0 85 35t35 85q0 50-35 85t-85 35Zm0-80q17 0 28.5-11.5T720-200q0-17-11.5-28.5T680-240q-17 0-28.5 11.5T640-200q0 17 11.5 28.5T680-160ZM200-440q17 0 28.5-11.5T240-480q0-17-11.5-28.5T200-520q-17 0-28.5 11.5T160-480q0 17 11.5 28.5T200-440Zm508.5-291.5Q720-743 720-760t-11.5-28.5Q697-800 680-800t-28.5 11.5Q640-777 640-760t11.5 28.5Q663-720 680-720t28.5-11.5ZM680-200ZM200-480Zm480-280Z"/></svg></button>
<div class="idf idf-sharebox" id="idf-sharebox" hidden>
  <div class="idf-sharebox__veil" data-close></div>
  <div class="idf-sharebox__panel" role="dialog" aria-modal="true" aria-labelledby="idf-sharebox-t">
    <div class="idf-sharebox__head"><h2 id="idf-sharebox-t">Share</h2><button type="button" class="idf-sharebox__close" aria-label="Close" data-close><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m256-200-56-56 224-224-224-224 56-56 224 224 224-224 56 56-224 224 224 224-56 56-224-224-224 224Z"/></svg></button></div>
    <div class="idf-sharebox__list">
      <a class="idf-sharebox__btn" data-net="facebook" href="https://www.facebook.com/" target="_blank" rel="noopener"><svg aria-hidden="true" focusable="false" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M9.101 23.691v-7.98H6.627v-3.667h2.474v-1.58c0-4.085 1.848-5.978 5.858-5.978.401 0 .955.042 1.468.103a8.68 8.68 0 0 1 1.141.195v3.325a8.623 8.623 0 0 0-.653-.036 26.805 26.805 0 0 0-.733-.009c-.707 0-1.259.096-1.675.309a1.686 1.686 0 0 0-.679.622c-.258.42-.374.995-.374 1.752v1.297h3.919l-.386 2.103-.287 1.564h-3.246v8.245C19.396 23.238 24 18.179 24 12.044c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.628 3.874 10.35 9.101 11.647Z"/></svg><span>Facebook</span><span class="idf-sr"> (opens in a new window)</span></a>
      <a class="idf-sharebox__btn" data-net="x" href="https://x.com/" target="_blank" rel="noopener"><svg aria-hidden="true" focusable="false" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M18.901 1.153h3.68l-8.04 9.19L24 22.846h-7.406l-5.8-7.584-6.638 7.584H.474l8.6-9.83L0 1.154h7.594l5.243 6.932ZM17.61 20.644h2.039L6.486 3.24H4.298Z"/></svg><span>X</span><span class="idf-sr"> (opens in a new window)</span></a>
      <a class="idf-sharebox__btn" data-net="snapchat" href="https://www.snapchat.com/" target="_blank" rel="noopener"><svg aria-hidden="true" focusable="false" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M12.206.793c.99 0 4.347.276 5.93 3.821.529 1.193.403 3.219.299 4.847l-.003.06c-.012.18-.022.345-.03.51.075.045.203.09.401.09.3-.016.659-.12 1.033-.301.165-.088.344-.104.464-.104.182 0 .359.029.509.09.45.149.734.479.734.838.015.449-.39.839-1.213 1.168-.089.029-.209.075-.344.119-.45.135-1.139.36-1.333.81-.09.224-.061.524.12.868l.015.015c.06.136 1.526 3.475 4.791 4.014.255.044.435.27.42.509 0 .075-.015.149-.045.225-.24.569-1.273.988-3.146 1.271-.059.091-.12.375-.164.57-.029.179-.074.36-.134.553-.076.271-.27.405-.555.405h-.03c-.135 0-.313-.031-.538-.074-.36-.075-.765-.135-1.273-.135-.3 0-.599.015-.913.074-.6.104-1.123.464-1.723.884-.853.599-1.826 1.288-3.294 1.288-.06 0-.119-.015-.18-.015h-.149c-1.468 0-2.427-.675-3.279-1.288-.599-.42-1.107-.779-1.707-.884-.314-.045-.629-.074-.928-.074-.54 0-.958.089-1.272.149-.211.043-.391.074-.54.074-.374 0-.523-.224-.583-.42-.061-.192-.09-.389-.135-.567-.046-.181-.105-.494-.166-.57-1.918-.222-2.95-.642-3.189-1.226-.031-.063-.052-.15-.055-.225-.015-.243.165-.465.42-.509 3.264-.54 4.73-3.879 4.791-4.02l.016-.029c.18-.345.224-.645.119-.869-.195-.434-.884-.658-1.332-.809-.121-.029-.24-.074-.346-.119-1.107-.435-1.257-.93-1.197-1.273.09-.479.674-.793 1.168-.793.146 0 .27.029.383.074.42.194.789.3 1.104.3.234 0 .384-.06.465-.105l-.046-.569c-.098-1.626-.225-3.651.307-4.837C7.392 1.077 10.739.807 11.727.807l.419-.015h.06z"/></svg><span>Snapchat</span><span class="idf-sr"> (opens in a new window)</span></a>
      <button type="button" class="idf-sharebox__btn" data-net="more"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M240-400q-33 0-56.5-23.5T160-480q0-33 23.5-56.5T240-560q33 0 56.5 23.5T320-480q0 33-23.5 56.5T240-400Zm240 0q-33 0-56.5-23.5T400-480q0-33 23.5-56.5T480-560q33 0 56.5 23.5T560-480q0 33-23.5 56.5T480-400Zm240 0q-33 0-56.5-23.5T640-480q0-33 23.5-56.5T720-560q33 0 56.5 23.5T800-480q0 33-23.5 56.5T720-400Z"/></svg><span data-more>More</span></button>
    </div>
    <p class="idf-sr" role="status" data-copied></p>
  </div>
</div>
```

### 2.4 Områdeboksen ved første besøg (HTML)

Boksen, der vises ved første besøg, hvor kunden vælger sit område. Accept gemmer valget i en cookie i op til 400 dage, og Decline gemmer det kun under besøget.

```
<div class="idf idf-regbox" id="idf-regbox" hidden>
  <div class="idf-regbox__veil"></div>
  <div class="idf-regbox__panel" role="dialog" aria-modal="true" aria-labelledby="idf-regbox-t" aria-describedby="idf-regbox-d">
    <h2 id="idf-regbox-t">Please choose your region</h2>
    <p class="idf-regbox__text" id="idf-regbox-d">Please pick the region you’re shopping from, so we show you the right prices and only the products we can ship to your region. You can change the region whenever you like by clicking the globe icon at the top of the page.</p>
    <fieldset class="idf-regbox__list">
      <legend class="idf-sr">Please choose your region</legend>
    </fieldset>
    <p class="idf-regbox__micro" id="idf-regbox-m">Accept saves your region in a cookie for up to 400 days, depending on your browser. If you decline, the cookie is kept for this visit only.</p>
    <p class="idf-regbox__need" id="idf-regbox-n" role="alert" hidden>Please choose your region first.</p>
    <div class="idf-regbox__btns">
      <button type="button" class="idf-regbox__btn idf-regbox__btn--yes" data-keep="1" aria-describedby="idf-regbox-m"><span>Accept</span><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m424-296 282-282-56-56-226 226-114-114-56 56 170 170Zm56 216q-83 0-156-31.5T197-197q-54-54-85.5-127T80-480q0-83 31.5-156T197-763q54-54 127-85.5T480-880q83 0 156 31.5T763-763q54 54 85.5 127T880-480q0 83-31.5 156T763-197q-54 54-127 85.5T480-80Zm0-80q134 0 227-93t93-227q0-134-93-227t-227-93q-134 0-227 93t-93 227q0 134 93 227t227 93Zm0-320Z"/></svg></button>
      <button type="button" class="idf-regbox__btn" data-keep="0" aria-describedby="idf-regbox-m"><span>Decline</span><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m256-200-56-56 224-224-224-224 56-56 224 224 224-224 56 56-224 224 224 224-56 56-224-224-224 224Z"/></svg></button>
    </div>
  </div>
</div>
</template>
```

### 2.5 Butikssidens adresse og sidens bredde

Finder den butiksside, der passer til den side, man står på, eller til det valgte område. Skærmens bredde gemmes i CSS-variablen --w, som al den flydende skalering i CSS'en regnes ud fra. Den opdateres, når vinduet ændrer størrelse, eller når rullebjælken kommer eller går.

```
<script>
(function () {
  var root = document.documentElement;
  function shopBase(p) {
    var r = window.idfRegion;
    if (!r) return '/shop';
    var o = p ? r.of(p) : null;
    return o ? r.list.filter(function (x) { return x[0] === o; })[0][3] : r.base();
  }
  function setW() { root.style.setProperty('--w', root.clientWidth + 'px'); }
  setW();
  window.addEventListener('resize', setW, { passive: true });
  if (window.ResizeObserver) new ResizeObserver(setW).observe(root);
```

### 2.6 Aktiv-tilstand på touchskærme

En touchskærm har ingen hover. Når fingeren rører et link eller en knap, får det samme udseende som hover på en computer, og fører trykket til en ny side, bliver det stående, til siden er åben. Scroll og swipe tæller ikke som tryk.

```
  var PRESS_NAV = '.commerce-mini-cart-view-cart-button, .commerce-mini-cart-checkout-button, .cart-checkout-button, .cart-continue-button';
  function press(doc) {
    if (doc.idfPress) return;
    doc.idfPress = true;
    var on = [], x0 = 0, y0 = 0, hit = null;
    function clear() { for (var i = 0; i < on.length; i++) on[i].classList.remove('idf-p'); on = []; hit = null; }
    function leaves(el) {
      if (!el) return false;
      if (el.matches(PRESS_NAV)) return true;
      if (el.tagName !== 'A' || !el.hasAttribute('href') || el.hasAttribute('download')) return false;
      var u; try { u = new URL(el.href, doc.baseURI); } catch (e) { return false; }
      if (!/^https?:$/.test(u.protocol)) return false;
      var here = doc.location;
      return !(u.origin === here.origin && u.pathname === here.pathname && u.search === here.search);
    }
    doc.addEventListener('touchstart', function (e) {
      clear();
      if (e.touches.length !== 1) return;
      x0 = e.touches[0].clientX; y0 = e.touches[0].clientY;
      for (var n = e.target; n && n.nodeType === 1 && n !== doc.body && n !== doc.documentElement; n = n.parentElement) { n.classList.add('idf-p'); on.push(n); }
      hit = e.target.closest ? e.target.closest('a[href], button, summary, label, [role="button"], input[type="submit"], input[type="button"]') : null;
    }, { passive: true, capture: true });
    doc.addEventListener('touchmove', function (e) {
      if (!on.length) return;
      var t = e.touches[0];
      if (e.touches.length !== 1 || Math.abs(t.clientX - x0) > 10 || Math.abs(t.clientY - y0) > 10) clear();
    }, { passive: true, capture: true });
    doc.addEventListener('touchend', function () { if (!leaves(hit)) clear(); }, { passive: true, capture: true });
    doc.addEventListener('touchcancel', clear, { passive: true, capture: true });
    var win = doc.defaultView;
    if (win) win.addEventListener('pageshow', clear);
    doc.addEventListener('visibilitychange', function () { if (doc.visibilityState === 'visible') clear(); });
  }
  press(document);
```

### 2.7 Sidehoved og sidefod sættes ind, og "Skip to content" får sit mål

Sætter sitets sidehoved og sidefod ind på siden fra deres templates. Linket "Skip to content" får sidens hovedindhold som mål, så man med tastatur eller skærmlæser kan springe menuen over.

```
  function mount() {
    var h = document.getElementById('idf-header-tpl');
    var f = document.getElementById('idf-footer-tpl');
    if (!h || document.getElementById('idf-header')) { root.classList.add('idf-on'); return; }
    document.body.insertBefore(h.content.cloneNode(true), document.body.firstChild);
    root.classList.add('idf-on');

    var wrap = document.getElementById('siteWrapper') || document.body;
    wrap.appendChild(f.content.cloneNode(true));

    var main = document.querySelector('main, #page, article');
    if (main) { main.id = main.id || 'idf-main'; if (main.id !== 'idf-main') document.querySelector('.idf-skip').setAttribute('href', '#' + main.id); main.setAttribute('tabindex', '-1'); }
```

### 2.8 Årstallet i sidefoden

Årstallet i copyright-linjen sættes ud fra den besøgendes egen tidszone. Står siden åben hen over nytår, skifter årstallet af sig selv.

```
    var y = document.querySelector('.idf-year');
    function setYear() {
      var now = new Date(); y.textContent = now.getFullYear();
      var ms = new Date(now.getFullYear() + 1, 0, 1) - now;
      if (ms < 2147483647) setTimeout(setYear, ms + 1000);
    }
    if (y) setYear();
```

### 2.9 Til toppen-pilen

Pilen vises nederst til højre, når man har scrollet forbi det første skærmbillede, og den er skjult, mens der scrolles. Den står med 42 % opacity og forsvinder, hvis den ville dække det element, der har tastaturfokus (WCAG 2.4.11). På computer glider den op over sidefodens nederste linje, når man når bunden.

```
    var top = document.getElementById('idf-totop');
    if (top) {
      var covers = function () {
        var a = document.activeElement;
        if (!a || a === top || a === document.body || a === document.documentElement || top.hidden) return false;
        var e = a.getBoundingClientRect(), b = top.getBoundingClientRect();
        return e.right > b.left && e.left < b.right && e.bottom > b.top && e.top < b.bottom;
      };
      var showTop = function () {
        top.hidden = window.scrollY < window.innerHeight;
        top.classList.toggle('idf-totop--off', covers());
      };
      window.addEventListener('scroll', showTop, { passive: true });
      window.addEventListener('resize', showTop);
      document.addEventListener('focusin', showTop);
      document.addEventListener('focusout', function () { setTimeout(showTop, 0); });
      showTop();
      top.addEventListener('click', function () {
        var calm = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        window.scrollTo({ top: 0, behavior: calm ? 'auto' : 'smooth' });
        var logo = document.querySelector('.idf-logo');
        if (logo) logo.focus({ preventScroll: true }); else top.blur();
      });
    }

    var footCopy = function () { return document.querySelector('.idf-footer__copy'); };
    var pc = window.matchMedia('(min-width: 1025px)');
    var legalProbe = function () {
      var links = document.querySelectorAll('.idf-footer__col--legal a'), a = links[links.length - 1];
      if (!a) return null;
      var p = a.querySelector('.idf-baseline');
      if (!p) { p = document.createElement('span'); p.className = 'idf-baseline'; p.setAttribute('aria-hidden', 'true'); p.style.cssText = 'display:inline-block;width:0;height:0;vertical-align:baseline'; a.appendChild(p); }
      return p;
    };
    var lift = function () {
      var c = footCopy(), v = 0;
      if (pc.matches && c) v = Math.max(0, window.innerHeight - c.getBoundingClientRect().top);
      else if (!pc.matches) {
        var p = legalProbe(), t = document.getElementById('idf-totop'), s = document.getElementById('idf-share');
        var low = t && !t.hidden ? t : s;
        if (p && low) v = Math.max(0, document.documentElement.scrollHeight - (p.getBoundingClientRect().top + window.scrollY) - parseFloat(getComputedStyle(low).bottom));
      }
      document.documentElement.style.setProperty('--idf-lift', v + 'px');
    };
    var scrollT, touching = 0;
    var calmDown = function () {
      clearTimeout(scrollT);
      scrollT = setTimeout(function () { if (!touching) document.documentElement.classList.remove('idf-scrolling'); }, 250);
    };
    window.addEventListener('scroll', function () {
      document.documentElement.classList.add('idf-scrolling');
      calmDown();
    }, { passive: true });
    window.addEventListener('touchstart', function (e) { touching = e.touches.length; }, { passive: true });
    var touchOff = function (e) {
      touching = e.touches.length;
      if (!touching && document.documentElement.classList.contains('idf-scrolling')) calmDown();
    };
    window.addEventListener('touchend', touchOff, { passive: true });
    window.addEventListener('touchcancel', touchOff, { passive: true });
    window.addEventListener('scroll', lift, { passive: true });
    window.addEventListener('resize', lift);
    if (pc.addEventListener) pc.addEventListener('change', lift);
    lift();
```

### 2.10 Del-knappen og deledialogen

Del-knappen åbner en dialog med Facebook, X og Snapchat, der bruger platformenes officielle delelinks. More åbner telefonens eller browserens egen deling, og hvor den ikke findes, kopieres linket. Dialogen lukker med Esc, og Tab bliver inde i den.

```
    var share = document.getElementById('idf-share'), box = document.getElementById('idf-sharebox');
    if (share && box) {
      var panel = box.querySelector('.idf-sharebox__panel'), moreTxt = box.querySelector('[data-more]'), said = box.querySelector('[data-copied]'), moreT;
      var pageUrl = function () { return location.href.split('#')[0]; };
      var shareCovers = function () {
        var a = document.activeElement;
        if (!a || a === share || a === document.body || a === document.documentElement || !box.hidden) return false;
        var e = a.getBoundingClientRect(), b = share.getBoundingClientRect();
        return e.right > b.left && e.left < b.right && e.bottom > b.top && e.top < b.bottom;
      };
      var showShare = function () { share.classList.toggle('idf-share--off', shareCovers()); };
      window.addEventListener('scroll', showShare, { passive: true });
      window.addEventListener('resize', showShare);
      document.addEventListener('focusin', showShare);
      document.addEventListener('focusout', function () { setTimeout(showShare, 0); });
      var openShare = function () {
        var u = encodeURIComponent(pageUrl());
        box.querySelector('[data-net="facebook"]').href = 'https://www.facebook.com/sharer/sharer.php?u=' + u;
        box.querySelector('[data-net="x"]').href = 'https://x.com/intent/tweet?url=' + u;
        box.querySelector('[data-net="snapchat"]').href = 'https://www.snapchat.com/share?link=' + u;
        clearTimeout(moreT); moreTxt.textContent = 'More'; said.textContent = '';
        box.hidden = false; share.setAttribute('aria-expanded', 'true'); share.classList.remove('idf-share--off');
        box.querySelector('.idf-sharebox__close').focus();
      };
      var closeShare = function (back) {
        if (box.hidden) return;
        box.hidden = true; share.setAttribute('aria-expanded', 'false');
        if (back !== false) share.focus();
      };
      share.addEventListener('click', function () { if (box.hidden) openShare(); else closeShare(); });
      box.addEventListener('click', function (e) {
        if (e.target.closest('[data-close]')) return closeShare();
        var b = e.target.closest('[data-net]');
        if (!b) return;
        if (b.getAttribute('data-net') !== 'more') return setTimeout(function () { closeShare(false); }, 0);
        var url = pageUrl();
        var copy = function () {
          if (!navigator.clipboard || !navigator.clipboard.writeText) return;
          navigator.clipboard.writeText(url).then(function () {
            moreTxt.textContent = 'Link copied.'; said.textContent = 'Link copied.';
            clearTimeout(moreT); moreT = setTimeout(function () { moreTxt.textContent = 'More'; said.textContent = ''; }, 3000);
          }).catch(function () {});
        };
        if (navigator.share) {
          navigator.share({ title: document.title, url: url }).then(function () { closeShare(); }, function (err) {
            if (err && err.name === 'AbortError') closeShare(); else copy();
          });
        } else copy();
      });
      document.addEventListener('keydown', function (e) {
        if (box.hidden) return;
        if (e.key === 'Escape') { e.preventDefault(); return closeShare(); }
        if (e.key !== 'Tab') return;
        var f = panel.querySelectorAll('a[href], button'), first = f[0], last = f[f.length - 1];
        if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus(); }
        else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus(); }
      });
    }
```

### 2.11 Accordions lukket fra start og link til et afsnit på Manifesto

Alle fold ud-afsnit (accordions) på sitet starter lukkede. Et link til et bestemt afsnit på Manifesto, fx #donations-and-partners, åbner det afsnit.

```
    document.querySelectorAll('details[open]').forEach(function (d) { d.open = false; });
    document.documentElement.classList.add('idf-ready');

    var hash = decodeURIComponent(location.hash.slice(1));
    if (hash) document.querySelectorAll('.idf-sec').forEach(function (d) {
      var h = d.querySelector('h2');
      if (h && h.textContent.trim().toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '') === hash) {
        d.id = hash; d.open = true; setTimeout(function () { d.scrollIntoView(); }, 0);
      }
    });

    hero();
```

### 2.12 "Read more"-links på forsiden

Linkene "Read more" på forsiden får resten af deres navn som skjult tekst, fx "Read more about iDEFY". Så kan søgemaskiner og skærmlæsere se, hvor linket fører hen.

```
    document.querySelectorAll('.idf-box__more a[aria-label^="Read more "]').forEach(function (a) {
      var s = document.createElement('span'); s.className = 'idf-sr'; s.textContent = a.getAttribute('aria-label').slice(9);
      a.removeAttribute('aria-label'); a.appendChild(s);
    });
    shop();
    product();
    sysPages();
    catTitle();
    acct();
    seoLd();
```

### 2.13 Aktiv side i menuen og sidefoden

Linket til den side, man står på, får aria-current="page" i menuen og sidefoden. Så får det udseendet Aktiv side, og skærmlæsere siger, at det er den side, man er på.

```
    var path = location.pathname.replace(/\/$/, '') || '/';
    document.querySelectorAll('.idf-menu a, .idf-footer__col a').forEach(function (a) {
      if (a.getAttribute('href') === path) a.setAttribute('aria-current', 'page');
    });
```

### 2.14 Søgefelt og menu (dropdown): ét panel åbent ad gangen

Ikonerne i sidehovedet åbner og lukker søgefeltet, områdevælgeren og menuen, og kun ét panel kan være åbent ad gangen. Esc eller et klik uden for sidehovedet lukker panelet.

```
    var toggles = document.querySelectorAll('.idf-header [aria-controls]');
    function close(btn, focus) {
      btn.setAttribute('aria-expanded', 'false');
      document.getElementById(btn.getAttribute('aria-controls')).hidden = true;
      if (focus) btn.focus();
    }
    toggles.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var open = btn.getAttribute('aria-expanded') === 'true';
        toggles.forEach(function (b) { close(b, false); });
        if (!open) {
          btn.setAttribute('aria-expanded', 'true');
          var panel = document.getElementById(btn.getAttribute('aria-controls'));
          panel.hidden = false;
          var first = panel.querySelector('input, a');
          if (first && panel.id === 'idf-search') first.focus();
        }
      });
    });
    document.addEventListener('keydown', function (e) {
      if (e.key !== 'Escape') return;
      toggles.forEach(function (b) { if (b.getAttribute('aria-expanded') === 'true') close(b, true); });
    });
    document.addEventListener('click', function (e) {
      if (!e.target.closest('.idf-header')) toggles.forEach(function (b) { close(b, false); });
    });
    region();
  }
```

### 2.15 Områdevælgeren (dropdown)

Globusikonet åbner en dropdown med de otte områder, og hvert punkt linker til områdets butiksside. Står man på en kategoriside, kommer man til samme kategori i det nye område. Skærmlæsere får det fulde navn, fx "USA (The United States of America)".

```
  function region() {
    var reg = window.idfRegion;
    if (!reg) return;
    var btn = document.querySelector('.idf-header [aria-controls="idf-region"]'), ul = document.querySelector('#idf-region ul');
    var nameOf = function (c) { for (var i = 0; i < reg.list.length; i++) if (reg.list[i][0] === c) return reg.list[i][2]; return ''; };
    var label = function (r) { return r[1] + (r[1] !== r[2] ? '<span class="idf-sr"> (' + r[2] + ')</span>' : ''); };
    var path = location.pathname.replace(/\/$/, '') || '/';
    var here = reg.of(path), rest = '';
    if (here) { rest = path.replace(/^\/shop[^/]*/, ''); if (/^\/p(\/|$)/.test(rest)) rest = ''; }
    var draw = function () {
      if (btn) btn.setAttribute('aria-label', reg.cur ? 'Region: ' + nameOf(reg.cur) : 'Region');
      if (!ul) return;
      ul.innerHTML = '';
      reg.list.forEach(function (r) {
        var li = document.createElement('li'), a = document.createElement('a');
        a.href = r[3] + rest; a.innerHTML = label(r); a.setAttribute('data-region', r[0]);
        if (r[0] === reg.cur) a.setAttribute('aria-current', 'true');
        li.appendChild(a); ul.appendChild(li);
      });
    };
    draw();
    if (ul) ul.addEventListener('click', function (e) {
      var a = e.target.closest('a[data-region]');
      if (a) reg.set(a.getAttribute('data-region'), reg.keep);
    });
```

### 2.16 Butikslinks til det valgte områdes butik

Alle links til shoppen peger på det valgte områdes butiksside, fx /shop til /shop-usa. Links direkte til en vare røres ikke.

```
    var fix = function (scope) {
      if (!reg.cur) return;
      (scope || document).querySelectorAll('a[href^="/shop"]:not([data-region])').forEach(function (a) {
        var h = a.getAttribute('href'), p = h.split(/[?#]/)[0], tail = h.slice(p.length);
        if (/\/p(\/|$)/.test(p)) return;
        var u = reg.url(p);
        if (u !== p) a.setAttribute('href', u + tail);
      });
    };
    fix();
    var fixT;
    new MutationObserver(function () { clearTimeout(fixT); fixT = setTimeout(fix, 50); }).observe(document.body, { childList: true, subtree: true });
    document.addEventListener('idf-region', function () { draw(); fix(); });
```

### 2.17 Søgeresultater for det valgte område

Squarespaces søgning finder varerne fra alle otte områder og viser højst 20 ad gangen. Koden henter alle resultaterne og bytter varerne ud med det valgte områdes egne, så kunden kun ser varer med sit eget områdes pris.

```
    if (location.pathname === '/search') (function () {
      var out = null, last = null, busy = 0;
      var SUF = new RegExp(', (' + reg.list.map(function (r) { return r[1]; }).join('|') + ')$');
      var base = function (t) { return String(t || '').replace(SUF, ''); };
      var strip = function (h) { return String(h).replace(/<[^>]+>/g, ''); };
      var escH = function (s) { return String(s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; }); };
      var safe = function (h) { return escH(strip(String(h).replace(/<em>/g, '\u0001').replace(/<\/em>/g, '\u0002'))).replace(/\u0001/g, '<em>').replace(/\u0002/g, '</em>'); };
      var json = function (u) { return fetch(u, { credentials: 'same-origin' }).then(function (r) { return r.json(); }); };
      var shopItems = {};
      var shop = function (b) {
        if (shopItems[b]) return shopItems[b];
        var all = [];
        var page = function (u, n) {
          return json(u).then(function (j) {
            all = all.concat(j.items || []);
            return j.pagination && j.pagination.nextPage && n < 20 ? page(j.pagination.nextPageUrl + (j.pagination.nextPageUrl.indexOf('?') < 0 ? '?' : '&') + 'format=json', n + 1) : all;
          });
        };
        return (shopItems[b] = page(b + '?format=json', 0));
      };
      var search = function (q) {
        var items = [], ids = {};
        var page = function (p) {
          return json('/api/search/GeneralSearch?q=' + encodeURIComponent(q) + '&p=' + p).then(function (j) {
            var n = 0;
            (j.items || []).forEach(function (i) { if (!ids[i.id]) { ids[i.id] = 1; items.push(i); n++; } });
            return (j.items || []).length && items.length < (j.totalCount || 0) && p < 40 ? page(p + 1) : items;
          });
        };
        return page(0);
      };
      var node = function (url, title, hl, img) {
        var r = document.createElement('div');
        r.className = 'search-result'; r.tabIndex = 0; r.setAttribute('role', 'link'); r.setAttribute('data-url', url);
        r.innerHTML = '<div class="sqs-search-container-item sqs-search-page-item sqs-post' + (img ? ' sqs-post-type-store-item' : '') + '">'
          + (img ? '<div class="sqs-main-image-container"><div class="sqs-main-image-intrinsic"><div class="sqs-main-image content-fill"><img alt="' + escH(title) + '" loading="lazy" src="' + escH(img) + '"></div></div></div>' : '')
          + '<div class="sqs-content"><div class="sqs-title">' + escH(title) + '</div><div class="sqs-content">'
          + hl.map(function (s) { return '<span>' + s + '</span> <span>…</span>'; }).join(' ') + '</div></div></div>';
        var go = function () { location.href = url; };
        r.addEventListener('click', go);
        r.addEventListener('keydown', function (e) { if (e.key === 'Enter') go(); });
        return r;
      };
      var run = function () {
        out = out || document.querySelector('.sqs-search-page-output');
        if (!out || !reg.cur) return;
        var q = (new URLSearchParams(location.search).get('q') || '').trim(), key = reg.cur + '|' + q;
        if (key === last) return;
        last = key;
        var own = out.querySelector('.idf-rs');
        if (!q) { if (own) own.remove(); out.classList.remove('idf-own', 'idf-none'); return; }
        var mine = ++busy;
        out.classList.add('idf-wait');
        Promise.all([search(q), shop(reg.base())]).then(function (res) {
          if (mine !== busy) return;
          var hits = res[0], mineItems = {}, list = document.createElement('div'), done = {};
          res[1].forEach(function (i) { mineItems[base(i.title)] = i; });
          hits.forEach(function (h) {
            var u = String(h.itemUrl || ''), isProd = /\/p\//.test(u) && reg.of(u);
            if (!isProd) { list.appendChild(node(u, h.title, (h.highlight || []).map(safe), null)); return; }
            var b = base(h.title), it = mineItems[b];
            if (!it || done[b]) return;
            done[b] = 1;
            var hl = (h.highlight || []).map(function (s) { return strip(s) === h.title ? s.replace(SUF, '') + (it.title !== b ? it.title.slice(b.length) : '') : s; }).map(safe);
            list.appendChild(node(it.fullUrl, it.title, hl, it.assetUrl ? it.assetUrl + '?format=300w' : null));
          });
          list.className = 'search-results idf-rs';
          var old = out.querySelector('.idf-rs');
          if (old) old.replaceWith(list); else out.insertBefore(list, out.firstChild);
          out.classList.toggle('idf-none', !list.children.length);
          out.classList.add('idf-own');
          out.classList.remove('idf-wait');
        }).catch(function () { if (mine === busy) { out.classList.remove('idf-wait', 'idf-own', 'idf-none'); var o = out.querySelector('.idf-rs'); if (o) o.remove(); } });
      };
      run();
      new MutationObserver(function () { run(); }).observe(document.body, { childList: true, subtree: true });
      document.addEventListener('idf-region', function () { last = null; run(); });
    })();
```

### 2.18 Områdeboksen ved første besøg

Viser områdeboksen, indtil kunden har valgt et område, og gør resten af siden inaktiv imens. Accept og Decline virker først, når der er valgt et område, og står kunden på et andet områdes butiksside, åbnes det valgte områdes side. Tab bliver inde i boksen.

```
    var box = document.getElementById('idf-regbox');
    if (!box || reg.cur) return;
    var panel = box.querySelector('.idf-regbox__panel'), list = box.querySelector('.idf-regbox__list'), need = box.querySelector('.idf-regbox__need');
    reg.list.forEach(function (r) {
      var l = document.createElement('label'), i = document.createElement('input'), s = document.createElement('span');
      i.type = 'radio'; i.name = 'idf-region'; i.value = r[0];
      s.textContent = r[4];
      l.appendChild(i); l.appendChild(s); list.appendChild(l);
    });
    list.addEventListener('change', function () { need.hidden = true; });
    if (box.parentNode !== document.body) document.body.appendChild(box);
    var bg =[].slice.call(document.body.children).filter(function (el) { return el !== box && !el.hasAttribute('inert') && el.tagName !== 'SCRIPT' && el.tagName !== 'TEMPLATE'; });
    bg.forEach(function (el) { el.setAttribute('inert', ''); });
    document.documentElement.classList.add('idf-regopen');
    box.hidden = false;
    var first = list.querySelector('input');
    if (first) first.focus({ preventScroll: true });
    box.addEventListener('click', function (e) {
      var b = e.target.closest('[data-keep]');
      if (!b) return;
      var c = list.querySelector('input:checked');
      if (!c) { need.hidden = false; if (first) first.focus(); return; }
      reg.set(c.value, b.getAttribute('data-keep') === '1');
      box.hidden = true;
      bg.forEach(function (el) { el.removeAttribute('inert'); });
      document.documentElement.classList.remove('idf-regopen');
      if (here && here !== reg.cur) { location.href = reg.base() + rest + location.search; return; }
      if (btn) btn.focus({ preventScroll: true });
    });
    document.addEventListener('keydown', function (e) {
      if (box.hidden || e.key !== 'Tab') return;
      var f = [].slice.call(panel.querySelectorAll('input:checked, button')), radios = panel.querySelectorAll('input');
      if (!panel.querySelector('input:checked') && radios[0]) f.unshift(radios[0]);
      var a = f[0], z = f[f.length - 1];
      if (e.shiftKey && document.activeElement && document.activeElement.name === 'idf-region') { e.preventDefault(); z.focus(); }
      else if (!e.shiftKey && document.activeElement === z) { e.preventDefault(); a.focus(); }
    });
  }
```

### 2.19 Kategorisidernes titel

Squarespace giver kategorisiderne en titel med kategorien først. Koden ændrer den til fx "iDEFY - shop - EmbroiD", som vises i browserfanen og ved deling.

```
  function catTitle() {
    var re = new RegExp('^(.+?) ' + String.fromCharCode(8212) + ' Shop - iDEFY$');
    var fix = function () {
      var m = document.title.match(re);
      if (m) document.title = 'iDEFY - shop - ' + m[1];
    };
    fix();
    var t = document.querySelector('title');
    if (t && window.MutationObserver) new MutationObserver(fix).observe(t, { childList: true, characterData: true, subtree: true });
  }
```

### 2.20 Fejl 404 og søgesiden

Fejlsiden (404) og søgesiden bygges i sitets eget design med overskrift, søgefelt og en knap til shoppen. Squarespaces søgefelt får samme udseende, så der kun er ét felt. Giver en søgning ingen resultater, skifter teksten, og knappen til shoppen vises.

```
  function sysPages() {
    var sp = document.querySelector('.system-page');
    if (!sp) return;
    var esc = function (s) { return s.replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; }); };
    var top = function (kick, h1, intro) { return '<div class="idf-top"><p class="idf-top__kicker idf-label">' + kick + '</p><h1>' + h1 + '</h1><p class="idf-top__intro idf-body">' + intro + '</p></div>'; };
    var field = function (id, val) { return '<form class="idf-field" role="search" action="/search" method="get"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M784-120 532-372q-30 24-69 38t-83 14q-109 0-184.5-75.5T120-580q0-109 75.5-184.5T380-840q109 0 184.5 75.5T640-580q0 44-14 83t-38 69l252 252-56 56ZM380-400q75 0 127.5-52.5T560-580q0-75-52.5-127.5T380-760q-75 0-127.5 52.5T200-580q0 75 52.5 127.5T380-400Z"/></svg><label class="idf-sr" for="' + id + '">Search</label><input id="' + id + '" type="search" name="q" placeholder="Search" autocomplete="off" value="' + val + '"></form>'; };
    var cta = '<a class="idf-cta" href="/shop"><span class="idf-cta__text"><span class="idf-cta__kicker">t-shirts, hoodies, caps and beanies</span><span class="idf-cta__title">Join the movement: shop now</span></span><span class="idf-cta__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M647-440H160v-80h487L423-744l57-56 320 320-320 320-57-56 224-224Z"/></svg></span></a>';
    if (document.body.id === 'not-found') {
      document.title = 'Page not found - iDEFY';
      sp.innerHTML = '<div class="idf idf-page idf-nf">' + top('Error 404', 'Page not found', 'We couldn’t find that page. It may have moved, or the address may be wrong. Search for it below, or go straight to the shop.') + '<div class="idf-sys__body">' + field('idf-q404', '') + cta + '</div></div>';
      return;
    }
    if (!sp.querySelector('.sqs-search-page')) return;
    var cont = sp.querySelector('.sqs-search-page-content'), out = sp.querySelector('.sqs-search-page-output'), form = sp.querySelector('.sqs-search-page-input form'), inp = form && form.querySelector('input');
    if (!cont || !out || !inp) { if (!sp._idfWait) { sp._idfWait = new MutationObserver(function () { if (sp.querySelector('.sqs-search-page-input form input')) { sp._idfWait.disconnect(); sysPages(); } }); sp._idfWait.observe(sp, { childList: true, subtree: true }); } return; }
    if (sp.querySelector('.idf-srch')) return;
    var q = (new URLSearchParams(location.search).get('q') || '').trim();
    var res = q ? 'Results for “' + esc(q) + '”.' : 'What are you looking for?';
    sp.insertAdjacentHTML('afterbegin', '<div class="idf idf-page idf-srch">' + top('Products and pages', 'Search', res) + '</div>');
    form.classList.add('idf-field');
    form.insertAdjacentHTML('afterbegin', '<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M784-120 532-372q-30 24-69 38t-83 14q-109 0-184.5-75.5T120-580q0-109 75.5-184.5T380-840q109 0 184.5 75.5T640-580q0 44-14 83t-38 69l252 252-56 56ZM380-400q75 0 127.5-52.5T560-580q0-75-52.5-127.5T380-760q-75 0-127.5 52.5T200-580q0 75 52.5 127.5T380-400Z"/></svg>');
    inp.setAttribute('placeholder', 'Search');
    if (!inp.getAttribute('aria-label') && !inp.labels.length) inp.setAttribute('aria-label', 'Search');
    setTimeout(function () { if (document.activeElement === inp) { var n = inp.value.length; inp.setSelectionRange(n, n); } }, 300);
    cont.insertAdjacentHTML('beforeend', '<div class="idf">' + cta.replace('class="idf-cta"', 'class="idf-cta" hidden') + '</div>');
    var intro = sp.querySelector('.idf-srch .idf-top__intro'), link = cont.querySelector('.idf-cta');
    var notice = out.querySelector('.sqs-search-page-notice');
    var check = function () {
      q = (new URLSearchParams(location.search).get('q') || '').trim();
      var none = out.classList.contains('idf-own') ? !!q && out.classList.contains('idf-none') : q && notice && !notice.classList.contains('hide') && !out.querySelector('.search-result');
      var txt = none ? 'No results for “' + esc(q) + '”. Try another word, or go straight to the shop.' : (q ? 'Results for “' + esc(q) + '”.' : 'What are you looking for?');
      if (svOrig && q === svOrig.fixed) txt += ' <a href="/search?q=' + encodeURIComponent(svOrig.orig) + '&amp;raw=1">Search for “' + esc(svOrig.orig) + '” instead</a>';
      if (intro.innerHTML !== txt) intro.innerHTML = txt;
      link.hidden = !none;
    };
    new MutationObserver(check).observe(out, { subtree: true, childList: true, attributes: true, attributeFilter: ['class'] });
    check();
  }
```

### 2.21 Søgning, der retter stavefejl

Søgeordet rettes til sitets egne ord, før der søges, ud fra en ordliste med alle ordene på siderne og produkterne. Bindestreger, mellemrum og store bogstaver tæller ikke (Tshirt og t shirt bliver til T-shirt), og et ord med et eller to forkerte bogstaver rettes til det nærmeste. Efter en rettelse kan kunden søge på sit eget ord med "Search for … instead".

```
  var SV = {"13a":["13A",2],"1501kc":["1501KC",1],"21yearold":["21-year-old",1],"2xl":["2XL",74],"3xl":["3XL",64],"4xl":["4XL",52],"5xl":["5XL",52],"6089m":["6089M",1],"64000l":["64000L",1],"able":["able",3],"about":["about",19],"above":["above",2],"abuse":["abuse",1],"abuses":["abuses",1],"accept":["accept",5],"accepted":["accepted",1],"accessibility":["Accessibility",5],"accessible":["accessible",1],"account":["account",10],"accountable":["accountable",1],"accounting":["accounting",1],"accounts":["accounts",6],"across":["across",2],"active":["active",1],"actual":["actual",2],"actually":["actually",2],"adapt":["adapt",1],"add":["Add",132],"added":["Added",133],"address":["address",4],"adjustable":["adjustable",1],"adult":["adult",2],"adults":["adults",1],"advance":["advance",3],"affected":["affected",1],"affects":["affects",2],"after":["after",9],"again":["again",1],"against":["against",9],"agency":["Agency",2],"agreement":["agreement",2],"aikon":["AIKON",11],"all":["All",30],"allover":["All-Over",20],"allows":["allows",2],"already":["already",1],"also":["also",6],"always":["always",1],"amnesty":["Amnesty",6],"amount":["amount",1],"analytics":["analytics",1],"and":["and",203],"angry":["angry",2],"animal":["Animal",7],"animals":["animals",3],"announce":["announce",1],"announced":["announced",1],"annual":["annual",2],"anonymously":["anonymously",1],"answer":["answer",2],"any":["any",12],"anyone":["anyone",2],"anything":["anything",5],"apparel":["apparel",6],"applies":["applies",2],"apply":["apply",3],"are":["are",50],"areas":["areas",1],"around":["around",7],"arrive":["arrive",2],"arrived":["arrived",2],"arrives":["arrives",5],"ask":["ask",3],"asked":["asked",1],"asks":["asks",1],"association":["Association",2],"attacks":["attacks",1],"audit":["audit",1],"audited":["audited",6],"auditors":["Auditors",1],"authorities":["authorities",1],"authority":["authority",1],"automated":["automated",1],"average":["average",2],"awareness":["awareness",1],"away":["away",2],"b426":["B426",1],"back":["back",14],"background":["background",1],"bad":["bad",1],"basic":["Basic",9],"basket":["basket",2],"beanie":["Beanie",40],"beanies":["beanies",20],"because":["because",15],"becomes":["becomes",2],"beechfield":["Beechfield",8],"been":["been",5],"before":["before",8],"behind":["behind",4],"being":["being",2],"belarus":["Belarus",1],"believe":["believe",3],"belong":["belong",4],"belongs":["belongs",1],"below":["below",3],"between":["between",1],"bigger":["bigger",2],"biggest":["biggest",1],"bill":["Bill",17],"billion":["billion",1],"binding":["binding",1],"bit":["bit",2],"black":["Black",90],"bleed":["bleed",1],"blend":["Blend",42],"blindly":["blindly",2],"board":["Board",1],"body":["body",1],"bookkeeping":["bookkeeping",1],"born":["born",3],"both":["both",3],"bottles":["bottles",2],"bottom":["bottom",1],"bought":["bought",3],"boxes":["boxes",1],"brand":["brand",7],"browser":["browser",4],"built":["built",1],"bullying":["bullying",3],"business":["business",1],"businesses":["businesses",1],"but":["but",6],"buy":["buy",1],"buying":["buying",2],"call":["call",1],"came":["came",1],"campaign":["campaign",1],"can":["can",40],"cancel":["cancel",2],"cannot":["cannot",9],"cap":["Cap",65],"caps":["Caps",17],"carbon":["carbon",5],"card":["Card",1],"care":["care",3],"careful":["careful",1],"carefully":["carefully",3],"carrier":["carrier",2],"carriers":["carriers",1],"cart":["Cart",132],"case":["case",1],"cases":["cases",2],"categories":["Categories",14],"caused":["caused",1],"ccdh":["CCDH",2],"center":["Center",3],"centimetres":["Centimetres",22],"centre":["Centre",3],"chain":["chain",1],"change":["change",6],"changed":["changed",1],"changes":["changes",2],"channel":["channel",1],"charge":["charge",1],"charity":["charity",2],"chart":["chart",2],"charts":["charts",4],"check":["Check",2],"checkout":["checkout",4],"chest":["Chest",13],"child":["child",2],"children":["children",11],"choose":["choose",3],"chose":["chose",2],"chosen":["chosen",1],"circularity":["circularity",1],"circumference":["circumference",18],"civilians":["civilians",1],"claimed":["claimed",1],"claims":["claims",1],"classic":["Classic",26],"clauses":["clauses",1],"clear":["Clear",15],"clearing":["clearing",1],"click":["click",14],"clicking":["clicking",2],"climate":["Climate",3],"close":["Close",9],"closedback":["Closed-Back",27],"clothes":["clothes",2],"clothing":["clothing",2],"code":["code",4],"collar":["collar",2],"colleague":["colleague",1],"collect":["collect",3],"collected":["collected",2],"collection":["Collection",7],"collections":["collections",3],"colours":["Colours",1],"come":["come",3],"comes":["comes",6],"comfortably":["comfortably",1],"commercially":["commercially",1],"commission":["Commission",1],"commitment":["commitment",1],"commitments":["commitments",1],"committed":["committed",1],"companies":["companies",9],"company":["company",6],"compare":["compare",3],"complain":["complain",2],"complaint":["complaint",2],"completely":["completely",1],"compliance":["Compliance",1],"comply":["comply",1],"concept":["concept",1],"condemn":["condemn",1],"confirmation":["confirmation",5],"conforms":["conforms",1],"consent":["consent",2],"conservation":["conservation",1],"consider":["consider",3],"consortium":["Consortium",1],"consumer":["consumer",7],"consumers":["Consumers",1],"consumption":["consumption",1],"contact":["contact",25],"content":["Content",2],"continue":["continue",1],"contractual":["contractual",1],"contrast":["contrast",1],"contributions":["contributions",1],"control":["control",1],"cookie":["cookie",3],"cookies":["cookies",3],"copy":["copy",2],"corporate":["corporate",1],"correct":["correct",3],"corrected":["corrected",1],"corruption":["corruption",5],"cost":["cost",4],"could":["could",2],"count":["count",2],"countering":["Countering",3],"countries":["countries",8],"country":["country",5],"cover":["cover",1],"covers":["covers",3],"crap":["crap",1],"create":["create",3],"created":["created",3],"creates":["creates",1],"creeping":["creeping",1],"crime":["crime",2],"crimea":["Crimea",1],"crimes":["crimes",2],"criticise":["criticise",1],"crown":["Crown",12],"cruelty":["cruelty",3],"cuba":["Cuba",1],"cuff":["Cuff",8],"cuffed":["Cuffed",11],"currently":["currently",1],"customers":["customers",1],"customs":["customs",6],"cuts":["cuts",1],"cvrno":["CVR-no",1],"cyberbullying":["cyberbullying",1],"damaged":["damaged",3],"danish":["Danish",3],"data":["data",17],"date":["date",2],"daughter":["daughter",1],"day":["day",6],"days":["days",10],"deal":["deal",1],"dear":["dear",1],"decided":["decided",1],"decisions":["decisions",1],"decline":["Decline",1],"defective":["defective",3],"defiant":["defiant",1],"defy":["defy",9],"delays":["Delays",2],"delete":["delete",1],"deleted":["deleted",3],"delivered":["delivered",1],"delivery":["delivery",7],"demand":["demand",1],"demonstrations":["demonstrations",1],"demonstrators":["demonstrators",1],"denmark":["Denmark",10],"depend":["depend",1],"depending":["Depending",3],"depends":["depends",4],"described":["described",1],"descriptions":["descriptions",1],"designs":["designs",3],"details":["details",7],"device":["device",1],"did":["did",3],"didn":["didn",1],"different":["different",1],"digital":["Digital",3],"dioxide":["dioxide",1],"direct":["direct",1],"direction":["direction",1],"directly":["directly",4],"directory":["directory",1],"displayed":["displayed",3],"dk4070":["DK-4070",1],"does":["does",15],"donates":["donates",1],"donating":["donating",2],"donation":["donation",2],"donations":["donations",2],"done":["done",1],"donetsk":["Donetsk",1],"down":["down",2],"draining":["draining",1],"drawing":["drawing",1],"drawings":["drawings",1],"dreamer":["dreamer",1],"dreams":["dreams",1],"due":["due",2],"duties":["duties",3],"each":["each",6],"earlystage":["early-stage",1],"ears":["ears",1],"economic":["economic",1],"ecuador":["Ecuador",1],"eight":["eight",3],"else":["else",5],"elsewhere":["elsewhere",1],"email":["email",14],"emails":["emails",1],"embroid":["EmbroiD",110],"embroidered":["embroidered",4],"embroiders":["embroiders",2],"embroidery":["embroidery",1],"employee":["employee",3],"employees":["employees",1],"enable":["enable",1],"enables":["enables",1],"end":["end",11],"engagement":["engagement",1],"enjoys":["enjoys",1],"enough":["Enough",10],"enter":["enter",1],"entered":["entered",1],"entire":["entire",1],"environment":["environment",4],"environmental":["environmental",2],"esg":["ESG",1],"est":["Est",1],"establish":["establish",1],"estimated":["estimated",1],"ethical":["ethical",3],"ethos":["Ethos",3],"european":["European",3],"euus":["EU-US",1],"even":["even",4],"events":["events",1],"every":["every",15],"everyone":["everyone",2],"everything":["Everything",2],"everywhere":["Everywhere",1],"exactly":["exactly",2],"example":["example",2],"except":["except",3],"exceptions":["exceptions",1],"exists":["exists",1],"expect":["expect",1],"expose":["expose",1],"exposes":["exposes",1],"express":["express",1],"extent":["extent",1],"external":["external",1],"facility":["facility",1],"fact":["fact",1],"fair":["Fair",3],"family":["family",1],"famous":["famous",1],"farmed":["farmed",1],"faulty":["faulty",2],"favourite":["favourite",1],"favourites":["favourites",1],"fear":["fear",1],"feel":["feel",1],"fees":["fees",2],"few":["few",7],"fight":["fight",1],"fights":["fights",3],"figures":["figures",1],"filter":["Filter",14],"filters":["Filters",14],"find":["find",6],"firmly":["firmly",1],"first":["first",7],"fit":["fit",3],"fitting":["fitting",1],"five":["five",2],"flat":["Flat",18],"flexfit":["Flexfit",3],"follow":["follow",5],"following":["following",1],"follows":["follows",1],"for":["for",48],"forehead":["forehead",1],"form":["form",12],"fought":["fought",1],"found":["found",7],"founded":["founded",1],"founder":["founder",8],"frame":["frame",1],"framework":["Framework",1],"fraud":["fraud",3],"free":["free",3],"from":["from",18],"front":["front",1],"frontier":["Frontier",1],"fulfil":["fulfil",1],"fulfils":["fulfils",1],"full":["full",1],"fullest":["fullest",1],"fully":["fully",1],"funded":["funded",2],"future":["future",1],"garment":["garment",1],"gathered":["gathered",1],"gaza":["Gaza",1],"gdpr":["GDPR",1],"generation":["Generation",1],"genocide":["genocide",3],"get":["get",15],"gets":["gets",1],"gildan":["Gildan",13],"give":["give",5],"given":["given",2],"gives":["gives",5],"global":["global",5],"globally":["globally",2],"globe":["globe",1],"goes":["goes",1],"going":["going",1],"google":["Google",2],"got":["got",1],"governance":["governance",1],"governed":["governed",1],"government":["government",2],"governments":["governments",2],"graphid":["GraphiD",94],"greater":["greater",1],"grey":["grey",1],"groups":["groups",1],"grow":["grow",1],"guidelines":["Guidelines",2],"had":["had",1],"hamster":["hamster",2],"hand":["hand",1],"handle":["handle",1],"handled":["handled",4],"handles":["handles",1],"hands":["hands",3],"happen":["happen",1],"happening":["happening",3],"happy":["happy",3],"harm":["Harm",4],"harmony":["harmony",1],"has":["has",36],"hat":["Hat",9],"hate":["hate",4],"have":["have",30],"head":["Head",18],"headwear":["headwear",3],"heart":["heart",2],"hearts":["hearts",1],"heavy":["Heavy",42],"heels":["heels",1],"height":["height",22],"help":["help",5],"helps":["helps",1],"here":["here",13],"hesitate":["hesitate",1],"hidden":["hidden",2],"higherrisk":["higher-risk",1],"highest":["highest",2],"him":["him",1],"his":["his",3],"history":["history",1],"hold":["hold",6],"holds":["holds",1],"holidays":["holidays",3],"hoodie":["Hoodie",46],"hoodies":["Hoodies",16],"hope":["hope",3],"horizontal":["horizontal",1],"hours":["hours",3],"how":["How",25],"human":["Human",10],"humanity":["humanity",1],"hvidemosevej":["Hvidemosevej",2],"hyllinge":["Hyllinge",2],"iapp":["IAPP",1],"iceland":["Iceland",1],"icon":["icon",3],"idea":["idea",2],"idefy":["iDEFY",73],"ideology":["ideology",1],"immediately":["immediately",3],"impact":["impact",1],"import":["import",3],"important":["important",1],"imprint":["Imprint",1],"inch":["inch",1],"inches":["Inches",22],"incident":["incident",1],"include":["include",1],"including":["including",2],"independent":["independent",3],"indirect":["indirect",1],"indirectly":["indirectly",1],"industry":["industry",1],"inevitable":["inevitable",1],"info":["Info",5],"information":["Information",4],"initial":["initial",1],"injustice":["injustice",14],"injustices":["injustices",3],"instead":["instead",1],"intelligent":["intelligent",6],"interest":["interest",1],"interfere":["interfere",1],"international":["International",11],"into":["into",5],"investigates":["investigates",1],"investors":["investors",1],"invoice":["invoice",1],"iran":["Iran",1],"issues":["issues",1],"item":["item",4],"items":["items",4],"its":["its",26],"itself":["itself",2],"join":["join",3],"just":["just",5],"justice":["justice",1],"keep":["keep",13],"keeping":["keeping",1],"kept":["kept",2],"keyboard":["keyboard",2],"kingdom":["Kingdom",1],"kirke":["Kirke",2],"know":["know",1],"korea":["Korea",1],"labor":["Labor",2],"labour":["labour",2],"landfill":["landfill",1],"large":["large",1],"larsen":["Larsen",3],"last":["last",3],"later":["later",3],"latest":["latest",1],"launch":["launch",1],"launched":["launched",1],"law":["law",9],"lawfully":["lawfully",1],"laws":["laws",1],"lay":["Lay",1],"learn":["learn",1],"least":["least",1],"leave":["leave",1],"left":["left",2],"legal":["Legal",7],"length":["length",50],"level":["level",2],"liability":["liability",2],"life":["life",4],"lift":["lift",1],"like":["like",6],"limit":["limit",3],"limited":["limited",2],"limits":["limits",2],"link":["link",3],"links":["links",1],"little":["little",1],"live":["live",12],"living":["living",1],"local":["local",1],"locally":["locally",1],"log":["log",2],"logged":["logged",1],"logo":["logo",3],"logos":["logos",5],"long":["long",7],"longer":["longer",2],"look":["look",3],"loop":["loop",1],"lose":["lose",1],"losses":["losses",1],"lost":["lost",1],"lot":["lot",1],"loud":["loud",3],"luhansk":["Luhansk",1],"made":["made",8],"major":["major",1],"make":["make",6],"makers":["makers",1],"makes":["makes",8],"making":["making",4],"man":["man",2],"manifested":["manifested",4],"manifesto":["Manifesto",2],"manual":["Manual",1],"manufactures":["manufactures",2],"many":["many",5],"maps":["maps",1],"march":["march",1],"marketing":["marketing",1],"match":["match",7],"matches":["matches",1],"matter":["matter",3],"may":["may",11],"maybe":["maybe",1],"measure":["Measure",12],"measurement":["measurement",3],"measurements":["measurements",5],"measuring":["measuring",1],"media":["Media",12],"meet":["meet",2],"meets":["meets",1],"member":["member",2],"members":["members",1],"mention":["mention",1],"mentioned":["mentioned",1],"mesh":["mesh",2],"message":["message",1],"messages":["messages",2],"meta":["Meta",2],"mexico":["Mexico",1],"might":["might",1],"military":["military",2],"million":["million",4],"mind":["mind",2],"misconduct":["misconduct",1],"misprinted":["misprinted",3],"mission":["mission",1],"mistake":["mistake",1],"mistakes":["mistakes",2],"molds":["molds",1],"moment":["moment",3],"money":["money",9],"monitor":["Monitor",1],"monitors":["monitors",1],"more":["more",32],"most":["most",3],"mouse":["mouse",1],"mouths":["mouths",1],"moved":["moved",1],"movement":["movement",11],"much":["much",1],"murdered":["murdered",1],"must":["must",1],"myself":["myself",1],"name":["name",10],"named":["named",1],"names":["names",1],"nationalities":["nationalities",1],"nations":["Nations",1],"natural":["natural",3],"nature":["nature",3],"necessary":["necessary",1],"need":["need",6],"needs":["needs",2],"neither":["neither",2],"nets":["nets",2],"never":["never",8],"new":["new",172],"newsletters":["newsletters",1],"next":["next",4],"ngos":["NGOs",3],"nobody":["Nobody",4],"none":["None",2],"nonprofit":["non-profit",1],"nonviolent":["non-violent",4],"north":["North",1],"norway":["Norway",1],"not":["not",42],"nothing":["nothing",9],"notice":["Notice",5],"november":["November",1],"now":["now",4],"number":["number",5],"object":["object",1],"oekotex":["Oeko-Tex",2],"off":["off",2],"offered":["offered",1],"offline":["offline",1],"ombudsperson":["ombudsperson",1],"once":["once",1],"one":["one",30],"oneman":["one-man",2],"ones":["ones",2],"online":["online",2],"only":["only",10],"open":["open",2],"opens":["opens",164],"operate":["operate",1],"oppose":["oppose",1],"opposing":["opposing",1],"order":["order",59],"ordered":["ordered",1],"orders":["orders",5],"ordinary":["ordinary",1],"organisation":["organisation",4],"organisations":["organisations",1],"other":["other",6],"others":["others",1],"our":["our",72],"ours":["ours",1],"out":["out",3],"outside":["outside",2],"over":["over",6],"own":["own",10],"owned":["owned",1],"owners":["owners",1],"owns":["owns",1],"packages":["Packages",1],"page":["page",15],"pages":["pages",2],"paid":["paid",8],"pain":["pain",1],"panel":["Panel",17],"parcel":["parcel",8],"part":["part",8],"partner":["partner",5],"partners":["partners",7],"partnership":["partnership",1],"passed":["passed",2],"passes":["passes",1],"password":["password",2],"patented":["patented",1],"pay":["pay",7],"payment":["payment",3],"payments":["Payments",3],"payoff":["Pay-Off",12],"peak":["Peak",24],"people":["people",13],"per":["per",2],"percentage":["percentage",1],"perfectly":["perfectly",1],"period":["period",1],"permission":["permission",1],"phones":["phones",1],"photo":["photo",2],"physical":["physical",1],"piece":["piece",5],"pieced":["pieced",1],"pieces":["pieces",1],"pinch":["Pinch",1],"pixels":["pixels",1],"place":["place",9],"placed":["placed",3],"places":["places",2],"placing":["placing",1],"plain":["plain",1],"planet":["planet",4],"plastic":["plastic",2],"platform":["platform",3],"platforms":["platforms",1],"please":["please",18],"point":["point",1],"points":["points",1],"policies":["policies",4],"policy":["policy",2],"pollution":["pollution",3],"pom":["Pom",22],"possible":["possible",5],"powerful":["powerful",1],"practices":["practices",1],"precise":["precise",1],"preserve":["preserve",2],"price":["price",3],"prices":["prices",5],"print":["print",3],"printed":["printed",4],"printful":["Printful",18],"prints":["prints",2],"privacy":["Privacy",7],"process":["process",1],"produced":["produced",1],"product":["product",14],"products":["products",8],"promote":["promote",1],"protect":["protect",3],"protected":["protected",2],"protection":["Protection",7],"provider":["provider",1],"published":["published",2],"publishes":["publishes",4],"pull":["pull",1],"purchase":["purchase",1],"purpose":["purpose",1],"questions":["Questions",1],"quiet":["quiet",5],"quietly":["quietly",1],"racism":["racism",1],"radicalised":["radicalised",1],"rape":["rape",1],"rather":["rather",1],"ratio":["ratio",1],"reached":["reached",1],"reaches":["reaches",2],"read":["Read",20],"reader":["reader",1],"readers":["readers",1],"reading":["reading",1],"real":["real",3],"realise":["realise",2],"reason":["reason",3],"receive":["receive",3],"received":["received",1],"recently":["recently",1],"records":["records",2],"recycled":["recycled",2],"reduce":["reduce",1],"refund":["refund",5],"refunds":["Refunds",5],"region":["region",4],"regions":["regions",1],"registered":["registered",1],"religion":["religion",1],"remain":["remain",1],"remember":["remember",2],"removal":["removal",4],"remove":["remove",1],"removing":["removing",7],"renewed":["Renewed",1],"replied":["replied",1],"reply":["reply",2],"report":["report",2],"require":["require",1],"requires":["requires",1],"rescued":["Rescued",1],"resist":["resist",2],"resistance":["resistance",2],"resource":["resource",1],"resources":["resources",1],"respect":["respect",1],"respects":["respects",1],"responsibility":["responsibility",11],"responsible":["responsible",5],"rest":["rest",1],"restore":["restore",2],"restrictions":["restrictions",1],"results":["results",14],"retro":["Retro",9],"return":["return",10],"returns":["Returns",5],"revenue":["revenue",1],"right":["right",3],"rights":["rights",17],"ruining":["ruining",1],"rule":["rule",1],"rules":["rules",3],"running":["running",1],"runs":["runs",3],"russia":["Russia",1],"safe":["safe",1],"safeguarding":["safeguarding",1],"sales":["sales",3],"same":["same",4],"save":["Save",5],"saved":["saved",2],"saw":["saw",1],"say":["say",2],"saying":["saying",2],"scale":["scale",2],"scan":["scan",1],"screen":["screen",5],"seam":["seam",1],"search":["search",7],"second":["second",3],"secure":["secure",1],"security":["security",2],"sedex":["Sedex",2],"see":["see",8],"seeing":["seeing",1],"seen":["seen",3],"sees":["sees",1],"selected":["selected",10],"sell":["sell",2],"send":["send",11],"sending":["sending",1],"sense":["sense",1],"sent":["sent",2],"serve":["serve",1],"service":["service",1],"services":["services",1],"seven":["seven",1],"sews":["sews",1],"sexism":["sexism",1],"share":["share",3],"sheep":["sheep",2],"ship":["ship",4],"shipped":["shipped",7],"shipping":["shipping",15],"ships":["ships",3],"shit":["shit",1],"shop":["Shop",12],"shopping":["shopping",1],"short":["short",1],"should":["should",3],"shoulder":["shoulder",2],"show":["show",3],"showing":["showing",1],"shown":["shown",2],"shows":["shows",5],"shut":["shut",1],"side":["side",1],"sign":["sign",1],"signal":["signal",1],"signed":["signed",1],"silently":["silently",1],"simply":["simply",1],"since":["since",6],"site":["site",1],"size":["size",27],"sleeve":["Sleeve",19],"sleeves":["sleeves",1],"slightly":["slightly",1],"slowly":["slowly",1],"small":["small",6],"snapback":["Snapback",9],"social":["social",5],"softstyle":["Softstyle",18],"solve":["solve",1],"some":["Some",4],"someone":["someone",1],"something":["something",3],"spandex":["spandex",1],"specific":["specific",2],"spot":["spot",1],"spread":["spread",1],"squarespace":["Squarespace",8],"staff":["staff",1],"stand":["stand",2],"standard":["standard",4],"standing":["Standing",1],"start":["start",3],"statement":["statement",4],"status":["status",6],"stock":["stock",1],"stop":["stop",1],"story":["story",2],"straight":["straight",2],"strap":["strap",1],"strategy":["strategy",1],"stretch":["stretch",1],"stretchfit":["stretch-fit",1],"strip":["Strip",1],"stripe":["Stripe",12],"strong":["strong",1],"structured":["Structured",10],"subject":["subject",1],"such":["such",3],"suffering":["suffering",1],"suppliers":["suppliers",2],"supply":["supply",1],"supporters":["supporters",3],"supports":["supports",1],"supposed":["supposed",1],"sure":["sure",1],"survive":["survive",1],"sustainability":["Sustainability",3],"sustainable":["sustainable",1],"sweatband":["sweatband",1],"switched":["switched",1],"symbols":["symbols",1],"syria":["Syria",1],"tables":["tables",1],"tackles":["tackles",1],"take":["take",14],"taken":["taken",2],"takes":["takes",3],"talk":["talk",1],"tap":["tap",3],"tape":["tape",7],"tapping":["tapping",2],"tax":["tax",1],"taxes":["taxes",3],"team":["team",1],"technical":["technical",1],"technology":["technology",1],"tee":["Tee",34],"telephone":["Telephone",1],"tell":["tell",4],"telling":["telling",1],"tells":["tells",1],"terms":["terms",8],"territories":["territories",1],"terrorism":["terrorism",2],"terrorist":["terrorist",1],"text":["text",2],"textiles":["textiles",1],"texts":["texts",2],"than":["than",18],"that":["that",44],"the":["the",285],"their":["their",8],"them":["them",19],"then":["Then",1],"there":["there",7],"these":["these",6],"they":["they",18],"thing":["thing",1],"things":["things",1],"think":["think",1],"this":["this",16],"thomas":["Thomas",3],"thought":["thought",1],"thousands":["thousands",1],"three":["three",1],"through":["through",14],"throughout":["throughout",3],"time":["time",9],"tiny":["tiny",1],"tip":["Tip",1],"today":["today",2],"together":["together",3],"told":["told",2],"ton":["ton",1],"tons":["tons",1],"top":["top",4],"track":["track",2],"tracking":["tracking",9],"trade":["trade",1],"trademark":["trademark",1],"transfer":["transfer",1],"transparency":["Transparency",5],"treat":["treat",1],"treating":["treating",1],"trials":["trials",1],"trucker":["Trucker",43],"trustees":["trustees",1],"try":["Try",10],"tshirt":["T-shirt",5],"tshirts":["T-shirts",16],"turn":["turn",1],"two":["two",7],"type":["type",1],"ukraine":["Ukraine",1],"under":["under",6],"unfair":["unfair",1],"unicef":["UNICEF",5],"unisex":["Unisex",68],"united":["United",3],"unlawful":["unlawful",1],"unless":["unless",3],"unsold":["unsold",2],"until":["until",5],"update":["update",1],"updated":["updated",1],"url":["URL",4],"usa":["USA",1],"use":["use",22],"used":["used",1],"using":["using",4],"usually":["usually",1],"utmost":["utmost",1],"value":["value",1],"vary":["vary",1],"vat":["VAT",1],"vendor":["Vendor",1],"venezuela":["Venezuela",1],"version":["version",1],"very":["very",1],"victims":["victims",1],"violations":["violations",1],"violence":["violence",4],"visit":["visit",9],"visited":["visited",1],"voice":["voice",1],"voluntary":["voluntary",1],"vulnerable":["vulnerable",1],"w3c":["W3C",1],"wage":["wage",1],"wait":["wait",1],"waived":["waived",1],"wake":["wake",1],"walk":["walk",1],"want":["want",8],"wanted":["wanted",1],"wants":["wants",2],"war":["war",4],"wars":["wars",2],"was":["was",7],"wash":["wash",1],"wasteful":["wasteful",1],"watch":["Watch",5],"water":["water",1],"way":["way",8],"wcag":["WCAG",3],"wealthy":["wealthy",1],"wear":["wear",3],"weather":["weather",1],"web":["Web",4],"website":["website",16],"weekdays":["weekdays",1],"weekends":["weekends",3],"weeks":["weeks",1],"welcome":["welcome",1],"well":["well",1],"were":["were",3],"what":["what",28],"whatever":["Whatever",1],"wheel":["wheel",2],"when":["When",21],"where":["where",18],"wherever":["wherever",2],"whether":["whether",1],"which":["which",10],"while":["while",2],"white":["White",81],"who":["Who",11],"whoever":["whoever",1],"whole":["whole",1],"why":["Why",12],"wide":["Wide",1],"width":["width",29],"wild":["wild",1],"will":["will",17],"window":["window",164],"with":["with",36],"withdraw":["withdraw",1],"within":["within",4],"without":["without",5],"woke":["woke",1],"women":["Women",9],"work":["work",12],"worked":["worked",3],"worker":["worker",1],"working":["working",5],"works":["works",9],"world":["world",20],"worldwide":["worldwide",1],"worth":["worth",1],"would":["would",4],"wrap":["WRAP",3],"write":["Write",1],"written":["written",2],"wrong":["wrong",3],"wwf":["WWF",6],"year":["year",6],"years":["years",2],"yes":["Yes",2],"you":["you",161],"young":["young",2],"your":["your",104],"yourself":["yourself",6],"yupoong":["Yupoong",12],"zipped":["Zipped",25],"zoom":["zoom",1]}, svOrig = null;
  var svNorm = function (w) { return w.normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase().replace(/[^a-z0-9]/g, ''); };
  var svDist = function (a, b, max) {
    if (Math.abs(a.length - b.length) > max) return max + 1;
    var d = [], i, j;
    for (i = 0; i <= a.length; i++) { d[i] = [i]; }
    for (j = 0; j <= b.length; j++) d[0][j] = j;
    for (i = 1; i <= a.length; i++) {
      var low = max + 1;
      for (j = 1; j <= b.length; j++) {
        var c = a[i - 1] === b[j - 1] ? 0 : 1;
        d[i][j] = Math.min(d[i - 1][j] + 1, d[i][j - 1] + 1, d[i - 1][j - 1] + c);
        if (i > 1 && j > 1 && a[i - 1] === b[j - 2] && a[i - 2] === b[j - 1]) d[i][j] = Math.min(d[i][j], d[i - 2][j - 2] + 1);
        if (d[i][j] < low) low = d[i][j];
      }
      if (low > max) return max + 1;
    }
    return d[a.length][b.length];
  };
  var svWord = function (tok) {
    var k = svNorm(tok);
    if (k.length < 3) return tok;
    if (SV[k]) return SV[k][0].toLowerCase() === tok.toLowerCase() ? tok : SV[k][0];
    var keys = Object.keys(SV), i;
    for (i = 0; i < keys.length; i++) if (keys[i].indexOf(k) === 0) return tok;
    var max = k.length <= 4 ? 1 : 2, best = null, bd = max + 1;
    for (i = 0; i < keys.length; i++) {
      var dd = svDist(k, keys[i], max);
      if (dd > max) continue;
      if (!best || dd < bd || (dd === bd && ((keys[i][0] === k[0]) - (best[0] === k[0]) || SV[keys[i]][1] - SV[best][1]) > 0)) { best = keys[i]; bd = dd; }
    }
    return best ? SV[best][0] : tok;
  };
  var svFix = function (q) {
    var t = q.trim().split(/\s+/).filter(Boolean), out = [], i;
    for (i = 0; i < t.length; i++) {
      if (i + 1 < t.length && SV[svNorm(t[i] + t[i + 1])] && !(SV[svNorm(t[i])] && SV[svNorm(t[i + 1])])) { out.push(SV[svNorm(t[i] + t[i + 1])][0]); i++; continue; }
      out.push(svWord(t[i]));
    }
    return out.join(' ');
  };
  document.addEventListener('submit', function (e) {
    var f = e.target, inp = f && f.matches && f.matches('form[action="/search"]:not(.sqs-search-page-input form)') && f.querySelector('input[name="q"]');
    if (!inp) return;
    var orig = inp.value.trim(), fixed = svFix(orig);
    if (!orig || fixed === orig) return;
    inp.value = fixed;
    var h = f.querySelector('input[name="orig"]') || f.appendChild(Object.assign(document.createElement('input'), { type: 'hidden', name: 'orig' }));
    h.value = orig;
  }, true);
  document.addEventListener('keydown', function (e) {
    var t = e.target;
    if (!((e.key === 'Enter' || e.keyCode === 13) && t && t.matches && t.matches('.sqs-search-page-input input'))) return;
    var orig = t.value.trim(), fixed = svFix(orig);
    svOrig = orig && fixed !== orig ? { orig: orig, fixed: fixed } : null;
    if (svOrig) t.value = fixed;
  }, true);
  (function () {
    if (location.pathname !== '/search') return;
    var p = new URLSearchParams(location.search), q = (p.get('q') || '').trim(), o = (p.get('orig') || '').trim();
    if (o) { svOrig = { orig: o, fixed: q }; return; }
    if (!q || p.get('raw')) return;
    var fixed = svFix(q);
    if (fixed !== q) location.replace('/search?q=' + encodeURIComponent(fixed) + '&orig=' + encodeURIComponent(q));
  })();
```

### 2.22 Søgefelterne: tastaturet lukker ved Enter

Telefonens tastatur lukker, når der trykkes Enter i et søgefelt, så kunden kan se resultaterne. Det gælder søgefeltet i sidehovedet, på 404-siden og på søgesiden.

```
  document.addEventListener('keydown', function (e) {
    var t = e.target;
    if ((e.key === 'Enter' || e.keyCode === 13) && t && t.matches && t.matches('input[type="search"], .sqs-search-page-input input')) setTimeout(function () { t.blur(); }, 0);
  }, true);
```

### 2.23 Forsidens topbillede (hero): billedskift og pauseknap

Topbilledet skifter mellem par af billeder: et grumt sort-hvidt billede af uretfærdighed og et glad billede, der toner frem ovenpå, med hvert sit ord i boksen. Hvert par vises i fire sekunder, og alt-teksten skifter med billedet. Pauseknappen nederst til højre stopper skiftet (WCAG 2.2.2).

```
  function hero() {
    var el = document.querySelector('.idf-hero');
    if (!el || el.dataset.run || !el.animate || matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    el.dataset.run = '1';
    var CDN = 'https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/', A = {"war-happy":"ad6bdf8f-6c10-415d-a0d4-ad8116ea87eb/war-happy.jpg","war-black-white":"46149d6d-ec0c-49f8-831b-d54f1bee7f84/war-black-white.jpg","terrorism-happy":"9c9338e4-1b80-4317-b03f-38bcf2c4e5f2/terrorism-happy.jpg","sexism-happy":"db2ae952-5b43-4f96-80a5-15f7778b9bba/sexism-happy.jpg","sexism-black-white":"816105af-26f4-447e-8985-5a9a8de6d62f/sexism-black-white.jpg","terrorism-black-white":"46b868ad-7e95-4e24-8648-d96325c9262a/terrorism-black-white.jpg","pollution-black-white":"4aa71896-f13b-4d12-b598-7159af9259aa/pollution-black-white.jpg","pollution-happy":"e9fbfa62-235f-417c-b50e-d9428bcc61ae/pollution-happy.jpg","racism-black-white":"06be3059-5c92-496b-8166-d35767ba3056/racism-black-white.jpg","violence-black-white":"9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg","violence-happy":"f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg","racism-happy":"653e7c35-7aa2-42d5-84f1-4d09913e8123/racism-happy.jpg","rape-happy":"f9c01435-02c0-4542-ab87-f3dc7023ace3/rape-happy.jpg","corruption-black-white":"8c0e4333-cb11-45e5-8fa1-2640b0e53846/corruption-black-white.jpg","genocide-black-white":"bca4afaa-a99f-47ff-9597-b5e1c261a62d/genocide-black-white.jpg","genocide-happy":"79d4d904-a1ab-4945-bc75-b5ad829b4303/genocide-happy.jpg","corruption-happy":"5c5e5718-f8fd-4296-a284-8512ef77efd8/corruption-happy.jpg","rape-black-white":"6ce4f891-6b9d-4816-b71f-fc30d9a4b561/rape-black-white.jpg","child-labour-happy":"905d14f1-7a2c-4e57-a464-348e00a3e671/child-labour-happy.jpg","animal-cruelty-black-white":"2c41a8c4-f3ee-472e-bdbb-3161ca384008/animal-cruelty-black-white.jpg","child-labour-black-white":"a0eb2d10-3f96-4b51-822b-16a29e51adad/child-labour-black-white.jpg","bullying-happy":"3cf4cd7f-2506-4158-8e1a-6f9a1038004f/bullying-happy.jpg","animal-cruelty-happy":"ef7773a2-ae83-4cfb-a1d1-023776649395/animal-cruelty-happy.jpg","bullying-black-white":"30871b9d-3d7f-437d-a048-b2070b608351/bullying-black-white.jpg"}, ALT = {"violence-black-white":"Black and white photo of a young man pressed against a brick wall, grabbed by the collar while someone raises a fist at him","violence-happy":"Black and white photo of a group of people laughing and taking a selfie together on a rooftop","war-black-white":"Black and white photo of a man sitting on rubble, looking out over destroyed buildings","war-happy":"Black and white photo of three people silhouetted against a cloudy sky by the sea, reaching their arms up","animal-cruelty-black-white":"Black and white photo of an elephant's foot chained at the ankle","animal-cruelty-happy":"Black and white photo of an elephant with its trunk raised, standing among trees in the sunlight","bullying-black-white":"Black and white photo of children in a school corridor laughing and pointing at a boy who is held down on the floor","bullying-happy":"Black and white photo of three boys pulling excited faces at the camera","child-labour-black-white":"Black and white photo of a boy digging the ground in the rain with a hand tool while a younger child sits in front of him","child-labour-happy":"Black and white photo of smiling children in school uniforms playing in a playground","corruption-black-white":"Black and white photo of two people at a table, one passing a folded note to the other under the table","corruption-happy":"Black and white photo of a man holding up his hand and turning his face away in refusal","genocide-black-white":"Black and white photo of rows of stacked human skulls","genocide-happy":"Black and white photo of a group of people lying head to head on the grass, laughing","pollution-black-white":"Black and white photo of factory chimneys sending thick smoke into the sky","pollution-happy":"Black and white photo of trees reflected in a calm lake under a clear sky","racism-black-white":"Black and white photo of a young man sitting alone on outdoor steps while a group behind him talks and laughs","racism-happy":"Black and white photo of a group of young people smiling together in a selfie","rape-black-white":"Black and white photo of a woman in the dark covering her face with her hand, a cord tied around her wrist","rape-happy":"Black and white photo of a smiling woman in a hat sitting on a forest path with both arms raised","sexism-black-white":"Black and white photo of a man shouting and pointing at a woman who holds her head in her hand","sexism-happy":"Black and white photo of a smiling woman and man standing side by side, his hand on her shoulder","terrorism-black-white":"Black and white photo of a huge explosion with fire and dark smoke","terrorism-happy":"Black and white photo of a quiet tree-lined footpath in a city on a sunny day"};
    var P = [['violence','harmony'],['war','peace'],['animal-cruelty','animal welfare'],['bullying','kindness'],['child-labour','childhood'],['corruption','integrity'],['genocide','humanity'],['pollution','clean planet'],['racism','unity'],['rape','consent'],['sexism','equality'],['terrorism','diplomacy']];
    var base = el.querySelector('.idf-hero__img--base'), top = el.querySelector('.idf-hero__img--top'),
        good = el.querySelector('.idf-hero__good'), tag = el.querySelector('.idf-hero__tag'), btn = el.querySelector('.idf-hero__pause');
    var ALONE = 1000, FADE = 2000, GOOD = 1000;
    var stopped = false, anim = null, words = null;
    function paused() { return stopped; }
    function sync() {
      [anim, words].forEach(function (a) { if (a) { if (paused()) a.pause(); else a.play(); } });
    }
    var Y = { 'war-happy': 0, 'animal-cruelty-black-white': 70, 'animal-cruelty-happy': 80, 'bullying-black-white': 60, 'bullying-happy': 30,
      'child-labour-black-white': 0, 'corruption-black-white': 30, 'genocide-black-white': 90, 'genocide-happy': 50,
      'racism-black-white': 10, 'racism-happy': 30, 'sexism-black-white': 30, 'sexism-happy': 10, 'terrorism-black-white': 70 };
    function url(n, w) { return CDN + A[n] + '?format=' + w + 'w'; }
    function set(img, n) {
      img.style.objectPosition = '50% ' + (Y[n] == null ? 50 : Y[n]) + '%';
      img.srcset = [500, 750, 1000, 1500, 2500].map(function (w) { return url(n, w) + ' ' + w + 'w'; }).join(', ');
      img.src = url(n, 1000);
      if (ALT[n]) img.alt = ALT[n];
      return img.decode ? img.decode().catch(function () {}) : Promise.resolve();
    }
    function hold(ms) {
      return new Promise(function (res) {
        var last = performance.now(), left = ms;
        (function tick(now) {
          if (!paused()) left -= now - last;
          last = now;
          if (left <= 0) res(); else requestAnimationFrame(tick);
        })(last);
      });
    }
    function pre(n) {
      var im = new Image();
      im.sizes = '100vw';
      im.srcset = [500, 750, 1000, 1500, 2500].map(function (w) { return url(n, w) + ' ' + w + 'w'; }).join(', ');
      im.src = url(n, 1000);
      return im.decode ? im.decode().catch(function () {}) : Promise.resolve();
    }
    function run(node, frames, ms) {
      anim = node.animate(frames, { duration: ms, easing: 'linear', fill: 'forwards' });
      sync();
      return anim.finished.then(function () { node.style.opacity = frames[frames.length - 1].opacity; anim.cancel(); anim = null; });
    }
    btn.removeAttribute('aria-pressed');
    btn.setAttribute('aria-label', 'Pause image rotation');
    btn.innerHTML = '<span class="idf-hero__ico"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M520-200v-560h240v560H520Zm-320 0v-560h240v560H200Zm400-80h80v-400h-80v400Zm-320 0h80v-400h-80v400Zm0-400v400-400Zm320 0v400-400Z"/></svg></span><span class="idf-hero__ico" hidden><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M320-200v-560l440 280-440 280Zm80-280Zm0 134 210-134-210-134v268Z"/></svg></span>';
    var ico = btn.querySelectorAll('.idf-hero__ico');
    function toggle() {
      stopped = !stopped; sync();
      ico[0].hidden = stopped; ico[1].hidden = !stopped;
      btn.setAttribute('aria-label', stopped ? 'Play image rotation' : 'Pause image rotation');
    }
    btn.hidden = false;
    btn.addEventListener('click', toggle);
    good.style.opacity = 0;
    tag.textContent = P[0][0].replace('-', ' ');
    var i = 0;
    (async function loop() {
      for (;;) {
        var p = P[i], n = P[(i + 1) % P.length];
        var next = Promise.all([pre(n[0] + '-black-white'), pre(n[0] + '-happy')]);
        await hold(ALONE);
        var fade = run(good, [{ opacity: 0 }, { opacity: 1 }], FADE);
        function tagFade(from, to) {
          var a = tag.animate([{ filter: 'opacity(' + from + ')' }, { filter: 'opacity(' + to + ')' }], { duration: FADE / 2, easing: 'linear', fill: 'forwards' });
          words = a; if (paused()) a.pause();
          return a.finished.then(function () { tag.style.filter = 'opacity(' + to + ')'; a.cancel(); words = null; });
        }
        tag.innerHTML = '<span style="visibility:hidden">' + p[0].replace('-', ' ') + '</span>';
        await tagFade(1, 0);
        tag.textContent = p[1];
        await tagFade(0, 1);
        tag.style.filter = '';
        await fade;
        await Promise.all([hold(GOOD), next.then(function () { return set(base, n[0] + '-black-white'); })]);
        good.style.opacity = 0;
        tag.textContent = n[0].replace('-', ' ');
        await set(top, n[0] + '-happy');
        i = (i + 1) % P.length;
      }
    })();
  }
```

### 2.24 Shoppen: kollektionsbokse og produkternes rækkefølge

Sætter de to kollektionsbokse øverst i shoppen og sorterer produkterne: T-shirts, Caps, Beanies og Hoodies, og inden for hver type GraphiD før EmbroiD. På kollektionssiderne deles produkterne i sektioner efter type. På mobil vises otte produkter ad gangen med en LOAD MORE-knap.

```
  var SHOP_C = {"embroid":{"name":"EmbroiD","title":"The quiet collection","html":"<span class=\"idf-coll__bar\"><span class=\"idf-coll__h\" aria-hidden=\"true\"><span>The</span> <span class=\"idf-coll__logo\"><svg aria-hidden=\"true\" focusable=\"false\" viewBox=\"0 -23.9 6489.4 1242.8\"><g fill=\"#ffffff\"><path d=\"M0.0 0.0L0.0 1195.0L778.4 1195.0L778.4 990.1L225.3 990.1L225.3 694.8L720.4 694.8L720.4 489.9L225.3 489.9L225.3 204.8L768.2 204.8L768.2 0.0L0.0 0.0Z\"/><path d=\"M907.5 348.2L907.5 1195.0L1122.6 1195.0L1122.6 694.8Q1122.6 607.7 1162.7 560.7Q1202.8 513.8 1276.2 513.8Q1341.1 513.8 1376.9 548.8Q1412.8 583.8 1412.8 653.8L1412.8 1195.0L1627.9 1195.0L1627.9 694.8Q1627.9 607.7 1668.0 560.7Q1708.1 513.8 1781.5 513.8Q1846.4 513.8 1882.3 548.8Q1918.1 583.8 1918.1 653.8L1918.1 1195.0L2133.2 1195.0L2133.2 638.4Q2133.2 536.0 2094.8 468.6Q2056.4 401.1 1992.4 367.8Q1928.4 334.6 1849.8 334.6Q1752.5 334.6 1699.6 370.4Q1646.7 406.3 1617.7 460.9L1586.9 460.9Q1557.9 404.5 1503.3 369.5Q1448.6 334.6 1358.2 334.6Q1274.5 334.6 1223.3 366.1Q1172.1 397.7 1149.9 440.4L1119.2 440.4L1119.2 348.2L907.5 348.2Z\"/><path d=\"M2595.2 1179.6Q2656.6 1218.9 2771.0 1218.9Q2873.4 1218.9 2960.5 1168.5Q3047.6 1118.1 3100.5 1020.8Q3153.4 923.5 3153.4 785.2L3153.4 757.9Q3153.4 619.6 3100.5 522.3Q3047.6 425.0 2960.5 374.7Q2873.4 324.3 2771.0 324.3Q2694.2 324.3 2642.1 342.2Q2590.0 360.2 2558.5 387.5Q2526.9 414.8 2508.1 445.5L2477.4 445.5L2477.4 0.0L2262.3 0.0L2262.3 1195.0L2474.0 1195.0L2474.0 1092.5L2504.7 1092.5Q2533.7 1140.3 2595.2 1179.6ZM2871.7 967.0Q2805.1 1031.1 2706.1 1031.1Q2607.1 1031.1 2540.5 967.0Q2474.0 903.0 2474.0 780.1L2474.0 763.0Q2474.0 640.1 2540.5 576.1Q2607.1 512.1 2706.1 512.1Q2806.9 512.1 2872.6 576.1Q2938.3 640.1 2938.3 763.0L2938.3 780.1Q2938.3 903.0 2871.7 967.0Z\"/><path d=\"M3282.5 348.2L3282.5 1195.0L3497.6 1195.0L3497.6 713.5Q3497.6 623.1 3550.5 579.5Q3603.4 536.0 3685.4 536.0L3791.2 536.0L3791.2 344.8L3688.8 344.8Q3630.7 344.8 3587.2 368.7Q3543.7 392.6 3524.9 443.8L3494.2 443.8L3494.2 348.2L3282.5 348.2Z\"/><path d=\"M4137.1 1167.6Q4237.8 1218.9 4364.1 1218.9Q4490.5 1218.9 4591.2 1167.6Q4691.9 1116.4 4749.9 1019.1Q4808.0 921.8 4808.0 785.2L4808.0 757.9Q4808.0 621.4 4749.9 524.0Q4691.9 426.7 4591.2 375.5Q4490.5 324.3 4364.1 324.3Q4237.8 324.3 4137.1 375.5Q4036.4 426.7 3978.3 524.0Q3920.3 621.4 3920.3 757.9L3920.3 785.2Q3920.3 921.8 3978.3 1019.1Q4036.4 1116.4 4137.1 1167.6ZM4528.0 963.6Q4463.1 1027.7 4364.1 1027.7Q4265.1 1027.7 4200.2 963.6Q4135.4 899.6 4135.4 780.1L4135.4 763.0Q4135.4 643.5 4200.2 579.5Q4265.1 515.5 4364.1 515.5Q4464.9 515.5 4528.9 579.5Q4592.9 643.5 4592.9 763.0L4592.9 780.1Q4592.9 899.6 4528.0 963.6Z\"/><path d=\"M4977.2 211.6Q5017.3 249.2 5075.3 249.2Q5135.1 249.2 5174.4 211.6Q5213.6 174.1 5213.6 112.6Q5213.6 51.2 5174.4 13.6Q5135.1 -23.9 5075.3 -23.9Q5017.3 -23.9 4977.2 13.6Q4937.1 51.2 4937.1 112.6Q4937.1 174.1 4977.2 211.6ZM4967.8 348.2L4967.8 1195.0L5182.9 1195.0L5182.9 348.2L4967.8 348.2Z\"/><g transform=\"translate(4851.4 0)\"><path d=\"M 1005.5,1187.1 C 1025.9,1194.5 1022.0,1194.7 758.8,1194.8 L 491.3,1195.0 L 491.3,0.0 L 799.1,0.0 C 1088.6,0.0 1107.0,0.4 1109.0,7.3 C 1118.4,39.2 1187.7,338.7 1195.1,378.9 C 1201.4,413.7 1201.6,463.7 1195.5,485.5 C 1192.9,494.9 1183.3,511.1 1174.2,521.5 C 1140.7,559.5 1094.2,568.5 1047.1,546.0 C 1018.9,532.7 984.6,498.9 970.1,470.6 C 958.4,447.6 941.8,382.6 938.6,346.5 C 936.6,324.4 936.1,315.0 931.8,312.5 C 928.6,310.8 923.4,312.5 914.3,315.7 C 913.2,316.1 912.2,316.5 911.1,316.8 C 898.9,321.1 881.7,324.6 872.9,324.7 C 855.9,324.8 808.7,307.8 790.4,295.1 C 784.3,290.8 778.5,287.3 777.4,287.3 C 776.3,287.3 774.4,327.1 773.2,375.8 C 771.5,446.6 768.9,475.1 760.5,518.4 C 722.4,715.4 653.7,914.9 574.2,1059.8 C 564.8,1076.9 559.0,1090.9 561.4,1090.9 C 567.9,1090.9 620.2,1031.0 641.6,998.9 C 692.9,922.1 741.7,796.6 771.9,664.1 C 775.5,648.1 782.9,618.4 788.3,598.1 L 798.0,561.1 L 808.8,579.7 C 823.0,603.9 860.4,641.6 888.9,660.5 C 902.1,669.3 910.5,677.6 908.9,680.3 C 907.4,682.8 900.8,692.9 894.2,702.6 C 874.7,731.4 869.1,751.8 868.9,795.3 C 868.7,842.7 878.3,871.8 903.4,900.3 L 919.7,918.9 L 903.0,935.1 C 893.9,944.1 881.3,961.7 875.2,974.3 C 859.9,1005.4 859.3,1053.3 873.8,1085.4 C 891.6,1125.2 942.0,1164.1 1005.5,1187.1 Z\"/><path d=\"M 1570.5,949.1 C 1562.0,951.5 1552.3,953.2 1548.8,953.0 C 1545.3,952.7 1503.2,949.1 1455.1,944.9 C 1407.0,940.7 1311.5,932.4 1242.8,926.5 C 949.5,901.1 959.7,902.7 933.9,877.8 C 884.3,829.8 894.2,726.1 951.1,696.5 C 954.6,694.7 957.3,693.1 960.1,691.8 C 978.2,683.1 1001.0,684.3 1267.5,698.8 C 1284.0,699.7 1301.4,700.6 1319.8,701.6 C 1387.4,705.3 1476.5,709.7 1517.9,711.4 C 1581.6,714.1 1595.3,715.8 1607.4,722.8 C 1629.3,735.4 1636.2,753.4 1636.2,797.3 C 1635.9,891.9 1616.7,936.3 1570.5,949.1 Z\"/><path d=\"M 1617.2,668.1 C 1606.2,675.3 1557.0,675.9 1457.2,670.0 C 1426.3,668.1 1317.6,662.7 1215.7,657.9 C 1113.8,653.0 1013.7,646.2 993.3,642.8 C 932.6,632.6 888.9,611.0 856.6,575.1 C 835.5,551.8 824.8,529.1 817.9,492.9 C 812.7,465.9 812.8,455.2 818.3,407.1 C 821.9,376.8 825.3,351.6 826.0,350.9 C 826.6,350.3 837.1,351.6 849.2,353.9 C 861.4,356.2 880.6,358.1 892.1,358.1 L 912.9,358.1 L 910.4,380.0 C 902.3,448.9 956.1,538.5 1025.1,570.8 C 1053.3,584.0 1058.3,585.0 1097.1,585.0 C 1134.0,584.9 1141.1,583.7 1159.8,573.8 C 1198.9,553.3 1225.0,515.6 1234.0,466.8 L 1239.1,439.3 L 1431.3,438.2 L 1623.5,437.1 L 1630.9,448.4 C 1637.4,458.3 1638.3,470.3 1638.3,547.4 C 1638.3,641.5 1635.8,655.9 1617.2,668.1 Z\"/><path d=\"M 1364.4,1184.2 C 1335.2,1190.3 1249.6,1192.4 1213.6,1188.0 C 1053.8,1168.4 957.0,1138.8 922.8,1098.8 C 879.6,1048.4 891.1,977.0 947.1,948.3 C 968.5,937.4 979.8,937.6 1147.0,953.6 C 1229.7,961.5 1419.1,978.7 1485.5,984.4 C 1557.7,990.6 1571.5,995.0 1576.2,1013.4 C 1580.5,1030.8 1558.7,1069.2 1526.2,1101.3 C 1481.0,1146.0 1434.8,1169.7 1364.4,1184.2 Z\"/><path d=\"M 1614.1,315.7 C 1604.5,324.7 1603.6,324.8 1424.7,324.8 L 1245.0,324.8 L 1232.3,313.3 C 1221.3,303.4 1218.2,295.4 1209.1,254.0 C 1203.4,227.7 1194.1,186.4 1188.6,162.4 C 1173.3,96.4 1162.3,45.5 1159.5,27.8 C 1158.1,19.1 1155.8,9.0 1154.5,5.4 C 1152.2,-0.2 1161.3,-0.7 1239.0,1.2 C 1336.6,3.8 1369.8,9.2 1421.1,31.2 C 1504.9,67.1 1559.6,117.4 1597.8,193.6 C 1625.1,248.1 1631.9,299.0 1614.1,315.7 Z\"/></g></g></svg></span></span><span class=\"idf-coll__sub\" aria-hidden=\"true\">Collection (quiet)</span><span class=\"idf-sr\">The EmbroiD collection</span></span>"},"graphid":{"name":"GraphiD","title":"The loud collection","html":"<span class=\"idf-coll__bar\"><span class=\"idf-coll__h\" aria-hidden=\"true\"><span>The</span> <span class=\"idf-coll__logo\"><svg aria-hidden=\"true\" focusable=\"false\" viewBox=\"0 -23.9 6243.6 1560.3\"><g fill=\"#ffffff\"><path d=\"M217.6 1163.4Q317.5 1218.9 440.4 1218.9Q532.6 1218.9 585.5 1196.7Q638.4 1174.5 664.9 1142.0Q691.3 1109.6 703.3 1080.6L734.0 1080.6L734.0 1195.0L942.3 1195.0L942.3 583.8L437.0 583.8L437.0 775.0L720.4 775.0L720.4 792.1Q720.4 891.1 664.0 956.0Q607.7 1020.8 484.8 1020.8Q361.9 1020.8 293.6 944.9Q225.3 868.9 225.3 744.3L225.3 450.6Q225.3 324.3 293.6 250.9Q361.9 177.5 481.4 177.5Q561.6 177.5 614.5 207.4Q667.4 237.2 693.9 288.5Q720.4 339.7 720.4 402.8L720.4 416.5L942.3 416.5L942.3 409.7Q942.3 209.9 821.9 93.0Q701.6 -23.9 481.4 -23.9Q259.4 -23.9 129.7 99.8Q0.0 223.6 0.0 454.1L0.0 740.9Q0.0 894.5 58.8 1001.2Q117.7 1107.9 217.6 1163.4Z\"/><path d=\"M1071.4 348.2L1071.4 1195.0L1286.5 1195.0L1286.5 713.5Q1286.5 623.1 1339.4 579.5Q1392.3 536.0 1474.3 536.0L1580.1 536.0L1580.1 344.8L1477.7 344.8Q1419.6 344.8 1376.1 368.7Q1332.6 392.6 1313.8 443.8L1283.0 443.8L1283.0 348.2L1071.4 348.2Z\"/><path d=\"M1864.5 1187.3Q1936.2 1218.9 2026.7 1218.9Q2115.5 1218.9 2166.7 1193.2Q2217.9 1167.6 2241.8 1134.3Q2265.7 1101.1 2272.5 1080.6L2305.0 1080.6L2305.0 1082.3Q2305.0 1133.5 2345.9 1164.2Q2386.9 1195.0 2450.1 1195.0L2593.5 1195.0L2593.5 1017.4L2525.2 1017.4Q2477.4 1017.4 2477.4 966.2L2477.4 650.4Q2477.4 491.6 2380.1 408.0Q2282.8 324.3 2115.5 324.3Q2006.2 324.3 1930.2 357.6Q1854.3 390.9 1809.0 444.7Q1763.8 498.4 1743.3 563.3L1941.3 629.9Q1953.3 571.8 1992.5 535.1Q2031.8 498.4 2112.0 498.4Q2194.0 498.4 2231.5 536.8Q2269.1 575.3 2269.1 635.0L2269.1 682.8L2036.9 682.8Q1941.3 682.8 1867.1 712.7Q1792.8 742.6 1751.0 801.5Q1709.2 860.4 1709.2 947.4Q1709.2 1034.5 1751.0 1095.1Q1792.8 1155.7 1864.5 1187.3ZM2211.9 994.4Q2154.7 1044.7 2064.2 1044.7Q1996.0 1044.7 1960.1 1015.7Q1924.3 986.7 1924.3 940.6Q1924.3 894.5 1958.4 868.9Q1992.5 843.3 2052.3 843.3L2269.1 843.3L2269.1 860.4Q2269.1 944.0 2211.9 994.4Z\"/><path d=\"M2722.5 348.2L2722.5 1536.4L2937.6 1536.4L2937.6 1097.6L2968.4 1097.6Q2987.1 1126.7 3018.7 1154.8Q3050.3 1183.0 3102.4 1200.9Q3154.4 1218.9 3231.3 1218.9Q3333.7 1218.9 3420.8 1168.5Q3507.8 1118.1 3560.7 1020.8Q3613.7 923.5 3613.7 785.2L3613.7 757.9Q3613.7 619.6 3560.7 522.3Q3507.8 425.0 3420.8 374.7Q3333.7 324.3 3231.3 324.3Q3116.9 324.3 3055.4 362.7Q2994.0 401.1 2964.9 450.6L2934.2 450.6L2934.2 348.2L2722.5 348.2ZM3332.8 967.0Q3267.1 1031.1 3166.4 1031.1Q3067.4 1031.1 3000.8 967.0Q2934.2 903.0 2934.2 780.1L2934.2 763.0Q2934.2 640.1 3000.8 576.1Q3067.4 512.1 3166.4 512.1Q3265.4 512.1 3332.0 576.1Q3398.6 640.1 3398.6 763.0L3398.6 780.1Q3398.6 903.0 3332.8 967.0Z\"/><path d=\"M3742.7 0.0L3742.7 1195.0L3957.8 1195.0L3957.8 764.8Q3957.8 647.0 4012.5 581.2Q4067.1 515.5 4166.1 515.5Q4253.2 515.5 4300.1 563.3Q4347.1 611.1 4347.1 706.7L4347.1 1195.0L4562.2 1195.0L4562.2 689.6Q4562.2 583.8 4521.2 504.4Q4480.2 425.0 4406.0 379.8Q4331.7 334.6 4232.7 334.6Q4157.6 334.6 4108.9 352.5Q4060.3 370.4 4031.2 397.7Q4002.2 425.0 3988.6 452.3L3957.8 452.3L3957.8 0.0L3742.7 0.0Z\"/><path d=\"M4731.4 211.6Q4771.5 249.2 4829.5 249.2Q4889.3 249.2 4928.5 211.6Q4967.8 174.1 4967.8 112.6Q4967.8 51.2 4928.5 13.6Q4889.3 -23.9 4829.5 -23.9Q4771.5 -23.9 4731.4 13.6Q4691.2 51.2 4691.2 112.6Q4691.2 174.1 4731.4 211.6ZM4722.0 348.2L4722.0 1195.0L4937.1 1195.0L4937.1 348.2L4722.0 348.2Z\"/><g transform=\"translate(4605.6 0)\"><path d=\"M 1005.5,1187.1 C 1025.9,1194.5 1022.0,1194.7 758.8,1194.8 L 491.3,1195.0 L 491.3,0.0 L 799.1,0.0 C 1088.6,0.0 1107.0,0.4 1109.0,7.3 C 1118.4,39.2 1187.7,338.7 1195.1,378.9 C 1201.4,413.7 1201.6,463.7 1195.5,485.5 C 1192.9,494.9 1183.3,511.1 1174.2,521.5 C 1140.7,559.5 1094.2,568.5 1047.1,546.0 C 1018.9,532.7 984.6,498.9 970.1,470.6 C 958.4,447.6 941.8,382.6 938.6,346.5 C 936.6,324.4 936.1,315.0 931.8,312.5 C 928.6,310.8 923.4,312.5 914.3,315.7 C 913.2,316.1 912.2,316.5 911.1,316.8 C 898.9,321.1 881.7,324.6 872.9,324.7 C 855.9,324.8 808.7,307.8 790.4,295.1 C 784.3,290.8 778.5,287.3 777.4,287.3 C 776.3,287.3 774.4,327.1 773.2,375.8 C 771.5,446.6 768.9,475.1 760.5,518.4 C 722.4,715.4 653.7,914.9 574.2,1059.8 C 564.8,1076.9 559.0,1090.9 561.4,1090.9 C 567.9,1090.9 620.2,1031.0 641.6,998.9 C 692.9,922.1 741.7,796.6 771.9,664.1 C 775.5,648.1 782.9,618.4 788.3,598.1 L 798.0,561.1 L 808.8,579.7 C 823.0,603.9 860.4,641.6 888.9,660.5 C 902.1,669.3 910.5,677.6 908.9,680.3 C 907.4,682.8 900.8,692.9 894.2,702.6 C 874.7,731.4 869.1,751.8 868.9,795.3 C 868.7,842.7 878.3,871.8 903.4,900.3 L 919.7,918.9 L 903.0,935.1 C 893.9,944.1 881.3,961.7 875.2,974.3 C 859.9,1005.4 859.3,1053.3 873.8,1085.4 C 891.6,1125.2 942.0,1164.1 1005.5,1187.1 Z\"/><path d=\"M 1570.5,949.1 C 1562.0,951.5 1552.3,953.2 1548.8,953.0 C 1545.3,952.7 1503.2,949.1 1455.1,944.9 C 1407.0,940.7 1311.5,932.4 1242.8,926.5 C 949.5,901.1 959.7,902.7 933.9,877.8 C 884.3,829.8 894.2,726.1 951.1,696.5 C 954.6,694.7 957.3,693.1 960.1,691.8 C 978.2,683.1 1001.0,684.3 1267.5,698.8 C 1284.0,699.7 1301.4,700.6 1319.8,701.6 C 1387.4,705.3 1476.5,709.7 1517.9,711.4 C 1581.6,714.1 1595.3,715.8 1607.4,722.8 C 1629.3,735.4 1636.2,753.4 1636.2,797.3 C 1635.9,891.9 1616.7,936.3 1570.5,949.1 Z\"/><path d=\"M 1617.2,668.1 C 1606.2,675.3 1557.0,675.9 1457.2,670.0 C 1426.3,668.1 1317.6,662.7 1215.7,657.9 C 1113.8,653.0 1013.7,646.2 993.3,642.8 C 932.6,632.6 888.9,611.0 856.6,575.1 C 835.5,551.8 824.8,529.1 817.9,492.9 C 812.7,465.9 812.8,455.2 818.3,407.1 C 821.9,376.8 825.3,351.6 826.0,350.9 C 826.6,350.3 837.1,351.6 849.2,353.9 C 861.4,356.2 880.6,358.1 892.1,358.1 L 912.9,358.1 L 910.4,380.0 C 902.3,448.9 956.1,538.5 1025.1,570.8 C 1053.3,584.0 1058.3,585.0 1097.1,585.0 C 1134.0,584.9 1141.1,583.7 1159.8,573.8 C 1198.9,553.3 1225.0,515.6 1234.0,466.8 L 1239.1,439.3 L 1431.3,438.2 L 1623.5,437.1 L 1630.9,448.4 C 1637.4,458.3 1638.3,470.3 1638.3,547.4 C 1638.3,641.5 1635.8,655.9 1617.2,668.1 Z\"/><path d=\"M 1364.4,1184.2 C 1335.2,1190.3 1249.6,1192.4 1213.6,1188.0 C 1053.8,1168.4 957.0,1138.8 922.8,1098.8 C 879.6,1048.4 891.1,977.0 947.1,948.3 C 968.5,937.4 979.8,937.6 1147.0,953.6 C 1229.7,961.5 1419.1,978.7 1485.5,984.4 C 1557.7,990.6 1571.5,995.0 1576.2,1013.4 C 1580.5,1030.8 1558.7,1069.2 1526.2,1101.3 C 1481.0,1146.0 1434.8,1169.7 1364.4,1184.2 Z\"/><path d=\"M 1614.1,315.7 C 1604.5,324.7 1603.6,324.8 1424.7,324.8 L 1245.0,324.8 L 1232.3,313.3 C 1221.3,303.4 1218.2,295.4 1209.1,254.0 C 1203.4,227.7 1194.1,186.4 1188.6,162.4 C 1173.3,96.4 1162.3,45.5 1159.5,27.8 C 1158.1,19.1 1155.8,9.0 1154.5,5.4 C 1152.2,-0.2 1161.3,-0.7 1239.0,1.2 C 1336.6,3.8 1369.8,9.2 1421.1,31.2 C 1504.9,67.1 1559.6,117.4 1597.8,193.6 C 1625.1,248.1 1631.9,299.0 1614.1,315.7 Z\"/></g></g></svg></span></span><span class=\"idf-coll__sub\" aria-hidden=\"true\">Collection (loud)</span><span class=\"idf-sr\">The GraphiD collection</span></span>"}};
  function shop() {
    var list = document.querySelector('.product-list');
    var first = list && list.querySelector('.product-list-item');
    var grid = first && first.parentNode;
    if (!grid || document.querySelector('.idf-shopnav')) return;
    document.body.classList.add('idf-shop');
    var C = SHOP_C;
    var TYPES = [['t-shirt', 'T-shirts', 'T-shirt'], ['cap', 'Caps', 'Cap'], ['beanie', 'Beanies', 'Beanie'], ['hoodie', 'Hoodies', 'Hoodie']];
    var path = location.pathname.replace(/\/$/, '');
    function fixButtons(root) {
      root.querySelectorAll('.sqs-add-to-cart-button-inner .add-to-cart-text').forEach(function (b) {
        if (/^\s*add to (cart|basket)\s*$/i.test(b.textContent) && b.textContent !== 'Add to basket') b.textContent = 'Add to basket';
      });
    }
    fixButtons(list);
    sizeBoxes(list);
    oneSize(list);
    shopHearts(list);
    new MutationObserver(function () { fixButtons(list); sizeBoxes(list); oneSize(list); shopHearts(list); eqLater(); }).observe(list, { childList: true, subtree: true, characterData: true });
    if (window.ResizeObserver) new ResizeObserver(eqLater).observe(list);
    window.addEventListener('resize', eqLater);
    eqLater();
    var active = null;
    var nav = document.createElement('nav');
    nav.className = 'idf idf-shopnav';
    nav.setAttribute('aria-label', 'Collections');
    var ul = document.createElement('ul');
    ['embroid', 'graphid'].forEach(function (k) {
      var href = shopBase(path) + '/' + k;
      var li = document.createElement('li'), a = document.createElement('a');
      a.className = 'idf-coll--' + k; a.href = href; a.innerHTML = C[k].html;
      if (href === path) { a.setAttribute('aria-current', 'page'); active = k; }
      li.appendChild(a); ul.appendChild(li);
    });
    nav.appendChild(ul);
    list.parentNode.insertBefore(nav, list);
    if (!document.querySelector('h1, [role="heading"][aria-level="1"]')) {
      var t0 = list.querySelector('.nested-category-title'), h1 = document.createElement('div');
      h1.className = 'idf-sr'; h1.setAttribute('role', 'heading'); h1.setAttribute('aria-level', '1');
      h1.textContent = (t0 && t0.textContent.trim()) || 'Shop';
      list.parentNode.insertBefore(h1, nav);
    }
    list.querySelectorAll('select[id]').forEach(function (s) {
      [].slice.call(list.querySelectorAll('label[for="' + s.id + '"]'), 1).forEach(function (l) { l.remove(); });
    });
    if (!active) { document.body.classList.add('idf-shop--front'); grid.classList.add('idf-shop__grid'); }
    fetch(path + '?format=json', { credentials: 'same-origin' }).then(function (r) { return r.json(); }).then(function (j) {
      var cats = {}, slug = {};
      ((j.nestedCategories || {}).categories || []).forEach(function (c) {
        (function add(c) { cats[c.id] = c.displayName; slug[c.displayName.toLowerCase()] = c.fullUrl; (c.children || []).forEach(add); })(c);
      });
      var info = {};
      (j.items || []).forEach(function (it) {
        var names = (it.categoryIds || []).map(function (id) { return (cats[id] || '').toLowerCase(); });
        var coll = names.indexOf('graphid') > -1 ? 'graphid' : names.indexOf('embroid') > -1 ? 'embroid' : null;
        var type = -1;
        TYPES.forEach(function (t, i) { names.forEach(function (n) { if (n.replace(/s$/, '') === t[0]) type = i; }); });
        info[it.fullUrl] = { coll: coll, type: type };
      });
      var items = [].slice.call(grid.querySelectorAll('.product-list-item'));
      items.forEach(function (el, i) {
        var a = el.querySelector('a[href]');
        var d = a && info[a.getAttribute('href').split('?')[0]] || { coll: null, type: -1 };
        el._idf = { coll: d.coll, type: d.type, i: i };
        var img = el.querySelector('.product-list-image-wrapper');
        if (img && d.type > -1 && !img.querySelector('.idf-shop__tag')) {
          var tag = document.createElement('span');
          tag.className = 'idf-shop__tag'; tag.setAttribute('aria-hidden', 'true'); tag.textContent = TYPES[d.type][2];
          img.appendChild(tag);
        }
      });
      function rank(el) { var t = el._idf.type; return t < 0 ? 99 : t; }
      if (!active) {
        items.sort(function (a, b) {
          return rank(a) - rank(b) || (a._idf.coll === 'graphid' ? 0 : 1) - (b._idf.coll === 'graphid' ? 0 : 1) || a._idf.i - b._idf.i;
        }).forEach(function (el) { grid.appendChild(el); });
        grid.classList.add('idf-shop__grid');
        document.body.classList.add('idf-shop--front');
        var STEP = 8, shown = STEP, all = [].slice.call(grid.querySelectorAll('.product-list-item'));
        var more = document.createElement('div');
        more.className = 'idf idf-more';
        more.innerHTML = '<button type="button" class="idf-more__btn">Load more</button>';
        grid.parentNode.insertBefore(more, grid.nextSibling);
        var showMore = function () {
          all.forEach(function (el, i) { el.classList.toggle('idf-more-hide', i >= shown); });
          more.hidden = shown >= all.length;
          eqLater();
        };
        more.querySelector('button').addEventListener('click', function () {
          var next = all[shown];
          shown += STEP;
          showMore();
          var a = next && next.querySelector('a[href]');
          if (a) a.focus({ preventScroll: true });
        });
        showMore();
        return;
      }
      var wrap = document.createElement('div');
      wrap.className = 'idf idf-shop__secs';
      TYPES.concat([[null, null, null]]).forEach(function (t, ti) {
        var mine = items.filter(function (el) { return t[0] ? el._idf.type === ti : el._idf.type < 0; });
        if (!mine.length) return;
        var sec = document.createElement('section');
        sec.className = 'idf-shop__sec';
        if (t[0]) {
          var id = 'idf-shop-' + t[0];
          sec.setAttribute('aria-labelledby', id);
          sec.innerHTML = '<div class="idf-cta idf-cta--head"><span class="idf-cta__text"><span class="idf-cta__kicker">' + C[active].title + '</span><h2 class="idf-cta__title" id="' + id + '">Ethically and sustainably made ' + t[1] + '</h2></span></div>';
        }
        var g = document.createElement('div');
        g.className = 'idf-shop__grid';
        mine.sort(function (a, b) { return a._idf.i - b._idf.i; }).forEach(function (el) { g.appendChild(el); });
        sec.appendChild(g);
        wrap.appendChild(sec);
      });
      grid.appendChild(wrap);
    }).catch(function () {});
  }
```

### 2.25 Produktkort: størrelsesbokse og priser på linje

Squarespaces dropdown med størrelser bliver til størrelsesbokse som på produktsiden, og produkter i én størrelse får mærkatet ONE SIZE. Felterne i samme række får samme højde, så priserne står på linje.

```
  var sizeN = 0;
  function oneSize(root) {
    root.querySelectorAll('.product-list-item-add-to-cart').forEach(function (a) {
      var one = a.querySelector('.idf-sizes--one');
      if (one && a.querySelector('fieldset.variant-option')) one.remove();
      if (a.querySelector('.idf-sizes, fieldset.variant-option')) return;
      var bw = a.querySelector('.sqs-add-to-cart-button-wrapper');
      if (!bw) return;
      var box = document.createElement('div');
      box.className = 'idf-sizes idf-sizes--one';
      box.innerHTML = '<span class="idf-sizes__one">One size</span>';
      a.insertBefore(box, bw);
    });
  }
  function eqSizes() {
    document.querySelectorAll('.idf-shop__grid').forEach(function (g) {
      var all = [].map.call(g.querySelectorAll('.product-list-item .idf-sizes'), function (s) {
        s.style.minHeight = '';
        return s;
      }).map(function (s) {
        return { s: s, top: s.closest('.product-list-item').getBoundingClientRect().top };
      }).sort(function (a, b) { return a.top - b.top; });
      var rows = [];
      all.forEach(function (x) {
        var r = rows[rows.length - 1];
        if (r && x.top - r.top < 2) r.items.push(x.s); else rows.push({ top: x.top, items: [x.s] });
      });
      rows.forEach(function (r) {
        var h = Math.max.apply(null, r.items.map(function (s) { return s.getBoundingClientRect().height; }));
        r.items.forEach(function (s) { s.style.minHeight = h + 'px'; });
      });
    });
  }
  var eqT = 0;
  function eqLater() { cancelAnimationFrame(eqT); eqT = requestAnimationFrame(eqSizes); }
  function sizeBoxes(root) {
    root.querySelectorAll('fieldset.variant-option').forEach(function (fs) {
      var sel = fs.querySelector('select.variant-select');
      if (!sel || fs.classList.contains('idf-has-sizes')) return;
      var name = fs.getAttribute('data-variant-option-name') || 'Size';
      var box = document.createElement('div');
      box.className = 'idf-sizes';
      box.setAttribute('role', 'radiogroup');
      var item = fs.closest('.product-list-item');
      var t = item && item.querySelector('.product-list-item-title');
      box.setAttribute('aria-label', name + (t ? ', ' + t.textContent.trim() : ''));
      ++sizeN;
      var btns = [];
      function pick(b, focus) {
        btns.forEach(function (x) { var on = x === b; x.setAttribute('aria-checked', on ? 'true' : 'false'); x.tabIndex = on ? 0 : -1; });
        if (focus) b.focus();
        if (sel.value !== b.value) { sel.value = b.value; sel.dispatchEvent(new Event('change', { bubbles: true })); }
      }
      [].forEach.call(sel.options, function (o) {
        if (!o.value) return;
        var b = document.createElement('button');
        b.type = 'button'; b.value = o.value; b.setAttribute('role', 'radio');
        var s = document.createElement('span');
        s.textContent = o.textContent.trim();
        b.appendChild(s);
        b.addEventListener('click', function () { pick(b, false); });
        b.addEventListener('keydown', function (e) {
          var i = btns.indexOf(b), k = e.key;
          if (k === 'ArrowRight' || k === 'ArrowDown') { e.preventDefault(); pick(btns[(i + 1) % btns.length], true); }
          else if (k === 'ArrowLeft' || k === 'ArrowUp') { e.preventDefault(); pick(btns[(i - 1 + btns.length) % btns.length], true); }
          else if (k === 'Home') { e.preventDefault(); pick(btns[0], true); }
          else if (k === 'End') { e.preventDefault(); pick(btns[btns.length - 1], true); }
        });
        btns.push(b); box.appendChild(b);
      });
      if (!btns.length) return;
      pick(btns.filter(function (b) { return b.value === sel.value; })[0] || btns[0], false);
      fs.classList.add('idf-has-sizes');
      fs.parentNode.insertBefore(box, fs.nextSibling);
    });
  }
```

### 2.26 Favoritter, der gemmes i browseren

Squarespace har ingen favoritliste på kundekontoen, så favoritterne gemmes i browseren (localStorage). Listen vises under Favourites på kontosiden.

```
  var FAV_KEY = 'idf-favs', FAV_O = '<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m480-120-58-52q-101-91-167-157T150-447.5Q111-500 95.5-544T80-634q0-94 63-157t157-63q52 0 99 22t81 62q34-40 81-62t99-22q94 0 157 63t63 157q0 46-15.5 90T810-447.5Q771-395 705-329T538-172l-58 52Zm0-108q96-86 158-147.5t98-107q36-45.5 50-81t14-70.5q0-60-40-100t-100-40q-47 0-87 26.5T518-680h-76q-15-41-55-67.5T300-774q-60 0-100 40t-40 100q0 35 14 70.5t50 81q36 45.5 98 107T480-228Zm0-273Z"/></svg>', FAV_F = FAV_O.replace(/Zm0-108[^"]*/, 'Z');
  function favs() { try { var a = JSON.parse(localStorage.getItem(FAV_KEY) || '[]'); return Array.isArray(a) ? a : []; } catch (e) { return []; } }
  function isFav(u) { return favs().some(function (f) { return f.u === u; }); }
  function toggleFav(item) {
    var a = favs().filter(function (f) { return f.u !== item.u; }), added = a.length === favs().length;
    if (added) a.unshift(item);
    try { localStorage.setItem(FAV_KEY, JSON.stringify(a)); } catch (e) {}
    return added;
  }
```

### 2.27 Hjertet på produktbillederne

Hjertet på produktbillederne i shoppen, på produktsiden og under "You may also like" tilføjer produktet til favoritterne eller fjerner det igen. Står samme produkt flere steder på siden, skifter alle hjerterne på én gang.

```
  function paintHeart(b) { var on = isFav(b.getAttribute('data-fav')); b.setAttribute('aria-pressed', on ? 'true' : 'false'); b.innerHTML = on ? FAV_F : FAV_O; }
  function paintHearts(u) { document.querySelectorAll('.idf-heart[data-fav]').forEach(function (b) { if (!u || b.getAttribute('data-fav') === u) paintHeart(b); }); }
  function heartBtn(item, label) {
    var b = document.createElement('button');
    b.type = 'button'; b.className = 'idf-heart'; b.setAttribute('data-fav', item.u); b.setAttribute('aria-label', label);
    paintHeart(b);
    b.addEventListener('click', function (e) { e.preventDefault(); e.stopPropagation(); toggleFav(item); paintHearts(item.u); });
    return b;
  }
  window.addEventListener('storage', function (e) { if (e.key === FAV_KEY) paintHearts(); });
  function shopHearts(root) {
    root.querySelectorAll('.product-list-item').forEach(function (it) {
      if (it.querySelector(':scope > .idf-heart')) return;
      var a = it.querySelector('a.product-list-item-link[href]');
      if (!a) return;
      var t = it.querySelector('.product-list-item-title'), im = it.querySelector('.product-list-image-wrapper img');
      var name = t ? t.textContent.trim() : '';
      var src = im ? (im.getAttribute('data-src') || im.currentSrc || im.src || '') : '';
      it.appendChild(heartBtn({ u: a.getAttribute('href').split('?')[0], t: name, i: src.split('?')[0] }, 'Save ' + name + ' to favourites'));
    });
  }
```

### 2.28 Produktsiden

Produktsiden bygges efter Figma, og Squarespaces egne felter (billeder, navn, pris, størrelser, antal og knappen) flyttes ind i layoutet, så kurven virker som før. Teksterne i fold ud-felterne (Description, Style and fit, Material, Product details, Care instructions og Traceability) hentes fra Printfuls produktbeskrivelse og produktsider. Billederne kan swipes på touchskærme, og nederst står "You may also like".

```
  function product() {
    var pd = document.querySelector('.product-detail');
    if (!pd || pd.querySelector('.idf-pdp')) return;
    document.body.classList.add('idf-product');
    var C = SHOP_C, PF = {"91":{"match":"The high-profile fit and","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.5},{"label":"Breathability","min":"Low","max":"High","pos":0.6}],"trace":{"countries":["Bangladesh","Vietnam"],"brand":"Yupoong","logo":"https://files.cdn.printful.com/o/upload/product-specs/15/15ecb52aa70167cba22540725353807a_l","text":"[Yupoong](http://yupoong.com/en/) creates world-class headwear and is known for its high-quality standards and comfortable cap fits.","links":[{"pre":"Read more about ","t":"Yupoong","u":"http://yupoong.com/en/yupoong/"},{"pre":"Learn about ","t":"Yupoong factory certifications and standards","u":"http://yupoong.com/en/sustainable/"}]}},"99":{"match":"This hat is structured w","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.4},{"label":"Breathability","min":"Low","max":"High","pos":0.7}],"trace":{"countries":["Bangladesh","Vietnam"],"brand":"Yupoong","logo":"https://files.cdn.printful.com/o/upload/product-specs/15/15ecb52aa70167cba22540725353807a_l","text":"[Yupoong](http://yupoong.com/en/) creates world-class headwear and is known for its high-quality standards and comfortable cap fits.","links":[{"pre":"Read more about ","t":"Yupoong","u":"http://yupoong.com/en/yupoong/"},{"pre":"Learn about ","t":"Yupoong factory certifications and standards","u":"http://yupoong.com/en/sustainable/"}]}},"100":{"match":"Classic trucker cap styl","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.5},{"label":"Breathability","min":"Low","max":"High","pos":0.8}],"trace":{"countries":["Bangladesh","Vietnam"],"brand":"Yupoong","logo":"https://files.cdn.printful.com/o/upload/product-specs/15/15ecb52aa70167cba22540725353807a_l","text":"[Yupoong](http://yupoong.com/en/) creates world-class headwear and is known for its high-quality standards and comfortable cap fits.","links":[{"pre":"Read more about ","t":"Yupoong","u":"http://yupoong.com/en/yupoong/"},{"pre":"Learn about ","t":"Yupoong factory certifications and standards","u":"http://yupoong.com/en/sustainable/"}]}},"140":{"match":"Available in two sizes w","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.7},{"label":"Breathability","min":"Low","max":"High","pos":0.7}],"trace":{"countries":["Bangladesh","Vietnam"],"brand":"Flexfit","logo":"https://files.cdn.printful.com/o/upload/product-specs/a6/a69b659008250c95a03acdeed9401e05_l","text":"[Flexfit](https://www.flexfit.com/) is a world-class headwear company that creates stylish, comfy, and high-quality hats.","links":[{"pre":"Read more about ","t":"Flexfit","u":"https://www.flexfit.com/"},{"pre":"Learn about ","t":"Flexfit factory certifications and standards","u":"http://yupoong.com/en/sustainable/"},{"pre":"Watch ","t":"products in action","u":"https://www.youtube.com/channel/UC5zEz-PxJmNXx1obLzrRnqg/featured"}]}},"146":{"match":"Everyone needs a cosy go","fit":{"label":"Regular fit","text":"Standard length; the fabric easily gives with movement"},"scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.5},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.4}],"care":["Machine wash cold, inside out, gentle cycle with mild detergent and similar colours. Use non-chlorine bleach, only when necessary. No fabric softeners.","Tumble dry low, or hang-dry for longest life.","Cool iron inside out if necessary. Do not iron decoration.","Do not dry clean."],"trace":{"countries":["Bangladesh","Honduras","Nicaragua","El Salvador"],"brand":"Gildan","logo":"https://files.cdn.printful.com/o/upload/product-specs/f3/f38515f5869449ae67d185d01104c882_l","text":"[Gildan](https://www.gildan.com/us/en) offers fashion basics in a wide variety of styles and colours. The brand is known for its [Genuine Responsibility® programme](https://gildancorp.com/media/uploads/sustainability_reports/bgildan_sustainability_report_13may2026_4sq5ruM.pdf), which focuses on producing garments using renewable energy and less water than the industry average.","links":[{"pre":"Read more about ","t":"Gildan","u":"https://gildan.com/"},{"pre":"Learn about ","t":"Genuine Responsibility®","u":"https://gildancorp.com/en/responsibility/"},{"pre":"Watch ","t":"products in action","u":"https://www.youtube.com/user/genuinegildan/"}]}},"252":{"match":"This six-panel trucker c","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.5},{"label":"Breathability","min":"Low","max":"High","pos":0.9}],"trace":{"countries":["Bangladesh","Vietnam"],"brand":"Yupoong","logo":"https://files.cdn.printful.com/o/upload/product-specs/15/15ecb52aa70167cba22540725353807a_l","text":"[Yupoong](http://yupoong.com/en/) creates world-class headwear and is known for its high-quality standards and comfortable cap fits.","links":[{"pre":"Read more about ","t":"Yupoong","u":"http://yupoong.com/en/yupoong/"},{"pre":"Learn about ","t":"Yupoong factory certifications and standards","u":"http://yupoong.com/en/sustainable/"}]},"features":{"Mesh back":"The back of the hat features a pattern of small holes that provide breathability and reduce sweating"}},"266":{"match":"A snug, form-fitting bea","scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.5},{"label":"Fabric stretchiness","min":"Low","max":"High","pos":0.7}],"trace":{"countries":["Bangladesh","South Korea","Vietnam"],"brand":"Yupoong","logo":"https://files.cdn.printful.com/o/upload/product-specs/15/15ecb52aa70167cba22540725353807a_l","text":"[Yupoong](http://yupoong.com/en/) creates world-class headwear and is known for its high-quality standards and comfortable cap fits.","links":[{"pre":"Read more about ","t":"Yupoong","u":"http://yupoong.com/en/yupoong/"},{"pre":"Learn about ","t":"Yupoong factory certifications and standards","u":"http://yupoong.com/en/sustainable/"}]}},"438":{"match":"The 100% cotton unisex c","fit":{"label":"Regular fit","text":"Standard length; the fabric easily gives with movement"},"scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.8},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.2}],"care":["Machine wash cold, inside out, gentle cycle with mild detergent and similar colours. Use non-chlorine bleach, only when necessary. No fabric softeners.","Tumble dry low, or hang-dry for longest life.","Cool iron inside out if necessary. Do not iron decoration.","Do not dry clean."],"trace":{"countries":["Bangladesh","Dominican Republic","Honduras","Haiti","Mexico","Nicaragua"],"brand":"Gildan","logo":"https://files.cdn.printful.com/o/upload/product-specs/44/446bba5ec227d0e791ea7fd9b97a0a5c_l","text":"[Gildan](https://www.gildan.com/us/en) offers fashion basics in a wide variety of styles and colours. The brand is known for its [Genuine Responsibility® programme](https://gildancorp.com/media/uploads/sustainability_reports/bgildan_sustainability_report_13may2026_4sq5ruM.pdf), which focuses on producing garments using renewable energy and less water than the industry average.","links":[{"pre":"Read more about ","t":"Gildan","u":"https://gildan.com/"},{"pre":"Learn about ","t":"Genuine Responsibility®","u":"https://gildancorp.com/en/responsibility/"},{"pre":"Watch ","t":"products in action","u":"https://www.youtube.com/user/genuinegildan/"}]}},"458":{"match":"This beanie will keep you warm on chilly","scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.5},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.5}],"trace":{"label":"Fabric and components sourced from:","countries":["Lithuania","Mexico"],"brand":"Printful","logo":"https://files.cdn.printful.com/o/upload/product-specs/84/8433a768e761d410725fa84de66f574d_l","text":"All-over print products are cut and hand-sewn by [Printful](https://www.printful.com/all-over-print)’s in-house team. At [Printful](https://www.printful.com/sustainability-responsibility) we only print items once an order is placed, resulting in less excess inventory compared to conventional manufacturing. All cut & sew products are made using [CPSIA](https://www.cpsc.gov/Regulations-Laws--Standards/Statutes/The-Consumer-Product-Safety-Improvement-Act) certified inks.","links":[{"pre":"Read more about ","t":"CPSIA","u":"https://www.cpsc.gov/Regulations-Laws--Standards/Statutes/The-Consumer-Product-Safety-Improvement-Act"},{"pre":"Read more about ","t":"Printful","u":"https://www.printful.com/about"},{"pre":"Learn about ","t":"sustainability and Printful","u":"https://www.printful.com/sustainability-responsibility"},{"pre":"Watch ","t":"products in action","u":"https://www.youtube.com/c/PrintfulCustomPrinting/videos"}]}},"596":{"match":"Be it the iconic Y2K fas","scales":[{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.5},{"label":"Breathability","min":"Low","max":"High","pos":0.9}],"features":{"Mesh back":"The back of the hat features a pattern of small holes that provide breathability and reduce sweating"},"trace":{"countries":["Bangladesh"],"brand":"Flexfit","logo":"https://files.cdn.printful.com/o/upload/product-specs/a6/a69b659008250c95a03acdeed9401e05_l","text":"[Flexfit](https://www.flexfit.com/) is a world-class headwear company that creates stylish, comfy, and high-quality hats.","links":[{"pre":"Website: ","t":"https://www.flexfit.com/","u":"https://www.flexfit.com/"},{"pre":"","t":"See products in action","u":"https://www.youtube.com/channel/UC5zEz-PxJmNXx1obLzrRnqg/featured"}]}},"849":{"match":"This semi-fitted tee ski","fit":{"label":"Semi-fitted","text":"Provides comfort and a flattering shape without feeling too tight"},"scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.5},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.6}],"care":["Machine wash cold, inside out, gentle cycle with mild detergent and similar colours. Use non-chlorine bleach, only when necessary. No fabric softeners.","Tumble dry low, or hang-dry for longest life.","Cool iron inside out if necessary. Do not iron decoration.","Do not dry clean."],"trace":{"countries":["Honduras"],"brand":"Gildan","logo":"https://files.cdn.printful.com/o/upload/product-specs/f3/f38515f5869449ae67d185d01104c882_l","text":"[Gildan](https://www.gildan.com/us/en) offers fashion basics in a wide variety of styles and colours. The brand is known for its [Genuine Responsibility® programme](https://gildancorp.com/media/uploads/sustainability_reports/bgildan_sustainability_report_13may2026_4sq5ruM.pdf), which focuses on producing garments using renewable energy and less water than the industry average.","links":[{"pre":"Website: ","t":"https://gildan.com/","u":"https://gildan.com/"},{"pre":"Read more about ","t":"Genuine Responsibility®","u":"https://gildancorp.com/en/responsibility/"},{"pre":"","t":"See products in action","u":"https://www.youtube.com/user/genuinegildan/"}]}},"gildan-18600":{"match":"Designed with style and comfort in mind, this hoodie","fit":{"label":"Regular fit","text":"Standard length; the fabric easily gives with movement"},"scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.5},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.4}],"care":["Machine wash cold, inside out, gentle cycle with mild detergent and similar colours. Use non-chlorine bleach, only when necessary. No fabric softeners.","Tumble dry low, or hang-dry for longest life.","Cool iron inside out if necessary. Do not iron decoration.","Do not dry clean."],"features":{"Metal zipper":"This hoodie has a sturdy, premium-feel metal zipper"},"trace":{"countries":["Honduras","El Salvador"],"brand":"Gildan","logo":"https://files.cdn.printful.com/o/upload/product-specs/f3/f38515f5869449ae67d185d01104c882_l","text":"[Gildan](https://www.gildan.com/us/en) offers fashion basics in a wide variety of styles and colours. The brand is known for its [Genuine Responsibility® programme](https://gildancorp.com/media/uploads/sustainability_reports/bgildan_sustainability_report_13may2026_4sq5ruM.pdf), which focuses on producing garments using renewable energy and less water than the industry average.","links":[{"pre":"Website: ","t":"https://gildan.com/","u":"https://gildan.com/"},{"pre":"Read more about ","t":"Genuine Responsibility®","u":"https://gildancorp.com/en/responsibility/"},{"pre":"","t":"See products in action","u":"https://www.youtube.com/user/genuinegildan/"}]}},"gildan-64000":{"match":"now found the staple t-shirt","fit":{"label":"Regular fit","text":"Standard length; the fabric easily gives with movement"},"scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.6},{"label":"Softness scale","min":"Extra rough","max":"Extra soft","pos":0.4}],"care":["Machine wash cold, inside out, gentle cycle with mild detergent and similar colours. Use non-chlorine bleach, only when necessary. No fabric softeners.","Tumble dry low, or hang-dry for longest life.","Cool iron inside out if necessary. Do not iron decoration.","Do not dry clean."],"trace":{"countries":["Bangladesh","Dominican Republic","Guatemala","Honduras","Haiti","Nicaragua"],"brand":"Gildan","logo":"https://files.cdn.printful.com/o/upload/product-specs/f3/f38515f5869449ae67d185d01104c882_l","text":"[Gildan](https://www.gildan.com/us/en) offers fashion basics in a wide variety of styles and colours. The brand is known for its [Genuine Responsibility® programme](https://gildancorp.com/media/uploads/sustainability_reports/bgildan_sustainability_report_13may2026_4sq5ruM.pdf), which focuses on producing garments using renewable energy and less water than the industry average.","links":[{"pre":"Website: ","t":"https://gildan.com/","u":"https://gildan.com/"},{"pre":"Read more about ","t":"Genuine Responsibility®","u":"https://gildancorp.com/en/responsibility/"},{"pre":"","t":"See products in action","u":"https://www.youtube.com/user/genuinegildan/"}]}},"beechfield-b426":{"match":"Wear this pom pom beanie","scales":[{"label":"Fabric thickness","min":"Lightweight","max":"Heavyweight","pos":0.4},{"label":"Fabric stretchiness","min":"Low","max":"High","pos":0.7}],"features":{"Double layer knit":"The hat has a two-layer knit for warmth and structure"},"trace":{"countries":["China"],"brand":"Beechfield","logo":"https://files.cdn.printful.com/o/upload/product-specs/7a/7a8ca3a98e7268929912f6766b867006_l","text":"From beanies to dad hats, [Beechfield](https://www.beechfield.com/) is known for its wide variety of hat collections. Beechfield’s products are comfy, stylish, and made for everyday wear.","links":[{"pre":"Read more about ","t":"Beechfield","u":"https://www.beechfield.com/"}]}}};
    var ICON = {"next":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M647-440H160v-80h487L423-744l57-56 320 320-320 320-57-56 224-224Z\"/></svg>","expand":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z\"/></svg>","shirt":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"m240-522-40 22q-14 8-30 4t-24-18L66-654q-8-14-4-30t18-24l230-132h70q9 0 14.5 5.5T400-820v20q0 33 23.5 56.5T480-720q33 0 56.5-23.5T560-800v-20q0-9 5.5-14.5T580-840h70l230 132q14 8 18 24t-4 30l-80 140q-8 14-23.5 17.5T760-501l-40-20v361q0 17-11.5 28.5T680-120H280q-17 0-28.5-11.5T240-160v-362Zm80-134v456h320v-456l124 68 42-70-172-100q-15 51-56.5 84.5T480-640q-56 0-97.5-33.5T326-758L154-658l42 70 124-68Zm160 177Z\"/></svg>","material":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M480-400 40-640l440-240 440 240-440 240Zm0 160L63-467l84-46 333 182 333-182 84 46-417 227Zm0 160L63-307l84-46 333 182 333-182 84 46L480-80Zm0-411 273-149-273-149-273 149 273 149Zm0-149Z\"/></svg>","basket":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M240-80q-33 0-56.5-23.5T160-160v-480q0-33 23.5-56.5T240-720h80q0-66 47-113t113-47q66 0 113 47t47 113h80q33 0 56.5 23.5T800-640v480q0 33-23.5 56.5T720-80H240Zm0-80h480v-480h-80v80q0 17-11.5 28.5T600-520q-17 0-28.5-11.5T560-560v-80H400v80q0 17-11.5 28.5T360-520q-17 0-28.5-11.5T320-560v-80h-80v480Zm160-560h160q0-33-23.5-56.5T480-800q-33 0-56.5 23.5T400-720ZM240-160v-480 480Z\"/></svg>","public":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M324-111.5Q251-143 197-197t-85.5-127Q80-397 80-480t31.5-156Q143-709 197-763t127-85.5Q397-880 480-880t156 31.5Q709-817 763-763t85.5 127Q880-563 880-480t-31.5 156Q817-251 763-197t-127 85.5Q563-80 480-80t-156-31.5ZM440-162v-78q-33 0-56.5-23.5T360-320v-40L168-552q-3 18-5.5 36t-2.5 36q0 121 79.5 212T440-162Zm276-102q41-45 62.5-100.5T800-480q0-98-54.5-179T600-776v16q0 33-23.5 56.5T520-680h-80v80q0 17-11.5 28.5T400-560h-80v80h240q17 0 28.5 11.5T600-440v120h40q26 0 47 15.5t29 40.5Z\"/></svg>","inventory":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M620-163 450-333l56-56 114 114 226-226 56 56-282 282Zm220-397h-80v-200h-80v120H280v-120h-80v560h240v80H200q-33 0-56.5-23.5T120-200v-560q0-33 23.5-56.5T200-840h167q11-35 43-57.5t70-22.5q40 0 71.5 22.5T594-840h166q33 0 56.5 23.5T840-760v200ZM508.5-771.5Q520-783 520-800t-11.5-28.5Q497-840 480-840t-28.5 11.5Q440-817 440-800t11.5 28.5Q463-760 480-760t28.5-11.5Z\"/></svg>","iron":"<svg aria-hidden=\"true\" focusable=\"false\" xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 -960 960 960\"><path d=\"M80-240v-120q0-66 47-113t113-47h360v-40q0-17-11.5-28.5T560-600H400q-17 0-28.5 11.5T360-560h-80q0-50 35-85t85-35h160q50 0 85 35t35 85v160q17 0 28.5-11.5T720-440v-160q0-50 35-85t85-35h40v80h-40q-17 0-28.5 11.5T800-600v160q0 50-35 85t-85 35v80H80Zm80-80h440v-120H240q-33 0-56.5 23.5T160-360v40Zm440 0v-120 120Z\"/></svg>"};
    function el(tag, cls, html) { var e = document.createElement(tag); if (cls) e.className = cls; if (html != null) e.innerHTML = html; return e; }
    function txt(s) { var d = document.createElement('div'); d.textContent = s; return d.innerHTML; }
    var title = pd.querySelector('.product-title');
    var name = title ? title.textContent.trim() : '';
    var coll = /^graphid/i.test(name) ? 'graphid' : /^embroid/i.test(name) ? 'embroid' : null;
    var price = pd.querySelector('.product-price');
    var desc = pd.querySelector('.product-description');
    var variants = pd.querySelector('.product-variants');
    var qty = pd.querySelector('.product-quantity-input');
    var btnWrap = pd.querySelector('.sqs-add-to-cart-button-wrapper');
    var imgs = [].map.call(pd.querySelectorAll('.product-gallery-slides-item-image'), function (i) { return i.getAttribute('data-src') || i.currentSrc || i.src; }).filter(Boolean);

    var intro = [], material = [], details = [], trace = [];
    if (desc) {
      var raw = desc.innerHTML
        .replace(/<li[^>]*>/gi, '\n• ')
        .replace(/<br\s*\/?>|<\/?p[^>]*>|<\/li>|<\/?ul[^>]*>/gi, '\n');
      var tmp = document.createElement('div'); tmp.innerHTML = raw;
      tmp.textContent.split('\n').forEach(function (line) {
        var t = line.trim();
        if (!t) return;
        if (!/^[•·*-]\s*/.test(t)) { if (!/^disclaimers?:?$/i.test(t)) intro.push(t); return; }
        t = t.replace(/^[•·*-]\s*/, '');
        if (!t) return;
        if (/sourced from/i.test(t)) trace.push(t);
        else if (/^(?!.*\b(black|white)\b)[A-Z][\w\s]*?\b(colou?rs?|grey|gray|camo|navy|natural|heather)\b[\w\s]*?\b(is|are)\b/i.test(t) && !/^\d/.test(t)) return;
        else if (/may appear|speckles/i.test(t)) intro.push(t);
        else if (/%|fabric weight|^fabric composition/i.test(t)) material.push(t);
        else details.push(t);
      });
    }
    var key = Object.keys(PF).filter(function (k) { return PF[k].match && intro.join(' ').indexOf(PF[k].match) > -1; })[0];
    var pf = key ? PF[key] : {};
    if (pf.features) details = details.map(function (t) {
      var f = Object.keys(pf.features).filter(function (k) { return k.toLowerCase() === t.toLowerCase(); })[0];
      return f ? pf.features[f] : t;
    });

    function fold(cls, label, body, icon) {
      var d = el('details', 'idf-fold ' + cls);
      var s = el('summary', 'idf-fold__sum', (icon ? '<span class="idf-fold__ico">' + ICON[icon] + '</span>' : '') + '<span class="idf-fold__t">' + label + '</span><span class="idf-fold__arrow">' + ICON.expand + '</span>');
      d.appendChild(s);
      var b = el('div', 'idf-fold__body'); b.innerHTML = body; d.appendChild(b);
      return d;
    }
    function lines(a) { return a.map(function (t) { return '<p>' + txt(t) + '</p>'; }).join(''); }
    function scale(s, label) {
      if (!s) return '';
      return '<div class="idf-scale"><p class="idf-scale__label">' + label + '</p><div class="idf-scale__bar" role="img" aria-label="' + label + ': ' + Math.round(s.pos * 100) + '% from ' + txt(s.min) + ' to ' + txt(s.max) + '"><span style="width:' + (s.pos * 100) + '%"></span></div><p class="idf-scale__ends"><span>' + txt(s.min) + '</span><span>' + txt(s.max) + '</span></p></div>';
    }

    var wrap = el('div', 'idf idf-pdp');
    var media = el('div', 'idf-pdp__media');
    var pic = el('div', 'idf-pdp__pic');
    var img = el('img'); img.alt = name; img.src = imgs[0] ? imgs[0] + (imgs[0].indexOf('?') > -1 ? '' : '?format=1000w') : '';
    pic.appendChild(img);
    pic.appendChild(heartBtn({ u: location.pathname, t: name, i: (imgs[0] || '').split('?')[0] }, 'Save to favourites'));
    if (coll) pic.appendChild(el('span', 'idf-pdp__badge', (el('div', null, C[coll].html).querySelector('.idf-coll__logo svg') || {}).outerHTML + '<span class="idf-sr">' + C[coll].name + '</span>'));
    var cur = 0, tabs = el('div', 'idf-pdp__tabs');
    tabs.setAttribute('role', 'group'); tabs.setAttribute('aria-label', 'Product images');
    function show(i) {
      cur = (i + imgs.length) % imgs.length;
      img.src = imgs[cur] + (imgs[cur].indexOf('?') > -1 ? '' : '?format=1000w');
      [].forEach.call(tabs.children, function (b, j) { b.setAttribute('aria-pressed', j === cur ? 'true' : 'false'); });
      pic.classList.toggle('idf-pdp__pic--alt', cur !== 0);
    }
    if (imgs.length > 1) {
      var nx = el('button', 'idf-pdp__next', ICON.next); nx.type = 'button'; nx.setAttribute('aria-label', 'Next image');
      nx.addEventListener('click', function () { show(cur + 1); });
      pic.appendChild(nx);
      var sx = null, sy = 0;
      pic.addEventListener('touchstart', function (e) {
        if (e.touches.length !== 1) { sx = null; return; }
        sx = e.touches[0].clientX; sy = e.touches[0].clientY;
      }, { passive: true });
      pic.addEventListener('touchend', function (e) {
        if (sx === null || e.touches.length) return;
        var t = e.changedTouches[0], dx = t.clientX - sx, dy = t.clientY - sy;
        sx = null;
        if (Math.abs(dx) >= 40 && Math.abs(dx) > Math.abs(dy) * 1.5) show(cur + (dx < 0 ? 1 : -1));
      }, { passive: true });
      pic.addEventListener('touchcancel', function () { sx = null; }, { passive: true });
    }
    imgs.forEach(function (u, i) {
      var b = el('button', 'idf-pdp__tab', (i < 9 ? '0' : '') + (i + 1)); b.type = 'button';
      b.setAttribute('aria-label', 'Image ' + (i + 1) + ' of ' + imgs.length);
      b.setAttribute('aria-pressed', i === 0 ? 'true' : 'false');
      b.addEventListener('click', function () { show(i); });
      tabs.appendChild(b);
    });
    media.appendChild(pic); media.appendChild(tabs);

    var info = el('div', 'idf-pdp__info');
    info.appendChild(el('div', 'idf-pdp__row', '<span class="idf-pdp__fit">' + (/women/i.test(name) ? 'Women' : 'Unisex') + '</span>' + (coll ? '<span class="idf-pdp__chip">' + (coll === 'embroid' ? 'Embroidery' : 'Print') + '</span>' : '')));
    var h1 = el('h1', 'idf-pdp__title'); h1.textContent = name; info.appendChild(h1);
    var pr = el('div', 'idf-pdp__price');
    var pv = el('p', 'idf-pdp__amount'); if (price) pv.appendChild(price);
    pv.appendChild(el('span', 'idf-pdp__vat', 'incl. VAT'));
    pr.appendChild(pv); pr.appendChild(el('span', 'idf-pdp__chip', '+ shipping'));
    info.appendChild(pr);
    info.appendChild(fold('idf-fold--note', 'Description', lines(intro).replace(/\bEU\b/g, '<a href="https://european-union.europa.eu/index_en" target="_blank" rel="noopener">EU<span class="idf-sr"> (opens in a new window)</span></a>')));
    info.appendChild(el('div', 'idf-pdp__row idf-pdp__sizehead', '<span class="idf-pdp__label" aria-hidden="true">Size</span><a class="idf-pdp__guide" href="/size-charts">Size guide</a>'));
    if (variants && variants.querySelector('input, select')) { variants.classList.add('idf-pdp__variants'); info.appendChild(variants); }
    else info.appendChild(el('div', 'idf-pdp__variants idf-pdp__one', '<span>One size</span>'));
    if (pf.trace) {
      var T = pf.trace;
      var th = '<p class="idf-fold__label">' + txt(T.label || 'Blank product sourced from:') + '</p><ul class="idf-trace__countries">' + T.countries.map(function (c) { return '<li>' + txt(c) + '</li>'; }).join('') + '</ul>'
        + (T.logo ? (function () {
          var img = '<img class="idf-trace__logo" src="' + T.logo + '" alt="' + txt(T.brand) + '" loading="lazy">';
          var home = { Gildan: 'https://www.gildan.com/us/en', Yupoong: 'http://yupoong.com/en/', Flexfit: 'https://www.flexfit.com/', Printful: 'https://www.printful.com/', Beechfield: 'https://www.beechfield.com/' }[T.brand];
          return home ? '<a class="idf-trace__home" href="' + home + '" target="_blank" rel="noopener">' + img + '<span class="idf-sr"> (opens in a new window)</span></a>' : img;
        })() : '')
        + '<p>' + txt(T.text).replace(/\[([^\]]+)\]\(([^)\s]+)\)/g, function (m, t, u) { return '<a href="' + u + '" target="_blank" rel="noopener">' + t + '<span class="idf-sr"> (opens in a new window)</span></a>'; }) + '</p><p class="idf-fold__label">Additional information</p>'
        + T.links.map(function (l) { return '<p>' + txt(l.pre) + '<a href="' + l.u + '" target="_blank" rel="noopener">' + txt(l.t) + '<span class="idf-sr"> (opens in a new window)</span></a></p>'; }).join('');
      var traceBody = th;
    } else if (trace.length) traceBody = lines(trace);
    if (traceBody) info.appendChild(fold('idf-fold--trace', 'Traceability', traceBody));
    var buy = el('div', 'idf-pdp__buy');
    if (qty) {
      var inp = qty.querySelector('input');
      var qs = el('div', 'idf-pdp__qty');
      var sel = el('select'); sel.setAttribute('aria-label', 'Quantity');
      for (var q = 1; q <= 10; q++) { var o = el('option', null, String(q)); o.value = q; sel.appendChild(o); }
      sel.addEventListener('change', function () {
        if (!inp) return;
        var set = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set;
        set.call(inp, sel.value);
        inp.dispatchEvent(new Event('input', { bubbles: true })); inp.dispatchEvent(new Event('change', { bubbles: true }));
      });
      qs.appendChild(sel); qs.appendChild(el('span', 'idf-pdp__qty-ico', ICON.expand));
      qty.classList.add('idf-sr-keep');
      if (inp) { inp.setAttribute('aria-label', 'Quantity'); inp.setAttribute('aria-hidden', 'true'); inp.tabIndex = -1; }
      buy.appendChild(qs);
    }
    if (btnWrap) btnWrap.classList.add('idf-pdp__add');
    var atc = (btnWrap && btnWrap.closest('.product-add-to-cart')) || (qty && qty.closest('.product-add-to-cart'));
    if (atc) { atc.classList.add('idf-pdp__atc'); buy.appendChild(atc); }
    else { if (qty) buy.appendChild(qty); if (btnWrap) buy.appendChild(btnWrap); }
    info.appendChild(buy);

    var top = el('div', 'idf-pdp__top'); top.appendChild(media); top.appendChild(info);
    wrap.appendChild(top);

    var more = el('section', 'idf-pdp__more'); more.setAttribute('aria-labelledby', 'idf-pdp-more');
    more.appendChild(el('h2', 'idf-pdp__h2', 'Product information')).id = 'idf-pdp-more';
    var list = el('div', 'idf-pdp__folds');
    if (pf.fit) list.appendChild(fold('', 'Style and fit', '<p class="idf-fold__label">' + txt(pf.fit.label) + '</p>' + (pf.fit.text ? '<p>' + txt(pf.fit.text) + '</p>' : ''), 'shirt'));
    if (material.length || pf.scales) list.appendChild(fold('', 'Material', (pf.scales || []).map(function (x) { return scale(x, x.label); }).join('') + lines(material), 'material'));
    if (details.length) list.appendChild(fold('', 'Product details', lines(details).replace(/ANSI\/ISEA 107/g, '<a href="https://webstore.ansi.org/industry/safety-standards" target="_blank" rel="noopener">ANSI/ISEA 107<span class="idf-sr"> (opens in a new window)</span></a>'), 'inventory'));
    if (pf.care && pf.care.length) list.appendChild(fold('', 'Care instructions', lines(pf.care), 'iron'));
    if (traceBody) list.appendChild(fold('idf-fold--mtrace', 'Traceability', traceBody, 'public'));
    more.appendChild(list);
    if (list.children.length) wrap.appendChild(more);

    var rel = el('section', 'idf-pdp__rel'); rel.setAttribute('aria-labelledby', 'idf-pdp-rel');
    rel.appendChild(el('div', 'idf-pdp__relhead', '<h2 class="idf-pdp__h2" id="idf-pdp-rel">You may also like</h2><a class="idf-pdp__all" href="/shop">View all</a>'));
    var cards = el('ul', 'idf-pdp__cards');
    rel.appendChild(cards);
    wrap.appendChild(rel);
    fetch(shopBase(location.pathname) + '?format=json', { credentials: 'same-origin' }).then(function (r) { return r.json(); }).then(function (j) {
      var types = { 't-shirts': /t-shirt|tee\b/i, beanies: /beanie/i, hoodies: /hoodie/i, caps: /cap\b|hat\b|snapback/i };
      var want = [['t-shirts', 'graphid', 'T-shirt'], ['beanies', 'embroid', 'Beanie'], ['hoodies', 'graphid', 'Hoodie'], ['caps', 'embroid', 'Cap']];
      var items = (j.items || []).filter(function (it) { return it.fullUrl !== location.pathname; });
      want.forEach(function (w) {
        function find(c) { return items.filter(function (it) { var t = it.title || ''; return t.toLowerCase().indexOf(c + ' ') === 0 && types[w[0]].test(t); })[0]; }
        var it = find(w[1]) || find(w[1] === 'graphid' ? 'embroid' : 'graphid');
        if (!it) return;
        var p = it.variants && it.variants[0] ? it.variants[0].priceMoney : null;
        var money = p ? p.currency + ' ' + Number(p.value).toFixed(2) : '';
        var li = el('li', 'idf-pdp__card');
        var src = (it.items && it.items[0] && it.items[0].assetUrl) || it.assetUrl || '';
        li.innerHTML = '<a href="' + it.fullUrl + '"><span class="idf-pdp__cardimg"><img src="' + src + '?format=500w" alt="' + txt(it.title).replace(/"/g, '&quot;') + '" loading="lazy"><span class="idf-shop__tag" aria-hidden="true">' + w[2] + '</span></span><span class="idf-pdp__cardname">' + txt(it.title) + '</span><span class="idf-pdp__cardprice">' + money + '</span></a>';
        li.appendChild(heartBtn({ u: it.fullUrl, t: it.title, i: src }, 'Save ' + it.title + ' to favourites'));
        cards.appendChild(li);
      });
      if (!cards.children.length) rel.remove();
    }).catch(function () { rel.remove(); });

    pd.insertBefore(wrap, pd.firstChild);
    function label() {
      var at = pd.querySelector('.idf-pdp__add .add-to-cart-text');
      if (at && at.textContent !== 'Add to basket') at.textContent = 'Add to basket';
      var b = pd.querySelector('.idf-pdp__add .sqs-add-to-cart-button-inner');
      if (b && !b.querySelector('.idf-pdp__basket')) b.appendChild(el('span', 'idf-pdp__basket', ICON.basket));
    }
    label();
    if (btnWrap) new MutationObserver(label).observe(btnWrap, { childList: true, subtree: true, characterData: true });
    productLd({ name: name, imgs: imgs, intro: intro, material: material, pd: pd });
  }
```

### 2.29 Strukturerede data (JSON-LD) i shoppen og på produktsiderne

Strukturerede data for shoppen, kategorierne og produkterne, lavet ud fra det, siden viser. På produktsiden skrives Squarespaces egne data om, så der kun er ét produkt med de rigtige billeder, beskrivelsen og den pris, kunden ser. Søgemaskiner og AI-tjenester læser produkterne herfra.

```
  var LD_SITE = 'https://www.idefy.global';
  function ldAdd(o) { var s = document.createElement('script'); s.type = 'application/ld+json'; s.textContent = JSON.stringify(o); document.head.appendChild(s); return s; }
  function ldCrumbs(url, list) {
    return { '@type': 'BreadcrumbList', '@id': url + '#breadcrumb', itemListElement: list.map(function (c, i) { return { '@type': 'ListItem', position: i + 1, name: c[0], item: LD_SITE + c[1] }; }) };
  }
  var LD_TYPES = [['T-shirts', '/shop/t-shirts', /t-shirt|tee\b/i], ['Hoodies', '/shop/hoodies', /hoodie/i], ['Beanies', '/shop/beanies', /beanie/i], ['Caps', '/shop/caps', /cap\b|hat\b|snapback/i]];
  function ldSqs(type) {
    return [].filter.call(document.querySelectorAll('script[type="application/ld+json"]'), function (s) {
      try { var j = JSON.parse(s.textContent); return j && j['@type'] === type && !j['@id']; } catch (e) { return false; }
    });
  }
  function seoLd() {
    ldSqs('WebSite').forEach(function (s) { s.remove(); });
    var path = location.pathname.replace(/\/$/, '');
    var sb = window.idfRegion && window.idfRegion.of(path) ? shopBase(path) : '/shop';
    var m = path.slice(0, sb.length) === sb && path.slice(sb.length).match(/^(?:\/([\w-]+))?$/);
    if (!m) return;
    var url = LD_SITE + path, list = document.querySelector('.product-list');
    if (!list) return;
    fetch(sb + '?format=json', { credentials: 'same-origin' }).then(function (r) { return r.json(); }).then(function (j) {
      var cat = m[1] ? ((j.nestedCategories || {}).categories || []).filter(function (c) { return c.shortSlug === m[1]; })[0] : null;
      if (m[1] && !cat) return;
      var name = cat ? cat.displayName : 'Shop';
      var items = [].map.call(list.querySelectorAll('.product-list-item'), function (it) {
        var a = it.querySelector('a.product-list-item-link[href]'), t = it.querySelector('.product-list-item-title');
        return a && t ? { u: LD_SITE + a.getAttribute('href').split('?')[0], t: t.textContent.trim() } : null;
      }).filter(Boolean);
      if (!items.length) return;
      ldAdd({ '@context': 'https://schema.org', '@graph': [
        { '@type': 'CollectionPage', '@id': url + '#webpage', url: url, name: name, inLanguage: 'en',
          isPartOf: { '@id': LD_SITE + '/#website' }, publisher: { '@id': LD_SITE + '/#organization' }, breadcrumb: { '@id': url + '#breadcrumb' },
          mainEntity: { '@type': 'ItemList', numberOfItems: items.length,
            itemListElement: items.map(function (x, i) { return { '@type': 'ListItem', position: i + 1, url: x.u, name: x.t }; }) } },
        ldCrumbs(url, [['Home', '/'], ['Shop', sb]].concat(cat ? [[name, sb + '/' + m[1]]] : []))
      ] });
    }).catch(function () {});
  }
  function productLd(p) {
    var url = LD_SITE + location.pathname.replace(/\/$/, '');
    var sqs = ldSqs('Product')[0], old = {};
    try { old = sqs ? JSON.parse(sqs.textContent) : {}; } catch (e) {}
    var offer = old.offers || {};
    var type = LD_TYPES.filter(function (t) { return t[2].test(p.name); })[0];
    var color = (p.name.match(/\b(Black & White|Black|White)$/) || [])[1];
    var tries = 0;
    (function write() {
      var amount = p.pd.querySelector('.idf-pdp__amount .product-price') || p.pd.querySelector('.idf-pdp__amount');
      var mm = amount && amount.textContent.match(/(\d{1,3}(?:,\d{3})+|\d+)\.(\d{2})/);
      if (document.documentElement.classList.contains('idf-vat-wait') && tries++ < 50) return setTimeout(write, 200);
      var eu = !document.documentElement.classList.contains('idf-noneu');
      var price = mm ? mm[1].replace(/,/g, '') + '.' + mm[2] : (offer.price != null ? String(offer.price) : null);
      if (!price) return;
      var prod = { '@type': 'Product', '@id': url + '#product', name: p.name, url: url, sku: offer.sku,
        image: p.imgs.map(function (s) { return s.split('?')[0]; }), description: p.intro.join(' ') || undefined,
        brand: { '@type': 'Brand', '@id': LD_SITE + '/#brand', name: 'iDEFY' }, color: color, material: p.material.length ? p.material.join(' ') : undefined,
        category: type ? type[0] : undefined,
        audience: { '@type': 'PeopleAudience', suggestedGender: /women/i.test(p.name) ? 'female' : 'unisex' },
        offers: { '@type': 'Offer', url: url, price: price, priceCurrency: offer.priceCurrency || 'EUR',
          priceSpecification: { '@type': 'UnitPriceSpecification', price: price, priceCurrency: offer.priceCurrency || 'EUR', valueAddedTaxIncluded: !!(mm && eu) },
          availability: 'https://schema.org/' + (offer.availability || 'InStock').replace(/^.*\//, ''), itemCondition: 'https://schema.org/NewCondition',
          seller: { '@id': LD_SITE + '/#organization' } } };
      var o = { '@context': 'https://schema.org', '@graph': [
        { '@type': 'ItemPage', '@id': url + '#webpage', url: url, name: p.name, inLanguage: 'en', isPartOf: { '@id': LD_SITE + '/#website' },
          publisher: { '@id': LD_SITE + '/#organization' }, breadcrumb: { '@id': url + '#breadcrumb' }, mainEntity: { '@id': url + '#product' } },
        ldCrumbs(url, [['Home', '/'], ['Shop', shopBase(location.pathname)]].concat(type ? [[type[0], shopBase(location.pathname) + type[1].slice(5)]] : []).concat([[p.name, location.pathname.replace(/\/$/, '')]])),
        prod
      ] };
      if (sqs) sqs.textContent = JSON.stringify(o); else ldAdd(o);
    })();
  }
```

### 2.30 Kontosiden

Kontosiden for en kunde, der er logget ind, bygget i sitets design med data fra Squarespaces egen kundekonto. Her kan kunden ændre navn, mail, adgangskode, adresser og betalingskort, se ordrer, refusioner, størrelser og favoritter og logge ud. Kortnummeret tastes kun i Stripes egne felter, så det aldrig når iDEFYs kode.

```
  var acctDone = false, acctRuns = 0;
  function acctWhenReady(n) {
    if (acctDone) return;
    if (/^\/account(\/|$)/.test(location.pathname)) return acct();
    if (n < 20) setTimeout(function () { acctWhenReady(n + 1); }, 300);
  }
  function acct() {
    if (acctDone || !/^\/account(\/|$)/.test(location.pathname) || /^\/account\/(frame|login)/.test(location.pathname)) return;
    var H = document.documentElement, main = document.querySelector('main');
    var isRoot = /^\/account\/?$/.test(location.pathname);
    if (!main || acctRuns >= 3) return;
    acctDone = true; acctRuns++;
    H.classList.add('idf-acct-wait');
    var ICON = { expand: '<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg>', next: '<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M647-440H160v-80h487L423-744l57-56 320 320-320 320-57-56 224-224Z"/></svg>', ne: '<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m216-160-56-56 464-464H360v-80h400v400h-80v-264L216-160Z"/></svg>' };
    function esc(s) { return String(s == null ? '' : s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; }); }
    (function load(n) {
      fetch('/account/frame', { credentials: 'same-origin', cache: 'no-store' }).then(function (r) { return r.text(); }).then(function (h) {
        var b = new DOMParser().parseFromString(h, 'text/html').getElementById('bootstrap-data');
        var j = b ? JSON.parse(b.textContent) : null;
        if (!j || !j.xsrfToken || !j.userProfile || !j.userProfile.id) throw 'no profile';
        try { build(j); } catch (e) { console.error('[idf-acct] build', e); H.classList.remove('idf-acct-wait'); }
      }).catch(function (e) {
        console.info('[idf-acct]', n, e);
        if (n < 2 && !/^\/account\/login/.test(location.pathname)) setTimeout(function () { load(n + 1); }, 1200);
        else { H.classList.remove('idf-acct-wait'); acctDone = false; }
      });
    })(0);

    function build(j) {
      var up = j.userProfile, tok = j.xsrfToken;
      function api(u, m) {
        var crumb = (document.cookie.match(/(?:^|; )crumb=([^;]+)/) || [])[1] || '';
        return fetch('/api/site-users/account' + u, { method: m || 'GET', credentials: 'same-origin', headers: { 'X-SiteUser-XSRF-Token': tok, 'X-CSRF-Token': crumb, 'Accept': 'application/json' } });
      }
      function money(m) {
        if (!m) return '';
        var v = Number(m.decimalValue != null ? m.decimalValue : m.value);
        if (isNaN(v)) return '';
        var p = v.toFixed(2).split('.');
        return p[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',') + '.' + p[1] + ' ' + (m.currencyCode || m.currency || '');
      }
      function num(m) { return m ? Number(m.decimalValue != null ? m.decimalValue : m.value) || 0 : 0; }
      function day(d) { return new Date(d).toLocaleDateString('en-GB', { day: 'numeric', month: 'long', year: 'numeric' }); }
      function status(o) {
        var s = String(o.state || o.fulfillmentStatus || '').toUpperCase();
        if (/CANCEL/.test(s)) return 'Cancelled';
        if ((o.shipmentTrackers && o.shipmentTrackers.length) || /FULFILLED|COMPLETED|SHIPPED/.test(s)) return 'Shipped';
        return 'Processing';
      }
      function sec(n, id, title, body, open) {
        return '<details class="idf-sec" id="' + id + '"' + (open ? ' open' : '') + '><summary><span class="idf-sec__num">' + n + '</span><h2>' + title + '</h2><span class="idf-sec__icon">' + ICON.expand + '</span></summary><div class="idf-sec__body">' + body + '</div></details>';
      }
      var first = (up.name && up.name.firstName) || '';
      var full = up.name ? [up.name.firstName, up.name.lastName].filter(Boolean).join(' ') : '';

      var page = document.createElement('div');
      page.className = 'idf idf-page idf-acct';
      page.innerHTML = '<div class="idf-top"><p class="idf-top__kicker idf-label">Your <span class="idf-brand">iDEFY</span> account</p><h1>' + (first ? 'Hi ' + esc(first) : 'Your account') + '</h1><p class="idf-top__intro idf-body">Here you can follow your orders, see your sizes and favourites and change your details.</p></div>'
        + '<div class="idf-sections">'
        + sec('01', 'your-account', 'Your account', '<div class="idf-acct__grps" data-k="account"></div>', false)
        + sec('02', 'orders', 'Orders', '<div data-k="orders"><p>Loading your orders…</p></div>')
        + sec('03', 'return-an-item', 'Return an item', '<p>You have 14 days to return your order from the day you receive it, no matter where you live in the world, and you do not have to give us a reason. Just tell us through our <a href="/contact">contact form</a>, remember your order number and send the items back within 14 days. You pay the cost of sending them back.</p><p>Read more in our <a href="/refunds-and-returns">refunds and returns policy</a>.</p><h3>Your refunds</h3><div data-k="returns"><p>Loading your refunds…</p></div>')
        + sec('04', 'your-sizes', 'Your sizes', '<div data-k="sizes"><p>Loading your sizes…</p></div>')
        + sec('05', 'favourites', 'Favourites', '<div data-k="favs"></div>')
        + sec('06', 'delete-your-account', 'Delete your account', '<p>If you want your account deleted, please contact us using our <a href="/contact">contact form</a>.</p>')
        + '<div class="idf-acct__foot"><button class="idf-acct__out" type="button">Sign out</button></div>'
        + '</div>';
      var slot = function (k) { return page.querySelector('[data-k="' + k + '"]'); };
      main.insertBefore(page, main.firstChild);
      H.classList.add('idf-acct-on');
      function rootOn() { H.classList.add('idf-acct-root'); document.title = 'Your account - iDEFY'; }
      if (isRoot) rootOn();
      H.classList.remove('idf-acct-wait');
      var lastPath = location.pathname;
      function pathCheck() {
        var p = location.pathname;
        if (p === lastPath) return;
        var from = lastPath; lastPath = p;
        if (/^\/account\/./.test(from) && !/^\/account\/./.test(p)) { H.classList.add('idf-acct-leave'); location.replace('/account'); }
        else if (/^\/account\/?$/.test(p)) rootOn();
      }
      ['pushState', 'replaceState'].forEach(function (k) {
        var orig = history[k];
        history[k] = function () { var r = orig.apply(this, arguments); try { pathCheck(); } catch (e) {} return r; };
      });
      window.addEventListener('popstate', pathCheck);
      setInterval(pathCheck, 250);

      var pendingEmail = j.pendingEmail || null;
      var cname = null;
      try { cname = new Intl.DisplayNames(['en-GB'], { type: 'region' }); } catch (e) {}
      function cn(c) { try { return cname ? cname.of(c) : c; } catch (e) { return c; } }
      var PC1 = 'AT BE CH CZ DE DK EE ES FI FR GL GR HR HU IS IT LI LT LU NL NO PL PT SE SI SK'.split(' ');
      function adrLines(a) {
        var reg = a.region || a.state;
        var town = (PC1.indexOf(a.country) > -1 ? [a.postalCode, a.city, reg] : [a.city, reg, a.postalCode]).filter(Boolean).join(' ');
        return [a.name || [a.firstName, a.lastName].filter(Boolean).join(' '), a.line1, a.line2, town, a.country ? cn(a.country) : ''].filter(Boolean).map(esc).join('<br>');
      }
      var BR = { VISA: 'Visa', MASTERCARD: 'Mastercard', AMEX: 'American Express', DISCOVER: 'Discover', JCB: 'JCB', DINERS: 'Diners Club', UNIONPAY: 'UnionPay' };
      var BRU = { VISA: 'https://www.visa.com/en-us/personal/cards', MASTERCARD: 'https://www.mastercard.com/global/en.html', AMEX: 'https://www.americanexpress.com/', DISCOVER: 'https://www.discover.com/', JCB: 'https://www.global.jcb/en/', DINERS: 'https://www.dinersclub.com/', UNIONPAY: 'https://www.unionpayintl.com/en/' };
      var MON = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
      var grp = function (k, t, body, links) { return '<div class="idf-acct__grp" data-g="' + k + '"><h3>' + t + '</h3><div data-b>' + body + '</div>' + (links ? '<p class="idf-acct__links">' + links + '</p>' : '') + '<div data-f></div><p class="idf-acct__msg" role="status"></p></div>'; };
      var lnk = function (a, t, x) { return '<button type="button" class="idf-acct__lnk" data-a="' + a + '"' + (x || '') + '>' + t + '</button>'; };
      slot('account').innerHTML = grp('profile', 'Profile', '', lnk('name', 'Change name') + lnk('email', 'Change email') + lnk('password', 'Change password'))
        + grp('addresses', 'Addresses', '', lnk('add', 'Add an address'))
        + grp('payment', 'Payment methods', '', lnk('cardadd', 'Add a payment card'))
        + grp('latest', 'Latest orders', '<div data-k="latest"><p>Loading your orders…</p></div>', '<a href="#orders" data-open="orders">See all orders</a>');
      var G = function (k) { return slot('account').querySelector('[data-g="' + k + '"]'); };
      function say(k, t) { var m = G(k).querySelector('.idf-acct__msg'); m.textContent = ''; setTimeout(function () { m.textContent = t || ''; }, 50); }

      function paintProfile() {
        var nm = up.name ? [up.name.firstName, up.name.lastName].filter(Boolean).join(' ') : '';
        G('profile').querySelector('[data-b]').innerHTML = '<dl class="idf-acct__dl"><div><dt>Name</dt><dd>' + esc(nm) + '</dd></div><div><dt>Email</dt><dd>' + esc(up.email) + '</dd></div><div><dt>Password</dt><dd><span aria-hidden="true">••••••••</span><span class="idf-sr">Hidden</span></dd></div></dl>'
          + (pendingEmail ? '<div class="idf-acct__pending"><p>We have sent an email to ' + esc(pendingEmail) + '. Click the link in it within 48 hours to confirm your new email address.</p><p class="idf-acct__links">' + lnk('resend', 'Send the email again') + lnk('cancelmail', 'Cancel the change') + '</p></div>' : '');
        var h = page.querySelector('.idf-top h1'), f = up.name && up.name.firstName;
        if (h) h.textContent = f ? 'Hi ' + f : 'Your account';
      }
      function paintAddresses() {
        var A = up.addressBook || {}, adr = (A.addresses || []).slice();
        adr.sort(function (a, b) { return (b.id === A.defaultShippingAddressId) - (a.id === A.defaultShippingAddressId); });
        G('addresses').querySelector('[data-b]').innerHTML = adr.length ? '<ul class="idf-acct__plain idf-acct__list">' + adr.map(function (a) {
          var def = a.id === A.defaultShippingAddressId;
          return '<li data-id="' + esc(a.id) + '">' + (def ? '<span class="idf-acct__chip">Default</span>' : '') + '<p>' + adrLines(a) + '</p><p class="idf-acct__links">' + lnk('edit', 'Edit<span class="idf-sr"> ' + esc(a.line1) + '</span>') + lnk('del', 'Delete<span class="idf-sr"> ' + esc(a.line1) + '</span>') + (def ? '' : lnk('def', 'Make default<span class="idf-sr"> ' + esc(a.line1) + '</span>')) + '</p></li>';
        }).join('') + '</ul>' : '<p>You have not saved an address yet.</p>';
      }
      function paintCards() {
        var W = up.wallet || {}, cards = W.paymentCards || [];
        cards = cards.slice().sort(function (a, b) { return (b.id === W.defaultPaymentCardId) - (a.id === W.defaultPaymentCardId); });
        G('payment').querySelector('[data-b]').innerHTML = cards.length ? '<ul class="idf-acct__plain idf-acct__list">' + cards.map(function (c) {
          var e = c.expiration || {}, def = c.id === W.defaultPaymentCardId && cards.length > 1;
          var nm = esc(BR[c.cardType] || 'Card') + ' ending in ' + esc(c.last4), sr = '<span class="idf-sr"> ' + nm + '</span>';
          return '<li data-id="' + esc(c.id) + '">' + (def ? '<span class="idf-acct__chip">Default</span>' : '') + '<p>' + (BRU[c.cardType] ? '<a href="' + BRU[c.cardType] + '" target="_blank" rel="noopener">' + esc(BR[c.cardType]) + '<span class="idf-sr"> (opens in a new window)</span></a>' : esc(BR[c.cardType] || 'Card')) + ' ending in ' + esc(c.last4) + (e.month && e.year ? ', expires ' + MON[e.month - 1] + ' ' + e.year : '') + '</p><p class="idf-acct__links">' + lnk('carddel', 'Delete' + sr) + (cards.length > 1 && c.id !== W.defaultPaymentCardId ? lnk('carddef', 'Make default' + sr) : '') + '</p></li>';
        }).join('') + '</ul>' : '<p>You have no saved payment methods.</p>';
      }
      paintProfile(); paintAddresses(); paintCards();
      function reload() { return call('/api/site-users/account/profile').then(function (r) { if (r.ok && r.data && r.data.id) { up = r.data; paintProfile(); paintAddresses(); paintCards(); } }); }

      function fld(id, label, type, val, req, extra) {
        return '<div class="idf-acct__field"><label for="idf-f-' + id + '">' + label + (req ? ' <span class="idf-acct__req">(required)</span>' : '') + '</label><p class="idf-acct__err" id="idf-f-' + id + '-err" hidden></p>'
          + (type === 'select' ? '<div class="idf-acct__select"><select id="idf-f-' + id + '" name="' + id + '"' + (req ? ' required' : '') + '>' + val + '</select><span aria-hidden="true">' + ICON.expand + '</span></div>'
            : '<input id="idf-f-' + id + '" name="' + id + '" type="' + type + '" value="' + esc(val) + '"' + (req ? ' required aria-required="true"' : '') + (extra || '') + '>')
          + '</div>';
      }
      function acts() { return '<div class="idf-acct__acts"><button type="submit" class="idf-acct__btn">Save</button>' + lnk('cancel', 'Cancel') + '</div>'; }
      function openForm(k, html, onSubmit) {
        var box = G(k).querySelector('[data-f]');
        box.innerHTML = '<form class="idf-acct__form" novalidate>' + html + '</form>';
        say(k, '');
        var f = box.firstChild;
        f.addEventListener('submit', function (e) { e.preventDefault(); clearErr(f); onSubmit(f); });
        var first = f.querySelector('input, select'); if (first) first.focus();
        return f;
      }
      function closeForm(k, focusSel) { G(k).querySelector('[data-f]').innerHTML = ''; var b = focusSel && G(k).querySelector(focusSel); if (b) b.focus(); }
      function clearErr(f) {
        f.querySelectorAll('.idf-acct__err').forEach(function (p) { p.hidden = true; p.textContent = ''; });
        f.querySelectorAll('[aria-invalid]').forEach(function (i) { i.removeAttribute('aria-invalid'); if (i.getAttribute('data-desc')) i.setAttribute('aria-describedby', i.getAttribute('data-desc')); else i.removeAttribute('aria-describedby'); });
      }
      function err(f, name, t) {
        var i = f.querySelector('[name="' + name + '"]'), p = f.querySelector('#idf-f-' + name + '-err');
        if (!i || !p) return false;
        p.textContent = t; p.hidden = false; i.setAttribute('aria-invalid', 'true'); i.setAttribute('aria-describedby', [p.id, i.getAttribute('data-desc')].filter(Boolean).join(' '));
        return true;
      }
      function firstErr(f) { var i = f.querySelector('[aria-invalid="true"]'); if (i) i.focus(); }
      function busy(f, on) { var b = f.querySelector('button[type="submit"]'); if (b) b.disabled = on; }
      function val(f, n) { var i = f.querySelector('[name="' + n + '"]'); return i ? (i.type === 'checkbox' ? i.checked : i.value.trim()) : ''; }
      function need(f, names) { var ok = true; names.forEach(function (n) { if (!val(f, n)) { err(f, n, 'This field is required.'); ok = false; } }); return ok; }
      var GEN = 'Something went wrong. Please try again.';
      function call(path, m, body) {
        var crumb = (document.cookie.match(/(?:^|; )crumb=([^;]+)/) || [])[1] || '';
        var h = { 'X-SiteUser-XSRF-Token': tok, 'X-CSRF-Token': crumb, 'Accept': 'application/json' };
        if (body) h['Content-Type'] = 'application/json';
        return fetch(path, { method: m || 'GET', credentials: 'same-origin', headers: h, body: body ? JSON.stringify(body) : undefined }).then(function (r) {
          return r.text().then(function (t) { var d = null; try { d = t ? JSON.parse(t) : null; } catch (e) {} return { ok: r.ok, status: r.status, data: d }; });
        });
      }

      function nameForm() {
        var n = up.name || {};
        openForm('profile', fld('firstName', 'First name', 'text', n.firstName || '', true, ' autocomplete="given-name"') + fld('lastName', 'Last name', 'text', n.lastName || '', true, ' autocomplete="family-name"') + acts(), function (f) {
          if (!need(f, ['firstName', 'lastName'])) return firstErr(f);
          if (val(f, 'firstName') === (n.firstName || '') && val(f, 'lastName') === (n.lastName || '')) { closeForm('profile', '[data-a="name"]'); return say('profile', 'Your name has been saved.'); }
          busy(f, true);
          call('/api/site-users/account/profile', 'PUT', { firstName: val(f, 'firstName'), lastName: val(f, 'lastName') }).then(function (r) {
            busy(f, false);
            if (!r.ok) { var m = r.data && r.data.missingFields; if (m) { Object.keys(m).forEach(function (k) { err(f, k, 'This field is required.'); }); return firstErr(f); } return say('profile', GEN); }
            up.name = { firstName: val(f, 'firstName'), lastName: val(f, 'lastName') };
            closeForm('profile', '[data-a="name"]'); paintProfile(); say('profile', 'Your name has been saved.');
          }).catch(function () { busy(f, false); say('profile', GEN); });
        });
      }
      function emailForm() {
        openForm('profile', fld('newEmail', 'New email', 'email', '', true, ' autocomplete="email"') + fld('confirmEmail', 'Confirm new email', 'email', '', true, ' autocomplete="email"') + fld('currentPassword', 'Current password', 'password', '', true, ' autocomplete="current-password"') + acts(), function (f) {
          var ok = need(f, ['newEmail', 'confirmEmail', 'currentPassword']);
          if (ok && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(val(f, 'newEmail'))) { err(f, 'newEmail', 'Enter a valid email address.'); ok = false; }
          if (val(f, 'newEmail') && val(f, 'newEmail').toLowerCase() === String(up.email || '').toLowerCase()) { err(f, 'newEmail', 'This is already your email address.'); ok = false; }
          if (ok && val(f, 'newEmail').toLowerCase() !== val(f, 'confirmEmail').toLowerCase()) { err(f, 'confirmEmail', 'The two email addresses do not match.'); ok = false; }
          if (!ok) return firstErr(f);
          busy(f, true);
          call('/api/site-users/accounts/email/initiate', 'PUT', { currentPassword: f.querySelector('[name="currentPassword"]').value, newEmail: val(f, 'newEmail') }).then(function (r) {
            busy(f, false);
            if (!r.ok) {
              var t = r.data && r.data.errorType;
              if (t === 'INVALID_CREDENTIALS') err(f, 'currentPassword', 'The password is not correct.');
              else if (t === 'INVALID_EMAIL') err(f, 'newEmail', 'Enter a valid email address.');
              else if (t === 'SITE_USER_ACCOUNT_EMAIL_NOT_AVAILABLE') err(f, 'newEmail', 'This email address is already in use.');
              else if (t === 'SITE_USER_EMAIL_NOT_AVAILABLE') err(f, 'newEmail', 'This email address has been used before.');
              else return say('profile', GEN);
              return firstErr(f);
            }
            pendingEmail = val(f, 'newEmail');
            closeForm('profile', '[data-a="email"]'); paintProfile();
          }).catch(function () { busy(f, false); say('profile', GEN); });
        });
      }
      function passwordForm() {
        openForm('profile', fld('currentPassword', 'Current password', 'password', '', true, ' autocomplete="current-password"') + fld('newPassword', 'New password', 'password', '', true, ' autocomplete="new-password" minlength="10" aria-describedby="idf-f-pw-hint" data-desc="idf-f-pw-hint"') + '<p class="idf-acct__hint" id="idf-f-pw-hint">At least 10 characters.</p>' + fld('confirmPassword', 'Confirm new password', 'password', '', true, ' autocomplete="new-password"') + acts(), function (f) {
          var raw = function (n) { return f.querySelector('[name="' + n + '"]').value; };
          var ok = need(f, ['currentPassword', 'newPassword', 'confirmPassword']);
          if (ok && raw('newPassword').length < 10) { err(f, 'newPassword', 'Your new password must be at least 10 characters.'); ok = false; }
          if (ok && raw('newPassword') !== raw('confirmPassword')) { err(f, 'confirmPassword', 'The two passwords do not match.'); ok = false; }
          if (!ok) return firstErr(f);
          busy(f, true);
          call('/api/site-users/accounts/passwords', 'PUT', { currentPassword: raw('currentPassword'), newPassword: raw('newPassword') }).then(function (r) {
            busy(f, false);
            if (!r.ok) {
              var t = r.data && r.data.errorType;
              if (t === 'INVALID_CREDENTIALS') err(f, 'currentPassword', 'The password is not correct.');
              else if (t === 'INVALID_PASSWORD') err(f, 'newPassword', 'Your new password must be at least 10 characters.');
              else return say('profile', GEN);
              return firstErr(f);
            }
            if (r.data && r.data.xsrfToken) tok = r.data.xsrfToken;
            closeForm('profile', '[data-a="password"]'); say('profile', 'Your password has been changed.');
          }).catch(function () { busy(f, false); say('profile', GEN); });
        });
      }

      var COUNTRIES = 'AD AE AF AG AI AL AM AO AQ AR AS AT AU AW AX AZ BA BB BD BE BF BG BH BI BJ BL BM BN BO BQ BR BS BT BV BW BY BZ CA CC CD CF CG CH CI CK CL CM CN CO CR CV CW CX CY CZ DE DJ DK DM DO DZ EC EE EG EH ER ES ET FI FJ FK FM FO FR GA GB GD GE GF GG GH GI GL GM GN GP GQ GR GS GT GU GW GY HK HM HN HR HT HU ID IE IL IM IN IO IQ IS IT JE JM JO JP KE KG KH KI KM KN KR KW KY KZ LA LB LC LI LK LR LS LT LU LV LY MA MC MD ME MF MG MH MK ML MM MN MO MP MQ MR MS MT MU MV MW MX MY MZ NA NC NE NF NG NI NL NO NP NR NU NZ OM PA PE PF PG PH PK PL PM PN PR PS PT PW PY QA RE RO RS RU RW SA SB SC SE SG SH SI SJ SK SL SM SN SO SR SS ST SV SX SZ TC TD TF TG TH TJ TK TL TM TN TO TR TT TV TW TZ UA UG UM US UY UZ VA VC VE VG VI VN VU WF WS XK YE YT ZA ZM ZW'.split(' '), REGIONS = {"AU":{"ACT":"Australian Capital Territory","NSW":"New South Wales","NT":"Northern Territory","QLD":"Queensland","SA":"South Australia","TAS":"Tasmania","VIC":"Victoria","WA":"Western Australia"},"CA":{"ON":"Ontario","QC":"Quebec","NS":"Nova Scotia","NB":"New Brunswick","MB":"Manitoba","BC":"British Columbia","PE":"Prince Edward Island","SK":"Saskatchewan","AB":"Alberta","NL":"Newfoundland and Labrador","NT":"Northwest Territories","YT":"Yukon","NU":"Nunavut"},"ES":{"C":"A Coruña","VI":"Álava","AB":"Albacete","A":"Alicante","AL":"Almería","O":"Asturias","AV":"Ávila","BA":"Badajoz","B":"Barcelona","BI":"Biscay","BU":"Burgos","CC":"Cáceres","CA":"Cádiz","S":"Cantabria","CS":"Castellón","CE":"Ceuta","CR":"Ciudad Real","CO":"Córdoba","CU":"Cuenca","SS":"Gipuzkoa","GI":"Girona","GR":"Granada","GU":"Guadalajara","H":"Huelva","HU":"Huesca","PM":"Balearic Islands","J":"Jaén","LO":"La Rioja","GC":"Las Palmas","LE":"León","L":"Lleida","LU":"Lugo","M":"Madrid","MA":"Málaga","ML":"Melilla","MU":"Murcia","NA":"Navarre","OR":"Ourense","P":"Palencia","PO":"Pontevedra","SA":"Salamanca","TF":"Santa Cruz de Tenerife","SG":"Segovia","SE":"Seville","SO":"Soria","T":"Tarragona","TE":"Teruel","TO":"Toledo","V":"Valencia","VA":"Valladolid","ZA":"Zamora","Z":"Zaragoza"},"FR":{"ARA":"Auvergne-Rhône-Alpes","BFC":"Bourgogne-Franche-Comté","BRE":"Brittany","CVL":"Centre-Val de Loire","20R":"Corsica","GES":"Grand Est","HDF":"Hauts-de-France","IDF":"Île-de-France","NOR":"Normandy","NAQ":"Nouvelle-Aquitaine","OCC":"Occitania","PDL":"Pays de la Loire","PAC":"Provence-Alpes-Côte d'Azur"},"GB":{"ENG":"England","NIR":"Northern Ireland","SCT":"Scotland","WLS":"Wales"},"IE":{"CW":"Carlow","CN":"Cavan","CE":"Clare","CO":"Cork","DL":"Donegal","D":"Dublin","G":"Galway","KY":"Kerry","KE":"Kildare","KK":"Kilkenny","LS":"Laois","LM":"Leitrim","LK":"Limerick","LD":"Longford","LH":"Louth","MO":"Mayo","MH":"Meath","MN":"Monaghan","OY":"Offaly","RN":"Roscommon","SO":"Sligo","TA":"Tipperary","WD":"Waterford","WH":"Westmeath","WX":"Wexford","WW":"Wicklow"},"NO":{"10":"Vest-Agder","11":"Rogaland","12":"Hordaland","14":"Sogn og Fjordane","15":"Møre og Romsdal","18":"Nordland","19":"Troms","20":"Finnmark","50":"Trøndelag","02":"Akershus","09":"Aust-Agder","06":"Buskerud","04":"Hedmark","05":"Oppland","03":"Oslo","01":"Østfold","08":"Telemark","07":"Vestfold"},"NZ":{"AUK":"Auckland","BOP":"Bay of Plenty","CAN":"Canterbury","CIT":"Chatham Islands Territory","GIS":"Gisborne","WGN":"Greater Wellington","HKB":"Hawkes Bay","MWT":"Manawatu Whanganui","MBH":"Marlborough","NSN":"Nelson","NTL":"Northland","OTA":"Otago","STL":"Southland","TKI":"Taranaki","TAS":"Tasman","WKO":"Waikato","WTC":"West Coast"},"SE":{"AB":"Stockholm","C":"Uppsala","D":"Södermanland","E":"Östergötland","F":"Jönköping","G":"Kronoberg","H":"Kalmar","I":"Gotland","K":"Blekinge","M":"Skåne","N":"Halland","O":"Västra Götaland","S":"Värmland","T":"Örebro","U":"Västmanland","W":"Dalarna","X":"Gävleborg","Y":"Västernorrland","Z":"Jämtland","AC":"Västerbotten","BD":"Norbotten"},"US":{"AL":"Alabama","AK":"Alaska","AZ":"Arizona","AR":"Arkansas","CA":"California","CO":"Colorado","CT":"Connecticut","DE":"Delaware","DC":"District of Columbia","FL":"Florida","GA":"Georgia","HI":"Hawaii","ID":"Idaho","IL":"Illinois","IN":"Indiana","IA":"Iowa","KS":"Kansas","KY":"Kentucky","LA":"Louisiana","ME":"Maine","MD":"Maryland","MA":"Massachusetts","MI":"Michigan","MN":"Minnesota","MS":"Mississippi","MO":"Missouri","MT":"Montana","NE":"Nebraska","NV":"Nevada","NH":"New Hampshire","NJ":"New Jersey","NM":"New Mexico","NY":"New York","NC":"North Carolina","ND":"North Dakota","OH":"Ohio","OK":"Oklahoma","OR":"Oregon","PA":"Pennsylvania","RI":"Rhode Island","SC":"South Carolina","SD":"South Dakota","TN":"Tennessee","TX":"Texas","UT":"Utah","VT":"Vermont","VA":"Virginia","WA":"Washington","WV":"West Virginia","WI":"Wisconsin","WY":"Wyoming","AA":"Armed Forces Americas","AE":"Armed Forces Europe","AP":"Armed Forces Pacific"},"DE":{"BW":"Baden-Württemberg","BY":"Bavaria","BE":"Berlin","BB":"Brandenburg","HB":"Bremen","HH":"Hamburg","HE":"Hesse","MV":"Mecklenburg-Western Pomerania","NI":"Lower Saxony","NW":"North Rhine-Westphalia","RP":"Rhineland-Palatinate","SL":"Saarland","SN":"Saxony","ST":"Saxony-Anhalt","SH":"Schleswig-Holstein","TH":"Thuringia"},"NL":{"DR":"Drenthe","FL":"Flevoland","FR":"Friesland","GE":"Gelderland","GR":"Groningen","LI":"Limburg","NB":"North Brabant","NH":"North Holland","OV":"Overijssel","UT":"Utrecht","ZE":"Zeeland","ZH":"South Holland"}};
      var REG_L = { US: 'State', CA: 'Province', GB: 'County' };
      function countryOpts(sel) {
        return '<option value=""></option>' + COUNTRIES.map(function (c) { return [c, cn(c)]; }).sort(function (a, b) { return a[1].localeCompare(b[1], 'en'); })
          .map(function (c) { return '<option value="' + c[0] + '"' + (c[0] === sel ? ' selected' : '') + '>' + esc(c[1]) + '</option>'; }).join('');
      }
      function regionField(c, v, rq) {
        var R = REGIONS[c], lab = REG_L[c] || 'State', req = rq != null ? rq : c === 'US';
        if (!R) return fld('region', lab, 'text', v || '', req, ' autocomplete="address-level1"');
        var o = '<option value=""></option>' + Object.keys(R).map(function (k) { return [k, R[k]]; }).sort(function (a, b) { return a[1].localeCompare(b[1], 'en'); })
          .map(function (r) { return '<option value="' + esc(r[0]) + '"' + (r[0] === v || r[1] === v ? ' selected' : '') + '>' + esc(r[1]) + '</option>'; }).join('');
        return fld('region', lab, 'select', o, req);
      }
      function postalField(c, v) { return fld('postalCode', c === 'US' ? 'ZIP code' : 'Postal code', 'text', v || '', c === 'US', ' autocomplete="postal-code"'); }
      function addressForm(a, isDef) {
        a = a || {}; var c = a.country || '';
        var f = openForm('addresses', fld('firstName', 'First name', 'text', a.firstName || '', true, ' autocomplete="given-name"') + fld('lastName', 'Last name', 'text', a.lastName || '', true, ' autocomplete="family-name"')
          + fld('country', 'Country', 'select', countryOpts(c), true)
          + fld('line1', 'Address 1', 'text', a.line1 || '', true, ' autocomplete="address-line1"') + fld('line2', 'Address 2', 'text', a.line2 || '', false, ' autocomplete="address-line2"')
          + fld('city', 'City', 'text', a.city || '', true, ' autocomplete="address-level2"') + '<div data-reg>' + regionField(c, a.region || a.state) + '</div><div data-pc>' + postalField(c, a.postalCode) + '</div>'
          + fld('phoneNumber', 'Phone number', 'tel', a.phoneNumber || '', false, ' autocomplete="tel"')
          + '<div class="idf-acct__check"><input type="checkbox" id="idf-f-makeDefault" name="makeDefault"' + (isDef ? ' checked' : '') + '><label for="idf-f-makeDefault">Use as my default address</label></div>' + acts(), function (f) {
          var ok = need(f, ['firstName', 'lastName', 'country', 'line1', 'city'].concat(val(f, 'country') === 'US' ? ['region', 'postalCode'] : []));
          if (!ok) return firstErr(f);
          var body = { firstName: val(f, 'firstName'), lastName: val(f, 'lastName'), line1: val(f, 'line1'), line2: val(f, 'line2'), city: val(f, 'city'), region: val(f, 'region'), postalCode: val(f, 'postalCode'), country: val(f, 'country'), phoneNumber: val(f, 'phoneNumber') };
          if (a.id) body.id = a.id;
          busy(f, true);
          call('/api/site-users/account/addresses' + (a.id ? '/' + encodeURIComponent(a.id) : '') + '?makeDefault=' + (val(f, 'makeDefault') ? 'true' : 'false'), a.id ? 'PUT' : 'POST', body).then(function (r) {
            busy(f, false);
            if (!r.ok) {
              var d = r.data || {};
              if (d.validationStatus === 'MISSING_FIELDS' && d.missingFields) { d.missingFields.forEach(function (k) { err(f, k, 'This field is required.'); }); return firstErr(f); }
              if (d.validationStatus === 'INVALID_POSTAL_CODE') { err(f, 'postalCode', 'Enter a valid postal code.'); return firstErr(f); }
              return say('addresses', GEN);
            }
            closeForm('addresses');
            reload().then(function () { say('addresses', 'Your address has been saved.'); var b = G('addresses').querySelector('[data-a="add"]'); if (b) b.focus(); });
          }).catch(function () { busy(f, false); say('addresses', GEN); });
        });
        f.querySelector('[name="country"]').addEventListener('change', function () {
          var nc = this.value;
          f.querySelector('[data-reg]').innerHTML = regionField(nc, '');
          f.querySelector('[data-pc]').innerHTML = postalField(nc, val(f, 'postalCode'));
        });
      }
      function addrById(id) { return ((up.addressBook || {}).addresses || []).filter(function (a) { return a.id === id; })[0]; }

      var WC = Object.assign({}, j.userProfilePageSectionConfiguration || {}, j.websiteConfig || {});
      var stripeP = null;
      function loadStripe() {
        if (!stripeP) stripeP = new Promise(function (res, rej) {
          if (!WC.stripeApiKey) return rej();
          if (window.Stripe) return res();
          var s = document.createElement('script'); s.src = 'https://js.stripe.com/v3/'; s.onload = res; s.onerror = rej; document.head.appendChild(s);
        }).then(function () { return window.Stripe(WC.stripeApiKey); }, function (e) { stripeP = null; throw e; });
        return stripeP;
      }
      var CARD_SETUP = 'Your card cannot be saved because of a problem with our payment setup. Please contact us.';
      var CARD_GEN = 'Your card could not be saved. Please check the details or try another card.';
      var INC = { cardNumber: 'Enter the full card number.', cardExpiry: 'Enter the full expiry date.', cardCvc: 'Enter the full security code.' };
      var CE = {
        incomplete_number: ['cardNumber', INC.cardNumber], invalid_number: ['cardNumber', 'The card number is not correct.'], incorrect_number: ['cardNumber', 'The card number is not correct.'],
        incomplete_expiry: ['cardExpiry', INC.cardExpiry], invalid_expiry_month: ['cardExpiry', 'The expiry date is not correct.'], invalid_expiry_year: ['cardExpiry', 'The expiry date is not correct.'],
        invalid_expiry_month_past: ['cardExpiry', 'The card has expired.'], invalid_expiry_year_past: ['cardExpiry', 'The card has expired.'], expired_card: ['cardExpiry', 'The card has expired.'],
        incomplete_cvc: ['cardCvc', INC.cardCvc], invalid_cvc: ['cardCvc', 'The security code is not correct.'], incorrect_cvc: ['cardCvc', 'The security code is not correct.'],
        incorrect_zip: ['postalCode', 'The postal code does not match the card.']
      };
      function sfld(id, label) {
        return '<div class="idf-acct__field"><label id="idf-f-' + id + '-l" data-sf="' + id + '">' + label + ' <span class="idf-acct__req">(required)</span></label><p class="idf-acct__err" id="idf-f-' + id + '-err" hidden></p><div class="idf-acct__stripe" id="idf-f-' + id + '" name="' + id + '"></div></div>';
      }
      function cardForm() {
        var first = !((up.wallet || {}).paymentCards || []).length, phReq = !!WC.isBillingPhoneRequired, SE = {}, st = {}, stripe = null;
        var f = openForm('payment', '<p class="idf-sr" role="status" data-srmsg></p>' + sfld('cardNumber', 'Card number') + sfld('cardExpiry', 'Expiry date') + sfld('cardCvc', 'Security code')
          + fld('firstName', 'First name', 'text', '', true, ' autocomplete="given-name"') + fld('lastName', 'Last name', 'text', '', true, ' autocomplete="family-name"')
          + fld('country', 'Country', 'select', countryOpts(''), true)
          + fld('line1', 'Address 1', 'text', '', true, ' autocomplete="address-line1"') + fld('line2', 'Address 2', 'text', '', false, ' autocomplete="address-line2"')
          + fld('city', 'City', 'text', '', true, ' autocomplete="address-level2"') + '<div data-reg>' + regionField('', '') + '</div><div data-pc>' + postalField('', '') + '</div>'
          + fld('phoneNumber', 'Phone number', 'tel', '', phReq, ' autocomplete="tel"')
          + '<div class="idf-acct__check"><input type="checkbox" id="idf-f-makeDefault" name="makeDefault"' + (first ? ' checked' : '') + '><label for="idf-f-makeDefault">Use as my default card</label></div>' + acts(), submit);
        var reqCP = function (c) { return c === 'US' || c === 'CA'; };
        f.querySelector('[name="country"]').addEventListener('change', function () {
          var nc = this.value;
          f.querySelector('[data-reg]').innerHTML = regionField(nc, '', reqCP(nc));
          f.querySelector('[data-pc]').innerHTML = fld('postalCode', nc === 'US' ? 'ZIP code' : 'Postal code', 'text', val(f, 'postalCode'), reqCP(nc), ' autocomplete="postal-code"');
        });
        f.addEventListener('click', function (e) { var l = e.target.closest('[data-sf]'); if (l && SE[l.getAttribute('data-sf')]) SE[l.getAttribute('data-sf')].focus(); });
        busy(f, true); say('payment', 'Loading the card fields…');
        function style() {
          var cs = getComputedStyle(f.querySelector('.idf-acct__stripe'));
          return { base: { color: '#000000', fontFamily: '"Space Grotesk", Arial, sans-serif', fontSize: cs.fontSize, lineHeight: cs.lineHeight, fontWeight: '400', '::placeholder': { color: '#6b6b6b' } }, invalid: { color: '#000000' } };
        }
        loadStripe().then(function (s) {
          if (!f.isConnected) return;
          stripe = s;
          var els = s.elements({ fonts: [{ cssSrc: 'https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap' }] });
          ['cardNumber', 'cardExpiry', 'cardCvc'].forEach(function (k) {
            var el = els.create(k, { style: style() });
            el.mount(f.querySelector('#idf-f-' + k));
            st[k] = { complete: false, error: null };
            el.on('change', function (e) { st[k] = { complete: e.complete, error: e.error || null }; });
            SE[k] = el;
          });
          SE.cardNumber.on('ready', function () { busy(f, false); say('payment', ''); SE.cardNumber.focus(); });
          var rt;
          window.addEventListener('resize', function onR() {
            if (!f.isConnected) return window.removeEventListener('resize', onR);
            clearTimeout(rt); rt = setTimeout(function () { var sy = style(); Object.keys(SE).forEach(function (k) { SE[k].update({ style: sy }); }); }, 150);
          });
        }).catch(function () { if (f.isConnected) say('payment', 'The card fields could not be loaded. Please reload the page.'); });
        function cardErr(e) {
          var m = e && CE[e.code];
          if (m && err(f, m[0], m[1])) return focusErr();
          say('payment', CARD_GEN);
        }
        function focusErr() {
          var i = f.querySelector('[aria-invalid="true"]'); if (!i) return;
          var k = i.getAttribute('name');
          if (SE[k]) {
            var sm = f.querySelector('[data-srmsg]'), lt = f.querySelector('#idf-f-' + k + '-l').firstChild.textContent.trim(), et = f.querySelector('#idf-f-' + k + '-err').textContent;
            sm.textContent = ''; setTimeout(function () { sm.textContent = lt + ': ' + et; }, 50);
            SE[k].focus();
          } else i.focus();
        }
        function submit(f) {
          if (!stripe) return;
          var c = val(f, 'country');
          var ok = need(f, ['firstName', 'lastName', 'country', 'line1', 'city'].concat(reqCP(c) ? ['region', 'postalCode'] : []).concat(phReq ? ['phoneNumber'] : []));
          ['cardNumber', 'cardExpiry', 'cardCvc'].forEach(function (k) {
            var s = st[k] || {};
            if (s.error) { var m = CE[s.error.code]; err(f, k, m && m[0] === k ? m[1] : (s.error.message || INC[k])); ok = false; }
            else if (!s.complete) { err(f, k, INC[k]); ok = false; }
          });
          if (!ok) return focusErr();
          var adr = { firstName: val(f, 'firstName'), lastName: val(f, 'lastName'), line1: val(f, 'line1'), line2: val(f, 'line2'), city: val(f, 'city'), region: val(f, 'region'), postalCode: val(f, 'postalCode'), country: c, phoneNumber: val(f, 'phoneNumber') };
          var mk = !!val(f, 'makeDefault');
          function save(token, type) {
            return call('/api/site-users/account/payments', 'POST', { paymentToken: { token: token, type: 'STRIPE', stripePaymentTokenType: type }, billingAddress: adr, makeDefaultPaymentCard: mk }).then(function (r) {
              if (r.ok) return r;
              var d = r.data || {};
              if (d.errorType === 'EXTRA_AUTHENTICATION_REQUIRED' && type === 'PAYMENT_METHOD_ID' && d.payload && d.payload.intentClientSecret) {
                return stripe.handleCardSetup(d.payload.intentClientSecret, SE.cardNumber).then(function (x) {
                  if (x.error) throw { stripe: x.error };
                  return save(x.setupIntent.id, 'PAYMENT_INTENT_ID');
                });
              }
              throw { sq: d };
            });
          }
          busy(f, true);
          stripe.createPaymentMethod('card', SE.cardNumber, { billing_details: { address: { city: adr.city, country: adr.country, line1: adr.line1, line2: adr.line2, postal_code: adr.postalCode, state: adr.region }, name: adr.firstName + ' ' + adr.lastName } }).then(function (res) {
            if (res.error) throw { stripe: res.error };
            return save(res.paymentMethod.id, 'PAYMENT_METHOD_ID');
          }).then(function () {
            closeForm('payment');
            reload().then(function () { say('payment', 'Your card has been saved.'); var b = G('payment').querySelector('[data-a="cardadd"]'); if (b) b.focus(); });
          }).catch(function (x) {
            busy(f, false);
            if (x && x.stripe) return cardErr(x.stripe);
            var t = x && x.sq && x.sq.errorType;
            if (t === 'TOO_MANY_PAYMENT_CARDS') return say('payment', 'You have saved the maximum number of cards. Delete a card to add a new one.');
            if (t === 'GATEWAY_NOT_CONNECTED' || t === 'MERCHANT_ACCOUNT_ERROR') return say('payment', CARD_SETUP);
            if (t === 'CARD_ERROR') return say('payment', CARD_GEN);
            say('payment', GEN);
          });
        }
      }

      slot('account').addEventListener('click', function (e) {
        var b = e.target.closest('button[data-a]');
        if (!b) return;
        var a = b.getAttribute('data-a'), li = b.closest('li[data-id]'), id = li && li.getAttribute('data-id');
        if (a === 'cancel') { var g = b.closest('[data-g]').getAttribute('data-g'); closeForm(g); var t = G(g).querySelector('.idf-acct__links button'); if (t) t.focus(); return; }
        if (a === 'name') return nameForm();
        if (a === 'email') return emailForm();
        if (a === 'password') return passwordForm();
        if (a === 'resend') return call('/api/site-users/accounts/verification/email-change', 'POST').then(function (r) { say('profile', r.ok ? 'We have sent the email again.' : GEN); }).catch(function () { say('profile', GEN); });
        if (a === 'cancelmail') return call('/api/site-users/accounts/email/pending', 'DELETE').then(function (r) {
          if (!r.ok) return say('profile', GEN);
          pendingEmail = null; paintProfile(); say('profile', 'Your email change has been cancelled.'); G('profile').querySelector('[data-a="email"]').focus();
        }).catch(function () { say('profile', GEN); });
        if (a === 'cardadd') return cardForm();
        if (a === 'carddef') return call('/api/site-users/account/payments/' + encodeURIComponent(id), 'PUT', { makeDefaultPaymentCard: true }).then(function (r) {
          if (!r.ok) return say('payment', GEN);
          reload().then(function () { say('payment', 'Your card has been saved.'); var cb = G('payment').querySelector('[data-a="cardadd"]'); if (cb) cb.focus(); });
        }).catch(function () { say('payment', GEN); });
        if (a === 'carddel') {
          var cp = li.querySelector('.idf-acct__links');
          cp.innerHTML = '<span>Delete this card?</span>' + lnk('carddelyes', 'Yes, delete') + lnk('carddelno', 'Cancel');
          cp.querySelector('[data-a="carddelyes"]').focus();
          return;
        }
        if (a === 'carddelno') { paintCards(); var cd = G('payment').querySelector('li[data-id="' + id + '"] [data-a="carddel"]'); if (cd) cd.focus(); return; }
        if (a === 'carddelyes') return call('/api/site-users/account/payments/' + encodeURIComponent(id), 'DELETE').then(function (r) {
          if (!r.ok) { var t = r.data && r.data.errorType; return say('payment', t === 'GATEWAY_NOT_CONNECTED' || t === 'MERCHANT_ACCOUNT_ERROR' ? 'Your card cannot be deleted because of a problem with our payment setup. Please contact us.' : GEN); }
          reload().then(function () { say('payment', 'Your card has been deleted.'); var cb = G('payment').querySelector('[data-a="cardadd"]'); if (cb) cb.focus(); });
        }).catch(function () { say('payment', GEN); });
        if (a === 'add') return addressForm(null, !((up.addressBook || {}).addresses || []).length);
        if (a === 'edit') return addressForm(addrById(id), id === (up.addressBook || {}).defaultShippingAddressId);
        if (a === 'def') {
          var ad = addrById(id); if (!ad) return;
          return call('/api/site-users/account/addresses/' + encodeURIComponent(id) + '?makeDefault=true', 'PUT', ad).then(function (r) {
            if (!r.ok) return say('addresses', GEN);
            reload().then(function () { say('addresses', 'Your address has been saved.'); });
          }).catch(function () { say('addresses', GEN); });
        }
        if (a === 'del') {
          var lp = li.querySelector('.idf-acct__links');
          lp.innerHTML = '<span>Delete this address?</span>' + lnk('delyes', 'Yes, delete') + lnk('delno', 'Cancel');
          lp.querySelector('[data-a="delyes"]').focus();
          return;
        }
        if (a === 'delno') { paintAddresses(); var eb = G('addresses').querySelector('li[data-id="' + id + '"] [data-a="del"]'); if (eb) eb.focus(); return; }
        if (a === 'delyes') return call('/api/site-users/account/addresses/' + encodeURIComponent(id), 'DELETE').then(function (r) {
          if (!r.ok) return say('addresses', GEN);
          reload().then(function () { say('addresses', 'Your address has been deleted.'); var ab = G('addresses').querySelector('[data-a="add"]'); if (ab) ab.focus(); });
        }).catch(function () { say('addresses', GEN); });
      });
      page.addEventListener('click', function (e) {
        var a = e.target.closest('a[data-open]');
        if (!a) return;
        var d = page.querySelector('#' + a.getAttribute('data-open'));
        if (!d) return;
        e.preventDefault(); d.open = true; d.scrollIntoView(); d.querySelector('summary').focus();
      });

      function all(start, acc) {
        return api('/orders?pageSize=100' + (start ? '&pageStart=' + start : '')).then(function (r) { if (!r.ok) throw r.status; return r.json(); }).then(function (d) {
          var res = (d.results || []).filter(Boolean); acc = acc.concat(res);
          return d.hasNextPage && res.length && acc.length < 500 ? all(acc.length, acc) : acc;
        });
      }
      all(0, []).then(function (list) {
        return Promise.all(list.map(function (o) {
          return api('/orders/' + o.id).then(function (r) { return r.ok ? r.json() : null; }).then(function (d) { d = d && (d.order || d); return d && d.id ? d : o; }).catch(function () { return o; });
        }));
      }).then(render).catch(function () { render(null); });

      function itemsHtml(o) {
        var en = o.entries || [];
        if (!en.length) return '';
        return '<ul class="idf-acct__items">' + en.map(function (it) {
          var opts = (it.variantOptions || []).map(function (v) { return /^one size$/i.test(v.value) ? 'one size' : esc(v.name || v.optionName) + ' ' + esc(v.value); });
          if (it.quantity) opts.push('quantity ' + esc(it.quantity));
          var info = opts.join(', ');
          return '<li>' + (it.imageUrl ? '<img src="' + esc(it.imageUrl) + (it.imageUrl.indexOf('?') > -1 ? '' : '?format=300w') + '" alt="' + esc(it.name || it.productName) + '" loading="lazy">' : '<span class="idf-acct__noimg"></span>')
            + '<span><span class="idf-acct__iname">' + esc(it.name || it.productName) + '</span>' + (info ? '<span class="idf-acct__iinfo">' + info.charAt(0).toUpperCase() + info.slice(1) + '</span>' : '') + '</span></li>';
        }).join('') + '</ul>';
      }
      function orderHtml(o, short) {
        var tr = (o.shipmentTrackers || []).filter(function (t) { return t.trackingUrl; });
        var sfx = short ? '-s' : '';
        var links = tr.map(function (t, i) { return '<a href="' + esc(t.trackingUrl) + '" target="_blank" rel="noopener">Track your order' + (tr.length > 1 ? ' (parcel ' + (i + 1) + ')' : '') + '<span class="idf-sr"> (opens in a new window)</span></a>'; }).join('')
          + (short ? '<a href="#idf-order-' + esc(o.id) + '" data-order="' + esc(o.id) + '">Order details<span class="idf-sr"> for order ' + esc(o.orderNumber) + '</span></a>'
            : '<button type="button" class="idf-acct__lnk" data-det aria-expanded="false" aria-controls="idf-det-' + esc(o.id) + '"><span data-t>Order details</span><span class="idf-sr"> for order ' + esc(o.orderNumber) + '</span></button>');
        return '<article class="idf-acct__order"' + (short ? '' : ' id="idf-order-' + esc(o.id) + '" tabindex="-1"') + ' aria-labelledby="idf-o-' + esc(o.id) + sfx + '"><div class="idf-acct__ohead"><h3 id="idf-o-' + esc(o.id) + sfx + '">Order ' + esc(o.orderNumber) + '</h3><span class="idf-acct__chip">' + status(o) + '</span></div>'
          + '<p class="idf-acct__ometa">' + (o.submittedOn ? day(o.submittedOn) : '') + (o.grandTotal ? '<span>' + money(o.grandTotal) + '</span>' : '') + '</p>'
          + (short ? '' : itemsHtml(o)) + '<p class="idf-acct__links">' + links + '</p>' + (short ? '' : detHtml(o)) + '</article>';
      }
      function detHtml(o) {
        var rows = [['Subtotal', o.subtotal], ['Shipping', o.shippingTotal], ['Discounts', num(o.discountTotal) ? o.discountTotal : null], ['Tax', o.taxTotal], ['Total', o.grandTotal], ['Refunded', num(o.refundTotal) ? o.refundTotal : null]]
          .filter(function (r) { return r[1] && money(r[1]); });
        var sa = o.shippingAddress;
        return '<div class="idf-acct__det" id="idf-det-' + esc(o.id) + '" hidden>'
          + (rows.length ? '<dl class="idf-acct__dl">' + rows.map(function (r) { return '<div><dt>' + r[0] + '</dt><dd>' + (r[0] === 'Discounts' ? '-' : '') + money(r[1]) + '</dd></div>'; }).join('') + '</dl>' : '')
          + (o.shippingOptionName ? '<dl class="idf-acct__dl"><div><dt>Shipping method</dt><dd>' + esc(o.shippingOptionName) + '</dd></div></dl>' : '')
          + (sa && sa.line1 ? '<dl class="idf-acct__dl"><div><dt>Shipping address</dt><dd>' + adrLines(sa) + '</dd></div></dl>' : '')
          + '</div>';
      }
      function showDet(btn, on) {
        var d = document.getElementById(btn.getAttribute('aria-controls'));
        if (!d) return;
        d.hidden = !on; btn.setAttribute('aria-expanded', on ? 'true' : 'false');
        btn.querySelector('[data-t]').textContent = on ? 'Hide order details' : 'Order details';
      }
      page.addEventListener('click', function (e) {
        var b = e.target.closest('button[data-det]');
        if (b) return showDet(b, b.getAttribute('aria-expanded') !== 'true');
        var a = e.target.closest('a[data-order]');
        if (!a) return;
        e.preventDefault();
        openOrder(a.getAttribute('data-order'));
      });
      var openOrder = function () {};
      function render(orders) {
        var err = orders === null;
        var tm = function (o) { return new Date(o.submittedOn || 0).getTime() || 0; };
        orders = (orders || []).slice().sort(function (a, b) { return tm(b) - tm(a); });
        var none = '<p>You have not placed an order yet.</p>';
        slot('latest').innerHTML = err ? '<p>Your orders could not be loaded. Please reload the page.</p>' : orders.length ? orders.slice(0, 3).map(function (o) { return orderHtml(o, true); }).join('') : none;
        var box = slot('orders');
        if (err) box.innerHTML = '<p>Your orders could not be loaded. Please reload the page.</p>';
        else if (!orders.length) box.innerHTML = '<p>You have no orders yet.</p><p class="idf-acct__links"><a href="/shop">Go to the shop</a></p>';
        else {
          var now = new Date(), yrs = [];
          for (var y = now.getFullYear() - 1; y >= 2015; y--) yrs.push(y);
          box.innerHTML = (yrs.length ? '<div class="idf-acct__filter"><label for="idf-o-year" class="idf-acct__label">Show orders from</label><div class="idf-acct__select"><select id="idf-o-year"><option value="12">The last 12 months</option>' + yrs.map(function (y) { return '<option value="' + y + '">' + y + '</option>'; }).join('') + '</select><span aria-hidden="true">' + ICON.expand + '</span></div></div>' : '')
            + '<div class="idf-acct__olist" aria-live="polite"></div>';
          var out = box.querySelector('.idf-acct__olist'), sel = box.querySelector('select');
          var show = function () {
            var v = sel ? sel.value : '12', from = new Date(); from.setFullYear(from.getFullYear() - 1);
            var pick = orders.filter(function (o) { var d = new Date(o.submittedOn); return v === '12' ? d >= from : d.getFullYear() === +v; });
            out.innerHTML = pick.length ? pick.map(function (o) { return orderHtml(o); }).join('') : '<p>You have no orders from this period.</p>';
          };
          if (sel) sel.addEventListener('change', show);
          show();
          openOrder = function (id) {
            var o = orders.filter(function (x) { return x.id === id; })[0];
            if (!o) return;
            var from = new Date(); from.setFullYear(from.getFullYear() - 1);
            var d = new Date(o.submittedOn);
            if (sel) { sel.value = d >= from ? '12' : String(d.getFullYear()); show(); }
            var sec = page.querySelector('#orders'); sec.open = true;
            var art = document.getElementById('idf-order-' + id);
            if (!art) return;
            var b = art.querySelector('button[data-det]'); if (b) showDet(b, true);
            art.scrollIntoView(); art.focus();
          };
        }
        var ret = orders.filter(function (o) { return num(o.refundTotal) > 0; });
        slot('returns').innerHTML = err ? '<p>Your refunds could not be loaded. Please reload the page.</p>' : ret.length ? '<ul class="idf-acct__plain">' + ret.map(function (o) {
          var part = num(o.grandTotal) > num(o.refundTotal);
          return '<li><a href="#idf-order-' + esc(o.id) + '" data-order="' + esc(o.id) + '">Order ' + esc(o.orderNumber) + '</a>: ' + money(o.refundTotal) + ' ' + (part ? 'partly refunded' : 'refunded') + '</li>';
        }).join('') + '</ul>' : '<p>You currently have no refunds. When we have refunded an order, or part of one, you will see it here.</p>';
        var TY = [[/t-shirt|tee\b/i, 'T-shirts'], [/hoodie/i, 'Hoodies'], [/beanie/i, 'Beanies'], [/\bcap\b|snapback/i, 'Caps']];
        var sizes = {}, order = [];
        orders.forEach(function (o) {
          if (/CANCEL/i.test(o.state || '')) return;
          (o.entries || []).forEach(function (it) {
            var nm = it.name || it.productName || '';
            var sz = (it.variantOptions || []).filter(function (v) { return /size/i.test(v.name || v.optionName || ''); })[0];
            if (!sz || /one size/i.test(sz.value)) return;
            var t = TY.filter(function (x) { return x[0].test(nm); })[0];
            var k = (/women/i.test(nm) ? 'Women’s ' + (t ? t[1].toLowerCase() : 'items') : (t ? t[1] : 'Other items'));
            if (!sizes[k]) { sizes[k] = []; order.push(k); }
            if (sizes[k].indexOf(sz.value) < 0) sizes[k].push(sz.value);
          });
        });
        slot('sizes').innerHTML = err ? '<p>Your sizes could not be loaded. Please reload the page.</p>' : order.length ? '<p>These are the sizes from your orders.</p><dl class="idf-acct__dl">' + order.map(function (k) { return '<div><dt>' + esc(k) + '</dt><dd>' + sizes[k].map(esc).join(', ') + '</dd></div>'; }).join('') + '</dl>' : '<p>Your sizes will show here once you have placed an order.</p>';
      }

      function favList() {
        var box = slot('favs'), F = favs();
        if (!F.length) { box.innerHTML = '<p>You currently have no favourites. To add favourites click/tap the heart icon on a product image and it will be shown here.</p><p class="idf-acct__note">Your favourites are saved in this browser.</p>'; return; }
        var bases = []; F.forEach(function (f) { var b = shopBase(f.u); if (bases.indexOf(b) < 0) bases.push(b); });
        Promise.all(bases.map(function (b) { return fetch(b + '?format=json', { credentials: 'same-origin' }).then(function (r) { return r.json(); }).catch(function () { return {}; }); })).then(function (js) {
          var by = {};
          js.forEach(function (j) { (j.items || []).forEach(function (it) { by[it.fullUrl] = it; }); });
          box.innerHTML = '<p class="idf-acct__note">Your favourites are saved in this browser.</p><ul class="idf-pdp__cards idf-acct__favs">' + F.map(function (f) {
            var it = by[f.u], p = it && it.variants && it.variants[0] ? it.variants[0].priceMoney : null;
            var img = (it && ((it.items && it.items[0] && it.items[0].assetUrl) || it.assetUrl)) || f.i || '';
            var t = (it && it.title) || f.t || '';
            return '<li class="idf-pdp__card"><a href="' + esc(f.u) + '"><span class="idf-pdp__cardimg">' + (img ? '<img src="' + esc(img) + '?format=500w" alt="' + esc(t) + '" loading="lazy">' : '') + '</span><span class="idf-pdp__cardname">' + esc(t) + '</span>' + (p ? '<span class="idf-pdp__cardprice">' + esc(p.currency + ' ' + Number(p.value).toFixed(2)) + '</span>' : '') + '</a>'
              + '<button class="idf-heart" type="button" aria-pressed="true" data-u="' + esc(f.u) + '" aria-label="Remove ' + esc(t) + ' from favourites">' + FAV_F + '</button></li>';
          }).join('') + '</ul>';
        });
      }
      slot('favs').addEventListener('click', function (e) {
        var b = e.target.closest('button[data-u]');
        if (!b) return;
        toggleFav({ u: b.getAttribute('data-u') });
        favList();
        var s = page.querySelector('#favourites summary'); if (s) s.focus();
      });
      favList();

      page.querySelector('.idf-acct__out').addEventListener('click', function () {
        this.disabled = true;
        api('/session?cloneCart=false', 'DELETE').catch(function () {}).then(function () { location.assign('/'); });
      });
    }
  }
```

### 2.31 Log ind, nulstil adgangskode og opret konto

Squarespaces sider til log ind, nulstil adgangskode og opret konto får Space Grotesk, sitets overskrifter og lock-ikonet. Der ændres kun CSS, og der kommer ingen nye elementer.

```
  function account() {
    var LOCK = 'url("data:image/svg+xml,' + encodeURIComponent('<svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M240-80q-33 0-56.5-23.5T160-160v-400q0-33 23.5-56.5T240-640h40v-80q0-83 58.5-141.5T480-920q83 0 141.5 58.5T680-720v80h40q33 0 56.5 23.5T800-560v400q0 33-23.5 56.5T720-80H240Zm0-80h480v-400H240v400Zm240-120q33 0 56.5-23.5T560-360q0-33-23.5-56.5T480-440q-33 0-56.5 23.5T400-360q0 33 23.5 56.5T480-280ZM360-640h240v-80q0-50-35-85t-85-35q-50 0-85 35t-35 85v80ZM240-160v-400 400Z"/></svg>') + '")';
    var CSS = ':root{--idf-lock:' + LOCK + '}' + ":root {--w: 100vw;--x: tan(atan2(var(--w), 1px));--t: 0;--ua: calc(max(var(--x), 320) / 390 * (1 - var(--t)) * 0.0625rem);--ub: calc(var(--t) * var(--x) / 1280 * 0.0625rem);}@media (min-width: 1025px) { :root { --t: 1; } }* { font-family: \"Space Grotesk\", sans-serif !important; border-radius: 0 !important; box-shadow: none !important; }div:has(> h1) { width: calc(374 * var(--ua) + 480 * var(--ub)) !important; max-width: calc(100% - calc(16 * var(--ua) + 48 * var(--ub))); box-sizing: border-box; padding: calc(8 * var(--ua) + 16 * var(--ub)) !important; background: #fff !important; color: #000; text-align: left !important; }h1 { margin: 0 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; text-align: center !important; font-weight: 700 !important; font-size: calc(24 * var(--ua) + 36 * var(--ub)) !important; line-height: calc(32 * var(--ua) + 42 * var(--ub)) !important; letter-spacing: calc(0 * var(--ua) + -1.08 * var(--ub)) !important; color: #000 !important; }form div:has(> input) { display: flex; align-items: center; box-sizing: border-box; height: calc(40 * var(--ua) + 64 * var(--ub)) !important; padding: 0 calc(7 * var(--ua) + 14 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid #CFC4C5 !important; background: #fff !important; margin: 0 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; }form div:has(> div > input) { margin: 0 !important; padding: 0 !important; border: 0 !important; }input { width: 100%; height: 100% !important; border: 0 !important; background: transparent !important; padding: 0 !important; font-weight: 400 !important; font-size: calc(16 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 28 * var(--ub)) !important; color: #000 !important; }input::placeholder { color: #737373 !important; opacity: 1; }input:-webkit-autofill { -webkit-box-shadow: 0 0 0 100vmax #fff inset !important; -webkit-text-fill-color: #000; }button { display: flex !important; align-items: center; justify-content: center; width: 100%; height: calc(48 * var(--ua) + 64 * var(--ub)) !important; margin: 0 !important; padding: 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; border: 0 !important; background: #000 !important; color: #fff !important; font-weight: 700 !important; font-size: calc(14 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(20 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: uppercase; cursor: pointer; }button span { font: inherit !important; }button[hidden] { display: none !important; }footer { display: flex; justify-content: space-between; flex-wrap: wrap; gap: calc(8 * var(--ua) + 16 * var(--ub)); margin-top: calc(8 * var(--ua) + 16 * var(--ub)) !important; padding: 0 !important; }footer a, fieldset a { display: inline-flex !important; align-items: center; gap: calc(4 * var(--ua) + 8 * var(--ub)); margin: 0 !important; padding: 0 !important; font-weight: 400 !important; font-size: calc(16 * var(--ua) + 16 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 24 * var(--ub)) !important; letter-spacing: 0 !important; text-transform: none !important; color: #000 !important; text-decoration: none !important; }footer a span, fieldset a * { font: inherit !important; letter-spacing: inherit !important; text-transform: inherit !important; }\n@media not all and (pointer: coarse) {\nfooter a:hover, fieldset a:hover { background: #000 !important; color: #fff !important; }\nfooter a:active, fieldset a:active { background: #000 !important; color: #fff !important; }\nfooter a:active, fieldset a:active { font-weight: 700; }\n}\n@media (pointer: coarse) {\nfooter a.idf-p:not(#idf-p0), fieldset a.idf-p:not(#idf-p0) { background: #000 !important; color: #fff !important; }\n}#user-profile-page-root legend { margin-bottom: calc(8 * var(--ua) + 16 * var(--ub)) !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)) !important; text-transform: uppercase; color: #737373 !important; }#user-profile-page-root div:has(> label + div) { display: flex !important; flex-direction: column !important; align-items: stretch !important; gap: calc(4 * var(--ua) + 8 * var(--ub)); height: auto !important; padding: 0 0 calc(8 * var(--ua) + 16 * var(--ub)) !important; }#user-profile-page-root label { width: auto !important; height: auto !important; white-space: normal !important; overflow: visible !important; font-weight: 700 !important; font-size: calc(12 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(16 * var(--ua) + 28 * var(--ub)) !important; letter-spacing: calc(1.9 * var(--ua) + 3.2 * var(--ub)) !important; text-transform: uppercase; color: #000 !important; }#user-profile-page-root label + div { flex: none !important; width: 100% !important; max-width: none !important; }#user-profile-page-root label + div:not(:has(> input)) { display: flex !important; align-items: center; box-sizing: border-box; height: calc(40 * var(--ua) + 64 * var(--ub)) !important; padding: 0 calc(7 * var(--ua) + 14 * var(--ub)) !important; border: calc(1 * var(--ua) + 2 * var(--ub)) solid #CFC4C5 !important; background: #fff !important; }#user-profile-page-root label + div:not(:has(> input)) > div, #user-profile-page-root label + div:not(:has(> input)) > div > div { height: auto !important; }#user-profile-page-root label + div:not(:has(> input)) > div { flex: 1; font-size: calc(16 * var(--ua) + 20 * var(--ub)) !important; line-height: calc(24 * var(--ua) + 28 * var(--ub)) !important; color: #000 !important; }#user-profile-page-root label + div select { position: absolute; inset: 0; width: 100%; height: 100%; opacity: 0; cursor: pointer; }#user-profile-page-root label + div:has(select) { position: relative; }a:focus-visible, button:focus-visible, form div:has(> input:focus-visible) { outline: 2px solid #000 !important; outline-offset: 3px !important; }input:focus-visible { outline: 0 !important; }a[href*=\"request-reset\"]::before, footer a[href=\"/account/login\"]::before { content: \"\"; flex: none; width: calc(24 * var(--ua) + 32 * var(--ub)); height: calc(24 * var(--ua) + 32 * var(--ub)); background: currentColor; -webkit-mask: var(--idf-lock) center / contain no-repeat; mask: var(--idf-lock) center / contain no-repeat; }\n@media (pointer: coarse) { html, html * { -webkit-tap-highlight-color: transparent !important; } }";
    var H = [[/^Welcome to /, 'Log in to your iDEFY account'], [/^Reset Password$/, 'Change your iDEFY password'], [/^Create Account$/, 'Create your iDEFY account']];
    function fix(doc) {
      if (!doc || !doc.head || !doc.body) return;
      if (!doc.getElementById('idf-acc')) {
        var l = doc.createElement('link'); l.rel = 'stylesheet'; l.href = 'https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap';
        var s = doc.createElement('style'); s.id = 'idf-acc'; s.textContent = CSS;
        doc.head.appendChild(l); doc.head.appendChild(s);
        press(doc);
      }
      doc.querySelectorAll('h1').forEach(function (h) {
        var w = doc.createTreeWalker(h, NodeFilter.SHOW_TEXT), t;
        while ((t = w.nextNode())) {
          var v = t.nodeValue.trim();
          H.forEach(function (p) { if (p[0].test(v)) t.nodeValue = p[1]; });
        }
      });
    }
    function hook(fr) {
      if (fr.dataset.idf) return;
      fr.dataset.idf = '1';
      function on() {
        try {
          var doc = fr.contentDocument; fix(doc);
          if (doc && doc.body) new MutationObserver(function () { fix(doc); }).observe(doc.body, { subtree: true, childList: true, characterData: true });
        } catch (e) {}
      }
      fr.addEventListener('load', on); on();
    }
    function scan() { document.querySelectorAll('iframe[src*="/account/frame"]').forEach(function (fr) { hook(fr); acctWhenReady(0); }); }
    var loginWatch = setInterval(function () {
      if (acctDone) return clearInterval(loginWatch);
      if (/^\/account\/login/.test(location.pathname)) return;
      if (document.querySelector('iframe[src*="/account/frame"]') && /^\/account(\/|$)/.test(location.pathname)) acct();
    }, 500);
    scan();
    new MutationObserver(scan).observe(document.body, { childList: true, subtree: true });
  }
  account();
```

### 2.32 "Basket" i stedet for "cart" i kurven

Ordet "cart" bliver til "basket" i kurven og pop op-vinduet, som i Figma. Kurvens overskrift er "Your basket", og en kunde, der er logget ind, ser sit fornavn, fx "Mary’s basket".

```
  var cartTitle = 'Your basket';
  var BASKET = [[/^Shopping Cart$/, function () { return cartTitle; }], [/^You have nothing in your shopping cart\.$/, 'You have nothing in your shopping basket.'], [/^Added to cart!$/, 'Added to your basket!'], [/^View Cart(\s*\(\d+\))?$/, function (m, n) { return 'View basket' + (n || ''); }]];
  function basketWords() {
    document.querySelectorAll('#sqs-cart-root, .commerce-mini-cart').forEach(function (root) {
      var w = document.createTreeWalker(root, NodeFilter.SHOW_TEXT), n;
      while ((n = w.nextNode())) {
        var t = n.nodeValue.trim();
        if (t === 'Your basket' && cartTitle !== t && n.parentElement && n.parentElement.closest('.cart-title')) { n.nodeValue = n.nodeValue.replace(t, cartTitle); continue; }
        if (!/cart/i.test(t)) continue;
        BASKET.forEach(function (r) { if (r[0].test(t)) n.nodeValue = n.nodeValue.replace(t, t.replace(r[0], r[1])); });
      }
      if (root.id === 'sqs-cart-root') {
        root.querySelectorAll('.cart-title').forEach(function (h) { if (h.getAttribute('aria-level') !== '1') h.setAttribute('aria-level', '1'); });
        root.querySelectorAll('p[aria-label]:not([role])').forEach(function (p) { if (p.getAttribute('aria-label').trim() === p.textContent.trim()) p.removeAttribute('aria-label'); });
      }
      root.querySelectorAll('[aria-label*="Cart"], [aria-label*="cart"]').forEach(function (e) {
        e.setAttribute('aria-label', e.getAttribute('aria-label').replace(/Shopping Cart/g, cartTitle).replace(/\bCart\b/g, 'Basket').replace(/\bcart\b/g, 'basket'));
      });
    });
  }
```

### 2.33 Tallet på kurv-ikonet

Tallet på kurv-ikonet i sidehovedet viser, hvor mange varer der er i kurven. Det hentes fra Squarespaces egen kurvtæller.

```
  function cartCount() {
    var a = document.querySelector('.idf-header a[href="/cart"]'); if (!a) return;
    var q = document.querySelector('.sqs-cart-quantity'), n = q ? parseInt(q.textContent, 10) || 0 : 0;
    var s = a.querySelector('.idf-icon__n');
    if (!s) { s = document.createElement('span'); s.className = 'idf-icon__n'; s.setAttribute('aria-hidden', 'true'); a.appendChild(s); a.classList.add('idf-icon--basket'); }
    var t = n > 0 ? String(n) : ''; if (s.textContent !== t) s.textContent = t;
    var l = n > 0 ? 'Basket, ' + n + (n === 1 ? ' item' : ' items') : 'Basket'; if (a.getAttribute('aria-label') !== l) a.setAttribute('aria-label', l);
  }
  cartCount();
  new MutationObserver(cartCount).observe(document.documentElement, { childList: true, subtree: true, characterData: true });
  basketWords();
  if (location.pathname === '/cart' || location.pathname === '/cart/') {
    fetch('/account/frame', { credentials: 'same-origin', cache: 'no-store' }).then(function (r) { return r.text(); }).then(function (h) {
      var b = new DOMParser().parseFromString(h, 'text/html').getElementById('bootstrap-data');
      var j = b ? JSON.parse(b.textContent) : null;
      var f = j && j.userProfile && j.userProfile.id && j.userProfile.name && String(j.userProfile.name.firstName || '').trim();
      if (f) { cartTitle = f + '’s basket'; basketWords(); }
    }).catch(function () {});
  }
  new MutationObserver(function () { if (document.querySelector('#sqs-cart-root, .commerce-mini-cart')) basketWords(); }).observe(document.documentElement, { childList: true, subtree: true, characterData: true });
```

### 2.34 "Continue shopping" og shoplinks

Knappen "Continue shopping" i kurven peger på forsiden hos Squarespace. Koden sender den til det valgte områdes butiksside i stedet.

```
  ['pointerover', 'focusin', 'click'].forEach(function (t) {
    document.addEventListener(t, function (e) {
      var a = e.target.closest && e.target.closest('a.cart-continue-button');
      if (a && a.getAttribute('href') !== shopBase()) a.setAttribute('href', shopBase());
    }, true);
  });
```

### 2.35 Kontaktformularens skjulte felter og start af koden

Kontaktformularen har to skjulte felter, som ingen besøgende ser: Squarespaces spamfælde og Googles reCAPTCHA. De får et navn, så tilgængelighedstjekket WAVE ikke melder fejl. Til sidst står den linje, der starter koden, når siden er indlæst.

```
  function hiddenFieldNames() {
    document.querySelectorAll('[aria-hidden="true"] > input[tabindex="-1"]:not([aria-label])').forEach(function (i) { i.setAttribute('aria-label', 'Leave this field empty'); });
    document.querySelectorAll('textarea.g-recaptcha-response:not([aria-label])').forEach(function (t) { t.setAttribute('aria-label', 'reCAPTCHA response'); });
  }
  hiddenFieldNames();
  new MutationObserver(hiddenFieldNames).observe(document.documentElement, { childList: true, subtree: true });

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', mount); else mount();
})();
</script>
```

## 3. Forsiden

Kodeblokken på forsiden. Forsiden er én kodeblok i Squarespace med topbilledet, de to kollektioner, filosofien og donationerne. Billedskiftet i topbilledet styres af Footer code (2.23).

### 3.1 Topbilledet (hero)

Topbilledet med logoet, ordet i boksen, "Enough is enough", "Est. 2015 in Denmark." og knappen "Join the movement: shop now". Billederne skifter med koden i Footer code (2.23).

```
<div class="idf idf-page idf-home">
<section class="idf-hero" aria-labelledby="idf-home-h1">
<div class="idf-hero__media">
<img class="idf-hero__img idf-hero__img--base" src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=1000w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=1000w 1000w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=1500w 1500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/9e7f3546-12fa-4b5c-9e27-a1a51fe42b27/violence-black-white.jpg?format=2500w 2500w" sizes="100vw" alt="Black and white photo of a young man pressed against a brick wall, grabbed by the collar while someone raises a fist at him" fetchpriority="high">
<span class="idf-hero__shade"></span>
<div class="idf-hero__good">
<img class="idf-hero__img idf-hero__img--top" src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=1000w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=1000w 1000w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=1500w 1500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f53647d6-431d-400a-b775-6c2e80ba2a4e/violence-happy.jpg?format=2500w 2500w" sizes="100vw" alt="Black and white photo of a group of people laughing and taking a selfie together on a rooftop" fetchpriority="high">
<span class="idf-hero__shade"></span>
</div>
</div>
<button class="idf-hero__pause" type="button" aria-label="Pause image rotation" hidden><span class="idf-hero__ico"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M520-200v-560h240v560H520Zm-320 0v-560h240v560H200Zm400-80h80v-400h-80v400Zm-320 0h80v-400h-80v400Zm0-400v400-400Zm320 0v400-400Z"/></svg></span><span class="idf-hero__ico" hidden><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M320-200v-560l440 280-440 280Zm80-280Zm0 134 210-134-210-134v268Z"/></svg></span></button>
<div class="idf-hero__text">
<p class="idf-hero__tag" aria-hidden="true">harmony</p>
<h1 id="idf-home-h1">Enough is enough</h1>
<p class="idf-hero__est">Est. 2015 in Denmark</p>
</div>
</section>
<div class="idf-home__content">
<a class="idf-cta" href="/shop">
<span class="idf-cta__text">
<span class="idf-cta__kicker">t-shirts, hoodies, caps and beanies</span>
<span class="idf-cta__title">Join the movement: shop now</span>
</span>
<span class="idf-cta__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M647-440H160v-80h487L423-744l57-56 320 320-320 320-57-56 224-224Z"/></svg></span>
</a>
<div class="idf-home__colls">
<div class="idf-home__head">
<h2>Two collections</h2>
<p>quiet - loud</p>
</div>
```

### 3.2 Kollektionerne EmbroiD og GraphiD

De to kollektioner EmbroiD (quiet) og GraphiD (loud), hver med billeder af en T-shirt, en hoodie, en cap og en beanie og et link til kollektionens side i shoppen.

```
<section class="idf-coll idf-coll--embroid" aria-labelledby="idf-coll-embroid">
<div class="idf-coll__bar">
<h3 id="idf-coll-embroid"><span>The</span> <span class="idf-coll__logo"><svg aria-hidden="true" focusable="false" viewBox="0 -23.9 6489.4 1242.8"><g fill="#ffffff"><path d="M0.0 0.0L0.0 1195.0L778.4 1195.0L778.4 990.1L225.3 990.1L225.3 694.8L720.4 694.8L720.4 489.9L225.3 489.9L225.3 204.8L768.2 204.8L768.2 0.0L0.0 0.0Z"/><path d="M907.5 348.2L907.5 1195.0L1122.6 1195.0L1122.6 694.8Q1122.6 607.7 1162.7 560.7Q1202.8 513.8 1276.2 513.8Q1341.1 513.8 1376.9 548.8Q1412.8 583.8 1412.8 653.8L1412.8 1195.0L1627.9 1195.0L1627.9 694.8Q1627.9 607.7 1668.0 560.7Q1708.1 513.8 1781.5 513.8Q1846.4 513.8 1882.3 548.8Q1918.1 583.8 1918.1 653.8L1918.1 1195.0L2133.2 1195.0L2133.2 638.4Q2133.2 536.0 2094.8 468.6Q2056.4 401.1 1992.4 367.8Q1928.4 334.6 1849.8 334.6Q1752.5 334.6 1699.6 370.4Q1646.7 406.3 1617.7 460.9L1586.9 460.9Q1557.9 404.5 1503.3 369.5Q1448.6 334.6 1358.2 334.6Q1274.5 334.6 1223.3 366.1Q1172.1 397.7 1149.9 440.4L1119.2 440.4L1119.2 348.2L907.5 348.2Z"/><path d="M2595.2 1179.6Q2656.6 1218.9 2771.0 1218.9Q2873.4 1218.9 2960.5 1168.5Q3047.6 1118.1 3100.5 1020.8Q3153.4 923.5 3153.4 785.2L3153.4 757.9Q3153.4 619.6 3100.5 522.3Q3047.6 425.0 2960.5 374.7Q2873.4 324.3 2771.0 324.3Q2694.2 324.3 2642.1 342.2Q2590.0 360.2 2558.5 387.5Q2526.9 414.8 2508.1 445.5L2477.4 445.5L2477.4 0.0L2262.3 0.0L2262.3 1195.0L2474.0 1195.0L2474.0 1092.5L2504.7 1092.5Q2533.7 1140.3 2595.2 1179.6ZM2871.7 967.0Q2805.1 1031.1 2706.1 1031.1Q2607.1 1031.1 2540.5 967.0Q2474.0 903.0 2474.0 780.1L2474.0 763.0Q2474.0 640.1 2540.5 576.1Q2607.1 512.1 2706.1 512.1Q2806.9 512.1 2872.6 576.1Q2938.3 640.1 2938.3 763.0L2938.3 780.1Q2938.3 903.0 2871.7 967.0Z"/><path d="M3282.5 348.2L3282.5 1195.0L3497.6 1195.0L3497.6 713.5Q3497.6 623.1 3550.5 579.5Q3603.4 536.0 3685.4 536.0L3791.2 536.0L3791.2 344.8L3688.8 344.8Q3630.7 344.8 3587.2 368.7Q3543.7 392.6 3524.9 443.8L3494.2 443.8L3494.2 348.2L3282.5 348.2Z"/><path d="M4137.1 1167.6Q4237.8 1218.9 4364.1 1218.9Q4490.5 1218.9 4591.2 1167.6Q4691.9 1116.4 4749.9 1019.1Q4808.0 921.8 4808.0 785.2L4808.0 757.9Q4808.0 621.4 4749.9 524.0Q4691.9 426.7 4591.2 375.5Q4490.5 324.3 4364.1 324.3Q4237.8 324.3 4137.1 375.5Q4036.4 426.7 3978.3 524.0Q3920.3 621.4 3920.3 757.9L3920.3 785.2Q3920.3 921.8 3978.3 1019.1Q4036.4 1116.4 4137.1 1167.6ZM4528.0 963.6Q4463.1 1027.7 4364.1 1027.7Q4265.1 1027.7 4200.2 963.6Q4135.4 899.6 4135.4 780.1L4135.4 763.0Q4135.4 643.5 4200.2 579.5Q4265.1 515.5 4364.1 515.5Q4464.9 515.5 4528.9 579.5Q4592.9 643.5 4592.9 763.0L4592.9 780.1Q4592.9 899.6 4528.0 963.6Z"/><path d="M4977.2 211.6Q5017.3 249.2 5075.3 249.2Q5135.1 249.2 5174.4 211.6Q5213.6 174.1 5213.6 112.6Q5213.6 51.2 5174.4 13.6Q5135.1 -23.9 5075.3 -23.9Q5017.3 -23.9 4977.2 13.6Q4937.1 51.2 4937.1 112.6Q4937.1 174.1 4977.2 211.6ZM4967.8 348.2L4967.8 1195.0L5182.9 1195.0L5182.9 348.2L4967.8 348.2Z"/><g transform="translate(4851.4 0)"><path d="M 1005.5,1187.1 C 1025.9,1194.5 1022.0,1194.7 758.8,1194.8 L 491.3,1195.0 L 491.3,0.0 L 799.1,0.0 C 1088.6,0.0 1107.0,0.4 1109.0,7.3 C 1118.4,39.2 1187.7,338.7 1195.1,378.9 C 1201.4,413.7 1201.6,463.7 1195.5,485.5 C 1192.9,494.9 1183.3,511.1 1174.2,521.5 C 1140.7,559.5 1094.2,568.5 1047.1,546.0 C 1018.9,532.7 984.6,498.9 970.1,470.6 C 958.4,447.6 941.8,382.6 938.6,346.5 C 936.6,324.4 936.1,315.0 931.8,312.5 C 928.6,310.8 923.4,312.5 914.3,315.7 C 913.2,316.1 912.2,316.5 911.1,316.8 C 898.9,321.1 881.7,324.6 872.9,324.7 C 855.9,324.8 808.7,307.8 790.4,295.1 C 784.3,290.8 778.5,287.3 777.4,287.3 C 776.3,287.3 774.4,327.1 773.2,375.8 C 771.5,446.6 768.9,475.1 760.5,518.4 C 722.4,715.4 653.7,914.9 574.2,1059.8 C 564.8,1076.9 559.0,1090.9 561.4,1090.9 C 567.9,1090.9 620.2,1031.0 641.6,998.9 C 692.9,922.1 741.7,796.6 771.9,664.1 C 775.5,648.1 782.9,618.4 788.3,598.1 L 798.0,561.1 L 808.8,579.7 C 823.0,603.9 860.4,641.6 888.9,660.5 C 902.1,669.3 910.5,677.6 908.9,680.3 C 907.4,682.8 900.8,692.9 894.2,702.6 C 874.7,731.4 869.1,751.8 868.9,795.3 C 868.7,842.7 878.3,871.8 903.4,900.3 L 919.7,918.9 L 903.0,935.1 C 893.9,944.1 881.3,961.7 875.2,974.3 C 859.9,1005.4 859.3,1053.3 873.8,1085.4 C 891.6,1125.2 942.0,1164.1 1005.5,1187.1 Z"/><path d="M 1570.5,949.1 C 1562.0,951.5 1552.3,953.2 1548.8,953.0 C 1545.3,952.7 1503.2,949.1 1455.1,944.9 C 1407.0,940.7 1311.5,932.4 1242.8,926.5 C 949.5,901.1 959.7,902.7 933.9,877.8 C 884.3,829.8 894.2,726.1 951.1,696.5 C 954.6,694.7 957.3,693.1 960.1,691.8 C 978.2,683.1 1001.0,684.3 1267.5,698.8 C 1284.0,699.7 1301.4,700.6 1319.8,701.6 C 1387.4,705.3 1476.5,709.7 1517.9,711.4 C 1581.6,714.1 1595.3,715.8 1607.4,722.8 C 1629.3,735.4 1636.2,753.4 1636.2,797.3 C 1635.9,891.9 1616.7,936.3 1570.5,949.1 Z"/><path d="M 1617.2,668.1 C 1606.2,675.3 1557.0,675.9 1457.2,670.0 C 1426.3,668.1 1317.6,662.7 1215.7,657.9 C 1113.8,653.0 1013.7,646.2 993.3,642.8 C 932.6,632.6 888.9,611.0 856.6,575.1 C 835.5,551.8 824.8,529.1 817.9,492.9 C 812.7,465.9 812.8,455.2 818.3,407.1 C 821.9,376.8 825.3,351.6 826.0,350.9 C 826.6,350.3 837.1,351.6 849.2,353.9 C 861.4,356.2 880.6,358.1 892.1,358.1 L 912.9,358.1 L 910.4,380.0 C 902.3,448.9 956.1,538.5 1025.1,570.8 C 1053.3,584.0 1058.3,585.0 1097.1,585.0 C 1134.0,584.9 1141.1,583.7 1159.8,573.8 C 1198.9,553.3 1225.0,515.6 1234.0,466.8 L 1239.1,439.3 L 1431.3,438.2 L 1623.5,437.1 L 1630.9,448.4 C 1637.4,458.3 1638.3,470.3 1638.3,547.4 C 1638.3,641.5 1635.8,655.9 1617.2,668.1 Z"/><path d="M 1364.4,1184.2 C 1335.2,1190.3 1249.6,1192.4 1213.6,1188.0 C 1053.8,1168.4 957.0,1138.8 922.8,1098.8 C 879.6,1048.4 891.1,977.0 947.1,948.3 C 968.5,937.4 979.8,937.6 1147.0,953.6 C 1229.7,961.5 1419.1,978.7 1485.5,984.4 C 1557.7,990.6 1571.5,995.0 1576.2,1013.4 C 1580.5,1030.8 1558.7,1069.2 1526.2,1101.3 C 1481.0,1146.0 1434.8,1169.7 1364.4,1184.2 Z"/><path d="M 1614.1,315.7 C 1604.5,324.7 1603.6,324.8 1424.7,324.8 L 1245.0,324.8 L 1232.3,313.3 C 1221.3,303.4 1218.2,295.4 1209.1,254.0 C 1203.4,227.7 1194.1,186.4 1188.6,162.4 C 1173.3,96.4 1162.3,45.5 1159.5,27.8 C 1158.1,19.1 1155.8,9.0 1154.5,5.4 C 1152.2,-0.2 1161.3,-0.7 1239.0,1.2 C 1336.6,3.8 1369.8,9.2 1421.1,31.2 C 1504.9,67.1 1559.6,117.4 1597.8,193.6 C 1625.1,248.1 1631.9,299.0 1614.1,315.7 Z"/></g></g></svg><span class="idf-sr">EmbroiD</span></span></h3>
<p>Collection (quiet)</p>
</div>
<ul class="idf-coll__grid">
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/d79a1c52-3d48-4c32-a56e-9fa4c478a6b5/embroid-t-shirt-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/d79a1c52-3d48-4c32-a56e-9fa4c478a6b5/embroid-t-shirt-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/d79a1c52-3d48-4c32-a56e-9fa4c478a6b5/embroid-t-shirt-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/d79a1c52-3d48-4c32-a56e-9fa4c478a6b5/embroid-t-shirt-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/d79a1c52-3d48-4c32-a56e-9fa4c478a6b5/embroid-t-shirt-model.png?format=1000w 1000w" sizes="23vw" alt="A smiling man wearing the black EmbroiD T-shirt with a small white iDEFY logo on the chest" loading="lazy"><span>T-shirt</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/00630765-d27f-4751-847e-5b02734034e4/embroid-hoodie-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/00630765-d27f-4751-847e-5b02734034e4/embroid-hoodie-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/00630765-d27f-4751-847e-5b02734034e4/embroid-hoodie-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/00630765-d27f-4751-847e-5b02734034e4/embroid-hoodie-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/00630765-d27f-4751-847e-5b02734034e4/embroid-hoodie-model.png?format=1000w 1000w" sizes="23vw" alt="A smiling woman wearing the white EmbroiD hoodie with a small black iDEFY logo on the chest" loading="lazy"><span>Hoodie</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/094aed99-aac6-4037-88cf-7b14a5e2edb4/embroid-cap-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/094aed99-aac6-4037-88cf-7b14a5e2edb4/embroid-cap-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/094aed99-aac6-4037-88cf-7b14a5e2edb4/embroid-cap-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/094aed99-aac6-4037-88cf-7b14a5e2edb4/embroid-cap-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/094aed99-aac6-4037-88cf-7b14a5e2edb4/embroid-cap-model.png?format=1000w 1000w" sizes="23vw" alt="A man wearing the white EmbroiD cap with a small black iDEFY logo on the front" loading="lazy"><span>Cap</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b357d177-eae8-4318-96c8-027f5f4401bd/embroid-beanie-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b357d177-eae8-4318-96c8-027f5f4401bd/embroid-beanie-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b357d177-eae8-4318-96c8-027f5f4401bd/embroid-beanie-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b357d177-eae8-4318-96c8-027f5f4401bd/embroid-beanie-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b357d177-eae8-4318-96c8-027f5f4401bd/embroid-beanie-model.png?format=1000w 1000w" sizes="23vw" alt="A woman wearing the white EmbroiD beanie with a small black iDEFY logo on the cuff" loading="lazy"><span>Beanie</span></li>
</ul>
<a class="idf-coll__link" href="/shop/embroid">Check out this collection now<span class="idf-sr">: The EmbroiD Collection</span><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m216-160-56-56 464-464H360v-80h400v400h-80v-264L216-160Z"/></svg></a>
</section>
<section class="idf-coll idf-coll--graphid" aria-labelledby="idf-coll-graphid">
<div class="idf-coll__bar">
<h3 id="idf-coll-graphid"><span>The</span> <span class="idf-coll__logo"><svg aria-hidden="true" focusable="false" viewBox="0 -23.9 6243.6 1560.3"><g fill="#ffffff"><path d="M217.6 1163.4Q317.5 1218.9 440.4 1218.9Q532.6 1218.9 585.5 1196.7Q638.4 1174.5 664.9 1142.0Q691.3 1109.6 703.3 1080.6L734.0 1080.6L734.0 1195.0L942.3 1195.0L942.3 583.8L437.0 583.8L437.0 775.0L720.4 775.0L720.4 792.1Q720.4 891.1 664.0 956.0Q607.7 1020.8 484.8 1020.8Q361.9 1020.8 293.6 944.9Q225.3 868.9 225.3 744.3L225.3 450.6Q225.3 324.3 293.6 250.9Q361.9 177.5 481.4 177.5Q561.6 177.5 614.5 207.4Q667.4 237.2 693.9 288.5Q720.4 339.7 720.4 402.8L720.4 416.5L942.3 416.5L942.3 409.7Q942.3 209.9 821.9 93.0Q701.6 -23.9 481.4 -23.9Q259.4 -23.9 129.7 99.8Q0.0 223.6 0.0 454.1L0.0 740.9Q0.0 894.5 58.8 1001.2Q117.7 1107.9 217.6 1163.4Z"/><path d="M1071.4 348.2L1071.4 1195.0L1286.5 1195.0L1286.5 713.5Q1286.5 623.1 1339.4 579.5Q1392.3 536.0 1474.3 536.0L1580.1 536.0L1580.1 344.8L1477.7 344.8Q1419.6 344.8 1376.1 368.7Q1332.6 392.6 1313.8 443.8L1283.0 443.8L1283.0 348.2L1071.4 348.2Z"/><path d="M1864.5 1187.3Q1936.2 1218.9 2026.7 1218.9Q2115.5 1218.9 2166.7 1193.2Q2217.9 1167.6 2241.8 1134.3Q2265.7 1101.1 2272.5 1080.6L2305.0 1080.6L2305.0 1082.3Q2305.0 1133.5 2345.9 1164.2Q2386.9 1195.0 2450.1 1195.0L2593.5 1195.0L2593.5 1017.4L2525.2 1017.4Q2477.4 1017.4 2477.4 966.2L2477.4 650.4Q2477.4 491.6 2380.1 408.0Q2282.8 324.3 2115.5 324.3Q2006.2 324.3 1930.2 357.6Q1854.3 390.9 1809.0 444.7Q1763.8 498.4 1743.3 563.3L1941.3 629.9Q1953.3 571.8 1992.5 535.1Q2031.8 498.4 2112.0 498.4Q2194.0 498.4 2231.5 536.8Q2269.1 575.3 2269.1 635.0L2269.1 682.8L2036.9 682.8Q1941.3 682.8 1867.1 712.7Q1792.8 742.6 1751.0 801.5Q1709.2 860.4 1709.2 947.4Q1709.2 1034.5 1751.0 1095.1Q1792.8 1155.7 1864.5 1187.3ZM2211.9 994.4Q2154.7 1044.7 2064.2 1044.7Q1996.0 1044.7 1960.1 1015.7Q1924.3 986.7 1924.3 940.6Q1924.3 894.5 1958.4 868.9Q1992.5 843.3 2052.3 843.3L2269.1 843.3L2269.1 860.4Q2269.1 944.0 2211.9 994.4Z"/><path d="M2722.5 348.2L2722.5 1536.4L2937.6 1536.4L2937.6 1097.6L2968.4 1097.6Q2987.1 1126.7 3018.7 1154.8Q3050.3 1183.0 3102.4 1200.9Q3154.4 1218.9 3231.3 1218.9Q3333.7 1218.9 3420.8 1168.5Q3507.8 1118.1 3560.7 1020.8Q3613.7 923.5 3613.7 785.2L3613.7 757.9Q3613.7 619.6 3560.7 522.3Q3507.8 425.0 3420.8 374.7Q3333.7 324.3 3231.3 324.3Q3116.9 324.3 3055.4 362.7Q2994.0 401.1 2964.9 450.6L2934.2 450.6L2934.2 348.2L2722.5 348.2ZM3332.8 967.0Q3267.1 1031.1 3166.4 1031.1Q3067.4 1031.1 3000.8 967.0Q2934.2 903.0 2934.2 780.1L2934.2 763.0Q2934.2 640.1 3000.8 576.1Q3067.4 512.1 3166.4 512.1Q3265.4 512.1 3332.0 576.1Q3398.6 640.1 3398.6 763.0L3398.6 780.1Q3398.6 903.0 3332.8 967.0Z"/><path d="M3742.7 0.0L3742.7 1195.0L3957.8 1195.0L3957.8 764.8Q3957.8 647.0 4012.5 581.2Q4067.1 515.5 4166.1 515.5Q4253.2 515.5 4300.1 563.3Q4347.1 611.1 4347.1 706.7L4347.1 1195.0L4562.2 1195.0L4562.2 689.6Q4562.2 583.8 4521.2 504.4Q4480.2 425.0 4406.0 379.8Q4331.7 334.6 4232.7 334.6Q4157.6 334.6 4108.9 352.5Q4060.3 370.4 4031.2 397.7Q4002.2 425.0 3988.6 452.3L3957.8 452.3L3957.8 0.0L3742.7 0.0Z"/><path d="M4731.4 211.6Q4771.5 249.2 4829.5 249.2Q4889.3 249.2 4928.5 211.6Q4967.8 174.1 4967.8 112.6Q4967.8 51.2 4928.5 13.6Q4889.3 -23.9 4829.5 -23.9Q4771.5 -23.9 4731.4 13.6Q4691.2 51.2 4691.2 112.6Q4691.2 174.1 4731.4 211.6ZM4722.0 348.2L4722.0 1195.0L4937.1 1195.0L4937.1 348.2L4722.0 348.2Z"/><g transform="translate(4605.6 0)"><path d="M 1005.5,1187.1 C 1025.9,1194.5 1022.0,1194.7 758.8,1194.8 L 491.3,1195.0 L 491.3,0.0 L 799.1,0.0 C 1088.6,0.0 1107.0,0.4 1109.0,7.3 C 1118.4,39.2 1187.7,338.7 1195.1,378.9 C 1201.4,413.7 1201.6,463.7 1195.5,485.5 C 1192.9,494.9 1183.3,511.1 1174.2,521.5 C 1140.7,559.5 1094.2,568.5 1047.1,546.0 C 1018.9,532.7 984.6,498.9 970.1,470.6 C 958.4,447.6 941.8,382.6 938.6,346.5 C 936.6,324.4 936.1,315.0 931.8,312.5 C 928.6,310.8 923.4,312.5 914.3,315.7 C 913.2,316.1 912.2,316.5 911.1,316.8 C 898.9,321.1 881.7,324.6 872.9,324.7 C 855.9,324.8 808.7,307.8 790.4,295.1 C 784.3,290.8 778.5,287.3 777.4,287.3 C 776.3,287.3 774.4,327.1 773.2,375.8 C 771.5,446.6 768.9,475.1 760.5,518.4 C 722.4,715.4 653.7,914.9 574.2,1059.8 C 564.8,1076.9 559.0,1090.9 561.4,1090.9 C 567.9,1090.9 620.2,1031.0 641.6,998.9 C 692.9,922.1 741.7,796.6 771.9,664.1 C 775.5,648.1 782.9,618.4 788.3,598.1 L 798.0,561.1 L 808.8,579.7 C 823.0,603.9 860.4,641.6 888.9,660.5 C 902.1,669.3 910.5,677.6 908.9,680.3 C 907.4,682.8 900.8,692.9 894.2,702.6 C 874.7,731.4 869.1,751.8 868.9,795.3 C 868.7,842.7 878.3,871.8 903.4,900.3 L 919.7,918.9 L 903.0,935.1 C 893.9,944.1 881.3,961.7 875.2,974.3 C 859.9,1005.4 859.3,1053.3 873.8,1085.4 C 891.6,1125.2 942.0,1164.1 1005.5,1187.1 Z"/><path d="M 1570.5,949.1 C 1562.0,951.5 1552.3,953.2 1548.8,953.0 C 1545.3,952.7 1503.2,949.1 1455.1,944.9 C 1407.0,940.7 1311.5,932.4 1242.8,926.5 C 949.5,901.1 959.7,902.7 933.9,877.8 C 884.3,829.8 894.2,726.1 951.1,696.5 C 954.6,694.7 957.3,693.1 960.1,691.8 C 978.2,683.1 1001.0,684.3 1267.5,698.8 C 1284.0,699.7 1301.4,700.6 1319.8,701.6 C 1387.4,705.3 1476.5,709.7 1517.9,711.4 C 1581.6,714.1 1595.3,715.8 1607.4,722.8 C 1629.3,735.4 1636.2,753.4 1636.2,797.3 C 1635.9,891.9 1616.7,936.3 1570.5,949.1 Z"/><path d="M 1617.2,668.1 C 1606.2,675.3 1557.0,675.9 1457.2,670.0 C 1426.3,668.1 1317.6,662.7 1215.7,657.9 C 1113.8,653.0 1013.7,646.2 993.3,642.8 C 932.6,632.6 888.9,611.0 856.6,575.1 C 835.5,551.8 824.8,529.1 817.9,492.9 C 812.7,465.9 812.8,455.2 818.3,407.1 C 821.9,376.8 825.3,351.6 826.0,350.9 C 826.6,350.3 837.1,351.6 849.2,353.9 C 861.4,356.2 880.6,358.1 892.1,358.1 L 912.9,358.1 L 910.4,380.0 C 902.3,448.9 956.1,538.5 1025.1,570.8 C 1053.3,584.0 1058.3,585.0 1097.1,585.0 C 1134.0,584.9 1141.1,583.7 1159.8,573.8 C 1198.9,553.3 1225.0,515.6 1234.0,466.8 L 1239.1,439.3 L 1431.3,438.2 L 1623.5,437.1 L 1630.9,448.4 C 1637.4,458.3 1638.3,470.3 1638.3,547.4 C 1638.3,641.5 1635.8,655.9 1617.2,668.1 Z"/><path d="M 1364.4,1184.2 C 1335.2,1190.3 1249.6,1192.4 1213.6,1188.0 C 1053.8,1168.4 957.0,1138.8 922.8,1098.8 C 879.6,1048.4 891.1,977.0 947.1,948.3 C 968.5,937.4 979.8,937.6 1147.0,953.6 C 1229.7,961.5 1419.1,978.7 1485.5,984.4 C 1557.7,990.6 1571.5,995.0 1576.2,1013.4 C 1580.5,1030.8 1558.7,1069.2 1526.2,1101.3 C 1481.0,1146.0 1434.8,1169.7 1364.4,1184.2 Z"/><path d="M 1614.1,315.7 C 1604.5,324.7 1603.6,324.8 1424.7,324.8 L 1245.0,324.8 L 1232.3,313.3 C 1221.3,303.4 1218.2,295.4 1209.1,254.0 C 1203.4,227.7 1194.1,186.4 1188.6,162.4 C 1173.3,96.4 1162.3,45.5 1159.5,27.8 C 1158.1,19.1 1155.8,9.0 1154.5,5.4 C 1152.2,-0.2 1161.3,-0.7 1239.0,1.2 C 1336.6,3.8 1369.8,9.2 1421.1,31.2 C 1504.9,67.1 1559.6,117.4 1597.8,193.6 C 1625.1,248.1 1631.9,299.0 1614.1,315.7 Z"/></g></g></svg><span class="idf-sr">GraphiD</span></span></h3>
<p>Collection (loud)</p>
</div>
<ul class="idf-coll__grid">
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/933523db-f647-4e4d-bb43-1d7a15e853c1/graphid-t-shirt-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/933523db-f647-4e4d-bb43-1d7a15e853c1/graphid-t-shirt-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/933523db-f647-4e4d-bb43-1d7a15e853c1/graphid-t-shirt-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/933523db-f647-4e4d-bb43-1d7a15e853c1/graphid-t-shirt-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/933523db-f647-4e4d-bb43-1d7a15e853c1/graphid-t-shirt-model.png?format=1000w 1000w" sizes="23vw" alt="A smiling man wearing the white GraphiD T-shirt with a large black iDEFY logo across the chest" loading="lazy"><span>T-shirt</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/756fdf12-a443-47e1-9685-6878f1c2309f/graphid-hoodie-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/756fdf12-a443-47e1-9685-6878f1c2309f/graphid-hoodie-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/756fdf12-a443-47e1-9685-6878f1c2309f/graphid-hoodie-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/756fdf12-a443-47e1-9685-6878f1c2309f/graphid-hoodie-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/756fdf12-a443-47e1-9685-6878f1c2309f/graphid-hoodie-model.png?format=1000w 1000w" sizes="23vw" alt="A young man wearing the black GraphiD hoodie with a large white iDEFY logo across the chest" loading="lazy"><span>Hoodie</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/860c5d2f-f549-4229-9def-473c05a5e299/graphid-cap-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/860c5d2f-f549-4229-9def-473c05a5e299/graphid-cap-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/860c5d2f-f549-4229-9def-473c05a5e299/graphid-cap-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/860c5d2f-f549-4229-9def-473c05a5e299/graphid-cap-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/860c5d2f-f549-4229-9def-473c05a5e299/graphid-cap-model.png?format=1000w 1000w" sizes="23vw" alt="A man wearing the black GraphiD cap with a large white iDEFY logo across the front" loading="lazy"><span>Cap</span></li>
<li><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/3d943d80-9b87-4c9f-840e-d8e34a9e13e3/graphid-beanie-model.png?format=500w" srcset="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/3d943d80-9b87-4c9f-840e-d8e34a9e13e3/graphid-beanie-model.png?format=300w 300w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/3d943d80-9b87-4c9f-840e-d8e34a9e13e3/graphid-beanie-model.png?format=500w 500w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/3d943d80-9b87-4c9f-840e-d8e34a9e13e3/graphid-beanie-model.png?format=750w 750w, https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/3d943d80-9b87-4c9f-840e-d8e34a9e13e3/graphid-beanie-model.png?format=1000w 1000w" sizes="23vw" alt="A man with long curly hair wearing the black GraphiD beanie with a large white iDEFY logo on the cuff" loading="lazy"><span>Beanie</span></li>
</ul>
<a class="idf-coll__link" href="/shop/graphid">Check out this collection now<span class="idf-sr">: The GraphiD Collection</span><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="m216-160-56-56 464-464H360v-80h400v400h-80v-264L216-160Z"/></svg></a>
</section>
</div>
<div class="idf-home__boxes">
```

### 3.3 Filosofien

Starten på iDEFYs filosofi, "Enough is enough", med et link til hele teksten på Manifesto.

```
<section class="idf-box idf-box--philosophy" aria-labelledby="idf-home-philosophy">
<h2 id="idf-home-philosophy"><span class="idf-brand">iDEFY</span>: Enough is enough.</h2>
<p class="idf-box__text"><span class="idf-brand">iDEFY</span> is a movement - a statement manifested in clothing. It’s an intelligent, quiet way of being…</p>
<p class="idf-box__more"><a href="/manifesto">Read more<span class="idf-sr"> about iDEFY</span></a></p>
</section>
```

### 3.4 Donationer

En opfordring til at donere til de otte NGO'er, som iDEFY har valgt, med et link til afsnittet om dem på Manifesto.

```
<section class="idf-box idf-box--donate" aria-labelledby="idf-home-donate">
<h2 id="idf-home-donate">Please consider donating</h2>
<p class="idf-box__text">We have carefully selected eight NGOs to promote. Would you consider making a small donation?</p>
<p class="idf-box__more"><a href="/manifesto#donations-and-partners">Read more<span class="idf-sr"> about the eight NGOs</span></a></p>
</section>
</div>
</div>
</div>
```

### 3.5 Strukturerede data (JSON-LD)

Strukturerede data, der fortæller søgemaskiner og AI-tjenester, at forsiden er iDEFYs webside. De kobler siden til brandet, organisationen og websitet i sidehovedet.

```
<script type="application/ld+json">{"@context":"https://schema.org","@type":"WebPage","@id":"https://www.idefy.global/#webpage","url":"https://www.idefy.global/","name":"iDEFY","description":"A movement of people who defy injustice in an intelligent, non-violent way, manifested in casual apparel.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"about":{"@id":"https://www.idefy.global/#brand"},"publisher":{"@id":"https://www.idefy.global/#organization"}}</script>
```

## 4. Accessibility

Kodeblokken på /accessibility. Siden fortæller, hvilken tilgængelighedsstandard sitet følger, hvad der er gjort, og hvad man gør, hvis noget ikke virker. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label"><span class="idf-brand">iDEFY</span>’s Accessibility Statement</p>
<h1>Accessibility</h1>
<p class="idf-top__intro idf-body"><span class="idf-brand">iDEFY</span> wants everyone to be able to shop at idefy.global, whether you use a screen reader, a keyboard, zoom or a mouse.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>Which accessibility standard does <span class="idf-brand">iDEFY</span> follow?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> is built to meet the <a href="https://www.w3.org/TR/WCAG22/" target="_blank" rel="noopener">Web Content Accessibility Guidelines (WCAG) 2.2<span class="idf-sr"> (opens in a new window)</span></a> at level AA. <a href="https://www.w3.org/TR/WCAG22/" target="_blank" rel="noopener">WCAG 2.2<span class="idf-sr"> (opens in a new window)</span></a> is the latest version of the guidelines from the <a href="https://www.w3.org/" target="_blank" rel="noopener">World Wide Web Consortium (W3C)<span class="idf-sr"> (opens in a new window)</span></a>.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>What has <span class="idf-brand">iDEFY</span> done to make the website accessible?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><ul><li>Black text on a white background, and our grey text has a contrast ratio of at least 4.5:1.</li><li>A clear black frame shows where you are on the page when you use the keyboard.</li><li>The pages scale to fit your screen, from small phones to very large monitors.</li><li>The size charts are real tables that screen readers can read, with the drawings next to them.</li></ul></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>Does the entire website meet the standard?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Yes. <span class="idf-brand">iDEFY</span> fully conforms to <a href="https://www.w3.org/TR/WCAG22/" target="_blank" rel="noopener">WCAG 2.2<span class="idf-sr"> (opens in a new window)</span></a> level AA, without any exceptions.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>What if something does not work for me?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Please tell us if you cannot use a part of the website. Contact us through our <a href="/contact">contact form</a>, and tell us about the incident with as many details as possible, and we will look into the matter immediately, and get back to you if that is necessary.</p>
<p>This page was last updated on 17 November 2026.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/accessibility#webpage","url":"https://www.idefy.global/accessibility","name":"Accessibility","description":"iDEFY wants everyone to be able to shop at idefy.global, whether you use a screen reader, a keyboard, zoom or a mouse.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/accessibility#breadcrumb"},"mainEntity":[{"@type":"Question","name":"Which accessibility standard does iDEFY follow?","acceptedAnswer":{"@type":"Answer","text":"iDEFY is built to meet the Web Content Accessibility Guidelines (WCAG) 2.2 at level AA. WCAG 2.2 is the latest version of the guidelines from the World Wide Web Consortium (W3C)."}},{"@type":"Question","name":"What has iDEFY done to make the website accessible?","acceptedAnswer":{"@type":"Answer","text":"Black text on a white background, and our grey text has a contrast ratio of at least 4.5:1.\nA clear black frame shows where you are on the page when you use the keyboard.\nThe pages scale to fit your screen, from small phones to very large monitors.\nThe size charts are real tables that screen readers can read, with the drawings next to them."}},{"@type":"Question","name":"Does the entire website meet the standard?","acceptedAnswer":{"@type":"Answer","text":"Yes. iDEFY fully conforms to WCAG 2.2 level AA, without any exceptions."}},{"@type":"Question","name":"What if something does not work for me?","acceptedAnswer":{"@type":"Answer","text":"Please tell us if you cannot use a part of the website. Contact us through our contact form, and tell us about the incident with as many details as possible, and we will look into the matter immediately, and get back to you if that is necessary.\nThis page was last updated on 17 November 2026."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/accessibility#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Accessibility","item":"https://www.idefy.global/accessibility"}]}]}</script>
```

## 5. Contact

Kodeblokken på /contact. Kodeblokken er topboksen med overskriften over kontaktformularen, som er Squarespaces egen. Nederst står strukturerede data (JSON-LD), der fortæller søgemaskiner og AI-tjenester, at det er sitets kontaktside.

```
<div class="idf idf-page idf-contact">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Please say hi</p>
<h1>Contact</h1>
<p class="idf-top__intro idf-body">Questions about an order, a return or something else? Write to us here, and we will get back to you.</p>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"ContactPage","@id":"https://www.idefy.global/contact#webpage","url":"https://www.idefy.global/contact","name":"Contact","description":"Questions about an order, a return or something else? Write to us here, and we will get back to you.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/contact#breadcrumb"}},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/contact#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Contact","item":"https://www.idefy.global/contact"}]}]}</script>
```

## 6. Founder story

Kodeblokken på /founder-story. Grundlæggerens egen historie i to fold ud-afsnit: "Some call it woke" og "Why I defy". Nederst står strukturerede data (JSON-LD), der fortæller søgemaskiner og AI-tjenester, at siden handler om iDEFY.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">How <span class="idf-brand">iDEFY</span> was born</p>
<h1>Founder story</h1>
<p class="idf-top__intro idf-body">The idea was born back in 2015 as DEFY, but the name was recently changed due to trademark issues.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>Some call it woke</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>It came creeping, slowly. You wake up and you realise that a lot of shit is happening globally. And it becomes more and more draining until you realise that if you want to live and be happy, you will have to accept the fact that what you are not responsible for, what you are not able to change, well, you will have to live with that.</p>
<p>But seeing the brand, which I will not mention here, made me angry and I wanted to do my tiny bit to change the world, and to enable people who hold justice dear to actually do a small thing, to join, to establish a movement, and through this movement and the symbols / logos that come with it, send a strong signal to the rest of the world that ‘Enough is enough’.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>Why I defy</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>I’ve seen injustice all over the world throughout my adult life. I even left the <a href="https://www.forsvaret.dk/en/" target="_blank" rel="noopener">Danish military<span class="idf-sr"> (opens in a new window)</span></a> because I didn’t believe in the wars Denmark had taken part in, or the ones it might actually take part in in the future.</p>
<p>I believe we should resist all the injustice on this planet instead of following blindly like sheep, but in an intelligent, non-violent way. The last bit is important to me and <span class="idf-brand">iDEFY</span>!</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"AboutPage","@id":"https://www.idefy.global/founder-story#webpage","url":"https://www.idefy.global/founder-story","name":"Founder story","description":"The idea was born back in 2015 as DEFY, but the name was recently changed due to trademark issues.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/founder-story#breadcrumb"},"about":{"@id":"https://www.idefy.global/#brand"}},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/founder-story#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Founder story","item":"https://www.idefy.global/founder-story"}]}]}</script>
```

## 7. Legal notice

Kodeblokken på /legal-notice. Siden fortæller, hvem der står bag iDEFY, om man må bruge navnet, logoerne og designene, om siden begrænser forbrugerens rettigheder, og hvor de andre politikker står. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label"><span class="idf-brand">iDEFY</span> Imprint</p>
<h1>Legal Notice</h1>
<p class="idf-top__intro idf-body">Everything you need to know about us as a company, gathered in one place.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>Who is behind <span class="idf-brand">iDEFY</span>?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> is a brand under <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a>, a one-man company in Denmark.</p>
<p><a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a><br>Hvidemosevej 13A<br>DK-4070 Kirke Hyllinge<br>Denmark</p>
<dl class="idf-kv"><dt>CVR-no.:</dt><dd>27655343</dd><dt>Email:</dt><dd>tl@aikon.nu</dd><dt>Contact form:</dt><dd><a href="/contact">Click here</a></dd><dt>Telephone:</dt><dd>+45 31 48 81 97</dd></dl></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>Can I use the <span class="idf-brand">iDEFY</span> name, logos and designs?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>The <span class="idf-brand">iDEFY</span> name and logo, the logos for our two collections, embroiD and graphiD, our designs and the texts on this website belong to <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a>. You may not copy, change or sell them without our written permission, unless the law allows it.</p>
<p>The names, logos and products of other companies, such as <a href="https://www.printful.com/" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.gildan.com/us/en" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a>, <a href="http://yupoong.com/en/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.beechfield.com/" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.squarespace.com/" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://stripe.com/" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>, belong to their owners.</p>
<p>All people displayed on the website were created using AI by our partners.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>Do <span class="idf-brand">iDEFY</span> and this page limit my consumer rights?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Nothing on this page limits the rights you have as a consumer under the law where you live.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>Where can I read your other policies?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Read our <a href="/privacy">Privacy</a> policy and our <a href="/terms-of-use">Terms of use</a>.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/legal-notice#webpage","url":"https://www.idefy.global/legal-notice","name":"Legal Notice","description":"Everything you need to know about us as a company, gathered in one place.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/legal-notice#breadcrumb"},"mainEntity":[{"@type":"Question","name":"Who is behind iDEFY?","acceptedAnswer":{"@type":"Answer","text":"iDEFY is a brand under AIKON Media, a one-man company in Denmark.\nAIKON Media\nHvidemosevej 13A\nDK-4070 Kirke Hyllinge\nDenmark\nCVR-no.:\n27655343\nEmail:\ntl@aikon.nu\nContact form:\nClick here\nTelephone:\n+45 31 48 81 97"}},{"@type":"Question","name":"Can I use the iDEFY name, logos and designs?","acceptedAnswer":{"@type":"Answer","text":"The iDEFY name and logo, the logos for our two collections, embroiD and graphiD, our designs and the texts on this website belong to AIKON Media. You may not copy, change or sell them without our written permission, unless the law allows it.\nThe names, logos and products of other companies, such as Printful, Gildan, Yupoong, Beechfield, Squarespace and Stripe, belong to their owners.\nAll people displayed on the website were created using AI by our partners."}},{"@type":"Question","name":"Do iDEFY and this page limit my consumer rights?","acceptedAnswer":{"@type":"Answer","text":"Nothing on this page limits the rights you have as a consumer under the law where you live."}},{"@type":"Question","name":"Where can I read your other policies?","acceptedAnswer":{"@type":"Answer","text":"Read our Privacy policy and our Terms of use."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/legal-notice#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Legal Notice","item":"https://www.idefy.global/legal-notice"}]}]}</script>
```

## 8. Manifesto

Kodeblokken på /manifesto. iDEFYs manifest i seks fold ud-afsnit: konceptet, navnet, bevægelsen, grundlæggeren, virksomheden og donationerne til de otte NGO'er. Nederst står strukturerede data (JSON-LD), der fortæller søgemaskiner og AI-tjenester, at siden handler om iDEFY.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">About <span class="idf-brand">iDEFY</span></p>
<h1>Manifesto</h1>
<p class="idf-top__intro idf-body">“It is my hope that <span class="idf-brand">iDEFY</span> gives more people a platform - a united voice to express their resistance to all things unfair globally in an intelligent, non-violent way. And because it is a movement manifested in apparel, I hope even more young people will join in opposing injustice around the world.”</p>
<p class="idf-top__intro idf-body">- Thomas Larsen, founder</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>The concept</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> is a movement - a statement manifested in clothing. It’s an intelligent, quiet way of being defiant about all the injustice going on around the world, saying ‘Enough is enough’.</p>
<p>We see what is happening, and we oppose it quietly but firmly. You show it with an embroidered or printed <span class="idf-brand">iDEFY</span> logo from our two collections, embroiD and graphiD.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>The name</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Read it out loud: <span class="idf-brand">iDEFY</span> - I defy. The idea was born in Denmark in 2015, and the name works with every injustice we stand against: I defy war, I defy bullying, I defy corruption.</p>
<p>Our Ethos is the 13 injustices we defy: rape, violence, racism, pollution, corruption, sexism, child labour, hate crime, terrorism, genocide, war, bullying and animal cruelty. None of them comes first. We are against all injustice.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>The movement</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> is a movement for intelligent, quiet and non-violent resistance to injustice. We hope it creates greater awareness, and yes, we want it to grow even bigger, because our hearts bleed over all the crap that is silently accepted around the world.</p>
<p>We are against violence in any form. That is why <span class="idf-brand">iDEFY</span> is intelligent and non-violent. The demonstrations we see in the world today, and the thousands seen throughout human history, do not work. They end in violence from both the demonstrators and the authorities.</p>
<p>Enough is enough - since 2015.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>The founder</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Our founder, Thomas Larsen, has seen injustice all over the world throughout his adult life. He left the <a href="https://www.forsvaret.dk/en/" target="_blank" rel="noopener">Danish military<span class="idf-sr"> (opens in a new window)</span></a> because he does not believe in the wars Denmark has taken part in, or the ones it may take part in.</p>
<p>The first time he saw a brand logo telling people to simply comply, it made him real angry. His thought was: this is the completely wrong direction. We should not follow blindly like sheep - we should resist all the injustice on this planet.</p>
<p>Everything is pieced together so we just keep running in a hamster wheel. Even his 21-year-old daughter now sees working life as a hamster wheel, because at the end of the day it is all about fitting into the same boxes. We are supposed to keep our mouths shut, click our heels, march on and accept it all: that genocide is happening in front of the whole world while nobody does anything, that we are ruining nature and the end of the planet is inevitable, and that we go to war over natural resources, where the countries that own them and lose have no say at all.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>The company</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> is a brand under <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a>, a one-man company in Denmark owned by our founder. There are no investors behind <span class="idf-brand">iDEFY</span>.</p>
<p>“<a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a> is the platform I use to launch my dreams. I am a dreamer, not a worker.”</p>
<p>There is nothing wrong with making money, as long as you are open about it. <span class="idf-brand">iDEFY</span> exists because there is so much injustice in the world that most people just walk on by.</p>
<p>“I am not a wealthy man myself, so I cannot give the clothes away for free.”<br>Thomas Larsen, founder</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>Donations and partners</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>If you want to do more than wear the statement, please consider making a small donation. We have carefully selected eight NGOs:</p>
<h3><a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty International<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty International<span class="idf-sr"> (opens in a new window)</span></a> is a global movement of more than 10 million people who stand with victims of human rights violations, whoever and wherever they are. Human rights belong to everyone, and <a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty<span class="idf-sr"> (opens in a new window)</span></a> fights for exactly that.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty International<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty<span class="idf-sr"> (opens in a new window)</span></a> is funded by its members and supporters, and it is independent of any government, ideology, economic interest and religion. It publishes its audited accounts every year, so anyone can see where the money goes.</p>
<p>To visit <a href="https://www.amnesty.org/en/" target="_blank" rel="noopener">Amnesty International<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.amnesty.org/en/who-we-are/" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.savethechildren.net/" target="_blank" rel="noopener">Save the Children<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.savethechildren.net/" target="_blank" rel="noopener">Save the Children<span class="idf-sr"> (opens in a new window)</span></a> works in more than 100 countries, so the world’s most vulnerable children survive, learn and are protected. We chose them because children pay the highest price for the injustice adults create.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.savethechildren.net/" target="_blank" rel="noopener">Save the Children<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.savethechildren.net/" target="_blank" rel="noopener">Save the Children<span class="idf-sr"> (opens in a new window)</span></a> has worked for children for more than 100 years, and in 2025 it reached more than 37.8 million children directly in 107 countries. Its accounts are audited, and every year it publishes how many safeguarding and fraud cases it has handled, including the cases it would rather not talk about.</p>
<p>To visit <a href="https://www.savethechildren.net/" target="_blank" rel="noopener">Save the Children<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.savethechildren.net/about-us" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.transparency.org/en" target="_blank" rel="noopener">Transparency International<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.transparency.org/en" target="_blank" rel="noopener">Transparency International<span class="idf-sr"> (opens in a new window)</span></a> works in over 100 countries to end the injustice of corruption and to hold the powerful to account. Corruption is one of the injustices we defy, and nobody fights it on a bigger scale.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.transparency.org/en" target="_blank" rel="noopener">Transparency International<span class="idf-sr"> (opens in a new window)</span></a></h3><p>An organisation that fights corruption has to be open about its own money, and <a href="https://www.transparency.org/en" target="_blank" rel="noopener">Transparency International<span class="idf-sr"> (opens in a new window)</span></a> is. It has published its audited accounts for every year since 1999, and staff can report misconduct anonymously through an external channel.</p>
<p>To visit <a href="https://www.transparency.org/en" target="_blank" rel="noopener">Transparency International<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.transparency.org/en/about" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.worldanimalprotection.org/" target="_blank" rel="noopener">World Animal Protection<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.worldanimalprotection.org/" target="_blank" rel="noopener">World Animal Protection<span class="idf-sr"> (opens in a new window)</span></a> is on a mission to end the cruelty and suffering of both farmed and wild animals. Animals feel pain and fear just like us, and that is why animal cruelty is part of our Ethos.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.worldanimalprotection.org/" target="_blank" rel="noopener">World Animal Protection<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.worldanimalprotection.org/" target="_blank" rel="noopener">World Animal Protection<span class="idf-sr"> (opens in a new window)</span></a> has fought for animals for more than 70 years, and most of its money comes from ordinary supporters. It is a registered charity in the UK, and none of its trustees are paid.</p>
<p>To visit <a href="https://www.worldanimalprotection.org/" target="_blank" rel="noopener">World Animal Protection<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.worldanimalprotection.org/about-us/" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.hrw.org/" target="_blank" rel="noopener">Human Rights Watch<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.hrw.org/" target="_blank" rel="noopener">Human Rights Watch<span class="idf-sr"> (opens in a new window)</span></a> investigates and exposes human rights abuses in close to 100 countries, and works for fair trials for genocide, war crimes and crimes against humanity. They also condemn terrorist attacks on civilians, while making sure the fight against terrorism respects human rights.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.hrw.org/" target="_blank" rel="noopener">Human Rights Watch<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.hrw.org/" target="_blank" rel="noopener">Human Rights Watch<span class="idf-sr"> (opens in a new window)</span></a> does not accept money from governments, directly or indirectly, so it can criticise any government it needs to. Around 500 people of more than 70 nationalities work there, and it publishes its audited accounts every year.</p>
<p>To visit <a href="https://www.hrw.org/" target="_blank" rel="noopener">Human Rights Watch<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.hrw.org/about-us" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.unicef.org/" target="_blank" rel="noopener">UNICEF<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.unicef.org/" target="_blank" rel="noopener">UNICEF<span class="idf-sr"> (opens in a new window)</span></a> works in more than 190 countries and territories to protect the rights of every child, also against violence and abuse. They help young people deal with cyberbullying, and bullying is one of the injustices we defy.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://www.unicef.org/" target="_blank" rel="noopener">UNICEF<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.unicef.org/" target="_blank" rel="noopener">UNICEF<span class="idf-sr"> (opens in a new window)</span></a> is the <a href="https://www.un.org/en/" target="_blank" rel="noopener">United Nations<span class="idf-sr"> (opens in a new window)</span></a> agency for children, and no other organisation for children reaches into as many countries. Its accounts are audited every year by the <a href="https://www.un.org/en/united-nations-board-auditors" target="_blank" rel="noopener">UN Board of Auditors<span class="idf-sr"> (opens in a new window)</span></a>, and all of its work is paid for by voluntary contributions.</p>
<p>To visit <a href="https://www.unicef.org/" target="_blank" rel="noopener">UNICEF<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.unicef.org/who-we-are" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://www.counterharm.com/" target="_blank" rel="noopener">Center for Countering Digital Harm<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://www.counterharm.com/" target="_blank" rel="noopener">CCDH<span class="idf-sr"> (opens in a new window)</span></a> was founded after a man radicalised online murdered a colleague of its founder. Today they expose how social media and AI platforms spread hate and harm, and campaign to hold the companies behind them accountable, because hate online can turn into hate crime offline.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected the <a href="https://www.counterharm.com/" target="_blank" rel="noopener">Center for Countering Digital Harm<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://www.counterharm.com/" target="_blank" rel="noopener">CCDH<span class="idf-sr"> (opens in a new window)</span></a> is small, but it takes on some of the biggest technology companies in the world. It is not funded by governments or social media companies, and its accounts are audited.</p>
<p>To visit the <a href="https://www.counterharm.com/" target="_blank" rel="noopener">Center for Countering Digital Harm<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://www.counterharm.com/about" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<h3><a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a></h3>
<p><a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a> is an independent conservation organisation, active in more than 100 countries, working to protect nature and to reduce pollution and wasteful consumption. Pollution is part of our Ethos, and <a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a> tackles it all over the world.</p>
<h3>Why <span class="idf-brand">iDEFY</span> has selected <a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a></h3><p><a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a> has worked for nature since 1961 and has more than 6 million supporters. It publishes every corporate partnership worth more than €25,000, and since 2025 people who are affected by its work can complain to an independent ombudsperson.</p>
<p>To visit <a href="https://wwf.panda.org/" target="_blank" rel="noopener">WWF<span class="idf-sr"> (opens in a new window)</span></a>, please <a href="https://wwf.panda.org/discover/about_wwf/" target="_blank" rel="noopener">click here</a> (opens in a new window).</p>
<p>Our partners are chosen with the same care. <a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> makes every piece on demand, <a href="https://gildancorp.com/en/responsibility/recognitions-and-partnerships/" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a> works with the <a href="https://www.fairlabor.org/" target="_blank" rel="noopener">Fair Labor Association<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://wrapcompliance.org/en/" target="_blank" rel="noopener">WRAP<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://www.oeko-tex.com/en/" target="_blank" rel="noopener">Oeko-Tex<span class="idf-sr"> (opens in a new window)</span></a>, <a href="http://yupoong.com/en/sustainable/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a> makes headwear from recycled plastic bottles and mesh nets, and <a href="https://beechfieldbrands.com/sustainability" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a> gives 1% of its annual sales to help preserve and restore the natural environment. Read more on our <a href="/responsibility">Responsibility page</a>.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"AboutPage","@id":"https://www.idefy.global/manifesto#webpage","url":"https://www.idefy.global/manifesto","name":"Manifesto","description":"“It is my hope that iDEFY gives more people a platform - a united voice to express their resistance to all things unfair globally in an intelligent, non-violent way. And because it is a movement manifested in apparel, I hope even more young people will join in opposing injustice around the world.” - Thomas Larsen, founder","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/manifesto#breadcrumb"},"about":{"@id":"https://www.idefy.global/#brand"}},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/manifesto#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Manifesto","item":"https://www.idefy.global/manifesto"}]}]}</script>
```

## 9. Order status

Kodeblokken på /order-status. Siden forklarer mails ved køb, tracking, hvornår ordren sendes, og hvad man gør, hvis den ikke kommer. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Information about your order</p>
<h1>Order Status</h1>
<p class="idf-top__intro idf-body">Monitor your order status</p>
<p class="idf-top__intro idf-body">You are able to follow your order from the moment you place it until you hold it in your hands.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How many emails do I get when I order?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>The first email: When you place an order, you get an order confirmation by email. It has a link to your order status page and a confirmation code.</p>
<p>The second email: When your order has been shipped, you get a second email with your tracking number.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>How do I track my order?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Click the tracking link in the shipping email to see where your parcel currently is on its way to you. On the tracking page, you can also enter your email to get an update every time the status changes.</p>
<p>It can take up to 24 hours before the tracking shows any movement of your parcel, because the carrier has to scan the parcel first.</p>
<p>If your order is shipped from our partner <a href="https://www.printful.com/news/printful-opens-new-cut-sew-fulfillment-center-in-mexico" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>’s facility in Mexico, it can take a day or two longer before the tracking shows anything.</p>
<p>If you have an account, you can see your orders when you log in.</p>
<p>Without an account, use the link in your order confirmation together with your email and the confirmation code.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>When is my order shipped?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Every piece is embroidered or printed after you order it, so nothing is made in advance. On average, this takes two to five working days before your order is shipped: The actual day you order your product/products does not count, and neither do weekends and holidays.</p>
<p>Delivery time comes on top of that.</p>
<p>You can read more on our <a href="/shipping-info">Shipping Info</a> page.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>What if my order has not arrived?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>If the tracking has not moved for more than 24 hours since you got the shipping email, or your order has not arrived within the delivery time on our <a href="/shipping-info">Shipping Info</a> page, please do not hesitate to contact us through our <a href="/contact">contact form</a> with your order number, and we will look into it immediately.</p>
<p>If your parcel is lost, please contact us no later than 30 days after the delivery time has passed, so we can send you a new one free of charge.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/order-status#webpage","url":"https://www.idefy.global/order-status","name":"Order Status","description":"Monitor your order status You are able to follow your order from the moment you place it until you hold it in your hands.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/order-status#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How many emails do I get when I order?","acceptedAnswer":{"@type":"Answer","text":"The first email: When you place an order, you get an order confirmation by email. It has a link to your order status page and a confirmation code.\nThe second email: When your order has been shipped, you get a second email with your tracking number."}},{"@type":"Question","name":"How do I track my order?","acceptedAnswer":{"@type":"Answer","text":"Click the tracking link in the shipping email to see where your parcel currently is on its way to you. On the tracking page, you can also enter your email to get an update every time the status changes.\nIt can take up to 24 hours before the tracking shows any movement of your parcel, because the carrier has to scan the parcel first.\nIf your order is shipped from our partner Printful’s facility in Mexico, it can take a day or two longer before the tracking shows anything.\nIf you have an account, you can see your orders when you log in.\nWithout an account, use the link in your order confirmation together with your email and the confirmation code."}},{"@type":"Question","name":"When is my order shipped?","acceptedAnswer":{"@type":"Answer","text":"Every piece is embroidered or printed after you order it, so nothing is made in advance. On average, this takes two to five working days before your order is shipped: The actual day you order your product/products does not count, and neither do weekends and holidays.\nDelivery time comes on top of that.\nYou can read more on our Shipping Info page."}},{"@type":"Question","name":"What if my order has not arrived?","acceptedAnswer":{"@type":"Answer","text":"If the tracking has not moved for more than 24 hours since you got the shipping email, or your order has not arrived within the delivery time on our Shipping Info page, please do not hesitate to contact us through our contact form with your order number, and we will look into it immediately.\nIf your parcel is lost, please contact us no later than 30 days after the delivery time has passed, so we can send you a new one free of charge."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/order-status#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Order Status","item":"https://www.idefy.global/order-status"}]}]}</script>
```

## 10. Privacy

Kodeblokken på /privacy. Sitets privatlivspolitik: hvilke data der indsamles, om sitet bruger cookies, hvem dataene deles med, hvor længe de gemmes, og hvilke rettigheder man har. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Information security policy</p>
<h1>Privacy</h1>
<p class="idf-top__intro idf-body">Your data belongs to you, and we treat it that way. Here you can read exactly what we do with it.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How does <span class="idf-brand">iDEFY</span> use my data?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We collect the details you give us when you create an account, place an order or contact us, and we use them for that specific purpose and nothing else. We do not track you across the web, we do not use hidden code that tells companies like <a href="https://www.meta.com/about/" target="_blank" rel="noopener">Meta<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://about.google/" target="_blank" rel="noopener">Google<span class="idf-sr"> (opens in a new window)</span></a> what you do on our site, and we never send newsletters you did not ask for. We will never sign you up for anything.</p>
<p>We never sell your data, and we never will - no matter what we are offered. <span class="idf-brand">iDEFY</span> is a brand under <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a> in Denmark, and <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a> is responsible for your data. You will find our company details in our <a href="/legal-notice">Legal Notice</a>.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>What data do you collect about me?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>When you create an account, we keep your name, email and password, so you can log in and see your orders. When you place an order, we keep your name, email, shipping address and what you bought, so we can make, ship and invoice it. Card details are handled by <a href="https://docs.stripe.com/security" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>. When you use the contact form, we get your name, email and message, so we can reply.</p>
<p>We need the order details to fulfil our agreement with you, and without them we cannot send your order. We keep bookkeeping records because the law requires it, and we answer your messages because you asked us to. We never make automated decisions about you.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>Does <span class="idf-brand">iDEFY</span> use cookies?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We only use the cookies the shop needs to work: they remember your basket, keep you logged in, get you through checkout and protect against fraud. All analytics and marketing cookies are switched off.</p>
<p>On your first visit, we ask you to choose the region you are shopping from, so we can show you the right prices and only the products we can ship to your region. If you click on or tap Accept, your region is saved in a cookie for up to 400 days, depending on your browser. If you click on or tap Decline, the cookie is deleted when you close your browser. The cookie only holds your region, and you can change it at any time by clicking on or tapping the globe icon at the top of the page.</p>
<p>We do not use tracking pixels - small pieces of hidden code that tell companies like <a href="https://www.meta.com/about/" target="_blank" rel="noopener">Meta<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://about.google/" target="_blank" rel="noopener">Google<span class="idf-sr"> (opens in a new window)</span></a> what you do on a website. Nobody follows you around the web because you visited us.</p>
<p>When you click on or tap the heart icon on a product, it is saved as a favourite in your browser on your device. We never receive your favourites, and you can remove them at any time by clicking on or tapping the heart icon again or by clearing your browser data.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>Do you share my data?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We only share your data with the companies named below. <a href="https://www.squarespace.com/" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> runs the website, your account and the orders, and <a href="https://www.printful.com/" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> makes and ships your order, so <a href="https://www.printful.com/" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> gets your name, shipping address and what you bought. Your payment details only go to <a href="https://docs.stripe.com/security" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>. We share nothing with <a href="https://www.gildan.com/us/en" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a>, <a href="http://yupoong.com/en/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.beechfield.com/" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a> or anyone else.</p>
<p><a href="https://www.squarespace.com/" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://stripe.com/" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a> also use some technical data, such as your IP address, on their own account to keep their services secure and stop fraud. Their own privacy policies cover that. Some of these companies process data outside the <a href="https://european-union.europa.eu/index_en" target="_blank" rel="noopener">EU<span class="idf-sr"> (opens in a new window)</span></a>, for example in the USA. When they do, the transfer is protected by the <a href="https://www.dataprivacyframework.gov/" target="_blank" rel="noopener">EU-US Data Privacy Framework<span class="idf-sr"> (opens in a new window)</span></a> or the <a href="https://commission.europa.eu/index_en" target="_blank" rel="noopener">European Commission<span class="idf-sr"> (opens in a new window)</span></a>’s <a href="https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en" target="_blank" rel="noopener">standard contractual clauses<span class="idf-sr"> (opens in a new window)</span></a>.</p>
<p>Read the privacy policies of <a href="https://www.squarespace.com/privacy" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://stripe.com/privacy" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://www.printful.com/policies/privacy" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>How long do you keep my data?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We only keep your data for as long as we need it for the reason we collected it. That is the rule in the <a href="https://european-union.europa.eu/index_en" target="_blank" rel="noopener">EU<span class="idf-sr"> (opens in a new window)</span></a>’s data protection law, the <a href="https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679" target="_blank" rel="noopener">GDPR<span class="idf-sr"> (opens in a new window)</span></a>.</p>
<p>If you want your account deleted, please contact us using our <a href="/contact">contact form</a>. Order and payment records are kept for as long as accounting, tax and consumer laws require, and that period depends on the country. If possible, we delete your contact form messages immediately after we have replied. If not, we only keep them for as long as we need them to help you and to handle any claims about your case.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>What are my rights?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>You have the same rights wherever you live. You can ask to see the data we hold about you, have it corrected or deleted, get a copy to take elsewhere, or limit or object to how we use it. If you have given your consent to something, you can withdraw it at any time.</p>
<p>Contact us through our <a href="/contact">contact form</a>. We usually reply within 24 hours on weekdays, but it may take a little longer at weekends and on holidays. If you are not happy with our answer, you can complain to the data protection authority where you live. You can find it in the <a href="https://iapp.org/" target="_blank" rel="noopener">IAPP<span class="idf-sr"> (opens in a new window)</span></a>’s <a href="https://iapp.org/resources/global-privacy-directory" target="_blank" rel="noopener">global directory<span class="idf-sr"> (opens in a new window)</span></a>.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/privacy#webpage","url":"https://www.idefy.global/privacy","name":"Privacy","description":"Your data belongs to you, and we treat it that way. Here you can read exactly what we do with it.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/privacy#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How does iDEFY use my data?","acceptedAnswer":{"@type":"Answer","text":"We collect the details you give us when you create an account, place an order or contact us, and we use them for that specific purpose and nothing else. We do not track you across the web, we do not use hidden code that tells companies like Meta and Google what you do on our site, and we never send newsletters you did not ask for. We will never sign you up for anything.\nWe never sell your data, and we never will - no matter what we are offered. iDEFY is a brand under AIKON Media in Denmark, and AIKON Media is responsible for your data. You will find our company details in our Legal Notice."}},{"@type":"Question","name":"What data do you collect about me?","acceptedAnswer":{"@type":"Answer","text":"When you create an account, we keep your name, email and password, so you can log in and see your orders. When you place an order, we keep your name, email, shipping address and what you bought, so we can make, ship and invoice it. Card details are handled by Stripe. When you use the contact form, we get your name, email and message, so we can reply.\nWe need the order details to fulfil our agreement with you, and without them we cannot send your order. We keep bookkeeping records because the law requires it, and we answer your messages because you asked us to. We never make automated decisions about you."}},{"@type":"Question","name":"Does iDEFY use cookies?","acceptedAnswer":{"@type":"Answer","text":"We only use the cookies the shop needs to work: they remember your basket, keep you logged in, get you through checkout and protect against fraud. All analytics and marketing cookies are switched off.\nOn your first visit, we ask you to choose the region you are shopping from, so we can show you the right prices and only the products we can ship to your region. If you click on or tap Accept, your region is saved in a cookie for up to 400 days, depending on your browser. If you click on or tap Decline, the cookie is deleted when you close your browser. The cookie only holds your region, and you can change it at any time by clicking on or tapping the globe icon at the top of the page.\nWe do not use tracking pixels - small pieces of hidden code that tell companies like Meta and Google what you do on a website. Nobody follows you around the web because you visited us.\nWhen you click on or tap the heart icon on a product, it is saved as a favourite in your browser on your device. We never receive your favourites, and you can remove them at any time by clicking on or tapping the heart icon again or by clearing your browser data."}},{"@type":"Question","name":"Do you share my data?","acceptedAnswer":{"@type":"Answer","text":"We only share your data with the companies named below. Squarespace runs the website, your account and the orders, and Printful makes and ships your order, so Printful gets your name, shipping address and what you bought. Your payment details only go to Stripe. We share nothing with Gildan, Yupoong, Beechfield or anyone else.\nSquarespace and Stripe also use some technical data, such as your IP address, on their own account to keep their services secure and stop fraud. Their own privacy policies cover that. Some of these companies process data outside the EU, for example in the USA. When they do, the transfer is protected by the EU-US Data Privacy Framework or the European Commission’s standard contractual clauses.\nRead the privacy policies of Squarespace, Stripe and Printful."}},{"@type":"Question","name":"How long do you keep my data?","acceptedAnswer":{"@type":"Answer","text":"We only keep your data for as long as we need it for the reason we collected it. That is the rule in the EU’s data protection law, the GDPR.\nIf you want your account deleted, please contact us using our contact form. Order and payment records are kept for as long as accounting, tax and consumer laws require, and that period depends on the country. If possible, we delete your contact form messages immediately after we have replied. If not, we only keep them for as long as we need them to help you and to handle any claims about your case."}},{"@type":"Question","name":"What are my rights?","acceptedAnswer":{"@type":"Answer","text":"You have the same rights wherever you live. You can ask to see the data we hold about you, have it corrected or deleted, get a copy to take elsewhere, or limit or object to how we use it. If you have given your consent to something, you can withdraw it at any time.\nContact us through our contact form. We usually reply within 24 hours on weekdays, but it may take a little longer at weekends and on holidays. If you are not happy with our answer, you can complain to the data protection authority where you live. You can find it in the IAPP’s global directory."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/privacy#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Privacy","item":"https://www.idefy.global/privacy"}]}]}</script>
```

## 11. Refunds and returns

Kodeblokken på /refunds-and-returns. Siden forklarer fortrydelsesretten, hvordan og hvortil man returnerer, hvornår pengene kommer tilbage, og hvad man gør ved en fejl på varen. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label"><span class="idf-brand">iDEFY</span>’s policies on Returns &amp; Refunds</p>
<h1>Refunds &amp; Returns</h1>
<p class="idf-top__intro idf-body">Did you change your mind, or maybe your new apparel did not fit? Whatever the reason, <span class="idf-brand">iDEFY</span> wants you to be happy with your order.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How long do I have to change my mind?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>You can return your order within 14 days, no matter where you live in the world, and you do not have to give us a reason. The 14 days start on the day you receive your order. If your order arrives in more than one parcel, they start on the day you receive the last one.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>How do I return my order?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Tell us through our <a href="/contact">contact form</a> that you want to return your order, and remember your order number. Then send the items back to us no later than 14 days after you told us.</p>
<p>You pay the cost of sending your return to us.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>Where do I send my return?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a><br>Hvidemosevej 13A<br>4070 Kirke Hyllinge<br>Denmark</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>Can I try on my new apparel?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>You are welcome to try on your items, just like you would in a physical shop.</p>
<p>Please do not wear or wash your new <span class="idf-brand">iDEFY</span> apparel unless you have decided to keep it: We cannot give you a full refund for items that do not come back as new.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>When do I get my money back?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We refund the price of the items you return, including what you paid for shipping, no later than 14 days after you told us that you want to return them. We may wait with the refund until we have received your return, or until you have shown us that you have sent it.</p>
<p>You get your money back the same way you paid.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>What if my order arrives damaged, defective or misprinted?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>If your order arrives damaged, defective or misprinted, contact us through our <a href="/contact">contact form</a>, with a photo if possible, and we will send you a new one or refund you. You do not need to send the item back.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/refunds-and-returns#webpage","url":"https://www.idefy.global/refunds-and-returns","name":"Refunds & Returns","description":"Did you change your mind, or maybe your new apparel did not fit? Whatever the reason, iDEFY wants you to be happy with your order.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/refunds-and-returns#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How long do I have to change my mind?","acceptedAnswer":{"@type":"Answer","text":"You can return your order within 14 days, no matter where you live in the world, and you do not have to give us a reason. The 14 days start on the day you receive your order. If your order arrives in more than one parcel, they start on the day you receive the last one."}},{"@type":"Question","name":"How do I return my order?","acceptedAnswer":{"@type":"Answer","text":"Tell us through our contact form that you want to return your order, and remember your order number. Then send the items back to us no later than 14 days after you told us.\nYou pay the cost of sending your return to us."}},{"@type":"Question","name":"Where do I send my return?","acceptedAnswer":{"@type":"Answer","text":"AIKON Media\nHvidemosevej 13A\n4070 Kirke Hyllinge\nDenmark"}},{"@type":"Question","name":"Can I try on my new apparel?","acceptedAnswer":{"@type":"Answer","text":"You are welcome to try on your items, just like you would in a physical shop.\nPlease do not wear or wash your new iDEFY apparel unless you have decided to keep it: We cannot give you a full refund for items that do not come back as new."}},{"@type":"Question","name":"When do I get my money back?","acceptedAnswer":{"@type":"Answer","text":"We refund the price of the items you return, including what you paid for shipping, no later than 14 days after you told us that you want to return them. We may wait with the refund until we have received your return, or until you have shown us that you have sent it.\nYou get your money back the same way you paid."}},{"@type":"Question","name":"What if my order arrives damaged, defective or misprinted?","acceptedAnswer":{"@type":"Answer","text":"If your order arrives damaged, defective or misprinted, contact us through our contact form, with a photo if possible, and we will send you a new one or refund you. You do not need to send the item back."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/refunds-and-returns#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Refunds & Returns","item":"https://www.idefy.global/refunds-and-returns"}]}]}</script>
```

## 12. Responsibility

Kodeblokken på /responsibility. Siden fortæller, hvem der laver, broderer og trykker produkterne, og hvem der står for websitet og betalingerne, og hvordan de hver især tager ansvar. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Responsibility and Sustainability</p>
<h1>Responsibility</h1>
<p class="idf-top__intro idf-body">Every piece you wear from <span class="idf-brand">iDEFY</span> passes through many hands before it reaches you, and we care about every one of them.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How does <span class="idf-brand">iDEFY</span> take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Standing up against injustice only makes sense if the clothes are made the right way. <span class="idf-brand">iDEFY</span> is about treating each other and the environment with the utmost respect, so we could never work with partners who do not.</p>
<p>That is why we chose our partners carefully. Below you can read what <a href="https://www.printful.com/" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>, <a href="http://yupoong.com/en/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://beechfieldbrands.com/responsibility-choose-better" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.gildan.com/us/en" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://www.squarespace.com/about/inclusion-and-impact" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://stripe.com/climate" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a> do, and follow the links to their own pages on the subject.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>Who embroiders and prints the products, and how do they take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> makes every product only after it has been ordered, so there is no unsold stock. <a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> points to figures from the <a href="https://www.eea.europa.eu/en/analysis/publications/the-destruction-of-returned-and-unsold-textiles-in-europes-circular-economy" target="_blank" rel="noopener">European Environment Agency<span class="idf-sr"> (opens in a new window)</span></a> showing that 21% of produced textiles remain unsold and end up in landfill.</p>
<p><a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> fulfils and ships 86% of its orders locally. All of <a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>’s major suppliers have signed its <a href="https://www.printful.com/blog/sustainability-2023-printful" target="_blank" rel="noopener">Vendor Compliance Manual<span class="idf-sr"> (opens in a new window)</span></a>, and since 2022 <a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> has worked with <a href="https://www.sedex.com/" target="_blank" rel="noopener">Sedex<span class="idf-sr"> (opens in a new window)</span></a>, an ethical trade service provider.</p>
<p>Packages that cannot be delivered to our customers are sent back to our print and embroidery partner. If they are not claimed within 30 days, our partner donates them to charity.</p>
<p>All people displayed on the website were created using AI by our partners.</p>
<p><a href="https://www.printful.com/uk/sustainability-responsibility" target="_blank" rel="noopener">Read more<span class="idf-sr"> (opens in a new window)</span></a></p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>Who manufactures the beanies and caps, and how do they take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><a href="http://yupoong.com/en/brand-story/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a> is behind the <a href="https://www.flexfit.com/technology/flexfit" target="_blank" rel="noopener">Flexfit<span class="idf-sr"> (opens in a new window)</span></a> brand which is the global standard for stretch-fit caps, famous for its patented spandex sweatband that molds comfortably to any head size without an adjustable strap - they make our caps and our cuffed beanies. With its <a href="https://www.flexfit.com/sustainability/rescued-and-renewed" target="_blank" rel="noopener">Rescued + Renewed Collection<span class="idf-sr"> (opens in a new window)</span></a>, <a href="http://yupoong.com/en/sustainable/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a> makes headwear from recycled plastic bottles and mesh nets and works to make the headwear industry more sustainable. Our all-over print beanies are made by <a href="https://www.printful.com/all-over-print" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> itself. <a href="https://www.printful.com/all-over-print" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>’s own team cuts and sews them by hand, and only once an order has been placed. Our pom pom beanies are made by <a href="https://www.beechfield.com/" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a>, a member of <a href="https://www.onepercentfortheplanet.org/" target="_blank" rel="noopener">1% for the Planet<span class="idf-sr"> (opens in a new window)</span></a> that gives 1% of its annual sales to help preserve and restore the natural environment. As a <a href="https://www.sedex.com/" target="_blank" rel="noopener">Sedex<span class="idf-sr"> (opens in a new window)</span></a> member, <a href="https://beechfieldbrands.com/sustainability" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a> also maps its supply chain and asks higher-risk suppliers to have a social ethical audit.</p>
<p><a href="http://yupoong.com/en/sustainable/" target="_blank" rel="noopener">Read more<span class="idf-sr"> (opens in a new window)</span></a></p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>Who manufactures the T-shirts and hoodies, and how do they take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><a href="https://www.gildan.com/us/en" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a> makes our T-shirts and hoodies. <a href="https://gildancorp.com/en/responsibility/recognitions-and-partnerships/" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a> works with the <a href="https://www.fairlabor.org/" target="_blank" rel="noopener">Fair Labor Association<span class="idf-sr"> (opens in a new window)</span></a>, <a href="https://wrapcompliance.org/en/" target="_blank" rel="noopener">WRAP<span class="idf-sr"> (opens in a new window)</span></a> and <a href="https://www.oeko-tex.com/en/" target="_blank" rel="noopener">Oeko-Tex<span class="idf-sr"> (opens in a new window)</span></a>, and its responsibility work covers areas such as ethical labour practices, living wage, climate, water and circularity. In 2022 <a href="https://gildancorp.com/en/responsibility/" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a> launched its <a href="https://gildancorp.com/en/responsibility/our-sustainability-strategy/" target="_blank" rel="noopener">Next Generation Sustainability strategy<span class="idf-sr"> (opens in a new window)</span></a> with commitments for 2030.</p>
<p><a href="https://gildancorp.com/en/responsibility/" target="_blank" rel="noopener">Read more<span class="idf-sr"> (opens in a new window)</span></a></p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>Who runs the website platform, and how do they take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Our website runs on <a href="https://www.squarespace.com/about/inclusion-and-impact" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a>. <a href="https://www.squarespace.com/about/inclusion-and-impact" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> has seven global employee resource groups and gives its employees up to 20 weeks of paid family care leave and matches their donations to non-profit and social impact organisations with up to $600 or €600 per employee per year.</p>
<p>In 2023 <a href="https://newsroom.squarespace.com/blog/squarespace-releases-its-inaugural-environmental-social-and-governance-report" target="_blank" rel="noopener">Squarespace<span class="idf-sr"> (opens in a new window)</span></a> published its first environmental, social and governance (ESG) report, which covers employee engagement, environmental sustainability, and data privacy and security.</p>
<p><a href="https://www.squarespace.com/about/inclusion-and-impact" target="_blank" rel="noopener">Read more<span class="idf-sr"> (opens in a new window)</span></a></p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>Who handles the payments, and how do they take responsibility?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Payments on our website are handled by <a href="https://stripe.com/climate" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>. In 2019 <a href="https://frontierclimate.com/writing/launch" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a> announced that it would start buying carbon removal, with an initial commitment of $1 million. Carbon removal is bought by the ton, so each purchase covers a specific number of tons of carbon dioxide.</p>
<p>Through <a href="https://stripe.com/climate" target="_blank" rel="noopener">Stripe Climate<span class="idf-sr"> (opens in a new window)</span></a> businesses can direct a percentage of their revenue to early-stage carbon removal companies. <span class="idf-brand">iDEFY</span> supports this work by donating 0.5% of all our sales to <a href="https://stripe.com/climate" target="_blank" rel="noopener">Stripe Climate<span class="idf-sr"> (opens in a new window)</span></a>.</p>
<p><a href="https://frontierclimate.com/" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a> also owns <a href="https://frontierclimate.com/" target="_blank" rel="noopener">Frontier<span class="idf-sr"> (opens in a new window)</span></a>, which has committed to buying $1.8 billion of carbon removal by 2040.</p>
<p><a href="https://stripe.com/climate" target="_blank" rel="noopener">Read more<span class="idf-sr"> (opens in a new window)</span></a></p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/responsibility#webpage","url":"https://www.idefy.global/responsibility","name":"Responsibility","description":"Every piece you wear from iDEFY passes through many hands before it reaches you, and we care about every one of them.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/responsibility#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How does iDEFY take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Standing up against injustice only makes sense if the clothes are made the right way. iDEFY is about treating each other and the environment with the utmost respect, so we could never work with partners who do not.\nThat is why we chose our partners carefully. Below you can read what Printful, Yupoong, Beechfield, Gildan, Squarespace and Stripe do, and follow the links to their own pages on the subject."}},{"@type":"Question","name":"Who embroiders and prints the products, and how do they take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Printful makes every product only after it has been ordered, so there is no unsold stock. Printful points to figures from the European Environment Agency showing that 21% of produced textiles remain unsold and end up in landfill.\nPrintful fulfils and ships 86% of its orders locally. All of Printful’s major suppliers have signed its Vendor Compliance Manual, and since 2022 Printful has worked with Sedex, an ethical trade service provider.\nPackages that cannot be delivered to our customers are sent back to our print and embroidery partner. If they are not claimed within 30 days, our partner donates them to charity.\nAll people displayed on the website were created using AI by our partners.\nRead more"}},{"@type":"Question","name":"Who manufactures the beanies and caps, and how do they take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Yupoong is behind the Flexfit brand which is the global standard for stretch-fit caps, famous for its patented spandex sweatband that molds comfortably to any head size without an adjustable strap - they make our caps and our cuffed beanies. With its Rescued + Renewed Collection, Yupoong makes headwear from recycled plastic bottles and mesh nets and works to make the headwear industry more sustainable. Our all-over print beanies are made by Printful itself. Printful’s own team cuts and sews them by hand, and only once an order has been placed. Our pom pom beanies are made by Beechfield, a member of 1% for the Planet that gives 1% of its annual sales to help preserve and restore the natural environment. As a Sedex member, Beechfield also maps its supply chain and asks higher-risk suppliers to have a social ethical audit.\nRead more"}},{"@type":"Question","name":"Who manufactures the T-shirts and hoodies, and how do they take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Gildan makes our T-shirts and hoodies. Gildan works with the Fair Labor Association, WRAP and Oeko-Tex, and its responsibility work covers areas such as ethical labour practices, living wage, climate, water and circularity. In 2022 Gildan launched its Next Generation Sustainability strategy with commitments for 2030.\nRead more"}},{"@type":"Question","name":"Who runs the website platform, and how do they take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Our website runs on Squarespace. Squarespace has seven global employee resource groups and gives its employees up to 20 weeks of paid family care leave and matches their donations to non-profit and social impact organisations with up to $600 or €600 per employee per year.\nIn 2023 Squarespace published its first environmental, social and governance (ESG) report, which covers employee engagement, environmental sustainability, and data privacy and security.\nRead more"}},{"@type":"Question","name":"Who handles the payments, and how do they take responsibility?","acceptedAnswer":{"@type":"Answer","text":"Payments on our website are handled by Stripe. In 2019 Stripe announced that it would start buying carbon removal, with an initial commitment of $1 million. Carbon removal is bought by the ton, so each purchase covers a specific number of tons of carbon dioxide.\nThrough Stripe Climate businesses can direct a percentage of their revenue to early-stage carbon removal companies. iDEFY supports this work by donating 0.5% of all our sales to Stripe Climate.\nStripe also owns Frontier, which has committed to buying $1.8 billion of carbon removal by 2040.\nRead more"}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/responsibility#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Responsibility","item":"https://www.idefy.global/responsibility"}]}]}</script>
```

## 13. Shipping info

Kodeblokken på /shipping-info. Siden forklarer leveringstider, fragtpriser, told og hvilke lande iDEFY sender til. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Information about delivery</p>
<h1>Shipping info</h1>
<p class="idf-top__intro idf-body">From the moment you order, and until the parcel is in your hands, this is what you can expect from <span class="idf-brand">iDEFY</span>.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How long does delivery take?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Every piece is embroidered or printed after you order it, so nothing is made in advance. On average, this takes two to five working days before your order is shipped: The actual day you order your product/products does not count, and neither do weekends and holidays.</p>
<p>Shipping time comes on top of that, and it depends on where you live.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>When will my order arrive?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>When your order has been shipped, the tracking page shows the estimated delivery date. Delays can happen, for example because of bad weather or the carrier, so if the date has passed, please give it three more working days.</p>
<p>Your order may arrive in more than one parcel: Each parcel has its own tracking number.</p>
<p>Read more on our <a href="/order-status">Order Status</a> page.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>What are the shipping prices?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>The shipping cost depends on where you live and what you order. When you have entered your address at checkout, you can see the shipping cost in your basket before you pay.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>Do I have to pay customs?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We do not collect customs duties or import taxes at checkout. Depending on where you live, you may have to pay customs duties, taxes or import fees in your own country. They are paid directly to customs, and the amount depends on the value of your order, the type of product and the rules in your country.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>Where does <span class="idf-brand">iDEFY</span> ship to?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p><span class="idf-brand">iDEFY</span> ships worldwide except to:</p>
<ul><li>Russia</li><li>Belarus</li><li>Cuba</li><li>Iran</li><li>Syria</li><li>North Korea</li><li>Venezuela</li><li>Ecuador</li><li>The Gaza Strip</li><li>The Crimea, Donetsk and Luhansk regions of Ukraine</li></ul>
<p>We cannot ship to these places due to legal restrictions, or because the carriers do not operate there. If anything changes that enables <span class="idf-brand">iDEFY</span> to serve one or more of the places mentioned above, we will adapt our business and announce it.</p></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/shipping-info#webpage","url":"https://www.idefy.global/shipping-info","name":"Shipping info","description":"From the moment you order, and until the parcel is in your hands, this is what you can expect from iDEFY.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/shipping-info#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How long does delivery take?","acceptedAnswer":{"@type":"Answer","text":"Every piece is embroidered or printed after you order it, so nothing is made in advance. On average, this takes two to five working days before your order is shipped: The actual day you order your product/products does not count, and neither do weekends and holidays.\nShipping time comes on top of that, and it depends on where you live."}},{"@type":"Question","name":"When will my order arrive?","acceptedAnswer":{"@type":"Answer","text":"When your order has been shipped, the tracking page shows the estimated delivery date. Delays can happen, for example because of bad weather or the carrier, so if the date has passed, please give it three more working days.\nYour order may arrive in more than one parcel: Each parcel has its own tracking number.\nRead more on our Order Status page."}},{"@type":"Question","name":"What are the shipping prices?","acceptedAnswer":{"@type":"Answer","text":"The shipping cost depends on where you live and what you order. When you have entered your address at checkout, you can see the shipping cost in your basket before you pay."}},{"@type":"Question","name":"Do I have to pay customs?","acceptedAnswer":{"@type":"Answer","text":"We do not collect customs duties or import taxes at checkout. Depending on where you live, you may have to pay customs duties, taxes or import fees in your own country. They are paid directly to customs, and the amount depends on the value of your order, the type of product and the rules in your country."}},{"@type":"Question","name":"Where does iDEFY ship to?","acceptedAnswer":{"@type":"Answer","text":"iDEFY ships worldwide except to:\nRussia\nBelarus\nCuba\nIran\nSyria\nNorth Korea\nVenezuela\nEcuador\nThe Gaza Strip\nThe Crimea, Donetsk and Luhansk regions of Ukraine\nWe cannot ship to these places due to legal restrictions, or because the carriers do not operate there. If anything changes that enables iDEFY to serve one or more of the places mentioned above, we will adapt our business and announce it."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/shipping-info#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Shipping info","item":"https://www.idefy.global/shipping-info"}]}]}</script>
```

## 14. Size charts

Kodeblokken på /size-charts. Størrelsestabellerne for caps, beanies, T-shirts og hoodies i centimeter og tommer (40 tabeller i alt) og vejledninger i at måle. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Size Information</p>
<h1>Size Charts</h1>
<p class="idf-top__intro idf-body">We want your new <span class="idf-brand">iDEFY</span> apparel to fit you perfectly, so please take a moment to find the correct size before you order.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>How do I find my size?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>All measurements come from the makers of our products through our partner <a href="https://www.printful.com/" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a>, and we show them in both centimetres (cm) and inches.</p>
<p>The measurements of the products may vary by up to 5 cm (2 inches). Tip: Measure a cap, beanie, T-shirt or hoodie you already own, and compare it with the measurements on this page.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>How do I measure my head?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Use a measuring tape that does not stretch. Place the end of the tape on your forehead and wrap it around the back of your head, 2.5 centimetres (1 inch) above your ears. Pinch the spot where the tape meets the end, lift the loop off your head and read the measurement. Be as careful as you can, so the measurement is as precise as possible.</p>
<p>Compare your measurement with A in the chart for your cap or beanie.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>What size are the caps?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>All our caps are one size, except the Closed-Back Structured Cap, which comes in S/M and L/XL. The drawing next to each chart shows what A, B, C and D measure.</p>
<h3 class="idf-sc__name">Flat Bill Cap<span class="idf-sc__model">Yupoong 6007</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/c901b9ea-2d06-4ba5-a288-8309d8c863ff/size-chart-flat-bill-cap-yupoong-6007.png" width="344" height="344" alt="The Flat Bill Cap with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Flat Bill Cap in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>54.94 to 60.02</td></tr><tr><th scope="row">B Crown height</th><td>11.43</td></tr><tr><th scope="row">C Peak length</th><td>6.10</td></tr><tr><th scope="row">D Peak width</th><td>18.01</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Flat Bill Cap in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>21.63 to 23.63</td></tr><tr><th scope="row">B Crown height</th><td>4.50</td></tr><tr><th scope="row">C Peak length</th><td>2.40</td></tr><tr><th scope="row">D Peak width</th><td>7.09</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">5 Panel Trucker Cap<span class="idf-sc__model">Yupoong 6006</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/7a9f94d4-693f-4998-baed-241404cdc27b/size-chart-5-panel-trucker-cap-yupoong-6006.png" width="344" height="344" alt="The 5 Panel Trucker Cap with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="5 Panel Trucker Cap in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>52.07 to 60.01</td></tr><tr><th scope="row">B Crown height</th><td>11.43</td></tr><tr><th scope="row">C Peak length</th><td>6.71</td></tr><tr><th scope="row">D Peak width</th><td>19.05</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="5 Panel Trucker Cap in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>20.50 to 23.63</td></tr><tr><th scope="row">B Crown height</th><td>4.50</td></tr><tr><th scope="row">C Peak length</th><td>2.64</td></tr><tr><th scope="row">D Peak width</th><td>7.50</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Retro Trucker Hat<span class="idf-sc__model">Yupoong 6606</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/09d7a94b-cf7a-4b64-a15a-d65008aa7440/size-chart-retro-trucker-hat-yupoong-6606.png" width="344" height="344" alt="The Retro Trucker Hat with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Retro Trucker Hat in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>54.93 to 60.01</td></tr><tr><th scope="row">B Crown height</th><td>9.98</td></tr><tr><th scope="row">C Peak length</th><td>6.50</td></tr><tr><th scope="row">D Peak width</th><td>17.20</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Retro Trucker Hat in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>21.63 to 23.63</td></tr><tr><th scope="row">B Crown height</th><td>3.93</td></tr><tr><th scope="row">C Peak length</th><td>2.56</td></tr><tr><th scope="row">D Peak width</th><td>6.77</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Classic Snapback<span class="idf-sc__model">Yupoong 6089M</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/dc18ea0a-b309-4187-8162-81b9ab6b6f04/size-chart-classic-snapback-yupoong-6089m.png" width="344" height="344" alt="The Classic Snapback with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Classic Snapback in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>51.00 to 59.99</td></tr><tr><th scope="row">B Crown height</th><td>11.51</td></tr><tr><th scope="row">C Peak length</th><td>6.50</td></tr><tr><th scope="row">D Peak width</th><td>18.01</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Classic Snapback in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>20.08 to 23.62</td></tr><tr><th scope="row">B Crown height</th><td>4.53</td></tr><tr><th scope="row">C Peak length</th><td>2.56</td></tr><tr><th scope="row">D Peak width</th><td>7.09</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Closed-Back Structured Cap<span class="idf-sc__model">Flexfit 6277</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/1d63ffa6-1f3a-440b-8da4-ffa7183b838a/size-chart-closed-back-structured-cap-flexfit-6277.png" width="344" height="344" alt="The Closed-Back Structured Cap with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Closed-Back Structured Cap in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S/M</th><th scope="col">L/XL</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>53.98 to 57.79</td><td>56.82 to 60.63</td></tr><tr><th scope="row">B Crown height</th><td>11.51</td><td>12.45</td></tr><tr><th scope="row">C Peak length</th><td>6.50</td><td>6.50</td></tr><tr><th scope="row">D Peak width</th><td>16.79</td><td>16.79</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Closed-Back Structured Cap in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S/M</th><th scope="col">L/XL</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>21.25 to 22.75</td><td>22.37 to 23.87</td></tr><tr><th scope="row">B Crown height</th><td>4.53</td><td>4.90</td></tr><tr><th scope="row">C Peak length</th><td>2.56</td><td>2.56</td></tr><tr><th scope="row">D Peak width</th><td>6.61</td><td>6.61</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Closed-Back Trucker Cap<span class="idf-sc__model">Flexfit 6511</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/ca6618b2-56b4-4a3c-96f3-026186e5a01a/size-chart-closed-back-trucker-cap-flexfit-6511.png" width="344" height="344" alt="The Closed-Back Trucker Cap with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Closed-Back Trucker Cap in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>60.96</td></tr><tr><th scope="row">B Crown height</th><td>15.24</td></tr><tr><th scope="row">C Peak length</th><td>6.99</td></tr><tr><th scope="row">D Peak width</th><td>17.78</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Closed-Back Trucker Cap in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>24.00</td></tr><tr><th scope="row">B Crown height</th><td>6.00</td></tr><tr><th scope="row">C Peak length</th><td>2.75</td></tr><tr><th scope="row">D Peak width</th><td>7.00</td></tr></tbody>
</table></div></div></div></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>What size are the beanies?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>All our beanies are one size, except the All-Over Beanie, which comes in S, M and L.</p>
<h3 class="idf-sc__name">Cuffed Beanie<span class="idf-sc__model">Yupoong 1501KC</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/2c861540-f744-4dd5-8305-7b09571441cb/size-chart-cuffed-beanie-yupoong-1501kc.png" width="344" height="344" alt="The Cuffed Beanie with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Cuffed Beanie in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Circumference</th><td>43.94 to 46.99</td></tr><tr><th scope="row">B Height</th><td>22.00</td></tr><tr><th scope="row">C Cuff height</th><td>7.49</td></tr><tr><th scope="row">D Cuff width</th><td>20.50</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Cuffed Beanie in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Circumference</th><td>17.30 to 18.50</td></tr><tr><th scope="row">B Height</th><td>8.66</td></tr><tr><th scope="row">C Cuff height</th><td>2.95</td></tr><tr><th scope="row">D Cuff width</th><td>8.07</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">All-Over Beanie<span class="idf-sc__model">Printful</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/c456f8b2-4f78-4543-b3f7-bb7017dbd84a/size-chart-all-over-beanie-printful-product.png" width="344" height="344" alt="The All-Over Beanie with A and B marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="All-Over Beanie, product, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th></tr></thead>
<tbody><tr><th scope="row">A Height</th><td>22.50</td><td>23.50</td><td>24.51</td></tr><tr><th scope="row">B Width</th><td>26.01</td><td>27.99</td><td>30.00</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="All-Over Beanie, product, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th></tr></thead>
<tbody><tr><th scope="row">A Height</th><td>8.86</td><td>9.25</td><td>9.65</td></tr><tr><th scope="row">B Width</th><td>10.24</td><td>11.02</td><td>11.81</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/f19e6807-e6a7-4fba-8db8-9218e6205b01/size-chart-all-over-beanie-printful-measure-yourself.png" width="344" height="344" alt="A head in profile with A marked for the All-Over Beanie" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="All-Over Beanie, measure yourself, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>52.98 to 55.98</td><td>55.98 to 58.98</td><td>59.26 to 62.00</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="All-Over Beanie, measure yourself, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th></tr></thead>
<tbody><tr><th scope="row">A Head circumference</th><td>20.86 to 22.04</td><td>22.04 to 23.22</td><td>23.33 to 24.41</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Pom Pom Beanie<span class="idf-sc__model">Beechfield B426</span></h3><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/0b7843f4-7e2d-4148-9d72-6aaaecc1af9d/size-chart-pom-pom-beanie-beechfield-b426.png" width="344" height="344" alt="The Pom Pom Beanie with A, B, C and D marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Pom Pom Beanie in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Circumference</th><td>50.98 to 54.99</td></tr><tr><th scope="row">B Height</th><td>20.98</td></tr><tr><th scope="row">C Cuff height</th><td>6.48</td></tr><tr><th scope="row">D Cuff width</th><td>22.10</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Pom Pom Beanie in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">One size</th></tr></thead>
<tbody><tr><th scope="row">A Circumference</th><td>20.07 to 21.65</td></tr><tr><th scope="row">B Height</th><td>8.26</td></tr><tr><th scope="row">C Cuff height</th><td>2.55</td></tr><tr><th scope="row">D Cuff width</th><td>8.70</td></tr></tbody>
</table></div></div></div></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>How do I measure a T-shirt or hoodie?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>The T-shirts and the hoodies each have two charts: one with the measurements of the product, and one with the measurements of your body, so you can compare them.</p>
<p>Length: Place the end of the tape next to the collar at the highest point of the shoulder, and pull it straight down to the bottom of the garment.</p>
<p>Chest: Measure around the fullest part of your chest, and keep the tape horizontal.</p>
<p>Width: Lay the product flat, and measure straight across the chest from one side to the other, just below the sleeves.</p>
<p>Sleeve length: Place the end of the tape at the centre of the back of the collar. Follow the top seam of the sleeve to the shoulder, hold the tape there, and continue down the sleeve to the end of it.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>What size are the T-shirts?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><h3 class="idf-sc__name">Women’s Basic Softstyle T-Shirt<span class="idf-sc__model">Gildan 64000L</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/49b853b0-1d5f-48b2-b4dc-bdb8eb2cd4cf/size-chart-womens-basic-softstyle-t-shirt-gildan-64000l-product.png" width="344" height="344" alt="The Women’s Basic Softstyle T-Shirt with A and B marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Women’s Basic Softstyle T-Shirt, product, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>64.77</td><td>66.04</td><td>68.58</td><td>71.12</td><td>72.39</td></tr><tr><th scope="row">B Width</th><td>43.18</td><td>48.26</td><td>53.34</td><td>58.42</td><td>63.50</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Women’s Basic Softstyle T-Shirt, product, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>25.50</td><td>26.00</td><td>27.00</td><td>28.00</td><td>28.50</td></tr><tr><th scope="row">B Width</th><td>17.00</td><td>19.00</td><td>21.00</td><td>23.00</td><td>25.00</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/946d1878-943c-4068-b9c6-2aeb446b9282/size-chart-womens-basic-softstyle-t-shirt-gildan-64000l-measure-yourself.png" width="344" height="344" alt="A person wearing the Women’s Basic Softstyle T-Shirt with A and B marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Women’s Basic Softstyle T-Shirt, measure yourself, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>64.77</td><td>66.04</td><td>68.58</td><td>71.12</td><td>72.39</td></tr><tr><th scope="row">B Chest</th><td>78.74 to 86.36</td><td>88.90 to 96.52</td><td>99.06 to 104.14</td><td>106.68 to 114.30</td><td>116.84 to 121.92</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Women’s Basic Softstyle T-Shirt, measure yourself, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>25.50</td><td>26.00</td><td>27.00</td><td>28.00</td><td>28.50</td></tr><tr><th scope="row">B Chest</th><td>31.00 to 34.00</td><td>35.00 to 38.00</td><td>39.00 to 41.00</td><td>42.00 to 45.00</td><td>46.00 to 48.00</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Unisex Classic Tee<span class="idf-sc__model">Gildan 5000</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/07188e03-8698-4b55-b852-589ce2dd8e05/size-chart-unisex-classic-tee-gildan-5000-product.png" width="344" height="344" alt="The Unisex Classic Tee with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Classic Tee, product, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td><td>88.90</td></tr><tr><th scope="row">B Width</th><td>45.72</td><td>50.80</td><td>55.88</td><td>60.96</td><td>66.04</td><td>71.12</td><td>76.20</td><td>81.28</td></tr><tr><th scope="row">C Sleeve length</th><td>39.70</td><td>43.18</td><td>46.99</td><td>50.80</td><td>54.61</td><td>57.91</td><td>61.47</td><td>64.26</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Classic Tee, product, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td><td>35.00</td></tr><tr><th scope="row">B Width</th><td>18.00</td><td>20.00</td><td>22.00</td><td>24.00</td><td>26.00</td><td>28.00</td><td>30.00</td><td>32.00</td></tr><tr><th scope="row">C Sleeve length</th><td>15.63</td><td>17.00</td><td>18.50</td><td>20.00</td><td>21.50</td><td>22.80</td><td>24.20</td><td>25.30</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/8cb7324a-75a0-483a-a3a5-d290da3373cd/size-chart-unisex-classic-tee-gildan-5000-measure-yourself.png" width="344" height="344" alt="A person wearing the Unisex Classic Tee with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Classic Tee, measure yourself, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td><td>88.90</td></tr><tr><th scope="row">B Chest</th><td>86.36 to 93.98</td><td>96.52 to 104.14</td><td>106.68 to 114.30</td><td>116.84 to 124.46</td><td>127.00 to 134.62</td><td>137.16 to 144.78</td><td>147.32 to 154.94</td><td>157.48 to 165.10</td></tr><tr><th scope="row">C Sleeve length</th><td>39.70</td><td>43.18</td><td>46.99</td><td>50.80</td><td>54.61</td><td>57.91</td><td>61.47</td><td>64.26</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Classic Tee, measure yourself, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td><td>35.00</td></tr><tr><th scope="row">B Chest</th><td>34.00 to 37.00</td><td>38.00 to 41.00</td><td>42.00 to 45.00</td><td>46.00 to 49.00</td><td>50.00 to 53.00</td><td>54.00 to 57.00</td><td>58.00 to 61.00</td><td>62.00 to 65.00</td></tr><tr><th scope="row">C Sleeve length</th><td>15.63</td><td>17.00</td><td>18.50</td><td>20.00</td><td>21.50</td><td>22.80</td><td>24.20</td><td>25.30</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Unisex Softstyle Tee<span class="idf-sc__model">Gildan 64000</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b546373c-d723-4b25-867e-90709ee76e84/size-chart-unisex-softstyle-tee-gildan-64000-product.png" width="344" height="344" alt="The Unisex Softstyle Tee with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Softstyle Tee, product, in centimetres"><table class="idf-sc__table idf-sc__table--9">
<thead><tr><th scope="col">Centimetres</th><th scope="col">XS</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td><td>88.90</td></tr><tr><th scope="row">B Width</th><td>40.64</td><td>45.72</td><td>50.80</td><td>55.88</td><td>60.96</td><td>66.04</td><td>71.12</td><td>76.20</td><td>81.28</td></tr><tr><th scope="row">C Sleeve length</th><td>39.37</td><td>42.55</td><td>45.40</td><td>48.58</td><td>51.75</td><td>54.93</td><td>57.79</td><td>60.33</td><td>63.50</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Softstyle Tee, product, in inches"><table class="idf-sc__table idf-sc__table--9">
<thead><tr><th scope="col">Inches</th><th scope="col">XS</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td><td>35.00</td></tr><tr><th scope="row">B Width</th><td>16.00</td><td>18.00</td><td>20.00</td><td>22.00</td><td>24.00</td><td>26.00</td><td>28.00</td><td>30.00</td><td>32.00</td></tr><tr><th scope="row">C Sleeve length</th><td>15.50</td><td>16.75</td><td>17.88</td><td>19.13</td><td>20.38</td><td>21.63</td><td>22.75</td><td>23.75</td><td>25.00</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/76827a0e-5ab6-42d9-b817-6c91ed48b2a0/size-chart-unisex-softstyle-tee-gildan-64000-measure-yourself.png" width="344" height="344" alt="A person wearing the Unisex Softstyle Tee with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Softstyle Tee, measure yourself, in centimetres"><table class="idf-sc__table idf-sc__table--9">
<thead><tr><th scope="col">Centimetres</th><th scope="col">XS</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td><td>88.90</td></tr><tr><th scope="row">B Chest</th><td>76.20 to 83.82</td><td>86.36 to 93.98</td><td>96.52 to 104.14</td><td>106.68 to 114.30</td><td>116.84 to 124.46</td><td>127.00 to 134.62</td><td>137.16 to 144.78</td><td>147.32 to 154.94</td><td>157.48 to 165.10</td></tr><tr><th scope="row">C Sleeve length</th><td>39.37</td><td>42.55</td><td>45.40</td><td>48.58</td><td>51.75</td><td>54.93</td><td>57.79</td><td>60.33</td><td>63.50</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Softstyle Tee, measure yourself, in inches"><table class="idf-sc__table idf-sc__table--9">
<thead><tr><th scope="col">Inches</th><th scope="col">XS</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td><td>35.00</td></tr><tr><th scope="row">B Chest</th><td>30.00 to 33.00</td><td>34.00 to 37.00</td><td>38.00 to 41.00</td><td>42.00 to 45.00</td><td>46.00 to 49.00</td><td>50.00 to 53.00</td><td>54.00 to 57.00</td><td>58.00 to 61.00</td><td>62.00 to 65.00</td></tr><tr><th scope="row">C Sleeve length</th><td>15.50</td><td>16.75</td><td>17.88</td><td>19.13</td><td>20.38</td><td>21.63</td><td>22.75</td><td>23.75</td><td>25.00</td></tr></tbody>
</table></div></div></div></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">07</span><h2>What size are the hoodies?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><h3 class="idf-sc__name">Unisex Heavy Blend Hoodie<span class="idf-sc__model">Gildan 18500</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/e54a3554-054c-47d5-b0e4-7c82e8931da4/size-chart-unisex-heavy-blend-hoodie-gildan-18500-product.png" width="344" height="344" alt="The Unisex Heavy Blend Hoodie with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Heavy Blend Hoodie, product, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td></tr><tr><th scope="row">B Width</th><td>50.80</td><td>55.88</td><td>60.96</td><td>66.04</td><td>71.12</td><td>76.20</td><td>81.28</td><td>86.36</td></tr><tr><th scope="row">C Sleeve length</th><td>85.09</td><td>87.63</td><td>90.17</td><td>92.71</td><td>95.25</td><td>97.79</td><td>100.33</td><td>102.87</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Heavy Blend Hoodie, product, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td></tr><tr><th scope="row">B Width</th><td>20.00</td><td>22.00</td><td>24.00</td><td>26.00</td><td>28.00</td><td>30.00</td><td>32.00</td><td>34.00</td></tr><tr><th scope="row">C Sleeve length</th><td>33.50</td><td>34.50</td><td>35.50</td><td>36.50</td><td>37.50</td><td>38.50</td><td>39.50</td><td>40.50</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b50474b0-b813-42e9-8017-d224e0e83c3d/size-chart-unisex-heavy-blend-hoodie-gildan-18500-measure-yourself.png" width="344" height="344" alt="A person wearing the Unisex Heavy Blend Hoodie with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Heavy Blend Hoodie, measure yourself, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td></tr><tr><th scope="row">B Chest</th><td>96.52 to 104.14</td><td>106.68 to 114.30</td><td>116.84 to 124.46</td><td>127.00 to 134.62</td><td>137.16 to 144.78</td><td>147.32 to 154.94</td><td>157.48 to 165.10</td><td>167.64 to 175.26</td></tr><tr><th scope="row">C Sleeve length</th><td>85.09</td><td>87.63</td><td>90.17</td><td>92.71</td><td>95.25</td><td>97.79</td><td>100.33</td><td>102.87</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Unisex Heavy Blend Hoodie, measure yourself, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td></tr><tr><th scope="row">B Chest</th><td>38.00 to 41.00</td><td>42.00 to 45.00</td><td>46.00 to 49.00</td><td>50.00 to 53.00</td><td>54.00 to 57.00</td><td>58.00 to 61.00</td><td>62.00 to 65.00</td><td>66.00 to 69.00</td></tr><tr><th scope="row">C Sleeve length</th><td>33.50</td><td>34.50</td><td>35.50</td><td>36.50</td><td>37.50</td><td>38.50</td><td>39.50</td><td>40.50</td></tr></tbody>
</table></div></div></div>
<h3 class="idf-sc__name">Zipped Unisex Heavy Blend Hoodie<span class="idf-sc__model">Gildan 18600</span></h3>
<h4 class="idf-sc__sub">Product</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/b2a46432-43cf-40ed-93d9-35e8acf57eaa/size-chart-zipped-unisex-heavy-blend-hoodie-gildan-18600-product.png" width="344" height="344" alt="The Zipped Unisex Heavy Blend Hoodie with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Zipped Unisex Heavy Blend Hoodie, product, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td></tr><tr><th scope="row">B Width</th><td>48.90</td><td>53.98</td><td>59.06</td><td>64.14</td><td>69.22</td><td>74.30</td><td>79.38</td><td>81.92</td></tr><tr><th scope="row">C Sleeve length</th><td>85.09</td><td>87.63</td><td>90.17</td><td>92.71</td><td>95.25</td><td>97.79</td><td>100.33</td><td>102.87</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Zipped Unisex Heavy Blend Hoodie, product, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td></tr><tr><th scope="row">B Width</th><td>19.25</td><td>21.25</td><td>23.25</td><td>25.25</td><td>27.25</td><td>29.25</td><td>31.25</td><td>32.25</td></tr><tr><th scope="row">C Sleeve length</th><td>33.50</td><td>34.50</td><td>35.50</td><td>36.50</td><td>37.50</td><td>38.50</td><td>39.50</td><td>40.50</td></tr></tbody>
</table></div></div></div>
<h4 class="idf-sc__sub">Measure yourself</h4><div class="idf-sc"><figure class="idf-sc__fig"><img src="https://images.squarespace-cdn.com/content/6aeeeecb0756137545022120/749cfee3-7431-4c1b-a8e0-7ce68a4c3da4/size-chart-zipped-unisex-heavy-blend-hoodie-gildan-18600-measure-yourself.png" width="344" height="344" alt="A person wearing the Zipped Unisex Heavy Blend Hoodie with A, B and C marked" loading="lazy"></figure><div class="idf-sc__tables"><div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Zipped Unisex Heavy Blend Hoodie, measure yourself, in centimetres"><table class="idf-sc__table">
<thead><tr><th scope="col">Centimetres</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>68.58</td><td>71.12</td><td>73.66</td><td>76.20</td><td>78.74</td><td>81.28</td><td>83.82</td><td>86.36</td></tr><tr><th scope="row">B Chest</th><td>96.52 to 104.14</td><td>106.68 to 114.30</td><td>116.84 to 124.46</td><td>127.00 to 134.62</td><td>137.16 to 144.78</td><td>147.32 to 154.94</td><td>157.48 to 165.10</td><td>167.64 to 175.26</td></tr><tr><th scope="row">C Sleeve length</th><td>85.09</td><td>87.63</td><td>90.17</td><td>92.71</td><td>95.25</td><td>97.79</td><td>100.33</td><td>102.87</td></tr></tbody>
</table></div>
<div class="idf-sc__scroll" role="region" tabindex="0" aria-label="Zipped Unisex Heavy Blend Hoodie, measure yourself, in inches"><table class="idf-sc__table">
<thead><tr><th scope="col">Inches</th><th scope="col">S</th><th scope="col">M</th><th scope="col">L</th><th scope="col">XL</th><th scope="col">2XL</th><th scope="col">3XL</th><th scope="col">4XL</th><th scope="col">5XL</th></tr></thead>
<tbody><tr><th scope="row">A Length</th><td>27.00</td><td>28.00</td><td>29.00</td><td>30.00</td><td>31.00</td><td>32.00</td><td>33.00</td><td>34.00</td></tr><tr><th scope="row">B Chest</th><td>38.00 to 41.00</td><td>42.00 to 45.00</td><td>46.00 to 49.00</td><td>50.00 to 53.00</td><td>54.00 to 57.00</td><td>58.00 to 61.00</td><td>62.00 to 65.00</td><td>66.00 to 69.00</td></tr><tr><th scope="row">C Sleeve length</th><td>33.50</td><td>34.50</td><td>35.50</td><td>36.50</td><td>37.50</td><td>38.50</td><td>39.50</td><td>40.50</td></tr></tbody>
</table></div></div></div></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/size-charts#webpage","url":"https://www.idefy.global/size-charts","name":"Size Charts","description":"We want your new iDEFY apparel to fit you perfectly, so please take a moment to find the correct size before you order.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/size-charts#breadcrumb"},"mainEntity":[{"@type":"Question","name":"How do I find my size?","acceptedAnswer":{"@type":"Answer","text":"All measurements come from the makers of our products through our partner Printful, and we show them in both centimetres (cm) and inches.\nThe measurements of the products may vary by up to 5 cm (2 inches). Tip: Measure a cap, beanie, T-shirt or hoodie you already own, and compare it with the measurements on this page."}},{"@type":"Question","name":"How do I measure my head?","acceptedAnswer":{"@type":"Answer","text":"Use a measuring tape that does not stretch. Place the end of the tape on your forehead and wrap it around the back of your head, 2.5 centimetres (1 inch) above your ears. Pinch the spot where the tape meets the end, lift the loop off your head and read the measurement. Be as careful as you can, so the measurement is as precise as possible.\nCompare your measurement with A in the chart for your cap or beanie."}},{"@type":"Question","name":"What size are the caps?","acceptedAnswer":{"@type":"Answer","text":"All our caps are one size, except the Closed-Back Structured Cap, which comes in S/M and L/XL. The drawing next to each chart shows what A, B, C and D measure.\nFlat Bill CapYupoong 6007\nCentimetres One size\nA Head circumference 54.94 to 60.02\nB Crown height 11.43\nC Peak length 6.10\nD Peak width 18.01\nInches One size\nA Head circumference 21.63 to 23.63\nB Crown height 4.50\nC Peak length 2.40\nD Peak width 7.09\n5 Panel Trucker CapYupoong 6006\nCentimetres One size\nA Head circumference 52.07 to 60.01\nB Crown height 11.43\nC Peak length 6.71\nD Peak width 19.05\nInches One size\nA Head circumference 20.50 to 23.63\nB Crown height 4.50\nC Peak length 2.64\nD Peak width 7.50\nRetro Trucker HatYupoong 6606\nCentimetres One size\nA Head circumference 54.93 to 60.01\nB Crown height 9.98\nC Peak length 6.50\nD Peak width 17.20\nInches One size\nA Head circumference 21.63 to 23.63\nB Crown height 3.93\nC Peak length 2.56\nD Peak width 6.77\nClassic SnapbackYupoong 6089M\nCentimetres One size\nA Head circumference 51.00 to 59.99\nB Crown height 11.51\nC Peak length 6.50\nD Peak width 18.01\nInches One size\nA Head circumference 20.08 to 23.62\nB Crown height 4.53\nC Peak length 2.56\nD Peak width 7.09\nClosed-Back Structured CapFlexfit 6277\nCentimetres S/M L/XL\nA Head circumference 53.98 to 57.79 56.82 to 60.63\nB Crown height 11.51 12.45\nC Peak length 6.50 6.50\nD Peak width 16.79 16.79\nInches S/M L/XL\nA Head circumference 21.25 to 22.75 22.37 to 23.87\nB Crown height 4.53 4.90\nC Peak length 2.56 2.56\nD Peak width 6.61 6.61\nClosed-Back Trucker CapFlexfit 6511\nCentimetres One size\nA Head circumference 60.96\nB Crown height 15.24\nC Peak length 6.99\nD Peak width 17.78\nInches One size\nA Head circumference 24.00\nB Crown height 6.00\nC Peak length 2.75\nD Peak width 7.00"}},{"@type":"Question","name":"What size are the beanies?","acceptedAnswer":{"@type":"Answer","text":"All our beanies are one size, except the All-Over Beanie, which comes in S, M and L.\nCuffed BeanieYupoong 1501KC\nCentimetres One size\nA Circumference 43.94 to 46.99\nB Height 22.00\nC Cuff height 7.49\nD Cuff width 20.50\nInches One size\nA Circumference 17.30 to 18.50\nB Height 8.66\nC Cuff height 2.95\nD Cuff width 8.07\nAll-Over BeaniePrintful\nProduct\nCentimetres S M L\nA Height 22.50 23.50 24.51\nB Width 26.01 27.99 30.00\nInches S M L\nA Height 8.86 9.25 9.65\nB Width 10.24 11.02 11.81\nMeasure yourself\nCentimetres S M L\nA Head circumference 52.98 to 55.98 55.98 to 58.98 59.26 to 62.00\nInches S M L\nA Head circumference 20.86 to 22.04 22.04 to 23.22 23.33 to 24.41\nPom Pom BeanieBeechfield B426\nCentimetres One size\nA Circumference 50.98 to 54.99\nB Height 20.98\nC Cuff height 6.48\nD Cuff width 22.10\nInches One size\nA Circumference 20.07 to 21.65\nB Height 8.26\nC Cuff height 2.55\nD Cuff width 8.70"}},{"@type":"Question","name":"How do I measure a T-shirt or hoodie?","acceptedAnswer":{"@type":"Answer","text":"The T-shirts and the hoodies each have two charts: one with the measurements of the product, and one with the measurements of your body, so you can compare them.\nLength: Place the end of the tape next to the collar at the highest point of the shoulder, and pull it straight down to the bottom of the garment.\nChest: Measure around the fullest part of your chest, and keep the tape horizontal.\nWidth: Lay the product flat, and measure straight across the chest from one side to the other, just below the sleeves.\nSleeve length: Place the end of the tape at the centre of the back of the collar. Follow the top seam of the sleeve to the shoulder, hold the tape there, and continue down the sleeve to the end of it."}},{"@type":"Question","name":"What size are the T-shirts?","acceptedAnswer":{"@type":"Answer","text":"Women’s Basic Softstyle T-ShirtGildan 64000L\nProduct\nCentimetres S M L XL 2XL\nA Length 64.77 66.04 68.58 71.12 72.39\nB Width 43.18 48.26 53.34 58.42 63.50\nInches S M L XL 2XL\nA Length 25.50 26.00 27.00 28.00 28.50\nB Width 17.00 19.00 21.00 23.00 25.00\nMeasure yourself\nCentimetres S M L XL 2XL\nA Length 64.77 66.04 68.58 71.12 72.39\nB Chest 78.74 to 86.36 88.90 to 96.52 99.06 to 104.14 106.68 to 114.30 116.84 to 121.92\nInches S M L XL 2XL\nA Length 25.50 26.00 27.00 28.00 28.50\nB Chest 31.00 to 34.00 35.00 to 38.00 39.00 to 41.00 42.00 to 45.00 46.00 to 48.00\nUnisex Classic TeeGildan 5000\nProduct\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 71.12 73.66 76.20 78.74 81.28 83.82 86.36 88.90\nB Width 45.72 50.80 55.88 60.96 66.04 71.12 76.20 81.28\nC Sleeve length 39.70 43.18 46.99 50.80 54.61 57.91 61.47 64.26\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 28.00 29.00 30.00 31.00 32.00 33.00 34.00 35.00\nB Width 18.00 20.00 22.00 24.00 26.00 28.00 30.00 32.00\nC Sleeve length 15.63 17.00 18.50 20.00 21.50 22.80 24.20 25.30\nMeasure yourself\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 71.12 73.66 76.20 78.74 81.28 83.82 86.36 88.90\nB Chest 86.36 to 93.98 96.52 to 104.14 106.68 to 114.30 116.84 to 124.46 127.00 to 134.62 137.16 to 144.78 147.32 to 154.94 157.48 to 165.10\nC Sleeve length 39.70 43.18 46.99 50.80 54.61 57.91 61.47 64.26\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 28.00 29.00 30.00 31.00 32.00 33.00 34.00 35.00\nB Chest 34.00 to 37.00 38.00 to 41.00 42.00 to 45.00 46.00 to 49.00 50.00 to 53.00 54.00 to 57.00 58.00 to 61.00 62.00 to 65.00\nC Sleeve length 15.63 17.00 18.50 20.00 21.50 22.80 24.20 25.30\nUnisex Softstyle TeeGildan 64000\nProduct\nCentimetres XS S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36 88.90\nB Width 40.64 45.72 50.80 55.88 60.96 66.04 71.12 76.20 81.28\nC Sleeve length 39.37 42.55 45.40 48.58 51.75 54.93 57.79 60.33 63.50\nInches XS S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00 35.00\nB Width 16.00 18.00 20.00 22.00 24.00 26.00 28.00 30.00 32.00\nC Sleeve length 15.50 16.75 17.88 19.13 20.38 21.63 22.75 23.75 25.00\nMeasure yourself\nCentimetres XS S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36 88.90\nB Chest 76.20 to 83.82 86.36 to 93.98 96.52 to 104.14 106.68 to 114.30 116.84 to 124.46 127.00 to 134.62 137.16 to 144.78 147.32 to 154.94 157.48 to 165.10\nC Sleeve length 39.37 42.55 45.40 48.58 51.75 54.93 57.79 60.33 63.50\nInches XS S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00 35.00\nB Chest 30.00 to 33.00 34.00 to 37.00 38.00 to 41.00 42.00 to 45.00 46.00 to 49.00 50.00 to 53.00 54.00 to 57.00 58.00 to 61.00 62.00 to 65.00\nC Sleeve length 15.50 16.75 17.88 19.13 20.38 21.63 22.75 23.75 25.00"}},{"@type":"Question","name":"What size are the hoodies?","acceptedAnswer":{"@type":"Answer","text":"Unisex Heavy Blend HoodieGildan 18500\nProduct\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36\nB Width 50.80 55.88 60.96 66.04 71.12 76.20 81.28 86.36\nC Sleeve length 85.09 87.63 90.17 92.71 95.25 97.79 100.33 102.87\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00\nB Width 20.00 22.00 24.00 26.00 28.00 30.00 32.00 34.00\nC Sleeve length 33.50 34.50 35.50 36.50 37.50 38.50 39.50 40.50\nMeasure yourself\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36\nB Chest 96.52 to 104.14 106.68 to 114.30 116.84 to 124.46 127.00 to 134.62 137.16 to 144.78 147.32 to 154.94 157.48 to 165.10 167.64 to 175.26\nC Sleeve length 85.09 87.63 90.17 92.71 95.25 97.79 100.33 102.87\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00\nB Chest 38.00 to 41.00 42.00 to 45.00 46.00 to 49.00 50.00 to 53.00 54.00 to 57.00 58.00 to 61.00 62.00 to 65.00 66.00 to 69.00\nC Sleeve length 33.50 34.50 35.50 36.50 37.50 38.50 39.50 40.50\nZipped Unisex Heavy Blend HoodieGildan 18600\nProduct\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36\nB Width 48.90 53.98 59.06 64.14 69.22 74.30 79.38 81.92\nC Sleeve length 85.09 87.63 90.17 92.71 95.25 97.79 100.33 102.87\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00\nB Width 19.25 21.25 23.25 25.25 27.25 29.25 31.25 32.25\nC Sleeve length 33.50 34.50 35.50 36.50 37.50 38.50 39.50 40.50\nMeasure yourself\nCentimetres S M L XL 2XL 3XL 4XL 5XL\nA Length 68.58 71.12 73.66 76.20 78.74 81.28 83.82 86.36\nB Chest 96.52 to 104.14 106.68 to 114.30 116.84 to 124.46 127.00 to 134.62 137.16 to 144.78 147.32 to 154.94 157.48 to 165.10 167.64 to 175.26\nC Sleeve length 85.09 87.63 90.17 92.71 95.25 97.79 100.33 102.87\nInches S M L XL 2XL 3XL 4XL 5XL\nA Length 27.00 28.00 29.00 30.00 31.00 32.00 33.00 34.00\nB Chest 38.00 to 41.00 42.00 to 45.00 46.00 to 49.00 50.00 to 53.00 54.00 to 57.00 58.00 to 61.00 62.00 to 65.00 66.00 to 69.00\nC Sleeve length 33.50 34.50 35.50 36.50 37.50 38.50 39.50 40.50"}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/size-charts#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Size Charts","item":"https://www.idefy.global/size-charts"}]}]}</script>
```

## 15. Terms of use

Kodeblokken på /terms-of-use. Sitets handelsbetingelser: ordrer, priser, betaling, levering, returnering, konto og hvilken lov der gælder. Siden består af en topboks med overskrift og en række fold ud-afsnit, hvor hvert afsnit er et spørgsmål. Nederst står strukturerede data (JSON-LD), hvor spørgsmålene og svarene står ord for ord, så søgemaskiner og AI-tjenester kan læse dem som FAQ.

```
<div class="idf idf-page">
<div class="idf-top">
<p class="idf-top__kicker idf-label">Rules</p>
<h1>Terms of use</h1>
<p class="idf-top__intro idf-body">Nobody enjoys reading terms, so we have kept ours as short and plain as we could.</p>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>When do these terms apply to me?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>These terms apply when you use our website or buy from us, and by placing an order you accept them. <span class="idf-brand">iDEFY</span> is a brand under <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a> in Denmark, and you will find our company details in our <a href="/legal-notice">Legal Notice</a>.</p>
<p>Nothing in these terms limits the rights you have as a consumer under the law where you live.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>How do orders work, and who makes the products?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>When you place an order, you get an order confirmation by email. The agreement between us becomes binding when we send you a second email saying that your order has been shipped.</p>
<p>Our T-shirts and hoodies are made by <a href="https://www.gildan.com/us/en" target="_blank" rel="noopener">Gildan<span class="idf-sr"> (opens in a new window)</span></a>, our caps and cuffed beanies by <a href="http://yupoong.com/en/" target="_blank" rel="noopener">Yupoong<span class="idf-sr"> (opens in a new window)</span></a>, our pom pom beanies by <a href="https://www.beechfield.com/" target="_blank" rel="noopener">Beechfield<span class="idf-sr"> (opens in a new window)</span></a> and our all-over print beanies by <a href="https://www.printful.com/all-over-print" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> itself. Our partner <a href="https://www.printful.com/sustainability-responsibility" target="_blank" rel="noopener">Printful<span class="idf-sr"> (opens in a new window)</span></a> embroiders or prints each piece after you order it, so nothing is embroidered or printed in advance. Colours can look slightly different on your screen than in real life, because they depend on your screen. All people displayed on the website were created using AI by our partners.</p>
<p>We may correct mistakes in our product descriptions and other content on the website. If a mistake affects an order you have placed, we will contact you, and you can choose to cancel the order and get your money back.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">03</span><h2>How do prices, payment and delivery work?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>We may correct mistakes in our prices. If a wrong price affects an order you have placed, we will contact you, and you can choose to cancel the order and get your money back.</p>
<p>Our prices include VAT where it applies. The shipping cost is shown before you pay, and nothing is added at checkout. Payments are handled by <a href="https://stripe.com/" target="_blank" rel="noopener">Stripe<span class="idf-sr"> (opens in a new window)</span></a>.</p>
<p>Depending on where you live, you may have to pay customs duties, taxes or import fees in your own country. They are paid directly to customs and are not collected by us. Read more on our <a href="/shipping-info">Shipping Info</a> page.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">04</span><h2>What if I want to return an item, or it is faulty?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>Read how returns and refunds work on our <a href="/refunds-and-returns">Refunds and Returns</a> page.</p>
<p>If your order arrives damaged, defective or misprinted, or never arrives, contact us through our <a href="/contact">contact form</a>, with a photo if possible, and we will send you a new one or refund you. You do not need to send the item back, and your legal rights if an item is faulty always apply.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">05</span><h2>What are the rules for my account and the website?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>You are responsible for keeping your password safe. If you think someone else has used your account, contact us right away.</p>
<p>You must not use our website for anything unlawful or try to interfere with how it works. The <span class="idf-brand">iDEFY</span> name, logos, designs and texts belong to <a href="https://aikon.media/" target="_blank" rel="noopener">AIKON Media<span class="idf-sr"> (opens in a new window)</span></a>, as described in our <a href="/legal-notice">Legal Notice</a>, and others may not use them commercially unless we have given our written consent.</p></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">06</span><h2>Which law applies, and how do I make a complaint?</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><p>To the extent the law allows, we are not responsible for indirect losses, and our liability for an order is limited to what you paid for it. This does not limit any liability that cannot lawfully be limited, and we are not responsible for delays caused by events outside our control.</p>
<p>These terms are governed by <a href="https://e-justice.europa.eu/topics/legislation-and-case-law/national-legislation/dk_en" target="_blank" rel="noopener">Danish law<span class="idf-sr"> (opens in a new window)</span></a>. You keep any rights that the law where you live gives you and that cannot be waived.</p>
<p>If you have a complaint, contact us first through our <a href="/contact">contact form</a>. If we cannot solve it together, you can get help here:</p>
<ul><li>In the <a href="https://european-union.europa.eu/index_en" target="_blank" rel="noopener">EU<span class="idf-sr"> (opens in a new window)</span></a>, Norway or Iceland: your local <a href="https://www.eccnet.eu/contact-your-local-ecc" target="_blank" rel="noopener">European Consumer Centre<span class="idf-sr"> (opens in a new window)</span></a>, which helps for free.</li><li>In the United Kingdom: the <a href="https://www.ukicc.info/" target="_blank" rel="noopener">UK International Consumer Centre<span class="idf-sr"> (opens in a new window)</span></a>.</li><li>Everywhere else: a consumer organisation in your country, which you can find through <a href="https://www.consumersinternational.org/members" target="_blank" rel="noopener">Consumers International<span class="idf-sr"> (opens in a new window)</span></a>.</li></ul></div>
</details>
</div>
</div>
<script type="application/ld+json">{"@context":"https://schema.org","@graph":[{"@type":"FAQPage","@id":"https://www.idefy.global/terms-of-use#webpage","url":"https://www.idefy.global/terms-of-use","name":"Terms of use","description":"Nobody enjoys reading terms, so we have kept ours as short and plain as we could.","inLanguage":"en","isPartOf":{"@id":"https://www.idefy.global/#website"},"publisher":{"@id":"https://www.idefy.global/#organization"},"breadcrumb":{"@id":"https://www.idefy.global/terms-of-use#breadcrumb"},"mainEntity":[{"@type":"Question","name":"When do these terms apply to me?","acceptedAnswer":{"@type":"Answer","text":"These terms apply when you use our website or buy from us, and by placing an order you accept them. iDEFY is a brand under AIKON Media in Denmark, and you will find our company details in our Legal Notice.\nNothing in these terms limits the rights you have as a consumer under the law where you live."}},{"@type":"Question","name":"How do orders work, and who makes the products?","acceptedAnswer":{"@type":"Answer","text":"When you place an order, you get an order confirmation by email. The agreement between us becomes binding when we send you a second email saying that your order has been shipped.\nOur T-shirts and hoodies are made by Gildan, our caps and cuffed beanies by Yupoong, our pom pom beanies by Beechfield and our all-over print beanies by Printful itself. Our partner Printful embroiders or prints each piece after you order it, so nothing is embroidered or printed in advance. Colours can look slightly different on your screen than in real life, because they depend on your screen. All people displayed on the website were created using AI by our partners.\nWe may correct mistakes in our product descriptions and other content on the website. If a mistake affects an order you have placed, we will contact you, and you can choose to cancel the order and get your money back."}},{"@type":"Question","name":"How do prices, payment and delivery work?","acceptedAnswer":{"@type":"Answer","text":"We may correct mistakes in our prices. If a wrong price affects an order you have placed, we will contact you, and you can choose to cancel the order and get your money back.\nOur prices include VAT where it applies. The shipping cost is shown before you pay, and nothing is added at checkout. Payments are handled by Stripe.\nDepending on where you live, you may have to pay customs duties, taxes or import fees in your own country. They are paid directly to customs and are not collected by us. Read more on our Shipping Info page."}},{"@type":"Question","name":"What if I want to return an item, or it is faulty?","acceptedAnswer":{"@type":"Answer","text":"Read how returns and refunds work on our Refunds and Returns page.\nIf your order arrives damaged, defective or misprinted, or never arrives, contact us through our contact form, with a photo if possible, and we will send you a new one or refund you. You do not need to send the item back, and your legal rights if an item is faulty always apply."}},{"@type":"Question","name":"What are the rules for my account and the website?","acceptedAnswer":{"@type":"Answer","text":"You are responsible for keeping your password safe. If you think someone else has used your account, contact us right away.\nYou must not use our website for anything unlawful or try to interfere with how it works. The iDEFY name, logos, designs and texts belong to AIKON Media, as described in our Legal Notice, and others may not use them commercially unless we have given our written consent."}},{"@type":"Question","name":"Which law applies, and how do I make a complaint?","acceptedAnswer":{"@type":"Answer","text":"To the extent the law allows, we are not responsible for indirect losses, and our liability for an order is limited to what you paid for it. This does not limit any liability that cannot lawfully be limited, and we are not responsible for delays caused by events outside our control.\nThese terms are governed by Danish law. You keep any rights that the law where you live gives you and that cannot be waived.\nIf you have a complaint, contact us first through our contact form. If we cannot solve it together, you can get help here:\nIn the EU, Norway or Iceland: your local European Consumer Centre, which helps for free.\nIn the United Kingdom: the UK International Consumer Centre.\nEverywhere else: a consumer organisation in your country, which you can find through Consumers International."}}]},{"@type":"BreadcrumbList","@id":"https://www.idefy.global/terms-of-use#breadcrumb","itemListElement":[{"@type":"ListItem","position":1,"name":"Home","item":"https://www.idefy.global/"},{"@type":"ListItem","position":2,"name":"Terms of use","item":"https://www.idefy.global/terms-of-use"}]}]}</script>
```

## 16. Videoer

Kodeblokken på /videoer. Siden viser iDEFYs seks videoer i to fold ud-afsnit, YouTube og TikTok, med CSS'en til videoernes gitter. Det lille script stopper videoerne, når et afsnit lukkes. Siden er skjult for søgemaskinerne.

```
<style>.idf-vids .idf-top h1 { margin-top: 0; }
.idf-vid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); column-gap: calc(8 * var(--ua) + 16 * var(--ub)); justify-content: start; }
@media (min-width: 1025px) { .idf-vid { grid-template-columns: repeat(3, calc((100% - 2 * calc(8 * var(--ua) + 16 * var(--ub))) / 5)); } }
.idf-vid__item { margin: 0; min-width: 0; display: flex; flex-direction: column; }
.idf-sec__body .idf-vid__item h3 { margin: 0 0 calc(4 * var(--ua) + 8 * var(--ub)); overflow-wrap: anywhere; }
.idf-vid__item video { display: block; width: 100%; height: auto; margin-top: auto; background: var(--c-black); }</style>
<div class="idf idf-page idf-vids" lang="da">
<div class="idf-top">
<h1>Videoer</h1>
</div>
<div class="idf-sections">
<details class="idf-sec">
<summary><span class="idf-sec__num">01</span><h2>YouTube</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><div class="idf-vid">
<figure class="idf-vid__item"><h3 id="idf-vid-1">YouTube, kvadratisk</h3><video controls playsinline preload="metadata" width="1080" height="1080" aria-labelledby="idf-vid-1" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b1286123e63fb77d25cb7c6/1796376082281/youtube-kvadratisk.mp4#t=0.001"></video></figure>
<figure class="idf-vid__item"><h3 id="idf-vid-2">YouTube, portræt</h3><video controls playsinline preload="metadata" width="1080" height="1920" aria-labelledby="idf-vid-2" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b1286a8382d73369f7e2341/1796376232057/youtube-portr%C3%A6t.mp4#t=0.001"></video></figure>
<figure class="idf-vid__item"><h3 id="idf-vid-3">YouTube, landskab</h3><video controls playsinline preload="metadata" width="1920" height="1080" aria-labelledby="idf-vid-3" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b1286c13e63fb77d25cc709/1796376258029/youtube-landskab.mp4#t=0.001"></video></figure>
</div></div>
</details>
<details class="idf-sec">
<summary><span class="idf-sec__num">02</span><h2>TikTok</h2><span class="idf-sec__icon"><svg aria-hidden="true" focusable="false" xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960"><path d="M480-345 240-585l56-56 184 184 184-184 56 56-240 240Z"/></svg></span></summary>
<div class="idf-sec__body"><div class="idf-vid">
<figure class="idf-vid__item"><h3 id="idf-vid-4">TikTok, kvadratisk</h3><video controls playsinline preload="metadata" width="1080" height="1080" aria-labelledby="idf-vid-4" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b12864c8beb44462f871c55/1796376140115/tiktok-kvadratisk.mp4#t=0.001"></video></figure>
<figure class="idf-vid__item"><h3 id="idf-vid-5">TikTok, portræt</h3><video controls playsinline preload="metadata" width="1080" height="1920" aria-labelledby="idf-vid-5" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b1286d48beb44462f872434/1796376276701/tiktok-portr%C3%A6t.mp4#t=0.001"></video></figure>
<figure class="idf-vid__item"><h3 id="idf-vid-6">TikTok, landskab</h3><video controls playsinline preload="metadata" width="1920" height="1080" aria-labelledby="idf-vid-6" src="https://static1.squarespace.com/static/6aeeeecb0756137545022120/t/6b1286e48beb44462f8724b0/1796376292762/tiktok-landskab.mp4#t=0.001"></video></figure>
</div></div>
</details>
</div>
</div>
<script>document.querySelectorAll('.idf-vids details').forEach(function (d) { d.addEventListener('toggle', function () { if (!d.open) d.querySelectorAll('video').forEach(function (v) { v.pause(); }); }); });</script>
```
