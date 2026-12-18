---
title: Erstellen einer neuen Aktion
description: Definieren Sie eine Aktion in Adobe-LLM-Apps, erstellen Sie dann ihren Handler und ihr EDS-Widget mit einem KI-Kodierungs-Assistenten oder von Hand, testen Sie sie und stellen Sie sie bereit.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2453'
ht-degree: 0%
---

# Erstellen einer neuen Aktion {#create-action-from-scratch}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

>[!NOTE]
>
>In diesem Handbuch wird von einer grundlegenden Vertrautheit mit Adobe Edge Delivery Services (EDS) ausgegangen. Wenn Sie neu bei EDS sind, lesen Sie zunächst das [EDS-Entwickler-Tutorial](https://www.aem.live/developer/tutorial) und [Erkunden von Blöcken](https://www.aem.live/docs/exploring-blocks), um die Grundlagen - Blöcke, die `decorate`-Funktion und die EDS-Projektstruktur - zu lernen, bevor Sie ein Widget verbinden.

Fügen Sie eine Funktion hinzu, die von der Plattform nicht erstellt wurde. Definieren Sie die Aktion in [!DNL LLM Apps], erstellen Sie dann ihren Handler und, falls die Aktion ein visuelles Ergebnis zeigt, ihr Widget.

**In diesem Handbuch:** Erfahren Sie, wie Sie mit einem KI-Kodierungs-Assistenten eine neue Aktion erstellen, die den Handler und das Widget für Sie schreibt und überprüft. In den folgenden Abschnitten werden die einzelnen Teile ausführlich erläutert, um sie zu überprüfen oder von Hand zu erstellen.

Beginnen Sie Ihre erste App mit [Erstellen Sie Ihre App](/help/guides/create-app.md) und wählen Sie dann [Aktionen erstellen](/help/guides/creating-actions.md). Im Handbuch Aktionen erstellen werden die automatische Erstellung auf einer Website und die manuelle Erstellung erläutert.

## Voraussetzungen

Sie benötigen:

- Eine LLM-App.
- Zugriff auf die Handler- und EDS-Repositorys der App. Für eine Playground-App laden [Sie sich als Mitarbeiter ein](/help/guides/create-app.md#playground-repository-access).
- Für eine App mit eigenen Repositorys: [Berechtigung, die App zu ändern](/help/guides/permissions.md#own-repositories). Wenn die App **[!UICONTROL Schreibgeschützt]** anzeigt, siehe [Schreibgeschützte Apps](/help/guides/permissions.md#read-only).

## Wie eine Aktion zusammenpasst

Eine Aktion besteht aus bis zu vier Teilen, die sich jeweils an unterschiedlichen Orten befinden:

| Teil | Wo sie lebt | Funktion |
|---|---|---|
| Aktionsmetadaten | [!DNL LLM Apps]-Benutzeroberfläche | Name, Code-Kennung, Beschreibung, Eingabeparameter und Widget-Einstellungen. Die LLM-Plattform verwendet die Beschreibung, um zu entscheiden, wann die Aktion aufgerufen werden soll. |
| Handler | Handler-Repository, `actions/<code-identifier>/index.js` | Wird ausgeführt, wenn die LLM-Plattform die Aktion aufruft. Gibt Text in `content` und Daten für das Widget in `structuredContent` zurück. |
| Widget-Block | EDS-Repository, `blocks/<code-identifier>/` | Rendert den `structuredContent` des Handlers innerhalb der LLM-Plattform. |
| Widget-Seite | Ihr EDS-Inhalt, veröffentlicht | Eine Seite mit dem -Block. Seine URL ist die **[!UICONTROL Widget-URL]** der Aktion. |

Wenn die Eingabeaufforderung eines Benutzers mit der Aktion übereinstimmt, ruft die LLM-Plattform den Handler auf. Anschließend lädt er die Widget-Seite und übergibt das Handler-Ergebnis an den Block. Für eine Aktion, die nur Text enthält, sind nur die Metadaten und der Handler erforderlich.

## Erstellen der Aktion mit einem KI-Kodierungs-Assistenten {#build-with-ai}

Jedes Handler-Repository enthält eine Agentenqualifikation, `llm-apps-action-author`, in `.claude/skills/`. Eine Agentenkompetenz ist ein Satz von Anweisungen und Skripten, die ein KI-Kodierungs-Assistent für eine übereinstimmende Aufgabe lädt. Angesichts der Code-Kennung und der Eingabeparameter der Aktion weist die Kenntnis den Assistenten an:

- Schreiben Sie den Handler, seine Tests und eine Beispieleingabe.
- Schreiben Sie den EDS-Widget-Block so, dass er genau die Daten liest, die der Handler zurückgibt.
- Führen Sie die Prüfungen durch: Tests, Flusen und eine Vertragsprüfung zwischen dem Handler und dem Block.
- Teilen Sie Ihnen die verbleibenden Schritte in [!DNL LLM Apps] und Ihren EDS-Inhalten mit, wobei die URLs ausgefüllt sind.

So erstellen Sie eine Aktion mit einem Assistenten:

1. Erstellen Sie die Aktion in [!DNL LLM Apps], wie unter [Erstellen der Aktionsmetadaten](#create-the-action-metadata) beschrieben. Beachten Sie die **[!UICONTROL Code-Kennung]** und die Eingabeparameter. Wenn Sie sich nicht sicher sind, wie die Aktion beschrieben werden soll, bitten Sie den Assistenten um Hilfe bei der Beschreibung, bevor Sie die Aktion speichern.
1. Klonen Sie das Handler-Repository und das EDS-Repository im selben übergeordneten Ordner:

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   Die Qualifikation findet ein EDS-Repository mit dem Namen wie das Handler-Repository mit dem Suffix `-eds`. Andernfalls geben Sie in Ihrer Eingabeaufforderung den EDS-Repository-Pfad an.

1. Öffnen Sie das Handler-Repository in Ihrem KI-Kodierungs-Assistenten. Wenn der Assistent Kenntnisse nicht automatisch aus `.claude/skills/` lädt, starten Sie Ihre Eingabeaufforderung mit „Lesen Sie `.claude/skills/llm-apps-action-author/SKILL.md` und folgen Sie ihr.“
1. Geben Sie eine Eingabeaufforderung ein, die den Code-Bezeichner, die Eingabeparameter, ein Widget für die Aktion und den Zweck benennt. Siehe Beispiele unten.
1. Überprüfen Sie die Änderungen und die Zusammenfassung. Führen Sie dann die vom Assistenten aufgelisteten Schritte aus: Pushen Sie beide Repositorys, [veröffentlichen Sie die Widget-Seite](#publish-the-widget-page), legen Sie die Widget-URLs fest und [stellen Sie bereit und testen Sie](#deploy-and-test).

### Beispiel-Eingabeaufforderungen

Aktion mit einem Widget, das eine API aufruft:

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

Platzhalteraktion, um zunächst den End-to-End-Fluss auszuprobieren:

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

Aktion „Nur Text“:

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

Aktion, die noch nicht vorhanden ist:

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

Änderung an einer vorhandenen Aktion:

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>Überprüfen Sie den generierten Code vor dem Zusammenführen, wie Sie auch jeden anderen Beitrag überprüfen würden. Der Assistent erstellt einen funktionierenden, getesteten Ausgangspunkt. Für das Produktionsverhalten, wie die Fehlerbehandlung für Ihre API und das endgültige Widget-Design, sind Sie verantwortlich.

Im Rest dieses Handbuchs werden die einzelnen Schritte im Detail erläutert. Verwenden Sie ihn, um die Arbeit des Assistenten zu überprüfen oder die Aktion von Hand zu erstellen.

## Planen der Aktion

Entwerfen Sie jede Aktion für eine klare Benutzeraufgabe. Bevor Sie die Benutzeroberfläche öffnen, definieren Sie Folgendes:

- **Absicht** - Was der/die Benutzende versucht zu erreichen.
- **Beschreibung** — Zeitpunkt der Auswahl der Aktion.
- **Eingaben** - die vom Benutzer mindestens benötigten Informationen.
- **Ergebnis** - der Text und die strukturierten Daten, die vom Handler zurückgegeben werden.
- **Verhalten** - Gibt an, ob die Aktion Daten liest, Daten ändert oder externe Systeme aufruft.
- **Widget** — ob für das Ergebnis eine visuelle Schnittstelle erforderlich ist.

Verwenden Sie diesen Plan beispielsweise für eine **Aktion „Produkte suchen**&quot;:

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

Verwandte, aber unterschiedliche Aufgaben getrennt halten. Verwenden Sie separate Aktionen für die Produktsuche und den Produktkauf, da die Aufgaben unterschiedliche Eingaben, Risiken und Bestätigungsanforderungen aufweisen.

## Erstellen der Aktionsmetadaten {#create-the-action-metadata}

Öffnen Sie die App und wählen Sie **[!UICONTROL Aktionen]** und dann **[!UICONTROL Aktion erstellen]** aus.

Das Dialogfeld **[!UICONTROL Neue Aktion erstellen]** hat vier Registerkarten: **[!UICONTROL Aktionsdetails]**, **[!UICONTROL LLM-Widget-Details]**, **[!UICONTROL Programm-Insights]** und **[!UICONTROL ChatGPT-Erweiterungen]**. Das Dialogfeld wird zu **[!UICONTROL Aktionsdetails]** geöffnet. Der Editor für gespeicherte Aktionen verwendet dieselben Registerkarten.

Mit den optionalen **[!UICONTROL ChatGPT-Erweiterungen]** können Benutzer die App direkt öffnen, einen benutzerdefinierten Datei-Viewer verwenden oder Ressourcen im Composer auf unterstützten Clients suchen. Konfigurieren Sie diese, wenn die entsprechende Aktion und das entsprechende Widget-Verhalten bereit sind. Siehe [Konfigurieren von ChatGPT-Erweiterungen](/help/guides/chatgpt-extensions.md).

### Geben Sie die Aktionsinformationen und Eingabeparameter ein

![Neue Aktion erstellen - Aktionsdetails mit Aktionsname, Code-Kennung, Beschreibung und zwei Eingabeparametern](/help/assets/guide-create-action/action-basic-info.png)

Geben Sie unter **[!UICONTROL Aktionsinformationen]** Folgendes ein:

- **[!UICONTROL Aktionsname]** - Ein kurzer Aufgabenname, z. B. *Produkte suchen*.
- **[!UICONTROL Beschreibung]** — Erklären Sie, wann die Aktion verwendet werden soll und was zurückgegeben wird.

Das Dialogfeld leitet eine **[!UICONTROL Code-Kennung]** vom Namen ab, z. B. `search-products`. Die Kennung wird nach der Erstellung korrigiert und muss in der App eindeutig sein. Verwenden Sie die genaue Kennung für den Handler-Ordner.

Eine nützliche Beschreibung ist spezifisch:

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

Vermeiden Sie vage Beschreibungen wie *Abrufen von Produktinformationen*. Die LLM-Plattform verwendet die Beschreibung zur Auswahl zwischen Aktionen.

Wählen Sie unter **[!UICONTROL Eingabeparameter]** für jeden vom Handler akzeptierten Wert **[!UICONTROL Parameter hinzufügen]** einmal aus. Geben Sie für jeden Parameter Folgendes ein:

- **[!UICONTROL Parametername]** - der Schlüssel, den der Handler erhält.
- **[!UICONTROL Typ]** — Zeichenfolge, Zahl, Ganzzahl, Boolesch, Objekt oder Datei.
- **[!UICONTROL Erforderlich]** - ob für die Aktion der Wert erforderlich ist.
- **[!UICONTROL Beschreibung]** — Wie extrahiert man den Wert?

Für **Produkte suchen**:

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

Verwenden Sie stabile Parameternamen. Zum Ändern eines Namens müssen auch der Handler und seine Tests geändert werden.

### Konfigurieren der LLM-Einstellungen

**[!UICONTROL LLM-Einstellungen]** erweitern. Der Abschnitt ist standardmäßig reduziert.

![Neue Aktion erstellen - LLM-Einstellungen mit Anmerkungen, OpenAI-Metadatenstatustexten und Sichtbarkeit](/help/assets/guide-create-action/action-llm-settings.png)

Wählen Sie unter **[!UICONTROL Anmerkungen]** nur die Hinweise aus, die für die Aktion wahr sind:

- **[!UICONTROL Destruktiver Hinweis]** - Die Aktion kann Daten löschen oder dauerhaft ändern.
- **[!UICONTROL Idempotent (gleiche Argumente = kein zusätzlicher Effekt)]** — Eine Wiederholung derselben Anfrage hat dieselbe Wirkung.
- **[!UICONTROL Welthinweis öffnen]** - Die Aktion kommuniziert mit externen Systemen.
- **[!UICONTROL Schreibgeschützter Hinweis]** - Die Aktion ändert keine Daten.

Beispielsweise ist die Produktsuche normalerweise schreibgeschützt, idempotent und offen.

Geben Sie unter **[!UICONTROL OpenAI-Metadaten]** kurze Nachrichten ein, die während und nach Abschluss der Aktion angezeigt werden, jeweils bis zu 64 Zeichen:

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

Unter **[!UICONTROL Sichtbarkeit]**:

- **[!UICONTROL KI-Modell bereitstellen]** ermöglicht dem Modell die Auswahl der Aktion.
- **[!UICONTROL Als Widget anzeigen auf der Programmoberfläche]** zeigt das konfigurierte Widget an.

Bei der Sichtbarkeit wird nicht der Widget-Typ ausgewählt. Für eine Aktion „Nur Text“ wählen Sie **[!UICONTROL Keine interaktive Benutzeroberfläche]** unter **[!UICONTROL LLM-Widget-Details]** > **[!UICONTROL Widget-Typ]**.

### Konfigurieren von Anwendungseinblicken {#configure-analytics}

**[!UICONTROL Programm-Insights]** öffnen. **[!UICONTROL Benutzerabsicht erfassen]** ist standardmäßig ausgewählt: Die LLM-Plattform erstellt eine kurze, anonymisierte Zusammenfassung dessen, was der Benutzer beim Ausführen der Aktion versucht hat zu erreichen.

Wenn Sie Ihre eigene [!DNL Adobe Analytics] oder [!DNL Customer Journey Analytics] einrichten, wird die Benutzerabsicht ebenfalls dorthin gesendet. Siehe [Einrichten von Adobe Analytics und Customer Journey Analytics](/help/guides/analytics-setup.md).

Lesen Sie die Anweisungen unter dem Kontrollkästchen, die die Zusammenfassung anleiten. Beschränken Sie sie auf einen nicht sensiblen, anonymisierten Zweck und beschreiben Sie Ihre Datenerfassung in Ihrer Datenschutzerklärung. Die Anweisungen können bis zu 2.000 Zeichen lang sein. **[!UICONTROL Benutzerabsicht erfassen]** löschen, um keine Zusammenfassung zu erfassen.

![Neue Aktion erstellen - Anwendungseinblicke mit Benutzerabsicht und Standardanweisungen erfassen](/help/assets/guide-create-action/action-analytics-user-intent.png)

Vollständige Felddefinitionen finden Sie unter [Aktions- und Widget-Felder](/help/reference/reference-docs.md).

## Konfigurieren des Widgets

Details zum **[!UICONTROL LLM-Widget öffnen]**. Für eine Aktion „Nur Text“ wählen Sie **[!UICONTROL Keine interaktive Benutzeroberfläche]** unter **[!UICONTROL Widget-Typ]** und überspringen Sie die verbleibenden Widget-Einstellungen.

![Neue Aktion erstellen - LLM-Widget-Details mit ausgewähltem Edge Delivery Services-Block und Beispiel-Vorlagen-URLs](/help/assets/guide-create-action/widget-metadata.png)

Konfigurieren Sie unter **[!UICONTROL Widget-Informationen]**:

- **[!UICONTROL Widget-Typ]** — Wählen Sie **[!UICONTROL Edge Delivery Services-Block]** für ein interaktives Widget aus.
- **[!UICONTROL Widget-Domain]** - der Sandbox-Ursprung des Widgets. Die Benutzeroberfläche identifiziert sie als erforderlich für die App-Übermittlung und eindeutig pro App. Sie ist nicht identisch mit der EDS-Seiten-URL.
- **[!UICONTROL Widget-Beschreibung]** - Was das Modell nach dem Rendern des Widgets sagt, bis zu 512 Zeichen.

Die Widget-Beschreibung unterscheidet sich von der Aktionsbeschreibung:

- **Die Aktionsbeschreibung** hilft dem Modell bei der Entscheidung, wann die Aktion aufgerufen werden soll.
- **Widget-Beschreibung** ist `_meta["openai/widgetDescription"]` zugeordnet und fasst zusammen, was die gerenderte Komponente anzeigt, wodurch der wiederholte Narration reduziert wird.

[!DNL LLM Apps] wendet die Widget-Beschreibung als Komponentenmetadaten an. Geben Sie die Beschreibung nicht vom Handler zurück.

Erweitern Sie **[!UICONTROL Vorlagen-URLs]** und geben Sie Folgendes ein:

- **[!UICONTROL Skript-URL]** - der Einstiegspunkt des EDS-Widgets.
- **[!UICONTROL Widget-URL]** - die veröffentlichte EDS-Seite für diese Aktion.

Typische URLs sind:

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

Fügen Sie unter **[!UICONTROL CSP-Konfiguration]** nur die Ursprünge hinzu, die das Widget für Assets und Netzwerkanfragen benötigt. Ein Widget, das externe Ressourcen lädt, wird möglicherweise nicht gerendert, wenn sein CSP unvollständig ist.

![Neue Aktion erstellen - CSP-Konfiguration mit Ressourcen-, Verbindungs-, Frame-, Umleitungs- und Basis-URI-Domain-Listen](/help/assets/guide-create-action/widget-csp.png)

Wenn die Widget-Seite noch nicht vorhanden ist, lassen Sie die Vorlagen-URLs vorerst leer. Schließen Sie sie ab, nachdem Sie [die Widget-Seite veröffentlicht haben](#publish-the-widget-page).

## Speichern der Aktion

Select **[!UICONTROL Neue Aktion erstellen]**. Die Aktion wird auf der Seite „Aktionen“ mit dem Badge **Nicht bereitgestellt** angezeigt.

Beim Speichern werden die Metadaten erstellt, für die Aktion ist jedoch ein Handler erforderlich.

Beim erneuten Öffnen der gespeicherten Aktion zeigt der Editor dieselben Registerkarten an. Um spätere Änderungen zu speichern, wählen Sie **[!UICONTROL Änderungen speichern]**.

## Implementieren des Handlers

Klonen Sie das verknüpfte Handler-Repository und installieren Sie dessen Abhängigkeiten:

```bash
npm install
```

Erstellen:

```text
actions/
└── search-products/
    └── index.js
```

Der Ordnername muss mit der Code-Kennung der Aktion übereinstimmen, die im Aktionseditor angezeigt wird.

Die vollständige Beziehung zwischen Ergebnisvertrag und Handler-Widget finden Sie unter [Generierten Handler anpassen](/help/guides/customize-handler.md).

### Händlervertrag

Exportieren Sie eine asynchrone Funktion:

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

Der Handler empfängt die in der Benutzeroberfläche definierten Parameter.

### `content` zurückgeben

Die LLM-Plattform liest `content` als Text-Fallback:

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

Geben Sie immer nützlich `content` zurück, auch wenn die Aktion über ein Widget verfügt.

### `structuredContent` zurückgeben

Das Widget verbraucht `structuredContent` als einfaches Objekt:

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

Die Form muss mit dem übereinstimmen, was der EDS-Block aus `bridge.toolResult` liest.

### Verbinden einer API

API-Aufrufe im Server-seitigen Handler behalten. In diesem Beispiel wird eine öffentliche Produkt-API aufgerufen. Konfigurieren Sie den HTTPS-Ursprung der API in einer [App-Variablen](/help/guides/app-variables.md) namens `PRODUCT_API_ORIGIN`. Das Beispiel akzeptiert die oben definierten Parameter `query` und `category`, erfordert mindestens einen Parameter und erfordert keine Anmeldeinformationen.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

Geben Sie keine API-Anmeldeinformationen in Quell-Code, Aktionsmetadaten, Widget-JavaScript, Protokolle oder benutzerseitige Fehler ein. Die Benutzeroberfläche von **[!UICONTROL Variablen und Geheimnisse]** unterstützt derzeit nur nicht vertrauliche Variablen und keine geheimen Daten. Speichern Sie kein API-Token in einer Variablen. Wenn Ihre Upstream-API Anmeldeinformationen erfordert, vereinbaren Sie einen Mechanismus für genehmigte Server-seitige Anmeldeinformationen, bevor Sie sie verbinden.

Für Produktions-Code überprüfen Sie die vollständige Upstream-Antwort, bevor Sie genehmigte Felder `structuredContent` zuordnen.

## Hinzufügen von Handler-Tests

Erstellen Sie den passenden Test:

```text
test/
└── actions/
    └── search-products.test.js
```

Mindestens testen:

- Gültige Eingabe.
- Fehlende oder ungültige Eingabe.
- Leere Ergebnisse.
- API-Zeitüberschreitung oder -Fehler.
- Fehlerhafte API-Daten.
- Die vom Widget erwartete `structuredContent`-Form.

Ausführen:

```bash
npm test
```

Informationen zu Projekt-Layout und lokalen MCP-Tests finden Sie unter [Entwicklung und Tests lokaler Handler](/help/reference/development.md).

## Lokales Testen der Aktion

Ausführen:

```bash
npm run dev:local
```

Ohne lokale `actions.json` erkennt der Server den Handler mit minimalen Metadaten und ohne Eingabeschema-Validierung.

Verwenden Sie MCP Inspector oder `curl` für:

1. Auflisten der registrierten Aktionen.
2. Rufen Sie die neue Aktion mit repräsentativen Argumenten auf.
3. `content` und `structuredContent` überprüfen.
4. Testen Sie ungültige und leere Anfragen.

## Erstellen des Widget-Blocks {#build-the-widget-block}

Überspringen Sie diesen Abschnitt für eine Aktion, die nur Text enthält.

Das Widget ist ein Edge Delivery Services-Block im EDS-Repository. Benennen Sie den Blockordner nach der Code-Kennung der Aktion:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

Die Widget-Seite lädt den Block mit diesem Namen, sodass die Namen genau übereinstimmen müssen.

Der Block exportiert die standardmäßige EDS-`decorate`-Funktion. In der LLM-Plattform übergibt das Widget-Skript `aem-embed.js` eine Brücke als zweites Argument, und der Block liest das Handler-Ergebnis aus `bridge.toolResult`:

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

Befolgen Sie die folgenden Regeln:

- Lesen Sie dieselben Eigenschaftsnamen, die der Handler in `structuredContent` zurückgibt. Hier gibt der Handler `products` und `total` zurück.
- `PREVIEW_RESULT` in derselben Form wie das tatsächliche Ergebnis des Handlers beibehalten. Die Vorschau zeigt es an, wenn keine LLM-Plattform verbunden ist.
- Überprüfen Sie `bridge?.isConnected`, bevor Sie die Brücke verwenden. Eine direkte EDS-Seitenansicht hat keine verbundene Brücke, und `toolResult` wird nie ohne eine aufgelöst.
- Leere und Fehlerstatus anzeigen, kein leeres Widget.
- Rendern Sie externe Werte mit sicheren DOM-APIs wie `textContent`. Verketten Sie keine externen Daten in HTML.
- Berechnen Sie die CSS-Größe des Blocks auf die Blockklasse, z. B. `.search-products`.

Um eine Vorschau des Bausteins mit den Beispieldaten anzuzeigen, starten Sie den lokalen EDS-Server im EDS-Repository:

```bash
npx -y @adobe/aem-cli up
```

Öffnen Sie dann `http://localhost:3000/tools/widget-preview.html?block=search-products`. Generierte EDS-Projekte enthalten diese Vorschauseite, für die keine Inhaltsseite erforderlich ist.

Informationen zur Full-Bridge-API, z. B. Hoststile, Folgenachrichten und den Aufruf einer anderen Aktion, finden Sie unter [Anpassen eines generierten Widgets](/help/guides/widgets.md).

## Veröffentlichen der Widget-Seite {#publish-the-widget-page}

Überspringen Sie diesen Abschnitt für eine Aktion, die nur Text enthält.

1. Übergeben Sie den Block und übertragen Sie ihn in das EDS-Repository. Durch die Zusammenführung mit der Verzweigung `main` wird der Block-Code veröffentlicht.
1. Erstellen Sie in Ihrer EDS-Inhaltsquelle eine Seite für das Widget. Die generierten Aktionen verwenden den Pfad `/eds-widgets/<code-identifier>-demo`, zum Beispiel `/eds-widgets/search-products-demo`.
1. Fügen Sie der Seite eine Tabelle hinzu. Die einzige Kopfzeilenzelle ist der Blockname, also die Code-Kennung:

   | search-products |
   |---|
   |   |

1. Zeigen Sie eine Vorschau an und veröffentlichen Sie die Seite.
1. Vergewissern Sie sich, dass durch Anhängen von `.plain.html` an die Seiten-URL die Seite zurückgegeben wird und dass sie den Block `search-products` enthält.

Öffnen Sie dann die Aktion in [!DNL LLM Apps] und wählen Sie **[!UICONTROL LLM-Widget-Details]** aus. Geben Sie unter **[!UICONTROL Vorlagen-URLs]** Folgendes ein:

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

Verwenden Sie den Ursprung, von dem aus Ihre EDS-Website die Seite bereitstellt. Der EDS-Site-Name kann sich vom GitHub-Repository und den Besitzernamen unterscheiden. Fügen Sie diesen Ursprung zur **[!UICONTROL CSP-Konfiguration]** hinzu und verbinden Sie Ressourcen-Domains sowie alle anderen Ursprünge, aus denen das Widget geladen wird. Select **[!UICONTROL Änderungen speichern]**.

Die gespeicherten Widget-Einstellungen werden bei der nächsten Bereitstellung wirksam.

## Bereitstellen und Testen {#deploy-and-test}

1. Übergeben Sie die Handler-Änderungen und übertragen Sie sie. Bestätigen Sie bei einer Widget-Aktion, dass der Block zusammengeführt und die Widget-Seite veröffentlicht wurde.
2. [App bereitstellen](/help/guides/deploy-your-app.md) für Staging.
3. App in [ChatGPT](/help/guides/test-in-chatgpt.md) oder [Claude](/help/guides/test-in-claude.md) testen.
4. Überprüfen Sie die Aktionsauswahl mit Eingabeaufforderungen, die mit der Aktion übereinstimmen, und mit nicht verwandten Eingabeaufforderungen, die nicht dazu aufrufen.
5. Nachdem die Staging-Umgebung erfolgreich ausgeführt wurde, stellen Sie sie in der Produktionsumgebung bereit.

Wenn Metadaten ohne übereinstimmenden Handler vorhanden sind, registriert die Bereitstellung die Aktion mit einem Standard-Stub. Fügen Sie den Handler hinzu, bevor Sie die Aktion den Benutzern zur Verfügung stellen.
