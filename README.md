# 🏗️ TensionesTerreno

> Cálculo de tensiones y asientos en el terreno bajo cargas de terraplén y cargas rectangulares, con soluciones elásticas clásicas.

## 📌 Descripción

Herramienta en Python de uso académico para obtener el estado tensional y los asientos que inducen en un terreno estratificado:

- 🛣️ **Cargas de terraplén** (carga trapezoidal), según la solución de Holl.
- ⬛ **Cargas rectangulares** de longitud infinita (faja).

Las expresiones proceden de las soluciones elásticas recogidas en *Poulos & Davis (1974), Elastic Solutions for Soil and Rock Mechanics*.

## ✨ Funcionalidades

- 📥 Lectura de datos del terreno, del terraplén y de la malla de cálculo desde hojas Excel.
- 🧮 Tensiones σx, σz y τxz en una malla de puntos bajo la carga.
- 💧 Tensiones totales y efectivas con nivel freático.
- 📉 Asiento elástico a lo largo de la sección.
- 📊 Gráficos de isolíneas de tensión y de la curva de asientos.
- 📄 Exportación de resultados a Excel y de los datos de partida a Word.

## 🗂️ Estructura

```text
TensionesTerreno/
├── app.py                 # Programa principal
├── menu.py                # Menú para elegir el tipo de carga
├── funcionesCalculo.py    # Librería de cálculo, gráficos y exportación
├── main.ipynb             # Cuaderno de pruebas
├── datos_terreno.xlsx     # Estratigrafía y parámetros del terreno
├── datos_terraplen.xlsx   # Geometría del terraplén y malla
├── datos_rectangular.xlsx # Carga rectangular y malla
├── Datos_prueba/          # Dos ejemplos completos
└── Excel/                 # Hoja de cálculo de contraste
```

## ⚙️ Requisitos

- Python 3.9 o superior
- `numpy`, `matplotlib`, `openpyxl`, `python-docx`

```bash
pip install numpy matplotlib openpyxl python-docx
```

## 🚀 Uso

1. Rellena `datos_terreno.xlsx` y la hoja de la carga que vayas a calcular.
2. Ejecuta el programa y elige el tipo de carga en el menú:

```bash
python app.py
```

3. Los resultados (Excel, Word y gráficos) se guardan en una carpeta de trabajo nueva.

> ⚠️ Las mallas muy densas alargan mucho el cálculo.

## 📚 Referencias

- Holl, D. L. *Shearing Stresses and Surface Deflections due to Trapezoidal Loads*.
- Poulos, H. G. y Davis, E. H. (1974). *Elastic Solutions for Soil and Rock Mechanics*. John Wiley & Sons.

## 📄 Licencia

MIT. Consulta el archivo [LICENSE](LICENSE).

---

## 👤 Autor

**Germán López Pineda** · [GitHub @me1lopig](https://github.com/me1lopig) · [Directorio de repositorios](https://me1lopig.github.io)
