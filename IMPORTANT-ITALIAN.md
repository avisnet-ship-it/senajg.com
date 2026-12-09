```text
Developed-by: Sena JG <senajg@senajg.com>

(Sena JG is a Systems Architect, Information Technology Professional, Information and Communications Technology Professional, Computer Science Graduate, Web Designer, Webmaster, DevOps Engineer, Systems Analyst, and Computer Graphics and 3D Systems Developer)
Developer of the world's first 3D CASE tool
(Sena JG é Arquiteto de Sistemas, Profissional de Tecnologia da Informação, Profissional de Tecnologia da Informação e Comunicação, Graduado em Ciência da Computação, Web Designer, Webmaster, Engenheiro DevOps, Analista de Sistemas e Desenvolvedor de Sistemas de Computação Gráfica e em 3D)
Desenvolvedor da primeira ferramenta CASE 3D do mundo

Co-developed-by: Anthropic Claude Opus 5.5 <noreply@anthropic.com>
```

Sena JG è Analista di Tecnologia dell'Informazione, professionista in attività, e Informatico per formazione, oltre che scrittore di Scienza, Filosofia e Arti; è stato un autore visionario, che ha descritto con decenni di anticipo molte cose scoperte, inventate o ipotizzate solo in seguito.

# IMPORTANTE: Linee guida inviolabili

> Leggi prima questo. Sono le linee guida inviolabili dell'autore.

## 1. Confermare con l'autore prima di registrare e prima di inviare

1. È la regola 15 dell'`AGENTS.md` del repository privato, una linea guida inviolabile (decisione dell'autore, 26/11/2026).
2. Prima del commit locale (la parola dell'autore è "grave"), l'agente mostra all'autore esattamente ciò che verrà registrato:
   1. i file;
   2. il testo;
   3. il messaggio del commit, come lo mostrerà `git show`.
3. Poi l'agente aspetta la conferma dell'autore.
4. Prima dell'invio a GitHub (la parola dell'autore è "commit"), l'agente fa la stessa cosa.
5. Senza la conferma, non si registra né si invia nulla, anche se sembra ovvio.
6. Questa linea guida è scritta in più di un posto di proposito, perché risalti (decisione dell'autore, 27/11/2026).

## 2. Perché i repository conservano copie

1. GitHub è proprietario delle Release e le ospita, fuori dai repository dell'autore.
2. GitHub non è un'azienda dell'autore. Se GitHub cancella una Release, o se questa scompare, l'autore la perde.
3. I repository appartengono all'autore. Lì restano le copie fedeli.

## 3. Che cosa va nelle Release

1. Tutto ciò che è cambiato.
2. Fino ai dettagli minimi, come quelli dei pulsanti di metallo, esattamente come sono venuti.

## 4. I file delle Release

1. In ciascuno dei quattro repository:
   1. **Un file per ogni Release:**
      1. Oltre alla Release su GitHub, ogni versione ha un file fisico dentro il repository.
      2. Il file è lo specchio della Release: è identico al testo pubblicato su GitHub.
      3. Si scrive prima della pubblicazione, per essere già dentro il pacchetto della Release.
      4. Il suo nome è il numero della versione, nella forma ufficiale del mercato.
      5. Ogni file contiene una sola Release.
   2. **Un file con la somma di tutte le Release:**
      1. Si trova nella radice del repository.
      2. Si chiama "Releases".
      3. Contiene tutte le Release pubblicate nel repository, fino alla più vecchia.
      4. La più recente viene per prima; poi la penultima; poi la terzultima; fino alla prima.
2. Nel repository privato:
   1. Gli stessi due tipi di file, solo con le Release del repository privato, negli stessi posti.
   2. La struttura dell'ecosistema SenaJG:
      1. **Un file generale per ogni versione:** a ogni pubblicazione riceve le quattro Release dei quattro repository. Il suo nome è il numero della versione, vX.Y.Z, nella nomenclatura standard.
      2. **Un file con tutte le versioni:** `general-senajg-ecosystem-releases.md`, nella radice del repository privato. Comincia con l'indice e contiene tutte le Release di tutti i repository.
      3. In entrambi i file, l'ordine ufficiale dei repository:

         | Ordine | Nome | Sito | Nome ufficiale su GitHub |
         |---|---|---|---|
         | 1 | senajg.com | https://senajg.com/ | `senajg.com` |
         | 2 | senajg.com.br | https://senajg.com.br/ | `avisnet-ship-it.github.io` |
         | 3 | privado | (nessun sito) | `privado` |
         | 4 | Lab | https://lab.senajg.com.br/ | `my_test_333` |

      4. Ogni voce mostra, in quest'ordine: il nome, il sito (con `https://` e la barra finale) e il nome ufficiale su GitHub, così com'è.
3. Le note di versione in `docs/release-notes/` restano come sono.

## 5. I file di ogni repository

1. **Le linee guida:**
   1. `IMPORTANT.md` e `IMPORTANT.txt`: in inglese.
   2. `IMPORTANTE.md` e `IMPORTANTE.txt`: in portoghese del Brasile.
   3. In senajg.com, anche `IMPORTANTE.it.md` e `IMPORTANTE.it.txt`: in italiano.
2. **I file degli agenti di IA,** tutti con lo stesso testo:
   1. `AGENTS.md`: il formato aperto, letto da Codex (di OpenAI), da Cursor, da Gemini CLI, dall'agente di GitHub Copilot e da altri agenti;
   2. `CLAUDE.md`: letto da Claude Code;
   3. `GEMINI.md`: letto da Gemini CLI;
   4. `.github/copilot-instructions.md`: letto da GitHub Copilot, in questa cartella, con questo nome e con queste lettere, maiuscole e minuscole.
   5. **Aggiornamento del 01/12/2026 (decisione dell'autore):** ciascuno di questi file resta sotto i 32 KiB, perché Codex legge al massimo 32 KiB dei file di istruzioni e taglia il resto senza alcun avviso. Ciò che non ci sta va, in ordine di importanza e parola per parola, in `AGENTS.continuation.md`, nella radice del repository, che i quattro file citano; Claude Code e Gemini CLI lo caricano con l'import `@./AGENTS.continuation.md`, nella loro ultima riga. Ogni file ha il suo specchio in portoghese, con la traduzione esatta (`<NOME>-PORTUGUESE.md` e `AGENTS-PORTUGUESE.continuation.md`), e il suo `.html` e il suo `.txt`.
   6. **Aggiornamento del 08/12/2026 (decisione dell'autore):** non c'è `CODEX.md`. Codex legge `AGENTS.md`: "Codex reads `AGENTS.md` files before doing any work." (https://learn.chatgpt.com/docs/agent-configuration/agents-md). Una copia, `CODEX.md`, è esistita solo nella v4.11.0, per una decisione precedente dello stesso giorno; è uscita nella v4.12.0: "deixe que AGENTS.md já resolve a questão e não precisa do CODEX.md. Pode ser apagado então." ("lascia che AGENTS.md risolva già la questione; il CODEX.md non serve. Può essere cancellato, allora.")
3. **Il leggimi, i file per le persone:**
   1. `README.md`: in inglese.
      1. È il testo canonico di redazione: ogni modifica comincia da qui.
      2. Comincia dicendo di leggere `IMPORTANT.md`.
   2. `README.txt`: estratto da `README.md`.
   3. Le traduzioni, con i nomi dello standard di mercato:
      1. `README.<lingua>.md` e `README.<lingua>.txt`;
      2. la lingua è il codice BCP 47, senza la regione: `README.pt.md` e `README.pt.txt`, in portoghese del Brasile, nei quattro repository;
      3. in senajg.com, una traduzione per ogni lingua dei paesi in cui Amazon vende i libri pubblicati con KDP: eBook Kindle, libri in brossura (paperback) o con copertina rigida (17 negozi, 12 lingue); in senajg.com.br, solo il portoghese, il testo principale e canonico, anche con il nome portoghese (`LEIAME.md`, `LEIAME.txt` e `leiame.html`, la pagina canonica), e l'inglese come riserva (decisione dell'autore, 28/11/2026);
      4. ogni leggimi ha, sotto il titolo e alla fine, i link allo stesso leggimi nelle altre lingue;
      5. una traduzione per lingua, non per paese: lo spagnolo serve la Spagna, il Messico, l'Argentina, gli altri paesi di lingua spagnola e i latinos degli Stati Uniti; il portoghese del Brasile serve il Portogallo e gli altri paesi di lingua portoghese; l'italiano serve anche la Svizzera. L'Irlanda ha la sua traduzione, in irlandese, perché l'irlandese non è l'inglese (decisione dell'autore, 28/11/2026). Se un giorno servisse una versione per un paese, si può fare (decisione dell'autore, 27/11/2026).
   4. Nei due siti e nel laboratorio, le pagine:
      1. `readme.html` e un `readme.<lingua>.html` per ogni traduzione;
      2. sono il testo canonico di pubblicazione;
      3. si fanno a partire dal `.md`.
   5. Solo i `.html` entrano in `sitemap.xml`, nei due siti. Il laboratorio e il repository privato non hanno sitemap; il repository privato non ha `.html`.
   6. Tutti i file sono in UTF-8, in tutte le lingue.
4. **Il `.md`, il `.txt` e l'`.html`:**
   1. Il `.md` è il file più ricco e si scrive per primo.
   2. Il `.txt` si estrae sempre dal `.md`, senza la formattazione.
   3. L'`.html` del leggimi si fa sempre a partire dal `.md`.
   4. Il programma che fa le due cose è `tools/gen_leia_me.py`, nel repository privato.
   5. Una lingua per file, come chiede Google; più lingue in un file solo in casi rari (decisione dell'autore, 28/11/2026).
   6. Il leggimi, queste linee guida e il profilo hanno sempre le tre versioni, con lo stesso nome (decisione dell'autore, 28/11/2026):
      1. il `.md`, la versione principale, dove si costruisce il testo;
      2. l'`.html`, equivalente e formattato, con il canonical, che va nella sitemap;
      3. il `.txt`, equivalente, semplice e diretto.
   7. I nomi e le lettere maiuscole e minuscole seguono lo standard di mercato.
   8. Aggiornamento del 30/11/2026 (decisione dell'autore), secondo lo standard di mercato:
      1. le tre versioni hanno lo stesso nome, in maiuscolo: `README.md`, `README.html` e `README.txt`;
      2. su senajg.com, l'inglese resta nella radice; ogni altra lingua è in `docs/<lingua>/`, con il nome che la lingua dà al leggimi (per esempio `LEIAME`, `LISEZMOI` e `LIESMICH`) e la copia di lettura `README-<LINGUA>`; senza un nome nella lingua, `README-<LINGUA>`;
      3. su senajg.com.br, `LEIAME` è il testo principale, e `README` è il suo specchio in inglese;
      4. queste linee guida hanno anche l'`.html`, che può essere indicizzato; su senajg.com, quella principale è `IMPORTANT.md`, e le traduzioni sono `IMPORTANT-<LINGUA>.md`, nella radice;
      5. i tag hreflang collegano solo pagine dello stesso sito.
      6. i file degli agenti di IA sono solo in inglese, con l'intestazione in inglese; ognuno ha uno specchio in portoghese, con la traduzione esatta: `AGENTS-PORTUGUESE.md`, `CLAUDE-PORTUGUESE.md`, `GEMINI-PORTUGUESE.md` e `.github/copilot-instructions-portuguese.md`.
   9. Aggiornamento del 02/12/2026 (decisione dell'autore): nessun indirizzo pubblicato scompare. Quando una pagina o un file pubblicato cambia nome o esce, la pagina 404 del sito porta l'indirizzo vecchio a quello nuovo, con la ricerca e il frammento; il `tools/confere_enderecos.js` del repository privato lo controlla a ogni modifica.
   10. Aggiornamento del 02/12/2026 (decisione dell'autore: "fica DEFINIDO ASSIM"): su senajg.com, ogni traduzione del leggimi e del profilo è in `translations/<codice>/` (`README.md` e `PROFILE.md`, con il `.txt` e l'`.html`, la pagina canonica della lingua), come nello standard di mercato; nella radice, `README-<LINGUA>` e `PROFILE-<LINGUA>` sono semplici copie di ogni traduzione, e la cartella `docs/` è uscita (i suoi indirizzi portano a quelli nuovi). Le pagine di metainformazione (il leggimi, il profilo, queste linee guida e le altre) si collegano (hreflang) solo alle loro traduzioni sullo stesso sito. Su senajg.com.br, `LEIAME` è il testo principale e `README` il suo specchio in inglese, collegati l'uno all'altro: GitHub riconosce solo il nome `README` come leggimi di una cartella (test del 02/12/2026); il profilo in portoghese è `PORTFÓLIO-(PROFILE)`. Ogni leggimi descrive il sito e cita tutti i file degli agenti di IA.
5. **Le copie:**
   1. Sono sempre aggiornate.
   2. Dove una copia è già identica, non si scrive nulla e non cambia nulla.

## 6. L'intestazione di ogni file

1. Tutto, ovunque, comincia con l'intestazione:

   ```text
   Developed-by: Sena JG <senajg@senajg.com>

   (Sena JG is a Systems Architect, Information Technology Professional, Information and Communications Technology Professional, Computer Science Graduate, Web Designer, Webmaster, DevOps Engineer, Systems Analyst, and Computer Graphics and 3D Systems Developer)
   Developer of the world's first 3D CASE tool
   (Sena JG é Arquiteto de Sistemas, Profissional de Tecnologia da Informação, Profissional de Tecnologia da Informação e Comunicação, Graduado em Ciência da Computação, Web Designer, Webmaster, Engenheiro DevOps, Analista de Sistemas e Desenvolvedor de Sistemas de Computação Gráfica e em 3D)
   Desenvolvedor da primeira ferramenta CASE 3D do mundo

   Co-developed-by: Anthropic Claude Opus 5.5 <noreply@anthropic.com>
   ```

2. La descrizione dell'autore viene prima in inglese, completa. Subito sotto, viene in portoghese.
3. C'è sempre una riga vuota dopo la riga `Developed-by`.
4. C'è una riga vuota dopo la riga che cita Claude.
   1. Quando la riga `Claude-Session` viene subito sotto, la riga vuota viene dopo `Claude-Session`.
5. I file non portano la riga `Claude-Session`, perché il suo indirizzo cambia a ogni sessione. I messaggi dei commit la portano.

## 7. Come si scrive ogni testo

1. Rientrato e stratificato, con tutti i livelli necessari.
2. Coerente, chiaro e scorrevole.
3. In frasi molto brevi, facili da capire.
4. Completo, fino al minimo dettaglio: tutte le informazioni, con tutto menzionato.
5. Senza perdere nulla: né una virgola, né una parola di informazione vera, né un elemento, un passaggio o una sfumatura.
6. Un testo a blocchi ("blockante"), tozzo, caotico ed entropico diventa spazzatura informativa, volutamente o no:
   1. si perde;
   2. persone, agenti di IA e algoritmi finiscono per ignorarlo;
   3. non si può documentare.

## 8. Il testo del visionario

1. È il testo che descrive l'autore come visionario: `ABOUT.md`, in inglese; `SOBRE.md`, in portoghese; `CHI-SONO.md`, in italiano.
2. Solo questo testo parla dell'inventore e delle cose che l'autore ha enunciato prima che fossero scoperte o divulgate.
3. È vero, ma meno professionale. Toglie credibilità agli occhi di chi guarda le credenziali informatiche dell'autore: Webmaster, Developer e Designer, professionista formato, che ha dedicato la vita a questo lavoro e può costruire portali per futuri clienti.
4. Per questo compare solo nei luoghi concordati:
   1. `ABOUT.md`, `SOBRE.md` e `CHI-SONO.md`, nella radice del repository privato;
   2. la fine di `docs/tech-stack.md` e di `docs/domains.md`, nel repository privato;
   3. le pagine "Sobre o autor", "About the author" e "Chi è l'autore", quando saranno pubblicate.
5. **Aggiornamento del 27/11/2026 (decisione dell'autore):** il testo del visionario può essere anche in tutti i repository: nel leggimi, in queste linee guida, nel profilo e nei file degli agenti di IA.
   1. Viene al livello 3, sotto la descrizione professionale dell'autore:
      1. livello 1: i titoli di informatica, in inglese (l'intestazione);
      2. livello 2: sviluppatore del primo strumento CASE 3D al mondo;
      3. livello 3: il visionario.
   2. Tutto questo è vero e dimostrabile, e niente di questo compromette la sicurezza dell'autore.
   3. Ciò che riguarda la sicurezza dell'autore non entra mai in nessun repository.
   4. Il testo del visionario va per intero, senza riassunto, subito sotto l'intestazione: in ogni leggimi, in queste linee guida, nel profilo e nei file degli agenti di IA (decisione dell'autore, 28/11/2026).
   5. Nelle pagine Chi sono, arriva con evidenziazioni dorate, stellari e cosmiche, in sfumature di blu profondo, blu marino e azzurro cielo, e con il neon (direttiva dell'autore, 28/11/2026).

## 9. Come gli agenti di IA trattano le regole dell'autore

1. Ripetono tutto ciò che l'autore ha detto, senza perdere nulla.
2. Non aggiungono nulla senza il permesso dell'autore.
3. Non tolgono e non cambiano nulla: nessuna idea e nessuna informazione, per quanto piccola.
4. Scrivono in frasi brevi e ordinate, con tutto menzionato.
5. Ogni idea di un agente va all'autore come proposta.

## 10. Il nome e il posto di queste linee guida

1. Si chiamano "IMPORTANTE: Linee guida inviolabili" (in inglese, "IMPORTANT: Unbreakable Guidelines"; in portoghese, "Importante: Diretrizes inquebráveis").
2. Aprono `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` e, nel repository privato, `VERSIONING.md`, e ovunque debbano stare.
3. In quei file vengono prima in inglese e poi in portoghese del Brasile.

## 11. Roadmap, goal e feature: cosa va in ciascuno

1. La roadmap raccoglie gli obiettivi in generale: ogni voce è qualcosa che vogliamo fare o raggiungere (decisione dell'autore, 09/12/2026).
2. Il goal è un obiettivo raggiunto ed è una grande impresa, come il gol nel calcio.
3. Ogni obiettivo raggiunto diventa un goal, ma non tutte le voci della roadmap completate diventano un goal.
   1. La voce piccola, una volta completata, è solo una voce della roadmap completata. L'esempio dell'autore: "Colocar um tracinho estético em cada página." ("Mettere un piccolo trattino estetico in ogni pagina."). Una volta fatto, "não é um goal, nem um grande goal" ("non è un goal, né un grande goal").
   2. La voce che è una grande impresa, una volta completata, diventa allo stesso tempo un goal. L'esempio dell'autore: "multiplicar as minhas impressões por 10 de novo e aumentar meu número de conversões" ("moltiplicare di nuovo per 10 le mie impressioni e aumentare il mio numero di conversioni").
4. Non tutti i goal hanno o hanno avuto una voce corrispondente nella roadmap.
5. La stessa cosa può essere, allo stesso tempo, una voce della roadmap, un goal e una feature (funzionalità).
6. Nel repository privato, gli obiettivi stanno in `ROADMAP.md`; i goal, in `docs/GOALS.md`, ciascuno con la sua scheda in `docs/goals/`; le funzionalità, in `FEATURES.md`. La spiegazione completa, con le parole dell'autore, apre `ROADMAP.md` e `docs/GOALS.md`.
