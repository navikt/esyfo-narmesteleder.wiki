Nye dialoger og endringer på dialoger kan oppdages enten gjennom abonnement på Altinn-eventer (anbefalt av Altinn) eller ved å polle Altinn sitt [Dialogporten-API](https://docs.altinn.studio/nb/dialogporten/reference/openapi/). Altinn-eventer som stammer fra [Dialogporten](https://docs.altinn.studio/dialogporten/) vil inneholde dialog-ID-en under feltet `resourceinstance`. Se [Abonnement på Altinn-eventer](https://github.com/navikt/sykepenger-im-lps-api/wiki/Abonnement-p%C3%A5-Altinn%E2%80%90eventer) for hvordan man kan sette opp abonnement på Altinn-eventer.

For å komme i gang med å søke etter og hente dialoger fra Dialogportens API-er, kan [Altinn sine brukerhåndbøker for Dialogporten](https://docs.altinn.studio/nb/dialogporten/user-guides/) være nyttige.

## Struktur på dialogen for nærmeste leder behov
Her er et eksempel på en typisk dialog (per 17.11.25), som inneholder lenke til behovet om nærmeste leder for en sykmeldt:
```
{
  "id": "019a5e9e-92cd-75e3-b9c4-f4f86bc8f43a",
  "revision": "603a3120-e728-49c7-a027-0e437eef2ab3",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_syfo_oppgi-narmesteleder",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:311315293",
  "externalReference": "13a044af-3927-426a-b799-24a386bec203",
  "createdAt": "2025-11-07T14:00:41.9334230Z",
  "updatedAt": "2025-11-13T12:57:17.5974220Z",
  "contentUpdatedAt": "2025-11-13T12:57:17.5974220Z",
  "status": "Completed",
  "systemLabel": "Default",
  "isApiOnly": false,
  "hasUnopenedContent": false,
  "content": {
    "title": {
      "value": [
        {
          "value": "REN FORFADER er sykmeldt og har behov for å bli tildelt nærmeste leder",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    },
    "summary": {
      "value": [
        {
          "value": "Vennligst tildel nærmeste leder for REN FORFADER",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    }
  },
  "dialogToken": "eyJhbGciO****",
  "fromServiceOwnerTransmissionsCount": 0,
  "fromPartyTransmissionsCount": 0,
  "attachments": [
    {
      "id": "019a5e9e-92cd-75e3-b9c9-b26aef2cf564",
      "displayName": [
        {
          "value": "Endpoint for LinemanagerRequirement request",
          "languageCode": "en"
        }
      ],
      "urls": [
        {
          "id": "019a5e9e-92cd-75e3-b9e4-c8d6329120b2",
          "url": "https://esyfo-narmesteleder.ekstern.dev.nav.no/api/v1/linemanager/requirement/13a044af-3927-426a-b799-24a386bec203",
          "mediaType": "application/json",
          "consumerType": "Api"
        }
      ]
    },
    {
      "id": "019a5e9e-92cd-75e3-b9e9-315b31572c98",
      "displayName": [
        {
          "value": "Naviger til nærmeste leder skjema",
          "languageCode": "nb"
        }
      ],
      "urls": [
        {
          "id": "019a5e9e-92cd-75e3-b9f7-de2369aedf7a",
          "url": "https://www.ekstern.dev.nav.no/arbeidsgiver/ansatte/narmesteleder/13a044af-3927-426a-b799-24a386bec203",
          "mediaType": "text/html",
          "consumerType": "Gui"
        }
      ]
    }
  ],
  "seenSinceLastUpdate": [
    {
      "id": "019a924f-4f15-751a-bab6-1f035df279ba",
      "seenAt": "2025-11-17T14:54:22.4857324Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:2973c522-49e4-4a6b-92d6-71f3e5ec00f5"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ],
  "seenSinceLastContentUpdate": [
    {
      "id": "019a924f-4f15-751a-bab6-1f035df279ba",
      "seenAt": "2025-11-17T14:54:22.4857324Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:2973c522-49e4-4a6b-92d6-71f3e5ec00f5"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ],
  "endUserContext": {
    "revision": "f137c50f-6aa1-465d-b4d5-d09bad3e76c6",
    "systemLabels": [
      "Default"
    ]
  }
}
```
