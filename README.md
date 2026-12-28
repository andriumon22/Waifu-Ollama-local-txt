# 💬 Waifu Ollama local txt

Cliente de escritorio en **Python (CustomTkinter)** para chatear con modelos locales de **Ollama**, con múltiples chats, memoria, diario propio, voz **XTTS v2** por emociones (según los `*gestos*`), monitoreo de audio y temas visuales.

> ✨ Pensado para conversar en local con privacidad, baja latencia y una interfaz personalizable (ideal para escritorio, OBS o VTube Studio).

---

## 📋 Requisitos

- 🪟 **Windows** con **Python 3.10**
- 🦙 **Ollama** instalado con al menos un modelo descargado
- 🎮 **GPU NVIDIA con CUDA** (ajustado para **8 GB VRAM / 16 GB RAM**)
- 🎙️ Muestra de voz `speaker.wav` junto al script *(opcional: `voces/<emoción>.wav`)*

---

## 🛠️ Instalación y uso

1. Descarga y extrae **`Waifu Ollama local txt.zip`** (en una carpeta sin espacios raros ni rutas demasiado largas).
2. *(Solo la primera vez)* Ejecuta **`Xtts-fullinstall.bat`** para crear `xtts-venv` e instalar **XTTS API Server**. Si falla `coqpit`, ejecuta **`Reparar-xtts.bat`**.
3. Coloca tu voz de referencia como **`speaker.wav`** en la carpeta del proyecto.
4. Abre **`xtts-Run.bat`** y espera a que cargue (**déjala abierta**).
5. Ejecuta **`Run-texto.bat`** para abrir la interfaz.
6. *(Opcional)* Ejecuta **`Crear-acceso.bat`** para crear el acceso directo con icono en el escritorio.
7. En la app: elige el modelo, ajusta tu nombre, usa **Callar** para cortar la voz o el turno y haz **clic derecho** en una burbuja para copiar el texto.

---

## ⚙️ Configuración del modelo (`texto.py`)

En `DEFAULT_MODEL` pon **solo un modelo común o base** instalado en Ollama (por ejemplo, `qwen2.5:7b` o `llama3.1:8b`); solo se usa la primera vez y luego puedes cambiarlo desde la ventana. Si quieres un modelo personalizado (con personalidad o prompt propio), **créalo tú** con tu propio `Modelfile` / `ollama create` en lugar de dejarlo como valor base por defecto.

---

## 🎨 Audio y apariencia

En **Ajustes y apariencia** puedes configurar:

- 🔊 **Salida de audio** y **monitoreo** *(usa un cable virtual distinto si envías audio a OBS o VTube Studio)*
- 🖼️ **Imagen de fondo** y nivel de **oscurecido**
- 🎯 **Color** (`Cian`, `Morado`, `Mostaza`, `Rosa`) e **icono** de la aplicación

---

## 🔧 Problemas comunes

- 🔇 **Sin voz:** verifica que `xtts-Run.bat` siga abierto y haya terminado de iniciar.
- 📉 **GPU por debajo del 100 %:** reduce `num_ctx` o `num_batch` en el script.
- ❌ **No abre:** lanza el script desde `cmd` con el Python del `venv` para ver el error.

---

## 📄 Licencias

- El código usa la licencia del archivo **`LICENSE`**.
- El modelo de voz **XTTS v2** tiene su propia licencia (**CPML**), que no permite uso comercial.

---

## 🙏 Créditos y agradecimientos

- 🎬 **Future Diffusion** — Inspiración base del proyecto: [canal](https://www.youtube.com/@futurediffusion) y [video de referencia](https://www.youtube.com/watch?v=8zKrHNf9GxA&t=361s).
- 🤖 **Claude IA** — Apoyo en desarrollo, ajustes y revisión del proyecto.
