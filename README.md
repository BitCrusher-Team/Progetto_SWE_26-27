<p align="center">
  <img
    src="./assets/images/ReadmeLogo/BitCrusherTeam.png"
    alt="Logo del gruppo Bit Crusher, un teschio in pixel art che schiaccia tra le fauci particelle pixelate"
    width="150"
  />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img
    src="./assets/images/ReadmeLogo/UnipdLogoRosso.png"
    alt="Emblema dell'Università di Padova, le figure di due patroni e le nove stelle su campo azzurro"
    width="150"
  />
</p>

<!-- markdownlint-disable-next-line MD033 -->
<div align="center">

[![Sito](https://img.shields.io/badge/Sito-Bit%20Crusher-d4ff1e?style=flat&labelColor=070807)](https://bitcrusher-team.github.io/Progetto_SWE_26-27/)
[![CI](https://github.com/BitCrusher-Team/Progetto_SWE_26-27/actions/workflows/ci.yml/badge.svg)](https://github.com/BitCrusher-Team/Progetto_SWE_26-27/actions/workflows/ci.yml)
[![Mosaico, documenti](https://github.com/BitCrusher-Team/Progetto_SWE_26-27/actions/workflows/mosaico-documenti.yml/badge.svg)](https://github.com/BitCrusher-Team/Progetto_SWE_26-27/actions/workflows/mosaico-documenti.yml)
[![Licenza: MIT](https://img.shields.io/badge/Licenza-MIT-blue?style=flat)](./LICENSE)

</div>
<!-- markdownlint-enable-next-line MD033 -->

# Bit Crusher – Progetto di Ingegneria del Software

<aside>
  <strong>Gruppo:</strong> Bit Crusher &nbsp;|&nbsp;
  <strong>Committente:</strong> Prof. Tullio Vardanega, Prof. Riccardo Cardin &nbsp;|&nbsp;
  <strong>Capitolato aggiudicato:</strong> C6 &nbsp;|&nbsp;
  <strong>Corso:</strong> Informatica (cod. SC1167), Università di Padova &nbsp;|&nbsp;
  <strong>Anno Accademico:</strong> 2026/2027
</aside>

## Il progetto

Sviluppiamo il capitolato **C6, «Sistema AI di caching semantico e dashboard FinOps»**, proposto da
**Var Group S.p.A.**: un servizio di *caching semantico*, che riconosce le richieste equivalenti
rivolte ai modelli di IA e ne riusa le risposte, e un servizio *FinOps* con cruscotto, che misura i
costi e li confronta con i budget di team, progetti e utenti.

**A che punto siamo**

- **Candidatura:** chiusa il 9 novembre 2026, con il reinvio dei documenti per C6; il capitolato ci è
  stato aggiudicato.
- **Requirements and Technology Baseline (RTB):** in corso. Lavoriamo all'analisi dei requisiti
  (casi d'uso e requisiti scritti come codice, con [doorstop](#requisiti-come-codice-doorstop)),
  alle Norme di Progetto e ai glossari.
- **Prodotto:** il codice (`src/`, `tests/`) non è ancora cominciato.

Lavoriamo per sprint di due settimane; i ruoli ruotano fra i componenti.

## Dove trovare i documenti

Il modo più semplice è il **[sito del gruppo](https://bitcrusher-team.github.io/Progetto_SWE_26-27/)**:
le consegne dalla più recente, con documenti, verbali e diari di bordo, e il
**[Glossario](https://bitcrusher-team.github.io/Progetto_SWE_26-27/glossario.html)**, con la ricerca.

| Documento | Da leggere | Sorgente |
|---|---|---|
| Norme di Progetto | [PDF](./docs/compilati/documenti/norme_di_progetto/Norme_di_progetto.pdf) | [`docs/sorgenti/documenti/norme_di_progetto/`](./docs/sorgenti/documenti/norme_di_progetto/) |
| Glossario di progetto | [PDF](./docs/compilati/documenti/glossario/Glossario.pdf) | [`docs/sorgenti/documenti/glossario/`](./docs/sorgenti/documenti/glossario/) |
| Glossario dei casi d'uso | non ancora nel repo | stessa cartella |
| Glossario dei requisiti | non ancora nel repo | stessa cartella |
| Casi d'uso e requisiti | [pagina web](https://bitcrusher-team.github.io/Progetto_SWE_26-27/docs/compilati/requisiti/index.html) | [`docs/sorgenti/requisiti/`](./docs/sorgenti/requisiti/) |
| Documenti della candidatura | [cartella](./docs/compilati/consegne/candidatura/) | – |

## Com'è organizzata la repository

```text
.
├── docs/                       la documentazione: sorgenti, compilati, riferimenti (sotto)
├── src/, tests/                codice e test del prodotto
├── assets/
│   ├── latex_templates/        modelli dei documenti, per Mosaico
│   ├── pptx_templates/         modello del diario di bordo
│   ├── images/                 loghi dei documenti e del README
│   └── css/, js/, img/         il sito
├── index.html, glossario.html  il sito su GitHub Pages
├── scripts/                    gli alias per gli stack di spr
├── .github/                    CI, workflow di Mosaico, modelli delle issue, CODEOWNERS
└── .gitconfig, .spr.yml        alias condivisi e configurazione di spr
```

In `docs/` i sorgenti e i compilati non si mescolano mai:

```text
docs/
├── sorgenti/                ciò che scrive il gruppo: si modifica solo qui
│   ├── documenti/           un documento LaTeX per cartella (Norme di Progetto, glossari, …)
│   ├── verbali/             verbali_interni/ e verbali_esterni/, in LaTeX
│   ├── diari_di_bordo/      le presentazioni del diario di bordo (PowerPoint)
│   └── requisiti/           casi d'uso e requisiti in YAML, gestiti con doorstop
├── compilati/               ciò che producono gli strumenti: non si modifica a mano
│   ├── documenti/           i PDF dei documenti
│   ├── verbali/             i PDF dei verbali, e i firmati messi a mano
│   ├── requisiti/           la pagina web di doorstop
│   ├── diari_di_bordo/      i diari in PDF, quando ci sono
│   └── consegne/            le copie congelate di ciò che abbiamo consegnato
└── riferimenti/             ciò che arriva da fuori: i capitolati del bando
```

Un sorgente `docs/sorgenti/a/b/X.tex` ha il suo PDF in `docs/compilati/a/b/X.pdf`: lo compila il
runner «Mosaico, documenti» dopo ogni merge. Le regole complete sono in
[`docs/README.md`](./docs/README.md) e nelle Norme di Progetto.

## Come lavoriamo

- **Pianificazione:** in OpenProject stanno sprint, carte, stato del lavoro, ore e costi. Le issue
  e le milestone di GitHub ne sono uno specchio, aggiornato da Mosaico: si scrive in OpenProject.
- **Rami e pull request:** sviluppo *trunk-based* sul `main`, con pull request impilate
  ([spr](https://github.com/ejoffe/spr)) e merge *squash*. Ogni PR cita le sue carte (`OP#n`) e
  passa la CI, il controllo dei documenti e quello del perimetro; la approva il Responsabile in carica
  (`.github/CODEOWNERS`).
- **Titoli delle PR:** `tipo(ambito): descrizione.`, con più parti separate da `; ` e il punto in
  fondo; i tipi sono `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
  `chore` e `revert`.
- **Documenti:** si scrivono in Mosaico partendo dai modelli di `assets/latex_templates/`; dopo
  l'approvazione del Responsabile il bot li porta nella repository con una PR, e il runner ne
  ricompila il PDF, aggiorna la tabella dei verbali qui sotto e il sito.
- **Diario di bordo:** ogni settimana, dal modello in `assets/pptx_templates/`, salvato come
  `docs/sorgenti/diario_di_bordo/Diario_di_Bordo_NN.pptx`.

I dettagli stanno nelle [Norme di Progetto](./docs/compilati/documenti/norme_di_progetto/Norme_di_progetto.pdf).

## Requisiti come codice (doorstop)

Casi d'uso e requisiti sono file YAML in `docs/sorgenti/requisiti/`, uno per voce, gestiti con
[doorstop](https://github.com/doorstop-dev/doorstop): ogni requisito è collegato al caso d'uso o alla
fonte da cui nasce, e in seguito lo sarà al codice e ai test che lo soddisfano. La pagina web si
genera in `docs/compilati/requisiti/`.

```sh
pip install doorstop
doorstop                                        # controlla collegamenti e revisioni
doorstop add <PREFISSO>                         # nuova voce nel documento con quel prefisso
doorstop link <FIGLIO> <GENITORE>               # collega un requisito alla sua fonte
doorstop publish all docs/compilati/requisiti   # la pagina web
```

## Verbali delle Riunioni

<p>
  I <strong>verbali</strong> documentano le riunioni del gruppo e con la proponente: data,
  partecipanti, punti trattati, decisioni e azioni. I sorgenti stanno in
  <code>docs/sorgenti/verbali/</code>, i PDF in <code>docs/compilati/verbali/</code>. La tabella la
  aggiorna il runner «Mosaico, documenti»: non si modifica a mano.
</p>

<table>
  <thead>
    <tr>
      <th>Data</th>
      <th>Tipologia</th>
      <th>Documento</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2026-12-21</td>
      <td>Riferimenti e README nel nuovo layout, avvio del PoC e configurazione di LiteLLM</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_15.pdf">Verbale I15</a></td>
    </tr>
    <tr>
      <td>2026-12-15</td>
      <td>Prima sessione di Q&amp;A con Var Group %</td>
      <td><a href="./docs/compilati/verbali/verbali_esterni/Verbale_esterno_05.pdf">Verbale E05</a></td>
    </tr>
    <tr>
      <td>2026-12-14</td>
      <td>Mosaico</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_14.pdf">Verbale I14</a></td>
    </tr>
    <tr>
      <td>2026-12-05</td>
      <td>Rielaborazione del README, avvio della progettazione e del Piano di Qualifica</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_13.pdf">Verbale I13</a></td>
    </tr>
    <tr>
      <td>2026-12-03</td>
      <td>Revisione dei casi d'uso e dei requisiti con Var Group</td>
      <td><a href="./docs/compilati/verbali/verbali_esterni/Verbale_esterno_04.pdf">Verbale E04</a></td>
    </tr>
    <tr>
      <td>2026-12-01</td>
      <td>Organizzazione della documentazione, casi d'uso e formazione su LiteLLM e FinOps</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_12.pdf">Verbale I12</a></td>
    </tr>
    <tr>
      <td>2026-11-28</td>
      <td>Cammino dal commit alla decisione e nuovo layout dei documenti</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_11.pdf">Verbale I11</a></td>
    </tr>
    <tr>
      <td>2026-11-26</td>
      <td>Discussione casi d'uso ed introduzione Doorstop</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_10.pdf">Verbale I10</a></td>
    </tr>
    <tr>
      <td>2026-11-23</td>
      <td>Design thinking con Var Group</td>
      <td><a href="./docs/compilati/verbali/verbali_esterni/Verbale_esterno_03.pdf">Verbale E03</a></td>
    </tr>
    <tr>
      <td>2026-11-16</td>
      <td>Mosaico e pianificazione sprint</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_09.pdf">Verbale I09</a></td>
    </tr>
    <tr>
      <td>2026-11-13</td>
      <td>Organizzazione delle prime settimane con Var Group</td>
      <td><a href="./docs/compilati/verbali/verbali_esterni/Verbale_esterno_02.pdf">Verbale E02</a></td>
    </tr>
    <tr>
      <td>2026-11-12</td>
      <td>Discussione sull'uso e funzionamento di OpenProject</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_08.pdf">Verbale I08</a></td>
    </tr>
    <tr>
      <td>2026-11-07</td>
      <td>Decisioni su organizzazione interna</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_07.pdf">Verbale I07</a></td>
    </tr>
    <tr>
      <td>2026-11-03</td>
      <td>Ristesura dei documenti per la candidatura</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_06.pdf">Verbale I06</a></td>
    </tr>
    <tr>
      <td>2026-10-29</td>
      <td>Revisione documenti per candidatura ed elezione responsabile</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_05.pdf">Verbale I05</a></td>
    </tr>
    <tr>
      <td>2026-10-28</td>
      <td>Redazione bozza dei documenti di candidatura</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_04.pdf">Verbale I04</a></td>
    </tr>
    <tr>
      <td>2026-10-26</td>
      <td>Confronto su dubbi e domande con l'azienda proponente</td>
      <td>Verbale E01 (il PDF firmato non è ancora nel repo)</td>
    </tr>
    <tr>
      <td>2026-10-26</td>
      <td>Incontro conoscitivo con Var Group</td>
      <td><a href="./docs/compilati/verbali/verbali_esterni/Verbale_esterno_01.pdf">Verbale E01</a></td>
    </tr>
    <tr>
      <td>2026-10-24</td>
      <td>Formazione del primo diario di bordo ed il relativo template</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_03.pdf">Verbale I03</a></td>
    </tr>
    <tr>
      <td>2026-10-21</td>
      <td>Organizzazione repo, stesura domande ed invio mail ai proponenti</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_02.pdf">Verbale I02</a></td>
    </tr>
    <tr>
      <td>2026-10-17</td>
      <td>Primo incontro conoscitivo</td>
      <td><a href="./docs/compilati/verbali/verbali_interni/Verbale_interno_01.pdf">Verbale I01</a></td>
    </tr>
  </tbody>
</table>

## Diario di Bordo

<p>
  Il <strong>diario di bordo</strong> è la breve presentazione settimanale al committente: attività
  svolte, attività pianificate, difficoltà incontrate e domande aperte. Il modello è
  <a href="./assets/templates/diario_di_bordo/DdB_Template.pptx"><code>DdB_Template.pptx</code></a>,
  le presentazioni stanno in
  <a href="./docs/sorgenti/diario_di_bordo/"><code>docs/sorgenti/diario_di_bordo/</code></a>.
</p>

## Capitolati

I capitolati del bando (C0–C9), con le loro presentazioni, andranno in `docs/riferimenti/capitolati/`
(la cartella di ciò che arriva da fuori, VI11D4). Il nostro è C6, *Sistema AI di caching semantico e dashboard FinOps*.

## Team

<p>
  I ruoli all'interno del gruppo sono <strong>a rotazione</strong>: ogni membro assume
  responsabilità diverse nei vari sprint. Il Responsabile in carica è indicato in
  <code>.github/CODEOWNERS</code>.
</p>

<table>
  <thead>
    <tr>
      <th>Nome e Cognome</th>
      <th>Matricola</th>
      <th>GitHub</th>
    </tr>
  </thead>
  <tbody>
  <tr>
    <td>Alex Singh</td>
    <td>2148621</td>
    <td><a href="https://github.com/ZiraelOneTwo">@ZiraelOneTwo</a></td>
  </tr>

  <tr>
    <td>Pietro Leonardo Acampora</td>
    <td>2146762</td>
    <td><a href="https://github.com/hipietro">@hipietro</a></td>
  </tr>

  <tr>
    <td>Marco Bollettin</td>
    <td>2147955</td>
    <td><a href="https://github.com/Ahwrs">@Ahwrs</a></td>
  </tr>

  <tr>
    <td>Erik Giuliano</td>
    <td>2138012</td>
    <td><a href="https://github.com/FlameStorm199">@FlameStorm199</a></td>
  </tr>

  <tr>
    <td>Alexandru Mitu</td>
    <td>2101083</td>
    <td><a href="https://github.com/aycollapse">@aycollapse</a></td>
  </tr>

  <tr>
    <td>Riccardo Pozzato</td>
    <td>2147988</td>
    <td><a href="https://github.com/rpozzato">@rpozzato</a></td>
  </tr>

  <tr>
    <td>Antonio Tufano</td>
    <td>2137972</td>
    <td><a href="https://github.com/antotuf06">@antotuf06</a></td>
  </tr>
  </tbody>
</table>

## Per iniziare

```sh
git clone https://github.com/BitCrusher-Team/Progetto_SWE_26-27.git
cd Progetto_SWE_26-27
git config --local include.path ../.gitconfig   # alias git newstack e git delstack
git newstack <nome>                             # un ramo usa e getta per ogni pila di PR
```

- **spr:** si installa dalla sua [pagina](https://github.com/ejoffe/spr); la configurazione è in
  `.spr.yml`.
- **doorstop:** `pip install doorstop`.
- **LaTeX:** i documenti si scrivono in Mosaico; per compilarli in locale servono pdfLaTeX e i
  pacchetti di TeX Live latex base, recommended, extra, italiano e cm-super, gli stessi del runner.
- **Prodotto:** installazione, test e avvio arriveranno con il codice.

## Strumenti e riferimenti

- [OpenProject](https://www.openproject.org/docs/): pianificazione, ore e costi (istanza privata
  del gruppo);
- Mosaico: le automazioni del gruppo fra OpenProject e GitHub (workflow in `.github/workflows/`);
- [spr](https://github.com/ejoffe/spr): pull request impilate;
- [Trunk Based Development](https://trunkbaseddevelopment.com/);
- [doorstop](https://github.com/doorstop-dev/doorstop): requisiti come codice.

---

<p>
  <small>
    <em>Progetto didattico del corso di Ingegneria del Software, Università di Padova, A.A. 2026/2027,
    per il capitolato C6 di Var Group S.p.A. Licenza MIT.</em>
  </small>
</p>
