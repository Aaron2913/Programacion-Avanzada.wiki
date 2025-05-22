```java
// App.java
package org.webscan;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class App {
    public static void main(String[] args) throws IOException, InterruptedException {
        List<String> urls = UtilidadesWeb.cargarUrls("urls_parcial1.txt");
        List<TareaUrl> tareas = new ArrayList<>();
        List<Thread> hilos = new ArrayList<>();

        for (String direccion : urls) {
            TareaUrl tarea = new TareaUrl(direccion);
            Thread hilo = Thread.startVirtualThread(tarea); // 🧵 Hilo virtual
            tareas.add(tarea);
            hilos.add(hilo);
        }

        for (Thread hilo : hilos) hilo.join();

        UtilidadesWeb.exportarResultados("resultados.csv", tareas);
        System.out.println("✅ Resultados guardados correctamente en el archivo CSV.");
    }
}
```
```java
// TareaUrl.java
package org.webscan;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;
import java.util.HashSet;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class TareaUrl implements Runnable {
    private final String direccion;
    private int enlacesInternos;

    public TareaUrl(String direccion) {
        this.direccion = direccion;
    }

    @Override
    public void run() {
        try {
            URL pagina = new URL(direccion);
            BufferedReader lector = new BufferedReader(new InputStreamReader(pagina.openStream()));
            StringBuilder contenido = new StringBuilder();
            String linea;

            while ((linea = lector.readLine()) != null) {
                contenido.append(linea);
            }
            lector.close();

            String dominio = UtilidadesWeb.extraerDominio(direccion);
            Pattern patron = Pattern.compile("href\\s*=\\s*['\"](https?://[^'\"]+)['\"]");
            Matcher matcher = patron.matcher(contenido.toString());

            Set<String> encontrados = new HashSet<>();
            while (matcher.find()) {
                String urlEncontrada = matcher.group(1);
                if (urlEncontrada.contains(dominio)) {
                    encontrados.add(urlEncontrada);
                }
            }

            enlacesInternos = encontrados.size();
        } catch (Exception e) {
            enlacesInternos = -1;
        }
    }

    public String getDireccion() {
        return direccion;
    }

    public int getEnlacesInternos() {
        return enlacesInternos;
    }
}
```
```java
// UtilidadesWeb.java
package org.webscan;

import java.io.*;
import java.net.URI;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.*;

public class UtilidadesWeb {

    public static List<String> cargarUrls(String archivo) throws IOException {
        Set<String> conjunto = new HashSet<>(Files.readAllLines(Paths.get(archivo)));
        return new ArrayList<>(conjunto);
    }

    public static void exportarResultados(String destino, List<TareaUrl> tareas) throws IOException {
        try (PrintWriter pw = new PrintWriter(destino)) {
            pw.println("URL,EnlacesInternos");
            for (TareaUrl tarea : tareas) {
                pw.printf("%s,%d%n", tarea.getDireccion(), tarea.getEnlacesInternos());
            }
        }
    }

    public static String extraerDominio(String url) {
        try {
            URI uri = new URI(url);
            String host = uri.getHost();
            return host != null ? host.replaceFirst("^www\\.", "") : "";
        } catch (Exception e) {
            return "";
        }
    }
}
```