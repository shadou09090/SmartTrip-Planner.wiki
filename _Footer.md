# 📖 Visión y Conceptos Principales

Bienvenido a la wiki del **Planificador de Viajes**. Esta página detalla los pilares fundamentales y las ideas centrales que guían el diseño, desarrollo y propósito de esta aplicación web.

---

## El Problema
Planear un viaje suele ser un proceso caótico. Los usuarios tienen que saltar entre múltiples pestañas y aplicaciones: una para ver vuelos, otra para buscar alojamiento, Google Maps para calcular distancias y hojas de cálculo o notas para llevar el presupuesto. Esto genera fatiga de decisión y pérdida de tiempo.

## Nuestro Objetivo
El objetivo principal de esta aplicación es **centralizar la información**. Queremos ofrecer una sola plataforma donde el usuario pueda visualizar, organizar y tomar decisiones sobre su viaje de manera fluida, mejorando drásticamente su experiencia.

---

## Las Ideas Clave del Sistema

El proyecto se sostiene sobre cuatro pilares conceptuales:

### 1. Itinerarios Inteligentes y Personalizados
La aplicación no solo guarda datos, sino que ayuda a crearlos. El sistema toma tres variables clave proporcionadas por el usuario:
*   **Intereses:** (ej. cultura, gastronomía, aventura, relax).
*   **Presupuesto:** (mochilero, estándar, lujo).
*   **Tiempo Disponible:** (fechas, duración, ritmo de viaje preferido).

Con base en esto, el sistema *sugiere* o *genera* una ruta lógica, evitando que el usuario empiece desde cero.

### 2. Integración Estratégica de APIs (El Motor de Datos)
Para no reinventar la rueda y ofrecer datos precisos y en tiempo real, el sistema actúa como un orquestador de servicios de terceros:
*   **Google Maps API:** Se utiliza para la geolocalización, cálculo de rutas, estimación de tiempos de traslado entre puntos de interés (POI) y visualización del mapa interactivo.
*   **APIs de Vuelos:** Proporcionan opciones de transporte, precios y horarios reales, permitiendo al usuario atar la logística de transporte directamente al itinerario.

### 3. Centralización (Todo en un solo lugar)
En lugar de tener la información fragmentada, la plataforma funciona como un panel de control (*dashboard*) unificado. El usuario puede ver:
*   Su vuelo de llegada y salida.
*   Su hotel en el mapa.
*   Las actividades planeadas para cada día.
*   El progreso de su presupuesto.

### 4. Eficiencia en la Toma de Decisiones
Al tener los datos de vuelos, mapas y preferencias cruzados entre sí, el sistema reduce la carga cognitiva. Si el usuario elige un hotel, el sistema (gracias a Google Maps) puede indicarle rápidamente si está cerca de las actividades que le interesan, facilitando un "sí" o un "no" rápido.

---

## Hacia dónde vamos
A futuro, estas ideas sentarán las bases para implementar características más avanzadas, como alertas de cambio de precios, colaboración en tiempo real con otros viajeros (viajes grupales) y exportación de itinerarios offline.