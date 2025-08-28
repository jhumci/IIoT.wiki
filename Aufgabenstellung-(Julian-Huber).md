# Einleitung
Im Rahmen dieser Abgabe zeigen Sie Ihr Verständnis für die Kernkonzepte des Industrial IoT, insbesondere die Erfassung, Übertragung, Speicherung und Analyse von Sensordaten in Echtzeit sowie deren Verschlüsselung und den Umgang mit Konfigurationsdaten. Sie werden einen Raspberry Pi Pico W Mikrocontroller mit MicroPython verwenden, um Sensordaten zu erfassen, diese über MQTT an eine zentrale Plattform zu senden und anschließend eine Echtzeitanalyse dieser Daten durchzuführen.

## Aufgabenstellung
Ihre Abgabe besteht aus zwei Hauptkomponenten:

## Raspberry Pi Pico Firmware (MicroPython):
Entwicklung der Software für Ihren Raspberry Pi Pico W, die Sensorwerte erfasst und im vorgegebenen JSON-Format über MQTT an den zentralen Broker streamt. Die Firmware soll zudem eine grundlegende Weboberfläche (oder REST-API) zur Konfiguration bereitstellen.

## Echtzeitanalyse-Skript:
Entwicklung eines Python-Skripts zur Abfrage der Sensordaten von der zentralen API und Durchführung einer Echtzeitanalyse, inklusive einfacher prädiktiver Elemente oder Anomalieerkennung.

## Ordnerstruktur für die Abgabe
Bitte organisieren Sie Ihre Abgabe in der folgenden Struktur. Dies hilft uns bei der Bewertung und gewährleistet, dass alle notwendigen Dateien vorhanden sind.

```plaintext
.
├── README.md
├── .gitignore                      // Wichtig! Schließt config.py und .env aus
├── pico_firmware/
│   ├── main.py                     // Hauptskript, das auf dem Pico ausgeführt wird
│   ├── boot.py                     // (Optional) Für den Start von Diensten wie WLAN
│   ├── lib/                        // Ordner für Bibliotheken und Module
│   │   ├── sensor_handler.py       // Beispiel für ein eigenes Sensormodul
│   │   └── umqtt/                    // Beispiel für eine externe MQTT-Bibliothek
│   ├── config.py                   // Enthält Ihre geheimen Daten (wird von Git ignoriert)
│   └── config.py.example           // Vorlage für die config.py-Datei (wird eingecheckt)
├── data_analysis/
│   ├── real_time_analysis.py       // Ihr Haupt-Analyse-Skript
│   ├── requirements.txt            // Benötigte Python-Pakete für die Analyse
│   └── analysis_report.ipynb       // (Optional) Jupyter Notebook für detaillierte Analyse
└── doc/
    └── architecture_sketch.png     // (Optional) Skizze Ihrer Lösung/Datenflusses
```

## Bewertungskatalog (Grading Rubric)

Die Bewertung erfolgt anhand der folgenden Kriterien und Gewichtungen, um maximale Transparenz zu gewährleisten.


