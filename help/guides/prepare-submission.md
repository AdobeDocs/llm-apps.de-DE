---
title: Vorbereiten der App für die ChatGPT-Übermittlung
description: Verwenden Sie die Adobe-LLM-Apps, um das Einreichungspaket, den Vorbereitungsbericht und Testaufzeichnungen für Ihre App vorzubereiten, und senden Sie dann die App im OpenAI-Portal.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1488'
ht-degree: 0%
---

# Vorbereiten der App für die ChatGPT-Übermittlung {#prepare-submission}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Um Ihre App im Plug-in-Verzeichnis [!DNL ChatGPT] aufzulisten, laden Sie ein Übermittlungspaket in OpenAI hoch. [!DNL LLM Apps] hilft Ihnen bei der Vorbereitung. Es erstellt das ZIP-Paket aus Ihrer App, sendet Testanfragen an Ihre bereitgestellte App und zeichnet die Ergebnisse auf, damit Sie sie überprüfen können. Anschließend laden Sie das Paket hoch und schließen die Übermittlung im OpenAI-Portal ab.

**In diesem Handbuch:** Erfahren Sie, wie Sie in [!DNL LLM Apps] ein Übermittlungspaket für Ihre App vorbereiten und was Sie als Nächstes im OpenAI-Portal tun können.

>[!NOTE]
>
>[!DNL LLM Apps] übermittelt Ihre App nicht an OpenAI. Entwickler- und Domain-Verifizierung, Verbindungstests, Überprüfungen und Veröffentlichungen finden im OpenAI-Portal statt. Siehe [Hochladen und Senden Ihres Plug-ins](https://developers.openai.com/plugins/deploy/submission).

## Voraussetzungen

- Stellen Sie sicher, dass Sie Änderungen an der App vornehmen können. Das Speichern von Übermittlungsdetails und das Vorbereiten eines Pakets ändern die App, sodass keine schreibgeschützte App vorbereitet werden kann. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md#own-repositories).
- [App bereitstellen](/help/guides/deploy-your-app.md) für **Produktion**. [!DNL LLM Apps] sendet seine Testanfragen an die Produktionsversion Ihrer App.
- Stellen Sie sicher, dass die Aktionen, die Sie veröffentlichen möchten, überprüft und aktiviert werden.
- Halten Sie Ihren Herausgebernamen bereit, und geben Sie die URLs Ihrer Support-Seite, die Datenschutzrichtlinie und die Nutzungsbedingungen an.
- Zwei Symbole stehen bereit: ein Logo und ein Composer-Symbol. Jedes muss ein quadratisches, nicht animiertes PNG sein, 64-4096 Pixel pro Seite und nicht größer als 1 MiB. Verwenden Sie nur Bilder, die zur Veröffentlichung berechtigt sind.
- Wenn Ihre App [Endbenutzer authentifiziert](/help/guides/authentication.md), registrieren Sie einen OAuth-Client für [!DNL ChatGPT] bei Ihrem Identitätsanbieter, es sei denn, Ihr Identitätsanbieter unterstützt dynamische Client-Registrierung (DCR) oder Client-ID-Metadatendokumente (CIMD).

## Öffnen, zur Übermittlung vorbereiten

Nachdem Sie Ihre App zum ersten Mal für die Produktion bereitgestellt haben, zeigt die App-Seite die Karte **[!UICONTROL Vorbereiten der Übermittlung]** unter **[!UICONTROL Programm testen]**.

![Vorbereitung auf die Übermittlung - Status und Einrichtung der Produktionsvorbereitung](/help/assets/guide-submission/submission-card.png)

Select **[!UICONTROL Einrichten]**. Später ändert sich die Schaltfläche auf der Karte und zeigt den nächsten Schritt an, z. B. **[!UICONTROL Fortschritt anzeigen]** oder **[!UICONTROL Ergebnisse anzeigen]**.

Das Dialogfeld **[!UICONTROL Vorbereitung auf Übermittlung]** wird geöffnet. Es umfasst drei Abschnitte: **[!UICONTROL Einrichten und Vorbereiten]**, **[!UICONTROL Ergebnisse]** und **[!UICONTROL Ausführungsverlauf]**.

## Hinzufügen der Übermittlungsdetails

In **[!UICONTROL Einrichten und Vorbereiten]**:

1. Geben Sie unter **[!UICONTROL Publisher &amp; legal]** **[!UICONTROL Publisher-Name]**, **[!UICONTROL Support-URL]**, **[!UICONTROL URL für Datenschutzrichtlinien]** und **[!UICONTROL URL für die Nutzungsbedingungen]** ein.
   - Geben Sie für **[!UICONTROL Publisher-Name]** den öffentlichen Namen ein, den Sie als Publisher im OpenAI-Portal verifizieren werden.
   - Geben Sie für **[!UICONTROL Support-URL]** die URL einer Support- oder Kontaktseite ein. Eine E-Mail-Adresse wird nicht akzeptiert.
   - Die Datenschutzrichtlinie muss die Daten beschreiben, die Ihre App, Authentifizierung, Widget und Analytics erfassen und verwenden.
2. Wählen Sie unter **[!UICONTROL Genehmigte Symbole]** **[!UICONTROL Logo auswählen]** und dann **[!UICONTROL Composer-Symbol auswählen]** und wählen Sie jeweils eine PNG-Datei aus.
3. Wenn Ihre App die Authentifizierung verwendet, öffnen Sie **[!UICONTROL OAuth-Client-Registrierung]** und wählen Sie aus, wie [!DNL ChatGPT] einen OAuth-Client erhält. Wählen Sie nur eine Option aus, die Ihr Identitätsanbieter unterstützt:
   - **[!UICONTROL Bereitgestellt]** - Sie haben einen Client für [!DNL ChatGPT] registriert. Geben Sie die **[!UICONTROL registrierte Client-ID]** ein. Geben Sie nicht Ihre Adobe IMS-Client-ID ein.
   - **[!UICONTROL DCR]**-[!DNL ChatGPT] registriert einen Client mithilfe der dynamischen Client-Registrierung.
   - **[!UICONTROL CIMD]** - [!DNL ChatGPT] identifiziert sich mit einem Client-ID-Metadatendokument.

   [!DNL LLM Apps] fragt nie nach einem Client-Geheimnis.
4. Optional können Sie **[!UICONTROL zusätzliche Übermittlungsdetails]** öffnen und den Auflistungstext, den Paketnamen und die Version, Kaufdetails, die gehostete Demo-URL, die unterstützten Länder und die Versionshinweise eingeben. Wenn Sie ein Feld leer lassen, entwirft [!DNL LLM Apps] den Text nach Möglichkeit. Alles, was nicht entworfen werden kann, wird später unter **[!UICONTROL Vor dem Senden]** angezeigt.
5. Select **[!UICONTROL Änderungen speichern]**.

![Einrichten und Vorbereiten - Veröffentlicher- und Rechtsdetails, genehmigte Symbole und Änderungen speichern](/help/assets/guide-submission/submission-setup.png)

Die Vorbereitung verwendet nur die gespeicherten Details und Symbole.

>[!TIP]
>
>OpenAI-Reviewer benötigen ein Demovideo Ihrer App, das idealerweise in [!DNL ChatGPT] aufgezeichnet wird, unter einer URL, die sie öffnen können. Die Testaufzeichnung von [!DNL LLM Apps] dient zu Ihren eigenen Prüfungen und ersetzt diese Demo nicht. Zeichnen Sie die Demo auf, laden Sie sie an einen Speicherort hoch, auf den Reviewer zugreifen können, und geben Sie ihre URL in **[!UICONTROL gehostete Demo-URL]** ein, bevor Sie das Paket vorbereiten.

## Paket vorbereiten

Überprüfen Sie unter **[!UICONTROL Paket vorbereiten]** die **[!UICONTROL Bereitschaft]**. **[!UICONTROL Bereit zur Vorbereitung]** bedeutet, dass Ihre gespeicherten Details den Anforderungen entsprechen. Andernfalls werden im Abschnitt fehlende Elemente aufgelistet, z. B. erforderliche Details oder eine erfolgreiche Produktionsbereitstellung.

1. Lesen Sie **[!UICONTROL Was passiert, wenn Sie vorbereiten]**. [!DNL LLM Apps] erstellt das Paket und sendet Testanfragen an die bereitgestellte App. Dies kann einige Minuten dauern, und die Testanfragen können in der Analyse Ihrer App angezeigt werden.
2. Select the **[!UICONTROL Ich weiß, dass dadurch meine bereitgestellte App aufgerufen wird, um Überprüfungsnachweise vorzubereiten.]** Kontrollkästchen.
3. Select **[!UICONTROL Paket vorbereiten]**.

![Paket vorbereiten - Bereit zur Vorbereitung, Kontrollkästchen zur Bestätigung und Paket vorbereiten](/help/assets/guide-submission/submission-prepare.png)

Während der Vorbereitung wird im Dialogfeld **[!UICONTROL Vorbereitung läuft]** angezeigt. [!DNL LLM Apps] verwendet Ihre App und Details so wie bei der Auswahl von **[!UICONTROL Paket vorbereiten]**.

![Vorbereitung läuft - Fortschrittsleiste und Startzeit](/help/assets/guide-submission/submission-progress.png)

Sie können das Dialogfeld schließen und später zurückkehren. Die Vorbereitung wird im Hintergrund fortgesetzt und die Karte auf der App-Seite zeigt **[!UICONTROL Paket wird vorbereitet]**, bis der Vorgang abgeschlossen ist. Wenn die Vorbereitung fehlschlägt, werden Ihre gespeicherten Details beibehalten.

## Überprüfen der Ergebnisse

Nach Abschluss der Vorbereitung **[!UICONTROL Ergebnisse]** öffnen. Am Anfang des Abschnitts finden Sie eine Zusammenfassung des Ergebnisses. **[!UICONTROL Vorbereitung muss berücksichtigt werden]** bedeutet, dass [!DNL LLM Apps] einen Paketentwurf erstellt hat, aber Probleme gefunden hat, die zuerst behoben werden müssen, z. B. rechtliche Platzhalter-Links.

![Ergebnisse - Vorbereitungszusammenfassung, Bericht herunterladen, Paket herunterladen und Aufzeichnung herunterladen](/help/assets/guide-submission/submission-results.png)

- **[!UICONTROL Paket und Bericht]** - Wählen Sie **[!UICONTROL Paket herunterladen]**, um die ZIP-Datei für die Übermittlung zu erhalten, und **[!UICONTROL Bericht herunterladen]**, um den Vorbereitungsbericht zu erhalten. **[!UICONTROL Paket herunterladen]** ist nur verfügbar, wenn die Vorbereitung ein vollständiges Paket erzeugt.
- **[!UICONTROL Aufzeichnungen überprüfen]** - Wählen Sie **[!UICONTROL Aufzeichnung herunterladen]** und sehen Sie sich das Video an, um zu bestätigen, dass sich Ihre App wie beabsichtigt verhält. Ein Video kann mehrere Testfälle enthalten.
- **[!UICONTROL Testfälle]** - Überprüfen Sie für jeden Testfall die gesendete Anfrage und ihren Status. Öffnen Sie **[!UICONTROL das erwartete Verhalten]**, um zu sehen, was die App tun sollte. In einigen Testfällen werden Dinge angefragt, die Ihre App nicht unterstützt. Für diese sollte die App die Anfrage ablehnen, ohne eine Aktion aufzurufen.

![Testfälle - ein Überprüfungsfall mit seiner Anfrage, dem erwarteten Verhalten und dem aufgezeichneten Status](/help/assets/guide-submission/submission-test-cases.png)

Die Aufzeichnungen stammen aus der Testumgebung [!DNL LLM Apps]. Sie bedeuten nicht, dass [!DNL ChatGPT] Ihre App verifiziert hat oder dass OpenAI sie genehmigt hat.

**[!UICONTROL Vor dem Senden]** listet die Details auf, die Sie noch bestätigen oder eingeben müssen, z. B. die Paketversion, ob die App Käufe umfasst, die gehostete Demo-URL, unterstützte Länder und Versionshinweise. Unter der Liste zeigt jede Prüfung **BESTANDEN**, **WARNUNG** oder **FEHLGESCHLAGEN**. Erweitern Sie eine Prüfung, um die Details anzuzeigen. Um ein Detail zu beheben, wählen Sie **[!UICONTROL Details aktualisieren]**, speichern Sie Ihre Änderungen und bereiten Sie das Paket erneut vor.

![Vor der Übermittlung - verbleibende Details, Aktualisierungsdetails und Paketprüfungen](/help/assets/guide-submission/submission-before-submit.png)

Wenn Sie Ihre App oder Ihre Details nach der Vorbereitung ändern, zeigt **[!UICONTROL Ergebnisse]** **[!UICONTROL App oder seit dieser Ausführung geänderte Eingaben an]**. Select **[!UICONTROL Bereiten Sie]** erneut vor, um ein neues Paket aus der aktuellen App und Details zu erstellen. **[!UICONTROL Durchgangsverlauf]** listet frühere Vorbereitungen auf. Das Öffnen einer Datei ändert Ihre gespeicherten Details nicht.

## Senden im OpenAI-Portal

Wenn das Paket fertig ist, laden Sie es herunter und folgen Sie [Hochladen und senden Sie Ihr Plug-in](https://developers.openai.com/plugins/deploy/submission) in der OpenAI-Dokumentation an:

1. Laden Sie die ZIP-Datei hoch und beheben Sie alle Probleme, die die automatischen Prüfungen finden.
2. MCP-Server verbinden und Domain-Verifizierung abschließen.
3. Geben Sie die Informationen zur Überprüfung ein, einschließlich Anmeldedetails für Reviewer, wenn Ihre Mobile App eine Anmeldung erfordert, und senden Sie die Mobile App zur Überprüfung.
4. Veröffentlichen Sie das genehmigte Plug-in.

So überprüfen Sie Ihre Domain:

1. Kopieren Sie nach dem Hochladen des Pakets das Challenge-Token, das im OpenAI-Portal angezeigt wird.
2. Öffnen Sie in [!DNL LLM Apps] die **[!UICONTROL Einstellungen]** > **[!UICONTROL Übermittlung]** Ihrer App.
3. Fügen Sie unter **[!UICONTROL Domain-Verifizierung]** das Token in das **[!UICONTROL OpenAI-Challenge-Token]** ein und wählen Sie **[!UICONTROL Speichern]** aus.
4. [Stellen Sie Ihre App](/help/guides/deploy-your-app.md) erneut für die Produktion bereit. Das Token wird erst nach der nächsten Bereitstellung veröffentlicht.
5. Kehren Sie zum OpenAI-Portal zurück und schließen Sie die Verifizierung ab.

[!DNL LLM Apps] stellt das Token unter `/.well-known/openai-apps-challenge` in der Domain Ihrer App bereit, sodass Sie es nicht selbst hosten müssen.

### Tipps für eine reibungslose Überprüfung

- **Überprüfen Sie die Authentifizierung jeder Aktion.** Wenn das OpenAI-Portal Ihren MCP-Server scannt, ruft es jede Aktion auf. Wenn eine Aktion als authentifizierungspflichtig markiert ist, der Aufruf jedoch nicht authentifiziert werden kann, schlägt der Scan fehl. Anschließend müssen Sie die App korrigieren, ein neues Paket vorbereiten und erneut hochladen.
- **Planen Sie Zeit für die Überprüfung ein.** Nach dem Senden überprüft OpenAI Ihre App, bevor Sie sie veröffentlichen können, und sendet Feedback per E-Mail. Berücksichtigen Sie diese Zeit bei der Planung Ihres Veröffentlichungsdatums.
- **Laden Sie ein neues Paket hoch, wenn sich die Listendetails ändern.** Nach der Veröffentlichung übernimmt [!DNL ChatGPT] Änderungen an Ihrem MCP-Server automatisch, wenn Sie ihn erneut bereitstellen. Änderungen an den Listendetails oder anderen Paketmetadaten erfordern ein neues Paket. In [!DNL LLM Apps] erneut vorbereiten und im OpenAI-Portal hochladen.

## Verwandt

- [Bereitstellen der App](/help/guides/deploy-your-app.md)
- [Testen der LLM-App als ChatGPT-Plug-in](/help/guides/test-in-chatgpt.md)
- [Konfigurieren von ChatGPT-Erweiterungen](/help/guides/chatgpt-extensions.md)
