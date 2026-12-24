# Tiny Swarm World

Der [Entwicklungsleitfaden](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/README.adoc) führt zu den lokalen Regeln und Zuständigkeiten.

## Plattformübergreifende Prüfung

- [Prüfumfang festlegen](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/verification-state-policy.md#cross-platform-impact)
- [Natives Linux](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/verification-state-policy.md#native-linux-execution)
- [Windows mit PowerShell und Pester](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/verification-state-policy.md#native-windows-execution)
- [WSL2-Gast prüfen](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/verification-state-policy.md#wsl2-guest-execution)
- [Nachweise und Freigabe](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/verification-state-policy.md#git-delivery-reconciliation)

Der [Probelauf zu #613](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/pull/643) belegt die Sperre nach einer fehlgeschlagenen Gastprüfung und die erfolgreiche Wiederholung auf einem neuen Commit. Die Produktabnahme für Windows und der Supportentscheid bleiben separat.

## Gemeinsame Referenzen

Das [Wiki von ai-capabilities](https://github.com/MatthiasBurger-Coder/ai-capabilities/wiki) beschreibt das Konzept. Die [lokale Integration](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/documentation/handbook/05-development/process/shared-capabilities.md) dokumentiert den [geprüften Stand](https://github.com/MatthiasBurger-Coder/ai-capabilities/commit/c01fc2823abf70a2cbb06378f57b0131f22a0e42) und die Aktualisierung.

[EPIC #597 mit 17 Unterissues](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/597)
