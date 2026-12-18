---
title: Erstellen von Aktionen
description: Generieren von Adobe-LLM-App-Aktionen von einer öffentlichen Website, Verfolgen des Generierungsfortschritts, Überprüfen der generierten Arbeit oder Auswählen der manuellen Aktionserstellung.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1104'
ht-degree: 0%
---

# Erstellen von Aktionen {#creating-actions}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Aktionen sind die Funktionen, die Ihre App innerhalb einer LLM-Konversation bietet, z. B. Produkte finden, die Verfügbarkeit überprüfen oder einen Service buchen. Der Handler jeder Aktion führt die Aufgabe aus, und ein optionales Widget stellt das Ergebnis dar.

Wie Sie Aktionen erhalten, hängt davon ab, wie Sie [&#x200B; die App erstellt haben](/help/guides/create-app.md):

- **Playground-App:** Die Plattform generiert die Aktionen von der eingegebenen Website, prüft sie und stellt die App automatisch für die Staging-Umgebung bereit. Wechseln Sie zu [Überprüfen Sie die generierten Aktionen](#review-generated-actions), um sie zu überprüfen oder zu ändern.
- **Programm mit Ihren eigenen Repositorys:** Wählen Sie aus, wie Aktionen von der App-Seite erstellt werden sollen, wie unten beschrieben.

**In diesem Handbuch:** Erfahren Sie, wie Sie Aktionen von Ihrer Website generieren oder selbst erstellen und wie Sie generierte Aktionen überprüfen können, bevor Sie die App bereitstellen und testen.

## Auswählen, wie Aktionen erstellt werden

Diese Auswahl gilt für Apps mit eigenen Repositorys. Öffnen Sie die App-Seite.

Zum Erstellen oder Überprüfen von Aktionen benötigen Sie die Berechtigung zum Ändern der App. Wenn auf der App-Seite **[!UICONTROL Schreibgeschützt]** angezeigt wird, sind diese Steuerelemente nicht verfügbar. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md#own-repositories).

Im Abschnitt **[!UICONTROL Aktionen]**, **[!UICONTROL Wie sollen Aktionen erstellt werden?]** Es gibt zwei Möglichkeiten:

| Auswahl | Verwenden Sie sie, wenn |
|---|---|
| **[!UICONTROL Aktionen automatisch erstellen]** | Sie möchten, dass die Plattform Ihre Website analysiert und vorgeschlagene Aktionen, Handler-Code, Tests und Widgets generiert. Dies ist der empfohlene Ausgangspunkt. |
| **[!UICONTROL Ich erstelle selbst Aktionen]** | Sie möchten jede Aktion definieren und ihre Implementierung selbst bereitstellen. |

Beim Erstellen der App wird keine dieser Optionen für Sie ausgewählt.

## Aktionen von einer Website generieren {#generate-from-website}

1. Select **[!UICONTROL Aktionen automatisch erstellen]**.
2. Geben Sie auf **[!UICONTROL Ihrer Website]** eine öffentliche HTTPS-Website ein, die die Produkte, Services oder Kundenaufgaben Ihrer Marke darstellt. In diesem Beispiel wird `https://frescopa.coffee/` verwendet.
3. Select **[!UICONTROL Aktionen erstellen]**.

![Aktionen - Automatische Generierung, die mit der vor dem Start eingegebenen öffentlichen Website ausgewählt wurde](/help/assets/guide-creating-actions/build-choice.png)

Verwenden Sie eine Website, die Sie analysieren dürfen. Stellen Sie keine Website zur Verfügung, auf der vertrauliche oder zugriffskontrollierte Informationen verfügbar gemacht werden.

Wenn Sie **[!UICONTROL Meine Aktionen erstellen]** auswählen, wird mit der Generierung begonnen. Die Eingabe der URL allein ist nicht möglich. Sie müssen die App nicht neu erstellen oder den Infrastrukturassistenten erneut öffnen.

### Generierungsfortschritt verfolgen

Auf der App-Seite werden **[!UICONTROL Aktionen generiert]**. Select **[!UICONTROL Wechseln Sie zu „Aktionen“]** oder öffnen Sie **[!UICONTROL Aktionen]** über die Navigation, um den Fortschritt zu verfolgen.

Die Benutzeroberfläche schätzt, dass bis zu 30 Minuten für die Generierung benötigt werden. Verlassen Sie die Seite und kehren Sie bei Bedarf später zurück.

![Aktionen - Die Generierung wird ausgeführt, mit einem Link, um den Fortschritt auf der Seite „Aktionen“ zu verfolgen](/help/assets/guide-creating-actions/generating.png)

Während der Generierung wird die Plattform:

1. Analysiert die Website und identifiziert Kundenaufgaben für die App.
2. Erstellt vorgeschlagene Aktionsmetadaten, einschließlich Beschreibungen und Eingabeparametern.
3. Erzeugt Server-seitige Handler und Tests im Aktions-Repository.
4. Erzeugt Widgets im EDS-Repository.
5. Bereitet die generierten Aktionen zur Überprüfung vor.

Während die Plattform die Website analysiert, zeigt die Seite Aktionen **[!UICONTROL Entdecken von Aktionen für Ihr Gesprächserlebnis]**. Es werden empfohlene Aktionen angezeigt, sobald die Plattform sie erkennt. Möglicherweise werden noch Code- und Widget-Vorschauen generiert. Warten Sie, bis die Generierung abgeschlossen ist, bevor Sie jede Aktion überprüfen.

>[!IMPORTANT]
>
>Generierte Handler verwenden zunächst repräsentative Beispieldaten. Die Website-Analyse verbindet Ihre App nicht automatisch mit Produktions-APIs, Live-Inventar, Zahlungs-Services oder Buchungs-Systemen.

Wenn die Generierung einen Fehler meldet, lesen Sie den sichtbaren Fehler durch und überprüfen Sie die [Anleitung zur Fehlerbehebung](/help/reference/troubleshooting.md). Eine Aktion nicht genehmigen, nur um einen Generierungsfehler zu umgehen.

## Überprüfen der generierten Aktionen {#review-generated-actions}

Überprüfen Sie jede vorgeschlagene Aktion vor der Bereitstellung. Vergewissern Sie sich, dass es sich um eine nützliche Aufgabe handelt und dass das generierte Verhalten mit dem übereinstimmt, was die App tun soll.

![Aktionen - generierte Freskopaaktionen sind zur Überprüfung bereit und wurden nicht bereitgestellt](/help/assets/guide-creating-actions/actions-ready-for-review.png)

1. Wählen Sie auf der Seite **[!UICONTROL Aktionen]** **[!UICONTROL Überprüfen]** für eine Aktion, die bereit ist.
2. Überprüfen Sie die Beschreibung, die Eingabeparameter, die Anmerkungen, die Sichtbarkeit und den generierten Handler der Aktion.
3. Überprüfen Sie die Widget-Konfiguration und die Vorschau, wenn die Aktion über ein Widget verfügt.
4. Überprüfen des generierten Codes und der Tests. In einer Playground-App öffnet die Plattform Pull-Anforderungen. Bei Ihren eigenen Repositorys sendet sie eine Verzweigung an jedes Repository. Überprüfen Sie, was Beispielverhalten ist und was durch echte Integrationen ersetzt werden muss.
5. Wenn die Aktion fertig ist, wählen Sie **[!UICONTROL Als geprüft markieren]**.
6. Kehren Sie zur Aktionsliste zurück und wiederholen Sie den Vorgang für die verbleibenden Aktionen.

Der Editor für gespeicherte Aktionen trennt **[!UICONTROL Aktionsdetails]**, **[!UICONTROL LLM-Widget-Details]**, **[!UICONTROL Programm-Insights]** und **[!UICONTROL ChatGPT-Erweiterungen]**. Überprüfen Sie die generierten Widget- und Handler-Änderungen auf den jeweiligen Registerkarten.

![Generierte Aktionsüberprüfung - Unter Push-Verzweigung wird erläutert, wie die Verzweigung zusammengeführt wird, wobei die Editor-Registerkarten angezeigt werden und die Verzweigung als geprüft markiert wird](/help/assets/guide-creating-actions/generated-action-review.png)

Wenn Sie **[!UICONTROL Als geprüft markieren]** auswählen, werden die generierten Änderungen zusammengeführt, wenn keine Zusammenführungsblocker mehr vorhanden sind: Pull-Anforderungen in einer Playground-App, Verzweigungen mit Ihren eigenen Repositorys. Wenn eine offene Pull-Anfrage die Überprüfung blockiert, lösen Sie die Blockierung und versuchen Sie es erneut. Keine Implementierung mit nicht behobenen Code-Generierungs- oder Zusammenführungsfehlern genehmigen

Mit Ihren eigenen Repositorys kann Ihr Team die Verzweigung auch mit einem eigenen Prozess zusammenführen, z. B. einer Pull- oder Zusammenführungsanfrage, bevor Sie **[!UICONTROL Als geprüft markieren]** auswählen. Wenn die Plattform den Zweig selbst nicht zusammenführen kann, z. B. weil der Zielzweig geschützt ist oder der Zweig Konflikte aufweist, zeigt die Überprüfung an, welcher Zweig in welche Basis zusammengeführt werden soll. Fusionieren Sie es und wählen Sie dann erneut **[!UICONTROL Als geprüft markieren]**.

Nach Überprüfung aller generierten Aktionen zeigt die Seite Aktionen **[!UICONTROL Alle Aktionen werden überprüft!]**. Um zur App zurückzukehren, wählen Sie **[!UICONTROL Zur App-Seite]** gehen.

Überprüfung ist keine Bereitstellung. Die Aktionen sind erst dann über den MCP-Server Ihrer App verfügbar, wenn Sie die App bereitstellen.

## Aktionen selbst erstellen {#manual-actions}

Wenn Sie keine Aktionen von einer Website generieren möchten:

1. Wählen Sie in der Auswahl zur Aktionserstellung der App **[!UICONTROL Aktionen werden selbst erstellt]**.
2. Select **[!UICONTROL Ich erstelle meine Aktionen]**.
3. Wählen Sie auf der Seite Aktionen die Option **[!UICONTROL Aktion erstellen]** aus.
4. [Aktion von Grund auf neu erstellen](/help/guides/create-action.md), um die Metadaten zu definieren, einen Handler zu implementieren und bei Bedarf ein Widget zu verbinden.

Die Infrastruktur bleibt gleich. Wenn Sie die manuelle Erstellung wählen, wird kein Handler-Code erstellt oder Ihre Geschäftssysteme werden für Sie verbunden.

Fügen Sie manuelle Aktionen hinzu, nachdem Sie automatisch generierte Aktionen nach Bedarf überprüft haben.

## Bereitstellen und Testen

Nach Überprüfung der erstellten Arbeit:

1. [App bereitstellen](/help/guides/deploy-your-app.md) für **[!UICONTROL Staging]**.
2. Testen Sie sie in [ChatGPT](/help/guides/test-in-chatgpt.md) oder [Claude](/help/guides/test-in-claude.md) mithilfe der Staging-MCP-Server-URL.
3. Testaufforderungen, die jeder Aktion entsprechen, und nicht verwandte Aufforderungen, die diese Aktion nicht aufrufen. Überprüfen Sie sowohl die Textantwort als auch die Widget-Interaktionen.

Bevor Sie die App für Kunden verfügbar machen, [passen Sie die Handler an](/help/guides/customize-handler.md), um Ihre APIs zu verbinden, und [passen Sie die Widgets an](/help/guides/widgets.md). Testen Sie die App in „Staging“, um zu bestätigen, dass sie erwartungsgemäß funktioniert. Bereitstellung in der Produktion erst nach erfolgreichem Test.
