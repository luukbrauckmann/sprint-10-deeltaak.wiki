# PageSpeed Insights

[Link naar insight](https://pagespeed.web.dev/analysis/https-www-amac-nl/076y7qn5w5?form_factor=mobile)

## Largest Contentful Paint (LCP)

### Oppertunities

- "Reduce unused JavaScript"

Er wordt veel JavaScript ingeladen waarvan een groot deel niet gebruikt wordt. Je kunt de ongebruikte JavaScript op verschillende manieren vinden. De makkelijkste manier is via de DevTools. Hier kun je in de sources en via een lighthouse test achterhalen welke blokken code ongebruikt zijn. Je kunt ook een bundler, zoals Webpack installeren in je applicatie. Die kan aangeven welke blokken code ongebruikt zijn en eventueel eruit filteren bij het builden. Wat ook kan helpen is je JavaScript bundelen en alleen includen waar je het echt gaat gebruiken.

- "Minify JavaScript"

De JavaScript bevat nog veel onnodige tekens en witruimtes. Je kunt de JavaScript minifyen met behulp van een compression tool, zoals Terser die alle onnodige witruimtes en code weg haalt.

- "Reduce unused CSS"

Er wordt veel CSS ingeladen waarvan een groot deel niet gebruikt wordt. Stel het inladen van niet kritieke CSS uit. Je kunt met packages als PurgeCSS ongebruikte CSS uit je build bestanden halen. 

### Diagnostics

- "Ensure text remains visible during webfont load"

Font bestanden kunnen grote bestanden zijn. Deze bestanden hebben tijd nodig om in te laden. Tijdens het inladen is alle text transparant. Door aan de `@font-face` in de CSS `font-display: swap;` toe te voegen. Dit verteld de browser dat wanneer de font nog niet is ingeladen dat ze de font van je systeem moeten gebruiken. Dit voorkomt de transparante tekst.

- "Avoid enormous network payloads Total size was 4,489 KiB"

Alle bestanden, zoals de html, CSS & JavaScript, maar ook assets, zoals afbeeldingen en webfonts vormen samen payloads. Wanneer je heel veel of te grote bestanden ophaalt overschrijd je uiteindelijk de norm van 1,600KiB. Dit kun je oplossen door bepaalde requests uit te stellen totdat ze echt nodig zijn. Je kunt je request minifyen en compressen. Je kunt moderne afbeelding formatten gebruiken, zoals WebP. Je kunt je afbeeldingen ook compressen.

## Cumulative Layout Shift (CLS)

### Oppertunities

Geen

### Diagnostics

- "Image elements do not have explicit width and height"

Foto's hebben geen breedte en hoogte geset. Zet een breedte en een hoogte voor het foto element.

## First Contentful Paint (FCP)

### Oppertunities

- "Minify JavaScript"

De JavaScript bevat nog veel onnodige tekens en witruimtes. Je kunt de JavaScript minifyen met behulp van een compression tool, zoals Terser die alle onnodige witruimtes en code weg haalt.

- "Reduce unused CSS"

Er wordt veel CSS ingeladen waarvan een groot deel niet gebruikt wordt. Stel het inladen van niet kritieke CSS uit. Je kunt met packages als PurgeCSS ongebruikte CSS uit je build bestanden halen. 

### Diagnostics

- "Ensure text remains visible during webfont load"

Font bestanden kunnen grote bestanden zijn. Deze bestanden hebben tijd nodig om in te laden. Tijdens het inladen is alle text transparant. Door aan de `@font-face` in de CSS `font-display: swap;` toe te voegen. Dit verteld de browser dat wanneer de font nog niet is ingeladen dat ze de font van je systeem moeten gebruiken. Dit voorkomt de transparante tekst.

- "Avoid enormous network payloads Total size was 4,489 KiB"

Alle bestanden, zoals de html, CSS & JavaScript, maar ook assets, zoals afbeeldingen en webfonts vormen samen payloads. Wanneer je heel veel of te grote bestanden ophaalt overschrijd je uiteindelijk de norm van 1,600KiB. Dit kun je oplossen door bepaalde requests uit te stellen totdat ze echt nodig zijn. Je kunt je request minifyen en compressen. Je kunt moderne afbeelding formatten gebruiken, zoals WebP. Je kunt je afbeeldingen ook compressen.

## Speed Index (SI)

### Oppertunities

- "Serve images in next-gen formats"

De foto's die ingeladen worden jpg's. Dit is een oudere format. Door een nieuwe format te gebruiken, zoals WebP kun je performance winnen, omdat die format tot wel 26% kleiner is dan PNG.

- "Efficiently encode images"

Voorkom het laden van te grote en scherpe foto's. Dit kun je oplossen door je foto's de downloaden via een CDN, of je kunt ze zelf met een tool compressen.

### Diagnostics

- "Serve static assets with an efficient cache policy 195 resources found"

Veel assets worden elke keer ingeladen. Veel van deze assets kunnen gecached worden. Door de assets te cachen kan het sneller ingeladen worden.

## Total Blocking Time (TBT)

### Oppertunities

- "Defer off-screen images"

Tijdens het laden worden er foto's ingeladen die niet direct te zien zijn op het scherm. Je kunt het laden van deze foto's uitstellen door ze te lazy-loaden. Dit kun je doen door een property aan de img tag in de html toe te voegen.

- "Avoid serving legacy JavaScript to modern browsers"

Door scripts voor oude browsers of oude scripts te serveren gaat de laadtijd van je website achteruit. Dit kun je oplossen door met polyfills & transforms. Dit zorgt ervoor dat oude browser de JavaScript wel kunnen gebruiken. Je kunt voor je gebundelde JavaScript ook een module/nomodule feature detection strategie toepassen om de hoeveelheid code naar de browser te reduceren.

### Diagnostics

- "Avoid an excessive DOM size 5,493 elements"

Voorkom een te grote DOM tree. Dit kun je voorkomen door onnodige element weg te laten. Een voorbeeld van hoe je dit kunt bereiken is m.b.v een virtual scroll.

- "Minimise main-thread work 16.1 s"

Dit komt doordat er teveel JavaScript wordt aangeroepen. Teveel functies ondernemen actie. Dit kun je voorkomen door kleiner bundles JavaScript in te laden. Je kunt je input handlers debouncen. Je kunt ook gebruik maken van web workers om een deel van de lading van de main thread af te halen.

- "Reduce the impact of third-party code Third-party code blocked the main thread for 490 ms"

3e partij code kan je laad tijd vertragen. Zorg dat deze bestanden pas ingeladen worden wanneer je pagina al is geladen.

- "Reduce JavaScript execution time 9.2 s"

Zorg ervoor dat er minder JavaScript ingeladen wordt. Dit kun je oplossen door kleinere JavaScript payloads te laden.