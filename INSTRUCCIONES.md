# 📋 Guía Paso a Paso: Proyecto de Seguimiento de Paquetes

Este documento es una guía interactiva para construir la interfaz del clon de Hound Express. El objetivo principal es usar HTML semántico y aplicar CSS con Flexbox y Grid.

---

## Fase 1: Configuración Inicial ✅

- [x] Crear la estructura de carpetas (`assets/`, `css/`).
- [x] Crear los archivos base (`index.html`, `about.html`, `css/styles.css`, `README.md`).
- [x] Configurar el `.gitignore` para ocultar este archivo de instrucciones.
- [x] Inicializar el repositorio en Git y conectarlo a GitHub.

---

## Fase 2: Estructura HTML Semántica (`index.html`)

En esta fase nos enfocaremos solo en el esqueleto. No te preocupes por cómo se ve todavía.

- [x] **1. Esqueleto Básico:** Configura la etiqueta `<!DOCTYPE html>`, el `<head>` (con el enlace a tu `styles.css`) y el `<body>`.
- [x] **2. Header y Navegación (`<header>` y `<nav>`):**
  - Agrega el logotipo de la app (puedes poner una imagen temporal de la carpeta `assets`).
  - Título de la aplicación.
  - Menú con enlaces (`<a>`) a: Inicio, Registro de Guías, Estado General, Lista de Guías, Buscar Guías, Historial.
- [x] **3. Banner Principal (`<section>`):**
  - Título atractivo de la app.
  - Eslogan corto.
  - Imagen alusiva al envío de paquetes.
- [x] **4. Formulario de Registro (`<section>` y `<form>`):**
  - Inputs para: Número de guía, Origen, Destino, Destinatario, Fecha de creación.
  - Selector (`<select>`) para el estado inicial: Pendiente, En tránsito, Entregado.
  - Botón de tipo `submit` para enviar.
- [x] **5. Panel de Estado General (`<section>`):**
  - Tarjetas o bloques para mostrar: Número total de guías activas, Guías en tránsito, Guías entregadas.
- [x] **6. Lista de Guías (`<section>` y `<table>`):**
  - Crea una tabla con las columnas: Número de guía, Estado actual, Origen, Destino, Fecha de última actualización.
  - Agrega filas de ejemplo (datos falsos).
  - En cada fila, incluye dos botones: "Actualizar estado" y "Ver historial".
- [x] **7. Footer (`<footer>`):**
  - Derechos de autor (Copyright).
  - Enlaces de contacto.
  - Enlaces a redes sociales y política de privacidad.

---

## Fase 3: Estilos y Layout con CSS (`css/styles.css`)

Aquí es donde le damos vida al proyecto usando Flexbox y Grid.

- [x] **1. Estilos Globales:** - Limpia los márgenes y paddings por defecto (`* { margin: 0; padding: 0; box-sizing: border-box; }`).
  - Define la tipografía y los colores de tu paleta (usa variables CSS si es posible).
- [x] **2. Layout del Header (Flexbox):** - Usa `display: flex;` para alinear el logo a la izquierda y la navegación a la derecha.
  - Asegúrate de que los enlaces tengan espacio entre ellos (`gap`).
- [x] **3. Layout del Panel de Estado (Grid o Flexbox):**
  - Usa CSS Grid (`display: grid; grid-template-columns: repeat(3, 1fr);`) o Flexbox para que las 3 tarjetas de estado se vean alineadas y del mismo tamaño.
- [x] **4. Estilos del Formulario (Grid):**
  - Usa Grid para organizar los inputs en dos columnas, para que no quede todo en una lista larga hacia abajo.
  - Dale estilo a los inputs y al botón (bordes, colores de fondo, padding).
- [x] **5. Estilos de la Tabla:**
  - Aplica un diseño limpio a la lista de guías (bordes colapsados, color de fondo alterno en las filas para mejor lectura, padding en las celdas).
- [x] **6. Espaciado y Jerarquía Visual:**
  - Revisa los `margin` y `padding` de todas las secciones. Debe "respirar".
  - Asegúrate de que los títulos (`h1`, `h2`, `h3`) resalten más que el texto normal.

---

## Fase 4: Pruebas de Responsividad (Media Queries)

- [x] Comprueba que la página se vea bien en pantallas pequeñas (móviles).
- [x] Ajusta el menú de navegación (que pase de estar en fila a estar en columna).
- [x] Haz que las tarjetas del panel de estado y los campos del formulario pasen a una sola columna en pantallas pequeñas usando `@media (max-width: 768px)`.
- [x] Permite que la tabla tenga un scroll horizontal en móviles (`overflow-x: auto`) para que no rompa el diseño.

---

## Fase 5: Entrega Final 📦

- [x] Revisa que los archivos estén bien nombrados.
- [x] Haz un último `git add .`, `git commit -m "Proyecto finalizado"` y `git push`.
- [x] Comprime toda la carpeta en un archivo `.zip` (recuerda que el `.zip` no debe incluir carpetas ocultas innecesarias si puedes evitarlo).
- [x] ¡Sube la tarea a tu plataforma!
