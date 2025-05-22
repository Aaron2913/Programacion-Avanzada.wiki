# Consulta Hilos Virtuales
### Que es un Hilo virtual ?
Un hilo virtual en Java es un tipo de hilo que no está vinculado directamente a un hilo del sistema operativo. A diferencia de los hilos tradicionales, los hilos virtuales se gestionan de manera eficiente, permitiendo que el entorno de ejecución de Java suspenda un hilo cuando realiza operaciones de E/S bloqueantes, liberando así el hilo del sistema operativo para otros hilos virtuales. Esto permite manejar miles o millones de hilos de manera más eficiente sin agotar los recursos del sistema.

A diferencia de los hilos de plataforma, los hilos virtuales suelen tener una pila de llamadas superficiales, que realizan tan solo una llamada de cliente HTTP o una consulta JDBC. Si bien los hilos virtuales admiten variables locales de hilo y variables locales de hilo heredables, conviene considerar su uso con cuidado, ya que una sola JVM puede admitir millones de hilos virtuales.

### Carrier threads vs virtual threads
Los hilos de plataforma se implementan como envoltorios de un hilo del sistema operativo (hilo del SO). Los hilos virtuales se ejecutan sobre los hilos de plataforma . Estos hilos utilizan mucha memoria del sistema y son programados por la capa del sistema operativo. Los hilos virtuales se crean como objetos ligeros en el montón de Java.
### Porque utlizar hilos virtuales ?
Utilice subprocesos virtuales en aplicaciones concurrentes de alto rendimiento, especialmente en aquellas que constan de un gran número de tareas simultáneas que pasan gran parte de su tiempo en espera. Las aplicaciones de servidor son ejemplos de aplicaciones de alto rendimiento porque suelen gestionar numerosas solicitudes de cliente que realizan operaciones de E/S bloqueantes, como la obtención de recursos.

Los hilos virtuales no son más rápidos; no ejecutan código a mayor velocidad que los hilos de la plataforma. Su objetivo es proporcionar escalabilidad (mayor rendimiento), no velocidad (menor latencia).
### Creación de un hilo virtual con la clase Thread y la interfaz Thread.Builder
Llama alThread.ofVirtual()método para crear una instancia deThread.Builderpara crear hilos virtuales.

El siguiente ejemplo crea e inicia un hilo virtual que imprime un mensaje. Llama al métodojoinMétodo para esperar a que finalice el hilo virtual. (Esto permite ver el mensaje impreso antes de que finalice el hilo principal).

```java
Thread thread = Thread.ofVirtual().start(() -> System.out.println("Hello"));
thread.join();
```
 le permite crear hilos con común Propiedades de hilo como el nombre del hilo. El Thread.Constructor.OfPlatform subinterface crea hilos de plataforma mientras Thread.Builder.OfVirtual crea hilos virtuales.
### Concurrecia Estructurada
La concurrencia estructurada trata los grupos de tareas relacionadas que se ejecutan en diferentes subprocesos como una sola unidad de trabajo, lo que agiliza el manejo y la cancelación de errores, mejora la confiabilidad y optimiza la observabilidad.

La clase principal de la API de concurrencia estructurada es StructuredTaskScope en el java.util.concurrent  Paquete. Esta clase permite coordinar un grupo de subtareas simultáneamente como una unidad. Con unStructuredTaskScopePor ejemplo, se bifurca cada subtarea, que las ejecuta en su propio hilo individual. Después, se unen como una unidad. Como resultado,StructuredTaskScopeGarantiza que las subtareas se completen antes de que continúe la tarea principal. Alternativamente, puede especificar que la aplicación continúe cuando una subtarea se complete correctamente.
### Opinion Personal
Los hilos virtuales representan el futuro de la concurrencia en Java: son ligeros, escalables y simplifican mucho el desarrollo de aplicaciones concurrentes. Combinados con la concurrencia estructurada, permiten escribir código más claro, seguro y fácil de mantener. A futuro, serán una herramienta esencial para construir aplicaciones modernas y eficientes
