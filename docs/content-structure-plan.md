# Plan de Estructura de Contenido - Simple Nutricion Futurista Neón

## 1. Inventario de Materiales

**Contenido Actual:**
- `/workspace/herbalife-landing/index.html` (670 líneas, 6 secciones completas)
- Contenido persuasivo sobre Herbalife y Simple Nutricion
- Modal de contacto funcional
- Modal de políticas de privacidad completo

**Assets Visuales Ultra Realistas:**
- `imgs/hero-team-collaboration.png` - Imagen principal hero
- `imgs/synergy-network.png` - Sección de sinergia/diferenciador
- `imgs/opportunity-levels.png` - Sección de oportunidades

**Logo:**
- Logo actual: `https://res.cloudinary.com/dnvvpbycv/image/upload/v1756587636/logo-SN-remueveFondo_w662zx.png`
- Tratamiento: Efecto neón verde corporativo con filter drop-shadow

**Redes Sociales:**
- Facebook: https://www.facebook.com/josemarcos.hernandez.904/
- Instagram: https://www.instagram.com/markcos_hdez?igsh=cjc5bDBqYWk2aGty

## 2. Estructura del Sitio Web

**Tipo:** SPA (Single Page Application)

**Razón:** 
- Contenido cohesivo de ~3,000 palabras
- 6 secciones con narrativa unificada
- Objetivo único: conversión y captación de interesados
- Experiencia de scroll fluida ideal para estética futurista neón

## 3. Desglose de Secciones

### Sección 1: Navigation (Fija Superior)
**Propósito**: Navegación persistente con branding futurista

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual (Solo Contenido) |
|----------|---------------------|-----------------|---------------------|-------------------------------|
| Logo + Marca | Nav Pattern con Glow | HTML L97-98 | Logo + "SIMPLE NUTRICION" | Logo con efecto neón verde |
| Links de Navegación | Nav Links Neón | HTML L100-102 | "Por qué somos diferentes", "Opciones" | - |
| CTA Botón | Primary Button Neón | HTML L103 | "Conocer más" → href="#cta" | - |
| Menú Mobile | Mobile Nav Pattern | HTML L106-120 | Mismo contenido responsive | - |

**Efectos Especiales**: 
- Backdrop blur con tinte neón al scroll
- Logo con glow pulsante sutil
- Links con underline neón animado

---

### Sección 2: Hero (Altura 500-600px)
**Propósito**: Impacto visual inmediato con mensaje principal

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Badge Superior | Pill Badge Neón | HTML L126-131 | "45+ años transformando vidas con ciencia" + ícono checkmark | - |
| Título Principal | Hero Title con Glow | HTML L132-135 | "La verdad sobre [Herbalife en neón]" | - |
| Subtítulo | Hero Subtitle | HTML L136-138 | "Existe una gran diferencia entre un negocio multinivel legítimo y un esquema piramidal. Aquí te explicamos la realidad." | - |
| Botones CTA | Dual CTA Pattern | HTML L139-148 | "Quiero informarme" (primario), "Conocer el negocio" (secundario) | - |
| Fondo | Full-width Hero Image | Imagen ultra realista | - | `imgs/hero-team-collaboration.png` con overlay oscuro 60% + grid neón |

**Efectos Especiales**:
- Título con text-shadow neón multicapa
- "Herbalife" con gradiente neón verde-cyan animado
- Partículas neón flotantes sutiles (opcional)
- Grid pattern overlay en fondo

---

### Sección 3: Diferenciador (Padding 96px vertical)
**Propósito**: Comparativa visual clara multinivel vs piramidal

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Encabezado Sección | Section Header | HTML L156-160 | "La diferencia clave" + subtítulo | - |
| Card Piramidal | Comparison Card Negativo | HTML L164-177 | Título, ícono X rojo, descripción sobre esquemas piramidales | - |
| Card Multinivel | Comparison Card Positivo Neón | HTML L179-203 | Título, ícono check neón, descripción + 3 badges | `imgs/synergy-network.png` como fondo sutil |
| Badges Credibilidad | Stats Cards Neón | HTML L207-226 | "45+ años en el mercado", "Respaldo científico" con íconos | - |

**Efectos Especiales**:
- Card positivo con border neón verde animado
- Card negativo con borde rojo mate opaco
- Badges con glow pulsante
- Imagen de sinergia con overlay 70% + blur

---

### Sección 4: Realidad del Negocio (Padding 96px vertical)
**Propósito**: Transparencia y expectativas realistas

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Columna Texto | Content Block (7 cols) | HTML L234-244 | Título + 3 párrafos sobre resultados y trabajo | - |
| Quote Card | Quote Card Neón | HTML L246-254 | Blockquote destacado con ícono | - |

**Efectos Especiales**:
- Quote card con border-left neón cyan grueso
- Fondo con gradiente sutil oscuro
- Texto con leve resplandor

---

### Sección 5: Opciones de Participación (Padding 96px vertical)
**Propósito**: Niveles de compromiso visual y claro

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Encabezado Sección | Section Header | HTML L263-267 | "Opciones para todos" + subtítulo | - |
| Card Consumidor | Option Card | HTML L271-282 | Ícono azul corazón + título + descripción | - |
| Card Ingreso Extra | Featured Option Card Neón | HTML L284-301 | Ícono neón verde + título + descripción + badge "Más popular" | `imgs/opportunity-levels.png` integrada sutilmente |
| Card Carrera Profesional | Option Card Premium | HTML L303-314 | Ícono amber rayo + título + descripción | - |
| Nota Transparencia | Info Banner | HTML L318-323 | "Los que no hacen nada, no ganan nada. Así de simple, como en cualquier proceso." | - |

**Efectos Especiales**:
- Card central (Ingreso Extra) destacada con glow intenso
- Cards laterales con hover glow sutil
- Imagen opportunity-levels con mask radial + neón
- Grid de 3 columnas → 1 columna mobile

---

### Sección 6: CTA Final (Padding 128px vertical)
**Propósito**: Llamado a la acción definitivo

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Fondo Sección | Full-width Gradient Neón | - | Gradiente verde-cyan con efecto glow | - |
| Título Principal | CTA Title Massive | HTML L331-333 | "Antes de opinar, infórmate" | - |
| Texto Secundario | CTA Subtitle | HTML L334-336 | Párrafo persuasivo final | - |
| Botones Dual CTA | Dual CTA Large | HTML L337-346 | "Quiero conocer el negocio" (primario negro), "Leer más información" (secundario ghost) | - |
| Texto Footer CTA | Small Text | HTML L348-350 | Instrucción palabra "NEGOCIO" | - |

**Efectos Especiales**:
- Fondo con gradiente animado lento
- Botón primario con glow intenso y pulse
- Botón secundario con border neón animado
- Texto con múltiples text-shadows

---

### Sección 7: Footer (Padding 64px vertical)
**Propósito**: Información legal, enlaces y redes sociales

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Logo + Descripción | Footer Brand | HTML L358-365 | Logo + nombre + descripción empresa | Logo con efecto neón sutil |
| Enlaces Navegación | Footer Links | HTML L367-374 | 4 links a secciones principales | - |
| Enlaces Legal | Footer Legal | HTML L376-382 | Términos, Políticas, Aviso legal | - |
| Copyright | Footer Copyright | HTML L386-389 | "© 2025 Simple Nutricion. Todos los derechos reservados." | - |
| Redes Sociales | Social Links Neón | HTML L390-401 | Facebook + Instagram con hover neón | - |

**Efectos Especiales**:
- Fondo #0a0a0a (casi negro)
- Links con hover underline neón
- Íconos sociales con glow al hover
- Border-top con gradiente neón sutil

---

### Modal 1: Contacto (Overlay)
**Propósito**: Formulario de captura de leads

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Título Modal | Modal Header | HTML L411 | "Comienza ahora" | - |
| Descripción | Modal Body Text | HTML L418-420 | Instrucción palabra "NEGOCIO" + email | - |
| Form Inputs | Input Fields Neón | HTML L424-436 | Nombre completo, WhatsApp, Mensaje (pre-filled: "NEGOCIO") | - |
| Botón Submit | Primary Button Neón Large | HTML L437-439 | "Enviar solicitud" | - |

**Efectos Especiales**:
- Backdrop blur intenso con tinte neón
- Modal con border neón sutil
- Inputs con focus glow neón
- Botón con pulse al hover

---

### Modal 2: Políticas de Privacidad (Overlay Scrollable)
**Propósito**: Información legal completa

**Mapeo de Contenido:**

| Elemento | Patrón de Componente | Fuente de Datos | Contenido a Extraer | Asset Visual |
|----------|---------------------|-----------------|---------------------|--------------|
| Header Sticky | Modal Header Fixed | HTML L447-454 | "Políticas de Privacidad" | - |
| Contenido Legal | Scrollable Content | HTML L455-559 | 11 secciones legales completas | - |
| Footer Sticky | Modal Footer Fixed | HTML L561-565 | Botón "Cerrar" | - |

**Efectos Especiales**:
- Header/footer con backdrop blur
- Scroll con scrollbar neón personalizado
- Texto con line-height 1.7 para legibilidad
- Highlights con color neón

---

## 4. Análisis de Contenido

**Densidad de Información:** Media-Alta
- ~3,000 palabras de contenido persuasivo
- 6 secciones principales + 2 modales
- 3 imágenes ultra realistas de alta calidad
- Formulario de contacto funcional
- Contenido legal extenso

**Balance de Contenido:**
- Imágenes: 3 (ultra realistas corporativas) - 20%
- Texto: ~3,000 palabras - 60%
- Componentes interactivos: 2 modales + nav + forms - 20%
- **Tipo de Contenido**: Texto persuasivo + Visual corporativo futurista

**Características Especiales para Diseño Neón:**
- Hero: Fondo oscuro con grid neón + imagen team collaboration
- Diferenciador: Contraste visual fuerte (rojo opaco vs verde neón brillante)
- Opciones: Card central con máximo glow, imagen opportunity-levels integrada
- CTA: Fondo gradiente animado verde-cyan con efecto aurora
- Todo el sitio: Efectos glow sutiles, no sobresaturar
- Legibilidad: Contraste texto blanco sobre fondos oscuros ≥7:1 (WCAG AAA)

**Adaptaciones Clave del Contenido Actual:**
1. Mantener TODO el texto literal (no cambiar contenido)
2. Reemplazar fondos claros → fondos oscuros (#0f0f0f, #1a1a1a)
3. Agregar efectos neón a elementos clave (títulos, botones, borders)
4. Integrar imágenes ultra realistas con overlays y tratamientos neón
5. Logo con efecto glow neón verde corporativo
6. Animaciones de pulso y resplandor (300-400ms, ease-out)
7. Preservar toda funcionalidad JavaScript actual
