# 🦕 Micromuseo VR de Fauna Extinta y Amenazada (WebXR)

Experiencia interactiva de realidad virtual en la web construida con **A-Frame 1.6.0** donde los visitantes pueden recorrer una galería 3D, interactuar con tres especies emblemáticas (**Cuaga**, **Ballena Azul** y **Rinoceronte**), consultar fichas informativas flotantes y seguir su progreso de exploración en tiempo real.

---

## ✨ Características principales

* **Galería 3D inmersiva:** Escena iluminada con `colorManagement` habilitado, pedestales diferenciados por especie y animación sutil para la ballena.
* **Tres especies interactivas:**
  1. **Cuaga (*Equus quagga quagga*)** — Especie extinta.
  2. **Ballena Azul (*Balaenoptera musculus*)** — Especie en peligro.
  3. **Rinoceronte (*Rhinocerotidae*)** — Especie en peligro crítico.
* **Carteles independientes y progreso sin duplicados:** Cada especie abre su propio cartel con botón de cierre, mientras un panel general muestra el contador `Explorados: X/3` (usando un `Set` para evitar contar dos veces el mismo animal), un mensaje al completar las 3 especies y botones para alternar el audio o reiniciar el recorrido.
* **Soporte multi-dispositivo:** Compatible con ratón y teclado (`WASD`) en computadora, cursor central y rayos (`laser-controls`) para visores como **Meta Quest** desde el navegador.

---

## 🛠️ Tecnologías utilizadas

* **[A-Frame 1.6.0](https://aframe.io/)** — Framework WebXR basado en HTML y Entity-Component-System.
* **HTML5 / CSS3 / JavaScript (ES6)** — Estructura de escena, estilos base y lógica de estado/interacción.
* **Modelos 3D en formato `.glb`** — Cargados mediante `<a-asset-item>` y `gltf-model`.
* **Audio Web (`.mp3` / `.wav`)** — Sonido ambiental en bucle y efecto de clic al interactuar.

---

## 📁 Estructura del proyecto

```text
proyecto-web/
├── index.html          # Escena A-Frame, interfaz 3D y lógica de interacción
├── README.md           # Documentación del proyecto
├── models/
│   ├── cuaga.glb
│   ├── ballena.glb
│   └── rinoceronte.glb
└── audio/
    ├── ambiente.mp3
    └── clic.mp3
