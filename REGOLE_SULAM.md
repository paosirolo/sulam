# REGOLE_SULAM.md — Guida del progetto Sulàm

## 1. Come è fatto il progetto
- App web React + Vite, concentrata quasi interamente nel file `Sulam.jsx`.
- Avvio locale: `npm run dev`.
- Repository GitHub: `paosirolo/sulam` (ogni `git push` sul branch `main` avvia la pubblicazione automatica su Vercel tramite `vite build`).
- Dominio: `sulam.app` gestito su Cloudflare (DNS senza proxy verso Vercel; `www.sulam.app` rimanda a `sulam.app`; `sulam-web.vercel.app` resta attivo).
- Pagine / percorsi gestiti: `/` (home), `/canto/:id`, `/lista/:slug`, `/about`, `/install`, `/privacy`.
- Cache e uso offline: il browser memorizza i canti in locale (`localStorage` + Cache API) per permetterne la consultazione senza connessione (nel codice iniziale la scadenza è impostata a 90 minuti; verificare `CACHE_TTL_MS` in `Sulam.jsx` prima di modificarla).

## 2. Database Supabase e sicurezza
Tabelle principali:
- `sulam_canti`: `id`, `Title`, `Content` (testo in formato ChordPro), `Autori`, `Album`, `Anno`, `Tempo_Liturgico`, `Momento_Messa`, `Genere`, `link_ascolto`, `view_count`, `has_chords` (aggiornato automaticamente da un trigger), `note` (testo facoltativo per note editoriali o precisazioni sull'adattamento; supporta link Markdown `[testo](https://...)` e URL nudi `http`/`https`, grassetto `*testo*` / `**testo**` e corsivo `_testo_`; mostrato in un riquadro separato sotto il canto con classe `no-print`, quindi non compare in stampa e non viene caricato nella query della Home).
- `liste`: `slug`, `titolo` (o `title`), `sottotitolo` (o `subtitle`), `canti_ids`.
- `segnalazioni`: `canto_id`, `canto_titolo`, `messaggio`, `email_utente`.
- `richieste_canti`: `titolo`, `testo`, `autori`, `album`, `anno`, `link_ascolto`, `email_utente`, `note`.

Sicurezza (RLS) e chiavi:
- Gli utenti anonimi possono leggere `sulam_canti` e `liste`, inserire righe in `segnalazioni` e `richieste_canti`, e aggiornare solo `view_count` su `sulam_canti`.
- Le credenziali pubbliche stanno in `.env.local` (escluso da GitHub tramite `.gitignore`) e nelle variabili Vercel (`VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`).
- Non inserire MAI chiavi segrete o password nel codice pubblico, in `VITE_*`, su GitHub o in questo file. Eventuali strumenti locali di scrittura su Supabase devono vivere in `tools/` (esclusi da build Vercel e da GitHub).

Notifiche (in configurazione):
- Webhook Supabase su `segnalazioni` e `richieste_canti` verso Make.com -> Gmail.

## 3. Cosa supporta davvero `Sulam.jsx`
Quando generi o modifichi il campo `Content` di un canto, `Sulam.jsx` riconosce **solo**:
- Accordi tra parentesi quadre `[...]` (sia dentro le parole sia su righe di soli accordi).
- `{soc}` o `{start_of_chorus}` per aprire un ritornello.
- `{eoc}` o `{end_of_chorus}` per chiudere un ritornello.
- `{chorus}` per richiamare un ritornello ripetuto (mostrato come `↩ Rit.`).
- Corsivo con trattini bassi: `_testo_`.

Non usare MAI altri comandi ChordPro (come `{comment: ...}`, `{title: ...}`, `{sov}`, `{eov}`, `{key: ...}`), perché verrebbero mostrati letteralmente come testo sul sito.

Nota trasposizione:
- L'app traspone usando i diesis (`Do#`, `Re#`, `Fa#`, `Sol#`, `La#`).
- La nota al basso dopo `/` deve restare minuscola anche dopo la trasposizione.

## 4. Regole obbligatorie per i testi in ChordPro
1. **Testo immutabile**: usare sempre il testo già salvato in Supabase come base fissa; non cambiare parole, punteggiatura, accenti o maiuscole.
2. **Accordi dentro le parole**: inserire `[Accordo]` esattamente prima della lettera/sillaba su cui cade (es. `an[Do]cora`, `mil[Do]le`, `e[Re] sei [Mim]Te`).
3. **Righe di soli accordi**: mantenerle così come sono (es. `[Mim] [Do] [Sol] [Re]`).
4. **Ritornelli**:
   - Il primo ritornello va racchiuso tra `{soc}` e `{eoc}`.
   - I ritornelli successivi (o le scritte `Rit.`) diventano `{chorus}` **solo se identici** al primo (stesse parole e stessa tonalità).
   - Se un ritornello successivo cambia tonalità (modulazione) o parole, riscriverlo per intero tra `{soc}` e `{eoc}`.
5. **Niente `cite`**: non riportare mai la scritta `"cite"` né riferimenti o note esterne al canto.
6. **Notazione italiana**: scrivere sempre gli accordi in italiano (`Do`, `Re`, `Mi`, `Fa`, `Sol`, `La`, `Si`).
7. **Accordi minori**: usare sempre `m` (es. `Lam`, `Mim`), mai `-` (no `La-`).
8. **Maiuscole**: sola iniziale maiuscola (es. `Do`, `Rem`, `Mi7`, `Fa#m`, `Solb`).
9. **Nota al basso**: dopo `/`, scriverla tutta in minuscolo (es. `Do/sol`, `Re/fa#`).
10. **Separatori di sillabe (`_` → `-`)**: nel testo (mai dentro accordi `[...]` o comandi `{...}`), qualsiasi `_` tra due lettere (anche accentate, o con un accordo `[...]` in mezzo come `allelu_[Fa]ia`) va convertito in `-` (es. `allelu_ia` → `allelu-ia`). Mantenere invece intatti i `_` usati per il corsivo attorno a parole o frasi (es. `_testo in corsivo_`). Non lasciare mai trattini doppi o consecutivi (`--`, `__`, `_-`, `-_` → un solo `-`).

## 5. Esempio di output corretto
```text
[Mim] [Do] [Sol] [Re]
[Mim]Eccomi, io sono an[Do]cora qui
a chiederti [Sol]di poter ricominciare un'altra [Re]volta

{soc}
Ora mi [Mim]fermo, e [Re]resto con [Sol]Te
perché il [Lam]senso che non c'era adesso [Do]c'è, e[Re] sei [Mim]Te
{eoc}

{chorus}

{soc}
Ora mi [Fa#m]fermo, e [Mi]resto con [La]Te
perché il [Sim]senso che non c'era adesso [Re]c'è, e[Mi] sei [Fa#m]Te
{eoc}
```

## 6. Regole di lavoro per qualsiasi AI (Cursor, OpenCode, Antigravity CLI, ecc.)
- Prima di modificare `Sulam.jsx` o preparare accordi, leggi questo file.
- Mantieni eventuali strumenti di automazione/conversione accordi in una cartella `tools/` esclusa dalla pubblicazione su Vercel.
- Prima di sovrascrivere dati reali su Supabase, mostra sempre l'anteprima delle modifiche e chiedi conferma manuale.
