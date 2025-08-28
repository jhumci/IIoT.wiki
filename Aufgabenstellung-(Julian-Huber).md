# Einleitung

Im Rahmen dieser Abgabe zeigen Sie Ihr Verständnis für die Kernkonzepte des Industrial IoT, insbesondere die Erfassung, Übertragung, Speicherung und Analyse von Sensordaten in Echtzeit sowie deren Verschlüsselung und den Umgang mit Konfigurationsdaten. Sie werden einen Raspberry Pi Pico W Mikrocontroller z.B. mit MicroPython verwenden, um Sensordaten zu erfassen, diese über MQTT an eine zentrale Plattform zu senden und anschließend eine Echtzeitanalyse dieser Daten durchzuführen.

## Aufgabenstellung
Ihre Abgabe besteht aus drei Hauptkomponenten:

## Raspberry Pi Pico Firmware (MicroPython):
Entwicklung der Software für Ihren Raspberry Pi Pico W, die Sensorwerte erfasst und im vorgegebenen JSON-Format über MQTT an den zentralen Broker streamt. Die Firmware soll zudem eine REST-Schnittstelle zur Konfiguration bereitstellen, über den z.B. das Sende-Intervall angepasst werden kann.

## Datenbank und Analyse:
In einem Docker-Container, soll die Datenhaltung und Auswertung erfolgen. Anforderung hier ist, dass ein Container gestartet werden kann, der  sowohl die Daten aller verbundener Sensoren speichert als auch die eigenen Daten visualisiert.

## IT-Sicherheit und Plug-and-Play
Das System soll vom User einfach und mit minimalem Konfigurationsaufwand nutzbar und dennoch sicher sein. 


