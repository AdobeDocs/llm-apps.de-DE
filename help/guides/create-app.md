---
title: Erstellen der App
description: Erstellen Sie eine Adobe-LLM-App im Playground auf Ihrer Website oder mit Ihren eigenen Repositorys, die zu Cloud Manager hinzugefügt wurden.
source-git-commit: 2dcff804a95a6efba55312810e0b5744df882a00
workflow-type: tm+mt
source-wordcount: '2462'
ht-degree: 1%
---

# Erstellen der App {#create-first-app}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Erfassung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden angerechnet. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Eine LLM-App benötigt zwei Repositorys: eines für die Aktions-Handler und eines für die Widgets sowie die Services, die sie ausführen. Wie in der [Übersicht](/help/overview/overview.md#key-concepts) erläutert, führt ein **Aktionshandler** eine Aufgabe aus, z. B. das Suchen von Produkten, während ein **Widget** das Ergebnis als interaktives Erlebnis in der Konversation darstellt. [!DNL Adobe I/O Runtime] führt die bereitgestellten Handler aus und stellt [!DNL Edge Delivery Services] die Widgets bereit.

**In diesem Handbuch** Erfahren Sie, wie Sie zwischen dem Playground und Ihren eigenen Repositorys wählen und wie Sie die App mit jeder Option erstellen. Testen Sie dann die Playground-App oder fahren Sie mit [Aktionen erstellen](/help/guides/creating-actions.md) für eine App mit Ihren eigenen Repositorys fort.

## Auswählen, wie die App erstellt werden soll {#choose-option}

Öffnen Sie [Adobe LLM Apps](https://experience.adobe.com/llm-apps). Die Begrüßungsseite bietet zwei Möglichkeiten zum Erstellen einer App:

![Begrüßungsseite - LLM-App erstellen und im Playground ausprobieren; rote Konturen markieren beide Optionen](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Probieren Sie es auf dem Spielplatz aus]** | **[!UICONTROL LLM-App erstellen]** |
|---|---|---|
| Verwenden Sie ihn, um | Erkunden Sie das Erlebnis in Minutenschnelle mit einer von Ihrer Website erstellten einsatzbereiten App. | Erstellen Sie eine App in Repositorys, deren Inhaber Sie sind. |
| Sie geben | Einen App-Namen, Ihre Website-URL, ein AEM-Programm und eine Datenregion. | Zwei zu [!DNL Cloud Manager] hinzugefügte Repositorys, ein App-Name und eine Datenregion. |
| Repositorys | Adobe erstellt sie und hostet sie auf [!DNL GitHub]. Sie können Mitarbeiter einladen, in ihnen zu arbeiten. | Ihre Repositorys auf [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] oder [!DNL Azure DevOps]. |
| Aktionen | Adobe analysiert Ihre Website, generiert die Aktionen, prüft sie und stellt die App automatisch (normalerweise in 30-40 Minuten) für die Staging-Umgebung bereit. | Sie starten die Aktionserstellung über die App-Seite oder erstellen selbst Aktionen und überprüfen diese und stellen sie bereit. |
| Nächster Schritt | [Testen Sie die App](#use-the-playground) mit dem Test-Link. | [Aktionen erstellen](/help/guides/creating-actions.md). |

Die Benutzeroberfläche beschreibt den Playground als Sandbox-Umgebung: Ihre Produktions-Website, Programme und vorhandenen Konfigurationen werden nicht geändert. Das Verschieben einer Playground-App in Ihre eigenen Repositorys ist noch nicht verfügbar. Siehe [Verschieben in eigene Repositorys](#move-to-your-own-repositories).

## Erstellen einer Playground-App {#playground}

1. Wählen Sie auf der Begrüßungsseite **[!UICONTROL Im Playground versuchen]** aus. Sie können auch **[!UICONTROL Playground-App erstellen]** aus dem Menü neben **Ihre App** auf der Seite einer App mit Ihren eigenen Repositorys auswählen.
1. Geben Sie den **[!UICONTROL LLM-App-Namen]** ein. Verwenden Sie einen Namen, der die Marke oder das Erlebnis identifiziert, z. B *„Frescopa Coffee*.
1. Geben Sie die **[!UICONTROL Website-URL]** einer öffentlichen Website ein, die die Produkte, Services oder Kundenaufgaben Ihrer Marke darstellt, z. B. `https://frescopa.coffee/`. Die Plattform analysiert diese Website, um die Aktionen der App zu generieren. Verwenden Sie eine Website, die Sie analysieren dürfen.
1. Wählen Sie **[!UICONTROL Website überprüfen]**. Die Plattform öffnet die Website auf die gleiche Weise wie während der Generierung, was bis zu einer Minute dauern kann. Weiter wenn **[!UICONTROL Wir Ihre Website erreicht haben.]** angezeigt. Wenn die Prüfung meldet, dass die Website nicht erreichbar ist, die Adresse korrigieren und erneut überprüfen.
1. Wählen **[!UICONTROL unter „Wer kann diese App verwalten?]** ein AEM-Programm aus. Benutzende mit der AEM-Entwicklerrolle in diesem Programm können die App erstellen und bereitstellen. Ihr AEM-Programm wird nicht geändert.
1. Wählen **[!UICONTROL unter „Application Insights-]**&quot; **[!UICONTROL USA (USA)]** oder **[!UICONTROL Europa (EU)]**.
1. Wählen Sie **[!UICONTROL App erstellen]** aus.

![Erstellen Sie Ihre LLM-App - Playground-App-Details mit dem App-Namen, einer überprüften Website-URL, dem AEM-Programm und der Datenregion; die rote Kontur markiert die Website-URL und die Website überprüfen](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>Die Datenregion AEM-Programm und Programm-Insights kann nach der Erstellung der App nicht mehr geändert werden. Die Region bestimmt, wo die Daten zu Application Insights der App gespeichert werden.

Um abzubrechen, ohne die App zu erstellen, wählen Sie **[!UICONTROL Abbrechen]** und dann **[!UICONTROL Verwerfen]**.

### Warten Sie, bis der Playground bereit ist {#playground-setup}

Die App-Seite zeigt **[!UICONTROL Wir richten Ihren Playground ein]** mit der aktuellen Phase, vom Einrichten des Arbeitsbereichs und dem Erstellen der Aktionen bis zum Erstellen der Testumgebung. Die Einrichtung dauert in der Regel 30-40 Minuten. Sie können die Seite verlassen. Die Einrichtung wird im Hintergrund fortgesetzt.

Während des Setups wird die Plattform:

1. Erstellt die Repositorys der App und verbindet die Widget-Site.
1. Analysiert die Website und identifiziert Kundenaufgaben für die App.
1. Erzeugt Aktionen: Metadaten, Handler mit Tests und Widgets.
1. Überprüft die generierten Aktionen und stellt die App im Staging bereit.

Wenn das Setup fehlschlägt, lesen Sie die Meldung unter **[!UICONTROL Setup wurde nicht abgeschlossen]** und wählen Sie **[!UICONTROL Wiederholen]** aus. Wenn die Seite den Fortschritt nicht überprüfen kann, wird die Einrichtung im Hintergrund fortgesetzt. Wählen Sie **[!UICONTROL Erneut überprüfen]**. Wenn auf der Seite **[!UICONTROL Ihre App wurde nicht im Staging bereitgestellt]** wird, [&#x200B; Sie die Aktionen &#x200B;](/help/guides/creating-actions.md#review-generated-actions) und [stellen Sie die App bereit](/help/guides/deploy-your-app.md).

>[!IMPORTANT]
>
>Generierte Handler verwenden repräsentative Beispieldaten aus Ihrer Website. Der Playground verbindet Ihre App nicht mit Produktions-APIs, Live-Inventar, Zahlungs-Services oder Buchungs-Systemen.

### Playground benutzen {#use-the-playground}

Nach Abschluss des Setups zeigt die App-Seite **Ihr Startpfad** und **Wie man den Playground verwendet**:

![Playground-App-Seite - Ihr Startpfad, der Link zur Testumgebung, die generierten Aktionen mit Widget-Vorschauen und die Bereitstellung; rote Umrisse markieren URL kopieren, Aktionen verwalten und bereitstellen](/help/assets/guide-infrastructure/playground-home.png)

1. **Testen Sie Ihre App und teilen Sie den Link mit Ihren Teamkollegen.** Wählen Sie **[!UICONTROL URL kopieren]**, um den Link **[!UICONTROL Testumgebung]**, die Staging-MCP-Server-URL der App, zu kopieren. Testen Sie damit die App in [ChatGPT](/help/guides/test-in-chatgpt.md) oder [Claude](/help/guides/test-in-claude.md) und teilen Sie sie mit Ihrem Team. Wählen Sie **[!UICONTROL Testanleitung]** siehe Richtlinien) aus.
1. **Überprüfen Sie die Aktionen und Widgets, die wir für Sie erstellt haben.** Jede Karte zeigt eine Aktion und eine Vorschau ihres Widgets an. Wählen Sie **[!UICONTROL Aktionen verwalten]** aus, um die Aktionen zu öffnen, zu bearbeiten oder neue hinzuzufügen. Siehe [Überprüfen der generierten Aktionen](/help/guides/creating-actions.md#review-generated-actions).
1. **Passen Sie Ihre App an und stellen Sie Ihre Änderungen bereit.** Ändern Sie die Geschäftslogik im Handler-Repository oder in der Benutzeroberfläche im Widget-Repository und wählen Sie dann **[!UICONTROL Bereitstellen]** aus. Wählen Sie **[!UICONTROL Anpassungshandbuch]** aus, um Hilfe zu erhalten. Siehe [Anpassen eines generierten Handlers](/help/guides/customize-handler.md) und &quot;[&#x200B; eines generierten Widgets](/help/guides/widgets.md).

### Arbeiten in den Playground-Repositorys {#playground-repository-access}

Adobe hostet die Repositorys der Playground-App auf [!DNL GitHub]. Um in ihnen zu arbeiten, öffnen Sie die **[!UICONTROL der App]** Allgemein **[!UICONTROL .]** Unter **[!UICONTROL Repository-]**:

1. Geben Sie einen **[!UICONTROL GitHub-Benutzernamen]** ein. Mitwirkende müssen nicht zu Ihrer Organisation gehören.
1. Wählen **[!UICONTROL unter]** die Option **[!UICONTROL Kann bearbeiten]** oder **[!UICONTROL Kann anzeigen]**.
1. Wählen Sie **[!UICONTROL Einladen]** aus.

![App-Einstellungen - Repository-Abschnitt mit maskierten Repository-Namen und Repository-Zugriff mit den beschriebenen GitHub-Steuerelementen „Benutzername“, „Zugriff“ und „Einladen“](/help/assets/guide-infrastructure/playground-repository-access.png)

Jede Einladung ermöglicht den Zugriff auf beide Repositorys. Eine App kann bis zu 10 Mitarbeiter haben. Im obigen Abschnitt **[!UICONTROL Repository]** werden die Repositorys aufgelistet. Sie können nach der Erstellung der App nicht mehr geändert werden.

### In eigene Repositorys verschieben {#move-to-your-own-repositories}

**Ihr Startpfad** wird fortgesetzt mit **Migrieren**, **An Plattformen übermitteln** und **Live schalten**. Das Migrieren einer Playground-App in Ihre eigenen Repositorys ist noch nicht verfügbar. Um in Repositorys zu wechseln, deren Inhaber Sie jetzt sind[&#x200B; erstellen Sie eine App mit Ihren eigenen &#x200B;](#your-own-repositories). Die Plattform generiert weiterhin Aktionen von Ihrer Website aus. Sie können auch den AEM-Support kontaktieren , wenn Sie Hilfe beim Verschieben der App benötigen.

## Erstellen einer App mit eigenen Repositorys {#your-own-repositories}

Wählen Sie auf der Startseite die Option **[!UICONTROL LLM-App erstellen]** aus. Sie können auch **[!UICONTROL Neue App erstellen]** aus dem Menü neben **Ihre App** auf der Seite einer App mit Ihren eigenen Repositorys auswählen. Der **[!UICONTROL Erstellen Ihrer LLM-App]**-Assistent umfasst drei Schritte:

**Einrichtung der Aktionsinfrastruktur → Einrichtung der Widget-Infrastruktur → App-Details.**

[!DNL LLM Apps] gelangt über [!DNL Cloud Manager] mit Ihrem Adobe-Konto zu Ihren Repositorys. Sie installieren keine [!DNL GitHub] App.

### Voraussetzungen {#own-repositories-prerequisites}

- Zugriff auf das [!DNL Cloud Manager] Programm, zu dem die App gehören wird.
- Zwei Repositorys, eines für Aktionshandler und eines für Widgets. Leere Repositorys sind in Ordnung, einschließlich eines Repositorys, das nur die README enthält, die von seinem Git-Host erstellt wurde.
- Beide Repositorys [zu Cloud Manager hinzugefügt](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) als private Repositorys, mit validiertem Besitz und dem Status **Bereit**. [!DNL Cloud Manager] müssen in der Lage sein, ihnen zu schreiben. Ein schreibgeschütztes Zugriffstoken reicht nicht aus.

Es werden nur Repositorys aufgelistet, die Sie selbst hosten. Repositorys, die von Adobe in [!DNL Cloud Manager] gehostet werden, werden nicht unterstützt.

#### Ihr Widget-Repository ist eine Edge Delivery Services-Site {#widget-repository-is-an-eds-site}

Widgets werden von einer [!DNL Edge Delivery Services]-Site (EDS) bereitgestellt und Ihr Widget-Repository enthält den Code dieser Site. Stellen Sie sicher, dass das Widget-Repository zu einer EDS-Website gehört oder wird. Es gibt zwei Möglichkeiten, eine einzurichten:

- **Jeder Git-Anbieter mit Bring Your Own Git.** Erstellen Sie die EDS-Site in [!DNL Cloud Manager] und verknüpfen Sie sie mit **Bring Your Own Git** mit Ihrem Repository. [!DNL Cloud Manager] synchronisiert dann den Code des Repositorys mit der Site. Führen Sie diese Schritte aus, bevor Sie den Assistenten starten. Siehe [Eigenes Git mitbringen](https://www.aem.live/developer/byo-git).
- **Ein [!DNL GitHub]-Repository mit AEM Code Sync.** Richten Sie die EDS-Site selbst ein, wie im [Edge Delivery Services-Tutorial](https://www.aem.live/developer/tutorial). Der Assistent führt Sie durch die Installation von AEM Code Sync und die Überprüfung des Zugriffs, nachdem Sie das Repository validiert haben.

Der Widget-Schritt erkennt, welcher Fall zutrifft. Siehe [Einrichten der Widget-](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Selbst wenn Ihr Unternehmen bereits über eine EDS-Website verfügt, erstellen Sie eine separate EDS-Website für Ihre [!DNL LLM Apps] Widgets.

>[!NOTE]
>
>Bei einem leeren Repository schreibt die Validierung die ersten Projektdateien. Wählen Sie die für diese Anwendung vorgesehenen Repositorys aus, bevor Sie **[!UICONTROL Repository validieren]** auswählen.

### Einrichten der Aktionsinfrastruktur

Das Aktions-Repository enthält die Server-seitigen Handler und Tests, die ausgeführt werden, wenn eine LLM-Plattform eine Aktion aufruft.

1. Wählen Sie unter **[!UICONTROL Cloud Manager]** Programm das Programm aus, das Ihr Aktions-Repository enthält.
2. Wählen Sie unter **[!UICONTROL Cloud Manager-]** das Aktions-Repository aus. Wenn er fehlt, fügen Sie ihn [!DNL Cloud Manager] mit **[!UICONTROL Zu Cloud Manager wechseln]** hinzu und aktualisieren Sie dann die Liste.
3. Wählen Sie **[!UICONTROL Repository validieren]** aus. Bei der Validierung wird ein leeres Repository mit dem Adobe LLM Apps-Textbaustein initialisiert. Ein vorhandenes Repository muss ein kompatibles Aktionsprojekt enthalten.
4. Wenn **[!UICONTROL Repository validiert]** angezeigt wird, wählen Sie **[!UICONTROL Nächster Schritt]** aus.

![Einrichtung der Aktionsinfrastruktur - Cloud Manager-Programm und -Repository ausgewählt, Repository validiert](/help/assets/guide-infrastructure/action-repository.png)

Die Plattform sendet den generierten Aktionscode an eine Verzweigung dieses Repositorys. Wenn Sie **[!UICONTROL Als geprüft markieren]** wird die Verzweigung zusammengeführt. Siehe [Erstellen von Aktionen](/help/guides/creating-actions.md).

### Einrichten der Widget-Infrastruktur {#set-up-the-widget-infrastructure}

Widgets sind optionale visuelle Antworten, die an Aktionen angehängt werden, z. B. Produktkarten oder Buchungsformulare. Edge Delivery Services (EDS) stellt sie von einer Site bereit, die Ihr Widget-Repository verwendet.

1. Wählen **[!UICONTROL unter]** Widget-Quelle **[!UICONTROL die Option Widget-Repository manuell]**.

   ![Widget-Infrastruktur-Setup - Widget-Quelle mit Widget-Repository manuell auswählen](/help/assets/guide-infrastructure/widget-source.png)

2. Wählen Sie unter **[!UICONTROL Cloud Manager]** Programm das Programm aus, das das Widget-Repository enthält. Sie kann sich vom Programm des Aktions-Repositorys unterscheiden.
3. Wählen Sie unter **[!UICONTROL Edge Delivery Services-]** das Widget-Repository aus. Wählen Sie nicht das Aktions-Repository.
4. Wählen Sie **[!UICONTROL Repository validieren]** aus. Bei der Validierung wird ein leeres Repository mit dem AEM-Textbaustein initialisiert. Ein vorhandenes Repository muss ein kompatibles EDS-Projekt sein.

Was als Nächstes geschieht, hängt davon ab, wo das Widget-Repository gehostet wird.

#### Widget-Repository bei einem anderen Anbieter (eigenes Git mitbringen) {#widget-repository-byog}

Bei einem Repository auf [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] oder [!DNL GitHub Enterprise] findet die Validierung die EDS-Site, die Links zum Repository [!DNL Cloud Manager]. Der Assistent zeigt die Site unter **[!UICONTROL Edge Delivery Services-Site]** an.

![Einrichtung der Widget-Infrastruktur — Das Widget-Repository wurde validiert und die Edge Delivery Services-Site, mit der Cloud Manager es synchronisiert](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] synchronisiert den Code des Repositorys mit dieser Site, sodass Sie keine AEM-Code-Synchronisierung benötigen. Wählen Sie **[!UICONTROL Nächster Schritt]** aus.

Wenn bei der Validierung gemeldet wird, dass keine Site verknüpft ist, verknüpfen Sie das Repository mit einer EDS-Site in [!DNL Cloud Manager] mit **Eigenes Git einbringen** und überprüfen Sie dann erneut. Siehe [Eigenes Git mitbringen](https://www.aem.live/developer/byo-git).

#### Widget-Repository auf GitHub {#widget-repository-github}

Ein [!DNL GitHub] Repository verwendet AEM Code Sync , um seinen Code zu veröffentlichen. Nach der Validierung zeigt der Assistent **[!UICONTROL Installieren von AEM Code Sync]** an. Verwenden Sie dasselbe Adobe-Konto für [!DNL LLM Apps]-, AEM-Site- und DA-Schreibzugriff.

##### Einrichten des Zugriffs auf die AEM-Site {#aem-site-access}

**Neuinstallation:** Wählen Sie **[!UICONTROL AEM Code Sync installieren]** und gewähren Sie ihr Zugriff auf das Widget-Repository. Führen Sie den Einrichtungsassistenten auf der Installationsbestätigungsseite aus, um sich selbst als Site-Administrator hinzuzufügen.

**Bestehende EDS-Site:** Lassen Sie die AEM Code Sync -Installation bestehen und vergewissern Sie sich, dass sie das ausgewählte Widget-Repository abdeckt. Bitten Sie einen bestehenden Site-Administrator, AEM-Benutzeradmin unter `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` zu öffnen und Ihr Adobe-Konto mit der Rolle `admin` hinzuzufügen. Sie müssen die Codesynchronisierung nicht neu installieren.

Ersetzen Sie `<org>` und `<site>` durch Ihre Organisations- und Site-Namen in AEM. Ihr Site-Administrator kann diese Werte bestätigen.

##### Schreibzugriff für DAM gewähren {#da-write-access}

Bitten Sie sowohl für neue als auch vorhandene Sites einen Administrator der DAM-Organisation, Folgendes zu tun:

1. Öffnen Sie die DAM-Konfiguration unter `https://da.live/config#/<org>/` und ersetzen Sie `<org>` durch die DAM-Organisation, in der die Inhalte Ihrer Site gespeichert sind.
2. Öffnen Sie das **Berechtigungen**. Wenn es nicht vorhanden ist, wählen Sie **[!UICONTROL Tabelle hinzufügen]** benennen Sie es `permissions` und fügen Sie die Spaltenüberschriften **Pfad**, **Gruppen** und **Aktionen** hinzu. Sie können auch eine Spalte **Kommentare** hinzufügen, um jede Regel zu beschreiben.
3. Fügen Sie eine Zeile hinzu, die Ihrem Adobe-Konto Schreibzugriff auf alle Inhalte der Website gewährt: Verwenden Sie den Inhaltspfad der Website in **path**, Ihre E-Mail-Adresse des Adobe-Kontos in **groups** und `write` Sie in **actions**. Speichern Sie die Konfiguration.

   ![DA-Berechtigungsblatt mit Beispielkonten in der Spalte Gruppen und Schreibzugriff in der Spalte Aktionen](/help/assets/guide-infrastructure/da-write-permissions.png)

   Der Screenshot verwendet fiktive Konten. Ersetzen Sie `widget-author@example.com` durch Ihre Adobe-Konto-E-Mail und verwenden Sie den Inhaltspfad Ihrer Site anstelle des organisationsweiten `/ + **`. Die `CONFIG` Zeile ist für Konfigurationsadministratoren. Sie müssen sie nicht ändern, um Inhaltszugriff zu gewähren.

AEM-Site-Rollen gewähren keinen Schreibzugriff auf die geräteübergreifende Analyse. Sie benötigen keinen organisationsweiten Schreibzugriff.

Weitere Informationen zum Konfigurieren von DA-Berechtigungen finden Sie unter [Berechtigungen und Sicherheit](https://www.aem.live/docs/ew/administering/permissions).

##### Überprüfen des AEM-Setups {#validate-aem-setup}

1. Kehren Sie zu [!DNL LLM Apps] zurück und wählen Sie **[!UICONTROL AEM-Setup validieren]**.
2. Wenn **[!UICONTROL AEM-Setup überprüft]** angezeigt wird, wählen Sie **[!UICONTROL Nächster Schritt]**.

Wenn die Validierung fehlschlägt, folgen Sie der Meldung, um den Zugriff auf die [AEM](#aem-site-access)Site oder den [DA-Schreibzugriff](#da-write-access) zu überprüfen, und wiederholen Sie die Validierung.

>[!NOTE]
>
>Der Assistent markiert **[!UICONTROL Cloud Manager Edge Delivery Services verwenden]** als **[!UICONTROL In Kürze verfügbar]** und lässt keine Auswahl zu. Verwenden Sie die Option „Manual widget-repository“.

## Mobile-App-Details eingeben {#app-details}

Der letzte Schritt des Assistenten ist **[!UICONTROL App-Details]**.

1. Geben Sie den **[!UICONTROL LLM-App-Namen]** ein. Verwenden Sie einen Namen, der die Marke oder das Erlebnis identifiziert, z. B *„Frescopa Coffee*.
2. Unter **[!UICONTROL Wer kann diese App verwalten?]** zeigt der Assistent das Programm Ihres Aktions-Repositorys an. Sie kann hier nicht geändert werden.
3. Wählen **[!UICONTROL unter „Application Insights-]**&quot; **[!UICONTROL USA (USA)]** oder **[!UICONTROL Europa (EU)]**.
4. Wählen Sie **[!UICONTROL App erstellen]** aus.

>[!IMPORTANT]
>
>Die Datenregion AEM-Programm und Programm-Insights kann nach der Erstellung der App nicht mehr geändert werden. Die Region bestimmt, wo die Daten zu Application Insights der App gespeichert werden.

Wenn kein AEM-Programm verfügbar ist, bitten Sie Ihren Administrator um Zugriff. Wenn das Laden der Programme fehlschlägt, wählen Sie **[!UICONTROL Programme erneut laden]** aus.

Der Assistent öffnet die App-Seite nach der Erstellung. Beim Erstellen der App wird **nicht** die Aktionserstellung gestartet, sondern über die App-Seite.

Um die Repositorys später zu überprüfen, öffnen Sie die **[!UICONTROL Einstellungen]**. Im Abschnitt **[!UICONTROL Repository]** werden das Programm und der Name jedes Repositorys sowie für ein Widget-Repository, das Bring Your Own Git verwendet, dessen EDS-Site und Herkunft angezeigt. Repositorys können nach der Erstellung der App nicht mehr geändert werden.

![App-Einstellungen - Abschnitt „Repository“ mit den Textbaustein- und Edge Delivery Services-Repositorys, einschließlich verknüpfter Site und Herkunft](/help/assets/guide-infrastructure/settings-repositories.png)

Apps, die zuvor mit der Adobe LLM Apps [!DNL GitHub] App erstellt wurden, funktionieren weiterhin mit ihren vorhandenen Repositorys.

## Nächste Schritte

- **Playground-App** [testen Sie sie](#use-the-playground) mit dem Test-Link und [passen Sie die Handler &#x200B;](/help/guides/customize-handler.md) [&#x200B; Widgets an](/help/guides/widgets.md).
- **App mit Ihren eigenen Repositorys:** fahren Sie mit [Aktionen erstellen](/help/guides/creating-actions.md) fort, um eine Website zu analysieren oder selbst Aktionen zu erstellen.

Informationen zur Beziehung zwischen Aktionsmetadaten, Handlern, Widgets und dem bereitgestellten MCP-Server finden Sie [Wie eine App verkabelt wird](/help/guides/app-architecture.md).
