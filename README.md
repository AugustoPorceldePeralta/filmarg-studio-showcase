# 🐋 Filmarg Studio — Editor Cinematográfico & Procesamiento de Audio Web

> Aplicación web de edición de video y masterización de audio en tiempo real ejecutada 100% del lado del cliente mediante **WebGL** y **Web Audio API**.

🔗 **Demo en vivo:** [Probar Filmarg Studio](https://vercel.app)

---

## 🎯 Sobre el Proyecto

**Filmarg Studio** lleva la estética del cine analógico (16mm, 70s, VHS de los 80s) y el procesamiento de estudio de audio directamente al navegador móvil y de escritorio, sin subir archivos pesados a servidores externos.

### ✨ Características Principales
* **Motor Gráfico en Tiempo Real (WebGL):** Emulación de grano orgánico, *halation* (halos de luz analógica) y relación de aspecto cinematográfica `2.39:1` (*Letterbox*).
* **Rack de Audio Cinematográfico (Web Audio API):** Reducción de ruido, filtro pasa-altos (HPF), ecualizador de 3 bandas, compresión dinámica, reverb de sala y emulación acústica de época.
* **Exportación Nativa:** Renderizado y captura sincronizada de video + audio procesado desde el navegador (`MediaRecorder API`).
* **Arquitectura Comercial (Freemium / PRO):** Sistema modular de control de acceso a funciones avanzadas y gestión de licencias.

---

## 🏗️ Arquitectura Técnica (Alto Nivel)

```text
├── UI Layer (React + CSS Grid/Flexbox)   -> Controles reactivos, reproductor sticky y sistema de acceso
├── Video Engine (WebGL / Canvas API)     -> Shaders y renderizado cuadro a cuadro sin latencia
├── Audio Engine (Web Audio API)          -> Grafo de nodos DSP (Filtros, Compresor, Convolver)
└── Export Pipeline (MediaStream API)     -> Multiplexado en tiempo real de video y audio procesado
```

---

## 📸 Capturas de Pantalla

![Interfaz Principal de Filmarg Studio](./docs/captura-principal.png)
![Sistema de Suscripción y Funciones PRO](./docs/captura-pro.png)

---

## 🔒 Nota sobre el Código Fuente
El código fuente completo, los shaders personalizados y los algoritmos de procesamiento de señal se mantienen en un **repositorio privado** por tratarse de un producto comercial en desarrollo.

Si representás a una empresa de software o estás interesado en una demostración técnica del código bajo acuerdo de confidencialidad (NDA), podés contactarme directamente por [LinkedIn](https://linkedin.com) o por email a `tu@email.com`.

# 🐋 Filmarg Studio — Editor Cinematográfico & Procesamiento de Audio Web

> Aplicación web de edición de video y masterización de audio en tiempo real ejecutada 100% del lado del cliente mediante **WebGL** y **Web Audio API**.

🔗 **Demo en vivo:** [Probar Filmarg Studio](https://vercel.app)

---

## 🎯 Sobre el Proyecto

**Filmarg Studio** lleva la estética del cine analógico (16mm, 70s, VHS de los 80s) y el procesamiento de estudio de audio directamente al navegador móvil y de escritorio, eliminando la necesidad de subir archivos pesados a servidores externos.

### ✨ Características Principales
* **Motor Gráfico en Tiempo Real (WebGL):** Emulación de grano orgánico, *halation* (halos de luz analógica) y relación de aspecto cinematográfica `2.39:1` (*Letterbox*).
* **Rack de Audio Cinematográfico (Web Audio API):** Reducción de ruido, filtro pasa-altos (HPF), ecualizador de 3 bandas, compresión dinámica, reverb de sala y emulación acústica de época.
* **Exportación Nativa:** Renderizado y captura sincronizada de video + pista de audio procesada directamente desde el navegador (`MediaRecorder API`).
* **Arquitectura Comercial (Freemium / PRO):** Sistema modular de control de acceso a funciones avanzadas y gestión de licencias.

---

## 🏗️ Arquitectura Técnica (Alto Nivel)

```text
├── UI Layer (React + CSS Grid/Flexbox)   -> Controles reactivos, reproductor sticky y sistema de acceso
├── Video Engine (WebGL / Canvas API)     -> Shaders y renderizado cuadro a cuadro sin latencia
├── Audio Engine (Web Audio API)          -> Grafo de nodos DSP (Filtros, Compresor, Convolver)
└── Export Pipeline (MediaStream API)     -> Multiplexado en tiempo real de video y audio procesado
```

---

## 📸 Capturas de Pantalla

![Interfaz Principal de Filmarg Studio](./docs/captura-principal.png)
![Sistema de Suscripción y Funciones PRO](./docs/captura-pro.png)

---

## 🔒 Nota sobre el Código Fuente
El código fuente completo, los shaders personalizados y los algoritmos de procesamiento de señal se mantienen en un **repositorio privado** por tratarse de un producto comercial en desarrollo.

Si representás a una empresa de software o estás interesado en una demostración técnica del código bajo acuerdo de confidencialidad (NDA), podés contactarme directamente por [LinkedIn](https://linkedin.com) o por email a `tu@email.com`.
# 🐋 Filmarg Studio — Editor Cinematográfico & Procesamiento de Audio Web

> Aplicación web de edición de video y masterización de audio en tiempo real ejecutada 100% del lado del cliente mediante **WebGL** y **Web Audio API**.

🔗 **Demo en vivo:** [Probar Filmarg Studio](https://vercel.app)

---

## 🎯 Sobre el Proyecto

**Filmarg Studio** lleva la estética del cine analógico (16mm, 70s, VHS de los 80s) y el procesamiento de estudio de audio directamente al navegador móvil y de escritorio, eliminando la necesidad de subir archivos pesados a servidores externos.

### ✨ Características Principales
* **Motor Gráfico en Tiempo Real (WebGL):** Emulación de grano orgánico, *halation* (halos de luz analógica) y relación de aspecto cinematográfica `2.39:1` (*Letterbox*).
* **Rack de Audio Cinematográfico (Web Audio API):** Reducción de ruido, filtro pasa-altos (HPF), ecualizador de 3 bandas, compresión dinámica, reverb de sala y emulación acústica de época.
* **Exportación Nativa:** Renderizado y captura sincronizada de video + pista de audio procesada directamente desde el navegador (`MediaRecorder API`).
* **Arquitectura Comercial (Freemium / PRO):** Sistema modular de control de acceso a funciones avanzadas y gestión de licencias.

---

## 🏗️ Arquitectura Técnica (Alto Nivel)

```text
├── UI Layer (React + CSS Grid/Flexbox)   -> Controles reactivos, reproductor sticky y sistema de acceso
├── Video Engine (WebGL / Canvas API)     -> Shaders y renderizado cuadro a cuadro sin latencia
├── Audio Engine (Web Audio API)          -> Grafo de nodos DSP (Filtros, Compresor, Convolver)
└── Export Pipeline (MediaStream API)     -> Multiplexado en tiempo real de video y audio procesado
```

---

## 📸 Capturas de Pantalla

![Interfaz Principal de Filmarg Studio](./docs/captura-principal.png)
![Sistema de Suscripción y Funciones PRO](./docs/captura-pro.png)

---

## 🔒 Nota sobre el Código Fuente
El código fuente completo, los shaders personalizados y los algoritmos de procesamiento de señal se mantienen en un **repositorio privado** por tratarse de un producto comercial en desarrollo.

Si representás a una empresa de software o estás interesado en una demostración técnica del código bajo acuerdo de confidencialidad (NDA), podés contactarme directamente por [LinkedIn]https://www.linkedin.com/in/c%C3%A9sar-augusto-porcel-de-peralta/ o por email a `csrpordeper@gmail.com`.
