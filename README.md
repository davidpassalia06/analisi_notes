# Analisi Notes

App web per prendere appunti di Analisi 1: testo e formule LaTeX con anteprima in tempo reale, grafici delle funzioni e verifica numerica delle uguaglianze. Non richiede account e le note restano nel browser.

## Funzioni

### Scrittura
- Editor con evidenziazione della sintassi, numeri di riga e anteprima affiancata.
- Formule in linea `$…$` e a blocco `$$…$$`, riquadri `:::` e sezioni richiudibili.
- Completamento automatico, abbreviazioni `;nome` + Tab e formattazione delle formule.
- Cerca e sostituisci, anche con espressioni regolari.
- Navigazione rapida: `Alt+P` (note), `Alt+B` (recenti), `Alt+R` (sezioni).
- Formulario di Analisi 1 consultabile, con inserimento nella nota.

### Grafici ed esportazione
- Clic su una formula per disegnarne il grafico.
- Più funzioni sovrapposte, con derivata prima e seconda.
- Esportazione di formule e grafici in PNG, copia del codice LaTeX.
- Esportazione delle note in Markdown, backup in JSON, importazione di `.md`, `.txt`, `.tex` e `.json`.

### Aspetto
- Tema chiaro o scuro, ricordato tra una sessione e l'altra.

## Verifica delle uguaglianze

Passa il cursore su un blocco `$$` e premi il pulsante di verifica. Per una formula in linea usa `Alt+clic`. I segni `=` e `≈` si colorano:

| Colore | Significato |
|---|---|
| Verde | uguaglianza corretta nei punti provati |
| Rosso | errata (passa il cursore per il controesempio) |
| Arancione | non verificabile |

La verifica si spegne appena modifichi il testo.

È supportato:
- catene di uguaglianze, anche su più righe;
- derivate, integrali definiti, indefiniti e generalizzati;
- limiti, serie e fattoriali;
- funzioni definite nella nota, per esempio `f(x) = x^2`;
- variabili `x`, `t`, `y`, `z`, `u` e cambi di variabile.

Esempio di sostituzione:

```latex
$$
t = x^2
$$

$$
\int 2x\cos(x^2)\,dx = \int \cos t\,dt = \sin t + C = \sin(x^2) + C
$$
```

### Limiti della verifica
Il controllo è **numerico**, non è una dimostrazione.
- Un'equazione (`x^2 - 4 = 0`) risulta errata, perché non è un'identità.
- Matrici, sistemi e disuguaglianze non sono verificati.
- Serie, limiti e integrali a convergenza lenta o oscillanti possono risultare non verificabili; vicino al confine tra convergenza e divergenza l'esito può essere sbagliato.
- Con un cambio di variabile vengono provati solo alcuni valori, quindi errori di segno possono sfuggire.

## Installazione e uso
Apri la versione pubblicata, oppure servi la cartella in locale:

```bash
python3 -m http.server 8000
```

Poi visita `http://localhost:8000`. Dal browser puoi installarla come app e usarla offline.

I dati sono salvati solo nel `localStorage` del browser: fai periodicamente un backup.

## Librerie
- [MathJax](https://www.mathjax.org/) per il rendering delle formule
- [math.js](https://mathjs.org/) per i calcoli
- [nerdamer-prime](https://www.npmjs.com/package/nerdamer-prime) per il calcolo simbolico

Le rispettive licenze sono in `vendor/`.

## Licenza
Vedi il file [LICENSE](LICENSE).
