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

![Diagrama de Conexión](imagenes/Avfamicircuit.png)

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

## 🛠️ Solución Ofrecida: PCB Personalizada

Hacer este mod cableando los componentes "al aire" (estilo *dead-bug*) suele resultar en un nido de cables desordenado, difícil de mantener y propenso a cortocircuitos dentro de la carcasa de la Famicom. 

Para solucionar esto, se diseñó una **PCB compacta** que centraliza todos los componentes de video y audio en un solo lugar.

<p align="center">
  <img src="imagenes/PlacaSCF.jpg" width="300">
  <img src="imagenes/PlacaSCD.jpg" width="300">
  <img src="imagenes/PlacaCCF.jpg" width="300">
</p>

> _(Nota: Componentes soldados a mano y a la rápida en el prototipo, ¡perdón por la estética!)_

### 📋 Lista de Componentes (BOM) para la PCB
| Ref. | Componente | Formato / Tamaño | Valor |
| :--- | :--- | :--- | :--- |
| **Q1** | Transistor PNP | SMD (SOT-23) | MMBT3906 |
| **C1** | Condensador de Tantalio | SMD (Caso C) | 220µF / 10V |
| **C2** | Condensador Cerámico | SMD (0603) | 560pF |
| **C3, C4** | Condensador de Tantalio | SMD (Caso B) | 47µF |
| **R1** | Resistencia | SMD (0603) | 300Ω |
| **R2** | Resistencia | SMD (0603) | 110Ω |
| **R3, R4** | Resistencia | SMD (0603) | 3.3kΩ |

### 📌 Pinout y Conexiones

**Entradas (Desde la placa madre a la PCB):**
* **VIN** ➔ **PIN 21** de la PPU
* **GND** ➔ Cualquier punto de tierra (GND) en la consola
* **5V** ➔ Cualquier punto de 5V en la consola
* **AIN** ➔ **PIN 46** del slot de cartuchos

**Salidas (Desde la PCB al conector TRRS):**
* **VOUT** ➔ Salida de video hacia el conector
* **GND** ➔ Al pin de tierra (Sleeve) del conector
* **R o L** ➔ Salidas de audio. Considere que al ser audio Mono duplicado, no hay canal derecho (Right) ni izquierdo (Left) real; da igual a qué canal del conector sueldes cada uno.

---

### 📸 Ejemplos de Instalación

**Instalación en placa HVC-CPU-07**
<br>
<img src="imagenes/Instalacion HVC-CPU-07.jpg" width="400"> 

**Instalación en placa HVC-CPU-GPM-02**
<br>
<img src="imagenes/Instalacion HVC-GPM-02.jpg" width="400">

---

## 🪛 Opciones para la Salida de Audio y Video

Existen distintas maneras de sacar la señal de la placa hacia el televisor. A continuación, se detallan las alternativas más utilizadas en la comunidad:

### 1. Conector Jack TRRS 3.5mm con Golilla (Método Recomendado)
Utiliza un conector jack TRRS de 3.5mm fijado a la carcasa mediante una **golilla plástica M8** (16x1.5mm).
* **Ventaja:** Al poner la golilla entre la tuerca de 9.5mm y el agujero de la carcasa, se crea un "sándwich" mecánico muy resistente. Distribuye la fuerza, haciendo casi imposible que el conector se hunda o fracture el plástico con los tirones. Da un acabado ultra limpio.

### 2. Fijación Directa con Pegamento
Consiste en instalar el jack TRRS (u otro conector pequeño) pegándolo directamente a la carcasa original usando cianoacrilato ("La Gotita"), resina epoxi o silicona caliente.
* **Implicancias:** Es un método rápido y no requiere piezas extra, pero ensucia el trabajo interno, puede dañar irreparablemente el plástico de la consola, y la unión suele ceder y romperse con la tensión de los cables tras un tiempo de uso.

### 3. Cable Directo ("Pigtail")
Se toma un cable de audio/video estándar, se corta uno de los extremos, se pelan los cables internos y se sueldan directamente a las salidas de la PCB. El cable sale de la consola por alguno de los orificios preexistentes del módulo RF.
* **Ventaja:** No requiere perforar la carcasa ni comprar conectores de panel.
* **Implicancias:** El cable queda fijo a la consola de forma permanente. Es obligatorio hacer un nudo ciego en el cable por dentro de la carcasa para que actúe como tope antitirones y no arranque las soldaduras de la PCB.

### 4. Conectores RCA de Panel
Se instalan conectores RCA hembra individuales (Amarillo para video, Blanco/Rojo para audio) perforando la parte trasera de la carcasa.
* **Ventaja:** Utiliza el estándar universal de cables RCA sin necesidad de adaptadores TRRS.
* **Implicancias:** Es el método más destructivo e invasivo, ya que requiere hacer múltiples perforaciones grandes en el plástico original de la Famicom.

---

## 🗺️ Diagrama de Conexionado

A continuación, se detalla gráficamente cómo interconectar la PCB con los puntos clave de la placa madre de la Famicom:

**Para la HVC-CPU-07**
<p align="center">
  <img src="imagenes/HVC-CPU-07 pinout.png" width="600">
</p>

**Para la HVC-CPU-GPM-02**
<p align="center">
  <img src="imagenes/HVC-CPU-GPM-02 pinout.png" width="600">
</p>

> [!IMPORTANT]
> Para cablear desde la PCB al exterior, se recomienda medir con un multímetro el cable TRRS a conectar y verificar qué punta corresponde a cada anillo del conector antes de soldar.

---

## 📂 Archivos de Fabricación (Open Source)

Este proyecto es de código abierto. Si deseas mandar a fabricar tu propia placa base, puedes descargar el archivo Gerber listo para producción directamente desde la sección de **Releases**:

* 📦 [**Ir a Descargas (Releases)**](https://github.com/artbookconsolas/Famicom-AV-Dual-Mono-Audio/releases/latest)

> [!TIP]
> **Parámetros recomendados para la fabricación de la PCB:**
> * **Capas (Layers):** 2
> * **Grosor (Thickness):** 0.8 mm

---

## 🤝 Créditos y Agradecimientos

Este proyecto no habría sido posible sin el conocimiento compartido por la comunidad de modding retro. Un agradecimiento especial a:

* **[ConsoleMods](https://consolemods.org/)**: Por la excelente documentación del circuito de video original de la NES Top Loader.
* **[ScruffyLookinRGB](https://www.youtube.com/@ScruffyLookinRGB)**: Por su invaluable técnica de extracción, filtrado y duplicación de audio utilizando el PIN 46 del slot de cartuchos.
