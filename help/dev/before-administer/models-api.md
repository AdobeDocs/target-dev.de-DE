---
title: Übersicht über die Adobe Models-API
description: Übersicht über die Models-API, mit der Benutzer verhindern können, dass Funktionen in Modelle für maschinelles Lernen aufgenommen werden.
exl-id: e34b9b03-670b-4f7c-a94e-0c3cb711d8e4
feature: APIs/SDKs, Recommendations, Administration & Configuration
TQID: 'https://experienceleague.adobe.com/1Q28459Ct9BcEynSmD6oBPnGaEY2Hgnp9frKhWB4M-Q'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: a19e8738-9679-599a-b83b-5f2f15f8e4d6
    internal-label: APIs/SDKs
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5d119ccf18b09b3ba864a69642458597f65c754f
workflow-type: tm+mt
source-wordcount: '1321'
ht-degree: 2%
---
# Übersicht über die Models-API

Die Models-API, auch als Blockierungsliste-API bezeichnet, ermöglicht es Benutzenden, die Liste der Funktionen anzuzeigen und zu verwalten, die in Modellen für maschinelles Lernen für [!UICONTROL Automated Personalization] (AP)- und [!DNL Auto-Target] (AT)-Aktivitäten verwendet werden. Wenn ein(e) Benutzende(r) eine Funktion von der Verwendung durch die Modelle für AP- oder AT-Aktivitäten ausschließen möchte, kann er/sie die Models-API verwenden, um diese Funktion der &quot;Blockierungsliste&quot; hinzuzufügen.

Eine **[!UICONTROL Blockierungsliste]** definiert die Reihe von Funktionen, die von [!DNL Adobe Target] aus seinen Modellen für maschinelles Lernen ausgeschlossen werden. Weitere Informationen zu den Funktionen finden Sie unter [Von [!DNL Target] Algorithmen für maschinelles Lernen verwendete Daten](https://experienceleague.adobe.com/docs/target/using/activities/automated-personalization/ap-data.html?lang=de).

Blockierungslisten können pro Aktivität (Aktivitätsebene) oder für alle Aktivitäten innerhalb eines [!DNL Target]-Kontos (globale Ebene) definiert werden.

<!-- To get started with the Models API in order to create and manage your blocklist, download the Postman Collection [here](https://git.corp.adobe.com/target/ml-configuration-management-service/tree/nextRelease/rest_api_library). Note this is an Adobe internal link. Need to publish this publicly if want to share with customers. -->

## Models-API-Spezifikation

Die Spezifikation der Models-API [hier](../administer/models-api/models-api-overview.md) anzeigen.

## Voraussetzungen

Um die Models-API verwenden zu können, müssen Sie die Authentifizierung mithilfe der [Adobe Developer Console](https://developer.adobe.com/console/home) konfigurieren, genau wie bei der [Target Admin-API](../administer/admin-api/admin-api-overview-new.md). Weitere Informationen finden Sie unter [Konfigurieren der Authentifizierung](../before-administer/configure-authentication.md).

## Richtlinien zur Verwendung der Models-API

Verwalten von Blockierungslisten

[**Schritt 1:**](#step1) Liste der Funktionen für eine Aktivität anzeigen

[**Schritt 2:**](#step2) Überprüfen Sie die Blockierungsliste der Aktivität

[**Schritt 3:**](#step3) Funktionen zur Blockierungsliste der Aktivität hinzufügen

[**Schritt 4:**](#step4) (Optional) Entsperren

[**Schritt 5:**](#step5) (Optional) Globale Blockierungsliste verwalten


## Schritt 1: Anzeigen einer Liste der Funktionen einer Aktivität {#step1}

Bevor Sie eine Funktion bearbeiten, zeigen Sie die Liste der Funktionen an, die derzeit in den Modellen für diese Aktivität enthalten sind.

>[!BEGINTABS]

>[!TAB Anfrage]

```json {line-numbers="true"}
GET https://mc.adobe.io/<tenant>/target/models/features/<campaignId>
```

>[!TAB Antwort]

```json {line-numbers="true"}
{
    "features": [
        {
            "externalName": "Visitor Profile - Total Visits to Activity",
            "internalName": "SES_PREVIOUS_VISIT_COUNT",
            "type": "CONTINUOUS"
        },
        {
            "externalName": "Visitor Profile - Total Visits",
            "internalName": "SES_TOTAL_SESSIONS",
            "type": "CONTINUOUS"
        },
        {
            "externalName": "Visitor Profile - Pages Seen Before Activity",
            "internalName": "SES_PREVIOUS_VISIT_COUNT",
            "type": "CONTINUOUS"
        },
        {
            "externalName": "Visitor Profile - Activity Lifetime Time on Site",
            "internalName": "SES_TOTAL_TIME",
            "type": "CONTINUOUS"
        }
    ],
    "reportParameters": {
        "clientCode": <tenant>,
        "campaignId": <campaignId>
    }
}
```

>[!ENDTABS]

<!-- JUDY: Update codeblock above once you have the complete Response. -->

In dem hier gezeigten Beispiel prüft der Benutzer, ob die Liste der Funktionen vorhanden ist, die im Modell für die Aktivität verwendet werden, deren Aktivitäts-ID 260840 ist.

![Schritt 1](assets/models-api-step-1.png)

>[!NOTE]
>
>Um die Aktivitäts-ID Ihrer Aktivität zu finden, navigieren Sie in der Benutzeroberfläche von [!DNL Target] zur Aktivitätenliste. Klicken Sie auf die gewünschte Aktivität. Die Aktivitäts-ID wird im Hauptteil der resultierenden Aktivitätenübersichtsseite sowie am Ende der URL für diese Seite angezeigt.

**[!UICONTROL externalName]** ist ein benutzerfreundlicher Name für eine Funktion. Er wird von [!DNL Target] erstellt und es ist möglich, dass sich dieser Wert im Laufe der Zeit ändert. Benutzerinnen und Benutzer können diese benutzerfreundlichen Namen im [Personalization Insights-Bericht](https://experienceleague.adobe.com/docs/target/using/reports/insights/personalization-insights-reports.html?lang=de) anzeigen.

**[!UICONTROL internalName]** ist die tatsächliche Kennung der Funktion. Sie wird auch von [!DNL Target] erstellt, kann jedoch nicht geändert werden. Dies ist der Wert, auf den Sie verweisen müssen, um die Funktion(en) zu identifizieren, die Sie ändern möchten.

Damit die Funktionsliste mit Werten gefüllt werden kann (d. h. damit sie nicht null ist), muss eine Aktivität sein:

1. Muss Status = Live haben oder zuvor aktiviert worden sein
1. muss lange genug gedauert haben, damit eine Kampagnenaktivität möglich war, sodass das Modell mit Daten ausgeführt werden konnte.

## Schritt 2: Überprüfen Sie die Blockierungsliste der Aktivität {#step2}

Zeigen Sie als Nächstes die Blockierungsliste an. Mit anderen Worten: Überprüfen Sie, welche Funktionen (sofern vorhanden) derzeit von der Aufnahme in die Modelle für diese Aktivität blockiert sind.

>[!ERROR]
>
>Beachten Sie, dass bei `/blockList/` in der Anfrage zwischen Groß- und Kleinschreibung unterschieden wird.

>[!BEGINTABS]

>[!TAB Anfrage]

```json {line-numbers="true"}
GET https://mc.adobe.io/<tenant>/target/models/features/blockList/<campaignId>
```

>[!TAB Antwort]

```json {line-numbers="true"}

```

>[!ENDTABS]

In dem hier gezeigten Beispiel prüft der Benutzer die Liste der blockierten Funktionen für die Aktivität, deren Aktivitäts-ID 260840 ist. Die Ergebnisse sind leer, was bedeutet, dass diese Aktivität derzeit keine auf die Blockierungsliste gesetzt Funktionen aufweist.

![Schritt 2](assets/models-api-step-2.png)

>[!NOTE]
>
>Wenn Sie die vollständige Blockierungsliste zum ersten Mal überprüfen, bevor Sie Funktionen hinzufügen, werden möglicherweise leere Ergebnisse wie diese angezeigt. Nachdem Sie jedoch Funktionen zu einer Blockierungsliste hinzugefügt (und anschließend entfernt) haben, werden möglicherweise etwas andere Ergebnisse angezeigt, bei denen ein leeres Array auf die Blockierungsliste gesetzt Funktionen zurückgegeben wird. Lesen Sie weiter, um ein Beispiel dafür in [Schritt 4](#step4) zu sehen.

## Schritt 3: Funktionen zur Blockierungsliste der Aktivität hinzufügen {#step3}

Um der Blockierungsliste Funktionen hinzuzufügen, ändern Sie die Anfrage von GET in PUT und ändern Sie den Hauptteil der Anfrage, um `blockedFeatureSources` oder `blockedFeatures` wie gewünscht anzugeben.

* Der Hauptteil der Anfrage erfordert entweder `blockedFeatures` oder `blockedFeatureSources`. Beide können enthalten sein.
* `blockedFeatures` mit Werten befüllen, die von `internalName` identifiziert wurden. Siehe [Schritt 1](#step1).
* Befüllen Sie `blockedFeatureSources` mit Werten aus der folgenden Tabelle.

Beachten Sie, dass `blockedFeatureSources` angibt, woher eine Funktion kam. Zur Blockierungsauflistung dienen sie als Gruppen oder Kategorien von Funktionen, mit denen Benutzende ganze Funktionssätze gleichzeitig blockieren können. Die Werte von `blockedFeatureSources` stimmen mit den ersten Zeichen der Kennung einer Funktion (`blockedFeatures` oder `internalName` Werte) überein; daher können sie auch als „Funktions-Präfixe“ betrachtet werden.

### Tabelle mit `blockedFeatureSources` Werten {#table}

| Präfix | Beschreibung |
| --- | --- |
| KASTEN | Parameter „mbox“ |
| URL | Custom - URL Parameter |
| UMSCHLIESSEN | Umgebung |
| SE | Besucherprofil |
| GEO | Geografie - Standort |
| PRO | Benutzerdefiniert - Profil |
| SEG | Benutzerdefiniert - Berichterstellungssegment |
| AAM | Benutzerdefiniert - Experience Cloud-Segment |
| PÖBEL | Mobile |
| CRS | Benutzerdefiniert - Kundenattribute |
| UPA | Benutzerdefiniert - RT-CDP-Profilattribut |
| IAC | Besucherinteressenbereiche |

>[!BEGINTABS]

>[!TAB Anfrage]

```json {line-numbers="true"}
PUT https://mc.adobe.io/<tenant>/target/models/features/blockList/<campaignId>

{
    "blockedFeatureSources": ["AAM"],
    "blockedFeatures": ["SES_PREVIOUS_VISIT_COUNT", "SES_TOTAL_SESSIONS"]
}
```

>[!TAB Antwort]

```json {line-numbers="true"}
{
    "blockedFeatures": [
            "SES_PREVIOUS_VISIT_COUNT",
            "SES_TOTAL_SESSIONS"
        ],
    "blockedFeatureSources": [
            "AAM"
        ]
}
```

>[!ENDTABS]

In diesem Beispiel blockiert der Benutzer zwei Funktionen, `SES_PREVIOUS_VISIT_COUNT` und `SES_TOTAL_SESSIONS`, die er zuvor identifiziert hat, indem er die vollständige Liste der Funktionen für die Aktivität abgefragt hat, deren Aktivitäts-ID 260480 ist, wie in [Schritt 1](#step1) beschrieben. Sie blockieren auch alle Funktionen aus Experience Cloud-Segmenten. Dies wird erreicht, indem Funktionen mit dem Präfix &quot;AAM&quot; blockiert werden, wie in der [Tabelle](#table) oben beschrieben.

![Schritt 3](assets/models-api-step-3.png)

Beachten Sie, dass Sie nach der Blockierungsauflistung einer Funktion die aktualisierte Datei überprüfen sollten, indem Sie [Schritt 2](#step2) erneut ausführen (Blockierungsliste abrufen). Überprüfen Sie, ob die Ergebnisse erwartungsgemäß angezeigt werden (stellen Sie sicher, dass die Ergebnisse die Funktionen enthalten, die von der neuesten PUT-Anfrage hinzugefügt wurden).

## Schritt 4: (Optional) Entsperren {#step4}

Um die Blockierung aller Funktionen aufzuheben, löschen Sie die Werte von `blockedFeatureSources` oder `blockedFeatures`.

>[!BEGINTABS]

>[!TAB Anfrage]

```json {line-numbers="true"}
PUT https://mc.adobe.io/<tenant>/target/models/features/blockList/<campaignId>

{
    "blockedFeatureSources": [],
    "blockedFeatures": []
}
```

>[!TAB Antwort]

```json {line-numbers="true"}
{
    "blockedFeatures": [],
    "blockedFeatureSources": []
}
```

>[!ENDTABS]

Im hier gezeigten Beispiel löscht der Benutzer seine Blockierungsliste für die Aktivität, deren Aktivitäts-ID 260840 ist. Beachten Sie, dass die Antwort leere Arrays für blockierte Funktionen und ihre Quellen -`blockedFeatureSources` bzw. `blockedFeatures` - bestätigt.

![Schritt 4](assets/models-api-step-4.png)

Wie immer wird empfohlen, nach der Änderung der Blockierungsliste [Schritt 2](#step2) erneut durchzuführen (rufen Sie die Blockierungsliste ab, um zu überprüfen, ob die Liste Funktionen wie erwartet enthält). In dem hier gezeigten Beispiel verifiziert der Benutzer, dass seine -Blockierungsliste jetzt leer ist.

![Schritt 4b](assets/models-api-step-4b.png)

Frage: Wie kann ich einige, aber nicht alle einer Blockierungsliste löschen?

Antwort: Um eine einzelne Teilmenge auf die Blockierungsliste gesetzt Funktionen aus einer Multi-Feature-Blockierungsliste zu entfernen, können Benutzende einfach die aktualisierte Liste der Funktionen senden, die sie in [der Funktionsanfrage](#step3) blockieren möchten, anstatt die gesamte Blockierungsliste zu löschen und die gewünschten Funktionen erneut hinzuzufügen. Mit anderen Worten: Senden Sie die aktualisierte Funktionsliste (wie in [Schritt 3](#step3) gezeigt). Achten Sie darauf, die Funktionen, die Sie „löschen“ möchten, aus der Blockierungsliste auszuschließen.

## Schritt 5: (Optional) Verwalten der globalen Blockierungsliste {#step5}

Die obigen Beispiele bezogen sich alle auf eine einzige Aktivität. Sie können auch Funktionen für alle Aktivitäten auf einem bestimmten Client (Mandanten) blockieren, anstatt die Blockierungsliste für jede Aktivität einzeln angeben zu müssen. Verwenden Sie zum Ausführen einer globalen den Aufruf `/blockList/global` anstelle von `blockList/<campaignId>`.

>[!BEGINTABS]

>[!TAB Anfrage]

```json {line-numbers="true"}
PUT https://mc.adobe.io/<tenant>/target/models/features/blockList/global

{
    "blockedFeatureSources": ["AAM", "PRO", "ENV"],
    "blockedFeatures": ["AAM_FEATURE_1", "AAM_FEATURE_2"]
}
```

>[!TAB Antwort]

```json {line-numbers="true"}
{
    "blockedFeatures": [
        "AAM_FEATURE_1",
        "AAM_FEATURE_2"
    ],
    "blockedFeatureSources": [
        "AAM",
        "PRO",
        "ENV"
    ]
}
```

>[!ENDTABS]

In der obigen Beispielanfrage blockiert der Benutzer zwei Funktionen, &quot;AAM_FEATURE_1“ und &quot;AAM_FEATURE_2“, für alle Aktivitäten in seinem [!DNL Target]-Konto. Das bedeutet, dass &quot;AAM_FEATURE_1“ und &quot;AAM_FEATURE_2“ unabhängig von der Aktivität nicht in die Modelle für maschinelles Lernen für dieses Konto aufgenommen werden. Darüber hinaus blockiert der Benutzer global alle Funktionen, deren Präfix &quot;AAM&quot;, „PRO“ oder „ENV“ lautet.

Frage: Ist das obige Code-Beispiel nicht redundant?

Antwort: Ja. Es ist redundant, Funktionen zu blockieren, deren Werte mit &quot;AAM&quot; beginnen, während gleichzeitig alle Funktionen blockiert werden, deren Quelle &quot;AAM&quot; ist. Dadurch werden alle Funktionen, die aus AAM (Experience Cloud-Segmente) bezogen werden, blockiert. Wenn das Ziel daher darin besteht, alle Funktionen aus Experience Cloud-Segmenten zu blockieren, ist es im obigen Beispiel nicht erforderlich, bestimmte Funktionen einzeln anzugeben, die mit &quot;AAM&quot; beginnen.

Letzter Schritt: Unabhängig davon, ob auf Aktivitäts- oder globaler Ebene, wird empfohlen, dass Sie Ihre Blockierungsliste nach der Änderung überprüfen, um sicherzustellen, dass sie die erwarteten Werte enthält. Ändern Sie dazu `PUT` in eine `GET`.

Die folgende Beispielantwort zeigt, dass [!DNL Target] zwei einzelne Funktionen blockiert, plus alle Funktionen, die von &quot;AAM&quot;, „PRO“ und „ENV“ bezogen werden.

![Schritt 5](assets/models-api-step-5.png)
