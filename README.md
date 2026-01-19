# 🧭 Guía paso a paso – Sistema de Grillas Responsive en SASS

**Mixins + Funciones + Extends + Arquitectura Modular**

---

## 🎯 Objetivo de la Demo

Vamos a construir un **sistema de grillas responsive** en SASS desde cero, usando:

- Mixins (`@mixin`, `@include`)
- Funciones (`@function`)
- Extensiones (`@extend`)
- Arquitectura modular de archivos

**Foco pedagógico:**

- Reutilización
- Escalabilidad
- Limpieza de código
- Pensar CSS como un sistema, no como parches

---

## 1️⃣ Crear la estructura del proyecto

No partimos con código base.

```text
proyecto-grid-sass/
│
├── index.html
│
├── scss/
│   ├── base/
│   │   ├── _mixins.scss
│   │   ├── _functions.scss
│   │   └── _placeholders.scss
│   │
│   ├── layout/
│   │   └── _grid.scss
│   │
│   ├── components/
│   │   ├── _card.scss
│   │   └── _banner.scss
│   │
│   └── main.scss
│
└── css/
    └── styles.css  ← generado automáticamente
```

## 2️⃣ Crear el mixin `respond-to()` con `@content`

**Archivo:** `scss/base/_mixins.scss`

```scss
@mixin respond-to($breakpoint) {
  @if $breakpoint == sm {
    @media (max-width: 576px) {
      @content;
    }
  } @else if $breakpoint == md {
    @media (max-width: 768px) {
      @content;
    }
  } @else if $breakpoint == lg {
    @media (max-width: 1024px) {
      @content;
    }
  }
}
```

## 3️⃣ Crear la función `calculate-width()`

**Archivo:** `scss/base/_functions.scss`

```scss
@function calculate-width($col, $total: 12) {
  @return percentage($col / $total);
}
```

# Demo Grid SASS – Arquitectura de Estilos

## 🔢 Convertir columnas en porcentaje

Convierte columnas en porcentaje:

- 6 / 12 = 50%
- 4 / 12 = 33.33%

---

## 4️⃣ Crear un placeholder con %box-base

**Archivo:** `scss/base/_placeholders.scss`

```scss
%box-base {
  padding: 16px;
  border-radius: 8px;
  background-color: #f3f4f6;
  box-sizing: border-box;
}
```

`%box-base` es una “clase invisible”
que solo existe para ser reutilizada con `@extend`.

---

## 5️⃣ Construir la grilla flexible con .grid

**Archivo:** `scss/layout/_grid.scss`

```scss
@use '../base/functions' as f;
@use '../base/mixins' as m;

.grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

[class^='col-'] {
  flex: 0 0 auto;
}

@for $i from 1 through 12 {
  .col-#{$i} {
    width: f.calculate-width($i);

    @include m.respond-to(md) {
      width: 100%;
    }
  }
}
```

### Qué hace cada parte:

- `.grid` → contenedor flex
- `.col-6`, `.col-4`, etc. → columnas dinámicas
- `@for` → genera 12 clases automáticamente
- `respond-to(md)` → en mobile todas bajan a 100%

---

## 6️⃣ Crear un componente reutilizable: .card

**Archivo:** `scss/components/_card.scss`

```scss
@use '../base/placeholders';

.card {
  @extend %box-base;
  border: 2px solid #4f46e5;
}
```

---

## 7️⃣ Crear un segundo componente: .banner

**Archivo:** `scss/components/_banner.scss`

```scss
@use '../base/placeholders';

.banner {
  @extend %box-base;
  background-color: #fde68a;
  font-weight: bold;
  text-align: center;
}
```

`.card` y `.banner` comparten estilos
sin duplicar código gracias a `@extend`.

---

## 8️⃣ Importar todo en main.scss

**Archivo:** `scss/main.scss`

```scss
@use 'base/mixins';
@use 'base/functions';
@use 'base/placeholders';

@use 'layout/grid';

@use 'components/card';
@use 'components/banner';
```

`main.scss` es el único archivo que se compila a CSS.

---

## 9️⃣ Compilar SASS a CSS

### Terminal

```bash
sass scss/main.scss css/styles.css --watch
```

### VS Code

Usar extensión **Live Sass Compiler**.

---

## 🔟 Crear el HTML para validar

**Archivo:** `index.html`

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <title>Demo Grid SASS</title>
    <link rel="stylesheet" href="css/styles.css" />
  </head>
  <body>
    <div class="grid">
      <div class="col-6">
        <div class="card">Columna 6/12</div>
      </div>
      <div class="col-6">
        <div class="card">Columna 6/12</div>
      </div>
    </div>

    <div class="grid">
      <div class="col-4">
        <div class="banner">Columna 4/12</div>
      </div>
      <div class="col-8">
        <div class="banner">Columna 8/12</div>
      </div>
    </div>
  </body>
</html>
```

---

## 1️⃣1️⃣ Demo en vivo para la clase

### A. Probar responsive

- Abrir el navegador
- Reducir el ancho
- Ver cómo todas las columnas pasan a 100%
- Conectar con el mixin `respond-to(md)`

### B. Cambiar el sistema de 12 a 16 columnas

**En `_functions.scss`:**

```scss
@function calculate-width($col, $total: 16) {
  @return percentage($col / $total);
}
```

**En `_grid.scss`:**

```scss
@for $i from 1 through 16 { ... }
```

> “Cambiamos TODO el sistema
> tocando solo dos líneas.”

---

## 1️⃣2️⃣ Preguntas guiadas para alumnos

- 🤔 ¿Dónde cambiarías el breakpoint mobile?
- 📦 ¿Qué pasa si agregamos un componente nuevo?
- ♻️ ¿Qué evita que dupliquemos padding y border-radius?
- 🧮 ¿Por qué usamos una función y no porcentajes fijos?

---

## 🧠 Frase de cierre

> “Esto ya no es solo CSS…
> es arquitectura de estilos.”
# sassGridResponsive
