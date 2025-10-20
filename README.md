# The Weeknd: fan page non ufficiale

Sito dedicato a **The Weeknd**, realizzato per l'esame di **Informatica Umanistica** (Informatica per il
Management, Università di Bologna).

🌐 **Online:** https://samoggino.github.io/TheWeeknd/

## Cosa contiene

- **Home**: biografia e album principali (*After Hours*, *Starboy*, *Dawn FM*, *Hurry Up Tomorrow*), con un
  link per ascoltare ciascuno.
- **Musica**: gli album "cult", ognuno con il suo player di Spotify integrato.
- **Documentazione**: abstract e project management plan del sito: benchmarking con i siti ufficiali,
  obiettivi, target (pubblico under 35) e scelte di design.

Il sito è responsive e pensato per funzionare bene anche da smartphone.

## Com'è fatto

Solo **HTML**, **CSS** e un po' di **JavaScript**, senza framework. Lo stile è diviso in un foglio per ogni
componente (navbar, footer, titoli, scroll), più quelli delle singole pagine.

| Percorso | Contenuto |
|---|---|
| `index.html` | Home |
| `pages/musica.html` | Musica |
| `pages/documentazione.html` | Documentazione del progetto |
| `styles/` | Fogli di stile |
| `js/` | Schermata di caricamento e sezioni espandibili |
| `icon/`, `img/` | Icone, favicon e immagini |

Il sito è pubblicato con **GitHub Pages** dal branch `main`.
