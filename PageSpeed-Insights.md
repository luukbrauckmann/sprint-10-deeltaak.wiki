# PageSpeed Insights

[Link naar insight voor mobile](https://pagespeed.web.dev/analysis/https-www-amac-nl/076y7qn5w5?form_factor=mobile)

## Largest Contentful Paint (LCP)

### Oppertunities

- "Reduce unused JavaScript"

Je kunt de ongebruikte JavaScript op verschillende manieren vinden. De makkelijkste manier is via de DevTools. Hier kun je in de sources en via een lighthouse test achterhalen welke blokken code ongebruikt zijn. Je kunt ook een bundler, zoals Webpack installeren in je applicatie. Die kan aangeven welke blokken code ongebruikt zijn en eventueel eruit filteren bij het builden. Wat ook kan helpen is je JavaScript bundelen en alleen includen waar je het echt gaat gebruiken.

- "Minify JavaScript"

Je kunt de JavaScript minifyen met behulp van een compression tool, zoals Terser die alle onnodige witruimtes en code weg haalt.

- "Reduce unused CSS"

### Diagnostics

- "Ensure text remains visible during webfont load"
- "Avoid enormous network payloads Total size was 4,489 KiB"
- "Avoid chaining critical requests 17 chains found"
- "Largest contentful paint element 1 element found"

## Cumulative Layout Shift (CLS)

### Oppertunities

Geen

### Diagnostics

- "Image elements do not have explicit width and height"
- "Avoid non-composited animations 3 animated elements found"

## First Contentful Paint (FCP)

### Oppertunities

- "Minify JavaScript"
- "Reduce unused CSS"

### Diagnostics

- "Ensure text remains visible during webfont load"
- "Avoid chaining critical requests 17 chains found"

## Speed Index (SI)

### Oppertunities

- "Serve images in next-gen formats"
- "Efficiently encode images"

### Diagnostics

- "Serve static assets with an efficient cache policy 195 resources found"
- "Keep request counts low and transfer sizes small 655 requests • 4,489 KiB"

## Total Blocking Time (TBT)

### Oppertunities

- "Defer off-screen images"
- "Avoid serving legacy JavaScript to modern browsers"

### Diagnostics

- "Avoid an excessive DOM size 5,493 elements"
- "Minimise main-thread work 16.1 s"
- "Reduce the impact of third-party code Third-party code blocked the main thread for 490 ms"
- "Reduce JavaScript execution time 9.2 s"
- "Avoid long main-thread tasks 20 long tasks found"