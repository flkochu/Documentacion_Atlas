# Atlas · Documentación

Documentación técnica de **Atlas**, la plataforma omnidireccional de cuatro ruedas mecanum del sistema AGV multi-robot del Laboratorio de Mecatrónica de la Universidad Iberoamericana, proyecto de becarios del Prof. Huber Girón.

**Ver la página:** https://flkochu.github.io/Documentacion-Atlas/

![Página de documentación con el gemelo 3D de Atlas](img/vista-previa.png)

## Qué contiene

- **Gemelo 3D interactivo** con la misma cinemática inversa y directa del robot. Se maneja en modo manual (W A S D para trasladar, Q E para girar) o haciendo clic en el piso para mandarlo a un punto. Muestra en vivo el ciclo útil y el PWM de cada rueda, y permite comparar la configuración O con la X y el escalado uniforme con el recorte por rueda. Al pasar el cursor sobre una pieza aparece qué es.
- **Arquitectura de mando**: visor Quest (MR-ATLAS), cámara cenital y navegador hacia el broker MQTT.
- **Plataforma y hardware**: dos módulos de tracción, motores DC con transmisión por cadena y juntas cardán, suspensión independiente, tarjetas de potencia IBERO y fuentes de 24 V.
- **Cinemática** mecanum en configuración O, y por qué conserva cerca del 24 % del par de giro de una configuración X.
- **Visión y localización** con ArUco (ID 1, DICT_6X6_50), homografía y la trampa del paralaje.
- Control de navegación, comunicación MQTT, módulos de software, estado actual, lecciones aprendidas y hoja de ruta.

![Gemelo 3D sin la placa del marcador](img/gemelo-3d.png)

## Equipo

| Integrante | Aportación |
|---|---|
| Adán López Lozano | Visión ArUco, cinemática de Atlas (con Sebas), control de navegación y esta documentación |
| Sebas | Cinemática de Apolo y de Atlas (con Adán), control de formación entre AGVs, colocación de encoders y puentes H |
| Adrián Bazaldúa | Servidor MQTT |
| Dani Fonseca | Conexión de potencia (fuentes de 24 V) |
| Mario | Realidad mixta (MR-ATLAS en Quest) |
| Prof. Huber Girón | Profesor responsable |

## Detalles técnicos

- Es una sola página HTML, sin proceso de compilación.
- El modelo 3D usa [three.js](https://threejs.org) r160 desde jsDelivr y las tipografías vienen de Google Fonts, así que la página necesita internet y un navegador con WebGL.
- La forma del gemelo sigue fotos y video del robot del 15 de octubre de 2026. Vía, batalla y diámetro de rueda son medidas registradas; el tamaño de los demás componentes es aproximado.
- Este repositorio contiene solo la documentación. El código del proyecto vive en el repositorio privado del equipo.
