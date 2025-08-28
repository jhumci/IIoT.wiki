# Einleitung
Im Rahmen dieser Abgabe zeigen Sie Ihr Verständnis für die Kernkonzepte des Industrial IoT, insbesondere die Erfassung, Übertragung, Speicherung und Analyse von Sensordaten in Echtzeit sowie deren Verschlüsselung und den Umgang mit Konfigurationsdaten. 

Im ersten Teil der Vorlesung von Julian Huber, werden wir Grundkonzepte und Technologien des IIoT behandeln und mit einem Mikrocontroller (z.B. Raspberry Pi Pico W) kennenlernen. Im zweiten Teil der Vorlesung von Thomas Konecny, werden die Themen aufgegriffen und mit modernen Operational-Technologien (Beckhoff SPS, AWS-Cloud) vertieft.

:::{.callout-warning}
**Wichtig:** Diese Abgabe ist eine Gruppenarbeit. Sie können die Aufgabenstellung alleine oder in einer Gruppe von bis zu drei Personen bearbeiten. Bitte geben Sie bei der Abgabe die Namen aller Gruppenmitglieder an.
:::


## Storyline
Sie sind Teil eines Teams, das eine IoT-Lösung für die Überwachung von Umwelungsbedingungen in einer Produktionsanlage entwickelt. Ihre Aufgabe ist es, eine Lösung zu entwerfen und zu implementieren, die Sensordaten erfasst, diese sicher überträgt und in Echtzeit analysiert, um Anomalien zu erkennen und Berichte zu generieren.



# Aufgabenstellung
Ihre Abgabe besteht aus drei Hauptkomponenten:

## Raspberry Pi Pico Firmware (MicroPython):
Entwicklung der Software für Ihren Raspberry Pi Pico W, die Sensorwerte erfasst und im vorgegebenen JSON-Format über MQTT an den zentralen Broker streamt. Die Firmware soll zudem eine REST-Schnittstelle zur Konfiguration bereitstellen, über den z.B. das Sende-Intervall angepasst werden kann.

## Datenbank und Analyse:
In einem Docker-Container, soll die Datenhaltung und Auswertung erfolgen. Anforderung hier ist, dass ein Container gestartet werden kann, der  sowohl die Daten aller verbundener Sensoren speichert als auch die eigenen Daten visualisiert.

## IT-Sicherheit und Plug-and-Play
Das System soll vom User einfach und mit minimalem Konfigurationsaufwand nutzbar und dennoch sicher sein. 


# Lastenheft



