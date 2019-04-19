  
		@page { size: 8.5in 11in; margin: 0.79in }  
		p { margin-bottom: 0.1in; line-height: 115%; background: transparent }  
	

**Análisis de operación del equipo**

 El diseño planteado consta de tres grandes etapas: acondicionamiento analógico de la señal; adquisición, pre-procesamiento y transmisión; y recepción e interfaz con el usuario. A continuación se explicará la implementación de cada una de ellas, detallando aspectos relevantes del hardware y/o software empleado.

* **Acondicionamiento analógico de la señal.**

 El objetivo de esta etapa consiste en preparar la señal a medir para ser detectada por un conversor analógico-digital. Las características de la misma son las siguientes:

*  Rango de 0 a 5V.

*  Componentes de frecuencias hasta 1 kHz.

*  Resistencia de salida apreciable.

 Debido a que el rango deseado coincide con el del ADC, no es necesario emplear conversores de nivel. Por otro lado, se asume que no existirá ruido significativo de frecuencias superiores al ancho de banda deseado, de modo que el error por alising no será significativo y se puede obviar la necesidad de limitar el espectro por filtrado. Sin embargo, debido a que la resistencia de salida de la fuente de la señal es desconocida, es necesario aislarla mediante un buffer. Asimismo, es recomendable proteger el ADC de sobrepicos de voltaje, de manera que es necesario agregar un limitador de voltaje posterior al buffer. Por lo tanto, el canal de acondicionamiento final solo debe tener dos sub-etapas tanto para las señales analógicas como digitales: aislamiento de la señal o buffer, y protección.

 Para el acondicionamiento de las señales analógicas, el buffer se puede lograr simplemente mediante un amplificador operacional en configuración seguidor de voltaje, el cual ofrece una impedancia de entrada alta y de salida muy pequeña. Dicha configuración se presenta a continuación.![](file:///tmp/lu14617onezia.tmp/lu14617onezjp_tmp_9a8dcb855df4332a.png)

  
  




  
  


**Figura X.**

 Como amplificador operacional se emplea el modelo LM324, el cual posee integrado cuatro dispositivos de este tipo. Debido a que desean dos canales, solo dos amplificadores serán empleados, quedando dos disponibles para futuros proyectos. Según la ficha técnica de este integrado, el mismo es capaz de operar hasta 32V unipolar, con ancho de banda unitario de 1 MHz, y corriente de salida de 20mA típico. Como se puede apreciar, las características de este dispositivo satisface holgadamente las necesidades planteadas anteriormente. La distribución de pines del mismo se presenta seguidamente.![](file:///tmp/lu14617onezia.tmp/lu14617onezjp_tmp_3a202fb7dd7656d7.png)

  
  


  
  


  
  


  
  


  
  


**Figura X**

 Para el caso digital, el buffer a emplear es un circuito negador. El mismo se encuentra implementado en el integrado HD74LS04P. De acuerdo a la ficha técnica, éste cuenta con seis con negadores lógicos de 5V, con corriente máxima de salida de 6.6mA, y retardo por propagación de 15ns. Como se puede apreciar, las características de este dispositivo satisface holgadamente las necesidades planteadas anteriormente. La distribución de pines del mismo se presenta seguidamente.![](file:///tmp/lu14617onezia.tmp/lu14617onezjp_tmp_6c3ea4a1ae3b1d19.png)

  
  


  
  


  
  


  
  


  
  


**Figura X**

 Para la subetapa de protección se plantea emplear un simple limitador de voltaje con diodo zener. En este caso se emplea el modelo BZX55C, el cual tiene un voltaje de conducción de 3V y una corriente máxima de 5mA. A pesar de limitar a un valor menor a los 5V, este circuito permite evitar que ciertos imprevistos generen daños irreversibles en los ADC integrados al microcontrolador. El circuito emplear se presenta a continuación

![](file:///tmp/lu14617onezia.tmp/lu14617onezjp_tmp_8e62ed099fc71a9c.png)

**Figura X**

 Finalmente, el circuito final a emplear es el siguiente:

![](file:///tmp/lu14617onezia.tmp/lu14617onezjp_tmp_e1ffe2717fbed3fc.png)

**Figura X**

  
  


* **Pre-procesamiento y transmisión.**

**/\*Explicar codigo del micro \*/**

  
  


  
  


  
  


* **Recepción e interfaz con el usuario.**

  
  


  
  




