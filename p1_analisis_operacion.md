## Análisis de operación del equipo

El diseño planteado consta de tres grandes etapas: acondicionamiento analógico de la señal; adquisición, pre-procesamiento y transmisión; y recepción e interfaz con el usuario. A continuación se explicará la implementación de cada una de ellas, detallando aspectos relevantes del hardware y/o software empleado.

#### **Acondicionamiento analógico de la señal.**

El objetivo de esta etapa consiste en preparar la señal a medir para ser detectada por un conversor analógico-digital. Las características de la misma son las siguientes:

* Rango de 0 a 5V.

* Componentes de frecuencias hasta 1 kHz.

* Resistencia de salida apreciable.

Debido a que el rango deseado coincide con el del ADC, no es necesario emplear conversores de nivel. Por otro lado, se asume que no existirá ruido significativo de frecuencias superiores al ancho de banda deseado, de modo que el error por alising no será significativo y se puede obviar la necesidad de limitar el espectro por filtrado. Sin embargo, debido a que la resistencia de salida de la fuente de la señal es desconocida, es necesario aislarla mediante un buffer. Asimismo, es recomendable proteger el ADC de sobrepicos de voltaje, de manera que es necesario agregar un limitador de voltaje posterior al buffer. Por lo tanto, el canal de acondicionamiento final solo debe tener dos sub-etapas tanto para las señales analógicas como digitales: aislamiento de la señal o buffer, y protección.

Para el acondicionamiento de las señales analógicas, el buffer se puede lograr simplemente mediante un amplificador operacional en configuración seguidor de voltaje, el cual ofrece una impedancia de entrada alta y de salida muy pequeña. Dicha configuración se presenta a continuación.

![](https://lh4.googleusercontent.com/WyqYDEgI9RzbqHE6lbRQDOoe0VqAx7ieg8ZqT2uhhlh-q9453mfA5hDnQ5D-5NPVMNukUWbhYrcUm4R7alEhbdWuIi8rErneHdFJkQj6mha0-XVgO4GhhBPoaHOMEbmb5_1ZMNle)

Como amplificador operacional se emplea el modelo LM324, el cual posee integrado cuatro dispositivos de este tipo. Debido a que desean dos canales, solo dos amplificadores serán empleados, quedando dos disponibles para futuros proyectos. Según la ficha técnica de este integrado, el mismo es capaz de operar hasta 32V unipolar, con ancho de banda unitario de 1 MHz, y corriente de salida de 20mA típico. Como se puede apreciar, las características de este dispositivo satisface holgadamente las necesidades planteadas anteriormente. La distribución de pines del mismo se presenta seguidamente.

![](https://lh3.googleusercontent.com/L0H6ypBSNqlNnY8hVGzS36kaGSIDdSiYqR46t6g2-zzsA0vrl9X1zVqK1Bdv1AvWl1Xs3tqzT0JVabF32MwAo_fm2sHPaIKQmZp25_oM6RACQZIMz6lV5C0r1oFSc4RUW05Qajn6)

Para el caso digital, el buffer a emplear es un circuito negador. El mismo se encuentra implementado en el integrado HD74LS04P. De acuerdo a la ficha técnica, éste cuenta con seis con negadores lógicos de 5V, con corriente máxima de salida de 6.6mA, y retardo por propagación de 15ns. Como se puede apreciar, las características de este dispositivo satisface holgadamente las necesidades planteadas anteriormente. La distribución de pines del mismo se presenta seguidamente.

![](https://lh4.googleusercontent.com/CPtBsW6XdgK2rL4XeiZ4LaW0heFIi5OLePF2PDoxv3kLVTpe_AxGUFGmJlmHA-T9HBSMPjEO6DvlVvxhzT5iwFTEoiYH-eUWp1dkZB0HwnK79ZHNqevy3z3vPxs-Y-Dw9qQApVQm)

Para la subetapa de protección se plantea emplear un simple limitador de voltaje con diodo zener. En este caso se emplea el modelo BZX55C, el cual tiene un voltaje de conducción de 3V y una corriente máxima de 5mA. A pesar de limitar a un valor menor a los 5V, este circuito permite evitar que ciertos imprevistos generen daños irreversibles en los ADC integrados al microcontrolador. El circuito emplear se presenta a continuación

![](https://lh5.googleusercontent.com/pcNmoNuhiiwev3kxAsKWLpkQazzBFO2fnP2waDn5JZwGmqG6XLCLb-UjTTzvGmAAis7NqEJs5Eh4HEozf83EwtfoH7CvnQEDN5rxnBAW125bYIYHDhoeAW-aOt3qccXcTe6-8ET5)

Finalmente, el circuito final a emplear es el siguiente:

![](https://lh5.googleusercontent.com/ZSMbeBxwTAA7ihpZdDDXiHrvSD8FFXmdcibJI-Re_bNKgc1JeAbvFe19y7cFiweQf7ChyhYJlYUwZT9x2gb_vzCzuWi87R4uhw9T166YPZTNx3mBabDDnaObQsZ4alXBNTpLv4yI)

#### Adquisión, pre-procesamiento y transmisión.

Esta etapa se implementa mediante el uso de un microcontrolador freescale DemoQE128. Para ello se hace uso de los módulos integrados: convertidor análogico digital de 12 bits para la adquisión y muestreo, y el módulo serial UART para la transmisión de la información obtenida hacia un ordenador. La implementación final se realizó mediante un software embebido que le permite al microcontrolador mencionado realizar tareas necesarias para cumplir con los objetivos planteados. A continuación se presenta una breve descripción del software desarrollado para esta etapa.

* **Adquisión:** para representar las señales analógicas se creen variables de 16 bits del tipo _unsigned short, \_en ellas se guardan los resultados de las lecturas de los ADC, para lo cual se emplean las funciones definidas por el fabricante del MCU \_MeasureChan _\(ordena una conversión y guarda el resultado en un buffer\) y _GetChanValue _\(pasa el resultado del buffer a la variable indicada\). Para las señales binarias se emplea el GPIO del MCU, y los mismos son leídos mediante la función estándar _GetVal_.
* **Pre-procesamiento:** para poder enviar de manera eficiente y segura los dos canales digitales y analógicos codificados es necesario desarrollar un protocolo de comunicación de enlace. El protocolo empleado fue desarrollado en conjunto, el mismo transmite paquetes de un byte cada uno mediante la siguiente convención:

| 00  -        ChAn0\[11:6\] | 1 -  X  -     ChAn0\[5:0\] | 1 - ChDig0 -  ChAn1\[11:6\] | 1 - ChDig1 -  ChAn1\[5:0\] |
| :--- | :--- | :--- | :--- |


Para construir los paquetes se emplea una variable de 32 bits _unsigned long_, en la cual  mediante una función \_make\_packet \_contruye la estructura indicada. La data codificada en la variable de 32 bits mencionada corresponde a la información final a transmitir.

* **Transmisión: **para transmitir la información codificada, se emplea la función estándar \_SendBlock, \_la cual permite enviar un bloque de un número definido de bytes. De este modo, dicha función se encarga de enviar los cuatro bytes de la información codificada siguiendo el protocolo UART.

#### Recepción e interfaz con el usuario.

La interfaz fue programada en python usando la librería PyQt4. El diseño consta de una barra de navegación en la región superior en la que se pueden realizar diversas funciones como realizar zoom, guardar una captura, etc. En la región central se encuentra el canvas en el cual se grafican los datos provenientes del Demoqe128. En la región inferior se encuentran los checkbox para la selección de canales y el grid, y los menús desplegables para la selección de la escala de tiempo y amplitud.

El diseño de la interfaz de usuario se muestra a continuación:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/import1.png)

[IR A HOME](https://github.com/ChristianDosSantos/Proyectos_2/wiki)

