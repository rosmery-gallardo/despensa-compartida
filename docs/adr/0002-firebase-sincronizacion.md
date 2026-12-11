# 0002 · Firebase (Firestore) para sincronizar el prototipo en tiempo real

- **Estado:** aceptada
- **Fecha:** 2026-12-11

## Contexto
La lista tiene que verse igual en dos móviles a la vez, también con mala cobertura, y el prototipo no tiene servidor propio.

## Decisión
Usar Cloud Firestore con su SDK web (cargado desde CDN), persistencia sin conexión activada y una colección por tipo de dato bajo `hogares/{hogar}/...` (`marcas`, `precios`, `recetas`, `extras`, `historial`, `hechas`), con un documento por elemento.

## Alternativas consideradas
- **Backend propio con WebSockets:** más control, pero requiere servidor y despliegue antes de validar la idea.
- **Solo `localStorage`:** no comparte datos entre dispositivos.

## Consecuencias
- ✅ Tiempo real y modo sin conexión sin escribir backend.
- ✅ Un documento por elemento evita conflictos al marcar productos a la vez.
- ⚠️ Dependencia de un proveedor. La lógica de negocio (costes, estadísticas) se mantiene en funciones propias para poder moverla al backend Laravel ([0004](0004-laravel-backend.md)).
- ⚠️ Algunas operaciones (guardar la compra y vaciar la lista) aún son escrituras separadas: deben pasar a un *batch* atómico.
