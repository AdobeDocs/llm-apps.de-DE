---
title: Konfigurieren von App-Variablen und -Geheimnissen
description: Fügen Sie Ihrer Adobe-LLM-App umgebungsspezifische Variablen hinzu, lesen Sie sie in einem Aktions-Handler, stellen Sie sie bereit und beheben Sie gängige Probleme.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1216'
ht-degree: 1%
---

# Konfigurieren von App-Variablen und -Geheimnissen {#app-variables}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

Verwenden Sie Variablen und Geheimnisse, um Ihre App ohne Hartkodierung in den Aktions-Handlern zu konfigurieren. Konfigurieren Sie beispielsweise die Produktkatalog-API-URL für die Verwendung eines Test-Services in der Staging-Umgebung und des Live-Services in der Produktion, ohne den Handler-Code zu ändern.

Variablen enthalten nicht vertrauliche Einstellungen. Geheime Daten sind für vertrauliche Werte wie API-Schlüssel und Zugriffstoken vorgesehen.

>[!IMPORTANT]
>
>Die Benutzeroberfläche unterstützt derzeit nur **Variablen**. Geheime Unterstützung ist für eine zukünftige Version geplant. Bis dahin **Speichern** von Kennwörtern, API-Schlüsseln, Zugriffs-Token oder anderen sensiblen Informationen **NICHT in Variablen**: Die Einstellungstabelle zeigt Variablenwerte an und ermöglicht Benutzern das Kopieren.

**In diesem Handbuch:** Erfahren Sie, wie Sie eine App-Variable hinzufügen und in einem Aktions-Handler lesen. Stellen Sie die App bereit und überprüfen Sie, ob der Handler den erwarteten Wert verwendet.

## Voraussetzungen {#before-you-begin}

Sie benötigen:

- **Berechtigung zum Ändern der App.** Wenn die App für eine App mit Ihren eigenen Repositorys **[!UICONTROL Schreibgeschützt]** anzeigt, können Sie keine Variablen hinzufügen, aktualisieren oder löschen. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md#read-only).
- **Zugriff auf das Handler-Repository Ihrer App**, um Handler zu aktualisieren, die Variablen lesen müssen.
- **`@adobe/llm-apps-runtime`1.1.0 oder höher** in diesem Repository. Überprüfen Sie die Version, bevor Sie den unten stehenden Helper verwenden.

Um die Version zu überprüfen, führen Sie den folgenden Befehl in Ihrem Handler-Repository aus:

```bash
npm ls @adobe/llm-apps-runtime
```

Wenn die Version vor 1.1.0 liegt, führen Sie ein Upgrade durch und übertragen Sie `package.json` und `package-lock.json` dann:

```bash
npm install @adobe/llm-apps-runtime@latest
```

## Variablen verwalten {#manage-variables}

Jede Umgebung, **[!UICONTROL Staging]** oder **[!UICONTROL Produktion]**, verfügt über eigene Variablen. Überprüfen Sie **[!UICONTROL Workspace]**, bevor Sie eine Variable hinzufügen, aktualisieren oder löschen. Die Änderungen werden wirksam, wenn Sie die App das nächste Mal in dieser Umgebung bereitstellen.

### Variable hinzufügen {#add-variable-to-app}

In diesem Beispiel wird die nicht sensitive Variable `GREETING_PREFIX` mit dem Wert `Good day` verwendet, um die Standardbegrüßung des Handlers `Hello` zu überschreiben. Durch das Hinzufügen einer Variablen wird eine Aktion **nicht** automatisch geändert: Der Handler **muss** die Variable lesen.

#### Schritt 1: Variable in der Benutzeroberfläche hinzufügen {#add-a-variable}

1. Öffnen Sie Ihre App und wählen Sie **[!UICONTROL Einstellungen]** im linken Navigationsbereich aus.
2. Öffnen Sie die Registerkarte **[!UICONTROL Variablen und Geheimnisse]**.
3. Wählen Sie in **[!UICONTROL Workspace]** **[!UICONTROL Phase]** oder **[!UICONTROL Produktion]** aus.
4. Wählen Sie **[!UICONTROL Hinzufügen]** aus.

   ![Variablen und Geheimnisse - Leerer Staging-Arbeitsbereich mit der Schaltfläche „Hinzufügen“](/help/assets/guide-app-variables/variables-empty.png)

5. Geben Sie im Dialogfeld Folgendes ein:
   - **[!UICONTROL Name]**: `GREETING_PREFIX`.
   - **[!UICONTROL Typ]**: **[!UICONTROL Variable]** bleibt ausgewählt.
   - **[!UICONTROL Wert]**: `Good day`.

   ![Variable oder Geheimnis hinzufügen - GRUSSWORT-PRÄFIX auf Guten Tag gesetzt](/help/assets/guide-app-variables/add-variable-dialog.png)

6. Um die Variable zu speichern, wählen Sie **[!UICONTROL Hinzufügen]**.

Die Variable wird in der Tabelle mit ihrem **[!UICONTROL Namen]**, **[!UICONTROL Typ]**, **[!UICONTROL Wert]** und **[!UICONTROL Datum der letzten Aktualisierung]** angezeigt. Um den Wert zu kopieren, verwenden Sie das angrenzende Kopiersteuerelement.

![Variablen und Geheimnisse - GRUSSWORT-PRÄFIX im Staging-Arbeitsbereich gespeichert](/help/assets/guide-app-variables/variable-added.png)

>[!IMPORTANT]
>
>Durch Speichern wird die Variable zur Konfiguration der ausgewählten Umgebung hinzugefügt. Die bereitgestellte App wird erst aktualisiert, wenn **erneut bereitgestellt wird.**

#### Schritt 2: Variable in Handler lesen {#use-a-variable}

Öffnen Sie `actions/<action-name>/index.js` in Ihrem Handler-Repository. Stellen Sie sicher, dass der Handler ein zweites Argument, `extra`, akzeptiert, und lesen Sie die Variable mit `getVariable`:

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ name = 'there' } = {}, extra) => {
  const prefix = getVariable(extra, 'GREETING_PREFIX') || 'Hello';

  return {
    content: [{ type: 'text', text: `${prefix}, ${name}!` }]
  };
};
```

Mit dem Wert `Good day` gibt ein Aufruf mit `name`, der auf `Ada` gesetzt ist, `Good day, Ada!` anstelle des Standardwerts `Hello, Ada!` zurück. Wenn Sie den Wert später in `Howdy` ändern, ändert sich die Grußformel nach der erneuten Bereitstellung ohne weitere Handler-Bearbeitung.

Der Name in Ihrem Code **muss** exakt mit dem Namen in der Benutzeroberfläche übereinstimmen. Wenn die Variable nicht festgelegt ist, gibt `getVariable` `undefined` zurück. Wählen Sie einen geeigneten Standardwert aus, wie im Beispiel, oder geben Sie einen eindeutigen Fehler zurück, wenn die Aktion die Einstellung erfordert.

>[!NOTE]
>
>Variablen sind nur in den Aktions-Handlern Ihrer App verfügbar; sie sind **nicht** automatisch für Widgets verfügbar.

Wenn Ihre Handler-Änderungen bereit sind, übertragen Sie sie in das Handler-Repository Ihrer App. Bei der nächsten Bereitstellung wird der neueste Push-Code verwendet. Weitere Informationen zum Bearbeiten von Handlern finden Sie unter [Generierten Handler anpassen](/help/guides/customize-handler.md).

#### Schritt 3: Bereitstellen und Testen {#deploy-and-verify}

1. [Stellen Sie Ihre App bereit](/help/guides/deploy-your-app.md) in derselben Umgebung, die Sie in **[!UICONTROL Workspace]** ausgewählt haben.
2. Rufen Sie die Aktion von einer unterstützten LLM-Plattform auf, wobei `name` auf `Ada` gesetzt ist. Siehe [Testen des ChatGPT-Plug-ins](/help/guides/test-in-chatgpt.md) oder [Testen des Claude-Connectors](/help/guides/test-in-claude.md).
3. Bestätigen Sie, dass die Antwort `Good day, Ada!` ist. Die Antwort überprüft, ob der Handler die konfigurierte Variable liest, und überschreibt die Standardbegrüßung.

Um die andere Umgebung zu konfigurieren, wählen Sie diese Umgebung in **[!UICONTROL Workspace]** aus, wiederholen Sie die Einrichtung mit dem entsprechenden Wert und stellen Sie dann die App dort bereit und testen Sie sie.

>[!NOTE]
>
>Die Staging- und die Produktionsumgebung verfügen über **unabhängige Konfigurationen**. Änderungen in einer Umgebung wirken sich **nicht** auf die andere aus. Verwenden Sie denselben Namen in beiden Umgebungen, falls erforderlich, und wählen Sie für jede Umgebung den entsprechenden Wert aus.

>[!TIP]
>
>Informationen zum lokalen Testen vor der Bereitstellung finden Sie unter [Lokale Handlerentwicklung und -tests](/help/reference/development.md) und übergeben Sie die Variablen an den lokalen Server:
>
>`node server/local.js --param 'LLMA_VARIABLE_NAMES=["GREETING_PREFIX"]' --param GREETING_PREFIX=Howdy`

### Aktualisieren einer Variablen {#update-or-delete}

1. Select das Bearbeitungssteuerelement in der Zeile der Variablen.
2. Überprüfen Sie den **[!UICONTROL aktuellen Wert der Variablen]** und geben Sie einen **[!UICONTROL neuen Wert]** ein.

   ![GRUSSWORT-PRÄFIX aktualisieren — Ändern Sie den Wert von „Guten Tag“ in „Howdy“](/help/assets/guide-app-variables/update-variable-dialog.png).

3. Wählen Sie **[!UICONTROL Aktualisieren]** aus.
4. Stellen Sie die App erneut in derselben Umgebung bereit und überprüfen Sie das geänderte Verhalten.

Beim Aktualisieren einer Variablen wird nur ihr Wert geändert. Sie **können** Variablen nicht umbenennen. Um einen anderen Namen zu verwenden, löschen Sie die vorhandene Variable, fügen Sie eine neue Variable hinzu und aktualisieren Sie Ihren Handler, um den neuen Namen zu lesen.

### Löschen einer Variablen {#delete-a-variable}

1. Überprüfen, ob für eine Aktion weiterhin die Variable erforderlich ist. Aktualisieren Sie bei Bedarf den Handler **zuerst** und übertragen Sie ihn.
2. Select löscht das Steuerelement in der Zeile der Variablen. Um mehrere Einträge zu löschen, aktivieren Sie deren Kontrollkästchen und wählen Sie **[!UICONTROL Löschen]**.
3. Überprüfen Sie die Namen im Bestätigungsdialogfeld und wählen Sie dann **[!UICONTROL Löschen]**.

   ![GREETING_PREFIX löschen - Dauerhaftes Löschen bestätigen](/help/assets/guide-app-variables/delete-variable-dialog.png)

4. Stellen Sie die App erneut in derselben Umgebung bereit.

>[!IMPORTANT]
>
>Sie können **das Löschen von** nicht rückgängig machen. Vergewissern Sie sich, dass Sie die richtige Variable ausgewählt haben. Die bereitgestellte App behält ihre vorhandene Konfiguration bis zur nächsten Bereitstellung bei. Nach dieser Bereitstellung erhalten Handler **nicht mehr** die gelöschte Variable. Daher kann eine Aktion, für die die Variable erforderlich ist, fehlschlagen.

## Regeln und Beschränkungen {#good-to-know}

| Element | Regel |
|------|------|
| Name | Bis zu 64 Zeichen: Großbuchstaben, Ziffern und Unterstriche, nicht beginnend mit einer Ziffer. **Muss** pro App und Umgebung eindeutig sein und mit dem Handler übereinstimmen. |
| Reservierte Namen | Namen, die mit `LLMA_` und `MCP_SERVER_URL` beginnen. |
| Wert | **Erforderlich**, bis zu 500 Zeichen. Die Plattform entfernt führende und nachgestellte Leerzeichen. |
| Beschränkung | 50 Variablen pro App und Umgebung. |
| Sichtbarkeit | Variablenwerte sind sichtbar und können kopiert werden. Die Unterstützung geplanter geheimer Daten hält gespeicherte Werte ausgeblendet. |
| Änderungen | Wird bei der nächsten Bereitstellung in der ausgewählten Umgebung wirksam. |

## Fehlerbehebung {#verify-configuration}

| Was Sie sehen | Vorgehensweise |
|--------------|------------|
| **[!UICONTROL Hinzufügen]** ist deaktiviert und auf der Seite wird angezeigt, dass das **[!UICONTROL Workspace-Limit erreicht wurde]** | Löschen Sie nicht mehr benötigte Variablen. |
| *Nur Großbuchstaben, Ziffern und Unterstriche verwenden* | Umbenennen, z. B. `API_BASE_URL`. |
| *Dieser Name ist für die Plattform reserviert* | Wählen Sie einen Namen, der nicht mit `LLMA_` beginnt und nicht `MCP_SERVER_URL` ist. |
| *Eine Variable mit diesem Namen ist bereits vorhanden* | Aktualisieren Sie stattdessen die vorhandene Variable . |
| *Diese Variable wurde gerade an einer anderen Stelle geändert* | Aktualisieren Sie die Seite und versuchen Sie es erneut. |
| *Variablen konnten nicht geladen werden* | Laden Sie die Seite neu. Wenn der Fehler weiterhin auftritt, überprüfen Sie, ob Sie Zugriff auf die App haben. |
| Die Aktion verwendet nicht den neuen Wert | Vergewissern Sie sich, dass Sie **bereitgestellt haben, nachdem** die Variable gespeichert und dieselbe Umgebung getestet hat. Bestätigen Sie, dass Sie die Handler-Änderung gepusht haben und dass der Variablenname mit **exakt** übereinstimmt. **[!UICONTROL Zuletzt aktualisiert]** zeigt an, wann Sie den Wert gespeichert haben, nicht bei der Bereitstellung der App. |
| `getVariable is not a function` | Ihre App verwendet eine Laufzeit, die älter als 1.1.0 ist. Aktualisieren Sie sie wie in [Bevor Sie beginnen](#before-you-begin), führen Sie dann eine Bereitstellung durch. |
| Die Aktion schlägt nach dem Löschen einer Variablen fehl | Fügen Sie die Variable zurück oder aktualisieren Sie den Handler so, dass sie nicht mehr benötigt wird, und stellen Sie dann bereit. |

## Wie geht es weiter {#whats-next}

- [Anpassen eines generierten Handlers](/help/guides/customize-handler.md)
- [Bereitstellen der App](/help/guides/deploy-your-app.md)
