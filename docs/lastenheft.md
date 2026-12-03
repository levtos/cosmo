# Lastenheft · Cosmo (Shepherd)

**Stand:** Anforderungen und Vorschläge für das Design. Grundlage ist Bennis [Entscheidung vom 27. November 2026](https://github.com/Levtos/prisma/issues/176#issuecomment-7215660352). Die [offenen Entscheidungen](entscheidungen.md) brauchen Bennis Bestätigung.

## Zweck und Verantwortung

| Rolle | Verantwortung |
| --- | --- |
| Prisma | Berechnet und veröffentlicht fachliche Wahrheiten mit Status, Qualität und Aktualität. Beobachtet Zustandswechsel und ordnet deren Herkunft anhand eigener Belege zu. |
| Engine / Policy | Liest öffentliche Prisma-Verträge, entscheidet über Ziel, fachliche Voraussetzungen und sichere Reaktion. Liefert eine nachvollziehbare Begründung aus Vertrag, Wert und Zustand sowie einen befristeten Wunsch. |
| Cosmo | Prüft und koordiniert Wünsche, bietet Rampen, Abkühlzeit, Startsperre, Entprellen und erneutes Senden einmal zentral an. Führt freigegebene HA-Aktionen im Namen der jeweiligen Engine aus und meldet jede ausgeführte Aktion an. |
| Traber | Projiziert Prisma-Verträge nach HA und übermittelt Herkunftsanmeldungen an die verbundene Prisma-Installation. |
| Bestehende `benni_*`-Integrationen | Bleiben Migrationsbestand. Eine Policy wird einzeln und mit eigener Abnahme umgestellt. Für umgestellte Ziele wird der bisherige automatische Schreibpfad beim Cutover deaktiviert und bleibt als kontrollierter Rückweg verfügbar. |

Cosmo verarbeitet die Tatsachen aus Prisma und die fachlichen Entscheidungen der Engine. Zielauflösung, Ausführungsgrenzen und Ausführungszustand gehören zu Cosmo. Direkte HA-Gerätezustände ersetzen keine Prisma-Verträge. Personenerkennung, eine allgemeine Neugestaltung der Legacy-Integrationen und neue Verträge auf Vorrat liegen außerhalb dieses Auftrags. [Prisma ADR 0028](https://github.com/Levtos/prisma/blob/main/docs/adr/0028-grenze-wuschel-engines.md)

## Datenfluss und Bauform

1. Traber projiziert veröffentlichte Prisma-Verträge in derselben HA-Installation. Die Engine liefert an Cosmo ihren Wunsch mit Ziel, Gültigkeit und Vertragsbezug.
2. Cosmo prüft Zulassung, aktuelle Belege, Vorrang, Override und Zeitregeln pro Ziel. Es kann einen Wunsch sichtbar zurückstellen, blockieren, verwerfen oder freigeben.
3. Cosmo ruft den erlaubten lokalen HA-Dienst mit einem eigenen Aktionskontext je Versuch auf. Es meldet diese Kontext-ID per `traber.register_context` unter der `producer_id` der beauftragenden Engine an.
4. Prisma verarbeitet Traber-Beobachtungen unabhängig von der Reihenfolge. Cosmo gleicht Versuch, Anmeldequittung und beobachteten Zielzustand ab. Erst der geeignete Prisma-Beleg bestätigt die Wirkung.

Bevorzugte Bauform ist eine native HA-Integration pro Installation, verteilt über HACS. Der direkte HA-Dienstaufruf und lokale Kontextübergabe sprechen dafür. Die gemeinsame Web-UX folgt ADR 0001 und control#17. Ein etwaiger Gateway-Adapter stellt ausschließlich die verantworteten Diagnose- und Bedienfunktionen bereit. Eine andere Bauform braucht im Design belegte Vorteile und bei Abweichung die dafür vorgesehene Entscheidung. [ADR 0001](https://github.com/Levtos/control/blob/main/docs/adr/0001-ux-frontend-standard.md) · [control#17](https://github.com/Levtos/control/issues/17)

## Schnittstellen

| Schnittstelle | Verfügbar | Für Cosmo benötigt |
| --- | --- | --- |
| Engine → Cosmo | Die Engine liest öffentliche Prisma-Verträge über Traber. | Versionierter Wunsch und Rückmeldung, stabile Engine-/Zielkennung, Zulassung, Ablauf/Abbruch, Belegreferenzen, eindeutige Wiederholung. |
| Cosmo → HA | Lokale HA-Dienste und HA-Aktionskontexte. | Begrenzte Ziel- und Aktionsadapter mit dokumentiertem Readback, Aufrufgrenzen und Verbot von Toggle für Resend. |
| Cosmo → Traber → Prisma | `traber.register_context` ab b32. Eingaben: originale `context_id`, übernommene `producer_id`, optional `lifetime_s` 1–600 (Standard 600). `accepted` mit `expires_at`, `rejected` oder `unknown_result`. Admin für HA-Benutzer, lokale Kern-Vertrauensgrenze für Integrationen. | Bestehenden Anmeldedienst verwenden. Für den strikten Wirkungsnachweis fehlt ein öffentlicher, datensparsamer Bezug einer konkreten Beobachtung zu genau diesem Versuch. Prisma muss die Aussage festlegen, Traber muss sie über die HA-Schnittstelle zugänglich machen. |
| Prisma → Cosmo über Traber | HA-v1-Projektion inklusive Qualitätsattributen und Vorlage „Manuell geändert“ mit `value`, `changed_at`, `origin` und ggf. `producer_id` / `automation_id`. | Je Pilotziel ein gültiger Ist-Vertrag mit nachweisbarer Geräte- oder Zielrückmeldung und geeigneter Herkunftsbeobachtung. Fachverträge nach Bedarf bei der Engine-Abnahme. |

[HA-Schnittstelle v1](https://github.com/Levtos/prisma/blob/main/docs/ha-interface.md) · [Schaltungen anmelden](https://github.com/Levtos/prisma/blob/main/docs/beta/schaltungen-anmelden-a1.md) · [Prisma #176](https://github.com/Levtos/prisma/issues/176) · [Traber](https://github.com/Levtos/traber)

## Ausführungsregeln

| Regel | Anforderung |
| --- | --- |
| Rampe | Begrenzte Schritte und Takt für geeignete absolute Sollwerte. Vor jedem Schritt erneut prüfen. Abbruch bei Widerruf, Ablauf, Override, Vorrangwechsel oder unsicherer Grundlage. |
| Abkühlzeit | Mindestabstand nach relevanten tatsächlich gestarteten Aktionen pro Ziel oder Zielgruppe. Bei unklarem Ausgang konservativ sperren. |
| Startsperre | Nach Start, Reload oder Verlust der Synchronität keine Aktion, bis Mindestfrist und frische, geeignete Bestands- und Freigabebelege vorliegen. |
| Entprellen | Wirksame Änderungen müssen das konfigurierte Zeitfenster stabil bleiben. Identische Aktualisierungen dürfen den Timer nicht endlos verlängern. Sicherheitssperren und Abbruch wirken sofort. |
| Erneutes Senden | Begrenzt und nur für freigegebene idempotente absolute Aktionen, mit gültigem Wunsch, sicheren frischen Belegen und nach erneuter Prüfung aller Regeln. Eine Anmeldequittung ist nie der Auslöser einer erneuten Schaltung. |
| Mehrere Engines | Pro Ziel serialisieren. Nur serverseitig zugelassene Engines und konfigurierte Vorränge. Bei gleichrangigem Widerspruch blockieren. Eine Aktion trägt genau die Kennung der Engine, deren Wunsch sie ausführt. |
| Manueller Eingriff | Override blockiert weitere automatische Schritte des Ziels. Ein relevanter Wechsel mit ausstehender Herkunftszuordnung pausiert neue Schritte sofort. „Manuell geändert“ kann später anhand eines positiven Automatikbelegs korrigiert werden. `unattributed` beweist keine Person. |
| Unsichere Grundlage | Bei `unknown`, `unavailable`, `unresolved`, `stale`, Konflikt, unzureichender Qualität und fehlender Freigabe keine automatische Aktion. `held` ist für den Pilot keine Freigabe. `not_applicable` gibt kein Schalten frei. Gilt auch während HA den letzten skalaren Wert anzeigt. Eine fachliche Schutzaktion braucht einen eigenen belegten sicheren Auftrag. |

## Nachweis und Bedienung

- **Gewollt** dokumentiert Engine, Ziel, befristeten Wunsch, Begründung und Entscheidung von Cosmo.
- **Versucht** dokumentiert den tatsächlichen HA-Aufruf mit Kontext, Zeitpunkt, Ergebnis und separater Herkunftsanmeldung. Timeout bleibt ergebnisoffen. Vorher schon am Ziel bedeutet „Ziel bereits erreicht“ ohne Schaltversuch.
- **Tatsächlich geschehen** setzt einen frischen und für das Ziel geeigneten Prisma-Beleg voraus. Die Bestätigung einer konkreten Aktion braucht zusätzlich ihre Zuordnung. Ohne Zuordnung lässt sich nur „Zielzustand beobachtet“ melden. Eine Quittung oder ein rein optimistisches HA-Echo genügt nicht.

Bedienung und Diagnose sind auf Deutsch in Du-Form. Pro Ziel sind aktueller Wunsch, wirksame Engine, Warte- oder Sperrgrund, Override, letzter Versuch und beobachtete Wirkung zugänglich. Beispiel: „Cosmo wartet auf einen frischen Zustand. Prüfe die Prisma-Verbindung.“ Bedienhandlungen wie Pause und Aufheben einer Übersteuerung sind autorisiert und nachvollziehbar. Kein Export privater Entitäten, Kontokennungen, Geheimnisse oder MQTT-Adressen.

## Abnahme ohne Live-System

Deterministische Tests mit synthetischen Zielen, steuerbarer Uhr und simulierten Diensten prüfen Zeitgrenzen, Abbrüche, Neustart, Konkurrenz, Ausfälle, Duplikate, Rückmeldungen in vertauschter Reihenfolge und manuelle Eingriffe. Tests im echten HA-Kern ohne reale Geräte belegen Kontextweitergabe, Autorisierung, Traber-Anmeldung und die Prisma-Projektion mit fest gepinnten kompatiblen Ständen. Ein späterer Anschluss richtet sich nach [Prisma #136](https://github.com/Levtos/prisma/issues/136) und der eigenen Engine-Abnahme. Live-Freigabe erteilt Benni.
