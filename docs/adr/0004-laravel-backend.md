# 0004 · Laravel para el backend definitivo

- **Estado:** aceptada (sustituye al plan inicial con NestJS)
- **Fecha:** 2026-12-11

## Contexto
La versión definitiva necesita una API propia para usuarios, hogares, historial de precios y estadísticas. El plan inicial era NestJS.

## Decisión
Construir la API con **PHP 8 y Laravel 11**, PostgreSQL, autenticación con Sanctum, pruebas con PHPUnit, documentación OpenAPI (Swagger) y Docker.

## Por qué
- Es el stack con el que trabajo a diario en producción: el proyecto debe demostrarlo con buenas prácticas (capas, servicios, tests, CI).
- Laravel resuelve de serie autenticación, colas, migraciones y validación, lo que deja tiempo para la parte de dominio: costes por receta y evolución de precios.
- El frontend sigue en Angular (TypeScript, Signals, NgRx), así que el proyecto cubre las dos capas del full stack.

## Consecuencias
- ✅ Coherencia entre el proyecto y mi experiencia profesional.
- ⚠️ El tiempo real pasará de Firestore a WebSockets (Laravel Reverb) o se mantendrá Firestore solo para la lista; se decidirá en un ADR nuevo.
