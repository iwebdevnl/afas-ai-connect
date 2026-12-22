---
description: Toon de openstaande debiteuren uit AFAS Profit
argument-hint: "[administratie]"
---
Roep eerst `get_started` aan om te authenticeren en de omgeving te kiezen.
Haal de openstaande debiteuren (openstaande posten) op via `read_operation`.
Welke GetConnector daarvoor bestaat verschilt per omgeving: zoek hem met
`search_endpoints`. Vat samen als tabel: klant, factuurnummer, bedrag,
vervaldatum, dagen open. Optioneel argument (administratie): $ARGUMENTS
