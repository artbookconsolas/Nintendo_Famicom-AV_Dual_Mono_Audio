# Famicom AV + Dual Mono Audio

**Mod de video compuesto y audio dual mono para la Nintendo Famicom japonesa (HVC-001).**

<p align="center">
  <img src="imagenes/PlacaCCF.jpg" alt="PCB del mod ensamblada e instalada en una Famicom" width="360">
</p>

<p align="center">
  <a href="https://github.com/artbookconsolas/Nintendo_Famicom-AV_Dual_Mono_Audio/releases/latest">
    <img src="https://img.shields.io/github/v/release/artbookconsolas/Nintendo_Famicom-AV_Dual_Mono_Audio?style=flat-square&amp;label=release" alt="Última release">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/licencia-CERN--OHL--S--2.0-2ea44f?style=flat-square" alt="Licencia CERN-OHL-S-2.0">
  </a>
  <img src="https://img.shields.io/badge/plataforma-Famicom%20HVC--001-c8102e?style=flat-square" alt="Plataforma: Famicom HVC-001">
  <img src="https://img.shields.io/badge/salida-video%20compuesto%20%2B%20audio%20dual%20mono-1f6feb?style=flat-square" alt="Salida: video compuesto y audio dual mono">
  <img src="https://img.shields.io/badge/PCB-2%20capas%20%C2%B7%200.8%20mm-2ea44f?style=flat-square" alt="PCB de 2 capas y 0.8 mm">
</p>

Este repositorio reúne la documentación técnica del mod y entrega una **PCB diseñada a medida** que integra en un solo lugar el circuito de video compuesto y la duplicación del audio mono. El objetivo es reemplazar el clásico cableado "al aire" por un montaje compacto, ordenado y fácil de instalar dentro de la carcasa original.

> [!WARNING]
> Este mod implica abrir la consola, cortar una pista y soldar directamente sobre la placa madre. Trabaja siempre con la consola desconectada y realiza el montaje bajo tu propia responsabilidad.

---

## Tabla de contenidos

- [Resumen rápido](#resumen-rápido)
- [Descripción general](#descripción-general)
- [Cómo funciona](#cómo-funciona)
  - [Video](#video)
  - [Audio](#audio)
- [Componentes del circuito](#componentes-del-circuito)
- [Esquema eléctrico](#esquema-eléctrico)
- [PCB personalizada](#pcb-personalizada)
  - [Lista de materiales (BOM)](#lista-de-materiales-bom)
  - [Pinout y conexiones](#pinout-y-conexiones)
- [Instalación](#instalación)
  - [Paso a paso](#paso-a-paso)
  - [Ejemplos de instalación](#ejemplos-de-instalación)
  - [Diagramas de conexionado](#diagramas-de-conexionado)
- [Opciones para la salida de audio y video](#opciones-para-la-salida-de-audio-y-video)
- [Fabricación de la PCB](#fabricación-de-la-pcb)
- [Créditos y agradecimientos](#créditos-y-agradecimientos)
- [Licencia](#licencia)
- [Aviso](#aviso)

---

## Resumen rápido

| Dato | Detalle |
| :--- | :--- |
| **Consola objetivo** | Nintendo Famicom japonesa (HVC-001) |
| **Video** | Video compuesto (RCA), basado en el circuito de la NES Top Loader |
| **Audio** | Mono duplicado a ambos canales (Dual Mono) desde el **PIN 46** del slot de cartuchos |
| **Entradas de la PCB** | `VIN`, `GND`, `5V`, `AIN` |
| **Salidas de la PCB** | `VOUT`, `GND`, `L`, `R` |
| **Conector recomendado** | Jack TRRS de 3.5 mm con golilla plástica M8 |
| **PCB** | 2 capas, 0.8 mm de grosor |

---

## Descripción general

Las Famicom japonesas originales solo cuentan con salida de video a través de un módulo **RF (antena)**. Los televisores modernos no captan bien esta señal analógica, ya que la electrónica actual es *mucho* más precisa y menos tolerante que la de 1983. Por eso se vuelve necesario obtener **video compuesto (RCA)** directamente desde la consola.

El proceso es viable gracias a que todas las consolas NES y Famicom comparten la misma **PPU** (*Picture Processing Unit* / Unidad de Procesamiento de Imágenes).

En cuanto al **audio**, la Famicom es una consola originalmente mono. La señal se duplica en el conector de salida para que los televisores modernos o los sistemas de sonido actuales reproduzcan el audio por ambos parlantes (**Dual Mono**) en lugar de sonar por un solo lado.

### Lo que incluye este proyecto

- Diagrama y lista de componentes del circuito de video.
- Método de extracción y duplicación del audio.
- PCB propia con todos los componentes integrados.
- Lista de materiales (BOM) y pinout de conexiones.
- Diagramas de instalación para las placas **HVC-CPU-07** y **HVC-CPU-GPM-02**.
- Esquema eléctrico en SVG y archivos fuente del proyecto KiCad.
- Archivos Gerber listos para fabricación en la sección de [Releases](https://github.com/artbookconsolas/Nintendo_Famicom-AV_Dual_Mono_Audio/releases/latest).

### Estructura del repositorio

```text
.
├── .gitignore
├── LICENSE
├── NOTICE
├── README.md
├── Kicad/
│   ├── Mod Av + Audio Famicom.kicad_pcb
│   ├── Mod Av + Audio Famicom.kicad_pro
│   └── Mod Av + Audio Famicom.kicad_sch
└── imagenes/
    ├── Avfamicircuit.png
    ├── HVC-CPU-07 pinout.png
    ├── HVC-CPU-GPM-02 pinout.png
    ├── Instalacion HVC-CPU-07.jpg
    ├── Instalacion HVC-GPM-02.jpg
    ├── PlacaCCF.jpg
    ├── PlacaSCD.jpg
    ├── PlacaSCF.jpg
    ├── esquema-electrico-kicad.png
    └── esquema-electrico-kicad.svg
```

> [!NOTE]
> Los archivos locales de KiCad (`*.kicad_prl`, `*.lck` y `.history/`) se ignoran mediante `.gitignore`; no forman parte del diseño.

---

## Cómo funciona

### Video

Para el circuito de video se rescató el diagrama de salida de la **NES Top Loader**, adaptando los componentes y el conexionado base documentado en [ConsoleMods](https://consolemods.org/wiki/NES:Top_Loader_AV_Mod).

<p align="center">
  <img src="imagenes/Avfamicircuit.png" alt="Diagrama del circuito de video" width="600">
</p>

> [!NOTE]
> El diagrama presenta un elemento **FC2** que no es necesario considerar para este montaje.

> [!TIP]
> Para obtener la mejor calidad de video posible, se debe aislar el **PIN 21** de la PPU. En muchos tutoriales se corta el pin a ras de la placa por arriba, pero se recomienda **cortar la pista de salida por debajo**. Es un método mucho menos riesgoso, no destructivo y fácilmente reversible si se desea devolver la consola a su estado original.

> [!NOTE]
> Se puede instalar el mod sin aislar el **PIN 21** de la PPU, pero los colores en pantalla se verán algo pálidos y opacos debido a la interferencia del circuito de RF original.

### Audio

Para el tratamiento del audio se implementó la solución utilizada por el canal [**ScruffyLookinRGB**](https://youtu.be/Tjh5sv1P1GE?si=Jr09WrXqZc_MjA1T). La técnica toma la señal del **PIN 46** del slot de cartuchos y la pasa por una resistencia y un condensador para filtrarla antes de duplicarla hacia el conector TRRS.

> [!NOTE]
> Al utilizar el **PIN 46** se obtiene la salida **total** de audio de la consola. Esto incluye tanto el audio interno de la CPU como el **audio expandido** de los cartuchos japoneses especiales (por ejemplo, el chip VRC6 de Konami o el Famicom Disk System) y la señal del micrófono del Mando 2.
>
> Si el audio emite un zumbido o suena extraño tras la instalación, revisa el *slider* de volumen del Mando 2.

---

## Componentes del circuito

### Circuito de video

| Componente | Tipo / Valor | Función |
| :--- | :--- | :--- |
| **Q1** | Transistor PNP 2SA937 (Nintendo / Twin Famicom) | Amplificador de video |
| **R5** | Resistencia 300 Ω | Polarización |
| **R6** | Resistencia 110 Ω | Ajuste de impedancia |
| **C5** | Condensador polarizado 220 µF (6.3 V) | Acoplamiento de salida (*DC block*) |
| **C6** | Condensador cerámico 560 pF | Filtro de brillo / *jailbars* |

> [!NOTE]
> **El diagrama teórico y la PCB son dos cosas distintas.** Los designadores de esta tabla corresponden al **esquema teórico** (R5, R6, C5, C6). El **2SA937** es el transistor PNP que Nintendo usa en su circuito de video oficial, presente en la Twin Famicom; no es una elección arbitraria del mod.
>
> La **PCB** no monta ese transistor: adapta el circuito con un **MMBT3906** (PNP, SOT-23) como **aproximación artesanal** para SMD, y renumera los componentes como R1, R2, C1 y C2. Del mismo modo, C5 es de 6.3 V en el esquema y C1 es de 10 V en la PCB.

### Circuito de audio

| Componente | Valor | Función |
| :--- | :--- | :--- |
| **Resistencia** | 3.3 kΩ | Filtrado de la señal |
| **Condensador polarizado** | 47 µF | Acoplamiento y eliminación del voltaje continuo |

> [!NOTE]
> En la PCB el filtro se repite para cada canal: **R3/R4** (3.3 kΩ) y **C3/C4** (47 µF).

---

## Esquema eléctrico

<p align="center">
  <a href="imagenes/esquema-electrico-kicad.svg">
    <img src="imagenes/esquema-electrico-kicad.png" alt="Esquema eléctrico del mod de video compuesto y audio dual mono" width="900">
  </a>
</p>

<p align="center">
  <sub>Haz clic en la imagen para abrir el SVG vectorial. Archivos fuente: <a href="Kicad/">Kicad/</a>.</sub>
</p>

> [!NOTE]
> El esquema está dibujado en KiCad y sigue el circuito de video oficial de Nintendo (2SA937) y el filtrado de audio del PIN 46. La licencia cubre el dibujo y la adaptación del autor; el diseño original de Nintendo queda excluido (ver [Licencia](#licencia)).

---

## PCB personalizada

Hacer este mod cableando los componentes "al aire" (estilo *dead-bug*) suele terminar en un nido de cables desordenado, difícil de mantener y propenso a cortocircuitos dentro de la carcasa de la Famicom.

Para evitarlo, se diseñó una **PCB compacta** que centraliza todos los componentes de video y audio en un solo lugar.

<p align="center">
  <img src="imagenes/PlacaSCF.jpg" alt="Vista frontal de la PCB sin componentes" width="320">
  <img src="imagenes/PlacaSCD.jpg" alt="Vista posterior de la PCB sin componentes" width="320">
</p>

<p align="center">
  <sub>PCB sin componentes (frente y dorso). En la portada se muestra el prototipo ya ensamblado. Componentes soldados a mano: ¡perdón por la estética!</sub>
</p>

### Lista de materiales (BOM)

| Ref. | Componente | Formato / Tamaño | Valor |
| :--- | :--- | :--- | :--- |
| **Q1** | Transistor PNP | SMD (SOT-23) | MMBT3906 |
| **C1** | Condensador de tantalio | SMD (Caso C) | 220 µF / 10 V |
| **C2** | Condensador cerámico | SMD (0603) | 560 pF |
| **C3, C4** | Condensador de tantalio | SMD (Caso B) | 47 µF |
| **R1** | Resistencia | SMD (0603) | 300 Ω |
| **R2** | Resistencia | SMD (0603) | 110 Ω |
| **R3, R4** | Resistencia | SMD (0603) | 3.3 kΩ |

### Pinout y conexiones

**Entradas (desde la placa madre hacia la PCB):**

| Pin PCB | Conexión | Nota |
| :--- | :--- | :--- |
| **VIN** | **PIN 21** de la PPU | Señal de video |
| **GND** | Cualquier punto de tierra (GND) de la consola | — |
| **5V** | Cualquier punto de 5 V de la consola | Alimentación |
| **AIN** | **PIN 46** del slot de cartuchos | Audio |

**Salidas (desde la PCB hacia el conector TRRS):**

| Pin PCB | Conexión | Nota |
| :--- | :--- | :--- |
| **VOUT** | Pin de video del conector | Video compuesto |
| **GND** | Manga (*sleeve*) del conector | Tierra |
| **L / R** | Pines de audio del conector | Audio mono duplicado; no hay canal izquierdo ni derecho real, por lo que da igual cuál se suelda a cada uno |

---

## Instalación

> [!CAUTION]
> Antes de intervenir la consola, desconéctala de la corriente y espera unos minutos. Usa un multímetro para verificar continuidad y descartar cortocircuitos **antes** de volver a energizar.

### Paso a paso

1. **Abrir la consola** y localizar la PPU, el **PIN 21** de la PPU y el **PIN 46** del slot de cartuchos.
2. **Aislar el PIN 21** cortando la pista de salida por la parte inferior de la placa (método recomendado y reversible).
3. **Soldar las entradas de la PCB**: `VIN` al PIN 21, `AIN` al PIN 46, `GND` a tierra y `5V` a un punto de 5 V.
4. **Soldar las salidas** al conector elegido: `VOUT` a video, `GND` a la manga y `L`/`R` a los canales de audio.
5. **Verificar con el multímetro** que no haya cortos entre `5V`, `GND`, `VOUT` y `AIN`.
6. **Probar la consola** antes de cerrar la carcasa y fijar el conector definitivamente.

> [!IMPORTANT]
> Para cablear desde la PCB hacia el exterior, mide con un multímetro el cable TRRS que vas a usar y verifica qué punta corresponde a cada anillo del conector antes de soldar.

### Ejemplos de instalación

**Placa HVC-CPU-07**

<p align="center">
  <img src="imagenes/Instalacion HVC-CPU-07.jpg" alt="Instalación en placa HVC-CPU-07" width="480">
</p>

**Placa HVC-CPU-GPM-02**

<p align="center">
  <img src="imagenes/Instalacion HVC-GPM-02.jpg" alt="Instalación en placa HVC-CPU-GPM-02" width="480">
</p>

### Diagramas de conexionado

A continuación se muestra gráficamente cómo interconectar la PCB con los puntos clave de la placa madre de la Famicom.

**HVC-CPU-07**

<p align="center">
  <img src="imagenes/HVC-CPU-07 pinout.png" alt="Diagrama de conexionado para HVC-CPU-07" width="640">
</p>

**HVC-CPU-GPM-02**

<p align="center">
  <img src="imagenes/HVC-CPU-GPM-02 pinout.png" alt="Diagrama de conexionado para HVC-CPU-GPM-02" width="640">
</p>

> [!NOTE]
> Los diagramas están documentados para las revisiones **HVC-CPU-07** y **HVC-CPU-GPM-02**. Otras revisiones de la Famicom pueden variar; verifica siempre el pinout de la PPU y del slot antes de soldar.

> [!WARNING]
> Las fotografías base de estos diagramas de pinout provienen de terceros (Google Imágenes) y **no están cubiertas por la licencia del proyecto**. Se incluyen únicamente como referencia visual; consulta el [`NOTICE`](NOTICE) para más detalles.

---

## Opciones para la salida de audio y video

Existen distintas maneras de llevar la señal desde la PCB hasta el televisor. Estas son las alternativas más utilizadas en la comunidad:

### 1. Jack TRRS de 3.5 mm con golilla (método recomendado)

Utiliza un conector jack TRRS de 3.5 mm fijado a la carcasa mediante una **golilla plástica M8** (16 × 1.5 mm).

- **Ventaja:** al colocar la golilla entre la tuerca de 9.5 mm y el agujero de la carcasa se crea un "sándwich" mecánico muy resistente. Distribuye la fuerza y hace casi imposible que el conector se hunda o fracture el plástico con los tirones. Además, deja un acabado muy limpio.

### 2. Fijación directa con pegamento

Consiste en instalar el jack TRRS (u otro conector pequeño) pegándolo directamente a la carcasa con cianoacrilato ("La Gotita"), resina epoxi o silicona caliente.

- **Ventaja:** es rápido y no requiere piezas extra.
- **Consideraciones:** ensucia el trabajo interno, puede dañar de forma irreparable el plástico de la consola y la unión suele ceder con la tensión de los cables tras un tiempo de uso.

### 3. Cable directo (*pigtail*)

Se toma un cable de audio/video estándar, se corta uno de los extremos, se pelan los cables internos y se sueldan directamente a las salidas de la PCB. El cable sale de la consola por alguno de los orificios preexistentes del módulo RF.

- **Ventaja:** no requiere perforar la carcasa ni comprar conectores de panel.
- **Consideraciones:** el cable queda fijo a la consola de forma permanente. Es obligatorio hacer un nudo ciego dentro de la carcasa para que actúe como tope antitirones y no arranque las soldaduras de la PCB.

### 4. Conectores RCA de panel

Se instalan conectores RCA hembra individuales (amarillo para video, blanco/rojo para audio) perforando la parte trasera de la carcasa.

- **Ventaja:** utiliza el estándar universal de cables RCA sin necesidad de adaptadores TRRS.
- **Consideraciones:** es el método más destructivo e invasivo, ya que requiere hacer múltiples perforaciones grandes en el plástico original de la Famicom.

### Comparativa rápida

| Método | Dificultad | Requiere perforar | Reversible | Acabado |
| :--- | :---: | :---: | :---: | :--- |
| TRRS + golilla M8 | Media | Sí (1 agujero) | Parcial | Muy bueno |
| Pegamento | Baja | Sí | No | Regular |
| Cable directo (*pigtail*) | Baja | No | Sí | Funcional |
| RCA de panel | Alta | Sí (varios) | Parcial | Retro |

---

## Fabricación de la PCB

Este proyecto es de hardware abierto y se publica bajo **CERN-OHL-S-2.0**. Si deseas fabricar tu propia PCB, puedes descargar el **archivo Gerber listo para producción** desde la sección de Releases:

- 📦 [**Descargar la última versión (Releases)**](https://github.com/artbookconsolas/Nintendo_Famicom-AV_Dual_Mono_Audio/releases/latest)

**Archivos fuente y esquema:**

| Recurso | Enlace |
| :--- | :--- |
| Proyecto KiCad (esquema + PCB) | [`Kicad/`](Kicad/) |
| Esquema eléctrico vectorial | [`esquema-electrico-kicad.svg`](imagenes/esquema-electrico-kicad.svg) |
| Vista previa del esquema | [`esquema-electrico-kicad.png`](imagenes/esquema-electrico-kicad.png) |

> [!TIP]
> Abre `Kicad/Mod Av + Audio Famicom.kicad_pro` con **KiCad 10 o superior** para editar el esquema y la PCB. Los archivos `*.kicad_prl` y `*.lck` son locales y no se incluyen.

**Parámetros recomendados para la fabricación:**

| Parámetro | Valor |
| :--- | :--- |
| **Capas (layers)** | 2 |
| **Grosor (thickness)** | 0.8 mm |

> [!TIP]
> Antes de mandar a fabricar, revisa el ZIP de la release e importa los Gerbers en tu visor o en el portal del fabricante para confirmar dimensiones, taladros y capas.

---

## Créditos y agradecimientos

Este proyecto no habría sido posible sin el conocimiento compartido por la comunidad de modding retro. Un agradecimiento especial a:

- **[ConsoleMods](https://consolemods.org/)**: por ser el punto de partida para investigar el mod y por el diagrama de video utilizado.
- **[ScruffyLookinRGB](https://www.youtube.com/@ScruffyLookinRGB)**: por su método de audio para duplicar la señal usando el PIN 46 del slot de cartuchos.

---

## Licencia

El diseño hardware y el material original de este repositorio se publican bajo la **CERN Open Hardware Licence v2 - Strongly Reciprocal (CERN-OHL-S-2.0)**. El texto completo está en [`LICENSE`](LICENSE).

El proyecto KiCad ([`Kicad/`](Kicad/)) y la exportación del esquema ([`esquema-electrico-kicad.svg`](imagenes/esquema-electrico-kicad.svg)) forman parte del material cubierto.

Quedan **fuera de la licencia**:

- `imagenes/Avfamicircuit.png`, por ser un diagrama de referencia de Nintendo/ConsoleMods.
- `imagenes/HVC-CPU-07 pinout.png` y `imagenes/HVC-CPU-GPM-02 pinout.png`, porque las fotografías base son de terceros (Google Imágenes); se mantienen solo como referencia visual.
- Las marcas, logotipos, el diseño original de la Famicom y cualquier material gráfico de Nintendo.
- Cualquier material de terceros no listado en [`NOTICE`](NOTICE).

Consulta [`NOTICE`](NOTICE) para el detalle de los archivos cubiertos y excluidos.

> [!NOTE]
> El diseño de la PCB se basa en el circuito de video oficial de Nintendo (2SA937, Twin Famicom) y en la documentación de ConsoleMods. La licencia cubre las contribuciones originales del autor, no el diseño original de Nintendo.

> [!IMPORTANT]
> Para cumplir correctamente con CERN-OHL-S, el **Complete Source** del hardware debe incluir los archivos fuente del proyecto (KiCad: esquema, PCB, símbolos y footprints), no solo los Gerbers. Los Gerbers son el archivo de fabricación, no la forma preferida para modificar el diseño.

---

## Aviso

Este es un proyecto personal de documentación y hardware abierto, **no afiliado a Nintendo**. *Famicom* y *Nintendo* son marcas registradas de sus respectivos propietarios.

El mod requiere modificar hardware original y no está exento de riesgos. Verifica tu revisión de placa, comprueba el pinout con un multímetro y realiza el montaje con cuidado. El autor no se hace responsable de daños derivados de una instalación incorrecta.
