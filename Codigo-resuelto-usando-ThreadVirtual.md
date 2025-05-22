```java
// Main.java
package org.example;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) throws IOException, InterruptedException {
        List<String> urls = Procesos.readUrls("urls_parcial1.txt");
        List<Thread> threads = new ArrayList<>();
        List<LectorUrl> processors = new ArrayList<>();

        for (String url : urls) {
            LectorUrl processor = new LectorUrl(url);
            Thread thread = Thread.startVirtualThread(processor); // 🧵 Hilo virtual
            threads.add(thread);
            processors.add(processor);
        }

        for (Thread t : threads) t.join(); // Esperamos a que todos terminen

        Procesos.writeResults("resultados.csv", processors);
        System.out.println("-El archivo csv se ha generado correctamente.");
    }
}
package org.example;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;
import java.util.HashSet;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class LectorUrl implements Runnable {
    private final String url;
    private int internalLinks = 0;

    public LectorUrl(String url) {
        this.url = url;
    }

    @Override
    public void run() {
        try {
            URL urlObj = new URL(url);
            BufferedReader reader = new BufferedReader(new InputStreamReader(urlObj.openStream()));
            String line;
            StringBuilder html = new StringBuilder();

            while ((line = reader.readLine()) != null) {
                html.append(line);
            }
            reader.close();

            String domain = Procesos.getDomainName(url);
            Set<String> internalUrls = new HashSet<>();

            Pattern pattern = Pattern.compile("href=[\"'](http[s]?://[^\"']+)[\"']");
            Matcher matcher = pattern.matcher(html.toString());

            while (matcher.find()) {
                String foundUrl = matcher.group(1);
                if (foundUrl.contains(domain)) {
                    internalUrls.add(foundUrl);
                }
            }

            internalLinks = internalUrls.size();
        } catch (Exception e) {
            internalLinks = -1;
        }
    }

    public String getUrl() {
        return url;
    }

    public int getInternalLinks() {
        return internalLinks;
    }
}
package org.example;

import java.io.*;
import java.net.URI;
import java.util.*;

public class Procesos {
    public static List<String> readUrls(String path) throws IOException {
        return new ArrayList<>(new HashSet<>(
            java.nio.file.Files.readAllLines(new File(path).toPath())
        ));
    }

    public static void writeResults(String path, List<LectorUrl> results) throws IOException {
        try (PrintWriter writer = new PrintWriter(path)) {
            writer.println("URL,CantidadInternas");
            for (LectorUrl p : results) {
                writer.printf("%s,%d%n", p.getUrl(), p.getInternalLinks());
            }
        }
    }

    public static String getDomainName(String url) {
        try {
            URI uri = new URI(url);
            return uri.getHost() != null ? uri.getHost().replace("www.", "") : "";
        } catch (Exception e) {
            return "";
        }
    }
}
```