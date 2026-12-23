# 🐋 Filmarg Studio — Editor de Cine y Audio Web

> Edición de video analógico y masterización de audio en vivo directamente en el navegador (**WebGL** + **Web Audio API**).

🔗 **Demo online:** [Abrir Filmarg Studio](https://filmarg-studio.vercel.app/)

## 🎯 Qué hace
* **Video en tiempo real (WebGL):** Grano orgánico, *halation*, looks de época (16mm, 70s, VHS) y formato cine `2.39:1`.
* **Audio de estudio (Web Audio API):** Limpieza de ruido, filtro HPF, EQ de 3 bandas, compresor, reverb y emulación analógica.
* **Exportación directa:** Captura sincronizada de video y audio procesado sin subir archivos a servidores (`MediaRecorder`).
* **Modelo Freemium / PRO:** Control modular de funciones exclusivas y validación de licencias.

## 🏗️ Arquitectura
```text
├── UI (React + CSS)           -> Interfaz responsiva, reproductor fijo y modal PRO
├── Video Engine (WebGL)       -> Shaders cuadro a cuadro en el cliente
├── Audio Engine (Web Audio)   -> Cadena DSP en tiempo real
└── Export (MediaStream API)   -> Renderizado local sin backend
```

## 📸 Capturas
![Editor principal de Filmarg Studio](./docs/film-studio1.png)
![Efectos de cine en tiempo real](./docs/film-studio2.png)
![Modal de planes y suscripción PRO](./docs/film-studio4.png)
![Reproductor y rack de audio](./docs/film-studio8.png)


## 🔒 Código y Contacto
El motor completo se aloja en un **repositorio privado** por tratarse de un producto comercial. Para demos técnicas bajo NDA, escribime por [LinkedIn](https://www.linkedin.com/in/c%C3%A9sar-augusto-porcel-de-peralta/) o a `csrpordeper@gmail.com`.
