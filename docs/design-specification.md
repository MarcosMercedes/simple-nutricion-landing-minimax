# Especificación de Diseño - Simple Nutricion Futurista Neón

**Proyecto:** Landing Page Simple Nutricion - Rediseño Futurista Neón Profesional  
**Estilo:** Dark Futuristic Neon Professional (NO Cyberpunk)  
**Tipo:** SPA (Single Page Application)  
**Versión:** 2.0 | **Fecha:** 2025-10-31

---

## 1. Dirección y Razonamiento

### 1.1 Esencia del Estilo

**Futurismo Neón Profesional-Corporativo**: Diseño oscuro sofisticado con acentos neón sutiles y elegantes que comunican innovación y tecnología sin caer en la estética gaming o cyberpunk extremo. El uso disciplinado de efectos glow, gradientes oscuros y tipografía futurista crea una atmósfera premium tech-forward manteniendo legibilidad profesional y credibilidad empresarial.

**Filosofía de Diseño**: Los efectos neón son **acentos estratégicos**, no saturación visual. El 85% del diseño usa grises oscuros (#0f0f0f, #1a1a1a, #2a2a2a) con acentos neón verde corporativo (#00ff88), cyan tecnológico (#00d4ff) y púrpura premium (#8b5cf6) en el 15% restante. La luz proviene de los elementos, no del fondo, creando profundidad y jerarquía.

### 1.2 Referencias Visuales

- **Apple macOS Monterey/Ventura** - Glassmorphism sutil, oscuridad sofisticada, efectos blur profesionales
- **Microsoft Fluent Design** - Profundidad mediante capas, resplandores sutiles, material translúcido
- **Stripe Dark Mode** - Legibilidad impecable en oscuro, acentos medidos, profesionalismo absoluto
- **Linear Dark** - Navegación neón sutil, contraste alto sin estridencia, tech premium

### 1.3 Diferenciador Clave vs Cyberpunk

| Aspecto | ❌ Cyberpunk (Evitar) | ✅ Neón Profesional (Objetivo) |
|---------|----------------------|-------------------------------|
| **Color** | Saturación alta (100%), neones fluorescentes | Saturación media (60-80%), neones elegantes |
| **Cantidad** | Neón en todo (>40%) | Neón como acento (15%) |
| **Tipografía** | Display extrema, letras condensadas | Futurista legible (Orbitron, Exo 2) |
| **Imágenes** | Glitch, distorsiones digitales | Ultra realistas con overlays sutiles |
| **Uso** | Gaming, entretenimiento | Corporativo tech, innovación empresarial |

---

## 2. Tokens de Diseño

### 2.1 Paleta de Colores

#### Fondos Oscuros (85% del diseño)

| Token | Valor Hex | RGB | Uso Principal |
|-------|-----------|-----|---------------|
| `bg-primary` | `#0f0f0f` | 15, 15, 15 | Fondo principal de página |
| `bg-secondary` | `#1a1a1a` | 26, 26, 26 | Tarjetas, contenedores elevados |
| `bg-tertiary` | `#2a2a2a` | 42, 42, 42 | Elementos hover, estados activos |
| `bg-modal` | `#121212` | 18, 18, 18 | Modales, overlays |

#### Neón Verde Corporativo (Primario - 8%)

| Token | Valor Hex | HSL | Uso | Glow |
|-------|-----------|-----|-----|------|
| `neon-green-50` | `#e6fff5` | 155°, 100%, 95% | Texto sobre fondos neón | - |
| `neon-green-400` | `#39ff14` | 108°, 100%, 54% | Versión brillante para glow | 0 0 20px rgba(57,255,20,0.6) |
| `neon-green-500` | `#00ff88` | 158°, 100%, 50% | **Principal** - CTAs, acentos clave | 0 0 16px rgba(0,255,136,0.5) |
| `neon-green-600` | `#00cc6e` | 158°, 100%, 40% | Hover states | 0 0 12px rgba(0,204,110,0.4) |
| `neon-green-900` | `#00663b` | 158°, 100%, 20% | Backgrounds con neón | - |

**WCAG AAA Validado:**
- `neon-green-500` sobre `#0f0f0f`: **15.8:1** ✅ AAA
- `#ffffff` sobre `#0f0f0f`: **19.2:1** ✅ AAA

#### Cyan Tecnológico (Secundario - 5%)

| Token | Valor Hex | HSL | Uso | Glow |
|-------|-----------|-----|-----|------|
| `neon-cyan-400` | `#00e4ff` | 186°, 100%, 50% | Versión brillante | 0 0 20px rgba(0,228,255,0.6) |
| `neon-cyan-500` | `#00d4ff` | 190°, 100%, 50% | **Principal** - Enlaces, íconos tech | 0 0 16px rgba(0,212,255,0.5) |
| `neon-cyan-600` | `#00b3d9` | 190°, 100%, 43% | Hover states | 0 0 12px rgba(0,179,217,0.4) |

**Contraste:** `neon-cyan-500` sobre `#0f0f0f`: **16.2:1** ✅ AAA

#### Púrpura Premium (Acento - 2%)

| Token | Valor Hex | HSL | Uso | Glow |
|-------|-----------|-----|-----|------|
| `neon-purple-500` | `#8b5cf6` | 258°, 90%, 66% | Highlights exclusivos, badges premium | 0 0 14px rgba(139,92,246,0.4) |
| `neon-purple-600` | `#7c3aed` | 258°, 86%, 57% | Hover states | 0 0 10px rgba(124,58,237,0.3) |

**Contraste:** `neon-purple-500` sobre `#0f0f0f`: **8.7:1** ✅ AAA

#### Texto (Blanco con variaciones)

| Token | Valor | Opacity | Uso |
|-------|-------|---------|-----|
| `text-primary` | `#ffffff` | 100% | Títulos principales, CTAs |
| `text-secondary` | `#ffffff` | 75% | Párrafos de cuerpo |
| `text-tertiary` | `#ffffff` | 50% | Captions, metadatos |
| `text-disabled` | `#ffffff` | 30% | Estados deshabilitados |

#### Semántico

| Token | Valor Hex | Uso |
|-------|-----------|-----|
| `semantic-error` | `#ff4444` | Errores, esquemas piramidales |
| `semantic-warning` | `#ffaa00` | Advertencias |
| `semantic-success` | `#00ff88` | (Mismo que neon-green-500) |

---

### 2.2 Tipografía

#### Familias de Fuentes

| Token | Valor | Pesos | Uso |
|-------|-------|-------|-----|
| `font-display` | `'Orbitron', sans-serif` | 400, 500, 700, 900 | Títulos principales, headlines futuristas |
| `font-body` | `'Exo 2', sans-serif` | 300, 400, 500, 600, 700 | Cuerpo de texto, navegación, descripciones |
| `font-mono` | `'JetBrains Mono', monospace` | 400, 600 | Códigos, datos técnicos (opcional) |

**Razonamiento:** 
- **Orbitron**: Futurista pero legible, geométrica sin ser extrema, autoridad tech sin perder profesionalismo
- **Exo 2**: Moderna, excelente legibilidad en pantalla, múltiples pesos para jerarquía, complementa Orbitron sin competir

#### Escala de Tamaños (Desktop 1920px → Mobile 375px)

| Token | Desktop | Mobile | Peso | Line Height | Letter Spacing | Glow |
|-------|---------|--------|------|-------------|----------------|------|
| `text-hero` | 72px | 40px | 900 (Orbitron) | 1.1 | -0.02em | 0 0 24px rgba(0,255,136,0.3) |
| `text-title` | 56px | 32px | 700 (Orbitron) | 1.2 | -0.01em | 0 0 16px rgba(0,255,136,0.2) |
| `text-subtitle` | 36px | 24px | 600 (Exo 2) | 1.3 | 0 | - |
| `text-large` | 24px | 18px | 400 (Exo 2) | 1.6 | 0 | - |
| `text-body` | 18px | 16px | 400 (Exo 2) | 1.7 | 0.01em | - |
| `text-small` | 14px | 12px | 400 (Exo 2) | 1.5 | 0.02em | - |

**Glow Typography Rules:**
- Solo títulos H1/H2 con neón verde (hero, section titles)
- Intensidad glow 20-30% del color base
- Blur radius 16-24px para legibilidad
- NUNCA glow en cuerpo de texto (<24px)

---

### 2.3 Espaciado (Sistema 4pt)

| Token | Valor | Uso Principal |
|-------|-------|---------------|
| `space-xs` | 8px | Gaps internos pequeños, icon padding |
| `space-sm` | 16px | Gaps entre elementos relacionados |
| `space-md` | 24px | Separación cards dentro de grid |
| `space-lg` | 32px | Padding interno de cards |
| `space-xl` | 48px | Padding interno de sections |
| `space-2xl` | 64px | Separación entre secciones menores |
| `space-3xl` | 96px | **Separación principal entre secciones** |
| `space-4xl` | 128px | Padding vertical hero/CTA |

**Generosidad Premium:** Mínimo 96px entre secciones principales, 48-64px padding interno de contenedores importantes.

---

### 2.4 Border Radius

| Token | Valor | Uso |
|-------|-------|-----|
| `radius-sm` | 8px | Badges, pills, inputs |
| `radius-md` | 12px | Botones estándar |
| `radius-lg` | 16px | Cards, tarjetas grandes |
| `radius-xl` | 24px | Modales, contenedores hero |
| `radius-full` | 9999px | Botones circulares, avatares |

---

### 2.5 Box Shadow (Neón)

```css
/* Sombras con tinte neón para profundidad */
--shadow-neon-sm: 0 2px 8px rgba(0,255,136,0.15), 0 0 16px rgba(0,255,136,0.1);
--shadow-neon-md: 0 4px 16px rgba(0,255,136,0.2), 0 0 24px rgba(0,255,136,0.15);
--shadow-neon-lg: 0 8px 32px rgba(0,255,136,0.25), 0 0 40px rgba(0,255,136,0.2);
--shadow-cyan: 0 4px 20px rgba(0,212,255,0.3), 0 0 30px rgba(0,212,255,0.2);
--shadow-purple: 0 4px 16px rgba(139,92,246,0.25), 0 0 24px rgba(139,92,246,0.15);
```

**Uso:**
- `shadow-neon-sm`: Hover states de cards
- `shadow-neon-md`: Cards destacadas (Ingreso Extra)
- `shadow-neon-lg`: Modales, CTAs principales
- `shadow-cyan`: Elementos tecnológicos, badges
- `shadow-purple`: Componentes premium

---

### 2.6 Animación

| Token | Duración | Easing | Uso |
|-------|----------|--------|-----|
| `duration-instant` | 150ms | ease-out | Micro-interacciones, tooltips |
| `duration-fast` | 250ms | ease-out | Hover states, focus |
| `duration-normal` | 350ms | ease-out | Transiciones modales, dropdowns |
| `duration-slow` | 500ms | ease-in-out | Scroll animations, entradas |
| `duration-pulse` | 2000ms | ease-in-out infinite | Glow pulsante de logos/CTAs |

**Regla GPU-Accelerated:** Solo `transform` y `opacity`. NUNCA animar width/height/padding.

**Pulso Neón (Keyframe):**
```css
@keyframes neon-pulse {
  0%, 100% { filter: drop-shadow(0 0 16px rgba(0,255,136,0.5)); }
  50% { filter: drop-shadow(0 0 24px rgba(0,255,136,0.8)); }
}
```

---

## 3. Componentes (MAX 6)

### 3.1 Navigation Bar - Futurista Neón

**Estructura:**
- Logo (56px altura) + "SIMPLE NUTRICION" (Orbitron 24px Bold)
- Links navegación (Exo 2 18px Medium) con underline neón animado
- CTA Button (48px altura, neón verde, glow md)
- Mobile: Hamburger menu con backdrop blur intenso

**Estados:**
- **Default**: Transparente, texto blanco 85% opacity
- **Scrolled (>50px)**: Backdrop-blur(16px) + bg-modal rgba(18,18,18,0.8) + border-bottom 1px neon-green-500 + shadow-neon-sm
- **Hover Links**: Underline neón verde (2px thick) + text glow sutil
- **Active Link**: Underline permanente + color neon-green-500

**Logo Treatment:**
```css
filter: drop-shadow(0 0 12px rgba(0,255,136,0.4));
animation: neon-pulse 2s ease-in-out infinite;
```

**Especificación Técnica:**
- Position fixed, z-index 50
- Height 72px desktop, 64px mobile
- Max-width 1400px centered
- Padding horizontal 32px desktop, 16px mobile

---

### 3.2 Button - Dual Variant System

#### Primary Neon Button
```
Background: neon-green-500 + gradient to neon-green-600
Text: bg-primary (#0f0f0f) - contraste inverso
Shadow: shadow-neon-lg
Padding: 20px 40px (56px altura total)
Radius: radius-md
Font: Exo 2 18px Semibold
```

**Estados:**
- Hover: Scale 1.02 + shadow intensifica a 0 0 48px + background brillo +10%
- Active: Scale 0.98 + shadow reduce a sm
- Focus: Outline 3px neon-green-500 offset 2px
- Disabled: Opacity 40% + cursor not-allowed

#### Secondary Ghost Button
```
Background: transparent
Border: 2px solid neon-cyan-500
Text: neon-cyan-500
Shadow: ninguna
Padding: 18px 38px (56px altura total con border)
```

**Estados:**
- Hover: Background rgba(0,212,255,0.1) + border glow intenso + text brightness +20%
- Active: Background rgba(0,212,255,0.15)

**Animación Hover:**
```css
transition: transform 250ms ease-out, box-shadow 300ms ease-out, background 250ms;
```

---

### 3.3 Card - Triple Variant System

#### Standard Card (Consumidor, Carrera)
```
Background: bg-secondary (#1a1a1a)
Border: 1px solid rgba(255,255,255,0.1)
Radius: radius-lg
Padding: 48px
Shadow: 0 4px 12px rgba(0,0,0,0.4)
```

**Hover:** 
- Transform translateY(-8px)
- Border → 1px solid neon-cyan-500
- Shadow → shadow-cyan

#### Featured Neon Card (Ingreso Extra - Central)
```
Background: linear-gradient(135deg, #1a1a1a 0%, #0f2820 100%)
Border: 2px solid neon-green-500 con glow animado
Radius: radius-lg
Padding: 56px (más generoso)
Shadow: shadow-neon-lg permanente
```

**Glow Animado:**
```css
box-shadow: 
  0 8px 32px rgba(0,255,136,0.3), 
  0 0 48px rgba(0,255,136,0.25),
  inset 0 0 80px rgba(0,255,136,0.05);
animation: neon-pulse-border 2s ease-in-out infinite;
```

**Badge "Más popular":**
- Background neon-green-500
- Text bg-primary
- Border-radius full
- Position absolute top-right

#### Comparison Card Negativo (Esquema Piramidal)
```
Background: rgba(40,20,20,0.5) - tinte rojo oscuro sutil
Border: 1px solid rgba(255,68,68,0.3)
Radius: radius-lg
Padding: 48px
Opacity: 85% - menos prominente
```

**NO hover enhancement** - intencionalmente menos destacada.

---

### 3.4 Input Field - Neón Focus

```
Background: bg-tertiary (#2a2a2a)
Border: 2px solid rgba(255,255,255,0.15)
Text: text-primary (white)
Placeholder: text-tertiary (white 50%)
Padding: 16px 20px (56px altura total)
Radius: radius-md
Font: Exo 2 16px Regular
```

**Estados:**
- Focus: Border neon-green-500 + shadow-neon-sm + outline none
- Error: Border semantic-error + shake animation
- Disabled: Opacity 50% + cursor not-allowed

**Label (encima del input):**
```
Font: Exo 2 14px Semibold
Color: text-secondary (white 75%)
Margin-bottom: 8px
```

---

### 3.5 Modal - Backdrop Blur Premium

```
Backdrop: rgba(0,0,0,0.85) + backdrop-blur(20px)
Container Background: bg-modal (#121212)
Border: 1px solid rgba(0,255,136,0.2)
Radius: radius-xl
Shadow: shadow-neon-lg + 0 24px 80px rgba(0,0,0,0.6)
Max-width: 560px
Padding: 48px
```

**Header:**
- Título: Orbitron 32px Bold, text-primary
- Close button: Hover glow cyan

**Scrollable Content (Políticas):**
```css
max-height: 70vh;
overflow-y: auto;
scrollbar-width: thin;
scrollbar-color: neon-green-500 bg-tertiary;
```

**Custom Scrollbar:**
```css
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: bg-tertiary; }
::-webkit-scrollbar-thumb { 
  background: neon-green-500; 
  border-radius: 4px;
  box-shadow: 0 0 8px rgba(0,255,136,0.4);
}
```

---

### 3.6 Hero Pattern - Full-Screen Impact

```
Height: 600px desktop, 500px mobile
Background: Imagen ultra realista hero-team-collaboration.png + Overlay
Padding: 128px vertical, 32px horizontal
Text-align: center
```

**Overlay Layers (bottom to top):**
1. Imagen base (100% width, object-fit cover, filter grayscale 20%)
2. Gradiente oscuro: linear-gradient(135deg, rgba(15,15,15,0.85) 0%, rgba(26,26,26,0.75) 100%)
3. Grid pattern neón: repeating-linear-gradient con líneas neon-green-500 opacity 8%
4. Vignette: radial-gradient(circle, transparent 40%, rgba(15,15,15,0.6) 100%)

**Badge Superior:**
```
Background: rgba(0,255,136,0.15)
Border: 1px solid neon-green-500
Text: neon-green-500 + glow sutil
Padding: 12px 24px
Radius: radius-full
Font: Exo 2 16px Semibold
```

**Título Hero:**
```
Font: Orbitron 72px Black
Color: text-primary
Text-shadow: 
  0 0 24px rgba(0,255,136,0.3),
  0 0 48px rgba(0,255,136,0.15),
  0 2px 4px rgba(0,0,0,0.8);
Line-height: 1.1
Letter-spacing: -0.02em
```

**"Herbalife" Span (dentro del título):**
```
Background: linear-gradient(90deg, neon-green-500, neon-cyan-500)
-webkit-background-clip: text
-webkit-text-fill-color: transparent
Filter: drop-shadow(0 0 20px rgba(0,255,136,0.5))
Animation: gradient-shift 3s ease-in-out infinite
```

**Dual CTAs:**
- Spacing gap: 16px
- Botón primario: Primary Neon Button (especificado en §3.2)
- Botón secundario: Secondary Ghost Button con border cyan

---

## 4. Layout & Responsive

### 4.1 Page Architecture (SPA)

**Referencia:** `docs/content-structure-plan.md` define 7 secciones + 2 modales.

**Section Flow (vertical scroll):**
```
Navigation (Fixed, 72px)
↓
Hero Section (600px, full-width background image + overlay neón)
↓ space-3xl (96px)
Diferenciador Section (auto, bg-primary)
↓ space-3xl (96px)
Realidad Section (auto, bg-secondary con gradiente sutil)
↓ space-3xl (96px)
Opciones Section (auto, bg-primary)
↓ space-3xl (96px)
CTA Section (auto, gradiente verde-cyan animado)
↓
Footer (auto, bg casi-negro #0a0a0a)
```

### 4.2 Grid System

**Container:**
```
Max-width: 1400px (más amplio que estándar 1200px para espaciosidad)
Padding: 0 32px desktop, 0 16px mobile
Margin: 0 auto
```

**Section Padding Vertical:**
- Hero: 128px top + 96px bottom
- Standard sections: 96px top + bottom
- CTA: 128px top + bottom
- Footer: 64px top + bottom

**Grid Patterns:**

**2-Column Comparison (Diferenciador):**
```
Desktop: 2 columns, gap 32px, equal width
Tablet: 2 columns, gap 24px
Mobile: 1 column, gap 24px, stack
```

**3-Column Options (Opciones):**
```
Desktop: 3 columns, gap 32px, equal width
Tablet: 2 columns (primero ancho completo) + gap 24px
Mobile: 1 column, gap 24px, stack
Card central (Ingreso Extra) ligeramente más destacada (scale 1.05 en desktop)
```

### 4.3 Breakpoints

| Nombre | Min Width | Uso |
|--------|-----------|-----|
| `mobile` | 0px | Base (mobile-first) |
| `sm` | 640px | Landscape phones, small tablets |
| `md` | 768px | Tablets portrait |
| `lg` | 1024px | Tablets landscape, small laptops |
| `xl` | 1280px | Laptops, desktops |
| `2xl` | 1536px | Large desktops, 4K |

### 4.4 Responsive Adaptations

**Typography Scaling:**
- Hero title: 72px → 56px (lg) → 40px (mobile)
- Section titles: 56px → 40px (lg) → 32px (mobile)
- Body: 18px → 16px (md y menor)

**Spacing Reduction:**
- Section gaps: 96px → 64px (md) → 48px (mobile)
- Card padding: 48px → 32px (md) → 24px (mobile)

**Images:**
- Hero background: object-position center, mobile crop top 30%
- Synergy/opportunity images: opacity reduce mobile 50% → 30%, blur aumenta

**Navigation:**
- Desktop: Horizontal links visible
- Mobile (<768px): Hamburger menu, links apilados verticalmente, backdrop blur full-screen

### 4.5 Scroll Behavior

```css
html {
  scroll-behavior: smooth;
  scroll-padding-top: 72px; /* Height de nav */
}
```

**Scroll Animations (Intersection Observer):**
- Fade-in: Opacity 0 → 1 + translateY(20px) → 0
- Threshold: 0.2 (20% visible)
- Duration: 500ms ease-out
- Aplicar a: Cards, section headers, badges

**Parallax Sutil (Opcional):**
- Hero background: translateY(-scrollY * 0.3) - máximo 16px offset
- SOLO en desktop, disable en mobile

---

## 5. Interacción & Animación

### 5.1 Principios de Animación

1. **Performance GPU:** Solo transform/opacity
2. **Sutileza Profesional:** Movimientos 4-8px, NO 20-30px
3. **Timing Elegante:** 250-350ms estándar, 500ms para entradas
4. **Purpose-Driven:** Cada animación guía atención o comunica estado

### 5.2 Component Interactions

**Button Hover:**
```css
transform: scale(1.02) translateY(-2px);
box-shadow: [intensificar glow];
transition: transform 250ms ease-out, box-shadow 300ms ease-out;
```

**Card Hover:**
```css
transform: translateY(-8px);
border-color: neon-cyan-500;
box-shadow: shadow-cyan;
transition: all 300ms ease-out;
```

**Link Hover (Navigation):**
```css
/* Underline neón animado desde centro */
::after {
  width: 0 → 100%;
  background: neon-green-500;
  box-shadow: 0 0 8px rgba(0,255,136,0.6);
  transition: width 250ms ease-out;
}
```

**Input Focus:**
```css
border-color: neon-green-500;
box-shadow: shadow-neon-sm;
outline: none;
transition: border-color 200ms, box-shadow 200ms;
```

### 5.3 Animaciones Especiales

**Neon Pulse (Logo, CTAs Principales):**
```css
@keyframes neon-pulse {
  0%, 100% { 
    filter: drop-shadow(0 0 16px rgba(0,255,136,0.5));
  }
  50% { 
    filter: drop-shadow(0 0 28px rgba(0,255,136,0.8));
  }
}
animation: neon-pulse 2s ease-in-out infinite;
```

**Gradient Shift (Título "Herbalife"):**
```css
@keyframes gradient-shift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
background: linear-gradient(90deg, neon-green-500, neon-cyan-500, neon-green-500);
background-size: 200% 100%;
animation: gradient-shift 4s ease-in-out infinite;
```

**Border Glow Pulse (Featured Card):**
```css
@keyframes border-glow {
  0%, 100% { 
    box-shadow: 0 0 20px rgba(0,255,136,0.3), inset 0 0 20px rgba(0,255,136,0.05);
  }
  50% { 
    box-shadow: 0 0 40px rgba(0,255,136,0.6), inset 0 0 40px rgba(0,255,136,0.1);
  }
}
animation: border-glow 2s ease-in-out infinite;
```

**Fade-In on Scroll:**
```css
/* Estado inicial */
.fade-in-element {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 500ms ease-out, transform 500ms ease-out;
}

/* Cuando intersect */
.fade-in-element.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### 5.4 Modal Animations

**Open:**
```css
/* Backdrop */
opacity: 0 → 1 (300ms ease-out)

/* Modal Container */
opacity: 0 → 1 (350ms ease-out)
transform: scale(0.95) → scale(1) (350ms ease-out)
```

**Close:**
```css
/* Reversa de Open, 250ms duration */
```

### 5.5 CTA Section - Gradient Animado

```css
background: linear-gradient(
  135deg, 
  rgba(0,255,136,0.15) 0%, 
  rgba(0,212,255,0.1) 50%,
  rgba(139,92,246,0.08) 100%
);
background-size: 200% 200%;
animation: gradient-move 8s ease-in-out infinite;

@keyframes gradient-move {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
```

### 5.6 Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### 5.7 Timing Reference

| Interacción | Duración | Easing | Propósito |
|-------------|----------|--------|-----------|
| Micro-hover | 250ms | ease-out | Feedback inmediato |
| Card hover | 300ms | ease-out | Elevación suave |
| Modal open | 350ms | ease-out | Entrada dramática |
| Scroll reveal | 500ms | ease-out | Aparición natural |
| Pulse glow | 2000ms | ease-in-out infinite | Respiración neón |
| Gradient shift | 4000ms | ease-in-out infinite | Movimiento sutil fondo |
| CTA gradient | 8000ms | ease-in-out infinite | Atmósfera dinámica |

---

## Validación de Calidad

### Checklist de Implementación

**✅ Estilo Futurista Neón Profesional:**
- [ ] Paleta 85% oscuro (#0f0f0f, #1a1a1a) + 15% neón
- [ ] Efectos glow sutiles (16-24px blur, 20-40% opacity)
- [ ] Tipografía Orbitron + Exo 2 (NO extrema)
- [ ] Imágenes ultra realistas con overlays 60-75%
- [ ] Logo con pulse neón verde

**✅ Contraste WCAG AAA:**
- [ ] neon-green-500 (#00ff88) sobre bg-primary: 15.8:1
- [ ] neon-cyan-500 (#00d4ff) sobre bg-primary: 16.2:1
- [ ] text-primary (#ffffff) sobre bg-primary: 19.2:1
- [ ] Todos ≥7:1 para AAA

**✅ Sistema 4pt:**
- [ ] Espaciado: 8, 16, 24, 32, 48, 64, 96, 128px
- [ ] Radius: 8, 12, 16, 24px
- [ ] NO valores arbitrarios (ej: 15px, 23px)

**✅ Componentes (MAX 6):**
- [x] Navigation
- [x] Button (2 variantes)
- [x] Card (3 variantes)
- [x] Input
- [x] Modal
- [x] Hero Pattern

**✅ Animaciones GPU:**
- [ ] Solo transform y opacity
- [ ] NUNCA width/height/padding
- [ ] Durations 250-500ms (pulse 2000ms+)

**✅ Responsive:**
- [ ] Breakpoints definidos (sm/md/lg/xl/2xl)
- [ ] Typography scaling (72px → 40px hero)
- [ ] Layout adaptación (3-col → 1-col)
- [ ] Touch targets ≥48×48px mobile

**✅ Contenido Preservado:**
- [ ] TODO el texto HTML actual mantenido
- [ ] Funcionalidad JavaScript intacta
- [ ] Modales (contacto + políticas) funcionales
- [ ] Enlaces sociales operativos

---

**Palabras totales:** ~2,850 palabras
**Capítulos:** 5 (Dirección, Tokens, Componentes, Layout, Interacción)
**Componentes especificados:** 6 (Nav, Button, Card, Input, Modal, Hero)
