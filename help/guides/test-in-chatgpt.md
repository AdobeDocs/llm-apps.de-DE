---
title: Testen der LLM-App als ChatGPT-Plug-in
description: Erstellen Sie ein ChatGPT-Plug-in aus Ihrer Adobe LLM Apps MCP-Server-URL und testen Sie es in einer Konversation.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '642'
ht-degree: 0%
---

# Testen der LLM-App als [!DNL ChatGPT]-Plug-in {#test-in-chatgpt}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Nach der Bereitstellung stellt Ihre LLM-App eine MCP-Server-URL bereit. Fügen Sie diese URL [!DNL ChatGPT] als Plug-in hinzu und testen Sie dann die generierten Aktionen und Widgets.

**In diesem Handbuch:** Erfahren Sie, wie Sie Ihre bereitgestellte App mit [!DNL ChatGPT] verbinden und ihre Aktionen und Widgets in einer Konversation testen können. Aktualisieren Sie die Verbindung nach dem Ändern der App.

## Plananforderungen

Ein Konto und einen Arbeitsbereich verwenden, die das Hinzufügen benutzerdefinierter MCP-Server zulassen. Die Verfügbarkeit und die Administratorsteuerung variieren je nach Konto und Arbeitsbereich. Siehe aktuelle [OpenAI-Dokumentation zum Verbinden und Testen des Plug-ins](https://developers.openai.com/plugins/deploy/connect-chatgpt).

## Zugriff auf benutzerdefinierte MCP-Server überprüfen

Öffnen Sie [ChatGPT-Plug-ins](https://chatgpt.com/plugins) und überprüfen Sie, ob Ihr Konto das Hinzufügen eines benutzerdefinierten MCP-Servers zulässt. Wenn für Ihr Konto der Entwicklermodus erforderlich ist, aktivieren Sie diesen Modus mithilfe der Steuerelemente Ihres Kontos. Wenn die benutzerdefinierte MCP-Server-Option fehlt oder blockiert ist, wenden Sie sich an den Workspace-Administrator.

## MCP-Server-URL kopieren

In [!DNL LLM Apps]:

1. Öffnen Sie die App-Detailseite.
2. Suchen Sie nach **[!UICONTROL Programm testen]**.
3. Wählen Sie unter **[!UICONTROL Staging-Umgebung]** die Option **[!UICONTROL URL kopieren]**.

## Erstellen des Plug-ins

1. Öffnen Sie [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. Select **[!UICONTROL Hinzufügen]**, dann **[!UICONTROL Hinzufügen eines benutzerdefinierten MCP-Servers]**.
3. Konfigurieren Sie die Verbindung:
   - **[!UICONTROL Name]** - der Plug-in-Name.
   - **[!UICONTROL Beschreibung]** — optional.
   - Wählen Sie die Verbindungsmethode für den öffentlichen Server aus und geben Sie die vollständige HTTPS-MCP-Server-URL Ihrer App ein.
   - Wählen Sie die Authentifizierungsmethode aus, die Ihrer App entspricht. Für eine öffentliche App mit deaktivierter Authentifizierung verwenden Sie **[!UICONTROL Keine Authentifizierung]**, sofern angeboten.

   >[!NOTE]
   >
   >Wenn Sie die Endbenutzerauthentifizierung aktiviert haben, wählen Sie **[!UICONTROL OAuth]** aus, wenn jede Aktion auf **[!UICONTROL Erforderlich]**, oder **[!UICONTROL Gemischt]** für eine Kombination aus öffentlichen und geschützten Aktionen festgelegt ist, bei denen diese Optionen angeboten werden. Siehe [Endbenutzer bei Ihrem eigenen Identitätsanbieter authentifizieren](/help/guides/authentication.md).

4. Select **[!UICONTROL Ich verstehe und möchte fortfahren]**.
5. Select **[!UICONTROL Als Plug-in erstellen]**.
6. Überprüfen Sie die erkannten Tools und Metadaten und installieren oder verbinden Sie dann das resultierende Plug-in. Vollständige Anmeldung, wenn die App dies erfordert.

OpenAI besitzt die Setup-Benutzeroberfläche. Ihr Layout kann je nach Konto variieren. Die aktuellen [Verbindungsanweisungen](https://developers.openai.com/plugins/deploy/connect-chatgpt) beachten, wenn die angezeigten Kennzeichnungen unterschiedlich sind.

## Testen des Plug-ins

1. Neuen Chat starten.
2. Geben Sie `@` in das Eingabeaufforderungsfeld ein und wählen Sie das installierte Plug-in aus.
3. Stellen Sie eine Frage, die einer der generierten Aktionen entspricht. Beispiel: *Kaffee anzeigen.*

![Veranschaulichende ChatGPT-Antwort - Eine Freskopa-Aktion gibt Produktkarten in der Konversation zurück](/help/assets/guide-onboarding-agent/chatgpt-generated-app.png)

Überprüfen Sie, ob:

- [!DNL ChatGPT] ruft die erwartete Aktion auf.
- Das Widget zeigt die erwarteten Beispieldaten an.
- Die Textantwort entspricht dem Widget.
- Widget-Steuerelemente funktionieren erwartungsgemäß.

Testen Sie auch ungültige Eingaben, leere Ergebnisse, nicht verwandte Eingabeaufforderungen, die die App nicht aufrufen, und Aktionen, die Daten ändern. Überprüfen Sie jede Bestätigungs- und Authentifizierungs-Eingabeaufforderung, anstatt alle Anforderungen im Voraus zu genehmigen.

### Optionale Erweiterungen testen

Wenn Sie [ChatGPT-Erweiterungen](/help/guides/chatgpt-extensions.md) konfiguriert haben, versuchen Sie jeden ausgewählten Einstiegspunkt, jede Anzeigeeinstellung und jede Composer-Suche und vergleichen Sie das Ergebnis mit dem erwarteten Verhalten in diesem Handbuch. Wenn mehrere Einstiegspunkte dasselbe Widget verwenden, testen Sie jede ausgewählte Möglichkeit, es zu öffnen, einschließlich ohne Datei für „Global“ oder „Thread“. Beim Verbinden der App oder Aufrufen einer Aktion in einer Konversation werden diese Funktionen nicht überprüft. [Client-Anforderungen](/help/guides/chatgpt-extensions.md#before-you-begin) zuerst überprüfen: Für Datei-Einstiegspunkte ist ein Desktop erforderlich, und die Web-Unterstützung für OpenAI-Erweiterungen schließt das klassische ChatGPT aus.

## Nach Programmänderungen aktualisieren

Nach dem Ändern von Aktionsbeschreibungen, Eingaben, Authentifizierung oder Widget-Konfiguration:

1. Stellen Sie die aktualisierte App in derselben Umgebung bereit.
2. Öffnen Sie die Verbindung über [ChatGPT-Plug-ins](https://chatgpt.com/plugins) und wählen Sie **[!UICONTROL Aktualisieren]** aus.
3. Überprüfen Sie, ob die angekündigten Aktionen geändert wurden.
4. Beginnen Sie eine neue Unterhaltung und wiederholen Sie die betroffenen Tests.

## Wie geht es weiter

- [Generierte Widgets anpassen](/help/guides/widgets.md).
- [Aktion von Grund auf neu erstellen](/help/guides/create-action.md).
