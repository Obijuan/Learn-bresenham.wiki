# LOG

Notas en sucio sobre el Algoritmo de Bresenham para dibujar líneas rectas a partir de pixeles aislados. Me interesa este tema para hacer, en el futuro, implementaciones hardware de renderizado de líneas, en pantallas de baja resolución, como matrices de LEDs

# 2025-08-31

En la wikipedia en inglés hay un artículo que está muy bien sobre el algoritmo de Bresenham: https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm

Es en el que me voy a basar para ir aprendiendo 

Aunque en las pantallas el origen está en la esquina superior izquierda, yo voy a suponer que está en la parte inferior izquierda, igual que el que usamos en matemáticas. Así me resulta más fácil

Voy a empezar dibujando algunos ejemplos

Esta es una línea que va desde el pixe 1,1 al 11,6:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img01-linea-pixels.svg)  

Cuando hablamos de la coordenada de un pixel nos refereimos a la de su **centro**, y siempre será un número entero. El pixel (0,0) es el situado en el origien. PERO, si lo representamos matemáticamente, su centro está en realidad en (0.5, 0.5)

Por simplicidad empezaremos primero con las líneas situadas en el **primer cuadrante** y con pendientes menores a 1. El caso de pendiente 1 es el de 45 grados, en el que todos los píxeles están en una diagonal perfecta

Este es otro ejemplo de línea que va desde el punto inicial (0,1) hasta el (6,4)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img02-linea-pixels.svg)  


Para simplificar más empezaremos dibujando sólo líneas que parten del origen

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img03-linea-pixels-origen.svg)  

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img04-linea-pixels-origen.svg)  

Estas son las 2 líneas mínimas que podemos construir. Las usaremos para hacer pruebas y entender mejor el algoritmo

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img05-linea-pixels-min.svg)  

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img06-linea-pixels-min.svg)  

## Principios matemáticos

Supongamos que tenemos una recta que parte del origen (0,0) hacia un punto final genérico $(x_f, y_f)$. Es una recta del primer cuadrante, que tiene una pendiente menor a 1 (ángulo menor de 45 grados). Las coordenadas xf,yf son las típicas coordenadas matemáticas usadas para referencia un punto del plano. ¡NO se refiere a píxeles!

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img07-math-recta.svg)  

Por ejemplo, el pixel (0,0) en realidad tiene su origen en las coordenadas matemáticas (0.5, 0.5)

La recta tiene una propiedad llamada **pendiente**. Se define como el incremento de la altura partido por el incremento de la anchura. Pero como estamos trabajando con rectas que parten del origen, los incrementos los podemos sustituir directamente por el punto final:

$$m=\frac{∆y}{∆x}=\frac{y_f}{x_f}$$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img08-math-recta.svg)  

La ecuación de la recta que parte del origen y llega hasta el punto xf, yf es la siguiente:

$$y=\frac{yf}{xf}x$$

Ponemos esta ecuación de manera implícita

$$x_f.y-y_f.x=0$$

Definimos una función $F(x,y): \mathbb{R}^2 \to \mathbb{R}$. Con ella podemos determinar si cualquier punto (x,y) del plano **pertenece** o no a la recta:

$$F(x,y)=x_f.y-y_f.x$$

Pero NO sólo eso... Según el valor y el signo de F(x,y), podemos saber si el punto está **por encima** de la línea, pertenece a la línea o está por debajo de ella

* F(x,y) < 0: El punto (x,y) está por debajo de la recta
* F(x,y) = 0: El punto (x,y) está exactamente sobre la recta
* F(x,y) > 0: El punto (x,y) está por encima de la recta

El plano xy queda dividido en estas tres regiones. Dos de ellas son superficies. La tercera es la línea (la frontera entre ambas)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img09-math-recta.svg)  

Vamos a verlo con un ejemplo numérico. Definimos la recta que parte del origen al punto final (xf,yf)=(6,3)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img10-math-ej.svg)  

La ecuación es  $y=\frac{3}{6}x = \frac{1}{2}x$

La pasamos a implícita: $F(x,y)=2y-x$

Evaluamos 3 puntos:

* F(4,1) = 2 - 4 = -2 < 0
* F(4,2) = 4 - 4 = 0
* F(4,3) = 6 - 4 = 2 > 0

La función F(x,y) tiene además otra propiedad: Nos indica la "distancia" vertical entre el punto a evaluar y la línea. Una distancia "negativa" significa que el punto está por debajo.  Esto nos permite comparar dos puntos y decidir cuál es el más cercano a la línea

## La esencia del algoritmo

Este es el escenario de prueba. Por un lado tenemos la pantalla con sus píxeles discretos. La coordenada de cada pixel se refiere a su centro  
Superpuesto a la pantalla ponemos nuestro sistema de referencia, que tiene el origen sobre el centro del pixel 0,0. Este es el sistema de referencia que usamos para evaluar la función F(x,y) y hacer nuestros cálculos

Lo que tenemos que determinar es dado un punto del sistema matemático (x,y), si encendemos o no el pixel que lo contiene

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img11-esencia.svg)  


Vamos a ver esto con más detalle

El primer pixel está en el origen (0,0). Ahora pasamos a la siguiente columna: $x_1$. En esa columna SÓLO puede haber un pixel encendido. Bien el que está en $y_1=0$ (inferior) o bien el que está en $y_1=1$ (superior)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img12-esencia.svg)  

¿Cómo calcular cuál de ellos activar? Hay que calcularlo a partir de la **línea a dibujar**, cuya función de distancia F(x,y) conocemos

El criterio para decidir es utilizar el **punto central que separa el pixel superior del inferior** en la columna $x_1=1$

Este punto lo denominamos **punto de decisión** y geométricamente se encuentra en la posición $(x_1, \frac{1}{2})$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img13-esencia.svg)  

Aplicamos la función de distancia F(x,y) al punto de decisión. Es decir, calculamos $F(x_1, \frac{1}{2})$. Esto nos permite conocer si este punto está por **encima** de la línea o **por debajo**

El criterio para saber el valor del pixel $y_1$, lo obtenemos mediante esta **regla de decisión**:

* Si $F(x_1, \frac{1}{2})>0$, el punto de decisión está por encima de la línea. Esto significa que la línea está **por debajo** de este punto. Por tanto activamos el **pixel inferior**:  $y_1=0$
* Si $F(x_1, \frac{1}{2})<0$, el punto de decisión está por debajo de la línea. Esto significa que la línea está **por encima** de este punto. Por tanto activamos el **pixel superior**:  $y_1=1$

En esta figura se muestran los dos casos, con dos líneas distantas. En la primera línea, el punto de decisión está por encima, por lo que se activa el pixel inferior. En el segundo caso ocurre lo contrario. La línea está por encima del punto de decisión, por tanto se activa el pixel superior

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img14-esencia.svg)  

## Ejemplo 1

Vamos a hacer un ejemplo muy sencillo. Queremos dibujar la línea que termina en (3,1). Este es el resultado final:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img15-Ej1.svg)  

Vamos a ir viendo paso a paso cómo se realiza el algoritmo

### Paso 0

Los valores de $x_i$ los conocemos. Partimos de la columna $x_0$ (x=0), y nos vamos moviendo hacia las columnas de la derecha: $x_1$, $sx_2$ y $x_3$.  Es decir, vamos desde el origen hasta la coordenada x del punto final, que en este ejemplo es $x_f = x_3 = 3$

El primer punto lo conocemos: el origen. Por tanto sabemos que:

* $x_0=0$
* $y_0=0$

Este punto lo dibujamos: plot(x0, y0)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img16-Ej1-paso0.svg)  

El pixel a encender está en la columna siguiente: $x_1$

* $x_1=1$

Hay que determinar si el pixel que se activa es (x1, y0) (pixel inferior) o (x1, y0 + 1) (pixel superior)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img17-Ej1-paso0-2.svg)  

Calculamos el punto de decisión

* Punto decisión: $(x_1, \frac{1}{2})$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img18-Ej1-paso0-3.svg)  

* Calculamos la distancia: $F(x_1, \frac{1}{2}) = F(1, \frac{1}{2}) = -1 + \frac{3}{2} = \frac{1}{2}$. Como es **mayor a cero** sabemos que el siguiente pixel es inferior, por lo tanto $y_1=0$

### Paso 1

Pasamos a la siguiente columna. Conocemos el pixel de esta columna:

* $x_1=1$
* $y_1=0$

Lo Dibujamos: plot(x1,y1)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img19-Ej1-paso1-1.svg)  

El pixel a encender está en la columna siguiente: $x_2$

* $x_2=2$

El nuevo punto de decisión es $(x_2, y_1 + \frac{1}{2})$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img19-Ej1-paso1-2.svg)  

Calculamos su distancia:

* $F(x_2, y_1 + \frac{1}{2}) = -2 + \frac{3}{2} = \frac{-1}{2} < 0$. Por tanto elegimos el pixel superior, por lo que tenemos que $y_2=1$

### Paso 2

Pasamos a la siguiente columna. Conocemos el pixel de esta columna:

* $x_2=2$
* $y_2=1$

Lo Dibujamos: plot(x2,y2)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img20-Ej1-paso2-1.svg)  

Como ya sólo queda el último punto, sabemos que es el (3,1) y no hace falta hacer cálculos.. no obstante repetimos el procedimiento para fijar las ideas

El pixel a encender está en la columna siguiente: $x_3$

* $x_3=3$

El nuevo punto de decisión es ahora: $(x_3, y_2 + \frac{1}{2}) = (x_3, 1 + \frac{1}{2}) = (x_3, \frac{3}{2})$  

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img20-Ej1-paso2-2.svg)  

Calculamos su distancia:

* $F(x_3,\frac{3}{2}) = -3 + \frac{9}{2} = \frac{3}{2} > 0$. Como es **mayor a cero** sabemos que el siguiente pixel es el inferior, por lo tanto $y_3=1$

### Paso 3

* $x_3=3$
* $y_3=1$

Lo Dibujamos: plot(x3,y3)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img20-Ej1-paso3-1.svg)  

Como $x_3$ es el **punto final**, hemos terminado

## Implementación del ejemplo 1

Este es el primer ejemplo de prueba. Se implementa la ecuación $y=\frac{1}{3}x$ para dibujar la recta que termina en (3,1)

Se utiliza la biblioteca de python [Pillow](https://pillow.readthedocs.io/en/stable/)

Este es el programa:

* **Fichero**: 2025-08-31-Ej04.py


```python
from PIL import Image, ImageDraw

# -------------------------------------------------
# --- Implementación del algoritmo de Bresenham
# --- para dibujar la línea que termina en (3,1)
# -------------------------------------------------


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# - Se usa la recta y = 1/3 * x
# ----------------------------------------------------
def draw_line(draw, xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for k in range(xf):
        print(f"\n* Paso {k}")

        # -- Posicion x actual
        x = k

        print(f"- Pixel actual x={x}, y={y}")

        # -- Dibujar pixel actual
        draw.point((x, y))

        # -- Obtener punto de decision
        xd, yd = x + 1, y + 1/2
        print(f"- Punto de decision: xd={xd}, y={yd}")

        # -- Calcular distancia
        # -- F(x,y) = 3*y - x
        D = 3*yd - xd
        print(f"- Distancia: D={D}")

        # -- Determinar el valor de la y del siguiente pixel
        if D < 0:
            # -- Punto debajo de la linea (linea encima)
            # -- Incrementamos la y en 1
            y = y + 1

    # -- Dibujar el punto final
    draw.point((xf, yf))


# ------------- Contantes
# -- Tamaño de la pantalla en pixeles
SCREEN_SIZE = (5, 5)

# --- Crear una imagen nueva de tipo binario
# --- Solo tiene pixeles blancos y negros
imagen = Image.new('1', SCREEN_SIZE, 'white')

# -- Crear el lapiz. Es el objeto que se usa
# -- para dibujar en la imagen
lapiz = ImageDraw.Draw(imagen)

# -- Dibujar la linea
draw_line(lapiz, 3, 1)

# -- Hacer un flip vertical, para mostrar la imagen
# -- con la orientación de los ejes típica en matemáticas
imagen = imagen.transpose(Image.FLIP_TOP_BOTTOM)

# --- Guardar y mostrar la imagen ---
imagen.save('test.png')
```

El programa genera el fichero **test.png**, de 5x5 pixeles, con la línea (3,1) dibujada

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img21-test.png)  

Claro, es una imagen extremadamente pequeña. Aquí está aumentada:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img22-test.png)  

¡Funciona perfectamente!

Esta es la salida en la consola tras su ejecucion:

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-08-31-Ej04.py

* Paso 0
- Pixel actual x=0, y=0
- Punto de decision: xd=1, y=0.5
- Distancia: D=0.5

* Paso 1
- Pixel actual x=1, y=0
- Punto de decision: xd=2, y=0.5
- Distancia: D=-0.5

* Paso 2
- Pixel actual x=2, y=1
- Punto de decision: xd=3, y=1.5
- Distancia: D=1.5
```

Estoy desarrollando con el vscode. Tengo abierta la imagen en un panel del propio vscode, y he hecho zoom. Al apretar el botón de play para ejecutar el programa python se genera el nuevo archivo que sobreescribe al anterior y se actualiza automáticamente en el visual. ¡Es muy cómodo!

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img23-vscode.png)  

## Ejemplo 2

En este ejemplo se dibuja la línea (4,1) utilizando la ecuación genérica

* **Fichero**: 2025-08-31-Ej05.py

```python
from PIL import Image, ImageDraw

# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(draw, xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for k in range(xf):
        print(f"\n* Paso {k}")

        # -- Posicion x actual
        x = k

        print(f"- Pixel actual x={x}, y={y}")

        # -- Dibujar pixel actual
        draw.point((x, y))

        # -- Obtener punto de decision
        xd, yd = x + 1, y + 1/2
        print(f"- Punto de decision: xd={xd}, y={yd}")

        # -- Calcular distancia
        # -- F(x,y) = xf * y - yf * x
        D = xf*yd - yf*xd
        print(f"- Distancia: D={D}")

        # -- Determinar el valor de la y del siguiente pixel
        if D < 0:
            # -- Punto debajo de la linea (linea encima)
            # -- Incrementamos la y en 1
            y = y + 1

    # -- Dibujar el punto final
    draw.point((xf, yf))


# ------------- Contantes
# -- Tamaño de la pantalla en pixeles
SCREEN_SIZE = (6, 5)

# --- Crear una imagen nueva de tipo binario
# --- Solo tiene pixeles blancos y negros
imagen = Image.new('1', SCREEN_SIZE, 'white')

# -- Crear el lapiz. Es el objeto que se usa
# -- para dibujar en la imagen
lapiz = ImageDraw.Draw(imagen)

# -- Dibujar la linea
draw_line(lapiz, 4, 1)

# -- Hacer un flip vertical, para mostrar la imagen
# -- con la orientación de los ejes típica en matemáticas
imagen = imagen.transpose(Image.FLIP_TOP_BOTTOM)

# --- Guardar y mostrar la imagen ---
imagen.save('test.png')
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img24-test.png)  

Y esta su salida en consola:

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-08-31-Ej05.py

* Paso 0
- Pixel actual x=0, y=0
- Punto de decision: xd=1, y=0.5
- Distancia: D=1.0

* Paso 1
- Pixel actual x=1, y=0
- Punto de decision: xd=2, y=0.5
- Distancia: D=0.0

* Paso 2
- Pixel actual x=2, y=0
- Punto de decision: xd=3, y=0.5
- Distancia: D=-1.0

* Paso 3
- Pixel actual x=3, y=1
- Punto de decision: xd=4, y=1.5
- Distancia: D=2.0
```

Aquí hay más pruebas. Parece que el algoritmo funciona bastante bien

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-08-31-Img25-test.svg)  

# 2025-09-1

## Aritmetica entera

Si nos fijamos en la salida en consola del ejemplo anterior, vemos que aparecen números con decimales en los valores de la distancia  
El algoritmo se puede implementar de manera que solo se use aritmetica entera, y no sean necesarios números en punto flotante

Partimos de la función de distancia, que proviene de la ecuación de la recta:

$$F(x,y)=x_f.y-y_f.x$$

Sea i el paso actual del algoritmo, empezando por i=0. El punto de decisión tiene esta expresión:

$$pd_i = (x_i + 1, y_i + \frac{1}{2})$$

Calculamos su distancia:

$$F(pd_i) = F(x_i + 1, y_i + \frac{1}{2}) = x_f.(y_i + \frac{1}{2}) - y_f.(x_i + 1)$$

Esta expresión hay que evaluarla en todos los pasos del algoritmo. Vemos que tiene el término $\frac{1}{2}$, que es un número no entero

Por la naturaleza del algoritmo, lo único que nos interesa de el **signo** de esta expresión, que es el que usamos para obtener la siguiente posición y. Si tiene un valor negativo, la recta está por debajo y por tanto incrementamos y

Dado que **sólo interesa el signo**, podemos **multiplicar esta expresión por 2**, y así eliminamos el término $\frac{1}{2}$.  Esta nueva función distancia la denotamos por $D_i$:

$$D_i = 2.F(pd_i) = 2.x_f.(y_i + \frac{1}{2}) - 2.y_f.(x_i+1)) = x_f.(2y_i + 1) - 2y_f.(x_i+1))$$

¡Ahora todos los cálculos son enteros!

## Ejemplo 3

Este ejemplo es igual al 2, pero empleando la nueva ecuacion:

* **Fichero**: 2025-09-01-Ej01-int.py

```python
from PIL import Image, ImageDraw

# -----------------------------------------------------
# -- Algoritmo de bresenham implementado solo con
# -- aritmetica entera
# -- NO optimizado
# -----------------------------------------------------


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(draw, xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for k in range(xf):
        print()
        print(f"🟢 Paso {k}:")

        # -- Posicion x actual
        x = k

        print(f"- Punto ({x}, {y})")

        # -- Dibujar pixel actual
        draw.point((x, y))

        # -- Calcular distancia
        # -- D = xf.(2y + 1 ) − 2yf.(xi + 1)
        D = xf * (2*y + 1) - 2*yf*(x + 1)
        print(f"- Distancia: D={D}")

        # -- Determinar el valor de la y del siguiente pixel
        if D < 0:
            # -- Punto debajo de la linea (linea encima)
            # -- Incrementamos la y en 1
            y = y + 1

    # -- Dibujar el punto final
    print()
    print(f"🟢 Paso {xf} (FINAL):")
    print(f"- Punto ({xf}, {yf})")
    draw.point((xf, yf))
    print()


# ------------- Contantes
# -- Tamaño de la pantalla en pixeles
SCREEN_SIZE = (6, 6)

# --- Crear una imagen nueva de tipo binario
# --- Solo tiene pixeles blancos y negros
imagen = Image.new('1', SCREEN_SIZE, 'white')

# -- Crear el lapiz. Es el objeto que se usa
# -- para dibujar en la imagen
lapiz = ImageDraw.Draw(imagen)

# -- Dibujar la linea
draw_line(lapiz, 5, 5)

# -- Hacer un flip vertical, para mostrar la imagen
# -- con la orientación de los ejes típica en matemáticas
imagen = imagen.transpose(Image.FLIP_TOP_BOTTOM)

# --- Guardar y mostrar la imagen ---
imagen.save('test.png')
```

El funcionamieto es exactamente igual que el anterior, pero sin usar números flotantes. Esta es la salida del programa cuando se ejecuta para construir la línea (3,1). Observamos que SOLO hay números enteros

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-09-01-Ej01-int.py

🟢 Paso 0:
- Punto (0, 0)
- Distancia: D=1

🟢 Paso 1:
- Punto (1, 0)
- Distancia: D=-1

🟢 Paso 2:
- Punto (2, 1)
- Distancia: D=3

🟢 Paso 3 (FINAL):
- Punto (3, 1)
```

## Bresenhan y rasterizadores

El algoritmo que tenemos implementado hasta ahora es MUY INTERESANTE. Dado cualquier punto del plano xy, sabemos decidir si el pixel correspondiente se debe encender o no

Basta con evaluar la función D(x,y) en el punto actual y obtener su signo. Si es negativo NO se enciende, pero si es positivo lo encendemos

Esto permite generar las rectas directamente escaneando una memoria, punto a punto, y almacenando su valor correspondiente (pixel on/off). Y esto por tanto permite implementarlo en rásteres hardware. El ráster en cada momento selecciona un pixel. Sólo hay que calcular la función D(x,y) en ese punto, detectar el signo y activar el pixel o no

De esta manera, en hardware, cada recta es un bloque independiente. Permite dibujar a unas velocidades altísimas, a costa de consumir hardware

Voy a programar algunos ejemplos en python en la consola, para hacer pruebas y comprobar que esto funciona

## Ejemplo 4: pantalla 2x2 en consola

Lo primero es probar el algoritmo actual pero en la consola. Así se simplifica todo más. Vamos con la pantalla más pequeña posible: una de 2x2. Solo hay 2 líneas que podemos dibujar: la horizontal y la diagonal. Ambas tienen longitud 2

En realidad, para estes caso no hace falta utilizar el algoritmo puesto que solo hay que pintar el punto inicial (origen) y el final. Pero usaremos el algoritmo para comprobar que todo está ok

* **Fichero**: 2025-09-01-Ej02-console.py

```bash
# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño
# -- fijo de 2x2
mem = [
    [' ', ' '],
    [' ', ' ']
]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print(' ┌──┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{1-y}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print(' └──┘')
    print('  01')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '*'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = ' '


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for x in range(xf):

        # -- Dibujar pixel actual
        plot(x, y)

        # -- Calcular distancia del siguiente pixel a la linea
        D = xf * (2*y + 1) - 2*yf*(x + 1)

        # -- Si pixel debajo de la linea, incrementar y
        if D < 0:
            y = y + 1

    # -- Dibujar el punto final
    plot(xf, yf)


# -----------
# -- MAIN
# -----------

clear()
draw_line(1, 0)
mem_refresh()

clear()
draw_line(1, 1)
mem_refresh()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-09-01-Ej02-console.py

 ┌──┐
1│  │
0│**│
 └──┘
  01


 ┌──┐
1│ *│
0│* │
 └──┘
  01
```

En realidad en la terminal se ve mejor, pero en la wiki se introducen espacias entre lineas por lo que la caja que representa la pantalla se ve cortada. En la consola sale así:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img01-console-mem-2x2.png)  

## Ejemplo 5: pantalla 3x3 en consola

Para seguir evaluando el algoritmo y mostrar el resultado en consola, vamos a probar con el siguiente tamaño de pantalla: 3x3. Ahora ya sí que el algoritmo tiene que entrar en acción y podemos comprobar así su funcionamiento

* **Fichero**: 2025-09-01-Ej03-console-3x3

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 3
SIZE_Y = 3

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print(' ┌' + '─' * (SIZE_X-1) + '─┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-y}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print(' └' + '─' * (SIZE_X-1) + '─┘')

    # -- Obtener la lista de coordenadas x
    cords_x = [str(i) for i in range(SIZE_X)]

    # -- convertirla a cadena
    cords_x = ''.join(cords_x)
    print('  ' + cords_x)
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '*'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = ' '


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for x in range(xf):

        # -- Dibujar pixel actual
        plot(x, y)

        # -- Calcular distancia del siguiente pixel a la linea
        D = xf * (2*y + 1) - 2*yf*(x + 1)

        # -- Si pixel debajo de la linea, incrementar y
        if D < 0:
            y = y + 1

    # -- Dibujar el punto final
    plot(xf, yf)


# -----------
# -- MAIN
# -----------

clear()
draw_line(2, 0)
mem_refresh()

clear()
draw_line(2, 1)
mem_refresh()

clear()
draw_line(2, 2)
mem_refresh()
```

* Resultado:

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-09-01-Ej03-console-3x3.py

 ┌───┐
3│   │
2│   │
1│***│
 └───┘
  012


 ┌───┐
3│   │
2│  *│
1│** │
 └───┘
  012


 ┌───┐
3│  *│
2│ * │
1│*  │
 └───┘
  012
```

El algoritmo funciona. También se han probado los casos anteriores, que funcionan con esta nueva memoria

Se ha aprovechado para hacer la memoria parametrica, así es más fácil crear pantallas de otros tamaños para hacer pruebas

## Ejemplo 6: pantalla 4x4 en consola

Otra prueba con pantalla de 4x4 en la consola

* **Ficharo**: 2025-09-01-Ej04-console-4x4

No pongo el código

Las pruebas se han recopilado en este archivo de texto (la salida del programa lo pone todo en vertical)

```
 ┌────┐   ┌────┐
3│    │  3│    │
2│    │  2│    │
1│    │  1│ *  │
0│**  │  0│*   │
 └────┘   └────┘
  0123     0123


 ┌────┐   ┌────┐   ┌────┐
3│    │  3│    │  3│    │
2│    │  2│    │  2│  * │
1│    │  1│  * │  1│ *  │
0│*** │  0│**  │  0│*   │
 └────┘   └────┘   └────┘
  0123     0123     0123


 ┌────┐   ┌────┐   ┌────┐   ┌────┐
3│    │  3│    │  3│    │  3│   *│
2│    │  2│    │  2│   *│  2│  * │
1│    │  1│  **│  1│ ** │  1│ *  │
0│****│  0│**  │  0│*   │  0│*   │
 └────┘   └────┘   └────┘   └────┘
  0123     0123     0123     0123
```

## Algoritmo para rasterizadores

El algoritmo de Bresenham está optimizado para programarse en una cpu. Es decir, por **software**. Por eso, si la línea tiene una distancia en x de DX pixeles, el algoritmo sólo tiene que repetirse DX veces, una por cada coordenada x

Sin embargo en los rásteres hardware se **evaluan todos los puntos** de la pantalla. El ráster pasa por todos y cada uno de los puntos de la pantalla, secuencialmente. Para cada pixel hay que decidir si se pinta, porque está sobre la línea, o bien se deja en blanco

Hay que encontrar una función que me calcule eso. Luego en la implementación en python de este algoritmo, lo que haremos será simular un raster que recorre todos los puntos. Y para cada uno de ellos decidimos si se activa o no. En software este algoritmo es más lento, porque hay que calcularlo para **todos los puntos de la pantalla**. Sin embargo en hardware no tenemos este problema

Para entender este algoritmo y comprobar si funciona, lo vamos a implementar en software simulando el ráster

### Principios de funcionamiento

Este algoritmo es una aplicación directa de las matemáticas. En el algoritmo anterior, había que decidir entre 2 pixeles. Encendemos uno u otro. Pero ahora NO. Ahora sólo hay 1 pixel, y hay que decidir si se enciende o no

El caso más sencillo es dibujar **regiones** en vez de lineas. Por el estudio que hicimos, sabemos que la función F(x,y) divide el plano xy en dos regiones, Una es la de los puntos que están **por debajo** de la línea. Y la otra es la de los puntos que están **por encima**

Partimos de la fórmula general de F(x,y):

$$F(x,y)=-y_f.x + x_f.y$$

La evaluamos para el punto actual (x,y). Recordemos que ahora el ráster recorre TODOS los puntos. El criterio de decisión es muy sencillo en este caso:

* Si F(x,y) <=0, el punto está por debajo (o justo sobre la linea). Entonces lo dibujamos
* Si F(x,y) > 0, el punto está encima de la línea. No lo dibujamos

Esta función, como NO la hemos evaluado en el punto intermedio, NO tiene valores fracionales. Todos los elementos usados: xf, yf, x, y son enteros!!!!

Por similitud con el algoritmo anterior, también vamos a llamar D(x,y) a esta función distancia. Ahora D(x,y) = F(x,y) (es la misma)

En este dibujo se muestra una pantalla de 3x3 en la que se ha aplicado D(x,y) a TODO los puntos. Se han iluminado los que tienen Distancia 0 ó negativa

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img02-raster-3x3.svg)  

Comprobamos que con sólo ver el valor de D de manera independiente para cada pixel, sabemos si debe estar encendido o no

## Ejemplo 7: Triángulo relleno en pantalla 3x3

En este ejemplo se utiliza la línea (2,1) para rellenar la región inferior, que es un triángulo rectángulo. El renderizado se realiza utilizando un ráster que recorre la memoria

* **Fichero**: 2025-09-01-Ej05-region-raster-3x3.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 3
SIZE_Y = 3

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print(' ┌' + '─' * (SIZE_X-1) + '─┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1)}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print(' └' + '─' * (SIZE_X-1) + '─┘')

    # -- Obtener la lista de coordenadas x
    cords_x = [str(i) for i in range(SIZE_X)]

    # -- convertirla a cadena
    cords_x = ''.join(cords_x)
    print('  ' + cords_x + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '*'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = ' '


# ---------------------------------------------------
# -- Dibujar un triangulo rectangulo relleno
# -- cuya hipotenusa esta dada por la linea xf,yf
# ---------------------------------------------------
def render_triangle_rect(xf, yf):

    # -- Raster: recorrer toda la memoria
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):

            # -- Evaluar el punto actual
            D = -yf * x + xf * y

            # -- Si esta por debajo, se renderiza
            if D <= 0:
                plot(x, y)


# -----------
# -- MAIN
# -----------

clear()
render_triangle_rect(2, 0)
mem_refresh()

clear()
render_triangle_rect(2, 1)
mem_refresh()

clear()
render_triangle_rect(2, 2)
mem_refresh()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-bresenham$ /usr/bin/python /home/obijuan/Develop/Learn-bresenham/Wiki/Log/Ejemplos/2025-09-01-Ej05-region-raster-3x3-.py

 ┌───┐
2│   │
1│   │
0│***│
 └───┘
  012 


 ┌───┐
2│   │
1│  *│
0│***│
 └───┘
  012 


 ┌───┐
2│  *│
1│ **│
0│***│
 └───┘
  012 
```

Se han utilizado las 3 líneas posibles para definir el triángulo, y comprobar que se renderiza correctamente

## Ejemplo 8: Triángulo relleno en pantalla 4x4

* **Fichero**:  

Este es el resultado: 2025-09-01-Ej06-region-raster-4x4.py

```bash
#   ┌────┐   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │  3│   *│
#  2│    │  2│    │  2│   *│  2│  **│
#  1│    │  1│   *│  1│  **│  1│ ***│
#  0│****│  0│****│  0│****│  0│****│
#   └────┘   └────┘   └────┘   └────┘
#    0123     0123     0123     0123
```

Aprovecho para dibujar el mapa de la función D

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img03-raster-4x4.svg)  

Observamos que el punto (2,1) NO está dibujado, pero sin embargo debería ser parte del triángulo inferior, para que la línea de fronetera sea similar a la dibujada directamente con el algoritmo

## Problema: Cambio del punto de evaluacion

La hipotenusa del triángulo queremos que sea la misma que se dibujaría con el algoritmo normal. Cuando elegimos el punto central del pixel para su evaluación, algunos puntos no se incluyen. Vamos a intentar solucionarlo cambiando el punto de evaluación para que sea el centro de la parte inferior. Lo que queremos garantizar es que si el centro inferior está bajo la línea, entonces que se pinte también el pixel

Es decir, vamos a evaluar en el punto $(x, y-\frac{1}{2})$

$$F(x, y-\frac{1}{2}) = -y_f.x + x_f(y-\frac{1}{2})$$

Como estamos evaluando, de momento NO lo pasamos a aritmética entera. Vamos a hacer los cálculos así, a ver qué ocurre. Queremos que el ejemplo anterior funcione, y que el anterior no se rompa...

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img04-raster-4x4-fix.svg)  

Efectivamente esto resuelve el problema, al menos para este caso. Para obtener sólo número enteros vamos a multiplicar la función por 2. Esta es nuestra nuea función de distancia:

$$D(x,y) = 2F(x, y-\frac{1}{2}) = -2y_f.x + 2x_f(y-\frac{1}{2}) = -2y_f.x + x_f(2y-1)$$ 

## Ejemplo 9: Triángulos rellenos en pantalla 4x4

En este ejemplo implementamos el algoritmo con el nuevo punto de prueba, y comprobamos que los anteriores siguen funcionando
También he aprovechado para limitar el rendizado al triángulo visible. Los píxeles con coordenadas x que son superiores a xf, no se renderizan

* **Ficharo**: 2025-09-01-Ej07-triangulo-raster-4x4.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 4
SIZE_Y = 4

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print(' ┌' + '─' * (SIZE_X-1) + '─┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1)}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print(' └' + '─' * (SIZE_X-1) + '─┘')

    # -- Obtener la lista de coordenadas x
    cords_x = [str(i) for i in range(SIZE_X)]

    # -- convertirla a cadena
    cords_x = ''.join(cords_x)
    print('  ' + cords_x + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '*'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = ' '


# ---------------------------------------------------
# -- Dibujar un triangulo rectangulo relleno
# -- cuya hipotenusa esta dada por la linea xf,yf
# ---------------------------------------------------
def render_triangle_rect(xf, yf):

    # -- Raster: recorrer toda la memoria
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):

            # -- El renderizado solo se realiza
            # -- en la zona x <= xf
            if x <= xf:
                # -- Evaluar el punto actual
                D = -2*yf * x + xf * (2*y - 1)

                # -- Si esta por debajo, se renderiza
                if D <= 0:
                    plot(x, y)


# -----------
# -- MAIN
# -----------

# -- Triangulo en 2x2
clear()
render_triangle_rect(1, 0)
mem_refresh()

clear()
render_triangle_rect(1, 1)
mem_refresh()

# -- Triangulo en 3x3
clear()
render_triangle_rect(2, 0)
mem_refresh()

clear()
render_triangle_rect(2, 1)
mem_refresh()

clear()
render_triangle_rect(2, 2)
mem_refresh()

# -- Triangulo en 4x4
clear()
render_triangle_rect(3, 0)
mem_refresh()

clear()
render_triangle_rect(3, 1)
mem_refresh()

clear()
render_triangle_rect(3, 2)
mem_refresh()

clear()
render_triangle_rect(3, 3)
mem_refresh()

# -- Resultado (Se ha agrupado en horizontal, manualmente)
# -- No es la salida real de la consola (que sale en vertical)

#   ┌────┐   ┌────┐
#  3│    │  3│    │
#  2│    │  2│    │
#  1│    │  1│ *  │
#  0│**  │  0│**  │
#   └────┘   └────┘
#    0123     0123

#   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │
#  2│    │  2│    │  2│  * │
#  1│    │  1│ ** │  1│ ** │
#  0│*** │  0│*** │  0│*** │
#   └────┘   └────┘   └────┘
#    0123     0123     0123

#   ┌────┐   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │  3│   *│
#  2│    │  2│    │  2│   *│  2│  **│
#  1│    │  1│  **│  1│ ***│  1│ ***│
#  0│****│  0│****│  0│****│  0│****│
#   └────┘   └────┘   └────┘   └────┘
#    0123     0123     0123     0123
``` 

* Resultado:

```bash
#   ┌────┐   ┌────┐
#  3│    │  3│    │
#  2│    │  2│    │
#  1│    │  1│ *  │
#  0│**  │  0│**  │
#   └────┘   └────┘
#    0123     0123

#   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │
#  2│    │  2│    │  2│  * │
#  1│    │  1│ ** │  1│ ** │
#  0│*** │  0│*** │  0│*** │
#   └────┘   └────┘   └────┘
#    0123     0123     0123

#   ┌────┐   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │  3│   *│
#  2│    │  2│    │  2│   *│  2│  **│
#  1│    │  1│  **│  1│ ***│  1│ ***│
#  0│****│  0│****│  0│****│  0│****│
#   └────┘   └────┘   └────┘   └────┘
#    0123     0123     0123     0123
```

## Rasterización de una línea

El algoritmo para el dibujo de líneas con Bresehan ya está controlado (falta la parte de optimización). Este algoritmo funciona muy bien en el software. Ahora quiero hacer la versión para el ráster: se deben evaluar TODOS los puntos. Hay que crear una función de evaluación aplicable a cada pixel, que indique si se debe renderizar o no...

Tengo que pensar cómo hacerlo. No vale simplemente con el signo, porque eso nos da el triángulo inferior relleno. Hay que quedarse sólo con la frontera

Ya he encontrado un criterio. Requiere de más cálculos, y seguramente habrá mejores formas de hacerlo, pero parece que funciona bien. La idea es calcular la distancia en los puntos medios superior (Top) e inferior (Bottom) y comprobar si la línea a dibujar pasa entre esos dos puntos. Eso se comprueba fácilmente comprobando que el signo de DB es negativo y el de DT es positivo

En esta imagen se muestra la idea:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img05-raster-4x4-linea.svg)  

Para **cada pixel** del renderizado hay que **evaluar 2 puntos**: El centro superior y el centro inferior. Estas son las dos funciones a evaluar:

* **Centro superior**: $F(x, y + \frac{1}{2}) = -y_f.x + x_f(y+\frac{1}{2})$ 
* **Centro inferior**: $F(x, y - \frac{1}{2}) = -y_f.x + x_f(y-\frac{1}{2})$ 

Lo convertimos a aritmética entera multiplicando por 2, ya que de las funciones sólo nos interesa su signo. Definimos las funciones de distancia del centro superior (DT) y del inferior (DB)

* $DT=2F(x, y + \frac{1}{2}) = -2y_f.x + x_f(2y+1)$
* $DB=2F(x, y - \frac{1}{2}) = -2y_f.x + x_f(2y-1)$

Con estos dos puntos, DB y DT, construimos el intervalo [DB, DT]. Estos son sus valores para el ejemplo anterior:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img06-raster-4x4-linea.svg)  

Mirando el intervalo observamos que si los extremos son positivos, se tiene el triángulo superior. Si los dos extremos son negativos, se tiene el triángulo inferior. Y si tienen signos diferentes, estamos en la frontera: la propia línea!

## Ejemplo 10: Lineas renderizadas en pantalla 4x4

* **Fichero**: 2025-09-01-Ej08-linea-raster-4x4.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 4
SIZE_Y = 4

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print(' ┌' + '─' * (SIZE_X-1) + '─┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1)}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print(' └' + '─' * (SIZE_X-1) + '─┘')

    # -- Obtener la lista de coordenadas x
    cords_x = [str(i) for i in range(SIZE_X)]

    # -- convertirla a cadena
    cords_x = ''.join(cords_x)
    print('  ' + cords_x + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '*'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = ' '


# ---------------------------------------------------
# -- Dibujar un triangulo rectangulo relleno
# -- cuya hipotenusa esta dada por la linea xf,yf
# ---------------------------------------------------
def render_triangle_rect(xf, yf):

    # -- Raster: recorrer toda la memoria
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):

            # -- El renderizado solo se realiza
            # -- en la zona x <= xf
            if x <= xf:
                # -- Evaluar el punto actual
                D = -2*yf * x + xf * (2*y - 1)

                # -- Si esta por debajo, se renderiza
                if D <= 0:
                    plot(x, y)


# ---------------------------------------------------
# -- Dibujar una linea desde el origien a (xf, yf)
# ---------------------------------------------------
def render_line(xf, yf):

    # -- Raster: recorrer toda la memoria
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):

            # -- El renderizado solo se realiza
            # -- en la zona x <= xf
            if x <= xf:

                # -- Evaluar punto inferior
                DB = -2*yf*x + xf*(2*y - 1)

                # -- Evaluar punto superior
                DT = -2*yf*x + xf*(2*y + 1)

                # -- Comprobar si la linea pasa entre esos
                # -- dos puntos
                if DB < 0 and DT >= 0:
                    # -- Renderizar!
                    plot(x, y)


# -----------
# -- MAIN
# -----------

# -- Linea en 2x2
clear()
render_line(1, 0)
mem_refresh()

clear()
render_line(1, 1)
mem_refresh()

# -- Linea en 3x3
clear()
render_line(2, 0)
mem_refresh()

clear()
render_line(2, 1)
mem_refresh()

clear()
render_line(2, 2)
mem_refresh()

# -- Triangulo en 4x4
clear()
render_line(3, 0)
mem_refresh()

clear()
render_line(3, 1)
mem_refresh()

clear()
render_line(3, 2)
mem_refresh()

clear()
render_line(3, 3)
mem_refresh()

# -- Resultado (Se ha agrupado en horizontal, manualmente)
# -- No es la salida real de la consola (que sale en vertical)

#   ┌────┐   ┌────┐
#  3│    │  3│    │
#  2│    │  2│    │
#  1│    │  1│ *  │
#  0│**  │  0│*   │
#   └────┘   └────┘
#    0123     0123

#   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │
#  2│    │  2│    │  2│  * │
#  1│    │  1│  * │  1│ *  │
#  0│*** │  0│**  │  0│*   │
#   └────┘   └────┘   └────┘
#    0123     0123     0123

#   ┌────┐   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │  3│   *│
#  2│    │  2│    │  2│   *│  2│  * │
#  1│    │  1│  **│  1│ ** │  1│ *  │
#  0│****│  0│**  │  0│*   │  0│*   │
#   └────┘   └────┘   └────┘   └────┘
#    0123     0123     0123     0123
```

* Resultado:

```bash
#   ┌────┐   ┌────┐
#  3│    │  3│    │
#  2│    │  2│    │
#  1│    │  1│ *  │
#  0│**  │  0│*   │
#   └────┘   └────┘
#    0123     0123

#   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │
#  2│    │  2│    │  2│  * │
#  1│    │  1│  * │  1│ *  │
#  0│*** │  0│**  │  0│*   │
#   └────┘   └────┘   └────┘
#    0123     0123     0123

#   ┌────┐   ┌────┐   ┌────┐   ┌────┐
#  3│    │  3│    │  3│    │  3│   *│
#  2│    │  2│    │  2│   *│  2│  * │
#  1│    │  1│  **│  1│ ** │  1│ *  │
#  0│****│  0│**  │  0│*   │  0│*   │
#   └────┘   └────┘   └────┘   └────┘
#    0123     0123     0123     0123
```

## Pantalla de 16x12

De momento los algoritmos de rasterización los descarto. Los retomaré cuando haga algo en hardware. De momento nos centramos en el algoritmo de Bresenham para software

Lo siguiente es tener una pantalla más grande: 16 x 12:    12 filas y 16 columnas. Esta es la pantalla que se tiene en el simulador Venus de RISCV en VSCode, y que ya tengo controlado en ensamblador. La idea es hacer ejemplos en python y en el futuro migrarlos a este simulador, y programarlos en ensamblador

Me he venido arriba y me ha quedado una pantalla paramétrica que es la caña!!!

* **Fichero**: 2025-09-01-Ej09-pantalla-16x12.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 16
SIZE_Y = 12

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print('  ┌' + '──' * (SIZE_X-1) + '──┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1):02}│', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print('│')
    print('  └' + '──' * (SIZE_X-1) + '──┘')

    # -- Obtener la lista de coordenadas x
    # -- Primero el digito de mayor peso
    # dig10 = [f'{i // 10} ' for i in range(SIZE_X)]
    dig10 = [f'{i % 10} ' if i // 10 == 0 else f'{i // 10} '
             for i in range(SIZE_X)]

    dig10 = ''.join(dig10)
    print('    ' + dig10 + ' ')

    # -- Ahora las unidades
    dig1 = ['  ' if i // 10 == 0 else f'{i % 10} ' for i in range(SIZE_X)]

    # -- convertirla a cadena
    dig1 = ''.join(dig1)
    print('    ' + dig1 + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '🟢'
    # '██'
    # '●'
    # '•'
    # '⭕'
    # '█'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = '⚫'
            # '  '


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(xf, yf):

    # -- Valor inicial de y
    # -- Comenzamos en el origen
    y = 0

    for x in range(xf):

        # -- Dibujar pixel actual
        plot(x, y)

        # -- Calcular distancia del siguiente pixel a la linea
        D = xf * (2*y + 1) - 2*yf*(x + 1)

        # -- Si pixel debajo de la linea, incrementar y
        if D < 0:
            y = y + 1

    # -- Dibujar el punto final
    plot(xf, yf)


# -----------
# -- MAIN
# -----------

clear()
draw_line(15, 6)
mem_refresh()
```

Así es como queda la pantalla en la consola:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img07-pantalla-16x11-linea.png)  

Como es paramétrica, la podemos poner de cualquier tamaño. Aquí tiene un tamaño de 2x2:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img08-pantalla-2x2-linea.png)  

Y esta es de 5x5:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-01-img09-pantalla-5x5-linea.png)  

# 2025-09-02

## Optimización del algoritmo

Volvemos al inicio. Queremos dibujar una recta entre el origen (0,0) y un punto final (xf, yf). De momento limitados sólo al primer octante: rectas con pendiente menor a 1: la distancia en x es siempre mayor a la distancia en y

La ecuación implícita de la recta queda así, como ya conocemos:

$$F(x,y)=-y_f.x + xf.y$$

El algoritmo itera desde x=0 hasta x=xf. Tomamos como referencia el caso generico $x_i$

Dados dos píxeles situados en las columnas $x_i$ y $x_i + 1$, sólo tenemos **2 casos posibles**

* **Caso recto**: Los píxeles están en la misma horizontal. Su cordenada *y* es la misma: $y_i$
* **Caso inclinado**: El pixel en $x_i + 1$ está un pixel más arriba que el pixel i. Su cordenada y es ahora $y_i + 1$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-02-img01-explicacion.svg)  

Sabemos cuál de los casos ocurre porque conocemos la "distancia" $D_i$. En un caso $D_i$ es negativa, y en el otro positiva. Este valor $D_i$ lo representamos como una flecha que apunta hacia la recta ideal a dibujar, y lo situamos en el punto donde se evalúa: El **punto de decisión**, que para ambos casos está situado en el centro superior del pixel i+1, cuya coordenada es $(x_i+1, y_i+\frac{1}{2})$

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-02-img02-explicacion.svg)  

De forma teórica, $D_i$ se obtiene aplicando la función F en el punto de decisión. Y además lo multiplicamos por 2 para eliminar los números decimales, como hemos visto antes. Esta es su fórmula:

$$D_i = 2F(x_i+1, y_i + \frac{1}{2}) = -2y_f.(x_i+1) + xf.(2y_i + 1)$$

Sin embargo, ahora, el valor de $D_i$ para todos los píxeles NO lo queremos calcular de manera absoluta aplicando esa fórmula, sino de manera **incremental**. Esto hace que los cálculos en cada iteración sean más sencillos, y haya que utilizar menos operaciones

En lo que estamos interesados es en calcular el siguiente valor de D a partir del anterior, que ya estaba calculado. La fórmula es la siguiente:

$$D_i+1 = D_i + ΔD$$

Si conocemos $D_i$ del paso anterior, y conocemos cuando vale ΔD, podemos calcular $D_i+1$.   ¡Ojoj! que $D_i+1$ se puede calcular directamente a partir de su ecuación. Pero lo queremos hacer de esta otra manera para ahorrarnos operaciones

Resulta que el valor ΔD es un número **fijo**, que sólo depende del caso:

* **Caso recto**: $$ΔD = -2y_f$$
* **Caso inclinado**: $$ΔD = -2y_f + 2x_f$$

En esta figura se muestra gráficamente. El valor $D_{i+1}$ se ha dibujado con dos vectores, uno apuntando arriba y el otro abajo. Con esto indicamos que todavía NO conocemos el valor de $D_{i+1}$, y por tanto no sabemos todavía qué pixel encender, si el superior o el inferior. Será uno u otro en función del resultado

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-02-img03-explicacion.svg)  

Vemos que el punto de decisión para calcular $D_i+1$ depende también del caso:

* **Caso recto**: punto de decisión en $(x_i+2, y_i + \frac{1}{2})$
* **Caso inclinado**: Punto de decisión en $(x_i+2, y_i + \frac{3}{2})$

Comprobamos que en ambos casos, el cálculo de $D_{i+1}$ es fácil. Las operaciones son muy sencillas. De hecho, la única multiplicación que hay es por 2, que en hardware se implementa haciendo un desplazamiento de un bit hacia la izquierda. ¡Es muy rápido!

## Demostración de los valores para ΔD

Antes de presentar el algoritmo final, vamos a explicar cómo se han obtenido los valores de ΔD que usamos para calcular $$D_{i+1}$$

Esto lo hacemos aplicando directamente la fórmula de la definición de $D_i$. El incremento, a partir de esta fórmula se calcula así:

$$ΔD=D_{i+1} - D_{i}$$

Si nos fijamos en el dibujo anterior de los dos casos, el punto de decisión de $D_{i}$ es el mismo para ambos casos. Su valor es el que ya conocemos:

$$D_i = 2F(x_i+1, y_i + \frac{1}{2}) = -2y_f.(x_i+1) + xf.(2y_i + 1)$$

Ahora calculamos $D_{i+1}$ para los dos casos, de manera separada. Se diferencian en que se evalúa F en diferentes puntos de decisión

* **Caso Recto**:  Punto de decisión: $(x_i +2, y_i + \frac{1}{2})$

$$D_{i+1} = 2F(x_i +2, y_i + \frac{1}{2}) = -2y_f(x_i + 2) + x_f(2y_i + 1)$$

$$ΔD=-2y_f(x_i + 2) + x_f(2y_i + 1) + 2y_f.(x_i+1) - xf.(2y_i + 1) = -2y_f$$ 

* **Caso inclinado**: Punto de decisión: $(x_i +2, y_i + \frac{3}{2})$

$$D_{i+1} = 2F(x_i +2, y_i + \frac{3}{2}) = -2y_f(x_i + 2) + x_f(2y_i + 3)$$

$$ΔD=-2y_f(x_i + 2) + x_f(2y_i + 3) + 2y_f.(x_i+1) - x_f.(2y_i + 1) = -2y_f  + 2x_f$$

## Descripción del algoritmo

Ya tenemos toda la información para describir el algoritmo para luego implementarlo. La clave es el cálculo de D, que se hace de manera incremental para que haya menos operaciones

El valor inicial de D ($D_0$), se calcula directamente de la fórmula.

$$D_0$$ = 2F(x_0 + 1, y_0 + \frac{1}{2})$$

El punto inicial $(x_0, y_0)$ en nuestro caso está en el origen, por lo que $x_0=0$ y $y_0=0$

$$D_0 = 2F(1, \frac{1}{2}) = -2y_f + xf$$

El algoritmo se puede describir así:

* Comenzamos en el origen: y=0
* Calcular valor inicial de D:  D = -2*yf + xf
* Repetir desde x=0 hasta x=xf
  * Dibujar el pixel actual: plot(x,y)
  * Si D < 0, estamos en el caso inclinado
    * Incrementar y: y=y+1 (La linea está hacia arriba)
    * Actualizar D:  D = D -2*yf + 2*xf
  * En caso contrario: Estamos en el caso recto
    * Actualizar D:  D = D -2*yf
    * (La y permanece igual. Es el caso recto)

¡y ya está!

## Implementación del algoritmo

* **Fichero**: 2025-09-02-Ej01-algoritmo.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 16
SIZE_Y = 12

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print('  ┌' + '──' * (SIZE_X) + '──┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1):02}│ ', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print(' │')
    print('  └' + '──' * (SIZE_X) + '──┘')

    # -- Obtener la lista de coordenadas x
    # -- Primero el digito de mayor peso
    # dig10 = [f'{i // 10} ' for i in range(SIZE_X)]
    dig10 = [f'{i % 10} ' if i // 10 == 0 else f'{i // 10} '
             for i in range(SIZE_X)]

    dig10 = ''.join(dig10)
    print('     ' + dig10 + ' ')

    # -- Ahora las unidades
    dig1 = ['  ' if i // 10 == 0 else f'{i % 10} ' for i in range(SIZE_X)]

    # -- convertirla a cadena
    dig1 = ''.join(dig1)
    print('     ' + dig1 + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '🟢'
    # '██'
    # '●'
    # '•'
    # '⭕'
    # '█'


# -----------------------------------------
# -- Borrar la pantalla
# -----------------------------------------
def clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = '⚫'
            # '  '


# ----------------------------------------------------
# - Dibujar una linea desde el origen hasta el
# - punto (xf, yf)
# ----------------------------------------------------
def draw_line(xf, yf):

    # -- Valor inicial para y
    # -- Comenzamos en el origen
    y = 0

    # -- Valor inicial de D, para decidir que pixel
    # -- encendemos en la columna siguiente: el de arriba
    # -- o el de abajo
    D = -2*yf + xf

    # -- Recorrer todos los pixeles
    for x in range(xf):

        # -- Dibujar pixel actual
        plot(x, y)

        # -- El pixel está por debajo de la linea --> la línea
        # -- está hacia arriba:  Incrementamos 'y' para ir hacia ella
        # -- y calculamos el nuevo D
        if D < 0:  # -- Caso Inclinado
            y = y + 1
            D = D - 2*yf + 2*xf

        else:
            # -- Caso recto
            # -- La y NO se incrementa
            # -- Calcular el siguiente D
            D = D - 2*yf

    # -- Dibujar el punto final
    plot(xf, yf)


# -----------
# -- MAIN
# -----------

clear()
draw_line(15, 11)
mem_refresh()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-02-img04-resultado-algoritmo.png)  

# 2025-09-03

Voy a seguir avanzando con bresenham. Voy a añadir el punto inicial (x0,y0), porque de momento la línea tiene que partir del origen

## Linea en 1er octante en cualquier punto

Esto es bastante fácil. Basta con calcular la distancia en X e Y, que se definen como:

* $Dx = xf - x0$
* $Dy = yf - y0$

Donde $(x0, y0)$ es el punto inicial y $(x_f, y_f)$ el punto final

La distancia (D) ahora se calcula con estas ecuaciones:

* **Distancia inicial**: $D_0 = dx - 2*dy$
* **Incremento de distancia**: 
  * **Caso inclinado**: $D_i = 2*dx - 2*dy$
  * **Caso recto**: $D_R = - 2*dy$

El algoritmo está implementado en este fichero

* **Fichero**: 2025-09-03-Ej01-algoritmo-oct1-x0y0.py

Sólo pongo el fragmento del algoritmo:

```python
# ----------------------------------------------------
# - Dibujar una linea desde (x0,y0) hasta (xf, yf)
# - Linea en el 1er octante
# ----------------------------------------------------
def draw_line(x0, y0, xf, yf):

    # -- Valor inicial para y
    y = y0

    # -- Distancia en x
    dx = xf - x0

    # -- Distancia en y
    dy = yf - y0

    # -- Valor inicial de D, para decidir que pixel
    # -- encendemos en la columna siguiente: el de arriba
    # -- o el de abajo
    D = dx - 2*dy

    # -- Recorrer todos los pixeles
    for x in range(x0, xf):

        # -- Dibujar pixel actual
        plot(x, y)

        # -- El pixel está por debajo de la linea --> la línea
        # -- está hacia arriba:  Incrementamos 'y' para ir hacia ella
        # -- y calculamos el nuevo D
        if D < 0:  # -- Caso Inclinado
            y = y + 1
            D = D + 2*dx - 2*dy

        else:
            # -- Caso recto
            # -- La y NO se incrementa
            # -- Calcular el siguiente D
            D = D - 2*dy

    # -- Dibujar el punto final
    plot(xf, yf)
```

Este es el programa principal:

```python
# -----------
# -- MAIN
# -----------

x, y = 5, 4
clear()
draw_line(x, y, x+5, y+0)
mem_refresh()

clear()
draw_line(x, y, x+5, y+1)
mem_refresh()

clear()
draw_line(x, y, x+5, y+2)
mem_refresh()

clear()
draw_line(x, y, x+5, y+3)
mem_refresh()

clear()
draw_line(x, y, x+5, y+4)
mem_refresh()

clear()
draw_line(x, y, x+5, y+5)
mem_refresh()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img01-octante1-x0-y0.svg)  

## Algoritmo completo

El siguiente paso es extender al algoritmo al segundo octante. He creado la función **bresenham_gen_basic(x0, y0, xf, yf)** que encapsula el algoritmo del primer octante. Pero NO dibuja, sino que devuelve el pixel actual a la función que lo llama. Es un **generador**

```python
# ----------------------------------------------------
# -- Calcula el siguiente punto de la linea
# -- La linea tiene que estar en el primer octante
# --
# -- Devuelve: El punto calculado
# -----------------------------------------------------
def bresenham_gen_basic(x0, y0, xf, yf):

    # -- Valor inicial para y
    y = y0

    # -- Distancia en x
    dx = xf - x0

    # -- Distancia en y
    dy = yf - y0

    # -- Valor inicial de D, para decidir que pixel
    # -- encendemos en la columna siguiente: el de arriba
    # -- o el de abajo
    D = dx - 2*dy

    # -- Recorrer todos los pixeles
    for x in range(x0, xf):

        # -- Dibujar pixel actual
        yield (x, y)

        # -- El pixel está por debajo de la linea --> la línea
        # -- está hacia arriba:  Incrementamos 'y' para ir hacia ella
        # -- y calculamos el nuevo D
        if D < 0:  # -- Caso Inclinado
            y = y + 1
            D = D + 2*dx - 2*dy

        else:
            # -- Caso recto
            # -- La y NO se incrementa
            # -- Calcular el siguiente D
            D = D - 2*dy

    # -- Dibujar el punto final
    yield (xf, yf)
```

Para dibujar una línea del segundo octante, partimos de los dos puntos (x0, y0), y (xf, yf). Por ejemplo, queremos trazar una línea entre los puntos (1,2) y (2,4) 

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img03-algorithm-full-1.svg)  

Lo que hacemos es **transponer** los puntos, obteniendo (2,1) y (4,2):

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img04-algorithm-full-2.svg)  

Ahora ya están en el primer octante. Llamando a la función se calculan los puntos de la línea, uno a uno, 

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img05-algorithm-full-3.svg)  

y se vuelven a transponer para que estén en el segundo octante

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img06-algorithm-full-4.svg)  

Con esta tenemos una segunda función que ya dibuja lineas del primer cuadrante (octante 1 y 2):



```python
# ----------------------------------------------
# - Calcula el siguiente punto de la linea
# - La linea tiene que estar en el PRIMER CUADRANTE
# --------------------------------------------------
def bresenham_gen_c1(x0, y0, xf, yf):

    dx = xf - x0
    dy = yf - y0

    # -- Crear el generador Basico, segun el caso
    if dy > dx:
        # -- Segundo octante
        # -- Se transpone la linea para que este en el
        # -- primer octante
        pixel = bresenham_gen_basic(y0, x0, yf, xf)
    else:
        # -- Primer octante
        # -- Se llama directamente al algoritmo basico
        # -- no se nececista hacer ninguna transformacion
        pixel = bresenham_gen_basic(x0, y0, xf, yf)

    while True:
        try:
            # -- Obtener el punt
            if dy > dx:
                # -- Segundo octante

                # -- Obtener el punto y deshacer la
                # -- transposicion para que este en el segundo
                # -- octante (ya que se habia calcula para el primero)
                y, x = next(pixel)

            else:
                # -- Primer octante
                # -- No hay que aplicar ninguna transformacion al punto
                # -- obtenido
                x, y = next(pixel)
        except StopIteration:
            return

        # -- Devolver el punto calculado
        yield (x, y)
```

El código no está optimizado. Lo que se quiere resaltar son las ideas

Para dibujar las líneas del segundo cuadrante se parte del los puntos $(x_0, y0)$ y $(x_f, y_f)$, que están en ese cuadrante. Por ejemplo los puntos (3,2) y (2,4)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img07-algorithm-full-5.svg)  

y se llama a la función que dibuja lineas del primer cuadrante pasándole los puntos $(-x_0,y0)$ y $(-x_f, y_f)$: (-3,2) y (-2,4)

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img08-algorithm-full-6.svg)  

Los puntos están en el primer cuadrante, por lo que ya tenemos una función que los dibuja

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img09-algorithm-full-7.svg)  

Como último paso volvemos a cambiar el signo de la coordenada x de los puntos obtenidos para llevarlos al segundo cuadrante

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img10-algorithm-full-8.svg)  

Por último, si el punto está en el semiplano inferior (cuadrantes tercero o cuarto) se aplica la transformación (x, -y).

Esta es la función final para dibujar la línea:

```python
# -----------------------------------------
# - Dibujar una linea entre dos puntos
# - La linea puede tener cualquier orientacion
# - Todos los valores de entrada deben cumplir
# - que sean >= 0  (no admite numeros negativos)
# - porque la pantalla solo tiene coordenadas positivas
# -----------------------------------------
def draw_line(x0, y0, xf, yf):

    dx = xf - x0
    dy = yf - y0

    if dx >= 0 and dy >= 0:
        # -- Primer cuadrante
        pixel = bresenham_gen_c1(x0, y0, xf, yf)

    elif dx >= 0 and dy <= 0:
        # -- Cuarto cuadrante
        pixel = bresenham_gen_c1(x0, -y0, xf, -yf)

    elif dx <= 0 and dy >= 0:
        # -- Segundo cuadrante
        pixel = bresenham_gen_c1(-x0, y0, -xf, yf)

    else:
        # -- Tercer cuadrante
        pixel = bresenham_gen_c1(-x0, -y0, -xf, -yf)

    while True:
        try:
            x, y = next(pixel)
        except StopIteration:
            return

        if dx >= 0 and dy >= 0:
            plot(x, y)
        elif dx >= 0 and dy <= 0:
            plot(x, -y)
        elif dx <= 0 and dy >= 0:
            plot(-x, y)
        else:
            plot(-x, -y)
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img02-algorithm-full.svg)  

Aquí se muestra la animación:

![](https://github.com/Obijuan/Learn-bresenham/blob/main/Wiki/Log/Images/2025-09-03-img11-algorithm-full-8.gif)  

El extremo se mueve recorriendo un cuadrado

# 2025-09-04

## Algoritmo final optimizado

Esta es la versión optimizada que vale para todos los cuadrantes:

```python
# -------------------------------------------------------
# -- Dibujar una linea desde (x0,y0) hasta (x1, y1)
# -- Algoritmo de bresenham optimizado
# -- valido para todos los cuadrantes
# -------------------------------------------------------
def draw_line2(x0, y0, x1, y1):

    # -- Distancia en x
    dx = abs(x1 - x0)

    # -- Incremento en eje x
    sx = 1 if x0 < x1 else -1

    # -- Distancia en y
    dy = -abs(y1 - y0)

    # -- Incremento en eje y
    sy = 1 if y0 < y1 else -1

    # -- Error: Distancia del siguiente pixel a la linea
    error = dx + dy

    while True:
        plot(x0, y0)
        print("\x1b[2J\x1b[H")
        mem_refresh()

        e2 = 2 * error

        if e2 >= dy:
            if x0 == x1:
                break
            error = error + dy
            x0 = x0 + sx

        if e2 <= dx:
            if y0 == y1:
                break
            error = error + dx
            y0 = y0 + sy
```

Es la versión que voy a utilizar a partir de ahora

# 2025-09-04

## Algoritmo de bresenham completo para renderizado

Usando generadores en python se implementa muy fácilmente. Este es el código. La versión es para el simulador de la pantalla de LEDs:

* **Fichero**: 2025-09-05-Ej01-algoritmo-full-render.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 15
SIZE_Y = 15

# ------------------------
# -- MEMORIA
# ------------------------
# -- Esta es la memoria de pantalla, con tamaño fijo
mem = [[' ' for _ in range(SIZE_X)] for _ in range(SIZE_Y)]


# -------------------------------
# -- Borrar la pantalla
# -------------------------------
def cls():
    print("\x1b[2J\x1b[H")


# ------------------------------------------------------------
# -- Refresco: Dibujar la memoria de pantalla en la consola
# ------------------------------------------------------------
def mem_refresh():

    # -- Imprimir la memoria en la consola
    print()
    print('  ┌' + '──' * (SIZE_X) + '──┐')
    for y, fila in enumerate(reversed(mem)):

        # -- Inicio de la fila
        print(f'{SIZE_Y-(y+1):02}│ ', end='')

        # -- Imprimir la fila
        for car in fila:
            print(f"{car}", end='')

        # -- final de fila
        print(' │')
    print('  └' + '──' * (SIZE_X) + '──┘')

    # -- Obtener la lista de coordenadas x
    # -- Primero el digito de mayor peso
    # dig10 = [f'{i // 10} ' for i in range(SIZE_X)]
    dig10 = [f'{i % 10} ' if i // 10 == 0 else f'{i // 10} '
             for i in range(SIZE_X)]

    dig10 = ''.join(dig10)
    print('     ' + dig10 + ' ')

    # -- Ahora las unidades
    dig1 = ['  ' if i // 10 == 0 else f'{i % 10} ' for i in range(SIZE_X)]

    # -- convertirla a cadena
    dig1 = ''.join(dig1)
    print('     ' + dig1 + ' ')
    print()


# -----------------------------------------
# -- Dibujar un punto en la pantalla
# -----------------------------------------
def plot(x: int, y: int):
    mem[y][x] = '🟢'
    # '██'
    # '●'
    # '•'
    # '⭕'
    # '█'


# -----------------------------------------
# -- Borrar la memoria de pantalla
# -----------------------------------------
def mem_clear():
    for y, line in enumerate(mem):
        for x, _ in enumerate(line):
            mem[y][x] = '⚫'
            # '  '


# -------------------------------------------------------
# -- Dibujar una linea desde (x0,y0) hasta (x1, y1)
# -- Algoritmo de bresenham optimizado
# -- valido para todos los cuadrantes
# -- Version RENDERIZADO
# -------------------------------------------------------
def bresenham_gen_basic2(x0, y0, x1, y1):

    # -- Distancia en x
    dx = abs(x1 - x0)

    # -- Incremento en eje x
    sx = 1 if x0 < x1 else -1

    # -- Distancia en y
    dy = -abs(y1 - y0)

    # -- Incremento en eje y
    sy = 1 if y0 < y1 else -1

    # -- Error: Distancia del siguiente pixel a la linea
    error = dx + dy

    while True:
        yield (x0, y0)

        e2 = 2 * error

        if e2 >= dy:
            if x0 == x1:
                break
            error = error + dy
            x0 = x0 + sx

        if e2 <= dx:
            if y0 == y1:
                break
            error = error + dx
            y0 = y0 + sy


def render_line(x0, y0, x1, y1):

    # -- Crear el generador
    pixel = bresenham_gen_basic2(x0, y0, x1, y1)

    # -- Obtener el primer pixel del algoritmo
    xa, ya = next(pixel)

    # -- Proceso de rasterizado
    for x in range(SIZE_X):
        for y in range(SIZE_Y):

            # -- Comprobar si el raster es igual al pixel del algoritmo
            if (x, y) == (xa, ya):

                # -- En la posicion actual del raster hay que dibujar un punto
                plot(x, y)

                # -- Calcular el siguiente pixel a renderizar
                try:
                    xa, ya = next(pixel)
                except StopIteration:
                    return


# -----------
# -- MAIN
# -----------
mem_clear()
cls()
render_line(0, 0, 14, 2)
mem_refresh()
```

El resultado es el esperado:

```bash
  ┌────────────────────────────────┐
14│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
13│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
12│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
11│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
10│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
09│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
08│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
07│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
06│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
05│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
04│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
03│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
02│ ⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫🟢🟢🟢🟢 │
01│ ⚫⚫⚫⚫🟢🟢🟢🟢🟢🟢🟢⚫⚫⚫⚫ │
00│ 🟢🟢🟢🟢⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫ │
  └────────────────────────────────┘
     0 1 2 3 4 5 6 7 8 9 1 1 1 1 1  
                         0 1 2 3 4 
```

Lo bueno de esta versión renderizada es que se pueden dibujar líneas directamente en el terminal. El programa tiene que decidir si en la posición actual (0,0) hay un pixel dibujado o no. Si lo hay se dibuja un carácter ('*'), y si no lo hady un espacio ' '. Al llegar al final de la linea se envía un '\n'

Lo único que las coordenadas están cambiadas con respecto a las matemáticas. El origen está en la esquina superior izquierda

* **Fichero**: 2025-09-05-Ej02-algoritmo-render-terminal.py

```python
# -----------------------
# -- CONSTANTES
# -----------------------
# -- Tamaño de la memoria
SIZE_X = 15
SIZE_Y = 5


# -------------------------------
# -- Borrar la pantalla
# -------------------------------
def cls():
    print("\x1b[2J\x1b[H")


# -------------------------------------------------------
# -- Dibujar una linea desde (x0,y0) hasta (x1, y1)
# -- Algoritmo de bresenham optimizado
# -- valido para todos los cuadrantes
# -- Version RENDERIZADO
# -------------------------------------------------------
def bresenham_gen_basic2(x0, y0, x1, y1):

    # -- Distancia en x
    dx = abs(x1 - x0)

    # -- Incremento en eje x
    sx = 1 if x0 < x1 else -1

    # -- Distancia en y
    dy = -abs(y1 - y0)

    # -- Incremento en eje y
    sy = 1 if y0 < y1 else -1

    # -- Error: Distancia del siguiente pixel a la linea
    error = dx + dy

    while True:
        yield (x0, y0)

        e2 = 2 * error

        if e2 >= dy:
            if x0 == x1:
                break
            error = error + dy
            x0 = x0 + sx

        if e2 <= dx:
            if y0 == y1:
                break
            error = error + dx
            y0 = y0 + sy


def render_line(x0, y0, x1, y1):

    # -- Crear el generador
    pixel = bresenham_gen_basic2(x0, y0, x1, y1)

    # -- Obtener el primer pixel del algoritmo
    xa, ya = next(pixel)

    # -- Proceso de rasterizado
    for y in range(SIZE_Y):
        for x in range(SIZE_X):

            # -- Comprobar si el raster es igual al pixel del algoritmo
            if (x, y) == (xa, ya):

                # -- Imprimir el punto en la pantalla
                print('O', end='')

                # -- Calcular el siguiente pixel a renderizar
                try:
                    xa, ya = next(pixel)
                except StopIteration:

                    # -- Devolver punto (0,0). Se ha acabado el renderizado
                    # -- de la linea
                    xa, ya = 0, 0
            else:
                # -- Raster en otro punto: imprimimos un espacio ' '
                print(' ', end='')

        # -- Siguiente linea
        print()


# -----------
# -- MAIN
# -----------
cls()
print('-' * SIZE_X)
render_line(0, 0, 14, 4)
print('-' * SIZE_X)
print()
```

* **Resultado**:

```bash
---------------
OO             
  OOOO         
      OOO      
         OOOO  
             OO
---------------
```




🚧 TODO 🚧
* Simular una versión rasterizada del algoritmo de bresenham, pero usando incrementos en vez de la ecuación final
* Implementar el resto de octantes, para dibujar cualquier linea en cualquier dirección!
* Algoritmo más optimizado, basado en incrementos, en vez de calcular la distancia total
 
