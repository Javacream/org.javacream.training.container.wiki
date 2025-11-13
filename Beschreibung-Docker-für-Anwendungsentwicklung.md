# Beschreibung

Container-Technologien wie Docker sind aus modernen Softwarearchitekturen nicht mehr wegzudenken. Sie ermöglichen eine flexible, skalierbare und effiziente Bereitstellung von Anwendungen und sind damit ein zentraler Bestandteil zeitgemäßer Entwicklungs- und Betriebsprozesse.

Dieses Seminar fokussiert auf den Bereich der Software-Entwicklung, in denen Container allgegenwärtig sind: Während der Implementierung werden Development-Container verwendet, der automatisierte Build-Prozess wird in Build-Containern ausgeführt. Umgebungen für Entwicklung und Test werden durch eine Konfiguration von zusammengehörigen Containern bereitgestellt. Und schließlich wird die fertiggestellte Anwendung als Image bereitgestellt, um orchestriert in der Cloud betrieben zu werden.

# Zielgruppe
* Anwendungsentwickler:innen, die Docker-Images für Anwendungen erstellen möchten
* Architekt:innen sowie System-Architekt:innen, die in modernen System-Architekturen mit Docker arbeiten

# Voraussetzungen
* Grundkenntnisse in Linux sind von Vorteil
* Projekterfahrung in einer Programmiersprache wie Java, C#, Python... sind notwendig
# Trainingsprogramm
## Docker-Grundlagen
* Images und Containern
* Das Container Netzwerk
* Persisitierung von Daten in Host Mounts und Volumes
* Konfiguration von Containern mit docker compose
* Bauen eigener Images mit Dockerfiles 
* Docker Images Registries 
* Docker Repositories und Tags

## Development und Build Container
* Bestandteile
* Nutzen von Development Container in Entwicklungsumgebungen, Beispiel Visual Studio Code
* Aufbau einer Build-Pipeline aud Basis von Containern, Beispiel Jenkins / GitLab CI/CD
* Besonderheiten beim automatisierten Bauen von Docker-Containern: DinD, BuildKit, Kaniko

## Bauen von Anwendungsimages
* Bestandteile eines guten Images
* Aufbau einer Image-Hierarchie mit wiederverwendbaren Basisimages
* Monitoring / Logging / Administration
* Best Practices Security

