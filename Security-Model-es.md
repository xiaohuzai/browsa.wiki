# Modelo de seguridad

[English](Security-Model) | [中文](Security-Model-zh) | [日本語](Security-Model-ja) | [한국어](Security-Model-ko) | **Español** | [Português](Security-Model-pt) | [Русский](Security-Model-ru)

browsa alimenta a los modelos con contenido web arbitrario, renderiza la salida del modelo dentro de una página de extensión y envía peticiones con cookies a CDNs en nombre del usuario — las fronteras de seguridad están todas sobre esas tres cadenas. Principio: **ante un fallo, abrir hacia «conservar el artefacto crudo», nunca producir datos incorrectos en silencio**.

## CSP de MV3 y parches de vendors

- CSP de las páginas de extensión: `script-src 'self' 'wasm-unsafe-eval'` — sin `new Function`/eval; la instanciación de WASM está permitida.
- El glue embind de Mol*/RDKit construye factorías de clases vía eval → build.mjs parchea el vendor en el momento de la copia (invocadores escritos a mano; la inicialización eager hecha lazy). Las regex de parcheo se anclan a cadenas estables y ROMPEN EL BUILD cuando una actualización de molstar deja de coincidir.
- **Lección del entorno de verificación**: dev-preview es una página http plana cuya CSP por defecto permite eval — **no puede detectar violaciones de CSP**. Tras cualquier cambio de vendor, ejecutar dentro de la extensión REAL (`launchPersistentContext --load-extension`, xvfb) y verificar que canvas/svg existen + cero salida de consola de CSP/EvalError.

## DOMPurify (la salida del modelo es entrada hostil)

- NO pasar `ALLOWED_URI_REGEXP` como opción de `sanitize()` — DOMPurify la aplica al VALOR de cada atributo permitido que no esté en su propia lista segura, arrancando el número desnudo de `<ol start="N">` (bug real: numeración de lista rota). Las comprobaciones de URI pasan por un hook `uponSanitizeAttribute` acotado a un conjunto explícito `URI_ATTRS`.
- La allow-list de data: de DOMPurify no cubre `data:image/svg+xml` (puede transportar scripts) — un hook registrado una sola vez lo bloquea en la carga del módulo.
- mermaid necesita `securityLevel:'loose'` (KaTeX en etiquetas de nodos), así que su SVG DEBE pasar por el `sanitizeMermaidSvg` vendoreado (sanitización + rechazo de renders degenerados) — seguridad estructural.

## El conjunto de permisos mínimo-suficiente

- `<all_urls>` en host_permissions: los fetch en contexto de extensión están exentos de CORS (Ark / AlphaFold / RCSB / raw.githubusercontent dependen de esto), DNR inyecta las cabeceras de las peticiones al CDN, los scripts se inyectan en cualquier pestaña. No hay proxy de backend, así que es necesario.
- `activeTab` eliminado (nunca funciona desde un panel lateral; las inyecciones pasan tabIds explícitos).
- `unlimitedStorage`: las data URLs de keyframes/imágenes de página viven en el historial (hasta la primera compactación en el lado de la petición) — la cuota por defecto de 10MB se alcanzó de verdad una vez.
- El backup de la clave privada de la extensión vive FUERA del repositorio (`/root/workspace/browsa-keys/`, nunca versionado).

## La receta de cabeceras DNR (`lib/sidepanel/media-headers.js`)

Las descargas de ASR necesitan `Referer`/`Origin`/cookies aceptados por el CDN. Las reglas DNR con alcance de sesión filtran por el dominio del CDN (`bilivideo` / `googlevideo`) + `initiatorDomains: [el ID de esta extensión]`, reescribiendo el Origin de chrome-extension por el del propio sitio. AMBAS plataformas lo necesitan (la suposición de «YouTube no necesita cabeceras, el POT va en la URL» era errónea — cada stream fresco dio 403 en pruebas en vivo).

## Extracción en el mundo MAIN: defensas contra inyección

Las páginas pueden ocultar instrucciones destinadas a un lector LLM. Tres capas:
1. los elementos `<template>` y los comentarios HTML se eliminan antes de que Readability parsee;
2. los elementos ocultos por CSS (display/visibility/opacity/font-size:0/cajas de tamaño cero — `display:contents` queda exento de la cláusula de tamaño cero, ya que no genera caja alguna; juzgarlo oculto una vez dejó sin nada una página entera envuelta en él, 2026-12-18) se marcan en el documento EN VIVO, se eliminan del clon y luego se desmarcan (la página nunca queda mutada); solo se comprueban los elementos con textContent no vacío (coste acotado);
3. el texto de salida elimina caracteres de ancho cero, caracteres de control y surrogates UTF-16 NO EMPAREJADOS (regex consciente de pares — un borrado indiscrimado mataría emoji legítimos).

`chrome.scripting.executeScript` serializa exactamente UNA función — los helpers deben anidarse dentro de la función inyectada (ADR-0009; `countImages` era un hermano a nivel de módulo y lanzaba ReferenceError en Chrome real, mientras que los tests, que concatenaban los cuerpos, no veían nada).

## Compuertas de seguridad de la automatización de página pre-extracción (`preExtractCleanup`)

- Clics de consentimiento de cookies: acotados por contenedor + veto por palabras de peligro (purchase/delete/pay/clear/reset … en ambos idiomas).
- Expansión de «leer más»: nunca hace clic en ningún `<a href>` navegable (incidente real: un enlace de marca navegó la pestaña a mitad del adjunto); se excluyen las regiones chrome (nav/aside/[role=…], endurecido tras los incidentes del mega-menú de GitHub y de labuladong); los diálogos abiertos por un clic se cierran vía controles etiquetados como cancelar y la pasada se detiene.
- El scroll está ACOTADO POR SEÑALES (solo cuando existen señales de scroll-reveal, lazy o virtualizadas — las páginas que mantienen ≥300 caracteres a `opacity:0` bajo el pliegue reciben antes un barrido de revelado, nunca en un documento oculto: allí nada se revela); la supresión del paint usa `opacity:0` en `<html>` (nunca `visibility` — la coreografía de revelado de las propias páginas puede atascarla); cada scroll es `behavior: 'instant'` y la fase nunca edita los estilos de la página; scrollX y scrollY siempre se restauran.
- Las URLs de GitHub `/blob/` toman una vía rápida raw que omite por completo la automatización de página (los menús abiertos contaminaban el DOM clonado — caso real).

## Las tres formas de origen de la extensión (leer antes de cualquier allowlist de orígenes de gateway)

| Forma de instalación | ID de extensión |
|---|---|
| Chrome Web Store | `kghjmmajnpbkljankbbjbmnhfdocaeho` (fijo de CWS) |
| Carga desde directorio del repositorio (el manifest lleva la key) | `apoodheofdhglelbnmggeokbhampbmgn` (derivada de la key) |
| Descompresión del zip de release | derivada de la ruta, DISTINTA POR MÁQUINA (el empaquetado quita la key) |

El ID mostrado en `chrome://extensions` es la única verdad de referencia. Los gateways locales usan `ws://` (wss se rechaza); la configuración del gateway se lee una vez al arrancar.

---

> Versiones autoritativas: [Security-Model (inglés)](Security-Model) / [Security-Model-zh (chino)](Security-Model-zh) — instantánea de primera traducción por IA, sincronizada el 2026-10-01. Sincronizada el 2026-12-19 (exención de `display:contents` en la pasada de marcas ocultas; barrido de revelado, scroll instantáneo, restauración de ambos ejes).
