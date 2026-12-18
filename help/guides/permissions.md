---
title: Berechtigungen zum Erstellen und Verwalten von Apps
description: Erfahren Sie, welche Cloud Manager-, Admin Console- und AEM-Berechtigungen Sie zum Erstellen und Ändern einer Adobe LLM-App benötigen und wie eine App sie von ihrer AEM-Umgebung erbt.
source-git-commit: 8c5a0bafe724eba654d9104877c949ad9263904e
workflow-type: tm+mt
source-wordcount: '875'
ht-degree: 0%
---

# Berechtigungen zum Erstellen und Verwalten von Apps {#permissions}

>[!IMPORTANT]
>
>LLM-Apps stehen allen AEM Sites Cloud Service-Kunden zur Entwicklung und Verwaltung eigener Apps zur Verfügung. Sobald die Messung beginnt, wird jeder App-Aufruf für die AEM Sites-Inhaltsanfragen des Kunden gezählt. Adobe gibt die Pipettierungsrate und das Startdatum vor dem Inkrafttreten der Pipettierung an.

**In diesem Handbuch:** Erfahren Sie, welche Berechtigungen Sie zum Erstellen und Ändern einer App benötigen, wie Sie sie erhalten und wie Sie eine ältere App mit einer AEM-Umgebung verknüpfen.

Jede App mit eigenen Repositorys ist mit einem AEM-Programm und einer AEM-Umgebung verknüpft. [!DNL LLM Apps] hat keine eigenen Benutzerrollen: Sie übernimmt, wer die App von diesem Programm und dieser Umgebung sowie von Ihrer Adobe-Organisation in der Admin Console verwalten kann.

Sie wählen im letzten Schritt des Assistenten zum Erstellen einer App das Programm und die Umgebung unter **[!UICONTROL Wer kann diese App verwalten?]**. Siehe [App-Details eingeben](/help/guides/create-app.md#app-details). Durch das Verknüpfen der App ändert sich weder in Ihrem AEM-Programm noch in Ihrer Umgebung etwas. [!DNL LLM Apps] verwendet den Link nur, um zu entscheiden, wer die App verwalten kann.

![Erstellen Sie Ihre LLM-App — App-Details mit einem AEM-Programm und einer ausgewählten AEM-Umgebung (maskierte Namen) unter Wer kann diese App verwalten?, rot](/help/assets/guide-infrastructure/playground-app-details.png)

Das Programm und die Umgebung können nach der Erstellung der App nicht mehr geändert werden.

## Playground-Apps {#playground-apps}

Für Playground-Apps, die von Adobe gehostet werden, sind die folgenden Anforderungen nicht erforderlich. Sie wählen beim Erstellen weiterhin ein AEM-Programm und eine Umgebung aus und Sie können jede Umgebung auswählen, auf die Sie zugreifen können. Siehe [Playground-App erstellen](/help/guides/create-app.md#playground).

## Apps mit eigenen Repositorys {#own-repositories}

Um eine App zu erstellen oder **beliebige** Änderungen an einer bestehenden App vorzunehmen, benötigen Sie alle drei folgenden Schritte in der Adobe-Organisation, bei der Sie angemeldet sind. Zu den Änderungen gehören das Bearbeiten, Bereitstellen und Löschen der App sowie das Ändern ihrer Aktionen, Variablen, Mitarbeiter, Übermittlung oder des Codes. Administratoren in der Admin Console Ihres Unternehmens gewähren diesen Zugriff.

1. **AEM-Administratoren in der Umgebung der App.** Sie müssen im Produktprofil AEM-Administratoren unter **Benutzer** für die Autoren- oder Veröffentlichungsebene der für die App ausgewählten Umgebung aufgeführt sein und in [!DNL Cloud Manager] auf das Programm zugreifen können. Das Programm muss AEM Sites oder [!DNL Edge Delivery Services] enthalten. Eine Auflistung unter den **Administratoren** des Profils zählt nicht, ebenso wenig wie die Mitgliedschaft in einer anderen Umgebung desselben Programms.
1. **Die Entwicklerrolle** für ein beliebiges Produktprofil in Ihrer Organisation. Es muss kein [!DNL App Builder]-Profil sein. Es zählt nicht, ein Benutzer oder Administrator eines Produktprofils ohne die Rolle Entwickler zu sein.
1. **Eine aktive [!DNL App Builder]-Berechtigung** in Ihrer Organisation. Administratoren gewähren diese normalerweise, indem sie Sie als Benutzer zu einem [!DNL Adobe Developer App Builder]-Produktprofil hinzufügen.

### Zugriff erhalten {#grant-access}

Fragen Sie Ihren Administrator nach den fehlenden Anforderungen.

Nachdem Ihr Zugriff aktualisiert wurde, laden Sie [!DNL LLM Apps] neu. Änderungen an AEM-Berechtigungen werden möglicherweise nicht sofort wirksam. Wenn die App weiterhin schreibgeschützt ist, einige Minuten warten und erneut laden.

## Umgebung beim Erstellen einer App auswählen {#choose-environment}

Die Liste **[!UICONTROL AEM-Umgebung]** im Assistenten zum Erstellen einer App zeigt nur Umgebungen an, in denen alle drei Anforderungen erfüllt sind. Wenn keine Umgebung aufgeführt wird, meldet der Assistent, dass keine Umgebungen geeignet sind. Fragen Sie Ihre Admins nach dem fehlenden Zugriff und versuchen Sie es dann erneut.

Für eine App mit eigenen Repositorys ist das AEM-Programm das Programm Ihres Aktions-Repositorys. Sie kann im letzten Schritt nicht geändert werden.

## Schreibgeschützte Apps {#read-only}

Wenn Sie eine App öffnen können, aber eine Anforderung fehlt, ist die App schreibgeschützt. Auf der App-Seite wird das Tag **[!UICONTROL Schreibgeschützt]** angezeigt und Schaltflächen, die die App ändern, sind nicht verfügbar. Bewegen Sie den Mauszeiger über eine Schaltfläche oder fokussieren Sie sie, um den Grund dafür zu sehen.

Select verwendet das Tag **[!UICONTROL Schreibgeschützt]**, um **[!UICONTROL Zugriffsdetails]** zu öffnen. Es werden die fehlenden Anforderungen aufgelistet. Senden Sie die Liste an Ihren Administrator und laden Sie dann die Seite neu, nachdem Ihr Zugriff aktualisiert wurde.

Wenn **[!UICONTROL Wir konnten Ihren Zugriff nicht überprüfen.]** wird stattdessen angezeigt, bei der Zugriffsprüfung ist ein Fehler aufgetreten, nicht Ihre Berechtigungen. Aktualisieren Sie die Seite, um es erneut zu versuchen.

## Vorhandene App mit einer AEM-Umgebung verknüpfen {#link-existing-app}

Apps mit eigenen Repositorys, die vor dieser Anforderung erstellt wurden, sind möglicherweise nicht mit einer AEM-Umgebung verknüpft, und einige sind auch nicht mit einem Programm verknüpft. Niemand kann eine solche App bearbeiten, solange sie nicht verknüpft ist. In der App-Liste zeigen diese Apps **[!UICONTROL Umgebung erforderlich]** oder **[!UICONTROL Programm und Umgebung erforderlich]**. Wenn Sie eine App öffnen, zeigt die App-Seite **[!UICONTROL Diese App mit einer AEM-Umgebung verknüpfen]**.

Was Sie auswählen, hängt davon ab, was die App bereits hat:

- **Die App verfügt bereits über ein Programm:** Das **[!UICONTROL AEM-Programm]** wird angezeigt und kann nicht geändert werden. Select die **[!UICONTROL AEM-Umgebung]** und anschließend **[!UICONTROL Programm verknüpfen]**.
- **Die App verfügt weder über:** Wählen Sie das **[!UICONTROL AEM-Programm]**, dann die **[!UICONTROL AEM-Umgebung]**, und wählen Sie dann **[!UICONTROL App verknüpfen]**.

Es werden nur Umgebungen aufgelistet, in denen Sie die App verknüpfen können. Um eine App zu verknüpfen, benötigen Sie die Anforderungen 1 und 2 für die ausgewählte Umgebung. Sie benötigen keinen Zugriff auf [!DNL App Builder]. Wenn Sie nicht über die Rolle **Entwickler** verfügen, wird dies im Banner anstelle der Anzeige der Auswahl angezeigt.

Die Verknüpfung ändert nichts an Ihrem AEM-Programm oder Ihrer Umgebung. Nachdem der Link gespeichert wurde, kann er nicht mehr geändert werden, und alle drei Anforderungen gelten für jede Änderung an der App.
