---
title: Erstellen der App
description: Erstellen Sie eine Adobe-LLM-App im Playground auf Ihrer Website oder mit Ihren eigenen Repositorys, die zu Cloud Manager hinzugefügt wurden.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# Erstellen der App {#create-first-app}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Eine LLM-App benötigt zwei Repositorys: eines für die Aktions-Handler und eines für die Widgets sowie die Services, die sie ausführen. Wie in der [Übersicht](/help/overview/overview.md#key-concepts) erläutert, führt ein **Aktions-Handler** eine Aufgabe aus, z. B. das Suchen von Produkten, während ein **Widget** das Ergebnis als interaktives Erlebnis in der Konversation darstellt. [!DNL Adobe I/O Runtime] führt die bereitgestellten Handler aus, und [!DNL Edge Delivery Services] bedient die Widgets.

**In diesem Handbuch:** Erfahren Sie, wie Sie zwischen dem Playground und Ihren eigenen Repositorys wählen und die App mit jeder Option erstellen können. Testen Sie dann die Playground-App oder fahren Sie mit [Aktionen erstellen](/help/guides/creating-actions.md) für eine App mit Ihren eigenen Repositorys fort.

## Auswählen, wie die App erstellt werden soll {#choose-option}

Öffnen Sie [Adobe LLM-Apps](https://experience.adobe.com/llm-apps). Die Begrüßungsseite bietet zwei Möglichkeiten zum Erstellen einer App:

![Begrüßungsseite - LLM-App erstellen und im Playground ausprobieren; rote Konturen markieren beide Optionen](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Auf dem Spielplatz ausprobieren]** | **[!UICONTROL LLM-App erstellen]** |
|---|---|---|
| Verwenden Sie ihn, um | Erkunden Sie das Erlebnis in Minutenschnelle mit einer von Ihrer Website erstellten einsatzbereiten App. | Erstellen Sie eine App in Repositorys, deren Inhaber Sie sind. |
| Sie geben | Einen App-Namen, Ihre Website-URL, ein AEM-Programm und eine -Umgebung sowie eine Datenregion. | Zwei zu [!DNL Cloud Manager] hinzugefügte Repositorys, ein App-Name, eine AEM-Umgebung und eine Datenregion. Außerdem benötigen Sie [Berechtigungen in dieser Umgebung](/help/guides/permissions.md#own-repositories). |
| Repositorys | Adobe erstellt sie und hostet sie auf [!DNL GitHub]. Sie können Mitarbeiter einladen, in ihnen zu arbeiten. | Ihre Repositorys auf [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] oder [!DNL Azure DevOps]. |
| Aktionen | Adobe analysiert Ihre Website, generiert die Aktionen, prüft sie und stellt die App automatisch (normalerweise in 30-40 Minuten) für die Staging-Umgebung bereit. | Sie starten die Aktionserstellung über die App-Seite oder erstellen selbst Aktionen und überprüfen diese und stellen sie bereit. |

Die Benutzeroberfläche beschreibt den Playground als Sandbox-Umgebung: Ihre Produktions-Website, Programme und vorhandenen Konfigurationen werden nicht geändert. Das Verschieben einer Playground-App in Ihre eigenen Repositorys ist noch nicht verfügbar. Siehe [Verschieben in eigene Repositorys](#move-to-your-own-repositories).

## Playground-App erstellen {#playground}

1. Wählen Sie auf der Begrüßungsseite **[!UICONTROL Auf Playground versuchen]**. Sie können auch **[!UICONTROL Playground-App erstellen]** aus dem Menü neben **Ihre App** auf der Seite einer App mit eigenen Repositorys auswählen.
1. Geben Sie den **[!UICONTROL LLM-App-Namen]** ein. Verwenden Sie einen Namen, der die Marke oder das Erlebnis identifiziert, z. B. *Frescopa-Kaffee*.
1. Geben Sie die **[!UICONTROL Website-URL]** einer öffentlichen Website ein, die die Produkte, Services oder Kundenaufgaben Ihrer Marke darstellt, z. B. `https://frescopa.coffee/`. Die Plattform analysiert diese Website, um die Aktionen der App zu generieren. Verwenden Sie eine Website, die Sie analysieren dürfen.
1. Wählen Sie unter **[!UICONTROL Wer kann diese App verwalten?]** das **[!UICONTROL AEM-Programm]** und die **[!UICONTROL AEM-Umgebung]** aus, zu der die App gehört. Ihr AEM-Programm und Ihre Umgebung werden nicht geändert.
1. Wählen Sie unter **[!UICONTROL Datenregion zu Application Insights]** **[!UICONTROL Vereinigte Staaten (USA)]** oder **[!UICONTROL Europa (EU)]**.
1. Select **[!UICONTROL App erstellen]**.

![Erstellen Sie Ihre LLM-App - Playground-App-Details mit dem App-Namen, der Website-URL, einem ausgewählten AEM-Programm und der AEM-Umgebung (maskierte Namen) sowie der Datenregion. Die roten Konturmarken Wer kann diese App verwalten?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>Die Datenregion AEM-Programm, AEM-Umgebung und Programm-Insights kann nach der Erstellung der App nicht mehr geändert werden. Die Region bestimmt, wo die Daten zu Application Insights der App gespeichert werden.

Um den Vorgang zu beenden, ohne die App zu erstellen, wählen Sie **[!UICONTROL Abbrechen]** und dann **[!UICONTROL Verwerfen]**.

### Warten Sie, bis der Playground bereit ist {#playground-setup}

Die App-Seite zeigt **[!UICONTROL Wir richten Ihren Playground]** mit der aktuellen Phase ein, vom Einrichten des Arbeitsbereichs und Erstellen der Aktionen bis zum Erstellen der Testumgebung. Die Einrichtung dauert in der Regel 30-40 Minuten. Sie können die Seite verlassen. Die Einrichtung wird im Hintergrund fortgesetzt.

Während des Setups wird die Plattform:

1. Erstellt die Repositorys der App und verbindet die Widget-Site.
1. Analysiert die Website und identifiziert Kundenaufgaben für die App.
1. Erzeugt Aktionen: Metadaten, Handler mit Tests und Widgets.
1. Überprüft die generierten Aktionen und stellt die App im Staging bereit.

Wenn das Setup fehlschlägt, lesen Sie die Nachricht unter **[!UICONTROL Setup wurde nicht abgeschlossen]** und wählen Sie **[!UICONTROL Erneut versuchen]** aus. Wenn die Seite den Fortschritt nicht überprüfen kann, wird die Einrichtung im Hintergrund fortgesetzt. Wählen Sie **[!UICONTROL Erneut überprüfen]**. Wenn auf der Seite **[!UICONTROL Ihre App wurde nicht für Staging]** bereitgestellt, [überprüfen Sie die Aktionen](/help/guides/creating-actions.md#review-generated-actions) und [stellen Sie die App](/help/guides/deploy-your-app.md) selbst bereit.

>[!IMPORTANT]
>
>Generierte Handler verwenden repräsentative Beispieldaten aus Ihrer Website. Der Playground verbindet Ihre App nicht mit Produktions-APIs, Live-Inventar, Zahlungs-Services oder Buchungs-Systemen.

### Playground benutzen {#use-the-playground}

Nach Abschluss des Setups zeigt die App-Seite **Ihren Startpfad** und **Wie man den Playground verwendet**:

![Seite der Playground-App - Ihr Startpfad, der Link zur Testumgebung, die generierten Aktionen mit Widget-Vorschauen und die Bereitstellung. Rote Umrisse markieren URL kopieren, Aktionen verwalten und bereitstellen](/help/assets/guide-infrastructure/playground-home.png)

1. **Testen Sie Ihre App und teilen Sie den Link mit Ihren Teamkollegen.** Select **[!UICONTROL URL kopieren]**, um den Link **[!UICONTROL Testumgebung]**, die Staging-MCP-Server-URL der App, zu kopieren. Testen Sie damit die App in [ChatGPT](/help/guides/test-in-chatgpt.md) oder [Claude](/help/guides/test-in-claude.md) und teilen Sie sie mit Ihrem Team. Select **[!UICONTROL Eine Testanleitung finden Sie unter Richtlinien]**.
1. **Überprüfen Sie die Aktionen und Widgets, die wir für Sie erstellt haben.** Jede Karte zeigt eine Aktion und eine Vorschau ihres Widgets an. Select **[!UICONTROL Aktionen verwalten]**, um die Aktionen zu öffnen, zu bearbeiten oder neue hinzuzufügen. Siehe [Überprüfen der generierten Aktionen](/help/guides/creating-actions.md#review-generated-actions).
1. **Passen Sie Ihre App an und stellen Sie Ihre Änderungen bereit.** Ändern Sie die Geschäftslogik im Handler-Repository oder in der Benutzeroberfläche im Widget-Repository und wählen Sie dann **[!UICONTROL Bereitstellen]**. Hilfe zur Anpassung von Select **&#x200B;**. Siehe [Generierten Handler anpassen](/help/guides/customize-handler.md) und [Generiertes Widget anpassen](/help/guides/widgets.md).

### Arbeiten in den Playground-Repositorys {#playground-repository-access}

Adobe hostet die Repositorys der Playground-App auf [!DNL GitHub]. Um in ihnen zu arbeiten, öffnen Sie die **[!UICONTROL Einstellungen]** und dann **[!UICONTROL Allgemein]** der App. Unter **[!UICONTROL Repository-Zugriff]**:

1. Geben Sie einen **[!UICONTROL GitHub-Benutzernamen]** ein. Mitwirkende müssen nicht zu Ihrer Organisation gehören.
1. Wählen Sie unter **[!UICONTROL Zugriff]** die Option **[!UICONTROL Kann bearbeiten]** oder **[!UICONTROL Kann anzeigen]**.
1. Select **[!UICONTROL Einladen]**.

![App-Einstellungen - Repository-Abschnitt mit maskierten Repository-Namen und Repository-Zugriff mit den beschriebenen GitHub-Steuerelementen „Benutzername“, „Zugriff“ und „Einladen“](/help/assets/guide-infrastructure/playground-repository-access.png)

Jede Einladung ermöglicht den Zugriff auf beide Repositorys. Eine App kann bis zu 10 Mitarbeiter haben. Im obigen Abschnitt **[!UICONTROL Repository]** werden die Repositorys aufgelistet. Sie können nach der Erstellung der App nicht mehr geändert werden.

### In eigene Repositorys verschieben {#move-to-your-own-repositories}

**Ihr Pfad zum Launch** wird fortgesetzt mit **Migrieren**, **Senden an Plattformen** und **Live schalten**. Das Migrieren einer Playground-App in Ihre eigenen Repositorys ist noch nicht verfügbar. Um in Repositorys zu wechseln, deren Inhaber Sie jetzt sind, [erstellen Sie eine App mit Ihren eigenen Repositorys](#your-own-repositories). Die Plattform generiert weiterhin Aktionen von Ihrer Website aus. Sie können auch den AEM-Support kontaktieren , wenn Sie Hilfe beim Verschieben der App benötigen.

## Erstellen einer App mit eigenen Repositorys {#your-own-repositories}

Wählen Sie auf der Startseite **[!UICONTROL LLM-App erstellen]**. Sie können auch **[!UICONTROL Neue App erstellen]** aus dem Menü neben **Ihre App** auf der Seite einer App mit eigenen Repositorys auswählen. Der Assistent **[!UICONTROL Erstellen einer LLM-App]** umfasst drei Schritte:

**Einrichtung der Aktionsinfrastruktur → Einrichtung der Widget-Infrastruktur → App-Details.**

[!DNL LLM Apps] erreicht Ihre Repositorys über [!DNL Cloud Manager] mithilfe Ihres Adobe-Kontos. Sie installieren keine [!DNL GitHub]-App.

### Voraussetzungen {#own-repositories-prerequisites}

- Die Berechtigungen zum Verwalten von Apps in der AEM-Umgebung, zu der die App gehören wird: Zugriff auf das [!DNL Cloud Manager]-Programm, die **Entwicklerrolle**, eine [!DNL App Builder]-Berechtigung und **AEM-Administratoren**-Mitgliedschaft in der Umgebung. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md).
- Zwei Repositorys im selben [!DNL Cloud Manager]-Programm, eines für Aktions-Handler und eines für Widgets. Leere Repositorys sind in Ordnung, einschließlich eines Repositorys, das nur die README enthält, die von seinem Git-Host erstellt wurde.
- Beide Repositorys [&#x200B; wurden Cloud Manager](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) als private Repositorys hinzugefügt, wobei die Eigentümerschaft validiert wurde und der Status **Bereit** ist. [!DNL Cloud Manager] muss in der Lage sein, ihnen zu schreiben. Ein schreibgeschütztes Zugriffstoken reicht nicht aus.

Es werden nur Repositorys aufgelistet, die Sie selbst hosten. Von Adobe in [!DNL Cloud Manager] gehostete Repositorys werden nicht unterstützt.

#### Ihr Widget-Repository ist eine Edge Delivery Services-Site {#widget-repository-is-an-eds-site}

Widgets werden von einer [!DNL Edge Delivery Services] (EDS)-Site bereitgestellt und Ihr Widget-Repository enthält den Code dieser Site. Stellen Sie sicher, dass das Widget-Repository zu einer EDS-Website gehört oder wird. Es gibt zwei Möglichkeiten, eine einzurichten:

- **Jeder Git-Anbieter mit eigener Git-Funktion.** Erstellen Sie die EDS-Site in [!DNL Cloud Manager] und verknüpfen Sie sie mit **Eigenes Git hinzufügen** mit Ihrem Repository. [!DNL Cloud Manager] synchronisiert dann den Code des Repositorys mit der Site. Führen Sie diese Schritte aus, bevor Sie den Assistenten starten. Siehe [Eigenes Git mitbringen](https://www.aem.live/developer/byo-git).
- **Ein [!DNL GitHub]-Repository mit AEM Code Sync.** Richten Sie die EDS-Site selbst ein, wie im [Edge Delivery Services-Tutorial](https://www.aem.live/developer/tutorial). Der Assistent führt Sie durch die Installation von AEM Code Sync und die Überprüfung des Zugriffs, nachdem Sie das Repository validiert haben.

Der Widget-Schritt erkennt, welcher Fall zutrifft. Siehe [Einrichten der Widget-Infrastruktur](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Selbst wenn Ihr Unternehmen bereits über eine EDS-Site verfügt, erstellen Sie eine separate EDS-Site für Ihre [!DNL LLM Apps] Widgets.

>[!NOTE]
>
>Bei einem leeren Repository schreibt die Validierung die ersten Projektdateien. Wählen Sie Repositorys für diese Anwendung aus, bevor Sie **[!UICONTROL Repository validieren]** auswählen.

### Einrichten der Aktionsinfrastruktur

Das Aktions-Repository enthält die Server-seitigen Handler und Tests, die ausgeführt werden, wenn eine LLM-Plattform eine Aktion aufruft.

1. Wählen Sie unter **[!UICONTROL Cloud Manager-Programm]** das Programm aus, das Ihr Aktions-Repository enthält.
2. Wählen Sie unter **[!UICONTROL Cloud Manager-Repository]** das Aktions-Repository aus. Wenn sie fehlt, fügen Sie sie in [!DNL Cloud Manager] mit **[!UICONTROL Zur Cloud Manager]** wechseln und aktualisieren Sie dann die Liste.
3. Select **[!UICONTROL Repository validieren]**. Bei der Validierung wird ein leeres Repository mit dem Adobe LLM Apps-Textbaustein initialisiert. Ein vorhandenes Repository muss ein kompatibles Aktionsprojekt enthalten.
4. Wenn **[!UICONTROL Repository validiert]** angezeigt wird, wählen Sie **[!UICONTROL Nächster Schritt]** aus.

![Einrichtung der Aktionsinfrastruktur - Cloud Manager-Programm und -Repository ausgewählt, Repository validiert](/help/assets/guide-infrastructure/action-repository.png)

Die Plattform sendet den generierten Aktionscode an eine Verzweigung dieses Repositorys. Bei Auswahl von **[!UICONTROL Als geprüft markieren]** wird die Verzweigung zusammengeführt. Siehe [Aktionen erstellen](/help/guides/creating-actions.md).

### Einrichten der Widget-Infrastruktur {#set-up-the-widget-infrastructure}

Widgets sind optionale visuelle Antworten, die an Aktionen angehängt werden, z. B. Produktkarten oder Buchungsformulare. Edge Delivery Services (EDS) stellt sie von einer Site bereit, die Ihr Widget-Repository verwendet.

1. Wählen Sie unter **[!UICONTROL Widget-Quelle]** das **[!UICONTROL Select-Widget-Repository manuell]** aus.

   ![Einrichtung der Widget-Infrastruktur — Widget-Quelle mit dem Select-Widget-Repository manuell](/help/assets/guide-infrastructure/widget-source.png)

2. Das **[!UICONTROL Cloud Manager-Programm]** ist das Programm des Aktions-Repositorys und kann nicht geändert werden.
3. Wählen Sie unter **[!UICONTROL Edge Delivery Services-Repository]** das Widget-Repository aus. Wählen Sie nicht das Aktions-Repository.
4. Select **[!UICONTROL Repository validieren]**. Bei der Validierung wird ein leeres Repository mit dem AEM-Textbaustein initialisiert. Ein vorhandenes Repository muss ein kompatibles EDS-Projekt sein.

Was als Nächstes geschieht, hängt davon ab, wo das Widget-Repository gehostet wird.

#### Widget-Repository bei einem anderen Anbieter (eigenes Git mitbringen) {#widget-repository-byog}

Bei einem Repository auf [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] oder [!DNL GitHub Enterprise] findet die Validierung die EDS-Site, die [!DNL Cloud Manager] mit dem Repository verknüpft. Der Assistent zeigt die Site unter **[!UICONTROL Edge Delivery Services-Site]** an.

![Einrichtung der Widget-Infrastruktur — Das Widget-Repository wurde validiert und die Edge Delivery Services-Site, mit der Cloud Manager es synchronisiert](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] synchronisiert den Code des Repositorys mit dieser Site, sodass Sie keine AEM-Code-Synchronisierung benötigen. Select **[!UICONTROL Nächster Schritt]**.

Wenn die Validierung meldet, dass keine Site verknüpft ist, verknüpfen Sie das Repository mit einer EDS-Site in [!DNL Cloud Manager] mit **Eigenes Git einbringen**, und wiederholen Sie die Validierung. Siehe [Eigenes Git mitbringen](https://www.aem.live/developer/byo-git).

#### Widget-Repository auf GitHub {#widget-repository-github}

Ein [!DNL GitHub]-Repository verwendet AEM Code Sync , um seinen Code zu veröffentlichen. Nach der Validierung zeigt der Assistent **[!UICONTROL Installieren von AEM Code Sync]** an. Verwenden Sie dasselbe Adobe-Konto für [!DNL LLM Apps], AEM-Site-Zugriff und DA-Schreibzugriff.

##### Einrichten des Zugriffs auf die AEM-Site {#aem-site-access}

**Neuinstallation:** Select **[!UICONTROL AEM Code Sync installieren]** und Zugriff auf das Widget-Repository gewähren. Führen Sie den Einrichtungsassistenten auf der Installationsbestätigungsseite aus, um sich selbst als Site-Administrator hinzuzufügen.

**Bestehende EDS-Site:** Bewahren Sie die AEM Code Sync-Installation auf und bestätigen Sie, dass sie das ausgewählte Widget-Repository abdeckt. Bitten Sie einen bestehenden Site-Administrator, AEM-Benutzeradmin unter `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` zu öffnen und Ihr Adobe-Konto mit der Rolle `admin` hinzuzufügen. Sie müssen die Codesynchronisierung nicht neu installieren.

Ersetzen Sie `<org>` und `<site>` durch Ihre Organisations- und Standortnamen von AEM. Ihr Site-Administrator kann diese Werte bestätigen.

##### Schreibzugriff für DAM gewähren {#da-write-access}

Bitten Sie sowohl für neue als auch vorhandene Sites einen Administrator der DAM-Organisation, Folgendes zu tun:

1. Öffnen Sie die DA-Konfiguration unter `https://da.live/config#/<org>/` und ersetzen Sie `<org>` durch die DA-Organisation, in der der Inhalt Ihrer Site gespeichert ist.
2. Öffnen Sie die Tabelle **Berechtigungen**. Wenn es nicht vorhanden ist, wählen Sie **[!UICONTROL Blatt hinzufügen]**, benennen Sie es `permissions` und fügen Sie die Spaltenüberschriften **Pfad**, **Gruppen** und **Aktionen** hinzu. Sie können auch eine Spalte **Kommentare** hinzufügen, um jede Regel zu beschreiben.
3. Fügen Sie eine Zeile hinzu, die Ihrem Adobe-Konto Schreibzugriff auf alle Inhalte in der Website gewährt: Verwenden Sie den Inhaltspfad der Website in **Pfad**, Ihre E-Mail mit dem Adobe-Konto in **Gruppen** und `write` in **Aktionen**. Speichern Sie die Konfiguration.

   Berechtigungsblatt für ![DA mit Beispielkonten in der Spalte „Gruppen“ und Schreibzugriff in der Spalte „Aktionen“](/help/assets/guide-infrastructure/da-write-permissions.png)

   Der Screenshot verwendet fiktive Konten. Ersetzen Sie `widget-author@example.com` durch Ihre Adobe-Konto-E-Mail und verwenden Sie den Inhaltspfad Ihrer Site anstelle des organisationsweiten Beispiels `/ + **`. Die Zeile `CONFIG` ist für Konfigurationsadministratoren bestimmt. Sie müssen sie nicht ändern, um Inhaltszugriff zu gewähren.

AEM-Site-Rollen gewähren keinen Schreibzugriff auf die geräteübergreifende Analyse. Sie benötigen keinen organisationsweiten Schreibzugriff.

Weitere Informationen zum Konfigurieren der DA-Berechtigungen finden Sie unter [Berechtigungen und Sicherheit](https://www.aem.live/docs/ew/administering/permissions).

##### Überprüfen des AEM-Setups {#validate-aem-setup}

1. Kehren Sie zu [!DNL LLM Apps] zurück und wählen Sie **[!UICONTROL AEM-Setup validieren]**.
2. Wenn **[!UICONTROL AEM-Setup verifiziert]** angezeigt wird, wählen Sie **[!UICONTROL Nächster Schritt]**.

Wenn die Validierung fehlschlägt, folgen Sie der Nachricht, um den [AEM-Website-Zugriff](#aem-site-access) oder den [DA-Schreibzugriff](#da-write-access) zu überprüfen, und wiederholen Sie die Validierung.

>[!NOTE]
>
>Der Assistent markiert **[!UICONTROL Cloud Manager Edge Delivery Services verwenden]** als **[!UICONTROL In Kürze verfügbar]** und lässt die Auswahl nicht zu. Verwenden Sie die Option „Manual widget-repository“.

## Mobile-App-Details eingeben {#app-details}

Der letzte Schritt des Assistenten ist **[!UICONTROL App-Details]**.

1. Geben Sie den **[!UICONTROL LLM-App-Namen]** ein. Verwenden Sie einen Namen, der die Marke oder das Erlebnis identifiziert, z. B. *Frescopa-Kaffee*.
2. Unter **[!UICONTROL Wer kann diese App verwalten?]** ist das **[!UICONTROL AEM-Programm]** das Programm Ihres Aktions-Repositorys. Sie kann hier nicht geändert werden.
3. Wählen Sie unter **[!UICONTROL AEM-Umgebung]** die Umgebung aus, zu der die App gehört. Die App übernimmt die Berechtigungen von dieser Umgebung: Personen können die App verwalten, wenn sie unter **[!UICONTROL Benutzer]** im Profil **AEM-Administratoren** für die Autoren- oder Veröffentlichungsinstanz dieser Umgebung aufgeführt sind, und auch über die Rolle **Entwickler** und [!DNL App Builder]-Zugriff in Ihrer Organisation verfügen. Es werden nur Umgebungen aufgelistet, die diese Anforderungen erfüllen. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md).
4. Wählen Sie unter **[!UICONTROL Datenregion zu Application Insights]** **[!UICONTROL Vereinigte Staaten (USA)]** oder **[!UICONTROL Europa (EU)]**.
5. Select **[!UICONTROL App erstellen]**.

>[!IMPORTANT]
>
>Die Datenregion AEM-Programm, AEM-Umgebung und Programm-Insights kann nach der Erstellung der App nicht mehr geändert werden. Die Region bestimmt, wo die Daten zu Application Insights der App gespeichert werden.

Durch das Verknüpfen der App ändert sich weder in Ihrem AEM-Programm noch in Ihrer Umgebung etwas.

Wenn kein AEM-Programm verfügbar ist, bitten Sie Ihren Administrator um Zugriff. Wenn das Laden der Programme fehlschlägt, wählen Sie **[!UICONTROL Programme erneut laden]**. Wenn keine Umgebung geeignet ist, fragen Sie Ihre Admins nach dem fehlenden Zugriff, der unter [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md#own-repositories) beschrieben ist.

Der Assistent öffnet die App-Seite nach der Erstellung. Beim Erstellen der App wird **nicht** die Aktionserstellung gestartet, sondern sie wird von der App-Seite aus gestartet.

Um die Repositorys später zu überprüfen, öffnen Sie die **[!UICONTROL Einstellungen]** der App. Der Abschnitt **[!UICONTROL Repository]** zeigt das Programm und den Namen jedes Repositorys sowie für ein Widget-Repository, das Bring Your Own Git verwendet, dessen EDS-Site und Herkunft. Repositorys können nach der Erstellung der App nicht mehr geändert werden.

![Anwendungseinstellungen - Abschnitt „Repository“ mit Textbaustein- und Edge Delivery Services-Repositorys, einschließlich verknüpfter Site und Herkunft](/help/assets/guide-infrastructure/settings-repositories.png)

Apps, die zuvor mit der Adobe-LLM-App [!DNL GitHub] erstellt wurden, funktionieren weiterhin mit ihren vorhandenen Repositorys.

## Nächste Schritte

- **Playground-App:** [Testen](#use-the-playground) mit dem Test-Link, anschließend [Anpassen der Handler](/help/guides/customize-handler.md) und [Widgets](/help/guides/widgets.md).
- **App mit eigenen Repositorys:** Mit [Aktionen erstellen](/help/guides/creating-actions.md) fortfahren, um eine Website zu analysieren oder selbst Aktionen zu erstellen.

Die Beziehung zwischen Aktionsmetadaten, Handlern, Widgets und dem bereitgestellten MCP-Server finden Sie unter [Verkabeln einer App](/help/guides/app-architecture.md).
