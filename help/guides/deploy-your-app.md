---
title: Bereitstellen der App
description: Erfahren Sie, wie Sie Ihre Adobe-LLM-App über die Benutzeroberfläche für LLM-Apps für die Staging- und Produktionsumgebung bereitstellen.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---

# Bereitstellen der App {#deploy-your-app}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Nachdem Sie generierte Aktionen überprüft oder Ihren eigenen Handler-Code an das verknüpfte Repository gepusht haben, stellen Sie die App über [!DNL LLM Apps] bereit. Überprüfen Sie für generierte Aktionen die generierte Arbeit und führen Sie sie vor der Bereitstellung zusammen.

**In diesem Handbuch:** Erfahren Sie, wie Sie Ihre App für das Staging bereitstellen, das Bereitstellungsergebnis überprüfen und die MCP-Server-URL zum Testen kopieren. Nach erfolgreichem Testen in der Produktion bereitstellen.

Um eine App mit eigenen Repositorys bereitzustellen, benötigen Sie [die Berechtigung zum Ändern der App](/help/guides/permissions.md#own-repositories). Wenn die App **[!UICONTROL Schreibgeschützt]** anzeigt, ist **[!UICONTROL Bereitstellen]** nicht verfügbar. Siehe [Schreibgeschützte Apps](/help/guides/permissions.md#read-only).

## Starten der Bereitstellung

Öffnen Sie die App-Detailseite und wählen Sie **[!UICONTROL Bereitstellen]** aus.

Select die Zielumgebung und anschließend **[!UICONTROL Bereitstellen]** auswählen.

Wenn Ihre Handler [App-Variablen](/help/guides/app-variables.md) verwenden, konfigurieren Sie sie vor der Bereitstellung für die Zielumgebung. Hinzugefügte, aktualisierte oder gelöschte Variablen werden auf diese Bereitstellung wirksam. Staging- und Produktionsdaten haben unabhängige Werte.

![Bereitstellen - Auswahl der Zielumgebung](/help/assets/guide-onboarding-agent/deploy-stage.png)

Die Bereitstellung erfolgt in vier Schritten:

1. **Vorbereiten** — ruft die Konfiguration ab, die zur Bereitstellung der App erforderlich ist.
2. **Bereitstellung starten** — Startet die Bereitstellung im Hintergrund.
3. **Programm erstellen** — installiert Abhängigkeiten und erstellt den neuesten Repository-Code.
4. **Veröffentlichen** - Veröffentlicht die App in [!DNL Adobe I/O Runtime].

>[!NOTE]
>
>Wenn eine Aktion Metadaten in der Benutzeroberfläche, aber keine übereinstimmende Handler-Datei im Repository hat, registriert die Bereitstellung die Aktion weiterhin. Aufrufe verwenden einen Standard-Stub-Handler, bis Sie den echten Code hinzufügen.

## Nach erfolgreicher Bereitstellung

Wenn alle Schritte abgeschlossen sind, wird im Dialogfeld **[!UICONTROL Erfolgreiche Bereitstellung]** angezeigt.

Um das Dialogfeld zu schließen, wählen Sie **[!UICONTROL Schließen]** aus. Scrollen Sie auf der Seite mit den App-Details zu **[!UICONTROL App testen]**:

![Anwendungsdetails - Kopieren der MCP-Server-URL](/help/assets/guide-onboarding-agent/app-mcp-url.png)

Jede bereitgestellte Umgebung zeigt eine MCP Server URL an. Select **[!UICONTROL URL kopieren]** und zum Erstellen eines Plug-ins oder Connectors in der Ziel-LLM-Plattform verwenden.

Im Abschnitt **Bereitstellungsverlauf** werden die letzten 10 Bereitstellungen angezeigt:

![Bereitstellungsverlauf](/help/assets/guide-deploy/deployment-history.png)

Jede Zeile zeigt die **Zielumgebung** (Staging- oder Produktionsumgebung), den **Status** (Erfolg oder Fehlgeschlagen) und den **, der am**-Datum bereitgestellt wurde. Verwenden Sie die Tabelle, um die Bereitstellungsdaten zu verfolgen und sicherzustellen, dass die neueste Bereitstellung erfolgreich war.

## Konfigurationsänderungen bereitstellen

Änderungen an Aktionsmetadaten, den **[!UICONTROL Sichtbarkeitseinstellungen]** der App-Seite, der Authentifizierung, den App-Variablen und den Analytics-Einstellungen werden bei der nächsten Bereitstellung in dieser Umgebung wirksam. Beim Speichern einer Einstellung wird der bereitgestellte MCP-Server nicht automatisch aktualisiert.

Überprüfen Sie die Zielumgebung jedes Mal. Bei der Bereitstellung im Staging werden nicht dieselben Änderungen in der Produktion bereitgestellt.

Wenn Ihre Anwendung die Analytics-Laufzeitanforderungen oder die SDK-Anforderungen nicht erfüllt, führen Sie vor der erneuten Bereitstellung ein [Upgrade einer bestehenden Anwendung durch](/help/guides/upgrade-existing-app.md).

## Nächster Schritt

- [Testen der bereitgestellten App als ChatGPT-Plug-in](/help/guides/test-in-chatgpt.md).
- [Testen der bereitgestellten App als Claude-Connector](/help/guides/test-in-claude.md).
- [Ereignisse der App an Adobe Analytics oder Customer Journey Analytics senden](/help/guides/analytics-setup.md).
