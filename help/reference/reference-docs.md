---
title: Aktions- und Widget-Felder
description: Felddefinitionen für Aktionsmetadaten, Parameter, Widgets, CSP und Berechtigungen in Adobe LLM-Apps.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1207'
ht-degree: 2%
---

# Aktions- und Widget-Felder {#action-widget-configuration}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Auf dieser Seite können Sie Felder im Aktionseditor nachschlagen. Die Erstellungsschritte finden Sie unter [Erstellen einer neuen Aktion](/help/guides/create-action.md).

## Suchen der Einstellungen

Das Dialogfeld **[!UICONTROL Neue Aktion erstellen]** und der Editor für gespeicherte Aktionen verwenden dieselben vier Registerkarten:

| Registerkarte | Einstellungen |
|---|---|
| **[!UICONTROL Aktionsdetails]** | Aktionsname, Code-Kennung, Beschreibung, Eingabeparameter und **[!UICONTROL LLM-Einstellungen]**, einschließlich Anmerkungen, Text zum Aufrufstatus und Sichtbarkeit |
| **[!UICONTROL LLM-Widget-Details]** | Widget-Typ, Sandbox-Domain, Widget-Beschreibung, Vorlagen-URLs und CSP |
| **[!UICONTROL Anwendungseinblicke]** | Benutzerabsichtserfassung und Anweisungen |
| **[!UICONTROL ChatGPT-Erweiterungen]** | Direkt öffnende Einstiegspunkte, Aktionssymbole, Anzeigevoreinstellungen und Erwähnungen von Composern |

Um Ihre Änderungen zu speichern, wählen Sie **[!UICONTROL Änderungen speichern]**. Erzeugte Aktionen, die auf eine Überprüfung warten, zeigen stattdessen **[!UICONTROL Als geprüft markieren]**, wodurch auch die generierten Pull-Anforderungen oder Verzweigungen zusammengeführt werden.

## Aktionsparameter

Eingabeparameter sind die Werte, die die LLM-Plattform an Ihren Aktions-Handler sendet. Das Modell extrahiert die Werte aus der Nachricht des Benutzers und ordnet sie den konfigurierten Parametern zu.

| Eigenschaft | Beschreibung |
|----------|-------------|
| **Name** | Die Parameterkennung (z. B. `category`, `query`) |
| **Typ** | `String`, `Number`, `Integer`, `Boolean`, `Object` oder `File` für hochgeladene Dateiparameter |
| **Beschreibung** | Eine für Menschen lesbare Erklärung - Die LLM-Plattform verwendet die Erklärung, um den richtigen Wert zu extrahieren |
| **Erforderlich** | Falls aktiviert, muss das Modell diesen Parameter bereitstellen, bevor die Aktion aufgerufen wird |

### Dateiparameter

Dateiparameter sind Eingabeparameter vom Typ `File`. Wenn ein Benutzer eine Datei hochlädt, stellt der Host ein Dateiobjekt für diese Argumente bereit, normalerweise einschließlich `download_url` und `file_id`.

Hochgeladene Dateiparameter unterscheiden sich von [Dateieinstiegspunkten](/help/guides/chatgpt-extensions.md#file-entrypoint). Ein Dateieinstiegspunkt verwendet einen Objektparameter namens `file`, der die `name` und `resourceUri` der geöffneten Datei enthält.

## Metadatenfelder

### Grundlegende Informationen

| Feld | Erforderlich | Beschreibung |
|-------|----------|-------------|
| **Aktionsname** | Ja | Anzeigename für die Aktion (z. B. *Produkte suchen*) |
| **Beschreibung** | Ja | Erläuterung der Funktionsweise der Aktion - Die LLM-Plattform entscheidet anhand der Erklärung, wann die Aktion aufgerufen wird |

Im Erstellungsdialogfeld wird eine Vorschau einer unveränderlichen **Code-Kennung** angezeigt, die vom Aktionsnamen abgeleitet ist. Sie ist innerhalb der App eindeutig und enthält bis zu 63 Zeichen, beginnend mit einem Kleinbuchstaben und unter Verwendung von Kleinbuchstaben, Ziffern, Bindestrichen oder Unterstrichen. Die Aktion wird `actions/<code-identifier>/index.js` im Handler-Repository zugeordnet.

### Anmerkungen

Optionale Hinweise, die das Verhalten der Aktion beschreiben:

| Anmerkung | Beschreibung |
|------------|-------------|
| **Destruktiver Hinweis** | Die Aktion kann Daten löschen oder überschreiben |
| **Idempotent (gleiche Argumente = kein zusätzlicher Effekt)** | Eine Wiederholung derselben Anfrage hat keine zusätzlichen Auswirkungen auf die Umgebung. Wiederholte Anfragen geben nicht unbedingt identische Daten zurück |
| **Welthinweis öffnen** | Die Aktion interagiert mit externen Systemen |
| **Schreibgeschützter Hinweis** | Die Aktion liest nur Daten, schreibt nie |

### OpenAI-Metadaten

| Feld | Max. Länge | Beschreibung |
|-------|------------|-------------|
| **Aufrufen des Statustextes** | 64 Zeichen | Meldung, die in der LLM-Plattform während der Ausführung der Aktion angezeigt wird (z. B. *Produkte werden geladen …*) |
| **Aufgerufener Statustext** | 64 Zeichen | Meldung, die nach Abschluss der Aktion angezeigt wird (z. B. *geladene Produkte …*) |

### Sichtbarkeit

Um eine Aktion zu aktivieren oder zu deaktivieren, verwenden Sie ihren **[!UICONTROL Sichtbarkeitsschalter]** auf der App-Seite. Der Schalter steuert, ob die nächste Bereitstellung die Aktion enthält. Der Aktionseditor verfügt über keinen separaten Ein-/Ausschalter.

Die folgenden Einstellungen des Aktionseditors steuern die Modell- und Widget-Belichtung, nicht den Ein-/Aus-Status auf Programmebene:

| Umschalter | Beschreibung |
|--------|-------------|
| **KI-Modell bereitstellen** | Die Aktion kann vom KI-Modell während Konversationen aufgerufen werden |
| **Als Widget in Programmoberfläche anzeigen** | Die Aktion rendert ein visuelles Widget in der App |

Die Einstellungen für die Modell- und Widget-Belichtung ersetzen nicht die Auswahl eines Widget-Typs.

### Analytics

| Feld | Beschreibung |
|-------|-------------|
| **Benutzerabsicht erfassen** | Standardmäßig aktiviert. Fordert eine anonymisierte Zusammenfassung des Ziels an, das zu der Aktion für Analytics geführt hat |
| **Beschreibung der Benutzerabsicht** | Anweisungen zur Anforderung der Zusammenfassung, bis zu 2.000 Zeichen. Die Standardeinstellung schließt personenbezogene und vertrauliche Informationen aus. Überprüfen Sie alle Anpassungen anhand Ihrer Datenschutzrichtlinien |

## Widget-Felder

### Widget-Informationen

| Feld | Beschreibung |
|-------|-------------|
| **Widget-Typ** | **[!UICONTROL Edge Delivery Services-Block]** für ein interaktives Widget oder **[!UICONTROL Keine interaktive Benutzeroberfläche]** für eine Aktion, die nur Text enthält |
| **Widget-Domain** | Vom Host verwendeter Sandbox-Ursprung. Die Benutzeroberfläche identifiziert sie als erforderlich für die Übermittlung der App und eindeutig pro App. Dies ist von der **Widget-URL** der EDS-Seite getrennt |
| **Widget-Beschreibung** | Bis zu 512 Zeichen. Ordnet `_meta["openai/widgetDescription"]` zu. Fasst die gerenderte Komponente für das Modell zusammen und reduziert wiederholte Erzählungen. Die Aktionsbeschreibung steuert, wann das Modell die Aktion auswählt. In der Widget-Beschreibung wird erläutert, was die Komponente anzeigt, nachdem sie gerendert wird |

### Vorlagen-URLs

| Feld | Beschreibung |
|-------|-------------|
| **[!UICONTROL Skript-URL]** | HTTPS-URL für den EDS-`scripts/aem-embed.js`-Einstiegspunkt. Gemeinsam genutzt über Aktionen im selben EDS-Projekt |
| **Widget-URL** | HTTPS-URL für die von der Aktion gerenderte EDS-Seite. Erzeugte Aktionen konfigurieren die URL automatisch |

## CSP-Konfiguration

Die Content Security Policy steuert, an welche externen Domains der Widget-IFrame sich wenden darf. Jede externe Domain muss explizit angegeben werden.

| Anweisung | Beschreibung |
|-----------|-------------|
| **Ressourcendomänen** | Domains für statische Assets: Bilder, Schriftarten, Skripte, Stile |
| **Domains verbinden** | Domains, mit denen das Widget Kontakt aufnehmen kann: `fetch`, `XHR` oder `WebSocket` |
| **Frame-Domains** | Zulässige Ursprünge für verschachtelte iFrames; Trigger strengere App-Überprüfung |
| **Umleitungs-Domains** | Vertrauenswürdige Ziele für `openExternal` Umleitungs-Links ([!DNL ChatGPT]-spezifisch) |
| **Basis-URI-Domains** | Die CSP-Anweisung `base-uri` (nur MCP Apps SDK, nicht [!DNL ChatGPT]) |

## ChatGPT-Erweiterungsfelder {#chatgpt-extension-fields}

Diese optionalen Einstellungen verwenden Metadaten der OpenAI-Erweiterung. Globale Einstiegspunkte funktionieren auch in [!DNL Claude] mit denselben `openai/` Metadaten und derselben Konfiguration und **Die anfängliche Anzeige** legt auch die [!DNL Claude]-Anzeigevoreinstellung fest. Die anderen Einstellungen in diesem Abschnitt gelten nur für [!DNL ChatGPT]. Die Verfügbarkeit variiert je nach Host und Client. Anforderungen und Schritte finden Sie unter [Konfigurieren von ChatGPT-Erweiterungen](/help/guides/chatgpt-extensions.md).

### Einstiegspunkte und Aktionssymbole

Einstiegspunkte erfordern ein Widget. Select kann eine beliebige Kombination aus Global, Thread und Datei für dasselbe Widget verwenden oder alle Elemente deaktiviert lassen. Global und Thread rufen die Aktion ohne Eingaben auf. Die Datei liefert nur das `file`-Objekt. Andere erforderliche Eingaben verhindern, dass der entsprechende Einstiegspunkt funktioniert. Wenn die Datei mit „Global“ oder „Thread“ kombiniert ist, muss `file` optional sein.

| Feld | Beschreibung |
|---|---|
| **Wo Benutzer diese App öffnen können** | Kontrollkästchen für Global (direktes Öffnen über die ChatGPT-Navigation oder Claude-Artefakte), Thread (eine Registerkarte für konversationsseitige Inhalte von ChatGPT) und File (ein benutzerdefinierter Viewer für übereinstimmende Dateierweiterungen in ChatGPT). Es können mehrere Typen ausgewählt werden |
| **Symbol-URL** | Optionales Aktionssymbol, das von den jeweiligen Einstiegspunkten gemeinsam genutzt wird. Akzeptiert eine HTTP(S)-URL oder einen Daten-URI; bevorzugen Sie eine öffentliche HTTPS-Bild-URL. Das Ändern oder Löschen der URL ersetzt alle gespeicherten Symbolvarianten |
| **Dateierweiterungen** | Mindestens eine Erweiterung, z. B. `.csv`, für einen Dateieinstiegspunkt. Der Editor fügt einen führenden Punkt hinzu, wenn er ausgelassen wird |

Wenn Sie Datei auswählen, wird eine optionale Objekteingabe mit dem Namen `file` hinzugefügt, falls sie fehlt. Vorhandene Definitionen bleiben erhalten und müssen die `name` und `resourceUri` der geöffneten Datei akzeptieren.

### Voreinstellungen anzeigen

Diese Widget-Einstellungen sind von Einstiegspunkten getrennt. Der Gastgeber wählt die endgültige Präsentation aus.

| Feld | Auswahlmöglichkeiten und Standardverhalten |
|---|---|
| **Unterstützte Ressourcenanzeigemodi** | **Inline**, **Vollbild** oder beides. Keine der beiden Optionen lässt die Host-Standardeinstellungen in Kraft |
| **Erste Anzeige** | **Host-Standard**, **Inline** oder **Vollbild**. Gilt für [!DNL ChatGPT], einschließlich Launches nach Modell, und für [!DNL Claude], wobei **Vollbild** das seitliche Bedienfeld anfordert. Wenn unterstützte Modi ausgewählt sind, muss der anfängliche Modus einbezogen werden |

### Composer erwähnt

**Erwähnungen von Erstellern aktivieren** kennzeichnet die Aktion für die Ressourcensuche in der App. Nur eine Aktion pro App kann die Erwähnung der Suche ermöglichen. Die Aktion muss schreibgeschützt und in der App sichtbar sein, mit einem Zeichenfolgenparameter namens `query`, der leeren Text akzeptiert und keine anderen erforderlichen Eingaben. Ein Anbieter kann nur Text enthalten. Um die App-Sichtbarkeit zu aktivieren, muss kein Widget für den Suchanbieter konfiguriert werden.
