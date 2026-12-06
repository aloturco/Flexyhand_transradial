# Flexy Hand para amputación transradial: análisis biomecánico del dedo y del agarre

Análisis de una prótesis de mano tipo **Flexy Hand** accionada por tendones de nylon, diseñada en Fusion 360 para una amputación transradial. El trabajo modela el dedo índice como una cadena de tres eslabones (MCP, PIP y DIP) y responde dos preguntas de diseño:

1. **¿Cuánta tensión necesita el tendón y cómo cambia si se aleja del eje de la articulación?**
2. **¿Qué agarres puede hacer la mano y qué tamaños de objeto puede sujetar?**

Proyecto del curso **Biomecánica Computacional**, Programa de Bioingeniería, Facultad de Ingeniería, Universidad de Antioquia (semestre 2025-2).

**Autores:** Alejandro Loturco Acevedo y Rubén Darío Caro López
**Profesora:** Juliana Uribe Pérez

<p align="center">
  <img src="figuras/09_agarre_botella_golf.png" width="85%" alt="Posturas de agarre de una botella y una pelota de golf">
</p>

---

## Contenido del repositorio

```
flexyhand-transradial/
├── README.md
├── LICENSE.md
├── docs/
│   ├── informe_flexyhand.pdf        Informe final compilado
│   └── informe_latex/               Fuente LaTeX del informe (compila en Overleaf)
│       ├── informe_flexyhand.tex
│       └── logo-udea.png
├── cad/
│   └── Flexihand_LC.f3d             Modelo de la mano en Fusion 360
├── calculos/
│   └── Punto3_Flexyhand.xlsx        Torques, tensiones y desplazamiento del tendón
├── modelos/
│   └── Flexyhand_agarre.ggb         Modelo interactivo de agarre en GeoGebra
└── figuras/                         Figuras del informe en PNG
```

## Cómo usar los archivos

| Archivo | Cómo abrirlo | Qué permite |
|---|---|---|
| `docs/informe_flexyhand.pdf` | Cualquier lector PDF | Leer el análisis completo |
| `docs/informe_latex/` | Subir la carpeta a [Overleaf](https://www.overleaf.com) y compilar con pdfLaTeX | Editar el informe |
| `cad/Flexihand_LC.f3d` | Fusion 360 → *Open* → *Open from my computer* | Ver y modificar el diseño |
| `calculos/Punto3_Flexyhand.xlsx` | Excel, LibreOffice o Google Sheets | Cambiar longitudes, brazos de palanca y ángulos (columna B) y ver los coeficientes recalculados |
| `modelos/Flexyhand_agarre.ggb` | [GeoGebra Clásico](https://www.geogebra.org/classic) → menú → *Abrir* | Mover cada articulación, ver la apertura de la mano y probar objetos de distinto tamaño |

## Metodología

**Geometría (medida en el CAD).** Cada articulación es un eslabón con dos pivotes; se tomó su punto medio como centro de rotación equivalente. El brazo del tendón `r` es la distancia mínima entre ese centro y la línea central del camino del nylon.

| Articulación | Longitud del segmento | Brazo del tendón `r` |
|---|---|---|
| MCP | L1 = 37.267 mm | 8.165 mm |
| PIP | L2 = 24.936 mm | 6.627 mm |
| DIP | L3 = 20.997 mm | 4.680 mm |

**Diagrama de cuerpo libre.** La fuerza de contacto `F` se aplica en la punta, perpendicular a la falange distal. Con `ΣM = 0` en cada articulación:

```
T_DIP = F · L3 / r_DIP
T_PIP = F · (L3 + L2·cos θ3) / r_PIP
T_MCP = F · [L3 + L2·cos θ3 + L1·cos(θ2 + θ3)] / r_MCP
```

Como un solo tendón cruza las tres articulaciones, la tensión necesaria es la mayor de las tres.

<p align="center">
  <img src="figuras/04_dcl_mcp.png" width="65%" alt="Diagrama de cuerpo libre del dedo cortado en la MCP">
</p>

**Modelo de agarre.** Modelo plano en GeoGebra con la palma, el índice y el pulgar (una falange móvil de 30.073 mm), usado para buscar los objetos máximo y mínimo y las posturas de agarre.

## Resultados principales

**Tensión del tendón**
- Con el dedo extendido el tendón debe jalar **T = 10.19·F**: unas diez veces la fuerza en la punta. La MCP es la articulación crítica; al flexionar más de unos 45°, pasa a serlo la PIP.
- **Tendón a 6 mm vs. 3 mm del eje:** con 6 mm se necesita **la mitad de tensión** para el mismo torque, pero **el doble de recorrido** del tendón para el mismo ángulo. El producto `T·Δs = τ·Δθ` se conserva: es un intercambio entre fuerza y recorrido.

<p align="center">
  <img src="figuras/05_tension_3mm_vs_6mm.png" width="75%" alt="Comparación de tensión con el tendón a 3 mm y 6 mm">
</p>

**Agarre**
- Agarres posibles: cilíndrico (principal), esférico y gancho. La pinza de punta es alcanzable en el modelo, pero no es controlable por ser una mano subactuada.
- Rango del agarre cilíndrico en el modelo plano: **≈ 23 mm a 108 mm** de diámetro, considerando el grosor de los dedos.
- Botella de 600 mL (D = 70 mm): unos **26 N por dedo** con μ = 0.3 (PLA). Pelota de golf (D = 43 mm): unos **2.5 N por dedo**, pero con un agarre menos estable.

<p align="center">
  <img src="figuras/07_objeto_max_min.png" width="80%" alt="Objeto máximo y mínimo en agarre cilíndrico">
</p>

## Supuestos y limitaciones

- Análisis estático y plano; se desprecian el peso de las falanges y la fricción del tendón en los canales.
- El brazo del tendón se mide con el dedo extendido y se considera constante.
- El pulgar se proyecta sobre el plano del índice; en 3D está desplazado hacia un lado, por lo que el tamaño máximo real probablemente es menor.
- El contorno de la palma en el modelo de agarre es aproximado.

## Créditos y referencias

- El diseño se basa en la **Flexy-Hand 2** de Steve Wood (Gyrobot Ltd.), diseño abierto para la comunidad e-NABLE: <https://www.thingiverse.com/thing:380665>
- E. Drelich *et al.*, "Force prediction in the cylindrical grip for a model of hand prosthesis", *Scientific Reports* 13, 17205 (2023). <https://doi.org/10.1038/s41598-023-43600-1>
- J. Uribe Pérez, notas de clase de Biomecánica Computacional (diseño CAD y análisis de fuerzas y posición de la Flexy Hand), Universidad de Antioquia.

## Licencia

Ver [LICENSE.md](LICENSE.md). Como el diseño original de la Flexy-Hand es de uso no comercial, este trabajo también se comparte solo para fines académicos y no comerciales.
