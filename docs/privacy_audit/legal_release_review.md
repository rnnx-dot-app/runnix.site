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
