# Beschreibung

Container-Technologien wie Docker sind aus modernen Softwarearchitekturen nicht mehr wegzudenken. Sie ermöglichen eine flexible, skalierbare und effiziente Bereitstellung von Anwendungen und sind damit ein zentraler Bestandteil zeitgemäßer Entwicklungs- und Betriebsprozesse.

In diesem Seminar wird das grundlegende technische Verständnis der Container-Technologie vermittelt. Es wird Wert darauf gelegt, fundiert den Aufbau und die Arbeitsweise von Containern zu verstehen, um Fehlersituationen sicher beherrschen zu können. Neben den klaren Vorteilen der Container werden aber auch deren Probleme und Grenzen erläutert.

# Zielgruppe
* Anwendungsentwickler:innen, die Container verstehen wollen
* Architekt:innen sowie System-Architekt:innen, die Container in modernen System-Architekturen nutzen

# Voraussetzungen
* Grundkenntnisse in Linux
* Kenntnisse der Software-Entwicklung sind von Vorteil

# Trainingsprogramm

## Übersicht
* Container vs. Virtualisierung vs. Bare Metal
* docker oder containerd oder doch podman? Werkzeuge im Detail
* Docker Hub als Beispiel einer Image Registry

## Container im Detail
* Anlegen, Starten und Stoppen von Containern
* Container-Dateisystem und Container-Konfiguration
* Kommunikation mit dem Container: Log, Dateitransfer und interaktive Shell
* Port Mapping und Container Netzwerk
* Host-Mounts und Volumes

## Images im Detail
* Das Image-Dateisystem und deren Layer
* Bauen neuer Images durch commit eines Container-Dateisystems

## Das Dockerfile
* Der Dockerfile Befehlssatz
* Detaillierte Arbeistsweise des Build-Prozesses
* Tags
* Ablage in einer Image Registry (Docker Hub, Nexus)
* Best Practices

## Aufbau einer Container-basierten Umgebung
* Die "Ein Container - ein Prozess"-Regel
* docker compose
* Orchestrierung von Containern und Ausblick auf Kubernetes