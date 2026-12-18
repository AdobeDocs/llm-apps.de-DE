---
title: Eigenes Edge Delivery Services-Projekt einbringen
description: Verbinden eines vorhandenen Adobe Edge Delivery Services-Projekts mit einer Adobe LLM Apps-Aktion.
hidefromtoc: true
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '926'
ht-degree: 2%
---

# Eigenes EDS-Projekt mitbringen {#bring-your-own-eds}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Verwenden Sie dieses Handbuch, um ein kompatibles vorhandenes Edge Delivery Services-Projekt (EDS) zu verbinden oder ein Widget zu einer selbst erstellten Aktion hinzuzufügen. Ein vorhandenes Projekt ist optional. Wenn Sie Ihre eigenen Repositorys verwenden, beginnt der Standardpfad mit zwei leeren Repositorys, die von der Plattform beim [Erstellen der App initialisiert werden](/help/guides/create-app.md#your-own-repositories).

Wenn die Plattform Ihr Widget automatisch erstellt hat, folgen Sie stattdessen [Generiertes Widget anpassen](/help/guides/widgets.md). Das generierte Projekt enthält bereits die hier beschriebenen SDK-Dateien, -Blöcke, -Inhalte und die Aktionskonfiguration.

**In diesem Handbuch:** Erfahren Sie, wie Sie Ihr EDS-Projekt vorbereiten, die SDK installieren und ein Widget erstellen und veröffentlichen. Verbinden Sie dann das Widget mit einer Aktion und testen Sie sie in der bereitgestellten App.

## Voraussetzungen

Sie benötigen:

- Ein mit AEM-Textbausteinen kompatibles EDS-Repository mit einer konfigurierten Inhaltsquelle, dessen Code die Website über [AEM Code Sync](https://github.com/apps/aem-code-sync) (GitHub) oder über [!DNL Cloud Manager] mit [Eigenes Git einbringen](https://www.aem.live/developer/byo-git) (andere Git-Anbieter) erreicht.
- Berechtigung zum Hinzufügen von Abhängigkeiten und Erstellen von Blöcken in diesem Repository.
- Berechtigung zum Konfigurieren von Antwort-Headern für die EDS-Site.
- Eine Aktion in [!DNL LLM Apps] mit einem Handler, der `structuredContent` zurückgibt.
- Für eine App mit eigenen Repositorys: [Berechtigung, die App zu ändern](/help/guides/permissions.md#own-repositories). Wenn die App **[!UICONTROL Schreibgeschützt]** anzeigt, siehe [Schreibgeschützte Apps](/help/guides/permissions.md#read-only).

Wenn Sie ein vorhandenes Repository verknüpfen, prüft die Plattform auf `scripts/aem.js`, `blocks/`, `styles/styles.css` und `head.html`. Die Einbettungskomponente importiert auch `scripts/scripts.js` und ruft ihre exportierte Funktion `decorateMain` auf, um Blöcke vorzubereiten. Den EDS-Blockladevertrag intakt halten. Die erforderlichen Dateien allein bestätigen nicht, dass ein stark angepasstes Projekt korrekt gerendert wird.

## Installieren des LLM Apps SDK {#install-the-llm-apps-sdk}

Aus dem EDS-Projektstamm:

```bash
npm install @adobe/llmapps-sdk
```

Der PostInstall-Hook des Pakets kopiert den Widget-Einstiegspunkt, die Bridge-Implementierung und unterstützende Adobe-Bibliotheken in das Projekt:

```text
scripts/
├── aem-embed.js
├── llmapps-sdk.js
├── alloy-base.min.js
└── alloy-standalone.min.js
```

Die Skript-URL der Aktion verweist auf `scripts/aem-embed.js`, nicht auf `scripts/llmapps-sdk.js`. Stellen Sie sicher, dass die Installation die SDK-Dateien kopiert, sie dann übergeben und mit dem Projekt übertragen hat. Der Hook überschreibt die kopierten Dateien, wenn Sie die SDK installieren oder aktualisieren. Passen Sie die kopierten SDK-Dateien nicht an.

## Erstellen des Widget-Blocks

Erstellen Sie einen Block für die Aktion:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

Exportieren Sie die standardmäßige EDS-`decorate`-Funktion mit der verbundenen Brücke als zweites Argument:

```javascript
const PREVIEW_RESULT = {
  records: [{ id: 'P-100', name: 'Frescopa House Blend' }]
};

export default async function decorate(block, bridge) {
  if (bridge?.isConnected) {
    bridge.applyHostStyles();
  }

  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  const result = live ? await bridge.toolResult : null;
  const data = live ? result?.structuredContent : PREVIEW_RESULT;
  const records = Array.isArray(data?.records) ? data.records : [];

  if (result?.isError) {
    const message = document.createElement('p');
    message.textContent = 'Product search is unavailable. Try again later.';
    block.replaceChildren(message);
    bridge.autoResize(block);
    return;
  }

  const list = document.createElement('ul');
  records.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = String(product?.name ?? 'Product');
    list.append(item);
  });

  if (records.length === 0) {
    const item = document.createElement('li');
    item.textContent = 'No matching products were found.';
    list.append(item);
  }
  block.replaceChildren(list);

  if (bridge?.isConnected) {
    bridge.autoResize(block);
  }
}
```

Verwenden Sie DOM-APIs, die Textwerte kodieren. Verketten Sie keine externen Daten in HTML.

Im Beispiel wird `structuredContent.records` erwartet. Passen Sie die Eigenschaftsnamen und Datensatzfelder an, die von Ihrem Handler zurückgegeben werden. Überprüfen Sie `bridge.isConnected`, nicht nur, ob eine Brücke vorhanden ist: `toolResult` wird im eigenständigen Modus nie aufgelöst. Verwenden Sie in der LLM-App-Vorschau die Beispieldaten des Blocks, wenn `bridge.hostContext.preview` den Vorschaumodus anzeigt.

## Verfassen und Veröffentlichen der Widget-Seite

Erstellen Sie eine EDS-Seite für das Widget und fügen Sie dieser Seite den Block hinzu. Veröffentlichen Sie die Seite.

Die Seiten-URL wird zur Widget-URL der Aktion. Beispielsweise verwendet die standardmäßig generierte Konfiguration den EDS-Vorschauursprung:

```text
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

Ein EDS-Live-Ursprung wie `https://main--<repo>--<owner>.aem.live` funktioniert auch, wenn die Seite und die Assets dort veröffentlicht werden. Verwenden Sie den tatsächlichen Site-Ursprung. Konfigurierte EDS-Websites können Site- und Organisationsnamen enthalten, die sich vom GitHub-Repository und -Eigentümer unterscheiden.

Vergewissern Sie sich, dass durch Anhängen von `.plain.html` an die Widget-URL das Seitenfragment zurückgegeben wird und dass die Seite den Block `search-products` enthält. Der Seitenpfad muss nicht mit der Aktionskennung übereinstimmen, aber eine konsistente Konvention erleichtert die Pflege des Projekts.

## Konfigurieren von CORS

Das Widget lädt die EDS-Seite, Skripte, Stile, Blöcke und Medien über verschiedene Ursprünge hinweg. Konfigurieren Sie die Kopfzeile für die EDS-Site:

```json
{
  "/**": [
    {
      "key": "access-control-allow-origin",
      "value": "<allowed-host-origin>"
    }
  ]
}
```

Verwenden Sie den tatsächlichen Widget-Sandbox-Ursprung, der von der unterstützten LLM-Plattform benötigt wird, nicht nur den Ursprung der Chat-Website. Überprüfen Sie CORS für die Antwort `.plain.html` und für importierte JavaScript, Stile, Schriftarten und Medien.

Die automatische EDS-Einrichtung der Plattform konfiguriert `access-control-allow-origin: *` für die Bereitstellung öffentlicher Widgets und kann einen engeren vorhandenen Wert ersetzen. Verwenden Sie diese Richtlinie nur für absichtlich öffentliche Ressourcen ohne Anmeldeinformationen für ursprungsübergreifende Anfragen und wenn Ihre Sicherheitsanforderungen dies zulassen. Wenn Sie eine eingeschränkte vorhandene Site verwalten, überprüfen Sie deren Richtlinie, bevor Sie sie verbinden. Legen Sie keinen Inhalt privater Site offen, damit ein Widget funktioniert.

Details zur EDS-Konfiguration finden Sie unter [Konfigurations-Service](https://aem.live/docs/config-service-setup).

## Konfigurieren der Aktion

Öffnen Sie in [!DNL LLM Apps] die Aktion und wählen Sie **[!UICONTROL LLM-Widget-Details]** aus. Legen Sie unter **[!UICONTROL Widget-Informationen]** den **[!UICONTROL Widget-Typ]** auf den **[!UICONTROL Edge Delivery Services-Block]** fest und erweitern Sie dann **[!UICONTROL Vorlagen-URLs]**.

Geben Sie Folgendes ein:

- **[!UICONTROL Skript-URL]**

  ```text
  https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js
  ```

- **[!UICONTROL Widget-URL]**

  ```text
  https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
  ```

Ersetzen Sie die Beispiele durch dieselbe Ursprungs- und Ergebnisseite der Arbeitssite, die Sie oben überprüft haben. Konfigurieren Sie CSP-Domains und Browser-Berechtigungen mit den geringsten Berechtigungen. Der EDS-Ursprung muss für beide Verbindungen zulässig sein, z. B. für den Abruf von Seitenfragmenten, und für Ressourcen wie Blockskripte und -stile. Fügen Sie andere Ursprünge nur hinzu, wenn dies vom Widget benötigt wird.

Select **[!UICONTROL Änderungen speichern]**, dann erneut in der Umgebung bereitstellen, die Sie testen. Die gespeicherte Widget-Konfiguration aktualisiert den laufenden MCP-Server erst bei der Bereitstellung.

Felddefinitionen finden Sie unter [Aktions- und Widget-Felder](/help/reference/reference-docs.md).

## Testen der Integration

1. Zeigen Sie die EDS-Seite direkt in der Vorschau an und überprüfen Sie ihr Fallback für Beispieldaten.
2. Testen Sie den Handler lokal und vergleichen Sie seine `structuredContent` mit der vom Block erwarteten Form.
3. Stellen Sie den Handler und die Aktionsmetadaten für das Staging bereit. Die Veröffentlichung von EDS-Code und -Inhalten ist ein separater Schritt.
4. Rufen Sie die Aktion von einer unterstützten LLM-Plattform aus auf. Siehe [Test in ChatGPT](/help/guides/test-in-chatgpt.md) oder [Test in Claude](/help/guides/test-in-claude.md).
5. Überprüfen Sie den Status „Laden“, „Erfolg“, „leer“ und „Fehler“.

Wenn die Seite direkt funktioniert, aber nicht in der LLM-Plattform, überprüfen Sie CORS, CSP, HTTPS-URLs und die `structuredContent`-Form. Siehe [Fehlerbehebung](/help/reference/troubleshooting.md).
