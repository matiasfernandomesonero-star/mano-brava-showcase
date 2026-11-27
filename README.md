# 🃏 Mano Brava

**Truco argentino por las provincias** · Godot 4.6 · GDScript · *en desarrollo activo*

Recorrés el mapa de la Argentina jugando al Truco contra rivales inspirados en personajes icónicos y leyendas de cada provincia: el Coquena en Jujuy, el Pombero en Corrientes, la Luz Mala en La Pampa, el Orejudo en Ushuaia… Cada mesa tiene una mecánica propia ligada a su rival.

> 🔒 El código fuente es privado. Este repositorio muestra el proyecto, sus sistemas y las decisiones técnicas detrás.

---

## 🎯 Lo técnico

| Sistema | Detalle |
|---|---|
| **Motor de Truco** | Lógica de reglas completa, **desacoplada** de la interfaz (backend puro en GDScript) |
| **Tests** | **189 tests** automáticos que cubren reglas, envido, truco y casos borde |
| **IA del rival** | Motor de probabilidades + toma de decisiones; dificultad escalada por región (fácil en el centro, difícil en la Patagonia) |
| **Diálogo** | Sistema con dos modos de presentación (chat y panel clásico) y *banter* etiquetado por rasgo |
| **Reputación** | Libreta de reputación en vivo conectada por señales; frases del narrador generadas según los rasgos acumulados |
| **Progresión** | Páginas narrativas que se desbloquean al llegar a ciertas cantidades de provincias |
| **Calidad** | Herramienta propia (`auditar_mesas.gd`) que verifica la integridad estructural de las **25 escenas** |
| **Validación** | Godot *headless* + Xvfb para correr checks y sacar capturas sin abrir el editor |
| **Ambiente** | Partículas (humo de cenicero, vapor del té), balanceo de fondos, transiciones de mapa con zoom + viñeta |

## 🖼️ Capturas

<img src="img/mano-brava-mesa.jpg" width="720" alt="Mesa de Truco contra El Cura sin Cabeza"/>

| Presentación del rival | Diálogo antes de la partida |
|---|---|
| <img src="img/mano-brava-presentacion.jpg" width="360" alt="Ficha del rival"/> | <img src="img/mano-brava-dialogo.jpg" width="360" alt="Diálogo con el rival"/> |

*San Luis — El Cura sin Cabeza. Su maña: si le mentís con un truco y le ganás, la mano siguiente jugás a ciegas.*

## 🗺️ Roadmap

- [x] Motor de reglas con tests
- [x] Mapa de provincias y 25 mesas
- [x] Sistema de diálogo y reputación
- [ ] Arte final de todos los rivales
- [ ] Modo online 1v1, 2v2 y 3v3 con chat de voz
- [ ] Lanzamiento

---

Hecho por **Matías Mesonero** · Punta Alta, Argentina · [matiasfernandomesonero@gmail.com](mailto:matiasfernandomesonero@gmail.com)
