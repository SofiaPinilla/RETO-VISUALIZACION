# RETO DE VISUALIZACIÓN DE DATOS

Trabajad en vuestro grupo utilizando Google Colab, Pandas y Matplotlib. Cada grupo resolverá únicamente el reto asignado. Todos los CSV contienen datos ficticios preparados para esta actividad.

## Instrucciones

- Cargad vuestro CSV con `pd.read_csv()` y revisad los datos con `head()`.
- Dibujad el gráfico indicado con título y nombres de los ejes.
- Responded las cuatro preguntas en una celda de texto de Colab.
- Explicad el gráfico y las conclusiones al resto de la clase en 2 minutos.

Tiempo recomendado: 15 minutos de trabajo y 2 minutos de exposición por grupo.

Para cargar el CSV, subidlo al panel de archivos de Colab y ejecutad:

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("nombre_del_archivo.csv")
df.head()
```

## Grupos

| Grupo | Integrantes | Gráfico |
| --- | --- | --- |
| 1 | Marcos Berna Canovas, Alba Dubón Llamas, Carlos Garranzo Acosta | Líneas |
| 2 | Alberto Blasco Sala, Carlos Candela Giner, María Fernanda Pico Duque | Barras |
| 3 | Francisco Caballer Gutierrez, Joaquin Caselles Gaya, Pilar Elisa Pitarch Navarro | Histograma |
| 4 | Jorge Cebolla Carrió, Martina Leandra Erazo Tapia, Josep Martínez Boix | Dispersión |
| 5 | Iker Fernandez Mendez, Carla López Soriano, Arturo González Dolz | Boxplot |
| 6 | Jorge Maksim González Lledó, Sergio Mancebo Campos, Neus Sanmartín Frontera | Líneas |
| 7 | Jose Landete Ferrer, Carlota Monleón Férriz, César Renart Olivert | Barras |
| 8 | Sergio Martí Montes, Carla Morales Domínguez, María Sarrió Sánchez | Histograma |
| 9 | Carlota Sanjosé Escudero, Victor Tikhomirov Lemekha | Dispersión |

## Grupo 1. Las ventas de una tienda

Una tienda quiere conocer la evolución de sus ventas.

**Datos:** [`ventas_mensuales.csv`](datos/ventas_mensuales.csv) · Columnas: `mes`, `ventas`.

**Gráfico:** Representa las ventas de cada mes con `plt.plot()`.

1. ¿En qué mes se vende más?
2. ¿En qué mes se vende menos?
3. ¿Entre qué meses disminuyen las ventas?
4. ¿Cuál es la tendencia general?

## Grupo 2. Los productos más vendidos

Una tienda quiere decidir qué productos reponer.

**Datos:** [`productos.csv`](datos/productos.csv) · Columnas: `producto`, `unidades`.

**Gráfico:** Representa las unidades vendidas por producto con `plt.bar()`.

1. ¿Qué producto se vende más?
2. ¿Cuál se vende menos?
3. ¿Cuántas unidades de diferencia hay entre ambos?
4. ¿Qué producto recomendaríais reponer primero según las ventas?

## Grupo 3. Las notas de un examen

Un profesor quiere saber cómo se distribuyen las notas.

**Datos:** [`notas.csv`](datos/notas.csv) · Columnas: `nota`.

**Gráfico:** Dibuja un histograma con `plt.hist()` usando `bins=5` y `range=(0, 10)`.

1. ¿En qué intervalo se concentran más notas?
2. ¿Cuántos alumnos hay en ese intervalo?
3. ¿Cuántos tienen una nota inferior a 4?
4. ¿Qué nos dice el gráfico sobre las notas en general?

## Grupo 4. Horas de estudio y notas

Un profesor quiere comprobar si estudiar más horas se relaciona con mejores notas.

**Datos:** [`estudio.csv`](datos/estudio.csv) · Columnas: `horas`, `nota`.

**Gráfico:** Representa las horas y las notas con `plt.scatter()`.

1. ¿Qué representa cada punto?
2. ¿Qué nota obtiene quien estudia 8 horas?
3. ¿Se observa una relación positiva o negativa?
4. ¿Podemos asegurar que estudiar más es la única causa de una nota alta?

## Grupo 5. El precio del alquiler

Una inmobiliaria quiere comparar alquileres de pisos de 2 y 3 habitaciones.

**Datos:** [`pisos.csv`](datos/pisos.csv) · Columnas: `habitaciones`, `precio`.

**Gráfico:** Filtra por habitaciones y representa ambos grupos con `plt.boxplot()`.

Pista: `df[df["habitaciones"] == 2]["precio"]` selecciona los precios de los pisos de dos habitaciones. Repite con tres habitaciones. Utiliza `tick_labels` para nombrar las cajas.

1. ¿Qué tipo de piso tiene un precio mediano más alto?
2. ¿En cuál hay mayor diferencia entre los precios centrales, o es igual?
3. ¿Entre qué precios se encuentra el 50 % central de cada grupo?
4. ¿Hay algún precio atípico?

## Grupo 6. El tráfico de una aplicación

Una aplicación quiere saber cuándo recibe más usuarios.

**Datos:** [`usuarios.csv`](datos/usuarios.csv) · Columnas: `dia`, `usuarios`.

**Gráfico:** Representa los usuarios por día con `plt.plot()`.

1. ¿Qué día hay más usuarios?
2. ¿Qué día hay menos?
3. ¿Entre qué días se produce la mayor subida?
4. ¿Qué ocurre con los usuarios durante el fin de semana?

## Grupo 7. El transporte al máster

Un centro educativo quiere conocer cómo llegan sus alumnos.

**Datos:** [`transporte.csv`](datos/transporte.csv) · Columnas: `transporte`, `alumnos`.

**Gráfico:** Representa el número de alumnos por transporte con `plt.bar()`.

1. ¿Cuál es el transporte más utilizado?
2. ¿Cuál es el menos utilizado?
3. ¿Cuántos alumnos llegan en metro o autobús en total?
4. ¿Cuántos alumnos participaron en total?

## Grupo 8. Los tiempos de entrega

Un restaurante quiere conocer cuánto tardan sus pedidos en llegar.

**Datos:** [`entregas.csv`](datos/entregas.csv) · Columnas: `minutos`.

**Gráfico:** Dibuja un histograma con `plt.hist()` usando `bins=5` y `range=(0, 50)`.

1. ¿En qué intervalo se concentran más entregas?
2. ¿Cuántas entregas tardan menos de 20 minutos?
3. ¿Cuántas tardan 40 minutos o más?
4. ¿Qué rango de tiempo es el más habitual?

## Grupo 9. Publicidad y ventas

Una empresa quiere explorar la relación entre inversión publicitaria y ventas.

**Datos:** [`publicidad.csv`](datos/publicidad.csv) · Columnas: `inversion`, `ventas`.

**Gráfico:** Representa la inversión y las ventas con `plt.scatter()`.

1. ¿Qué representa cada punto?
2. ¿Cuántas ventas se obtienen con 400 € de inversión?
3. ¿Qué tendencia general observas?
4. ¿Siempre aumentan las ventas cuando aumenta la inversión?

## Entrega

Un cuaderno de Colab por grupo con el código, el gráfico y las cuatro respuestas. Todos los integrantes deben participar en la explicación.
