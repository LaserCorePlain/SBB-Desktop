# SBB-Desktop

**SBB-Desktop-Client auf Basis der API der SBB-Mobile-App.**


<p align="center">
 <img width="678" height="452" alt="images" src="https://github.com/user-attachments/assets/78f3dd13-c36f-4ad4-b827-241f4c91df82" />
 </p>


# TWINT Desktop starten: setup.exe

SBB Desktop ist eine unabhängige Desktop-Anwendung, die die von der SBB-Mobile-App verwendeten API-Schnittstellen nutzt, um SBB-Funktionen bequem auf dem Desktop bereitzustellen.


## Funktionen

* 🚆 Verbindungen und Zugverbindungen suchen
* 🕐 Abfahrts- und Ankunftszeiten anzeigen
* 📍 Bahnhöfe suchen
* 🖥️ Nutzung der SBB-Dienste über eine Desktop-Oberfläche
* 🔌 Kommunikation mit den API-Diensten der SBB-Mobile-App

## Funktionsweise

Die Anwendung verwendet API-Schnittstellen, die auch von der mobilen SBB-Anwendung genutzt werden. Dadurch können Informationen und Funktionen der SBB-Dienste über eine eigene Desktop-Oberfläche bereitgestellt werden.

```text
┌────────────────────┐
│     SBB Desktop    │
│   Desktop-App      │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│      SBB API       │
│ Mobile Backend     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│    SBB-Dienste     │
└────────────────────┘
```


## API

SBB Desktop verwendet API-Schnittstellen, die von der SBB-Mobile-App genutzt werden.


## Verbessert:

* Verbesserte Routensuche
* Detaillierte Reiseinformationen
* Abfahrts- und Ankunftszeiten
* Favoriten
* Gespeicherte Routen
* Benachrichtigungen auf dem Desktop
* Dunkelmodus
* Caching im Offline-Modus
* Verbesserte API-Kompatibilität

