# 🔗 Kill Chain: Space Bears / Phobos Ransomware Angriff

Visuelle Darstellung des typischen Angriffsablaufs basierend auf den
dokumentierten TTPs von Phobos-verbundenen Akteuren, angewendet auf das
Muster des Filabé Vorfalls.

```mermaid
flowchart TD
    A[Reconnaissance<br/>T1593<br/>Open Source Recherche zur Zielprofilierung] --> B[Initial Access<br/>T1190 / T1078 / T1566<br/>Exploit, gültige Zugangsdaten oder Phishing]
    B --> C[Persistence<br/>T1053<br/>Scheduled Task zur dauerhaften Verankerung]
    C --> D[Privilege Escalation<br/>T1548<br/>Ausnutzung von Windows API Mechanismen]
    D --> E[Defense Evasion<br/>T1027<br/>Verschleierung der Payload]
    E --> F[Discovery<br/>T1083 / T1135 / T1087 / T1057<br/>Netzwerk- und Account-Aufklärung]
    F --> G[Collection<br/>T1005<br/>Sammlung von Finanz- und Kundendaten]
    G --> H[Exfiltration<br/>Datenabfluss vor der Verschlüsselung]
    H --> I[Impact: Inhibit Recovery<br/>T1490<br/>Löschung von Schattenkopien und Backups]
    I --> J[Impact: Encryption<br/>T1486<br/>AES Verschlüsselung der Zieldaten]
    J --> K[Double Extortion<br/>Lösegeldforderung plus Veröffentlichungsdrohung auf Data Leak Site]

    style A fill:#1a1a2e,stroke:#16213e,color:#fff
    style B fill:#0f3460,stroke:#16213e,color:#fff
    style C fill:#0f3460,stroke:#16213e,color:#fff
    style D fill:#533483,stroke:#16213e,color:#fff
    style E fill:#533483,stroke:#16213e,color:#fff
    style F fill:#e94560,stroke:#16213e,color:#fff
    style G fill:#e94560,stroke:#16213e,color:#fff
    style H fill:#ff6b6b,stroke:#16213e,color:#fff
    style I fill:#c70039,stroke:#16213e,color:#fff
    style J fill:#c70039,stroke:#16213e,color:#fff
    style K fill:#900c3f,stroke:#16213e,color:#fff
```

## Zeitlicher Ablauf im Filabé Fall

```mermaid
timeline
    title Filabé Vorfall Zeitlinie (2026)
    13. Mai : Geschätztes Angriffsdatum
            : Initialer Zugriff vermutet
    13. bis 25. Mai : Vermutete Aufklärung
                    : Datensammlung und Exfiltration
                    : Verzögerung von ca. 13 Tagen
    26. Mai, 06:26 UTC : Veröffentlichung auf Data Leak Site
                       : Öffentliche Bekanntmachung durch Space Bears
```

## Hinweis zur Visualisierung

Die Farbgebung des Flowcharts folgt der klassischen Kill-Chain-Logik, von
neutralen Aufklärungsschritten (dunkelblau) über zunehmend invasive Schritte
(violett, rot) bis zum eigentlichen Schadens-Impact (dunkelrot). Dies
veranschaulicht, dass die meisten Phasen vor der eigentlichen Verschlüsselung
unauffällig und für klassische Perimeter-Sicherheit oft unsichtbar verlaufen.
