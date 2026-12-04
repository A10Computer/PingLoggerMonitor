# Ping Logger Monitor

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Version](https://img.shields.io/badge/Version-3.0-00E676)
![License](https://img.shields.io/badge/Lizenz-Freeware%20privat-8A6D00)

Kleines Windows-Tool, das laufend Pings zu einem Ziel misst, als Graph anzeigt und auf Wunsch in eine CSV-Datei schreibt. Gedacht für alle, die Aussetzer ihrer Leitung nachweisen wollen.

![Ping Logger Monitor Screenshoot](docs/screenshot-dunkel.png)

## Deutsch

`PingLogMonitor.exe` starten, Ziel anklicken (Google, Bing, Facebook) oder eigenen Host bzw. IP eingeben und Enter drücken. Keine Installation, keine Adminrechte.

Angezeigt werden Min, Avg, Max, Jitter, Paketverlust und DNS-Zeit. Nebenbei wird der eigene Router mitgepingt: Fällt die Verbindung aus, zeigt das Tool an, ob der Fehler im Heimnetz oder beim Anbieter liegt. Der Graph lässt sich zwischen Live, 1 Stunde und 24 Stunden umschalten.

Das Log legt pro Tag eine CSV an (Standard: Desktop), der Report-Button speichert einen HTML-Bericht mit Graph und Ausfall-Zuordnung, z. B. für den Provider. Dazu gibt es Traceroute, einen Ausfall-Alarm, bis zu 9 Zusatzfenster für weitere Ziele sowie ein dunkles, helles und Matrix-Design. Läuft auch auf älteren PCs flüssig.

Das Programm schickt nur Pings, DNS- und Traceroute-Anfragen an die gewählten Ziele. Logs und Berichte bleiben auf dem PC.


**Lizenz:** Freeware für Privatpersonen, gemeinnützige Vereine und Schulen. Kommerzielle Nutzung nur mit schriftlicher Genehmigung, Anfrage über [alpha10.de](https://alpha10.de). Weitergabe nur unverändert und kostenlos, Details in [LICENSE.txt](LICENSE.txt). Nutzung auf eigene Gefahr.

## English

Run `PingLogMonitor.exe`, click a target (Google, Bing, Facebook) or enter your own host or IP and press Enter. No installation, no admin rights.

It shows min, avg, max, jitter, packet loss and DNS time. Your own router is pinged alongside, so when the connection drops the tool tells you whether the problem is in your home network or at your provider. The graph switches between live, 1 hour and 24 hours.

The log writes one CSV per day (desktop by default), and the Report button saves an HTML report with the graph and outage breakdown, e.g. for your ISP. Also included: traceroute, an outage alarm, up to 9 extra windows for more targets, and dark, light and Matrix themes. Runs smoothly on older PCs too.

The program only sends pings, DNS and traceroute requests to the targets you choose. Logs and reports stay on your PC.

**License:** Freeware for private individuals, non-profit associations and schools. Commercial use only with written permission, request via [alpha10.de](https://alpha10.de). May only be passed on unchanged and free of charge, see [LICENSE.txt](LICENSE.txt). Use at your own risk.

---

© 2026 [alpha10.de](https://alpha10.de) · [Ko-fi](https://ko-fi.com/alpha10)
