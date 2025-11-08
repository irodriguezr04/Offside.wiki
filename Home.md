## ⚽🎥 Offside

Bienvenido a la wiki del proyecto **Offside**.

Esta aplicación permite analizar jugadas de fútbol para ayudar a determinar si un jugador está en posición adelantada (*offside*). 

## 🔍 Qué hace
- Carga un vídeo (MP4, AVI, MOV, etc.)
- **Rectifica la imagen** (homografía) para transformar a vista cenital del campo
- Permite definir una línea de referencia
- Dibuja líneas paralelas y proyecta distancias
- Muestra claramente si un jugador está *OFFSIDE* o *ON-SIDE*

## 📁 Archivos principales
| Archivo | Descripción |
|----------|-------------|
| `app.py` | Interfaz principal con Tkinter (botones, eventos y flujo general) |
| `draw.py` | Dibujo de líneas y overlays |
| `geometry.py` | Funciones matemáticas (ángulos, proyecciones, distancias) |
| `state.py` | Manejo del estado global |
| `video_io.py` | Carga/guardado de vídeos y utilidades de homografía |

## 🚀 Instalación

Sigue estos pasos para instalar y ejecutar el proyecto **Offside**.

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/irodriguezr04/Offside.git
cd Offside
```

### 2️⃣ Crear entorno virtual e instalar dependencias
```bash
python -m venv venv
source venv/bin/activate    # o venv\Scripts\activate en Windows
pip install -r requirements.txt
```

### 3️⃣ Ejecutar la aplicación
```bash
python app.py
```

## 🎮 Controles y Atajos
| Acción | Tecla / Botón |
|--------|----------------|
| Cargar vídeo | Botón `Cargar vídeo` |
| Rectificar (homografía) | `H` o botón `Rectificar` |
| Definir línea de referencia | `R` o botón `Línea de referencia` |
| Activar arrastre de líneas | `L` o botón `Arrastre de Líneas` |
| Cambiar lado del gol | `C` o botón `Cambiar Lado` |
| Guardar frame | `G` o botón `Guardar Frame` |
| Borrar todo | `B` o botón `Borrar` |
| Avanzar 1 frame | `D` |
| Retroceder 1 frame | `A` |
| Avanzar 10 frames | `W` |
| Retroceder 10 frames | `S` |
| Play / Pausa | `Espacio` |
| Salir | `Q` |

💡 Consejo: activa el modo de arrastre después de definir la línea de referencia para ajustar las líneas con precisión.