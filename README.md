# 🐻 CTI Report: Space Bears Ransomware Group

Ein Cyber Threat Intelligence Report über die Ransomware-Gruppe Space Bears,
mit Fokus auf den dokumentierten Angriff gegen das Schweizer
Hautpflegeunternehmen Filabé im Mai 2026.

---

## ⚠️ Methodischer Hinweis

Dieser Report basiert ausschliesslich auf Open Source Intelligence (OSINT),
öffentlich verfügbaren Quellen wie Dark Web Monitoring Plattformen,
Sicherheitsforschung und offiziellen Behörden-Advisories. Aussagen die direkt
von der Ransomware-Gruppe selbst stammen (zum Beispiel auf deren Data Leak
Site) sind unverifizierte Behauptungen der Angreifer und werden entsprechend
gekennzeichnet. Eine vollständige forensische Bestätigung der hier
dargestellten Informationen liegt nicht vor.

---

## 📋 Executive Summary

Space Bears ist eine im April 2024 aufgetretene Ransomware- und
Daten-Erpressungsgruppe, vermutlich mit Sitz in Moskau, Russland. Die Gruppe
nutzt eine strategische Verbindung zur etablierten Phobos Ransomware-as-a-Service
Plattform und betreibt klassische Double-Extortion-Taktiken, Datenverschlüsselung
kombiniert mit Datendiebstahl und Veröffentlichungsdrohung.

Am 26. Mai 2026 listete die Gruppe das Schweizer Hautpflegeunternehmen Filabé
als Opfer auf ihrer Data Leak Site, mit einem geschätzten Angriffsdatum vom
13. Mai 2026. Betroffen seien persönliche Daten von Mitarbeitenden und Kunden
sowie Finanzdokumente.

---

## 🎭 Akteur-Profil: Space Bears

| Attribut | Information |
|----------|-------------|
| Erstauftreten | April 2024 |
| Vermutete Herkunft | Moskau, Russland |
| Geschäftsmodell | Double Extortion, RaaS-Affiliate |
| Verbundene RaaS Plattform | Phobos |
| Zielgrösse | Klein- bis mittelgrosse Unternehmen |
| Betroffene Branchen | Manufacturing, Technology, Healthcare, weitere |
| Anzahl bekannter Opfer | 59+ (Stand Juni 2026) |

### Besonderheit: Corporate Branding

Im Gegensatz zu vielen anderen Ransomware-Gruppen präsentiert sich Space Bears
mit einem auffällig professionellen, unternehmerischen Erscheinungsbild auf
ihrer Leak-Seite, inklusive Stock-Fotografie und einer Sprache die eher an
ein Unternehmen erinnert, das Datensicherheits-Dienstleistungen anbietet,
als an eine kriminelle Organisation.

### Uneinigkeit in der Security Community

Es gibt unterschiedliche Einschätzungen zur tatsächlichen technischen
Fähigkeit der Gruppe. Während mehrere Quellen Space Bears als technisch
versierte, mit Phobos verbundene Verschlüsselungs-Akteure beschreiben,
äussert eine Analyse die Vermutung, dass die Gruppe stärker auf reine
Datenerpressung ohne nachweisbare fortgeschrittene Verschlüsselungs-Indikatoren
setzt. Diese Unsicherheit selbst ist eine relevante CTI-Erkenntnis, sie zeigt
wie schwierig zuverlässige Attribution bei relativ neuen Akteuren sein kann.

---

## 🎯 Der Filabé Vorfall

| Detail | Information |
|--------|-------------|
| Opfer | Filabé (filabe.ch), Schweizer Hautpflegeunternehmen |
| Geschätztes Angriffsdatum | 13. Mai 2026 |
| Veröffentlichung auf Leak Site | 26. Mai 2026, 06:26 UTC |
| Verzögerung Angriff bis Veröffentlichung | ca. 13 Tage |
| Betroffene Daten laut Angreifer | Personenbezogene Daten von Mitarbeitenden und Kunden, Finanzdokumente, weitere Dateien |
| Verschlüsselung bestätigt | Nicht eindeutig, Darstellung deutet primär auf Datenleck statt klassische Verschlüsselung hin |

Filabé war nicht das einzige Opfer in diesem Zeitraum, die Gruppe veröffentlichte
im gleichen Zeitfenster Ende Mai 2026 mehrere weitere Opfer aus unterschiedlichen
Ländern und Branchen, was auf eine aktive, parallel laufende Kampagne hindeutet.

---

## 🔗 TTPs und MITRE ATT&CK Mapping

Da Space Bears auf der Phobos RaaS Infrastruktur aufbaut, basiert dieses
Mapping auf den durch CISA, FBI und MS-ISAC dokumentierten TTPs von Phobos
(CISA Advisory AA24-060A).

| Tactic | Technique ID | Technique Name | Beschreibung |
|--------|--------------|-----------------|--------------|
| Reconnaissance | T1593 | Search Open Websites/Domains | Open Source Recherche zur Opfer-Profilierung vor dem Angriff |
| Initial Access | T1566 | Phishing | Phishing-Kampagnen als Eintrittsvektor |
| Initial Access | T1190 | Exploit Public-Facing Application | Ausnutzung exponierter, öffentlich zugänglicher Anwendungen |
| Initial Access | T1078 | Valid Accounts | Nutzung gültiger, oft schwacher oder wiederverwendeter Zugangsdaten, häufig über RDP |
| Persistence | T1053 | Scheduled Task/Job | Etablierung von Persistenz über geplante Aufgaben |
| Privilege Escalation | T1548 | Abuse Elevation Control Mechanism | Rechteausweitung über Windows API Funktionen |
| Defense Evasion | T1027 | Obfuscated Files or Information | Verschleierung der Payload |
| Discovery | T1083 | File and Directory Discovery | Identifikation hochwertiger Zieldaten |
| Discovery | T1135 | Network Share Discovery | Aufklärung von Netzwerkfreigaben |
| Discovery | T1087 | Account Discovery | Enumeration von Domain Accounts |
| Discovery | T1057 | Process Discovery | Identifikation laufender Sicherheitstools |
| Collection | T1005 | Data from Local System | Sammlung von Finanzunterlagen, Kundendaten, geistigem Eigentum |
| Impact | T1486 | Data Encrypted for Impact | Verschlüsselung der Zieldaten |
| Impact | T1490 | Inhibit System Recovery | Löschung von Schattenkopien und Backup-Katalogen zur Verhinderung der Wiederherstellung |

### Beobachtete Ausführungskette (laut CISA Advisory zu Phobos)

Bei der Ausführung des Verschlüsselungs-Programms wird typischerweise ein
`cmd.exe` Prozess gestartet, der folgende Aktionen durchführt:

1. Löschung der Volume Shadow Copies
2. Deaktivierung der Windows Firewall
3. Anpassung der Boot Status Policy (System startet auch bei Boot-Fehlern)
4. Deaktivierung der Windows Recovery Environment
5. Löschung des Backup-Katalogs
6. Anzeige der Lösegeldforderung über `mshta.exe`

### Genutzte Werkzeuge

Phobos-verbundene Akteure nutzen häufig frei verfügbare Open-Source-Tools:
Bloodhound (Active Directory Aufklärung), Cobalt Strike (Post-Exploitation
Framework), SmokeLoader (Malware Loader).

---

## 🦠 Malware-Charakteristik

Phobos verschlüsselt Daten mittels AES-Verschlüsselung. Verschlüsselte Dateien
werden mit Erweiterungen wie `.phobos`, `.phoenix`, `.actin`, `.help` oder
`.mamba` versehen.

---

## 🛡️ Verteidigungsempfehlungen für Schweizer Unternehmen

### Präventiv

RDP-Zugänge sollten niemals direkt ohne VPN oder Zero-Trust-Lösung dem
Internet exponiert werden. Wo RDP-Zugriff geschäftlich notwendig ist, ist
Multi-Faktor-Authentifizierung zwingend.

Phishing-Simulationen und Security-Awareness-Trainings reduzieren die
Erfolgswahrscheinlichkeit des häufigsten Eintrittsvektors deutlich.

Offline- und unveränderliche (immutable) Backups sind essentiell, da Phobos
gezielt Schattenkopien und lokale Backup-Kataloge löscht, klassische
Online-Backups bieten daher unzureichenden Schutz.

### Detektiv

Monitoring von Active-Directory-Enumerationswerkzeugen wie Bloodhound und
verdächtigen `cmd.exe` Prozessketten kann frühe Anzeichen eines laufenden
Angriffs liefern, bevor die eigentliche Verschlüsselung beginnt.

Die in diesem Report gelisteten IoCs sollten in SIEM- oder EDR-Lösungen
integriert werden, siehe `iocs/` Verzeichnis.

### Reaktiv

Bei Verdacht auf eine Kompromittierung sollte kein direkter Kontakt zur
Erpressergruppe ohne Einbindung von professionellen Incident-Response-Experten
und juristischer Beratung erfolgen. Weder FBI noch CISA empfehlen die Zahlung
von Lösegeld, da dies die Wiederherstellung der Daten nicht garantiert.

Eine vollständige Kompromittierungs-Analyse (Compromise Assessment) sollte
klären, wie die Angreifer eindrangen, welche Daten exfiltriert wurden, und ob
Persistenz-Mechanismen weiterhin aktiv sind.

---

## 📊 Kill Chain Diagramm

Siehe [`kill-chain.md`](kill-chain.md) für eine visuelle Darstellung des
Angriffsablaufs als Mermaid Diagramm.

## 📑 Indicators of Compromise

Siehe [`iocs/iocs.json`](iocs/iocs.json) für die vollständige, strukturierte
IoC-Liste.

---

## 📖 Quellen

- CISA Advisory AA24-060A: #StopRansomware Phobos Ransomware
- SOCRadar Dark Web Profile: SpaceBears
- Malpedia: SpaceBears Threat Actor Profile
- DeXpose: SpaceBears Ransomware Attack Targets Swiss Skincare Innovator Filabé
- ransomware.live: Victim Filabé, Group spacebears
- AlphaHunt: Space Bears Emerging Ransomware Threat with Strategic Affiliations
