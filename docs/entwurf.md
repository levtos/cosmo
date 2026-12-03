# Technischer Entwurf · Cosmo

**Status:** Vorschlag zur Claude-Prüfung. Das [Lastenheft](lastenheft.md) beschreibt den Auftrag. Die [Entscheidungsliste](entscheidungen.md) enthält die fachlichen Freigabepunkte.

## Komponenten und Bereitstellung

Eine native HA-Integration pro Installation verwendet lokale HA-Dienste und den tatsächlich mitgegebenen HA-`Context`. Ein ausführungsreiner, von HA unabhängiger Kern erhält Uhr, Aufträge, normalisierte Vertragsbelege und Beobachtungen als Eingabe. Er liefert Entscheidungen und geplante Fälligkeiten. Ein HA-Adapter verwaltet Lifecycle, Vertrauensgrenze, Dienstaufrufe und Traber. Je unterstützter Aktorart definiert ein Adapter Aktion, erlaubte Parameter, Grenzen, Ressourcenschlüssel, Quantisierung und Eignung des Prisma-Readbacks. Keine generische Weiterleitung beliebiger HA-Dienste.

Eine eigenständige App müsste HA-Verbindung, Authentifizierung, Kontext-Bezug und Wiederanlauf zusätzlich betreiben. Traber als Ausführer widerspräche der Aufgabenteilung vom 27. November. Native HA-Integration per HACS geht deshalb als Empfehlung ins Review. Frontend und Backend folgen der in ADR 0001 und control#17 festgelegten Verantwortungsgrenze. [HA-Entitätsmodell](https://contributors.home-assistant.io/core/entities/entity-class/) · [Levtos HACS-Workflow](https://github.com/Levtos/control/blob/main/docs/workflow/hacs-release-workflow.md)

## Wunschvertrag und Zulassung

Vorschlag für eine versionierte, interne HA-Integrationsschnittstelle. Die registrierte Engine erhält einen an ihre Identität und erlaubte Ziele gebundenen Zugang. Engine-Zulassung setzt einen übernommenen Prisma-Erzeuger voraus. HA-Integrationen im Prozess bilden eine gemeinsame Vertrauensgrenze. Bedienaktionen prüfen HA-Autorisierung separat.

| Eingabe | Zweck |
| --- | --- |
| Vertragsversion, Wunsch-ID, Reihenfolge | Version prüfen. Identische Wiederholung liefert denselben Status. Gleiche ID mit geändertem Inhalt wird abgewiesen. Überholte Wünsche werden verworfen. |
| Engine-Zugang und stabiler Zielschlüssel | Serverseitig gebundene Erzeugerkennung, Ziel- und Aktionsgrenzen und Zielvorrang. Zielalias und Gruppen müssen auf gemeinsame Sperrschlüssel abgebildet werden. |
| Absolute Aktion, Sollwert und Gültigkeit | Pro Zieltyp festes Schema. Cosmo ermittelt lokale Fristen mit monotoner Uhr und akzeptiert nur begrenzte Lebensdauer. Die Engine kann den Wunsch widerrufen oder ersetzen. |
| Begründung und Belegreferenzen | Vertrags-ID, benötigte Felder, Wert, Status und Aktualität. Cosmo prüft aktuelle Eignung und Übereinstimmung der referenzierten Fakten. Bei widersprechendem oder fehlendem Beleg ist eine neue Engine-Entscheidung nötig. |
| Ergebnis | Wunschstatus und Grund, Wartefrist, Versuchsstatus, Herkunftsanmeldung und Wirkungsbeleg als getrennte Angaben. |

## Zustände und Konkurrenz

1. **Gesperrt:** Start/Reload/Reconnect. Keine alten Aufträge abspielen. Nach Mindestfrist, nachgewiesener Synchronisation und geeigneten aktuellen Belegen darf ein neu eingereichter Wunsch bewertet werden. Ein nicht abgeglichener Altversuch oder gespeicherter manueller Eingriff hält das Ziel gesperrt. Abkühlzeit nach Neustart konservativ für die volle konfigurierte Zeit abwarten, wenn der letzte wirksame Zeitpunkt nicht belastbar ist.
2. **Gewollt / wartet:** Ein Ziel besitzt eine serialisierte Entscheidungsfolge. Der jüngste gültige Wunsch derselben Engine kann den vorigen ersetzen. Unter konkurrierenden zulässigen Wünschen gewinnt der pro Ziel konfigurierte Vorrang. Gleichrangige widersprüchliche Wünsche blockieren. Gleichartige Wünsche werden höchstens einmal ausgeführt, die eindeutige serverseitige Reihenfolge weist die beauftragende Engine zu. Änderungen am wirksamen Wunsch starten Entprellen. Bei Vorrangwechsel müssen aktuelle Belege, Entprellung und Abkühlzeit erneut bestehen. Widerruf, Override und Sicherheitsverlust stoppen geplante Schritte unmittelbar.
3. **Versucht / wartet auf Beleg:** Vor jedem Aufruf Autorisierung, Freigaben, Aktualität, Istwert, Gültigkeit, Override und Grenzwerte prüfen. Nach Prüfung verbleibt der nicht atomar vermeidbare Zeitraum bis zur Gerätewirkung. Bereits übergebene HA-Aufrufe gelten weiter als Versuche und werden abgeglichen. Eigene Kontext-ID pro tatsächlichem Aufruf. Einen offenen Versuch am selben Ziel zuerst abschließen oder sicher abgleichen. HA-Fehler ohne sichere Aussage über die Gerätewirkung führen zur Sperre.
4. **Beobachtet, bestätigt oder ergebnisoffen:** Ein gültiger Istwert kann das Ziel bestätigen. Wirkung desselben Versuchs erfordert zusätzlich korrelierte und geeignete Herkunftsbeobachtung. Gleichzeitige Fremdänderung, verspätete Rückmeldung, eine nur optimistische Projektion oder fehlende Zuordnung lassen die eigene Wirkung ergebnisoffen. Ein beobachteter Zielwert eines anderen Ausführers setzt weder Cosmo-Erfolg noch den Retry-Takt automatisch zurück.
5. **Nachregelung:** Ein Rampenschritt startet vom frisch belegten Istwert, bleibt in Schrittweite und Gerätegrenzen und überschreitet das Ziel nicht. Abkühlzeit und Mindesttakt laufen je Ziel. Ein Resend ist ein neuer Versuch mit neuem Kontext und fester Obergrenze, erst nach frischem Abgleich eines noch fehlenden Zielwerts und nur für freigegebene absolute Aktionen. Ein unklarer Ausgang sperrt automatisches Wiederholen, bis er sicher abgeglichen wurde. Ein Ziel, das schon erreicht ist, erzeugt keinen Aufruf.

Alle Fristen derselben Laufzeit beruhen auf einer monotonen Uhr. Der Entwurf für einen kleinen, begrenzten Ausführungszustand muss Crash-Fenster behandeln. Empfohlen sind ein vor dem Aufruf gespeicherter Versuch mit Aktionskontext und ein persistenter Override pro Ziel. Ein Crash zwischen Vormerkung und Aufruf bleibt bis zum Abgleich ergebnisoffen. Nach Neustart werden Aufträge und Rampen nicht automatisch fortgesetzt. Bei Überlast keine unbegrenzte Warteschlange aufbauen. Der Zustand ist je Installation isoliert.

## Herkunft, Rückmeldung und Override

- Für jede ausgeführte Aktion die originale Kontext-ID zeitnah an `traber.register_context` übergeben. Im unklaren HA-Ausgang nur mit dem tatsächlich übergebenen Kontext arbeiten und die Unklarheit erhalten. Quittung `accepted` bedeutet nur übernommene Anmeldung. Eine gegebenenfalls nötige Wiederholung der **Anmeldung** nutzt dieselbe ID und denselben Erzeuger innerhalb derselben Epoche und Frist. Die erneute Geräteaktion hat eigene Regeln. Ablehnungen wie `producer_not_allowed`, `unsupported_protocol` und Epochenkonflikte sperren weitere Aufrufe für das betroffene Ziel bis zum sicheren Abgleich.
- Prisma bleibt Autorität für geeignete Beobachtung und Herkunft. Die bestehende Vorlage nennt Herkunft/Erzeuger und Zeitpunkt, aber keine referenzierbare Beobachtung für einen bestimmten Versuch. Der Mindestvertrag für den Pilot beschreibt Ziel und Aktionskontextbezug, Beobachtung und Aktualität sowie den Status der Zuordnung. Empfehlung: eng begrenzte, autorisierte Abfrage über Traber für eine Cosmo bereits bekannte ID. Eine gleichwertige additive Projektion ist prüfbar, wenn sie keine sensiblen IDs allgemein sichtbar macht, konkurrierende und verspätete Ereignisse übersteht und HA-v1-Verträge kompatibel hält.
- „Manuell geändert“ ist ein Herkunftsbeleg mit Zuordnungsfrist, standardmäßig fünf Sekunden ab Beobachtung. Während der offenen Zuordnung eines relevanten Wechsels pausieren. Positive Automatikzuordnung kann die vorsorgliche Pause auflösen, sobald die üblichen Startbedingungen erfüllt sind. Eine bereits ausdrücklich gesetzte oder bestätigte Übersteuerung wird beim Pilot nur explizit aufgehoben. `ha_user` ist ein direkter HA-Kontext, `unattributed` bezeichnet einen unbelegten Ursprung. Eine spätere Korrektur ist sichtbar und darf alte Aufträge nicht wiederbeleben.
- Beim Gerätenachweis unterscheidet der Pilot einen rückgemeldeten absoluten Sollwert von Raumtemperatur und Heizleistung. Eine Ist-Projektion aus bloßer Befehlsannahme erlaubt keinen Cutover. Fehlt im Pilot eine benötigte, beobachtbare Wahrheit, wird nur der konkret benötigte Vertrag geplant. [Prisma HA-v1](https://github.com/Levtos/prisma/blob/main/docs/ha-interface.md#schaltungen-anmelden)

## Diagnose und Prüfplan

Deutsche Zustände und direkte Handlungsanweisung, etwa „Wunsch angenommen“, „Abkühlzeit läuft“, „Manuell übersteuert“, „Versuch ohne Rückmeldung“ und „Wirkung bestätigt“. Pro Ziel nur die nötige, zeitlich begrenzte Diagnose speichern. Intern verwendete Korrelationen bleiben geschützt. Bedienaktionen und Diagnosezugriff werden unabhängig autorisiert. Eine eigene UI nutzt Zustandsmodell und gemeinsame Komponenten aus ADR 0001 und control#17.

| Ebene | Prüffälle |
| --- | --- |
| Deterministischer Kern | Grenzzeitpunkte für alle Timer, quantisierte Rampe, zwei Engines und Gleichstand, gleiche und überholte Wünsche, Override und sofortiger Abbruch, `unknown`/ `unavailable`/ `stale` bei weiterhin sichtbarem Skalar, Ablauf mitten im Schritt, partielle Fehler, Reload und Prozessabbruch vor und nach HA-Aufruf, begrenztes Resend. |
| HA-Kern | Synthetische Ziele, unterschiedliche Erzeuger und Kontexte, tatsächlich übergebener Kontext, Ablehnung unzulässiger Aufträge und Bedienung, Verlust von Traber, Anmeldung akzeptiert/abgelehnt/unklar, Reload und neuer Kontext je Versuch. |
| Prisma + Traber | Gepinnte Revisionen und beide Update-Reihenfolgen für Schnittstellenzusätze. Beobachtung vor/nach Anmeldung, fremder oder späterer Wechsel, gleicher Sollwert und konkurrierender Auftrag, Quittung ohne Wirkung, optimistisches Echo, Epochenwechsel, Zugriffsschutz und unveränderte HA-v1-Vergleichstests. |
| Engine-Anschluss | Offline-Matrix für Belege und Ausfallregeln. Schattenbetrieb vergleicht Wünsche ohne Cosmo-Aufruf. Beim späteren Cutover genau ein automatischer Schreiber pro Ziel. Beim Rückweg zuerst Cosmo-Ziel sperren und abgleichen, danach den Legacy-Pfad bewusst aktivieren. Engine-Anschluss nach Prisma-Plattform-Abnahme und eigener Engine-Abnahme. |

Das Design-Issue hält Vertragsform, Ausfallszenarien, Pilotgrenze und Entscheidung über notwendige Änderungen in Prisma und Traber fest. Claude prüft den Design-PR. Benni dokumentiert seine Entscheidungen und sein Go im Design-Issue. Erst dann darf Produktivcode entstehen.

Querverweise für den Wirkungsnachweis: [Prisma #263](https://github.com/Levtos/prisma/issues/263) · [Traber #2](https://github.com/Levtos/traber/issues/2).
