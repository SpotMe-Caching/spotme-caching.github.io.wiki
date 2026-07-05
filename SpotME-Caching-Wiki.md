# 🗺️ Willkommen zum SpotMe · Caching Wiki

> **Entdecke. Verbinde. Triff dich.**  
> Eine mobile-first PWA zum Setzen, Teilen und Entdecken von geheimen Spots — mit integriertem Einladungssystem, Profilen, Chat, Wochen-Spots und In-App-Navigation.

---

## 📖 Über das Projekt
SpotMe Caching ist ein Open-Source-Geocaching-Konzept, das über klassisches Geocaching hinausgeht. Es verbindet standortbasiertes Entdecken mit einem sozialen Layer — Nutzer setzen Spots, hinterlassen Fotos und Beschreibungen, laden andere ein und kommunizieren direkt über den integrierten Messenger.

Das Projekt läuft als Progressive Web App (PWA) direkt im Browser — keine App-Installation nötig.

---

## ✨ Kernfunktionen (im Überblick)

*   **🗺️ Karte & Navigation:** MapLibre GL mit OpenFreeMap Tiles, Live-GPS-Verfolgung, kombinierte Kategorie- und Radius-Suche (2/5/10 km) und ein Vollbild-Navigations-Overlay.
*   **🗓️ Wochen-Spots:** Private 7-Tage-Spots mit teilbarem Link und anonymen Check-ins – inklusive Countdown zur Ablaufzeit.
*   **📍 Spots & Fotos:** Spots mit Kategorie, Beschreibung und optionalem Foto. Der Eigentümer kann Spots pausieren oder reaktivieren (Soft Delete).
*   **👤 Profile & Backup:** Nutzerprofile mit Avataren, Wunsch-Tags und vollständigem JSON-Backup/Restore.
*   **📨 Einladungen & Chat:** Detailliertes Einladungssystem mit Zeitfenstern, GPS-Check-in und Echtzeit-Messenger mit Badge-Benachrichtigungen.
*   **🔐 Datenschutz:** Standort des Nutzers wird nie offengelegt, AES-256-Verschlüsselung aller Profildaten, Admin-Moderation für Bilder.

---

## 🏗️ Technologie-Stack

| Bereich | Technologie |
|---|---|
| Frontend | Vanilla JS, HTML5, CSS3 |
| Karte | [MapLibre GL](https://maplibre.org/) / [OpenFreeMap](https://openfreemap.org/) |
| Routing | OpenRouteService (Fußweg) & OSRM (Auto) |
| Wetter | [Open-Meteo](https://open-meteo.com/) |
| Backend | Node.js + Express |
| Datenbank | PostgreSQL (via Neon) |
| Hosting | GitHub Pages (Frontend) + Render (Backend) |
| Verschlüsselung | AES-256-CBC via Node.js `crypto` |
