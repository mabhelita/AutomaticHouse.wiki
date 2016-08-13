# **CASA DOMÓTICA**

***
## **1.1. AUTORES DEL PROYECTO**
*    Mabel Vega Quispe
, E-mail			:   mabhexita@gmail.com
*   Sandra Apaza Román
, E-mail			:   sandraapzaroman@gmail.com
*    Jaime Navarro cruz
, E-mail			:   jaimenavarrocruz@gmail.com

***
##**1.2. REALIDAD PROBLEMÁTICA**

En los últimos años la contaminación ambiental ha ido incrementando a nivel mundial por diversos factores como la contaminación energética causada por el excesivo consumo de energía ha crecido del 45% en 1990 al 88.8% en junio de 2011,Y además la factura mensual de los usuarios ha ido incrementada ya sea porque las tarifas subieron o los usuarios hicieron mal uso de este recurso porque  existen personas que dejan encendido sus luces en sus hogares aun cuando no es necesario o por descuido cuando están fuera de casa.
Todo esto hizo que el clima este en cambios drásticos constantemente llegando a veces  a temperatura muy bajas y otras veces a demasiadas altas siendo estas insoportables para los seres vivos principalmente en el aspecto de salud.
***
##**1.3. FORMULACIÓN DEL PROBLEMA**
Deficientes medios de monitorio del alumbrado eléctrico en un domicilio y mala gestión en los apoyos en las temporadas de friaje.

***
## **1.4. OBJETIVOS**

### **1.4.1. Objetivo general**

Implementar un prototipo de una casa domótica que automatiza el control de alumbrado eléctrico, la calefacción y ventilador de acuerdo a la intensidad de la luz  la temperatura del ambiente según corresponda controlado desde una aplicación móvil.

### **1.4.2. Objetivos específicos**
* Realizar el prototipo (maqueta)
* Capturar la temperatura y la luminosidad del ambiente (casa)
* Encender los focos, calefacción y ventilador automáticamente de la vivienda según los datos obtenidos por los sensores
* Desarrollar la aplicación móvil para controlar las luces, calefacción y ventilador manualmente
* Validar la funcionalidad con los usuarios 

***

## **1.5. JUSTIFICACIÓN**
Actualmente el alumbrado eléctrico en una vivienda no se puede controlar de manera automática y tampoco se puede encender el ventilador y calefacción de acuerdo a la temperatura.
Estas razones son las que motiva a implementar un prototipo de una casa domótica automatizando la parte del encendido de las luces, ventilador y calefacción de acuerdo a los datos capturados por los sensores y además podrá ser controlado manualmente de cualquier lugar desde un aplicativo móvil a través de internet. 

***
##**1.6. MARCO TEÓRICO**
###**1.6.1. Tecnología Arduino**
Arduino es una plataforma de hardware de código abierto, basada en una sencilla placa con entradas y salidas, analógicas y digitales. El hardware consiste en una placa de circuito impreso con un microcontrolador, usualmente Atmel AVR, puertos digitales y analógicos de entrada/salida los cuales pueden conectarse a placas de expansión (shields) que amplían las características de funcionamiento de la placa arduino. Asimismo posee un puerto de conexión USB desde donde se puede alimentar la placa y establecer comunicación serial con el computador.

###**1.6.1.1. Arduino UNO**
Arduino Uno es una placa electrónica basada en el microcontrolador ATmega328. Cuenta con 14 entradas/salidas digitales, de las cuales 6 se pueden utilizar como salidas PWM (Modulación por ancho de pulsos) y otras 6 son entradas analógicas. Además, incluye un resonador cerámico de 16 MHz, un conector USB, un conector de alimentación, una cabecera ICSP y un botón de reseteado. La placa incluye todo lo necesario para que el microcontrolador haga su trabajo, basta conectarla a un ordenador con un cable USB o a la corriente eléctrica a través de un transformador.

**Características del Arduino Uno**
* Microcontrolador:	ATmega328 
* Voltage: 5V 
* Voltage entrada (recomendado): 7-12V 
* Voltage entrada (limites): 6-20V 
* Digital I/O Pins: 14 (de los cuales 6 son salida PWM) 
* Entradas Analogicas: 6 
* DC Current per I/O Pin: 40 mA 
* DC Current parar 3.3V Pin: 50 mA 
* Flash Memory: 32 KB (ATmega328) de los cuales 0.5 KB son utilizados para el arranque 
* SRAM: 2 KB (ATmega328) 
* EEPROM: 1 KB (ATmega328) 
* Clock Speed: 16 MHz

![arduino uno](https://github.com/mabhelita/AutomaticHouse/blob/master/fatos%20del%20avance/arduino.png)

###**1.6.1.2. Arduino Ethernet Shield**

La Arduino Ethernet Shield conecta la placa Arduino a Internet en cuestión de minutos. Sólo tiene que conectar este módulo en la placa Arduino, conectarlo a la red con un RJ45 cable (no incluido) y seguir algunas instrucciones sencillas para empezar a controlar su mundo a través de Internet. Como siempre con Arduino, todos los elementos de la plataforma - hardware, software y documentación son de libre acceso y de fuente abierta. Esto significa que puede aprender exactamente cómo se hace y utilizar su diseño como punto de partida para sus propios circuitos.
![ethernet shield](https://github.com/mabhelita/AutomaticHouse/blob/master/fatos%20del%20avance/athernet.jpg)

###**1.6.2. Sensores**

Un sensor es un dispositivo capaz de detectar magnitudes físicas o químicas, llamadas variables de instrumentación, y transformarlas en variables eléctricas

###**1.6.2.1. LM35**
El LM35 es un sensor de temperatura con una precisión calibrada de 1 ºC. Su rango de medición abarca desde -55 °C hasta 150 °C. La salida es lineal y cada grado Celsius equivale a 10 mV. El LM35 no requiere de circuitos adicionales para calibrarlo externamente. La baja impedancia de salida, su salida lineal y su precisa calibración hace posible que esté integrado sea instalado fácilmente en un circuito de control. Debido a su baja corriente de alimentación se produce un efecto de auto calentamiento muy reducido. Se encuentra en diferentes tipos de encapsulado, el más común es el TO-92, utilizada por transistores de baja potencia.

![lm35](https://github.com/mabhelita/AutomaticHouse/blob/master/fatos%20del%20avance/LM35.jpg)

###**1.6.2.1. LDR**
Una fotorresistencia es un componente electrónico cuya resistencia disminuye con el aumento de intensidad de luz incidente. Puede también ser llamado fotorresistor, fotoconductor, célula fotoeléctrica o resistor dependiente de la luz, cuyas siglas, LDR, se originan de su nombre en inglés light-dependent resistor. Su cuerpo está formado por una célula fotorreceptora y dos patillas. En la siguiente imagen se muestra su símbolo eléctrico.

![ldr](https://github.com/mabhelita/AutomaticHouse/blob/master/fatos%20del%20avance/LDR.jpg)
 
###**1.6.3. Lenguaje e interfaz de programación**
###**1.6.3. JavaScript**
JavaScript (abreviado comúnmente JS) es un lenguaje de programación interpretado, dialecto del estándar ECMAScript. Se define como orientado a objetos, basado en prototipos, imperativo, débilmente tipado y dinámico.
###**1.6.3.2. Php**
PHP es un lenguaje de programación de uso general de código del lado del servidor originalmente diseñado para el desarrollo web de contenido dinámico. Fue uno de los primeros lenguajes de programación del lado del servidor que se podían incorporar directamente en el documento HTML en lugar de llamar a un archivo externo que procese los datos. Puede ser usado en la mayoría de los servidores web al igual que en casi todos los sistemas operativos y plataformas sin ningún costo finalmente diseñado para el desarrollo web de contenido dinámico.
###**1.6.3.3. Intelxdk**
Intel XDK es una herramienta para desarrollar apps cross-plataform utilizando HTML5. Con XDK, los desarrolladores pueden programar usando tecnologías estándar como HTML5 y desde una misma base de código generar apps para distintas plataformas. Con XDK es posible construir apps para las siguientes plataformas:

Aplicaciones móviles: iOS, Android (nativo, Cordova, Crosswalk), Windows 8 Store, Windows Phone 8, Tizen, y Nook.
El XDK cuenta con un ambiente de desarrollo que permite emular apps en dispositivos virtuales para darse cuenta de cómo se verá su app en distintos dispositivos (iPhone, Microsoft Surface, Google Nexus, entre otros).
##**1.6.4. Cloud Computing**
La computación en la nube hace que sea posible para los usuarios acceder a datos, aplicaciones y servicios en Internet. La nube elimina la necesidad de hardware costoso como discos duros y servidores y les permite a los usuarios trabajar desde cualquier lugar. Más del 90% de las empresas ya están utilizando tecnología en la nube en entornos públicos, privados o híbridos. Beneficios de la computación en la nube incluyen:
Flexibilidad: escale hacia cualquier dirección rápidamente para satisfacer la demanda de computación
Accesibilidad: pague solo por lo que usa y minimice los costos de hardware y TI
Disponibilidad: obtenga acceso 24/7 al sistema en la nube desde cualquier lugar y dispositivo
Simplicidad: libere a TI de la gestión de servidores y la actualización de software
###**1.6.4.1.Ubidots**
Ubidots es un servicio en la nube que te permite almacenar y analizar información de sensores en tiempo real. Podrás crear aplicaciones para el Internet de las Cosas sin necesidad de tener conocimientos en programación web o bases de datos; basta con hacer alguno de nuestros tutoriales y estarás en capacidad de crear proyectos que antes hubieras creído imposibles.
***
### **Requerimientos Funcionales**
* Al acceder a la aplicación se podrá abrir la puerta como también cerrarlo, encender y apagar la luz de los diferentes ambientes de una casa y del mismo modo podrá informar sobre algún acontecimiento sospechoso a través de una alarma.
* El usuario podrá acceder desde cualquier lugar para controlar la alarma, pero para la puerta y la luz solo se podrá acceder del mismo lugar.
* **Compatibilidad:** 
La aplicación móvil a desarrollar funcionara en dispositivos que cuenten con la plataforma Android.
* **Uso:** 
La aplicación a desarrollar no será libre debido a que la aplicación necesitara de la conexión e implementación con el Arduino para su funcionamiento.

***

### **Requerimientos no funcionales:**
* El dispositivo requiere conexión a Internet para el control de la casa domótica 

***
##**1.7. CONCLUSION**
La realización de este proyecto permitirá mejorar el uso de la energía eléctrica y disminuirá el costo de factura mensual.
Las herramientas que se escogieron para el proyecto son económicamente asequibles y su arquitectura es fácil de entender.


***

