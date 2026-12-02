<img src="https://github.com/git-learning-game/oh-my-git/blob/main/images/oh-my-git.png" width="400">

**Oh My Git!** è un gioco open source per imparare Git!

> Questa è la **traduzione italiana** non ufficiale di [Oh My Git!](https://github.com/git-learning-game/oh-my-git), creata da [@bleeptrack](https://github.com/bleeptrack) e [@blinry](https://github.com/blinry). Livelli, carte e interfaccia sono tradotti in italiano.

## Gioca!

Le versioni originali (in inglese) per Linux, macOS e Windows si possono scaricare [da itch.io](https://blinry.itch.io/oh-my-git).

Per giocare alla versione italiana, avvia il gioco da questo repository:

1. Scarica l'ultima versione del motore di gioco [Godot **3**](https://godotengine.org/download/3.x). Godot 4 non è ancora supportato.
1. Clona questo repository.
1. Dalla cartella del progetto, esegui `godot scenes/main.tscn`.

Serve anche Git installato sul computer.

## Segnala un problema!

Se qualcosa nella traduzione non funziona o suona strano, apri una issue in questo repository.

Per i bug del gioco vero e proprio, o per proporre nuove funzionalità, usa il [tracker delle issue del progetto originale](https://github.com/git-learning-game/oh-my-git/issues).

## Crea il tuo livello!

Vuoi creare un livello tutto tuo? Ottimo! Ecco come fare:

1. Scarica l'ultima versione del motore di gioco [Godot **3**](https://godotengine.org/download/3.x). Godot 4 non è ancora supportato.
1. Clona questo repository.
1. Avvia il gioco: il modo più semplice è eseguire `godot scenes/main.tscn` dalla cartella del progetto.
1. Prendi un po' di confidenza con i livelli già presenti.
1. Dai un'occhiata alla cartella `levels`. È divisa in capitoli, e ogni livello è un file.
1. Copia un livello esistente o inizia a scriverne uno da zero. Il formato è descritto qui sotto.
1. Scrivi e prova il tuo livello. Se ti piace, mandacelo con una pull request! <3

### Formato dei livelli

```
title = Questo è il titolo del livello

[description]

Questo testo viene mostrato all'inizio del livello.

Descrive il compito o il rompicapo che il giocatore deve risolvere.

[cli]

(facoltativo) Questo testo viene mostrato sotto la descrizione del livello, con un colore più scuro.

Dovrebbe dare al giocatore suggerimenti sull'uso della linea di comando, e magari qualche trucchetto.

[congrats]

Questo testo viene mostrato quando il giocatore ha risolto il livello.

Può contenere informazioni aggiuntive o esercizi bonus.

[setup]

# Comandi Bash che preparano lo stato iniziale del livello. Un `git init`
# iniziale viene sempre eseguito in automatico. Il ramo predefinito si chiama `main`.

echo Tu > persone_fantastiche
git add .
git commit -m "Commit iniziale"

[win]

# Comandi Bash che controllano se il livello è stato risolto. Scrivili come se
# fossero il corpo di una funzione Bash: la funzione deve restituire 0 se il
# livello è risolto e un valore diverso da zero altrimenti. Puoi usare `return`;
# inoltre le funzioni Bash restituiscono il codice di uscita dell'ultima istruzione,
# il che a volte permette controlli molto concisi. Il commento sopra il controllo
# viene mostrato nel gioco come testo della condizione di vittoria.

# Controlla che il file abbia almeno due righe nell'ultimo commit:
test "$(git show HEAD:persone_fantastiche | wc -l)" -ge 2
```

Un livello può essere composto da più repository. Per averne più di uno, puoi usare sezioni come `[setup <nome>]` e `[win <nome>]`, dove `<nome>` è il nome del remoto. Il nome predefinito è "yours". Tutti i repository si aggiungono a vicenda come remoti. Come esempio, guarda i livelli nella cartella [remotes](levels/remotes).

### Linee guida per i livelli

In questa fase stiamo ancora scoprendo anche noi quali tipi di livelli sono divertenti! Quindi sentiti libero di sperimentare: introduzioni semplici con una piccola storia? Rompicapi difficilissimi? Livelli in cui bisogna trovare informazioni? Livelli in cui bisogna risolvere un problema? Livelli con tre remoti?

## Contribuisci al codice!

Per aprire il gioco nell'[editor di Godot](https://godotengine.org), esegui `godot project.godot`. Poi puoi avviare il gioco con *F5*.

Sentiti libero di migliorare il codice e inviare pull request! C'è un'eccezione: dato che i conflitti di merge nei file di scena di Godot tendono a essere difficili da risolvere, prima di lavorare su un file *\*.tscn* esistente contattaci.

Per compilare i tuoi eseguibili ti servono gli [export template](https://docs.godotengine.org/en/stable/getting_started/workflow/export/exporting_projects.html) di Godot, oltre a `zip`, `wget` e `7z`. Poi esegui `make`. Su Debian/Ubuntu l'eseguibile di Godot si chiama `godot3`, quindi potresti dover modificare i percorsi nel Makefile.

## Codice di condotta

Il progetto ha un [Codice di condotta](CODE_OF_CONDUCT.md) che vale per tutti i contributi, comprese issue e pull request.

## Finanziato da

<a href="https://www.bmbf.de/en/"><img src="https://www.dipf.de/en/images/BMBF_4C_M_e.jpg/@@download/image/BMBF_4C_M_e.jpg" alt="Logo del Ministero tedesco dell'Istruzione e della Ricerca" height="100px"></a>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <a href="https://prototypefund.de/en/"><img src="https://raw.githubusercontent.com/prototypefund/ptf-ci/main/logos/PrototypeFund-Icon.svg" alt="Logo del Prototype Fund" height="100px"></a>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <a href="https://okfn.de/en/"><img src="https://upload.wikimedia.org/wikipedia/commons/4/4d/Open_Knowledge_Foundation_Deutschland_Logo.svg" alt="Logo della Open Knowledge Foundation Germania" height="100px"></a>

## Ringraziamenti

- Suono "success" di [Leszek_Szarzy, CC0](https://freesound.org/people/Leszek_Szary/sounds/171670/)
- Suono "swish" di [jawbutch, CC0](https://freesound.org/people/jawbutch/sounds/344408/)
- Suono "swoosh" di [WizardOZ, CC0](https://freesound.org/people/WizardOZ/sounds/419341/)
- Suono "poof" di [Saviraz, CC0](https://freesound.org/people/Saviraz/sounds/512217/)
- Suono "buzzer" di [Loyalty_Freak_Music, CC0](https://freesound.org/people/Loyalty_Freak_Music/sounds/407466/)
- Suono "typewriter_ding" di [_stubb, CC0](https://freesound.org/people/_stubb/sounds/406243/)

## Licenza

[Blue Oak Model License 1.0.0](LICENSE.md): un'[alternativa moderna](https://writing.kemitchell.com/2019/03/09/Deprecation-Notice.html) alla licenza MIT. Si legge volentieri! :)
