## Resultados experimentales

* **Graficación de las posiciones angulares y comprobación de la alarma de caída:**

Luego de rotar el acelerómetro aproximadamente 30° en ambas direcciones se observó lo siguiente:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image5.png)  
Figura. Respuesta del sensor de posición ante rotación en el eje X

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image31.png)  
Figura. Respuesta del sensor de posición ante rotación en el eje Y

Como se puede apreciar en las gráficas el valor mostrado es aproximadamente 30° para ambos casos y tanto el indicador led como el bloque de texto indican que el dispositivo sufrió una caída en la posición respectiva. Por lo tanto, se considera lograda esta prueba.

* **Indicador de desestabilización:**

Posterior a agitar el acelerómetro en dirección a ambos ejes se observó lo siguiente:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image15.png)  
Figura. Respuesta del sensor de posición ante cambios bruscos de la posición angular

Se observa en la figura que el programa avisa al usuario tanto con el indicador led como con el bloque de texto que se produjo una desestabilización del equipo tal como era esperado.

* **Cambio de estado del filtro y Sleep Mode y su notificación al usuario:**

Al presionar los botones para la desactivación del filtro y la activación del Sleep Mode se observó lo siguiente:

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image2.png)  
Figura. Sensor de Posiciòn sin filtro

![](https://raw.githubusercontent.com/wiki/ChristianDosSantos/Proyectos_2/assets/p2/image7.png)  
Figura. Sensor de posición con Sleep Mode activado

Tal como es apreciado en las gráficas al presionar el respectivo botón se produce un cambio de estado ya sea en el estado del Sleep Mode o el filtro, el cual es indicado al usuario y tiene correspondencia con lo observado en las gráficas. En el caso del Sleep Mode se observa que cuando está activo el acelerómetro deja de funcionar y ambas posiciones angulares se fijan en 0º. Por otra parte, cuando el filtro está desactivado se aprecia un incremento del ruido en las señales graficadas. Estos resultados se corresponden con lo esperado, por lo que se considera el diseño exitoso.

[IR A HOME](https://github.com/ChristianDosSantos/Proyectos_2/wiki)

