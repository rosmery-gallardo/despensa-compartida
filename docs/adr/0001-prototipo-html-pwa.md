# 0001 · Prototipo en un solo HTML publicado como PWA en GitHub Pages

- **Estado:** aceptada
- **Fecha:** 2026-12-11

## Contexto
Hacía falta validar la idea con uso real (la compra semanal de un hogar) en días, no en semanas, y sin depender de un entorno de desarrollo local.

## Decisión
Construir un prototipo en un único `index.html` (HTML, CSS y JavaScript sin dependencias ni compilación), publicado con GitHub Pages e instalable en el móvil como PWA (`manifest.webmanifest` + `sw.js`).

## Por qué
- Cero infraestructura y cero coste: se despliega con un `git push`.
- Instalable en Android e iOS y usable sin conexión en el supermercado.
- Permite descubrir qué funciones se usan de verdad antes de diseñar la versión definitiva.

## Consecuencias
- ✅ Feedback real desde el primer día.
- ⚠️ Un único archivo grande es difícil de mantener y de probar. Siguiente paso: separar en módulos ES y mover los datos a JSON.
- ⚠️ No hay tests todavía. Se añadirán junto con la integración continua.
