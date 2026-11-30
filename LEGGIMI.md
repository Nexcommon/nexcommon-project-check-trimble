# Estensione Trimble Connect – Nexcommon Project Check

Aggiunge in Trimble Connect (browser) la voce «Nexcommon Project Check» nel menu a sinistra del progetto.
Dal pannello:

1. si entra con l'account di **Project Check** (la prima volta; poi il browser lo ricorda);
2. la **commessa** di Project Check è quella collegata al progetto Trimble aperto: alla prima apertura si crea
   (con il nome del progetto Trimble) o si collega una esistente; il collegamento vale per tutta l'organizzazione
   (serve il ruolo PM, verificatore o segreteria);
3. si sceglie la **cartella del progetto** indicata dal cliente (si controllano anche le sottocartelle); anche la
   cartella si ricorda nel collegamento;
4. si vede che cosa contiene: modelli IFC, pGI, elenco elaborati, elaborati, computi, file non letti;
5. si sceglie che cosa controllare:
   - **coordinamento BIM per livelli** della UNI 11337-5: LV1, LV2, LC1, LC2, LC3 (LC3 solo se nella cartella ci sono anche gli elaborati);
   - oppure la **verifica di coerenza completa** di Project Check;
   - la **matrice delle interferenze**: quella del pGI della cartella, oppure le coppie scelte nella griglia
     (diagonale = dentro lo stesso modello, LC1; fuori diagonale = fra modelli, LC2), la tolleranza e la soglia
     dei tubi e canali contro le strutture;
6. Project Check legge i file **direttamente da Trimble** (non si caricano), chiede di **confermare la lettura**
   (disciplina e fase dei modelli) e fa il controllo;
7. gli esiti — rapporto di coordinamento BIM, rapporto di clash detection (PDF navigabile), registro Excel delle
   interferenze, BCF, documento di controllo — si aprono da Project Check e, con un pulsante, si caricano nella
   sottocartella «Nexcommon Project Check <data ora>» della cartella controllata. I BCF «_trimble.bcf» si importano
   da **Topics › Importa BCF**.

È un prodotto separato da «Nexcommon Report»: non ha collegamenti con Nexcommon Verify.

## Come funziona dietro

- L'autorizzazione Trimble dell'utente (chiesta da Trimble Connect la prima volta) va solo alla funzione
  `trimble-avvia` di Project Check, per la durata della chiamata, e non si salva.
- `trimble-avvia` (repository `nexcommon-project-check`, `supabase/functions/trimble-avvia`) elenca la cartella,
  chiede a Trimble gli indirizzi temporanei di scaricamento dei file e li passa al motore insieme ai livelli e alla
  matrice; il motore scarica da Trimble, controlla e deposita i prodotti in Project Check.
- Il lavoro compare anche in Project Check, nella commessa, come «Trimble – <cartella>».

## 1. Pubblicazione (una volta sola)

1. **Motore e funzione** – nel repository `nexcommon-project-check`, ramo `trimble-coordinamento-bim`:
   pull request e merge (il motore si ripubblica su Railway); poi la funzione `trimble-avvia` va pubblicata su
   Supabase (progetto nexcommon-project-check), con «Verify JWT» attivo come `verifica-avvia`.
2. **Pagina dell'estensione con GitHub Pages** – su GitHub, nell'organizzazione Nexcommon, crea il repository
   pubblico **nexcommon-project-check-trimble** e pubblica questo repository (GitHub Desktop: «Publish repository»).
3. In **Settings → Pages**: Source «Deploy from a branch», branch **main**, cartella **/(root)** → Save.
4. Dopo un minuto l'indirizzo è `https://nexcommon.github.io/nexcommon-project-check-trimble/`.

## 2. Aggiunta a un progetto Trimble Connect (per ogni progetto)

Serve un **amministratore del progetto**.
1. Apri il progetto in Trimble Connect per browser.
2. **Impostazioni → Apps & Capabilities → «+ Add Custom»**.
3. In «Capability Manifest URL» incolla:
   `https://nexcommon.github.io/nexcommon-project-check-trimble/manifest.json`
4. **Add**, poi verifica che l'estensione sia attivata: nel menu a sinistra compare «Nexcommon Project Check».

## Note

- **A ogni nuova versione** aumentare il numero in `?v=` dell'indirizzo in `manifest.json` e la costante
  `VERSIONE` in `index.html`: il browser tiene una cache separata per la pagina aperta dentro Trimble. Nei progetti
  in cui l'estensione è già installata va rimossa e aggiunta di nuovo.
- Se cambiano gli indirizzi di Project Check o di Supabase si aggiornano solo le costanti in cima allo script
  di `index.html`.
- Gli indirizzi di scaricamento di Trimble scadono: se il motore ha già un altro controllo in coda, il nuovo
  potrebbe non riuscire a scaricare i file. In quel caso si rilancia quando il motore è libero.
- Limiti: 3.000 file per cartella; un controllo alla volta per commessa.

## Diario modifiche

| Versione | Data | Modifica |
|---|---|---|
| v3 | 30/11/2026 | La matrice delle interferenze, la tolleranza e la soglia valgono anche con la verifica completa (prima solo con i livelli). |
| v2 | 30/11/2026 | La commessa è collegata al progetto Trimble aperto e si ritrova da sola; alla prima apertura si crea o si collega. La cartella scelta si ricorda in Project Check per tutti. |
| v1 | 30/11/2026 | Prima versione: accesso a Project Check, commessa, cartella Trimble, inventario, livelli LV1/LV2/LC1/LC2/LC3 o verifica completa, matrice delle interferenze, conferma della lettura, esiti caricati in Trimble. |
