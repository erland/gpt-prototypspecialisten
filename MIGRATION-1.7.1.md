# Migration till GPT Byggaren 1.7.1

Källa: v1.3.0, commit 54b2e68. Föreslagen projektversion 1.4.0.

- Inventering: befintlig modulär arkitektur och sex skillkällor bevaras; äldre instruktion är historiskt jämförelseunderlag.
- Modell: Claude Plugin och start-skill tillagda; Custom GPT fortsatt inaktiv.
- Motor: originalmotor 1.7.1 självtestad och installerad; tidigare vendorerad 1.6.21 ersatt i aktiva bygganrop. Domänvaliderare bevarade. Ingen separat Engine ZIP eftersom inga projektspecifika runtime-skript deklarerats.
- Distributioner: sex runtime-ZIP samt projekt-ZIP, manifest och SHA-256.
- Hygien: README, PROJECT, STATUS, plan, runtime-bedömning, parity och CI uppdaterade. Historiska beslut bevaras i historik och Git.
- Slutkontroll: lokala deterministiska tester, struktur/parity och checksumma. Praktisk host-acceptans och remote CI återstår.

Skillresurser deklareras explicit per skill; befintliga policyfiler är gemensam referenskälla och inkluderas i Claude Projects Knowledge. Den ursprungliga knowledge-katalogen innehöll endast en platshållare. Lokala bygg- och testscripts är inte runtimeverktyg.

Lint: 0 fel, två icke-blockerande GP122-varningar för policyfilnamn i Knowledge. Avsiktligt: Claude Projects behöver policyreferenserna; kärnregler finns i canonical core.
