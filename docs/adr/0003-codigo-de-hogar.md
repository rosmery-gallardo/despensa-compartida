# 0003 · Acceso temporal con código de hogar y autenticación anónima

- **Estado:** aceptada, **temporal**
- **Fecha:** 2026-12-11

## Contexto
El prototipo necesitaba que un hogar compartiera datos sin pantallas de registro, para poder usarlo de inmediato.

## Decisión
Autenticación anónima de Firebase y un **código de hogar** (mínimo 12 caracteres) que llega en el enlace (`?hogar=...`) o se escribe una vez en la app. Las reglas de Firestore solo permiten leer y escribir dentro de `hogares/{hogar}` a usuarios autenticados.

## Riesgo conocido
Es **seguridad por ocultación**: cualquiera que conozca el código puede leer y modificar ese hogar. Aceptable solo para un prototipo con datos no sensibles.

## Plan para sustituirla
1. Colección `hogares/{id}/miembros/{uid}` y reglas que solo permitan el acceso a miembros.
2. Invitaciones con código de un solo uso y caducidad.
3. Reglas que validen tipos, tamaños y campos permitidos.
4. Tests de las reglas con el emulador de Firebase en GitHub Actions.
5. API key restringida al dominio y App Check.
