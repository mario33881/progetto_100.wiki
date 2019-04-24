# Personalizzazione

## Planimetria
Puoi aggiungere la tua mappa(e) come file SVG nella cartella:

    /static/img/maps/

E poi selezionala nelle impostazioni > tipo planimetria

## Come creare una planimetria personalizzata
Usare un software che gestisce grafica vettoriale come [Inkscape](https://inkscape.org/) e [Sodipodi](https://sourceforge.net/projects/sodipodi/) e creare un nuovo documento.

Inizia posizionando rettangoli e quadrati per ogni stanza, in inkscape puoi cambiare il colore del bordo e del riempimento usando la barra dei colori in basso.

> Se premi un colore cambiera' il riempimento e se lo premi mentre tieni premuto il tasto maiusc cambiera' il colore del bordo

Cambia l'ID nel menu' Proprieta' Oggetto a destra e metti il nome della stanza (deve corrispondere all'id del nodemcu nello sketch)
> Un esempio potrebbe essere "cucina"

Aggiungi 2 caselle di testo per ogni stanza:
* casella di testo temperatura: imposta l'ID in "t" + il nome della stanza 
> per esempio imposta l'ID in "tcucina" se la stanza si chiama "cucina"
* casella di testo umidita': imposta l'ID in "h" + il nome della stanza 
> per esempio imposta l'ID in "hcucina" se la stanza si chiama "cucina"

Ti suggerisco di aggiungere un'altra casella di testo per stanza per indicare quali sono le stanze

Quando hai finito di creare la tua planimetria vai su file, proprieta' del documento, nella tab "pagina" vai nella sezione "personalizzata", clicca sul piu' vicino a "Ridimensiona pagina a contenuto..." e premi il pulsante "Ridimensiona pagina a disegno o selezione".

Chiudi la finestra, clicca su file, salva come..., e posiziona il file svg file nella cartella maps:

    /static/img/maps/

# Aggiungere/Cambiare colori dell'interfaccia
Per Aggiungere/Cambiare colori dell'interfaccia puoi andare nella tabella t_colors dentro al database db100_100.

Se vuoi aggiungere un colore nella tabella inserisci il nome del colore e il valore esadecimale

Se vuoi cancellare un colore cancella il record (riga)