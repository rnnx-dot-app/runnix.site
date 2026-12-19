# Revisione documenti Runnix

Esito PARTIAL. Documenti predisposti sul ramo privacy-terms-review. Nessun deploy.

## Fonti e perimetro
La privacy deriva dalla copia HTML condivisa nella conversazione, non dall’ultima versione non condivisa del Mac. I Termini derivano dal documento esteso proposto. Confrontare con le modifiche locali prima di integrare.

## OpenAI
Gli screenshot mostrano condivisione feedback, valutazioni e input/output disabilitata nell’organizzazione esaminata. Registrazione API abilitata per chiamata. Confermare che la chiave di produzione appartenga a questa organizzazione/progetto. Il report locale riferisce store=false imposto dal transport e test mockati 18/18 e 1/1. Nessuna prova sulla build distribuita. I log antiabuso possono persistere fino a 30 giorni salvo eccezioni. Nessuna garanzia ZDR. Fonte https://developers.openai.com/api/docs/guides/your-data

## Prima del rilascio
Confermare titolarità effettiva Oakline, recapiti, età minima contrattuale e controlli app. Verificare flussi di consenso e revoca in produzione, usi interni dei dati per valutazione o training, fornitori, DPA, paesi e garanzie di trasferimento. Completare tempi o criteri concreti di conservazione per categoria, inclusi acquisti, chat, log e backup. Verificare cookie, SDK, cancellazione e flussi di acquisto. L’eventuale conservazione dei riferimenti di acquisto richiede finalità e tempi giustificati. Confermare condizioni di recesso, garanzia e modalità di accettazione con un professionista privacy/consumer.

## Verifiche statiche
Nessun ID duplicato o collegamento interno mancante nelle copie preparate. Verifica visiva e pubblicazione non eseguite. Nessuna modifica ad app o Firebase. Non integrare nel ramo di pubblicazione prima di aver risolto le informazioni sostanziali mancanti.

## Decisioni del founder
Ammesso l’obiettivo di accesso anche ai minori con supervisione quando appropriata. Età minima, flusso di verifica, consenso genitoriale e capacità contrattuale restano da definire per paese e funzione. Non abilitare l’accesso prima dei controlli. OpenAI under-18 guidance richiede ZDR prima di trattare dati personali di minori sotto 13 anni o sotto l’età applicabile del consenso digitale. ZDR non verificato. https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance
Il founder conferma che l’organizzazione OpenAI esaminata è quella di produzione. Scelta attuale di non addestrare modelli generali con dati personali degli utenti. Verificare anche pipeline interne e condizioni dei fornitori. Eventuali cambiamenti richiedono valutazione preventiva, informativa e consenso ove necessario.

## Soglia approvata dal founder
Età minima 14 anni. Utenti 14–17 con coinvolgimento e supervisione genitoriale. Soglia contrattuale e procedure vanno verificate per ciascun mercato. La scelta non dimostra l’esistenza dei controlli nell’app. Prima di attivare l’accesso verificare age assurance proporzionata, autorizzazione/rappresentanza, acquisti e consenso ai dati salute, informative comprensibili e protezioni IA per minorenni. Bloccare gli under 14 nel prodotto. Non dichiarare implementato un percorso non verificato. Nessun deploy.
