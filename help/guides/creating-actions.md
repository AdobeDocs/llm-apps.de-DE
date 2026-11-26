---
title: Erstellen von Aktionen
description: Generieren von Adobe-LLM-App-Aktionen von einer öffentlichen Website, Verfolgen des Generierungsfortschritts, Überprüfen der generierten Arbeit oder Auswählen der manuellen Aktionserstellung.
source-git-commit: 2dcff804a95a6efba55312810e0b5744df882a00
workflow-type: tm+mt
source-wordcount: '1074'
ht-degree: 0%
---

# Erstellen von Aktionen {#creating-actions}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Erfassung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden angerechnet. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Aktionen sind die Funktionen, die Ihre App innerhalb einer LLM-Konversation bietet, z. B. Produkte finden, die Verfügbarkeit überprüfen oder einen Service buchen. Der Handler jeder Aktion führt die Aufgabe aus, und ein optionales Widget stellt das Ergebnis dar.

Wie Sie Aktionen erhalten, hängt davon ab, wie Sie [App erstellt haben](/help/guides/create-app.md):

- **Playground-App** Die Plattform generiert die Aktionen von der eingegebenen Website, prüft sie und stellt die App automatisch für die Staging-Umgebung bereit. Wechseln Sie zu [Überprüfen der generierten Aktionen](#review-generated-actions) um sie zu überprüfen oder zu ändern.
- **App mit Ihren eigenen Repositorys:** Sie aus, wie Sie Aktionen auf der App-Seite erstellen, wie unten beschrieben.

**In diesem Handbuch** Erfahren Sie, wie Sie Aktionen von Ihrer Website generieren oder selbst erstellen und wie Sie generierte Aktionen vor der Bereitstellung und dem Testen der App überprüfen können.

## Auswählen, wie Aktionen erstellt werden

Diese Auswahl gilt für Apps mit eigenen Repositorys. Öffnen Sie die App-Seite.

Im Abschnitt **[!UICONTROL Aktionen]** **[!UICONTROL Wie sollen Aktionen erstellt werden?]** Es gibt zwei Möglichkeiten:

| Auswahl | Verwenden Sie sie, wenn |
|---|---|
| **[!UICONTROL Aktionen automatisch erstellen]** | Sie möchten, dass die Plattform Ihre Website analysiert und vorgeschlagene Aktionen, Handler-Code, Tests und Widgets generiert. Dies ist der empfohlene Ausgangspunkt. |
| **[!UICONTROL Ich erstelle selbst Aktionen]** | Sie möchten jede Aktion definieren und ihre Implementierung selbst bereitstellen. |

Beim Erstellen der App wird keine dieser Optionen für Sie ausgewählt.

## Aktionen von einer Website generieren {#generate-from-website}

1. Wählen Sie **[!UICONTROL Aktionen automatisch erstellen]** aus.
2. Geben **[!UICONTROL in „Ihre Website]** eine öffentliche HTTPS-Website ein, die die Produkte, Services oder Kundenaufgaben Ihrer Marke darstellt. In diesem Beispiel wird `https://frescopa.coffee/` verwendet.
3. Wählen **[!UICONTROL Meine Aktionen erstellen]** aus.

![Aktionen - Automatische Generierung, die mit der vor dem Start eingegebenen öffentlichen Website ausgewählt wird](/help/assets/guide-creating-actions/build-choice.png)

Verwenden Sie eine Website, die Sie analysieren dürfen. Stellen Sie keine Website zur Verfügung, auf der vertrauliche oder zugriffskontrollierte Informationen verfügbar gemacht werden.

Wenn Sie **[!UICONTROL Meine Aktionen erstellen]** auswählen, wird die Generierung gestartet. Die Eingabe der URL allein funktioniert nicht. Sie müssen die App nicht neu erstellen oder den Infrastrukturassistenten erneut öffnen.

### Generierungsfortschritt verfolgen

Auf der App-Seite **[!UICONTROL Aktionen werden generiert]**. Wählen Sie **[!UICONTROL Gehe zu Aktionen]** aus oder öffnen Sie **[!UICONTROL Aktionen]** in der Navigation, um den Fortschritt zu verfolgen.

Die Benutzeroberfläche schätzt, dass bis zu 30 Minuten für die Generierung benötigt werden. Verlassen Sie die Seite und kehren Sie bei Bedarf später zurück.

![Aktionen - Die Generierung wird ausgeführt, mit einem Link, um den Fortschritt auf der Seite „Aktionen“ zu verfolgen](/help/assets/guide-creating-actions/generating.png)

Während der Generierung wird die Plattform:

1. Analysiert die Website und identifiziert Kundenaufgaben für die App.
2. Erstellt vorgeschlagene Aktionsmetadaten, einschließlich Beschreibungen und Eingabeparametern.
3. Erzeugt Server-seitige Handler und Tests im Aktions-Repository.
4. Erzeugt Widgets im EDS-Repository.
5. Bereitet die generierten Aktionen zur Überprüfung vor.

Während die Plattform die Website analysiert, zeigt die Seite Aktionen **[!UICONTROL Erkunden von Aktionen für Ihr Gesprächserlebnis]**. Es werden empfohlene Aktionen angezeigt, sobald die Plattform sie erkennt. Möglicherweise werden noch Code- und Widget-Vorschauen generiert. Warten Sie, bis die Generierung abgeschlossen ist, bevor Sie jede Aktion überprüfen.

>[!IMPORTANT]
>
>Generierte Handler verwenden zunächst repräsentative Beispieldaten. Die Website-Analyse verbindet Ihre App nicht automatisch mit Produktions-APIs, Live-Inventar, Zahlungs-Services oder Buchungs-Systemen.

Wenn die Generierung einen Fehler meldet, lesen Sie den sichtbaren Fehler durch und lesen Sie die [Anleitung zur Fehlerbehebung](/help/reference/troubleshooting.md). Eine Aktion nicht genehmigen, nur um einen Generierungsfehler zu umgehen.

## Überprüfen der generierten Aktionen {#review-generated-actions}

Überprüfen Sie jede vorgeschlagene Aktion vor der Bereitstellung. Vergewissern Sie sich, dass es sich um eine nützliche Aufgabe handelt und dass das generierte Verhalten mit dem übereinstimmt, was die App tun soll.

![Aktionen - generierte Frescopa-Aktionen sind zur Überprüfung bereit und wurden nicht bereitgestellt](/help/assets/guide-creating-actions/actions-ready-for-review.png)

1. Wählen Sie auf der **[!UICONTROL Aktionen]** die Option **[!UICONTROL Überprüfen]** für eine Aktion aus, die bereit ist.
2. Überprüfen Sie die Beschreibung, die Eingabeparameter, die Anmerkungen, die Sichtbarkeit und den generierten Handler der Aktion.
3. Überprüfen Sie die Widget-Konfiguration und die Vorschau, wenn die Aktion über ein Widget verfügt.
4. Überprüfen des generierten Codes und der Tests. In einer Playground-App öffnet die Plattform Pull-Anforderungen. Bei Ihren eigenen Repositorys sendet sie eine Verzweigung an jedes Repository. Überprüfen Sie, was Beispielverhalten ist und was durch echte Integrationen ersetzt werden muss.
5. Wenn die Aktion fertig ist, wählen Sie **[!UICONTROL Als geprüft markieren]** aus.
6. Kehren Sie zur Aktionsliste zurück und wiederholen Sie den Vorgang für die verbleibenden Aktionen.

Der Editor für gespeicherte Aktionen trennt **[!UICONTROL Aktionsdetails]**, **[!UICONTROL LLM-Widget-Details]**, **[!UICONTROL Programm-Insights]** und **[!UICONTROL ChatGPT-Erweiterungen]**. Überprüfen Sie die generierten Widget- und Handler-Änderungen auf den jeweiligen Registerkarten.

![Erzeugte Aktionsüberprüfung - Push-Verzweigung“ erklärt, wie die Verzweigung mit den Editor-Registerkarten zusammengeführt wird und als geprüft markiert wird](/help/assets/guide-creating-actions/generated-action-review.png)

Wenn Sie **[!UICONTROL Als geprüft markieren]** markieren, werden die generierten Änderungen zusammengeführt, wenn keine Zusammenführungsblocker mehr übrig sind: Anfragen in einer Playground-App abrufen, mit eigenen Repositorys verzweigen. Wenn eine offene Pull-Anfrage die Überprüfung blockiert, lösen Sie die Blockierung und versuchen Sie es erneut. Keine Implementierung mit nicht behobenen Code-Generierungs- oder Zusammenführungsfehlern genehmigen

Mit Ihren eigenen Repositorys kann Ihr Team die Verzweigung auch mit einem eigenen Prozess zusammenführen, z. B. einer Pull- oder Zusammenführungsanfrage, bevor Sie **[!UICONTROL Als geprüft markieren]** auswählen. Wenn die Plattform den Zweig selbst nicht zusammenführen kann, z. B. weil der Zielzweig geschützt ist oder der Zweig Konflikte aufweist, zeigt die Überprüfung an, welcher Zweig in welche Basis zusammengeführt werden soll. Fusionieren Sie es und wählen Sie dann erneut **[!UICONTROL Als geprüft]**.

Nachdem Sie alle generierten Aktionen überprüft haben, wird auf der Seite Aktionen **[!UICONTROL Alle Aktionen werden überprüft!]** angezeigt. Um zur App zurückzukehren, wählen Sie **[!UICONTROL Zur App-Seite gehen]**.

Überprüfung ist keine Bereitstellung. Die Aktionen sind erst dann über den MCP-Server Ihrer App verfügbar, wenn Sie die App bereitstellen.

## Aktionen selbst erstellen {#manual-actions}

Wenn Sie keine Aktionen von einer Website generieren möchten:

1. Wählen Sie in der Auswahl zur Aktionserstellung der App die Option **[!UICONTROL Ich erstelle selbst Aktionen]** aus.
2. Wählen Sie **[!UICONTROL Ich erstelle meine Aktionen]** aus.
3. Wählen Sie auf der Seite Aktionen die Option **[!UICONTROL Aktion erstellen]** aus.
4. Folgen Sie [Erstellen einer Aktion von Grund auf](/help/guides/create-action.md) um die Metadaten zu definieren, einen Handler zu implementieren und bei Bedarf ein Widget zu verbinden.

Die Infrastruktur bleibt gleich. Wenn Sie die manuelle Erstellung wählen, wird kein Handler-Code erstellt oder Ihre Geschäftssysteme werden für Sie verbunden.

Fügen Sie manuelle Aktionen hinzu, nachdem Sie automatisch generierte Aktionen nach Bedarf überprüft haben.

## Bereitstellen und Testen

Nach Überprüfung der erstellten Arbeit:

1. [Bereitstellen der App](/help/guides/deploy-your-app.md) für **[!UICONTROL Staging]**.
2. Testen Sie sie in [ChatGPT](/help/guides/test-in-chatgpt.md) oder [Claude](/help/guides/test-in-claude.md) mithilfe der Staging-MCP-Server-URL.
3. Testaufforderungen, die jeder Aktion entsprechen, und nicht verwandte Aufforderungen, die diese Aktion nicht aufrufen. Überprüfen Sie sowohl die Textantwort als auch die Widget-Interaktionen.

Bevor Sie die App für Kundinnen und Kunden verfügbar machen, [&#x200B; Sie „die Handler anpassen](/help/guides/customize-handler.md), um Ihre APIs zu verbinden und [die Widgets anzupassen](/help/guides/widgets.md). Testen Sie die App in „Staging“, um zu bestätigen, dass sie erwartungsgemäß funktioniert. Bereitstellung in der Produktion erst nach erfolgreichem Test.
