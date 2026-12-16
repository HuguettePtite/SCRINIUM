# 📜 Scrinium — Tu Estuche Digital

> *Un estuche digital inteligente para humanistas y filólogos. Digitaliza, restaura y organiza fuentes primarias en latín, griego e italiano para transformar materiales físicos dañados en una biblioteca bilingüe interactiva y portable.*

[![Figma Prototype](https://img.shields.io/badge/Figma-Ver%20Dise%C3%B1o%20UX%2FUI-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/lvZRh2DIGLNN4CmQ5twEFH/Scrinium-Mobile-App-Design)
[![Status](https://img.shields.io/badge/Estado-Prototipo%20Funcional%20%26%20Arquitectura%20AI--Native-6A0DAD?style=for-the-badge)](https://huguette-portfolio.vercel.app/scrinium.html)

---

## 🏛️ Sobre el Proyecto

**Scrinium** nace para tender un puente entre la tradición manuscrita y la inteligencia artificial generativa. Diseñada con una sensibilidad editorial clásica inspirada en códices y pergaminos históricos, la plataforma resuelve las fricciones reales en el trabajo filológico: deterioro material de las fuentes, anotaciones intrusivas, dificultades de cotejo entre textos originales y traducciones, y dispersión de archivos de investigación.

A través de flujos asistidos por visión computacional y modelos de lenguaje, Scrinium permite capturar facsímiles físicos, filtrar ruido material, alinear versos paralelamente y consultar textos grecolatinos e italianos (como Ovidio o Dante) en una interfaz sin distracciones.

---

## ✨ Características Principales (Arquitectura UX & Flujo de 16 Pasos)

### 1. Digitalización & Restauración Material
* **Captura guiada de manuscritos:** Interfaz de escaneo con encuadre perimetral y guías visuales para digitalización rápida de documentos y libros impresos.
* **Detección contextual de anotaciones (*In-painting*):** Identificación asistida por IA de notas marginales, manchas y tachaduras con opción de supresión para aislar el trazo original.
* **Modo "Rayos X" (Binarización & Umbral):** Vista de comparación en tiempo real (`ORIGINAL` vs. `IA: PROCESADA`) mediante un *slider* interactivo con controles de *Brillo de Pergamino* y *Nitidez de Tinta*.

### 2. Lectura & Estudio Filológico
* **Visor Bilingüe Interactivo:** Disposición paralela en dos columnas con *scroll* sincronizado, numeración de líneas y alineación verso a verso entre la lengua original (latín, griego clásico o italiano histórico) y su traducción moderna.
* **Clasificación por Época Filológica:** Navegación estructurada mediante *chips* históricos (*Antigüedad Clásica, Edad Media, Renacimiento*) que reemplazan los filtros genéricos.
* **Modo Escucha Activa (Móvil / Offline):** Interfaz de alto contraste con resaltado sincronizado estilo karaoke académico y voces narrativas configurables para estudio en movimiento.

### 3. Búsqueda Semántica & Conectividad Cloud
* **Exploración en Repositorios Académicos:** Flujo diseñado para consultar fuentes abiertas y catálogos especializados (UNAM, Perseus, JSTOR).
* **Sincronización con Google Drive:** Exportación multiformato (`PDF Espejo`, `TXT`, `DOCX`) y respaldo organizado en carpetas digitales.

---

## 🛠️ Stack Tecnológico & Ejecución Local

* **Diseño UX/UI y Arquitectura de Información:** Figma ([Explorar archivo de diseño](https://www.figma.com/design/lvZRh2DIGLNN4CmQ5twEFH/Scrinium-Mobile-App-Design))
* **Frontend:** HTML5, CSS3, JavaScript / React (Prototipo interactivo). Ver Estudio de Caso y Demo en Vivo ([Explorar Proyecto en Portfolio](https://huguette-portfolio.vercel.app/scrinium.html))
* **Pipeline de IA Generativa (En diseño e implementación):**
  * **OCR & Visión:** Extracción multilingüe especializada y restauración por *in-painting*.
  * **RAG & Embeddings:** Búsqueda semántica sobre bibliotecas personales y corpus filológicos.
  * **Agentes & MCP:** Orquestación de consultas entre repositorios y herramientas de análisis intertextual.

### Cómo correr el prototipo localmente

```bash
# 1. Instalar dependencias
npm install

# 2. Iniciar el servidor de desarrollo
npm run dev
```
