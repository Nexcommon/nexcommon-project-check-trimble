# Nexcommon Project Check – Estensione Trimble Connect

Pannello di Nexcommon Project Check dentro un progetto Trimble Connect: si sceglie la cartella
del progetto indicata dal cliente, i livelli di verifica e coordinamento della UNI 11337-5
(LV1, LV2, LC1, LC2, LC3) e la matrice delle interferenze; Project Check controlla i file
direttamente da Trimble, senza caricarli, e riporta in Trimble rapporti, registro Excel e BCF.

È un prodotto separato da «Nexcommon Report» (estensione per gli ispettori, repository
`nexcommon-trimble-extension`): nessun collegamento fra i due.

Istruzioni di pubblicazione e installazione: [LEGGIMI.md](LEGGIMI.md).

## Regole di lavoro

- Il codice vive solo in questo repository (`C:\dev\nexcommon-project-check-trimble`).
- Ogni modifica si salva con un commit, con un messaggio che dice cosa cambia.
- I documenti (relazioni, verbali, presentazioni) stanno in
  `C:\Users\User\OneDrive - Nexcommon S.r.l\NEXCOMMON SRL`, non qui.
- Chiavi, password e file `.env` non entrano nel repository. La chiave pubblicabile di
  Supabase in `index.html` è pubblica per definizione (come nella piattaforma).
