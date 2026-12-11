# 🥕 Despensa compartida

App web full stack para organizar la compra y las recetas de un hogar: listas compartidas en tiempo real, coste por receta y por cesta, y estadísticas para comer mejor y gastar menos.

> 🚧 Proyecto en desarrollo. Prototipo en uso real: ver [`prototipo/`](prototipo/), la [arquitectura](docs/arquitectura.md), las [decisiones técnicas](docs/adr/README.md) y el [changelog](CHANGELOG.md).

## 🧩 El problema

En muchas casas la compra se organiza con notas sueltas en el móvil:
- Cada persona tiene su propia lista y se compran cosas repetidas u olvidadas.
- No se sabe cuánto cuesta realmente cada comida ni en qué se va el dinero.


## 💡 La solución

- 🛒 **Lista compartida en tiempo real**: lo que marca una persona lo ve la otra al instante, también sin conexión en el súper.
- 📅 **Compra mensual y frescos por semana**, con cantidades distintas según cuántas personas haya en casa.
- 🍲 **Recetas enlazadas con la lista**: cada receta muestra qué ingredientes ya tienes y cuánto cuesta (total y por ración).
- 📊 **Estadísticas**: gasto por mes y por sección, lo que más compráis y cocináis, y consejos para mejorar.

## 🛠️ Stack técnico

| Capa | Tecnología |
|---|---|
| Frontend | Angular, TypeScript, NgRx, Signals, PWA |
| Backend | PHP 8, Laravel 11, Sanctum, Reverb (WebSockets) |
| Base de datos | PostgreSQL |
| Calidad | PHPUnit, Vitest, Playwright, Lighthouse CI, GitHub Actions |
| Prototipo | HTML + JS sin dependencias, PWA, Firebase (Firestore, Auth) |
| Despliegue | Docker, GitHub Pages |

## 🗺️ Hoja de ruta

- [ ] Definición del proyecto (historias de usuario, modelo de datos, bocetos)
- [x] Prototipo funcional e instalable (v0.1.0)
- [ ] API REST con Laravel y PostgreSQL
- [ ] Frontend en Angular
- [ ] Sincronización en tiempo real
- [ ] PWA sin conexión e idiomas (ES / EN / FR)
- [ ] Tests e integración continua
- [ ] Despliegue y demo pública

## 👩‍💻 Autora

**Rosmery Gallardo** · Desarrolladora Full Stack
[LinkedIn](https://www.linkedin.com/in/rosmerygallardo) · [GitHub](https://github.com/rosmery-gallardo)

## 📄 Licencia

MIT
