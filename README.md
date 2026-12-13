# Analisi Notes

Web app per appunti di Analisi 1: testo e formule LaTeX con anteprima, grafici delle funzioni, formulario, esportazione. Nessuna build, funziona offline ed è installabile.

## Avvio in locale

    python3 -m http.server 8000

Poi apri <http://localhost:8000>.

## Pubblicazione con GitHub Pages

1. Carica il contenuto di questa cartella nella radice di un repository.
2. Vai in **Settings → Pages**.
3. In **Build and deployment** scegli **Deploy from a branch**, ramo `main`, cartella `/ (root)`, e salva.

L'app sarà su `https://UTENTE.github.io/NOME-REPO/`.

## Dati

Le note restano nel browser (localStorage): non vengono inviate a server e non si sincronizzano tra dispositivi. Cancellando i dati del sito si perdono, quindi fai un backup periodico.

## Librerie incluse (`vendor/`)

- MathJax 3.2.2 (Apache-2.0)
- math.js 12.4.2 (Apache-2.0)
- nerdamer-prime 1.3.1 (MIT)
