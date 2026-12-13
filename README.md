# CONZEX · Status Pages

Light glassmorphism status pages for all HTTP errors and site states.

Hosted CSS: **`https://cdn.conzex.com/default-page/main.css`**
Icon library: **Phosphor Icons** (`https://unpkg.com/@phosphor-icons/web@2.1.1`)
Font stack: **SF Pro / system-ui** (Apple-style)

---

## 1. Overview

Every page is a **standalone `.html` file** that:

- Loads only one shared stylesheet (`main.css`) — no inline `<style>` blocks
- Loads Phosphor Icons from unpkg
- Uses the same DOM structure (`.bg-scene`, `.glass-card`, `.content`, `.icon-wrapper`, `.title`, `.desc`)
- Renders correctly on mobile (media queries at `640px` and `400px` in `main.css`)

No JavaScript is required. No build step. No external images (everything is CSS gradients + SVG icons).

---

## 2. File List

| # | File | Title | Icon (Phosphor) | Tone |
|---|------|-------|-----------------|------|
| 1 | `400.html` | 400 Bad Request | `ph-warning-circle` | amber |
| 2 | `401.html` | 401 Unauthorized | `ph-lock-key` | blue |
| 3 | `403.html` | 403 Forbidden | `ph-prohibit` | red |
| 4 | `404.html` | 404 Not Found | `ph-magnifying-glass-minus` | red |
| 5 | `405.html` | 405 Method Not Allowed | `ph-hand-palm` | amber |
| 6 | `408.html` | 408 Request Timeout | `ph-timer` | amber |
| 7 | `413.html` | 413 Payload Too Large | `ph-file-x` | amber |
| 8 | `429.html` | 429 Too Many Requests | `ph-gauge` | amber |
| 9 | `500.html` | 500 Internal Server Error | `ph-warning-octagon` | red |
| 10 | `501.html` | 501 Not Implemented | `ph-wrench` | amber |
| 11 | `502.html` | 502 Bad Gateway | `ph-plugs` | red |
| 12 | `503.html` | 503 Service Unavailable | `ph-cloud-slash` | amber |
| 13 | `504.html` | 504 Gateway Timeout | `ph-hourglass` | amber |
| 14 | `account-suspended.html` | Account Suspended | `ph-user-minus` | red |
| 15 | `coming-soon.html` | Coming Soon | `ph-rocket-launch` | purple |
| 16 | `default-website-page.html` | Default Website Page | `ph-house-simple` | blue |
| 17 | `maintenance.html` | Maintenance | `ph-gear-six` | amber |
| 18 | `under-construction.html` | Under Construction | `ph-hard-hat` | amber |
| 19 | `website-moved.html` | Website Moved | `ph-arrow-square-out` | blue |
| 20 | `website-not-available.html` | Website Not Available | `ph-globe-slash` | red |

---

## 3. Standard Page Template

Every page follows this exact structure. Copy it and change only the four lines marked `← CHANGE`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.5">
  <title>{TITLE} · CONZEX</title>                              <!-- ← CHANGE -->
  <script src="https://unpkg.com/@phosphor-icons/web@2.1.1"></script>
  <link rel="stylesheet" href="https://cdn.conzex.com/default-page/main.css">
</head>
<body>
  <div class="bg-scene" aria-hidden="true">
    <div class="bg-shimmer"></div>
    <div class="bg-orb orb-1"></div>
    <div class="bg-orb orb-2"></div>
    <div class="bg-orb orb-3"></div>
    <div class="bg-orb orb-4"></div>
    <div class="bg-orb orb-5"></div>
  </div>
  <div class="glass-card" role="main" aria-live="polite">
    <div class="content">
      <div class="icon-wrapper tone-{TONE}">                  <!-- ← CHANGE tone -->
        <i class="icon ph ph-{ICON}" aria-hidden="true"></i> <!-- ← CHANGE icon -->
      </div>
      <h1 class="title">{TITLE}</h1>                          <!-- ← CHANGE -->
      <p class="desc">{DESCRIPTION}</p>
    </div>
  </div>
</body>
</html>
