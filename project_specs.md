# Project Specs — Dinoschool Redesign

> Última actualización: 2026-04-07
> Estado: En definición — pendiente aprobación del cliente

---

## 1. DESCRIPCIÓN DEL PROYECTO

Rediseño completo de la web **dinoschool.es** — escuela infantil (0-3 años) con metodología Reggio Emilia, bilingüe (español-inglés), con dos ubicaciones en Valencia: Benimaclet y El Vedat de Torrent.

**Objetivo principal:** Convertir la web actual (informativa/pasiva) en una herramienta activa de captación de familias, mejorando la experiencia de usuario, el rendimiento técnico y la tasa de conversión visita → contacto/reserva.

---

## 2. AUDIENCIA OBJETIVO

| Segmento | Descripción |
|---|---|
| **Primario** | Padres/madres 28-42 años, zona Valencia, con hijos 0-3 años buscando escuela para septiembre |
| **Secundario** | Familias ya matriculadas (acceso Zona Padres, comunicación) |
| **Terciario** | Profesionales del sector educativo interesados en la metodología |

**Comportamiento del usuario primario:**
- Busca desde móvil (Google: "escuela infantil Benimaclet", "guardería Torrent Valencia")
- Compara 3-5 escuelas antes de decidir
- Los factores decisores son: metodología, precio, ubicación, alimentación, instalaciones
- Necesita información rápida sin fricciones — si no la encuentra, abandona

---

## 3. OBJETIVOS MEDIBLES

| KPI | Baseline actual | Objetivo 90 días post-lanzamiento |
|---|---|---|
| Tasa de conversión (visita → formulario) | Por medir | +40% |
| Tasa de rebote homepage | Por medir | -20% |
| Tiempo medio en página | Por medir | +30% |
| PageSpeed mobile | Por medir | ≥ 85 / 100 |
| Core Web Vitals (LCP) | Por medir | < 2.5s |
| Posición SEO "escuela infantil Benimaclet" | Por medir | Top 3 |
| Posición SEO "guardería Torrent Valencia" | Por medir | Top 3 |
| Leads mensuales (formulario + WhatsApp) | Por medir | +50% |

> **Acción previa al lanzamiento:** Capturar todas las métricas baseline en Google Analytics, Search Console y PageSpeed Insights para tener datos de comparación reales.

---

## 4. STACK TECNOLÓGICO

| Capa | Tecnología | Justificación |
|---|---|---|
| **Framework** | Next.js 14 (App Router) + TypeScript | SSR/SSG para SEO, rendimiento superior a WordPress |
| **Estilos** | Tailwind CSS + shadcn/ui | Velocidad de desarrollo, consistencia visual |
| **CMS** | Sanity.io | El cliente gestiona contenido sin tocar código |
| **Base de datos** | Supabase | Almacena leads, formularios, analítica propia |
| **Deploy** | Vercel | Integración nativa Next.js, CDN global, 0 config |
| **Email** | Resend | Notificaciones de formulario al equipo Dinoschool |
| **Analytics** | Google Analytics 4 + Microsoft Clarity | GA4 para métricas, Clarity para heatmaps |
| **Contacto directo** | WhatsApp Business API (widget flotante) | Micro-conversión clave en móvil |
| **Validación forms** | Zod | Validación tipada en cliente y servidor |
| **AI (futuro)** | Claude API vía Anthropic SDK | Automatizaciones, análisis de leads, respuestas |

---

## 5. ARQUITECTURA DE LA WEB (SITEMAP)

```
/ (Homepage)
├── /benimaclet                    → Landing dedicada Benimaclet
├── /el-vedat                      → Landing dedicada El Vedat de Torrent
├── /metodologia                   → Reggio Emilia explicado
├── /servicios
│   ├── /cocina                    → Programa alimentación (Juan Llorca)
│   ├── /bilingüismo               → Programa inglés
│   ├── /psicopedagogico           → Gabinete psicopedagógico
│   └── /escuela-de-verano         → Reggio Summer Camp
├── /premios                       → Credenciales y reconocimientos
├── /blog
│   └── /[slug]                    → Posts individuales
├── /contacto                      → Formulario + reserva visita
├── /zona-padres                   → Acceso Schooltivity (redirect)
└── /matriculacion                 → Proceso de matrícula 2025/26
```

---

## 6. ESTRUCTURA DE DATOS (SUPABASE)

### Tabla: `leads`
```sql
id              uuid PRIMARY KEY
created_at      timestamp
nombre          text
email           text
telefono        text
edad_hijo       text          -- "0-1 año", "1-2 años", "2-3 años"
ubicacion       text          -- "benimaclet" | "el-vedat" | "indiferente"
fecha_inicio    text          -- "Septiembre 2025", "Enero 2026", etc.
mensaje         text
origen          text          -- "homepage", "benimaclet", "el-vedat", "blog"
tipo            text          -- "visita" | "informacion" | "matriculacion"
estado          text          -- "nuevo" | "contactado" | "visita_agendada" | "matriculado"
```

### Tabla: `visitas_web` (analítica propia, complementaria a GA4)
```sql
id              uuid PRIMARY KEY
created_at      timestamp
pagina          text
dispositivo     text
utm_source      text
utm_medium      text
utm_campaign    text
```

---

## 7. ESTRUCTURA DE CARPETAS DEL PROYECTO

```
/dinoschool-redesign
  /src
    /app
      /page.tsx                    → Homepage
      /benimaclet/page.tsx
      /el-vedat/page.tsx
      /metodologia/page.tsx
      /servicios/[slug]/page.tsx
      /premios/page.tsx
      /blog/page.tsx
      /blog/[slug]/page.tsx
      /contacto/page.tsx
      /matriculacion/page.tsx
      /gracias/page.tsx            → Post-formulario
      layout.tsx                   → Root layout
      not-found.tsx                → 404 personalizada
    /components
      /ui                          → Button, Card, Badge, Input, etc.
      /sections                    → Hero, Testimonials, Locations, Awards...
      /layout                      → Header, Footer, Navigation, WhatsAppWidget
      /forms                       → ContactForm, VisitForm, MatriculacionForm
    /lib
      /supabase.ts                 → Cliente Supabase
      /resend.ts                   → Cliente email
      /analytics.ts                → Helpers GA4 + eventos
      /schemas.ts                  → Validación Zod de formularios
      /sanity.ts                   → Cliente CMS
    /hooks                         → useFormSubmit, useAnalytics, etc.
    /types                         → Tipos TypeScript globales
    /styles
      /globals.css
      /tokens.css                  → Variables CSS (colores, tipografía)
  /sanity                          → Esquemas CMS (Blog, Servicios, etc.)
  /public
    /images
    /fonts
    /icons
  /references                      → Brief, análisis, capturas web actual
  /files                           → Entregables, documentación, assets cliente
  .env.local                       → Claves API (nunca a Git)
  .env.example                     → Plantilla sin claves reales
  project_specs.md                 → Este archivo
  CLAUDE.md
```

---

## 8. SISTEMA DE DISEÑO

### Paleta de colores
```css
--color-primary:      #609f3d;   /* Verde Dinoschool — botones, CTAs primarios */
--color-primary-dark: #4a7d2e;   /* Hover estados */
--color-primary-light:#81d742;   /* Acentos, highlights */
--color-accent:       #f5a623;   /* Urgencia, badges ("Pocas plazas") */
--color-neutral-50:   #fafaf8;   /* Fondo base — cálido, no frío */
--color-neutral-100:  #f0ede8;
--color-neutral-700:  #44403c;   /* Texto cuerpo */
--color-neutral-900:  #1c1917;   /* Títulos */
--color-white:        #ffffff;
```

### Tipografía
```css
--font-heading: 'Plus Jakarta Sans', sans-serif;  /* Títulos — moderna, cálida */
--font-body:    'Inter', sans-serif;              /* Cuerpo — máxima legibilidad */
--font-size-base: 16px;
```

### Espaciado
- Sistema base 8px (8, 16, 24, 32, 48, 64, 96, 128)
- Border radius: 8px (cards), 4px (inputs), 999px (botones)

---

## 9. PÁGINAS CRÍTICAS Y SUS CTAs

### Homepage — CTA principal
- **Acción deseada:** Reservar visita gratuita
- **CTA:** "Reserva tu visita gratuita" → `/contacto?tipo=visita`
- **CTA secundario:** "Descubre la metodología" → `/metodologia`

### Páginas de ubicación (Benimaclet / El Vedat)
- **Acción deseada:** Contactar por esa ubicación específica
- **CTA:** "Quiero visitar esta escuela" → formulario con ubicación pre-rellenada

### Página de contacto
- **Formulario campos:** Nombre, Email, Teléfono, Edad del hijo, Ubicación preferida, Cuándo quiere empezar, Mensaje (opcional)
- **Post-envío:** Página `/gracias` con siguiente paso claro + enlace WhatsApp

---

## 10. SEO — KEYWORDS OBJETIVO

| Keyword | Volumen estimado | Prioridad | Página objetivo |
|---|---|---|---|
| escuela infantil Benimaclet | Medio | Alta | /benimaclet |
| guardería Benimaclet Valencia | Medio | Alta | /benimaclet |
| guardería Torrent Valencia | Medio | Alta | /el-vedat |
| escuela infantil Torrent | Medio | Alta | /el-vedat |
| metodología Reggio Emilia Valencia | Bajo | Media | /metodologia |
| escuela bilingüe infantil Valencia | Medio | Media | / |
| escuela verano niños Valencia | Bajo | Media | /servicios/escuela-de-verano |
| crianza respetuosa escuela Valencia | Bajo | Media | /metodologia |

### Schema markup a implementar
- `LocalBusiness` + `ChildCare` en páginas de ubicación
- `FAQPage` en homepage y metodología
- `Article` en posts del blog
- `BreadcrumbList` en páginas internas

---

## 11. INTEGRACIONES EXTERNAS

| Servicio | Propósito | Configuración |
|---|---|---|
| Google Analytics 4 | Métricas de tráfico y conversión | Variable: `NEXT_PUBLIC_GA_ID` |
| Microsoft Clarity | Heatmaps y grabaciones de sesión | Variable: `NEXT_PUBLIC_CLARITY_ID` |
| Supabase | Base de datos de leads | Variables: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_KEY` |
| Resend | Emails de notificación | Variable: `RESEND_API_KEY` |
| Sanity | CMS para blog y contenido | Variables: `SANITY_PROJECT_ID`, `SANITY_DATASET` |
| WhatsApp Business | Widget de contacto directo | Variable: `NEXT_PUBLIC_WHATSAPP_NUMBER` |
| Google Maps | Mapa de ubicaciones | Variable: `NEXT_PUBLIC_GMAPS_KEY` |

---

## 12. FASES DE DESARROLLO

| Fase | Sprint | Contenido | Duración estimada |
|---|---|---|---|
| **Fase 0** | — | Specs, auditoría baseline, sitemap, diseño aprobado | Semana 1-2 |
| **Fase 1** | Sprint 1 | Setup proyecto, sistema de diseño, componentes base, layout | Semana 3 |
| **Fase 2** | Sprint 2 | Homepage completa + integración Supabase | Semana 3-4 |
| **Fase 3** | Sprint 3 | Páginas de ubicación (Benimaclet + El Vedat) | Semana 4-5 |
| **Fase 4** | Sprint 4 | Formularios, leads, emails automáticos | Semana 5 |
| **Fase 5** | Sprint 5 | SEO técnico, metadata, schema, sitemap, rendimiento | Semana 6 |
| **Fase 6** | Sprint 6 | Blog con Sanity CMS, migración contenido | Semana 6-7 |
| **Fase 7** | Sprint 7 | QA, cross-browser, accesibilidad, lanzamiento | Semana 7-8 |
| **Post-lanzamiento** | — | Análisis datos, ajustes CRO, optimización continua | Semana 9+ |

---

## 13. CRITERIOS DE ACEPTACIÓN (DEFINICIÓN DE "DONE")

Una página o funcionalidad está **terminada** cuando:

- [ ] Renderiza correctamente en móvil (375px), tablet (768px) y desktop (1280px+)
- [ ] PageSpeed mobile ≥ 85 en esa página
- [ ] Todos los formularios funcionan y guardan datos en Supabase
- [ ] Los emails de notificación se envían correctamente
- [ ] Las metadata (title, description, OG) están completas y correctas
- [ ] No hay errores en consola del navegador
- [ ] El código pasa TypeScript sin errores (`tsc --noEmit`)
- [ ] Ha sido revisado visualmente contra el diseño aprobado en Figma

---

## 14. LO QUE NO ESTÁ EN EL ALCANCE (por ahora)

- App móvil nativa
- Sistema de pagos / matrícula online con cobro
- Plataforma de comunicación familia-escuela (eso es Schooltivity)
- Multiidioma completo (inglés/español) — solo español en v1
- Panel de administración propio (se usa Sanity como CMS)

---

## 15. PREGUNTAS ABIERTAS (pendiente confirmar con cliente)

- [ ] ¿Tienen acceso a Google Analytics actual? ¿Pueden compartir los datos baseline?
- [ ] ¿Tienen Figma o herramienta de diseño preferida?
- [ ] ¿Quién del equipo Dinoschool gestionará el CMS (blog, servicios)?
- [ ] ¿El dominio dinoschool.es se mantiene? ¿Hay acceso al panel DNS?
- [ ] ¿Se migra el blog de WordPress o se empieza de cero con Sanity?
- [ ] ¿Tienen fotos profesionales de las instalaciones o se necesita sesión fotográfica?
- [ ] ¿Hay presupuesto para sesión de fotos/vídeo actualizado?
- [ ] ¿La web actual tiene Hotjar o Clarity instalado para capturar heatmaps previos?
- [ ] ¿Qué número de WhatsApp Business usar para el widget?
- [ ] ¿Precio o rango de precio a mostrar en la web? (factor de conversión clave)
