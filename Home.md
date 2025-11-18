# Kom i gang

Her finner du informasjon om Nav sitt API for registrering av nærmeste leder for en sykmeldt og teknisk informasjon om hvordan Lønns- og Personalsystemer (**LPS**), også kalt SluttbrukerSystem (**SBS**) kan koble seg til APIet.

APIet deler en sykmeldt ansatt sitt behov for å få angitt nærmesteleder med virksomheten, via en melding levert gjennom Dialogporten.
Den kan bli vist i Altinn innboksen til virksomheten, eller hentet via Dialogporten sitt API.

Dialogporten er et system levert av Altinn. Dokumentasjon på det finner man [her](https://docs.altinn.studio/nb/dialogporten/reference/openapi).

Flyten av API kall for å hente dialog-melding og deretter angi nærmesdteleder kan illustreres lik
<img alt="lps-request-diagram" src="https://github.com/navikt/esyfo-narmesteleder/blob/main/documentation/lps-request-diagram.png" />

Swagger-dokumentasjonen for nærmesteleder-API finner du [her](https://esyfo-narmesteleder.ekstern.dev.nav.no/swagger).



