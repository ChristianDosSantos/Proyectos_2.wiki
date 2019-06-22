## Análisis de operación del equipo

      El equipo consta de una serie de etapas que permiten captar un fenómeno real, digitalizarlo, procesarlo y presentarlo ante el usuario. Las etapas son las siguientes: transducción y acondicionamiento, adquisición y muestreo, procesamiento digital, comunicación serial e interfaz con el usuario. A continuación se describe la funcionalidad, implementación e integración de las etapas mencionadas.

#### **Transducción y acondicionamiento:**

      Constituye la única etapa analógica del equipo, su función consiste en transformar el fenómeno a monitorear \(orientación del objeto\) en una señal eléctrica, y acondicionar la misma para su óptima digitalización. Para ello se emplea un acelerómetro que permite generar un voltaje proporcional a la magnitud de la aceleración gravitatoria, y un circuito análogico basado en amplificadores operacionales para amplificar la señal  y ajustarla al  nivel necesario. A continuación se presenta el transductor empleado.

      El sensor empleado es un MEMs que mide la aceleración mediante la variación de la capacitancia en una barra en voladizo de silicio, cuya distancia entre placas varía según la aceleración del objeto. Mediante un circuito que transforma dicha capacitancia a voltaje, y un filtro que elimina ruido de alta frecuencia, se obtiene una salida relativamente limpia y proporcional al aceleración. El diagrama de bloques del  sistema integrado se presenta a continuación.

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image20.png)

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image19.png)

      El acelerómetro viene integrado en un PCB para su fácil implementación. Este se puede observar en el figura superior. Como se puede apreciar, el mismo posee los siguientes pines: alimentación \(VDD\), salida del eje X, salida del eje Y, salida del eje Z, VSS \(tierra\), y sleep mode \(modo de bajo consumo\). Este último permite el correcto funcionamiento del dispositivo cuando está en HIGH \(3 V\), y desactiva el mismo cuando está en LOW \(0 V\), lo cual se puede controlar mediante la interfaz final con el usuario. Para propósitos de este proyecto, solo se emplearán únicamente las salidas de los ejes X e Y, ya se emplearán dos tienen dos canales analógicos. Por otro lado el acelerómetro posee distintos modos de sensibilidad, tal como se observa en la siguiente tabla:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image8.png)

       Es posible notar que la sensibilidad va en detrimento del rango máximo alcanzado. Sin embargo, para el propósito deseado el rango necesario es de 1g, de modo que se escoge la máxima sensibilidad de 480mV/g. En la siguiente figura se aprecia la distribución de pines del integrado, cuyas entradas digitales g-Select1 y g-Select2 permiten definir el valor de la sensibilidad deseado.

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image1.png)

      A través del PCB de evaluación se puede fijar la sensibilidad simplemente mediante los switches de la izquierda. Para realizar el circuito de acondicionamiento, se hace uso de la siguiente información:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image14.png)

      Esta figura ilustra la respuesta de la salida para la sensibilidad escogida, en la que se puede observar que la misma varía en un rango de 1.17 a 2.13 V para variaciones de -1g a +1g. Por otro lado, el esquemático del PCB de evaluación es el siguiente:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image18.png)

       En el cual es posible notar que se tiene un filtro pasivo de frecuencia de corte 10 kHz, el cual hace que la impedancia de salida no sea despreciable. Esto último debe tenerse en cuenta en el diseño del circuito de acondicionamiento. El circuito de acondicionamiento planteado se presenta en la siguiente figura:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image22.png)

       La alimentación se obtiene mediante un regulador lineal LM317, para el cual se ajusta el voltaje de salida en 3V con las resistencias R5 y R6. Los capacitores C1 y C2 actúan como bypass. Esta fuente permite alimentar acelerómetro. Por otro lado, se obtiene un voltaje de 1.15V mediante el divisor de tensión en la salida del regulador \(R7 y R8\)  y el amplificador seguidor. El voltaje anterior se le resta a la salida del sensor mediante un amplificador diferencial para cada canal.

       La salida de cada eje \(X e Y\) se pasa por un filtro pasabajo de 10 Hz, el cual elimina frecuencias innecesarias. Posteriormente se emplea un seguidor de tensión o buffer con OpAmp para evitar interferencia entre este circuito y el amplificador diferencial posterior. Este último tiene una ganancia de 3. De este modo, la señal es transformada para el siguiente rango:

* Para -1g el sensor suministra 1.17V, y la salida del circuito acondicionador es 3_\(1.17-1.15\)= 0.06V_
* _Para +1g el sensor suministra 2.13V, y la salida del circuito acondicionador es 3_\(2.13-1.15\)= 2.94V

      De este modo se tiene un rango de voltaje de 0.06 a 2.94V para variación de aceleraciones de -1g a 1g. Esto permite aprovechar al máximo el rango de digitalización del ADC del microcontrolador para el rango de aceleraciones de interés.

      Por otro lado, se puede observar que el pin de sleep mode es manejado por una salida de GPIO del microcontrolador, de modo que se puede controlar directamente mediante un interruptor push-up. El otro interruptor push-up permite activar o desactivar el filtro digital implementado en el MCU.

* #### **Adquisición y muestreo: **

     Luego de haber acondicionado la señal, ésta se muestreará a la frecuencia Nyquist y se cuantizará mediante un conversor analógico-digital. La señal digital resultante será procesada según se describe en la próxima etapa.

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image9.png)

El hardware necesario para lograr lo descrito previamente se encuentra presente en el microcontrolador a usar, de manera que la implementación de esta etapa se realizará mediante un firmware que maneje los módulos ADC y Timer del sistema embebido. De igual manera, la adquisición de la señal digital se realizará mediante el módulo GPIO del dispositivo a la misma frecuencia que la señal analógica.

* #### Procesamiento digital:  

      En esta etapa se realizan operaciones lógicas y matemáticas a las señales adquiridas. El propósito principal de dichas operaciones es implementar un filtro digital FIR, el cual elimine todas las componentes de frecuencias no deseadas de la señal. Dicho filtro equivale a  un sistema cuya salida corresponde a una combinación lineal de la señal de entrada en el instante presente y pasados. El siguiente esquema representa las operaciones matemáticas necesarias para implementar dicho filtro de manera discreta:![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image17.png)                                   La implementación de este filtro se realizó mediante una estructura llamada filter que tiene el orden del mismo, un apuntador a un arreglo con los coeficientes y  un apuntador a un arreglo con los valores anteriores de la entrada. Las instancias de esta estructura son manipuladas por las funciones init\_filter y eval\_filter. La primera función permite cargar los valores necesarios en la estructura creada, y la segunda emplea dicha información para calcular la salida en cada instante. Las declaraciones de dichas funciones se encuentran en filter.h y sus implementaciones en filter.c.

      Por otro lado, el diseño del filtro se realizó con la ayuda del filter design tool de MATLAB. Para filtros FIR  tipo 1, se obtiene el siguiente diseño para orden N=10, fs=2000Hz y fc=1Hz.

B=\[  -0.0039    0.0000    0.0321    0.1167    0.2207    0.2687    0.2207    0.1167    0.0321    0.0000   -0.0039\]  
1000xB=\[-4     0    32   117   221   269   221   117    32     0    -4\]

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image6.png)  
![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image3.png)

* #### Comunicación serial: 

      Para transmitir los datos a través del puerto serial se usará el siguiente protocolo:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image4.png)

Como se puede apreciar para iniciar la transmisión de un dato se usa el prefijo 00 y en las siguientes tramas del mismo dato se usa el prefijo 1. Los datos son ordenados tal como se muestra en el esquema.

* #### Interfaz con el usuario: 

       La interfaz con el usuario fue programada en python, usando la librería PyQt4. La librería PyQt4 se fundamenta en la programación de una interfaz en la cual cada elemento de la interfaz se le considera un widget y este puede ser manipulado a través de las funciones de la librería. Además, cuenta con la ventaja de que posee una aplicación, llamada PyQt designer, que permite diseñar el aspecto de la interfaz, por lo que la programación y el aspecto de la interfaz pueden ser trabajados de forma independiente.

La interfaz hecha para el proyecto se muestra a continuación:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image10.png)

Figura. Interfaz del sensor de posición

**Consiste en los siguientes elementos:**

* Barra de herramientas, con la cual se pueden hacer diversas tareas con la gráfica, como aplicar zoom, mover el área de vista, guardar la gráfica, entre otras.
* El canvas, sobre el cual es dibujada la gráfica.
* Dos bloques de texto para indicar el valor de la posición angular, tanto en el eje x como en el y.
* Tres indicadores tipo led y sus respectivos bloques de texto, los cuales indican al usuario si el dispositivo rotó \(se cayó\) en dirección del eje x y/o eje y, y además si se presenta un cambio brusco de la posición angular en alguna de las dos direcciones \(desestabilización\)
* Dos etiquetas \(Sleep Mode y filtro\) con sus respectivos indicadores tipo led, para indicar al usuario si el Sleep Mode y el Filtro se encuentran encendidos o apagados.
* Botón para activar el grid.

[IR A HOME](https://github.com/ChristianDosSantos/Proyectos_2/wiki)

