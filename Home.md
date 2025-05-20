# Consulta Hilos Virtuales
### Que es un Hilo virtual ?


Al igual que un hilo de plataforma, un hilo virtual también es una instancia de java.lang.Thread Sin embargo, un hilo virtual no está vinculado a un hilo específico del sistema operativo. Un hilo virtual sigue ejecutando código en un hilo del sistema operativo. Sin embargo, cuando el código que se ejecuta en un hilo virtual invoca una operación de E/S de bloqueo, el entorno de ejecución de Java suspende el hilo virtual hasta que pueda reanudarse. El hilo del sistema operativo asociado con el hilo virtual suspendido ahora puede realizar operaciones para otros hilos virtuales.

Los hilos virtuales se implementan de forma similar a la memoria virtual. Para simular una gran cantidad de memoria, un sistema operativo asigna un gran espacio de direcciones virtuales a una cantidad limitada de RAM. De igual forma, para simular una gran cantidad de hilos, el entorno de ejecución de Java asigna una gran cantidad de hilos virtuales a una pequeña cantidad de hilos del sistema operativo.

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

