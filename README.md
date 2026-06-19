# Famicom Video AV y Dual Mono Audio

Mod de video compuesto y duplicación de audio mono para televisores modernos, diseñado específicamente para la Nintendo Famicom japonesa. Esta página funciona como una recopilación de fuentes técnicas y como entrega de la solución en PCB diseñada personalmente.

---

## Prefacio

Las Famicom japonesas originales solo cuentan con salida de video mediante un módulo RF (antena). Considerando que los televisores modernos no captan bien esta señal analógica (la electrónica interna actual es *mucho* más precisa y mañosa que en 1983), se vuelve necesario buscar un método para obtener **video compuesto (RCA)** directo desde la consola.

Este proceso es viable gracias a que todas las consolas NES y Famicom comparten la misma **PPU** (Picture Processing Unit / Unidad de Procesamiento de Imágenes).

Respecto al **audio**, al ser una consola originalmente Mono, la señal se duplica en el conector de salida para que los televisores modernos o sistemas de sonido actuales reproduzcan el audio por ambos parlantes (Dual Mono) en lugar de sonar por un solo lado.

---

## Parte Técnica

### 📺 Video
Para el circuito de video, se rescató el diagrama de salida de la *NES Top Loader*, adaptando los componentes y el conexionado base documentado en [ConsoleMods](https://consolemods.org/wiki/NES:Top_Loader_AV_Mod).

*   *[Insertar imagen del diagrama aquí]*
*   *Análisis del circuito: El transistor actúa como amplificador/buffer para la señal de video nativa de la PPU, estabilizada por la red de resistencias y condensadores.*

> [!NOTE]
> El diagrama presenta un elemento **FC2**, no es necesario considerarlo.

#### Lista de componentes (Video):
| Componente | Tipo / Valor | Función |
| :--- | :--- | :--- |
| **Q1** | Transistor 2SA937 (SMD) | Amplificador de video |
| **R5** | Resistencia 300Ω | Polarización |
| **R6** | Resistencia 110Ω | Ajuste de impedancia |
| **C5** | Condensador Polarizado 220µF (6.3V) | Acoplamiento de salida (DC Block) |
| **C6** | Condensador Cerámico 560pF | Filtro de brillo / Jailbars |

> [!TIP]
> Para que el video sea de la mayor calidad posible, se debe aislar el **PIN 21** de la PPU. En muchos tutoriales cortan el pin a ras de la placa por arriba, pero se recomienda **cortar la pista de salida por debajo**. Es un método mucho menos riesgoso, no destructivo y fácilmente reversible si se desea volver la consola a su estado original.

> [!NOTE]
>  Se puede instalar el mod sin aislar el **PIN 21** de la PPU, pero los colores en la pantalla se verán algo pálidos y opacos debido a la interferencia del circuito de RF original.

---

### 🔊 Audio
Para el tratamiento del audio, se implementó la solución utilizada por el canal [**ScruffyLookinRGB**](https://youtu.be/Tjh5sv1P1GE?si=Jr09WrXqZc_MjA1T). Esta técnica utiliza el **PIN 46** del slot de cartuchos, además de una resistencia y condensador para filtrar la señal antes de duplicarla para el conector TRRS.

#### Lista de componentes (Audio):
* **Resistencia:** 3.3kΩ
* **Condensador Polarizado:** 47µF (Filtro de acoplamiento para eliminar voltaje continuo)

> [!NOTE]
> Al utilizar el PIN 46, se obtiene la salida **total** de audio de la consola. Esto incluye tanto el audio interno de la CPU como el **audio expandido** de los cartuchos japoneses especiales (por ejemplo, chips VRC6 de Konami o el Famicom Disk System) y la señal del micrófono del Mando 2. 
> 
> Si el audio llega a emitir un zumbido o suena extraño tras la instalación, considere revisar el *slider* de volumen presente en el Mando 2.

---

## 🛠️ Solución Ofrecida: Una PCB Personalizada

Hacer este mod cableando los componentes "al aire" (estilo *dead-bug*) suele resultar en un nido de cables desordenado, difícil de mantener y propenso a cortocircuitos dentro de la carcasa de la Famicom. 

Para solucionar esto, diseñé una **PCB ultra compacta** que centraliza todos los componentes de video y audio en un solo lugar.

*   *[Insertar foto de la PCB sola - Frente y Dorso]*
*   *[Insertar foto de la PCB ya instalada dentro de la Famicom]*

### Ventajas de esta solución:
1.  **Instalación Limpia y Ordenada:** Reduce drásticamente el uso de cables sueltos. Solo necesitas conectar las líneas de alimentación (5V/GND), las entradas desde la PPU/CPU y las salidas al jack de audio/video.
2.  **Económica:** El costo de fabricación por placa es marginal (aproximadamente $714 CLP), lo que la hace ideal tanto para proyectos personales como para servicios técnicos a gran escala.
3.  **Acabado Profesional:** Al abrir la consola, el mod se integra de forma natural con la estética del hardware original, aumentando el valor percibido del trabajo.
