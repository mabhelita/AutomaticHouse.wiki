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

###**1.6.1.2. Arduino Ethernet Shield**

La Arduino Ethernet Shield conecta la placa Arduino a Internet en cuestión de minutos. Sólo tiene que conectar este módulo en la placa Arduino, conectarlo a la red con un RJ45 cable (no incluido) y seguir algunas instrucciones sencillas para empezar a controlar su mundo a través de Internet. Como siempre con Arduino, todos los elementos de la plataforma - hardware, software y documentación son de libre acceso y de fuente abierta. Esto significa que puede aprender exactamente cómo se hace y utilizar su diseño como punto de partida para sus propios circuitos.

##**1.6.2. Sensores**

Un sensor es un dispositivo capaz de detectar magnitudes físicas o químicas, llamadas variables de instrumentación, y transformarlas en variables eléctricas

###**LM35**
El LM35 es un sensor de temperatura con una precisión calibrada de 1 ºC. Su rango de medición abarca desde -55 °C hasta 150 °C. La salida es lineal y cada grado Celsius equivale a 10 mV. El LM35 no requiere de circuitos adicionales para calibrarlo externamente. La baja impedancia de salida, su salida lineal y su precisa calibración hace posible que esté integrado sea instalado fácilmente en un circuito de control. Debido a su baja corriente de alimentación se produce un efecto de auto calentamiento muy reducido. Se encuentra en diferentes tipos de encapsulado, el más común es el TO-92, utilizada por transistores de baja potencia.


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


