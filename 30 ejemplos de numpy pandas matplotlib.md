# **30 ejemplos prácticos de NumPy, Pandas y Matplotlib con Python**

GUÍA DIDÁCTICA · MACHINE LEARNING · ANÁLISIS DE DATOS

Nivel: cero a principiante

30 ejemplos funcionales

VS Code + Python

## **1. Objetivo de aprendizaje**

Desarrollar habilidades básicas para manipular, analizar y visualizar datos utilizando las tres librerías fundamentales del análisis de datos en Python:

- **NumPy:** realizar operaciones numéricas y trabajar con arreglos.
- **Pandas:** organizar, consultar, filtrar y analizar datos estructurados.
- **Matplotlib:** representar información mediante gráficas.

Trabajaremos con un único diccionario de datos que contiene **7 campos (claves) y 8 registros por campo**, inspirado en un caso real: el análisis de ventas de una tienda de tecnología.

El mismo conjunto de datos se utilizará en los 30 ejemplos, para que los estudiantes comprendan cómo cada librería trabaja con la misma información desde diferentes perspectivas.

## **2. Caso práctico: análisis de ventas de una tienda de tecnología**

**Situación problemática:** Una tienda comercializa computadoras, teléfonos, tabletas, audífonos y otros dispositivos. La administración desea conocer sus ventas, ingresos, costos, cantidades vendidas y utilidad para tomar mejores decisiones.

[O Futuro das Lojas Físicas: Como um Sistema para Loja de Eletrônicos Integra Vendas Online, Estoque e Atendimento em Tempo Real](https://images.openai.com/static-rsc-4/YPY2JqIaIspGzZQw5cuj9R7aIWQnSK3OabVIUo5lvdDSQ5IlT9WqQXLydioYMODJzyqmzA7cSLPq4b7LOLBm_R3NVqOJqgurSDpxLrTlQXcRi9NNiFlNU2-y3lrXy0cPYmKNWvIWcqN9t53qsxRJvyNSrQxyNCftIr0_mc73ZNc?purpose=inline)

[TamamPOS | Modern POS Software for Retail, Restaurants & Global Businesses](https://images.openai.com/static-rsc-4/OkmD-iz5MrEV4ueKZttWY-FARn6cAJP8JMy4nf_-s3HPQiaQy8Ax9KyEkd1gJ3GR7Y594F8cJ_Nknn0Xu3j6W9pheEiPckgdrlryVQVdpKguXdBf2R4VAKTr6gs1qmeZfqbBFX6__BNPR2RPk_QdWBHQa0uc5UOud11yXVkY1ZY?purpose=inline)

[GitHub - purvasavant92-sys/Global-Electronic-Retailer-Dashboard · GitHub](https://images.openai.com/static-rsc-4/M4XNSmaNuvJgJSYJy5iUyY-s-oqbujmWe9IYW80ut1y0JnxcfDwoMEFrAOT0i_lS2yL3_uDDETRdep8bHs_Foiuu4dN_dydKME7blsM8_dLpkvqeLONojGf3Or-FnCyUgl2oKszzrtfpuwRkKdJw3S6Cku_WMjMzj3TAw-wjAPk?purpose=inline)

10

### **Diccionario de datos**

| Clave          | Campo        | Descripción                      | Tipo     |
| -------------- | ------------ | -------------------------------- | -------- |
| `producto`     | Producto     | Nombre del artículo vendido.     | Texto    |
| `categoria`    | Categoría    | Clasificación del producto.      | Texto    |
| `precio`       | Precio       | Precio unitario en pesos.        | Numérico |
| `cantidad`     | Cantidad     | Unidades vendidas.               | Entero   |
| `costo`        | Costo        | Costo unitario del producto.     | Numérico |
| `calificacion` | Calificación | Valoración de clientes de 1 a 5. | Numérico |
| `mes`          | Mes          | Mes en que se realizó la venta.  | Texto    |

**Fórmulas que utilizaremos:**

\\[ Ingresos = Precio \times Cantidad \\]

\\[ Utilidad = (Precio-Costo)\times Cantidad \\]

## **3. Preparación del proyecto en VS Code**

### **Paso 1. Crear la carpeta**

Crear una carpeta con el nombre:

`30-ejemplos-numpy-pandas-matplotlib-0777`

Abrirla desde Visual Studio Code mediante **Archivo → Abrir carpeta**.

### **Paso 2. Crear la estructura de carpetas**

```
30-ejemplos-numpy-pandas-matplotlib-0777/
│
├── .venv/
│
├── datos/
│   └── ventas.csv
│
├── resultados/
│   ├── ejemplo01.png
│   ├── ejemplo02.png
│   └── ...
│
├── ejemplos/
│   ├── 01_numpy.py
│   ├── 02_pandas.py
│   └── 03_matplotlib.py
│
└── requirements.txt
```

### **Paso 3. Crear el entorno virtual**

Abrir la terminal de VS Code y ejecutar:

```
python -m venv .venv
```

Activar el entorno virtual en Windows:

```
.\.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la ejecución de scripts:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Después, ejecutar nuevamente el comando de activación.

### **Paso 4. Seleccionar el intérprete de Python**

1. Presionar `Ctrl + Shift + P`.
2. Buscar `Python: Select Interpreter`.
3. Seleccionar el intérprete ubicado dentro de `.venv`.

### **Paso 5. Crear el archivo de requerimientos**

Crear `requirements.txt`:

```
numpy
pandas
matplotlib
```

Instalar las librerías:

```
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Verificar:

```
pip list
```

## **4. Crear el diccionario de datos: 7 claves y 8 elementos**

Este será el conjunto de datos principal de los 30 ejemplos.

Crear un archivo llamado `datos_ventas.py` dentro de la carpeta `ejemplos`.

```
    ],    "cantidad": [        5,        12,        8,        20,        10,        15,        25,        6    ],    "costo": [        11000,        6000,        4200,        1000,        3000,        500,        250,        2200    ],    "calificacion": [        4.8,        4.6,        4.5,        4.2,        4.7,        4.1,        4.4,        4.3    ],    "mes": [        "Enero",        "Enero",        "Febrero",        "Febrero",        "Marzo",        "Marzo",        "Abril",        "Abril"    ]}print("Diccionario de datos creado correctamente")print("Cantidad de claves:", len(datos))for clave, valores in datos.items():    print(clave, ":", len(valores), "elementos")
```

### **Explicación paso a paso**

1. `datos = {}` crea un diccionario.
2. Cada nombre entre comillas representa una clave.
3. Cada clave contiene una lista de ocho elementos.
4. Los datos de una misma posición corresponden al mismo producto.
5. `len(datos)` cuenta las claves del diccionario.
6. `datos.items()` permite recorrer las claves y sus listas.
7. `len(valores)` permite comprobar que cada lista contiene ocho elementos.



Comprobación

&#x20;El diccionario contiene 7 claves y 8 elementos por clave, es decir, 56 valores en total.



### **Datos derivados del caso**

Para completar el análisis, calcularemos ingresos y utilidad:

| Producto   | Ingresos     | Utilidad     |
| ---------- | ------------ | ------------ |
| Laptop     | $75,000      | $20,000      |
| Smartphone | $102,000     | $30,000      |
| Tablet     | $49,600      | $16,000      |
| Audífonos  | $36,000      | $16,000      |
| Monitor    | $45,000      | $15,000      |
| Teclado    | $13,500      | $6,000       |
| Mouse      | $11,250      | $5,000       |
| Impresora  | $19,200      | $6,000       |
| **Total**  | **$351,550** | **$114,000** |

# **5. Diez ejemplos con NumPy**

[A Simple Way to Speed Up Your Python Code — Stay Up to Date](https://images.openai.com/static-rsc-4/-Ao0Vrzbxty_5KV3cacJmfJyH-gte7SXELvBSpIOGixmFtYyLaCerBXwFNkcH_TyY5rk2GzCL8vQnnnGE5HQnyapjriOfgqoJ3N-VOyyPkhq1TLjy81dIvC6Qf_oRa0ZBGo8y8vvngQ-CMgcSuyNUpkwuuLYApRRmpKIvWzQELw?purpose=inline)

**NumPy — Numerical Python**

Librería para trabajar con arreglos, matrices, operaciones matemáticas y cálculos estadísticos.

10 ejemplos prácticos.

Primero, crear el archivo `ejemplos/01_numpy.py`.

En este archivo se utilizará el mismo diccionario de datos.

## **Ejemplo 1. Crear un arreglo NumPy con los precios**

**Comando:** `np.array()`

**Objetivo:** Convertir la lista de precios en un arreglo numérico.

```
import numpy as np# Diccionario de datosdatos = {    "precio": [15000, 8500, 6200, 1800,               4500, 900, 450, 3200]}# Crear un arregloprecios = np.array(datos["precio"])print("Precios de los productos:")print(precios)print("Tipo de dato:", type(precios))
```

**Explicación:**

1. Importamos NumPy con el alias `np`.
2. Creamos el diccionario con la clave `precio`.
3. `np.array()` convierte la lista en un arreglo.
4. `print()` muestra los resultados.

**Resultado esperado:**

```
[15000  8500  6200  1800  4500   900   450  3200]
```

## **Ejemplo 2. Calcular el precio promedio**

**Comando:** `np.mean()`

**Objetivo:** Obtener el precio promedio de los ocho productos.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])promedio = np.mean(precios)print("Precio promedio:")print(promedio)
```

**Explicación:**

1. Creamos el arreglo de precios.
2. `np.mean()` calcula la media aritmética.
3. Mostramos el resultado.

**Resultado esperado:**

```
Precio promedio: 5681.25
```

## **Ejemplo 3. Identificar el precio más alto**

**Comando:** `np.max()`

**Objetivo:** Encontrar el producto con el precio más elevado.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])precio_maximo = np.max(precios)print("Precio más alto:", precio_maximo)
```

**Resultado esperado:**

```
Precio más alto: 15000
```

## **Ejemplo 4. Identificar el precio más bajo**

**Comando:** `np.min()`

**Objetivo:** Encontrar el precio mínimo.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])precio_minimo = np.min(precios)print("Precio más bajo:", precio_minimo)
```

**Resultado esperado:**

```
Precio más bajo: 450
```

## **Ejemplo 5. Calcular la suma de las cantidades vendidas**

**Comando:** `np.sum()`

**Objetivo:** Conocer cuántos productos se vendieron en total.

```
import numpy as npcantidades = np.array([    5, 12, 8, 20, 10, 15, 25, 6])total = np.sum(cantidades)print("Unidades vendidas:", total)
```

**Resultado esperado:**

```
Unidades vendidas: 101
```

## **Ejemplo 6. Calcular la mediana de las calificaciones**

**Comando:** `np.median()`

**Objetivo:** Identificar la calificación central.

```
import numpy as npcalificaciones = np.array([    4.8, 4.6, 4.5, 4.2,    4.7, 4.1, 4.4, 4.3])mediana = np.median(calificaciones)print("Mediana de calificaciones:", mediana)
```

**Resultado esperado:**

```
Mediana de calificaciones: 4.45
```

## **Ejemplo 7. Calcular la desviación estándar**

**Comando:** `np.std()`

**Objetivo:** Medir qué tanto varían las calificaciones respecto a su promedio.

```
import numpy as npcalificaciones = np.array([    4.8, 4.6, 4.5, 4.2,    4.7, 4.1, 4.4, 4.3])desviacion = np.std(calificaciones)print("Desviación estándar:", round(desviacion, 2))
```

**Explicación:** Una desviación estándar pequeña indica que las calificaciones están relativamente cerca del promedio.

## **Ejemplo 8. Ordenar los precios**

**Comando:** `np.sort()`

**Objetivo:** Organizar los precios de menor a mayor.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])ordenados = np.sort(precios)print("Precios ordenados:")print(ordenados)
```

**Resultado esperado:**

```
[  450   900  1800  3200  4500  6200  8500 15000]
```

## **Ejemplo 9. Filtrar productos con precio mayor a $5,000**

**Comando:** Filtrado booleano.

**Objetivo:** Encontrar los productos que superan un precio determinado.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])productos = np.array([    "Laptop", "Smartphone", "Tablet",    "Audifonos", "Monitor", "Teclado",    "Mouse", "Impresora"])filtro = precios > 5000print("Productos mayores a $5000:")print(productos[filtro])print("Precios:")print(precios[filtro])
```

**Explicación:**

1. `precios > 5000` genera una lista de valores verdaderos y falsos.
2. `productos[filtro]` selecciona los productos que cumplen la condición.
3. `precios[filtro]` muestra sus precios.

## **Ejemplo 10. Calcular los ingresos de cada producto**

**Comando:** Operaciones vectorizadas.

**Objetivo:** Multiplicar los precios por las cantidades vendidas.

```
import numpy as npprecios = np.array([    15000, 8500, 6200, 1800,    4500, 900, 450, 3200])cantidades = np.array([    5, 12, 8, 20, 10, 15, 25, 6])productos = np.array([    "Laptop", "Smartphone", "Tablet",    "Audifonos", "Monitor", "Teclado",    "Mouse", "Impresora"])ingresos = precios * cantidadesfor producto, ingreso in zip(productos, ingresos):    print(producto, ":", ingreso)print("Ingresos totales:", np.sum(ingresos))
```

**Resultado esperado:** Ingresos totales de $351,550.

# **6. Diez ejemplos con Pandas**

[Python-Pandas ile Temel İşlemler. Merhaba, meraklı ve araştırmaya seven… | by Tuba Akbaş | Medium](https://images.openai.com/static-rsc-4/uKBa-tCAuIRy7lTo7XK2ZlQstppMIZqFSZw3SjBIA4-mLLXqoqA7HTykcFMF67dVxZdk-W8EtVmIwqy5p45DXj9eVW9q9t1ZOHV7UgzgoowNbuozm32chQUwXxAxMTXmHqsDtdSEOBDQDmGWkM71ykZ90ip3Daw058PSMWGnYuM?purpose=inline)

**Pandas — Análisis y manipulación de datos**

Permite trabajar con tablas, archivos CSV, registros y conjuntos de datos.

10 ejemplos prácticos.

Crear el archivo `ejemplos/02_pandas.py`.

En los ejemplos utilizaremos un DataFrame creado a partir del diccionario de ventas.

## **Preparación del DataFrame**

Este código se utiliza al inicio del archivo:

```
import pandas as pd# Diccionario de datosdatos = {    "producto": [        "Laptop", "Smartphone", "Tablet", "Audifonos",        "Monitor", "Teclado", "Mouse", "Impresora"    ],    "categoria": [        "Computo", "Telefonia", "Computo", "Audio",        "Computo", "Accesorios", "Accesorios", "Impresion"    ],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6],    "costo": [11000, 6000, 4200, 1000, 3000, 500, 250, 2200],    "calificacion": [4.8, 4.6, 4.5, 4.2, 4.7, 4.1, 4.4, 4.3],    "mes": [        "Enero", "Enero", "Febrero", "Febrero",        "Marzo", "Marzo", "Abril", "Abril"    ]}# Convertir diccionario en DataFramedf = pd.DataFrame(datos)print(df)
```

**Explicación:**

1. `import pandas as pd`: importa Pandas.
2. `pd.DataFrame(datos)`: transforma el diccionario en una tabla.
3. Cada clave se convierte en una columna.
4. Cada elemento de las listas representa un registro.

## **Ejemplo 11. Mostrar los primeros registros**

**Comando:** `head()`

**Objetivo:** Visualizar los primeros cinco productos.

```
import pandas as pd# Crear DataFramedf = pd.DataFrame({    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6]})# Mostrar primeros cinco registrosprint(df.head())
```

**Explicación:** `head()` muestra cinco filas por defecto. También podemos utilizar `df.head(3)` para mostrar solamente tres.

## **Ejemplo 12. Mostrar los últimos registros**

**Comando:** `tail()`

**Objetivo:** Consultar los últimos productos registrados.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]}df = pd.DataFrame(datos)print(df.tail(3))
```

**Explicación:** `tail(3)` muestra los últimos tres registros.

## **Ejemplo 13. Conocer filas y columnas**

**Comando:** `shape`

**Objetivo:** Identificar las dimensiones del conjunto de datos.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6]}df = pd.DataFrame(datos)print("Dimensiones:", df.shape)print("Filas:", df.shape[0])print("Columnas:", df.shape[1])
```

**Resultado esperado:**

```
Dimensiones: (8, 3)
Filas: 8
Columnas: 3
```

## **Ejemplo 14. Consultar los nombres de las columnas**

**Comando:** `columns`

**Objetivo:** Obtener los nombres de los campos del DataFrame.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6]}df = pd.DataFrame(datos)print("Nombres de columnas:")print(df.columns)
```

**Explicación:** `columns` permite conocer los campos disponibles para realizar consultas.

## **Ejemplo 15. Consultar los tipos de datos**

**Comando:** `dtypes`

**Objetivo:** Identificar si los campos contienen texto, números enteros o decimales.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "calificacion": [4.8, 4.6, 4.5, 4.2, 4.7, 4.1, 4.4, 4.3]}df = pd.DataFrame(datos)print(df.dtypes)
```

**Explicación:**

- `object`: generalmente representa texto.
- `int64`: representa números enteros.
- `float64`: representa números decimales.

## **Ejemplo 16. Obtener estadísticas descriptivas**

**Comando:** `describe()`

**Objetivo:** Obtener información estadística de los precios y cantidades.

```
import pandas as pddatos = {    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6],    "calificacion": [4.8, 4.6, 4.5, 4.2, 4.7, 4.1, 4.4, 4.3]}df = pd.DataFrame(datos)print(df.describe())
```

**Explicación:** El comando calcula cantidad de registros, promedio, desviación estándar, mínimo, máximo y cuartiles de las columnas numéricas.

## **Ejemplo 17. Seleccionar una columna**

**Comando:** `[]`

**Objetivo:** Mostrar solamente los nombres de los productos.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]}df = pd.DataFrame(datos)productos = df["producto"]print(productos)
```

**Explicación:** `df["producto"]` selecciona una sola columna del DataFrame.

## **Ejemplo 18. Filtrar productos por precio**

**Comando:** `loc[]`

**Objetivo:** Encontrar los productos con precio superior a $5,000.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]}df = pd.DataFrame(datos)filtro = df.loc[df["precio"] > 5000]print(filtro)
```

**Explicación:**

1. `df["precio"] > 5000` establece una condición.
2. `loc[]` selecciona las filas que cumplen la condición.
3. `print()` muestra los resultados.

## **Ejemplo 19. Crear una nueva columna de ingresos**

**Comando:** `assign()` y operaciones entre columnas.

**Objetivo:** Calcular los ingresos de cada producto.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "precio": [15000, 8500, 6200, 1800, 4500, 900, 450, 3200],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6]}df = pd.DataFrame(datos)df = df.assign(    ingresos=df["precio"] * df["cantidad"])print(df)
```

**Explicación:**

1. `assign()` permite crear una nueva columna.
2. Multiplicamos el precio por la cantidad.
3. La nueva columna se llama `ingresos`.

## **Ejemplo 20. Agrupar productos por categoría**

**Comando:** `groupby()`

**Objetivo:** Conocer cuántas unidades se vendieron por categoría.

```
import pandas as pddatos = {    "producto": ["Laptop", "Smartphone", "Tablet", "Audifonos",                 "Monitor", "Teclado", "Mouse", "Impresora"],    "categoria": ["Computo", "Telefonia", "Computo", "Audio",                  "Computo", "Accesorios", "Accesorios", "Impresion"],    "cantidad": [5, 12, 8, 20, 10, 15, 25, 6]}df = pd.DataFrame(datos)resultado = df.groupby("categoria")["cantidad"].sum()print("Unidades vendidas por categoría:")print(resultado)
```

**Explicación:**

1. `groupby("categoria")` agrupa los registros por categoría.
2. `["cantidad"]` selecciona las unidades vendidas.
3. `sum()` suma las cantidades de cada grupo.

Resultado esperado

| Categoría  | Unidades |
| ---------- | -------- |
| Accesorios | 40       |
| Audio      | 20       |
| Computo    | 23       |
| Impresion  | 6        |
| Telefonia  | 12       |

# **7. Diez ejemplos con Matplotlib**

[File:Created with Matplotlib-logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/f7SYK49XGCQ5xOP2XJG7ss0N4Us_RnlxM2dBGcQEuKTY_4Pm83gm74cpOhPbtqIQO93Ocfi2Q8Uhkyu8IVVHQNtTxwfszBvg18F_PnOJsptJXfbGg4ANR_YNEJ1E4DY17Nff6ZDhtslLTKGRbkzCDpkCqYdshAf0Xs1ssHqNA8o?purpose=inline)

**Matplotlib — Visualización de datos**

Permite transformar datos numéricos en gráficas para identificar tendencias, diferencias y comportamientos.

10 ejemplos prácticos.

Crear el archivo `ejemplos/03_matplotlib.py`.

En estos ejercicios utilizaremos los mismos datos de ventas para construir diferentes visualizaciones.

## **Preparación de los datos**

```
import matplotlib.pyplot as pltproductos = [    "Laptop", "Smartphone", "Tablet", "Audifonos",    "Monitor", "Teclado", "Mouse", "Impresora"]precios = [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]cantidades = [5, 12, 8, 20, 10, 15, 25, 6]calificaciones = [4.8, 4.6, 4.5, 4.2, 4.7, 4.1, 4.4, 4.3]ingresos = [    precio * cantidad    for precio, cantidad in zip(precios, cantidades)]
```

## **Ejemplo 21. Crear una gráfica de líneas**

**Comando:** `plt.plot()`

**Objetivo:** Mostrar el comportamiento de los precios de los productos.

```
import matplotlib.pyplot as pltproductos = [    "Laptop", "Smartphone", "Tablet", "Audifonos",    "Monitor", "Teclado", "Mouse", "Impresora"]precios = [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]plt.figure(figsize=(10, 5))plt.plot(productos, precios, marker="o")plt.title("Precios de productos")plt.xlabel("Productos")plt.ylabel("Precio en pesos")plt.xticks(rotation=45)plt.grid()plt.tight_layout()plt.show()
```

**Explicación:**

1. `figure()` establece el tamaño de la gráfica.
2. `plot()` crea una gráfica de líneas.
3. `marker="o"` agrega marcadores.
4. `title()` establece el título.
5. `xlabel()` y `ylabel()` nombran los ejes.
6. `show()` presenta la gráfica.

[E-COMMERCE PRODUCT PRICE FLUCTUATION ANALYSIS | by Abhishek Anand Tiwari | Medium](https://images.openai.com/static-rsc-4/jZNN2O04ieKJWXkd2G_tOyhiOTEVOQZEYxhZeRa9emlTjTcTuuVnlsSHiCAvY2J6HiGviDEQjkdzZoKEA0vPw7ZxCO16EXVTL9TXDdPoKv5DGJFvyoc0F3MSacYA_yamt65ookQV_a29bvb5Iu_bGg1MLOXaB-FYWAcKHBloJbE?purpose=inline)

[medium.com](https://medium.com/%40abhishekanandtiwari2006/e-commerce-product-price-fluctuation-analysis-f62dc28619d9?utm_source=chatgpt.com)

## **Ejemplo 22. Crear una gráfica de barras**

**Comando:** `plt.bar()`

**Objetivo:** Comparar las cantidades vendidas por producto.

```
import matplotlib.pyplot as pltproductos = [    "Laptop", "Smartphone", "Tablet", "Audifonos",    "Monitor", "Teclado", "Mouse", "Impresora"]cantidades = [5, 12, 8, 20, 10, 15, 25, 6]plt.figure(figsize=(10, 5))plt.bar(productos, cantidades)plt.title("Unidades vendidas por producto")plt.xlabel("Productos")plt.ylabel("Cantidad vendida")plt.xticks(rotation=45)plt.tight_layout()plt.show()
```

**Explicación:** `bar()` representa cada producto con una barra cuya altura indica las unidades vendidas.

## **Ejemplo 23. Crear una gráfica circular**

**Comando:** `plt.pie()`

**Objetivo:** Representar la proporción de unidades vendidas por producto.

```
import matplotlib.pyplot as pltproductos = [    "Laptop", "Smartphone", "Tablet", "Audifonos",    "Monitor", "Teclado", "Mouse", "Impresora"]cantidades = [5, 12, 8, 20, 10, 15, 25, 6]plt.figure(figsize=(8, 8))plt.pie(    cantidades,    labels=productos,    autopct="%1.1f%%",    startangle=90)plt.title("Distribución de unidades vendidas")plt.show()
```

**Explicación:**

- `labels`: muestra los nombres.
- `autopct`: muestra los porcentajes.
- `startangle`: determina el ángulo inicial.

## **Ejemplo 24. Crear un histograma**

**Comando:** `plt.hist()`

**Objetivo:** Analizar la distribución de los precios.

```
import matplotlib.pyplot as pltprecios = [    15000, 8500, 6200, 1800,    4500, 900, 450, 3200]plt.figure(figsize=(8, 5))plt.hist(precios, bins=5, edgecolor="black")plt.title("Distribución de precios")plt.xlabel("Precio en pesos")plt.ylabel("Frecuencia")plt.show()
```

**Explicación:** `hist()` agrupa los valores en intervalos y permite observar dónde se concentran los precios.

## **Ejemplo 25. Crear un gráfico de dispersión**

**Comando:** `plt.scatter()`

**Objetivo:** Analizar la relación entre el precio y la cantidad vendida.

```
import matplotlib.pyplot as pltprecios = [    15000, 8500, 6200, 1800,    4500, 900, 450, 3200]cantidades = [5, 12, 8, 20, 10, 15, 25, 6]plt.figure(figsize=(8, 5))plt.scatter(precios, cantidades)plt.title("Precio frente a cantidad vendida")plt.xlabel("Precio en pesos")plt.ylabel("Unidades vendidas")plt.grid()plt.show()
```

**Explicación:** `scatter()` representa cada producto como un punto. Permite explorar si existe alguna relación entre el precio y las unidades vendidas.

## **Ejemplo 26. Agregar títulos, etiquetas y cuadrícula**

**Comandos:** `title()`, `xlabel()`, `ylabel()` y `grid()`.

**Objetivo:** Mejorar la presentación de una gráfica.

```
import matplotlib.pyplot as pltproductos = ["Laptop", "Smartphone", "Tablet", "Audifonos"]ingresos = [75000, 102000, 49600, 36000]plt.figure(figsize=(9, 5))plt.bar(productos, ingresos)plt.title("Ingresos de la tienda de tecnología")plt.xlabel("Producto")plt.ylabel("Ingresos en pesos")plt.grid(axis="y", alpha=0.3)plt.show()
```

**Explicación:** Los títulos y etiquetas permiten comprender qué información representa la gráfica sin necesidad de revisar el código.

## **Ejemplo 27. Cambiar el tamaño de la gráfica**

**Comando:** `plt.figure(figsize=())`

**Objetivo:** Crear una gráfica con dimensiones personalizadas.

```
import matplotlib.pyplot as pltproductos = ["Laptop", "Smartphone", "Tablet", "Audifonos"]precios = [15000, 8500, 6200, 1800]plt.figure(figsize=(12, 4))plt.bar(productos, precios)plt.title("Comparación de precios")plt.xlabel("Productos")plt.ylabel("Precio en pesos")plt.show()
```

**Explicación:** `figsize=(12, 4)` establece un ancho de 12 pulgadas y una altura de 4 pulgadas.

## **Ejemplo 28. Agregar etiquetas de valores a las barras**

**Comando:** `plt.text()`

**Objetivo:** Mostrar el valor de cada barra encima de ella.

```
import matplotlib.pyplot as pltproductos = ["Laptop", "Smartphone", "Tablet", "Audifonos"]cantidades = [5, 12, 8, 20]plt.figure(figsize=(9, 5))barras = plt.bar(productos, cantidades)plt.title("Cantidad vendida por producto")plt.xlabel("Producto")plt.ylabel("Unidades")for barra in barras:    altura = barra.get_height()    plt.text(        barra.get_x() + barra.get_width() / 2,        altura,        str(altura),        ha="center",        va="bottom"    )plt.show()
```

**Explicación:**

1. `bar()` crea las barras.
2. `get_height()` obtiene la altura de cada barra.
3. `get_x()` obtiene su posición horizontal.
4. `plt.text()` escribe el valor sobre la barra.

## **Ejemplo 29. Guardar una gráfica como imagen**

**Comando:** `plt.savefig()`

**Objetivo:** Guardar la gráfica en formato PNG para utilizarla en reportes o presentaciones.

```
import matplotlib.pyplot as pltfrom pathlib import Pathproductos = ["Laptop", "Smartphone", "Tablet", "Audifonos"]ingresos = [75000, 102000, 49600, 36000]# Crear carpeta de resultadoscarpeta = Path("resultados")carpeta.mkdir(exist_ok=True)plt.figure(figsize=(9, 5))plt.bar(productos, ingresos)plt.title("Ingresos por producto")plt.xlabel("Productos")plt.ylabel("Ingresos en pesos")plt.tight_layout()# Guardar la imagenplt.savefig(    carpeta / "ejemplo29_ingresos.png",    dpi=300,    bbox_inches="tight")plt.show()print("Grafica guardada correctamente.")
```

**Explicación:**

- `Path()` establece la ruta de resultados.
- `mkdir()` crea la carpeta si no existe.
- `savefig()` guarda la gráfica.
- `dpi=300` establece una resolución adecuada para impresión.

## **Ejemplo 30. Crear dos gráficas en una misma figura**

**Comando:** `plt.subplots()`

**Objetivo:** Comparar los ingresos y las cantidades vendidas de los productos.

```
import matplotlib.pyplot as pltproductos = [    "Laptop", "Smartphone", "Tablet", "Audifonos",    "Monitor", "Teclado", "Mouse", "Impresora"]precios = [15000, 8500, 6200, 1800, 4500, 900, 450, 3200]cantidades = [5, 12, 8, 20, 10, 15, 25, 6]ingresos = [    precio * cantidad    for precio, cantidad in zip(precios, cantidades)]# Crear dos graficasfig, ejes = plt.subplots(1, 2, figsize=(14, 5))# Primera grafica: ingresosejes[0].bar(productos, ingresos)ejes[0].set_title("Ingresos por producto")ejes[0].set_xlabel("Producto")ejes[0].set_ylabel("Ingresos en pesos")ejes[0].tick_params(axis="x", rotation=45)# Segunda grafica: cantidadesejes[1].bar(productos, cantidades)ejes[1].set_title("Unidades vendidas")
```

**Explicación:**

1. `subplots(1, 2)` crea una figura con una fila y dos columnas.
2. `ejes[0]` representa la primera gráfica.
3. `ejes[1]` representa la segunda gráfica.
4. `set_title()` establece el título de cada gráfica.
5. `tick_params()` permite girar las etiquetas del eje horizontal.
6. `tight_layout()` ajusta los espacios.

[TalktoData | Reviews, Pricing & Demos - SoftwareAdvice GB](https://images.openai.com/static-rsc-4/LI2Dyh_NwG44rVMnNqGGWZxwY1yPRIwG8BnzwhygYi2OnU6wd00na9d4131mOSlSNqUC6wrBqnbiYT8AJc9s-7vHIpAUykFPdpjcNhdv9-8NzJ8BevSaqQPn1HyDJhIzXV1Sw0wTag69EjKw-Kj6fQV8QpnqGYFlG5sd3wfuF_k?purpose=inline)

[softwareadvice.co.uk](https://www.softwareadvice.co.uk/software/522915/TalktoData?utm_source=chatgpt.com)

# **8. Tabla general de los 30 comandos**

Esta tabla sirve como guía rápida para que los estudiantes identifiquen qué comando utilizar según la operación que necesiten realizar.

## **NumPy**

| N.º | Comando                  | Utilidad                               |
| --- | ------------------------ | -------------------------------------- |
| 1   | `np.array()`             | Crear arreglos.                        |
| 2   | `np.mean()`              | Calcular promedio.                     |
| 3   | `np.max()`               | Obtener valor máximo.                  |
| 4   | `np.min()`               | Obtener valor mínimo.                  |
| 5   | `np.sum()`               | Sumar elementos.                       |
| 6   | `np.median()`            | Calcular mediana.                      |
| 7   | `np.std()`               | Calcular desviación estándar.          |
| 8   | `np.sort()`              | Ordenar elementos.                     |
| 9   | Filtrado booleano        | Seleccionar valores por condición.     |
| 10  | Operaciones vectorizadas | Operar arreglos elemento por elemento. |

## **Pandas**

| N.º | Comando      | Utilidad                           |
| --- | ------------ | ---------------------------------- |
| 11  | `head()`     | Mostrar primeros registros.        |
| 12  | `tail()`     | Mostrar últimos registros.         |
| 13  | `shape`      | Consultar dimensiones.             |
| 14  | `columns`    | Consultar nombres de columnas.     |
| 15  | `dtypes`     | Consultar tipos de datos.          |
| 16  | `describe()` | Obtener estadísticas descriptivas. |
| 17  | `[]`         | Seleccionar columnas.              |
| 18  | `loc[]`      | Filtrar filas.                     |
| 19  | `assign()`   | Crear columnas.                    |
| 20  | `groupby()`  | Agrupar registros.                 |

## **Matplotlib**

| N.º | Comando                   | Utilidad                             |
| --- | ------------------------- | ------------------------------------ |
| 21  | `plt.plot()`              | Gráfica de líneas.                   |
| 22  | `plt.bar()`               | Gráfica de barras.                   |
| 23  | `plt.pie()`               | Gráfica circular.                    |
| 24  | `plt.hist()`              | Histograma.                          |
| 25  | `plt.scatter()`           | Gráfica de dispersión.               |
| 26  | `plt.title()` y etiquetas | Personalizar la gráfica.             |
| 27  | `plt.figure()`            | Definir dimensiones.                 |
| 28  | `plt.text()`              | Mostrar valores en la gráfica.       |
| 29  | `plt.savefig()`           | Guardar gráficas.                    |
| 30  | `plt.subplots()`          | Crear varias gráficas en una figura. |

# **9. Proyecto integrador: análisis de ventas de tecnología**

**Reto para los estudiantes:** Utilizar las tres librerías para elaborar un pequeño reporte de ventas que permita identificar los productos más vendidos, los que generan mayores ingresos y los que tienen mejor calificación.

### **Actividades**

1. Crear el diccionario con las siete claves y ocho registros.
2. Utilizar NumPy para calcular el promedio, máximo, mínimo y total de las cantidades.
3. Utilizar Pandas para construir un DataFrame y calcular ingresos y utilidades.
4. Agrupar las ventas por categoría.
5. Utilizar Matplotlib para representar los ingresos y las cantidades vendidas.
6. Guardar los resultados en archivos CSV y PNG.
7. Elaborar una conclusión con base en los resultados.

## **Estructura final del proyecto**

**30-ejemplos-numpy-pandas-matplotlib-0777/**

&#x20;.venv/

&#x20;datos/

&#x20;ventas.csv

&#x20;resultados/

&#x20;reporte_ventas.csv

&#x20;grafica_ingresos.png

&#x20;grafica_cantidades.png

&#x20;ejemplos/

&#x20;01_numpy.py

&#x20;02_pandas.py

&#x20;03_matplotlib.py

&#x20;datos_ventas.py

&#x20;requirements.txt

## **10. Evaluación del aprendizaje**

| Evidencia             | Características                                   | Instrumento          |
| --------------------- | ------------------------------------------------- | -------------------- |
| Diccionario de datos  | 7 claves y 8 elementos por clave.                 | Lista de cotejo.     |
| Ejercicios NumPy      | Ejecuta los 10 ejemplos y obtiene resultados.     | Guía de observación. |
| Ejercicios Pandas     | Consulta, filtra y agrupa datos correctamente.    | Lista de cotejo.     |
| Ejercicios Matplotlib | Genera y guarda las 10 visualizaciones.           | Rúbrica.             |
| Proyecto integrador   | Analiza las ventas utilizando las tres librerías. | Rúbrica de proyecto. |

## **11. Preguntas de reflexión**

1. ¿Cuál es la diferencia entre NumPy y Pandas?
2. ¿Por qué es conveniente utilizar un diccionario para almacenar datos?
3. ¿Qué ventajas ofrece un DataFrame?
4. ¿Qué información podemos obtener con `describe()`?
5. ¿Para qué sirve `groupby()`?
6. ¿Qué diferencia existe entre una gráfica de barras y un histograma?
7. ¿Cómo podemos identificar los productos que generan mayores ingresos?
8. ¿Por qué es importante visualizar los datos antes de tomar decisiones?
9. ¿Qué librería utilizarías para analizar miles de registros numéricos?
10. ¿Cómo pueden utilizarse estas librerías para preparar datos destinados a un modelo de Machine Learning?

## **12. Documentación oficial para continuar aprendiendo**

[Numpy](https://images.openai.com/static-rsc-4/zdzx7_y-Z8sskP7qPF-Yj10qSs2_j6UExyexgTZgUQaHzC3Ke_FY278pZ-UzZI9PmW6GVwnI-bVBnXWYXfIdaY6xVFq9GtyVCP9IvhNviAh_MN7q0DU3IEQ4Qb2ekJ1HNnSW9_I137wgRb5gMhFtemTzQrchty5GKqiJ4vM93ko?purpose=inline)

**NumPy**

Arreglos, matrices y operaciones matemáticas.

[Consultar documentación](https://numpy.org/doc/stable/?utm_source=chatgpt.com)

[Ler arquivo com pandas](https://images.openai.com/static-rsc-4/6FClhKHPHOLwnDmLLJCnKX1nU9YNJvHUvCEwIBTJ0gB4gLOYDC3SKZcU19FW4r_bS0QUh8c9n-ggsZcEpoEJu1EBgldDAAeR4vSclchVVHs7_LD5nczN48qBKjK1qhxLR440xe30BzGLeflJpFeoHfV86ZtOT3AZ_ufY6nJPPxY?purpose=inline)

**Pandas**

Tablas, DataFrames y análisis de datos.

[Consultar documentación](https://pandas.pydata.org/docs/?utm_source=chatgpt.com)

[GitHub - matplotlib/matplotlib: matplotlib: plotting with Python · GitHub](https://images.openai.com/static-rsc-4/1HSLmrLqpEpntVV410_tcO0DrhJOT8J_andCKCfsLpidxR9kbSClulRSLZ53dLwE66zKOBqWF7biMmYeZJFOAzooT_7zEUcpsozxNCqC5EfYIOHRNLv8vE2IGvVI4utw87pfE4dAqwuJZklwSi-NUBKtIgh6RDbQ1YMn4AzgFgI?purpose=inline)

**Matplotlib**

Gráficas y visualización de datos.

[Consultar documentación](https://matplotlib.org/stable/?utm_source=chatgpt.com)

**Conclusión didáctica:** NumPy permite calcular, Pandas permite organizar y analizar, y Matplotlib permite visualizar. Las tres librerías forman una base fundamental para trabajar con datos y posteriormente desarrollar proyectos de Machine Learning e Inteligencia Artificial.

*Recomendación para impartir la práctica:* desarrollar primero el diccionario de datos con todo el grupo, después realizar los 10 ejercicios de cada librería de manera demostrativa y guiada, y finalmente solicitar que cada estudiante modifique el conjunto de datos para investigar un caso diferente.
