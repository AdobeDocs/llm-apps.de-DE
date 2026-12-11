---
source-git-commit: 2dcff804a95a6efba55312810e0b5744df882a00
workflow-type: tm+mt
source-wordcount: '805'
ht-degree: 0%
---
# Inhaltsmodell und Terminologie

## Inhaltstypen

### Tutorial

Bringt einem neuen Anwender eine komplette, erfolgreiche Journey bei.

- Geben Sie das Ergebnis und die Voraussetzungen an.
- Verwenden Sie eine Beispielanwendung und eine Sequenz.
- Erklären Sie nur die bei jedem Schritt erforderlichen Konzepte.
- Beenden Sie mit einem Arbeitsergebnis und löschen Sie die nächsten Schritte.

Erster Durchlauf-Journey: `help/guides/create-app.md` (Infrastruktureinrichtung), dann `help/guides/creating-actions.md` (Aktionserstellung und -überprüfung).

### Konzept

Erläutert die Beziehung von Teilen, ohne dass sie zu einem Vorgangs- oder Feldkatalog werden.

- Konzentration auf mentale Modelle und Eigentumsgrenzen.
- Erläutern Sie, was die einzelnen Teile bewirken, wie sie den Benutzenden angezeigt werden und wo Änderungen vorgenommen werden können.
- Behalten Sie Build-Tools, Dateipfade, Protokollaufrufe und Code-Verträge in den verknüpften technischen Handbüchern oder Referenzen bei, nicht in der allgemeinen Übersicht.
- Verwenden Sie ein kleines Diagramm, wenn es das Verständnis verbessert.
- Beibehalten nützlicher vorhandener Diagramme beim Vereinfachen einer Seite; Vereinfachen der Beschriftungen, anstatt die visuelle Erklärung zu entfernen.
- Link zu Tutorials, Anleitungen und Referenzen.

### Anleitung

Hilft einem informierten Benutzer, eine Aufgabe auszuführen.

- Beginnen Sie mit dem gewünschten Ergebnis.
- Nur für die Aufgabe spezifische Voraussetzungen einbeziehen.
- Einen empfohlenen Pfad bevorzugen.
- Link zur Referenz für vollständige Felder.

Beispiele: Erstellen einer neuen Aktion, Anpassen eines Widgets, Einbringen eines EDS-Projekts, Bereitstellen und Testen.

### Referenz

Stellt sachliche Informationen bereit, die Benutzende während der Arbeit konsultieren.

- Organisieren nach Produkt- oder Code-Oberfläche.
- Definieren Sie jedes Feld, jeden Vertrag, jeden Befehl, jedes Limit und jeden Status präzise.
- Vermeiden Sie Tutorial-Erzählungen und wiederholte Beispiele.

### Fehlerbehebung

Beginnt mit einem beobachtbaren Symptom.

- Beschreiben Sie wahrscheinliche Ursachen.
- Geben Sie sichere Diagnoseschritte.
- Vermeiden Sie es, Benutzer aufzufordern, Anmeldeinformationen oder vertrauliche Protokolle anzuzeigen.

## Kanonische Terminologie

- **Adobe LLM-Apps** - Vollständiger Produktname bei der ersten Erwähnung.
- **LLM-App** - eine vom Produkt verwaltete App.
- **Playground** - die von Adobe gehostete Option: **Versuchen Sie es auf Playground** auf der Begrüßungsseite oder **Erstellen Sie eine Playground-App** im App-Menü. Adobe erstellt und hostet die GitHub-Repositorys, generiert Aktionen auf der Website, prüft sie und stellt sie im Staging bereit. Zuvor „LLM Apps Managed Infrastructure“ (**Lassen Sie uns diese behandeln**); verwenden Sie nicht die alten Begriffe. Verwenden Sie die eigene Beschreibung der Benutzeroberfläche (Sandbox-Umgebung; Migration noch nicht verfügbar) und stellen Sie keine anderen Ansprüche auf Produktionsberechtigung.
- **LLM-App erstellen** — Begrüßungsseiteneintrag für eine App mit eigenen Repositorys, die zu Cloud Manager hinzugefügt wurden (Assistent: Einrichtung der Aktionsinfrastruktur → Einrichtung der Widget-Infrastruktur → App-Details). Es ist nicht erforderlich, Aktionen manuell zu schreiben. Der Standardpfad beginnt mit zwei leeren Repositorys, die von der Plattform initialisiert werden. Kompatible vorhandene Projekte sind optional.
- **Repository-Zugriff** — Einstellungen > Allgemeiner Abschnitt, in den Playground-Apps GitHub-Mitarbeiter einladen (Kann bearbeiten/Kann anzeigen, bis zu 10).
- **Aktionen automatisch erstellen** — empfohlene Auswahl zur Aktionserstellung auf der App-Seite einer App mit eigenen Repositorys.
- **Meine Aktionen erstellen** — Schaltfläche, mit der die Erstellung einer Website-basierten Aktion gestartet wird.
- **Aktion** - Funktion wird für die LLM-Plattform verfügbar gemacht.
- **Aktionsmetadaten** - Name, Beschreibung, Schema, Anmerkungen, Sichtbarkeit und Widget-Konfiguration, die von LLM-Apps gespeichert werden.
- **Sichtbarkeit** - Ein-/Ausschalter der App-Seite. Sie steuert, ob die nächste Bereitstellung die Aktion enthält. Der Aktionseditor hat keinen separaten aktivierten Schalter. Seine Modell- und Widget-Belichtungseinstellungen dienen einem anderen Zweck.
- **Aktionshandler** — Server-seitige Funktion im Handler-Repository.
- **Code-Kennung** - Unveränderliche Aktionskennung, die in MCP-Aufrufen verwendet wird und sich vom Anzeigenamen unterscheidet. Die generierten Handler- und Blockordnernamen verwenden ein Formular mit Bindestrichen. Die Laufzeit löst auch Unterstriche in der Kennung in Bindestriche in Handlerpfaden auf.
- **Handler-Repository** - Repository mit Handlern und Tests, das beim Einrichten der **Aktionsinfrastruktur** beim Verbinden Ihrer eigenen Repositorys ausgewählt wurde.
- **EDS-Repository** — Repository mit Widget-Blöcken und Inhalten.
- **Widget** - Visuelle Antwort, die in der LLM-Plattform gerendert wird.
- **`structuredContent`** - Strukturierte Aktionsergebnisdaten, die vom Widget verwendet werden. Beschreiben Sie sie nicht als privat, nicht modell-sichtbar oder ohne Token. Sie ist Teil des MCP-Ergebnisses, das an den Host übermittelt wird.
- **MCP-Server-URL** — bereitgestellter Endpunkt, der bei einer LLM-Plattform registriert ist.
- **ChatGPT-Plug-in** - die aus einer MCP-Server-URL erstellte ChatGPT-Integration.
- **Staging** und **Produktion** — Bereitstellungsumgebungen.

Wechseln Sie nicht in einem Prosa mit Benutzerzugriff zwischen „tool“ und „action“, es sei denn, Sie erklären ein MCP-Protokolldetail.

Das Produkt ist plattformunabhängig: Der MCP-Server funktioniert mit jeder unterstützten LLM-Plattform, nicht nur mit ChatGPT. Verwenden Sie „eine unterstützte LLM-Plattform wie ChatGPT“ (oder Ähnliches) für allgemeine oder anschauliche Behauptungen. Benennen Sie ChatGPT nur in Inhalten, die heute wirklich ChatGPT-spezifisch sind - dem Test-in-ChatGPT-Handbuch, seinen direkten Querlinks und ChatGPT-spezifischen Referenz- oder Fehlerbehebungsinhalten.

## Empfohlene Lesersequenz

1. Überblick.
2. Erstellen einer App: eine Playground-App (Aktionen, die automatisch generiert und für die Staging-Umgebung bereitgestellt werden) oder eine App mit eigenen Repositorys.
3. Starten Sie für eine App mit Ihren eigenen Repositorys die Website-basierte Aktionserstellung von der App-Seite aus. Überprüfen Sie die generierten Aktionen.
4. Staging- und Testbereitstellung in einer unterstützten LLM-Plattform.
5. Generierte Handler und Widgets anpassen.
6. Stellen Sie die angepasste App für die Produktion bereit.

Das Erstellen einer neuen Aktion und das Einbringen eines EDS-Projekts sind erweiterte Verzweigungen und nicht die standardmäßige Erstausführungs-Journey.

Das BYO EDS-Handbuch ist derzeit mit `hidefromtoc: true` im Inhaltsverzeichnis ausgeblendet.
Behalten Sie diesen Status bei, es sei denn, der Benutzer fragt nach der Wiederherstellung des Navigationseintrags.
