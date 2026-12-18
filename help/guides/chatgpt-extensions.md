---
title: Konfigurieren von ChatGPT-Erweiterungen
description: Konfigurieren Sie ChatGPT-Erweiterungen, einschließlich globaler Einstiegspunkte, die auch in Claude unterstützt werden, mit Anforderungen und Fehlerbehebung.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1906'
ht-degree: 0%
---

# Konfigurieren von ChatGPT-Erweiterungen {#chatgpt-extensions}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Diese Einstellungen verwenden OpenAI-Erweiterungsmetadaten und sind in **[!UICONTROL ChatGPT-Erweiterungen]** konfiguriert. **Globale Einstiegspunkte funktionieren auch in[!DNL Claude]** unter Verwendung derselben `openai/`-Metadaten. Es ist keine separate Konfiguration erforderlich. Die Voreinstellung für **[!UICONTROL Erstanzeige]** gilt auch für [!DNL Claude]. Thread- und Datei-Einstiegspunkte, unterstützte Anzeigemodi, Composer-Erwähnungen und die zusätzlichen ChatGPT-Widget-Funktionen in diesem Handbuch gelten nur für [!DNL ChatGPT].

Verwenden Sie **[!UICONTROL ChatGPT-Erweiterungen]**, damit Benutzer Ihre App direkt öffnen, neben einer Konversation ablegen, unterstützte Dateien anzeigen oder beim Erstellen einer Nachricht Elemente suchen können.

**In diesem Handbuch:** Erfahren Sie, wie Sie diese optionalen Funktionen konfigurieren und was Benutzer damit tun können. Ein Produktkatalog ist das Beispiel. Aktivieren Sie nur die Funktionen, die Ihre App benötigt.

Die roten Konturen in den Screenshots heben die in den Schritten verwendeten Steuerelemente hervor. Es handelt sich um Dokumentationsanmerkungen, nicht um Fehlerindikatoren der Benutzeroberfläche.

## Voraussetzungen {#before-you-begin}

Sie benötigen:

- Eine vorhandene LLM-App, die Berechtigung, sie zu ändern, und eine Arbeitsaktion für die Aufgabe. Wenn die App **[!UICONTROL Schreibgeschützt]** anzeigt, siehe [Schreibgeschützte Apps](/help/guides/permissions.md#read-only).
- Ein veröffentlichtes Widget zum direkten Öffnen oder Anzeigen von Dateien. Nur-Text-Aktionen können eine Erwähnung der Suche, aber keine Einstiegspunkte bereitstellen.
- `@adobe/llm-apps-runtime` 1.3.0 und für die Widget-Funktionen `@adobe/llmapps-sdk` 0.2.1 oder höher unterstützte Versionen. Bitten Sie Ihren App-Betreuer, beide Versionen zu bestätigen und die bereitgestellten Widget-Skripte bei Bedarf zu aktualisieren.
- Eine verbundene App und ein kompatibler Client. Überprüfen Sie für [!DNL ChatGPT] die [Plattformunterstützung](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support).

>[!IMPORTANT]
>
>Mit den Einstellungen **wird kein Datei-Viewer erstellt** oder die Suche implementiert. Bitten Sie Ihren Betreuer, zuerst die erforderliche [Aktion](/help/guides/customize-handler.md) und das [Widget](/help/guides/widgets.md) vorzubereiten.

## ChatGPT-Erweiterungen öffnen {#open-extensions}

1. Öffnen Sie Ihre App und wählen Sie **[!UICONTROL Aktionen]** aus.
1. Öffnen Sie die Aktion, die Sie konfigurieren möchten.
1. Registerkarte **[!UICONTROL ChatGPT-Erweiterungen]** mit Select erstellen.

Die Registerkarte ist auch während der Erstellung einer Aktion verfügbar. Dieses Handbuch verwendet eine vorhandene, überprüfte Aktion.

Select **[!UICONTROL Änderungen speichern]** nach der Bearbeitung. Um die Konfiguration zu veröffentlichen, folgen Sie [Bereitstellen der App](/help/guides/deploy-your-app.md) und [Aktualisieren Sie dann die ChatGPT-Verbindung](/help/guides/test-in-chatgpt.md#refresh-after-app-changes) oder befolgen Sie die [Claude-Connector-Testanweisungen](/help/guides/test-in-claude.md).

## Auswählen, wo Benutzer Ihre App öffnen {#configure-entrypoints}

Ein **Einstiegspunkt** ist ein Ort, an dem Benutzer Ihre App öffnen, ohne das Modell zu bitten, sie aufzurufen.

>[!NOTE]
>
>Sie können mehrere Einstiegspunkte für dasselbe Widget auswählen. Einstiegspunkte bieten zusätzliche Möglichkeiten zum Öffnen; sie ersetzen nicht den normalen Chat-Aufruf. Wenn die Aktion für das Modell verfügbar ist, können Personen weiterhin im Chat danach fragen und sein Widget erhalten.

1. Geben Sie unter **[!UICONTROL Einstiegspunkte]** optional eine öffentliche HTTPS-Bild-URL in **[!UICONTROL Symbol-URL]** ein. Das Symbol wird von den Einstiegspunkten dieser Aktion gemeinsam genutzt. Verwenden Sie ein Bild, das Sie veröffentlichen dürfen.
1. Wählen Sie unter **[!UICONTROL Wo Benutzer diese App öffnen können]** eine beliebige Kombination der folgenden Kontrollkästchen für dasselbe Widget aus. Lassen Sie die Option Alle deaktiviert, wenn die Aktion nicht direkt geöffnet werden muss.

   | Typ | Ergebnis |
   |---|---|
   | **[!UICONTROL global]** | Öffnen Sie den Katalog direkt über die ChatGPT-Navigation oder Claude Artefakte |
   | **[!UICONTROL Thread]** | Katalog als Registerkarte neben einer Konversation öffnen |
   | **[!UICONTROL Datei]** | Öffnen Sie übereinstimmende Dateien in Ihrem benutzerdefinierten Viewer |

1. Bestätigen Sie für „Global“ oder „Thread“, dass die Aktion ohne erforderliche Eingaben funktioniert.
1. Führen Sie für die Datei die Einrichtung unten aus.

Wählen Sie beispielsweise sowohl global als auch Thread aus, um dasselbe Katalog-Widget in der Navigation oder neben einer Konversation zu öffnen. Sie können auch Datei auswählen, wenn das Widget die Dateianzeige unterstützt. Wenn Datei mit „Global“ oder „Thread“ kombiniert wird, lassen Sie **[!UICONTROL Erforderlich]** für die Eingabe `file` deaktiviert: Dateistarts liefern weiterhin das Dateiobjekt, aber „Global“ und „Thread-Launch“ ohne Eingaben. Handler und Widget müssen beide Fälle unterstützen. Für eine Aktion „Nur Datei“ kann `file` erforderlich sein.

![ChatGPT-Erweiterungen - Global und Thread für die Startseiten-Aktion ausgewählt, mit nicht aktivierter Datei und einer freigegebenen optionalen Symbol-URL](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**Erwartetes Ergebnis:** Öffnen Sie den Katalog direkt für global in [!DNL ChatGPT] oder [!DNL Claude] oder als konversationsseitige Registerkarte für Thread in [!DNL ChatGPT].

### Aus der Navigation oder einer Konversation öffnen {#test-global-thread}

Die folgenden vom Benutzer bereitgestellten Screenshots veranschaulichen das Dashboard **Startseite** und nicht das Katalogbeispiel. Navigation und Menüplatzierung können je nach Client variieren.

Öffnen Sie in **[!DNL ChatGPT]** für **Global** das Navigationsmenü und wählen Sie den Einstiegspunkt Ihrer App aus. In diesem Beispiel ist der Einstiegspunkt **Home**.

![Vollständiges ChatGPT-Fenster mit geöffnetem Navigationsmenü und hervorgehobener Startseite als globaler Einstiegspunkt](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

Vergewissern Sie sich, dass das Dashboard im Vollbildmodus geöffnet wird und die Navigationsleiste weiterhin verfügbar ist.

![Vollständiges ChatGPT-Fenster, in dem das vom globalen Einstiegspunkt aus geöffnete Startseiten-Dashboard angezeigt wird](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

Für **Thread** öffnen Sie das Konversationsmenü, wählen Sie **[!UICONTROL Plug-ins]** und dann den Einstiegspunkt aus. Bestätigen Sie, dass das Widget neben der Konversation geöffnet wird, ohne dass eine neue Eingabeaufforderung erforderlich ist.

![Vollständiges ChatGPT-Fenster mit Seitenleiste, verschwommener Konversation und Home-Dashboard daneben geöffnet](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

>[!IMPORTANT]
>
>[!DNL Claude] unterstützt auch **globale Einstiegspunkte** unter Verwendung derselben `openai/` Metadaten. Es ist keine separate Konfiguration erforderlich.

Erfordert **Claude Pro, Max, Ultra, Team oder Enterprise** mit der [neuen Claude-Erfahrung](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude); nicht kostenlos verfügbar.

So öffnen Sie einen globalen Einstiegspunkt in **[!DNL Claude]**:

1. [App mit Claude verbinden](/help/guides/test-in-claude.md#add-the-custom-connector).
1. Select **[!UICONTROL Artefakte]** in der Seitenleiste. Wählen Sie unter **[!UICONTROL Neues erstellen]** den Einstiegspunkt Ihrer App aus. Scrollen Sie bei Bedarf in der Zeile.
1. Alternativ können Sie **+** neben **[!UICONTROL Artefakte]** in der Seitenleiste auswählen und den Einstiegspunkt aus dem Menü auswählen. Wählen Sie in diesem Beispiel **Startseite** unter der verbundenen App **lm-Apps testen**.

![Menü „Claude-Artefakte“ mit dem globalen Startpunkt für den verbundenen Test-LLM-Apps-Connector](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-menu.png)

**Erwartetes Ergebnis:** Das Startseiten-Widget wird direkt in [!DNL Claude] ohne Eingabeaufforderung oder Eingabeparameter geöffnet.

![Claude, der das Dashboard „Home“ anzeigt, das über einen globalen Einstiegspunkt geöffnet wurde, mit Host-Claude und Vollbildanzeigemodus](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-open.png)

### Öffnen Sie eine unterstützte Datei in Ihrer App {#file-entrypoint}

Für Dateieinstiegspunkte ist ein Desktop-Computer [!DNL ChatGPT] erforderlich.

Für einen vorbereiteten CSV-Katalog-Viewer:

1. Aktivieren Sie das Kontrollkästchen **[!UICONTROL Datei]**, wählen Sie **[!UICONTROL Erweiterung hinzufügen]** aus und geben Sie `.csv` ein. Fügen Sie jede unterstützte Erweiterung in einem eigenen Feld hinzu.
1. Bestätigen Sie unter **[!UICONTROL Aktionsdetails]** > **[!UICONTROL Eingabeparameter]** einen **Objekt**-Parameter mit dem Namen `file`, der `name` und `resourceUri` akzeptiert. Wenn Sie „Datei“ auswählen, wird eine optionale Objekteingabe hinzugefügt, wenn kein `file`-Parameter vorhanden ist. Überprüfen Sie alle vorhandenen Definitionen. Es können keine weiteren Eingaben erforderlich sein. `file` optional beibehalten, wenn „Global“ oder „Thread“ ebenfalls ausgewählt ist.
1. Öffnen Sie in einem unterstützten Desktop-Client eine nicht vertrauliche `.csv`-Datei mit Ihrer App.

**Erwartetes Ergebnis:** Ihr Widget zeigt die Datei an. Das Speichern von Bearbeitungen erfordert zusätzlich eine implementierte Bearbeitungsunterstützung und eine beschreibbare Datei.

>[!IMPORTANT]
>
>Dateieinstiegspunkte unterscheiden sich von hochgeladenen Dateiparametern. Sie erhalten eine Ressourcenreferenz für geöffnete Dateien, keine Download-URL oder Datei-ID.

## Auswählen, wie die App angezeigt wird {#display-settings}

Unter **[!UICONTROL Anzeigemodus]**:

1. Select zeigt die **[!UICONTROL unterstützten Ressourcenanzeigemodi des Widgets]** an: **[!UICONTROL Inline]**, **[!UICONTROL Vollbild]** oder beides. Lassen Sie beide deaktiviert, um Host-Standardwerte zu verwenden.
1. **[!UICONTROL Anfangsanzeige]** auf **[!UICONTROL Host-Standard]**, **[!UICONTROL Inline]** oder **[!UICONTROL Vollbild]** einstellen. Wenn Sie unterstützte Modi ausgewählt haben, muss der ursprüngliche Modus eingeschlossen werden. Dieselbe Präferenz gilt, wenn das Modell das Widget und in [!DNL Claude] startet.

Dies sind die Voreinstellungen; der Gastgeber wählt die endgültige Präsentation aus. Im Vollbildmodus wird keine Registerkarte für das seitliche Bedienfeld erstellt: Verwenden Sie dafür einen Thread-Einstiegspunkt.

![Anzeigemodus - Inline und Vollbild deaktiviert und Anfängliche Anzeige auf Host-Standard eingestellt; rote Konturen kennzeichnen beide Einstellungen](/help/assets/guide-chatgpt-extensions/display-settings.png)

Vergewissern Sie sich, dass das Widget in jedem Werbemodus weiterhin verwendet werden kann.

## Lassen Sie Menschen Ressourcen im Komponisten finden {#composer-mentions}

Bei der Erwähnung von Composer können Benutzende beim Schreiben einer Nachricht Katalogelemente suchen und auswählen. Verwenden Sie eine Aktion, die bereits auswählbare Suchergebnisse zurückgibt.

Verwenden Sie den [!DNL ChatGPT]-Desktop oder den Arbeitsbrowser, nicht das klassische [!DNL ChatGPT]-Web.

1. Öffnen Sie die Suchaktion und wählen Sie **[!UICONTROL Aktionsdetails]** aus.
1. Bestätigen Sie eine **String**-Eingabe mit dem Namen `query`, die leeren Text akzeptiert, ohne andere erforderliche Eingaben.
1. Aktivieren Sie unter **[!UICONTROL LLM-Einstellungen]** den **[!UICONTROL Schreibgeschützten Hinweis]** und **[!UICONTROL Als Widget anzeigen in der Programmoberfläche]**. Die Suchaktion muss eigentlich schreibgeschützt sein.
1. Aktivieren Sie in **[!UICONTROL ChatGPT-Erweiterungen]** die Option **[!UICONTROL Erwähnungen von Composern aktivieren]**.
1. Pro App ist nur ein Anbieter zulässig. Wenn Sie einen Anbieter ersetzen, deaktivieren Sie Erwähnungen auf dem alten Anbieter und speichern Sie ihn, bevor Sie den neuen Anbieter aktivieren.

**Erwartetes Ergebnis:** Suchen Sie in der Composer-Liste der App nach einem bekannten Produkt, erwähnen Sie die Suche, wählen Sie sie aus und bestätigen Sie, dass in der Nachricht auf die gewünschte Ressource verwiesen wird.

Mit der Einstellung „Sichtbarkeit“ wird die Suchaktion für die App verfügbar. Der Anbieter benötigt kein eigenes visuelles Widget.

Im folgenden Beispiel wird **Search Mentions** verwendet, eine reine Textaktion, die nach synthetischen Dokumenten und nicht nach dem Katalog sucht. Die `query`-Eingabe ist eine **Zeichenfolge**, wobei **Erforderlich** deaktiviert ist.

![Aktionsdetails für Suchbegriffe - optionale Zeichenfolgeneingabe mit der Bezeichnung „Abfrage“](/help/assets/guide-chatgpt-extensions/composer-mentions-query.png)

Auf der Registerkarte **[!UICONTROL ChatGPT-Erweiterungen]** der gleichen Aktion ist **[!UICONTROL Erstellen-Erwähnungen aktivieren]** aktiviert.

![Suchbegriffe - für eine Aktion, die nur Text enthält, sind Erwähnungen im Composer aktiviert](/help/assets/guide-chatgpt-extensions/composer-mentions.png)

Wenn eine andere Aktion bereits eine Erwähnungssuche bereitstellt, ist der Umschalter nicht verfügbar und eine Warnung identifiziert diese Aktion. Erwähnungen im vorhandenen Anbieter deaktivieren und vor der Aktivierung eines Ersatzes speichern.

![Composer erwähnt „nicht verfügbar“, da „Erwähnungen suchen“ bereits eine Erwähnungssuche für die App bereitstellt](/help/assets/guide-chatgpt-extensions/composer-mentions-conflict.png)

## Zusätzliche ChatGPT-Widget-Funktionen {#additional-widget-features}

SDK unterstützt auch ChatGPT-spezifische Deep-Links, erweiterten Auswahlkontext, bearbeitbare Entwürfe und Konversations-Targeting. Diese benötigen eine Widget-Implementierung, keinen weiteren Schalter auf dieser Registerkarte.

| Wenn Ihr Widget Folgendes bietet | Ausprobieren |
|---|---|
| Ein Link zu einem Element | Öffnen Sie den Link und bestätigen Sie, dass das beabsichtigte Produkt angezeigt wird |
| Auswahlkontext | Select ist ein nicht sensibles Produkt und stellt dazu eine Frage |
| Ein Entwurf oder eine neue Unterhaltungssteuerung | Bestätigen Sie, dass die Nachricht an der Stelle geöffnet wird, an der sie erwartet wurde, und ein Entwurf nicht automatisch gesendet wird |

Grundlegende Widget-Nachrichten und andere standardmäßige SDK-APIs sind nicht nur ChatGPT. Fragen Sie Ihren Betreuer, welche Erweiterungen Ihr Widget implementiert. Weitere Informationen finden Sie in der [SDK-Dokumentation](https://www.npmjs.com/package/@adobe/llmapps-sdk).

## Ändern oder Entfernen einer Erweiterung {#change-or-remove}

Deaktivieren Sie auf derselben Registerkarte das Kontrollkästchen des Einstiegspunkts oder deaktivieren Sie **[!UICONTROL Erwähnungen von Composern aktivieren]**. Datei löschen, wenn keine Erweiterungen mehr vorhanden sind. Um das Symbol „Freigegeben“ zu entfernen, wählen Sie **[!UICONTROL Symbol löschen]**. Um die Standardeinstellungen für die Anzeige wiederherzustellen, löschen Sie die unterstützten Modi und setzen Sie **[!UICONTROL Erstanzeige]** auf **[!UICONTROL Host-Standard]**.

Beim Entfernen eines Einstiegspunkts werden weder die Aktion noch die Benutzerdateien gelöscht. Siehe [Felddefinitionen und -regeln](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Fehlerbehebung {#troubleshooting}

| Was Sie sehen | Vorgehensweise |
|---|---|
| Funktion oder Steuerelemente fehlen | [Client-Support überprüfen](#before-you-begin). Bestätigen Sie bei Einstiegspunkten, dass ein Widget konfiguriert ist. Claude-Kompatibilität gilt nur für globale Einstiegspunkte; verbinden Sie die App und sehen Sie sich Artefakte an |
| Berichte als inkompatible erforderliche Eingabe speichern | Global/Thread-Bereitstellung: keine Eingaben, Dateibereitstellungen `file` und Erwähnung von Bereitstellung `query`. Bitten Sie den Betreuer, die Nichtübereinstimmung zu beheben. Entfernen Sie keine Eingabe, die die Aktion benötigt |
| Dateieinrichtung oder -anzeige schlägt fehl | Fügen Sie eine unterstützte Erweiterung hinzu, bestätigen Sie die Eingabe des Objekts `file` und verwenden Sie einen kompatiblen Desktop-Client. Das Widget muss dieses Dateiformat implementieren |
| Speichern der Datei schlägt fehl | Bestätigen der Bearbeitungsunterstützung und der Schreibberechtigung. Konflikte ausgleichen, anstatt neuere Inhalte zu überschreiben; übergroße Inhalte reduzieren |
| Symbol-URL kann nicht gespeichert werden | Geben Sie eine gültige Bild-URL oder Daten-URI ein oder löschen Sie das optionale Symbol. Öffentliche HTTPS-Bild-URL bevorzugen |
| Anzeigeeinstellung wird abgelehnt oder ignoriert | Schließen Sie den Anfangsmodus unter den unterstützten Modi ein. Der Host steuert die endgültige Präsentation |
| Erwähnungen können nicht aktiviert werden | Überprüfen Sie das schreibgeschützte Verhalten, die Sichtbarkeit der App und die Eingabe `query`. Entfernen Sie den alten Provider, bevor Sie dessen Ersatz aktivieren. |
| Die Suche gibt keine Elemente oder einen Fehler zurück | Ein bekanntes Element ausprobieren. Leere Ergebnisse können gültig sein. Melden Sie fehlende bekannte Elemente oder Fehler dem Suchbetreuer |
| Aktionen können nicht geladen werden | Verwenden von **[!UICONTROL Aktionen zum erneuten Laden der App]**, wenn angeboten |
| Erstellung des Entwurfs schlägt fehl | Überprüfen Sie den Client-Support. Senden Sie nicht automatisch eine Nachricht, die als Entwurf gedacht war |
| Gespeicherte Änderungen fehlen | In der getesteten Umgebung bereitstellen, die Verbindung aktualisieren und bestätigen, dass Widget-Änderungen veröffentlicht werden |
| Nicht unterstützte Einstellungen Einstiegspunkt-Blöcke speichern | Select unterstützt die Kontrollkästchen Global, Thread oder File oder lässt alle Kontrollkästchen deaktiviert |

Notieren Sie zur Unterstützung das Programm, die Umgebung, den Client, den fehlgeschlagenen Schritt und den sichtbaren Fehler. Schließen Sie keine Token, privaten URLs oder vertraulichen Daten ein.

## Wie geht es weiter {#whats-next}

- [Bereitstellen der App](/help/guides/deploy-your-app.md)
- [Testen der LLM-App als ChatGPT-Plug-in](/help/guides/test-in-chatgpt.md)
- [Anpassen eines generierten Widgets](/help/guides/widgets.md)
