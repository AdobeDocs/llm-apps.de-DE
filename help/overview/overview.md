---
title: Übersicht über Adobe LLM-Apps
description: Erfahren Sie, was Adobe LLM-Apps sind, wie sie funktionieren und wie Sie mit der Erstellung Ihrer App beginnen.
source-git-commit: fbc1bfee7703e26ab739e08d214846d562bee95d
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 1%
---

# Adobe LLM Apps - ein Überblick {#adobe-llm-apps-an-overview}

## Was ist [!DNL Adobe LLM Apps]?

>[!NOTE]
>
>Adobe LLM-Apps stehen allen Kunden von AEM as a Cloud Service und AEM 6.5 AMS zur Verfügung.

Mit [!DNL Adobe LLM Apps] kann Ihre Marke nützliche Aktionen wie Produkterkennung, Verfügbarkeitsprüfungen oder Service-Buchungen innerhalb unterstützter KI-Assistenten wie [!DNL ChatGPT] und [!DNL Claude] anbieten.

**In diesem Handbuch:** Erfahren Sie, was [!DNL LLM Apps] tut, welche Schlüsselkonzepte hinter einer App stecken und wie Sie mit der Erstellung Ihrer ersten App beginnen.

>[!VIDEO](https://video.tv.adobe.com/v/3504882/?captions=ger&learn=on&enablevpops)

Sie können [!DNL LLM Apps] unter [[!DNL AEM Experience Hub]](https://experience.adobe.com/de/experiencemanager/) öffnen oder direkt unter [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps) aufrufen.


## Was Sie mit [!DNL LLM Apps] tun können

- **Markeneigene LLM-Aktionen erstellen** - Definieren Sie die spezifischen Geschäftsabläufe, die Sie in KI-Assistenten aktivieren möchten (z. B. *Testfahrt planen*, *Produkte vergleichen*, *Service buchen*).
- **Interaktive LLM-Widgets erstellen** — Erstellen Sie visuelle UI-Komponenten (Produktkarten, Buchungsformulare, Store-Locators), die als AEM-Komponenten in Ihrem Git-Repository auf einer beliebigen unterstützten Git-Plattform verwaltet werden.
- **Zentrale Markenverwaltung aufrechterhalten** — Autoren und Entwickler behalten die volle Kontrolle über alle Inhalte, Kopien und Visualisierungen, die in der LLM-Plattform bereitgestellt werden, wobei die Genehmigungen über AEM verwaltet werden.
- **In Staging- und Produktionsumgebung bereitstellen** - Mit einer gesteuerten Bereitstellungs-Pipeline können Sie das Erlebnis in einer Staging-Umgebung testen, bevor Sie zur Produktion weiterleiten.
- **Sichtbarkeit auf Aktionsebene steuern** — Einzelne Aktionen aktivieren oder deaktivieren und dann die App bereitstellen, um die Änderung anzuwenden.
- **Ermitteln Sie, was zu Entscheidungen führt** - Integrierte Analyse (unterstützt von Adobe Customer Journey Analytics), Anzahl der Oberflächenaktionen, Erfolgsraten, Abbruchraten, Top-Benutzeraufforderungen und Sichtbarkeitsbewertung-Trigger.

## Warum [!DNL LLM Apps] wichtig ist

LLM-Interaktionen unterscheiden sich grundlegend von der herkömmlichen Suche. Die durchschnittliche Dauer einer LLM-Sitzung ist viermal so lang wie bei einer herkömmlichen Suchsitzung. Mehr als 40 % der Verbraucher verlassen sich bei komplexen Kaufentscheidungen auf KI-Tools. Ohne [!DNL LLM Apps] könnten Sie die Erwähnung gewinnen, aber den Kunden verlieren. [!DNL LLM Apps] stellt sicher, dass Ihre Marke nicht nur sichtbar, sondern genau in dem Moment umsetzbar ist, in dem ein Benutzer bereit ist, eine Entscheidung zu treffen.

## Wichtige Konzepte {#key-concepts}

### LLM-App

Ihr gebrandeter Assistent, mit dem Benutzer innerhalb von [!DNL ChatGPT] oder anderen LLM-Plattformen interagieren. Es fasst alle Aktionen zusammen und wird als eine Einheit bereitgestellt.

### Aktion {#actions}

Eine Funktion, die Ihre App bietet, z. B. *Distributor suchen* oder *Produkte durchsuchen*. Die LLM-Plattform ruft eine Aktion auf, wenn eine Anfrage mit ihrer Beschreibung übereinstimmt. [!DNL LLM Apps] verwaltet Aktionsmetadaten, und das Repository [!DNL GitHub] speichert den Handler-Code.

### Aktions-Handler

Die Server-seitige Funktion, die ausgeführt wird, wenn die LLM-Plattform eine Aktion aufruft. Verwenden Sie den -Handler, um Eingaben zu validieren, Ihre APIs aufzurufen und Text sowie strukturierte Daten zurückzugeben.

### Widget {#widgets-eds}

Die visuelle Antwort, die mit der Antwort des LLM angezeigt wird, z. B. eine Karte, ein Karussell oder eine Tabelle. Generierte Widgets sind Blöcke in einem [!DNL Edge Delivery Services] (EDS)-Repository. In einer Playground-App bereitet Adobe das Repository für Sie vor und hostet es. Alternativ können Sie Ihr eigenes Repository verbinden.

### MCP-Server

Der Endpunkt, der nach der Bereitstellung verfügbar gemacht wird. Eine unterstützte LLM-Plattform stellt eine Verbindung zu diesem Endpunkt her, um Ihre Aktionen zu ermitteln und aufzurufen.

## Funktionsweise

Die Funktionen Ihrer Marke definieren Sie in [!DNL LLM Apps]. Die Plattform stellt diese Funktionen als Aktionen zur Verfügung, und ein KI-Assistent verwendet die Aktionen, um Kundenanfragen im Gespräch zu beantworten.

```
┌────────────────────┐          ┌────────────────────┐          ┌────────────────────┐
│     Your brand     │          │      LLM Apps      │          │    AI assistant    │
│                    │          │                    │          │                    │
│   What you offer   │   ───▶   │  Turns that into   │   ───▶   │ Answers with your  │
│  and how you help  │          │    something AI    │          │    brand, live     │
│  customers today   │          │     can act on     │          │  inside the chat   │
└────────────────────┘          └────────────────────┘          └────────────────────┘
```

Technische Details dazu, was erstellt werden soll und wie die Komponenten zusammenarbeiten, finden Sie unter [So wird eine App verkabelt](/help/guides/app-architecture.md).

## Erste Schritte {#choose-your-journey}

Erstellen Sie Ihre App in drei Schritten:

1. [App erstellen](/help/guides/create-app.md). Select **[!UICONTROL Im Playground versuchen]**, eine einsatzbereite App von Ihrer Website zu erstellen, oder **[!UICONTROL LLM-App erstellen]**, um Ihre eigenen Repositorys zu verwenden, die zu [!DNL Cloud Manager] hinzugefügt wurden.
2. [Aktionen erstellen](/help/guides/creating-actions.md). Eine Playground-App generiert, prüft und stellt ihre Aktionen automatisch im Staging bereit. Für eine App mit eigenen Repositorys sollten Sie die Plattform Ihre Website analysieren und Aktionen generieren lassen oder sie selbst erstellen.
3. [App bereitstellen und testen](/help/guides/deploy-your-app.md). Überprüfen Sie die generierte Arbeit, stellen Sie sie in einer unterstützten LLM-Plattform bereit und testen Sie sie.

Zum Erstellen oder Ändern einer App mit eigenen Repositorys benötigen Sie bestimmte [!DNL Cloud Manager]-, Admin Console- und AEM-Berechtigungen. Siehe [Berechtigungen zum Erstellen und Verwalten von Apps](/help/guides/permissions.md).

Die automatische Generierung bietet einen Ausgangspunkt mit dem Beispielverhalten. Bevor Sie die App für Kunden verfügbar machen, [verbinden Sie Ihre Handler mit Ihren Systemen](/help/guides/customize-handler.md) und [passen Sie die Widgets an](/help/guides/widgets.md).

Berichte zu Ihrer App in Ihren eigenen [!DNL Adobe Analytics] oder [!DNL Customer Journey Analytics] finden Sie unter [Einrichten von Adobe Analytics und Customer Journey Analytics](/help/guides/analytics-setup.md).
