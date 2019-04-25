# Personalizzazione

## Planimetria
Puoi aggiungere la tua mappa(e) come file SVG nella cartella:

    /static/img/maps/

E poi selezionala nelle impostazioni > tipo planimetria
![](https://i.imgur.com/52FpYky.jpg)
## Come creare una planimetria personalizzata
Usare un software che gestisce grafica vettoriale come [Inkscape](https://inkscape.org/) e [Sodipodi](https://sourceforge.net/projects/sodipodi/) e creare un nuovo documento.

Inizia posizionando rettangoli e quadrati per ogni stanza, in inkscape puoi cambiare il colore del bordo e del riempimento usando la barra dei colori in basso.
![](https://i.imgur.com/MqiLRvU.jpg)
> Se premi un colore cambiera' il riempimento e se lo premi mentre tieni premuto il tasto maiusc cambiera' il colore del bordo

Cambia l'ID nel menu' Proprieta' Oggetto a destra e metti il nome della stanza (deve corrispondere all'id del nodemcu nello sketch), poi premi il pulsante "Imposta"

![](https://i.imgur.com/Wb6xxRF.jpg)
> Un esempio potrebbe essere "cucina"

Aggiungi 2 caselle di testo per ogni stanza:
* casella di testo temperatura: imposta l'ID in "t" + il nome della stanza 
> per esempio imposta l'ID in "tcucina" se la stanza si chiama "cucina"
* casella di testo umidita': imposta l'ID in "h" + il nome della stanza 
> per esempio imposta l'ID in "hcucina" se la stanza si chiama "cucina"

Ti suggerisco di aggiungere un'altra casella di testo per stanza per indicare quali sono le stanze

Se non vuoi il fastidioso problema che premendo/cliccando un elemento non ti porta alla pagina dei grafici,
seleziona l'elemento, vai nell' "editor XML" nel menu a destra, metti "class" nella casella di testo sulla sinistra del pulsante "imposta" e nella casella di testo sotto metti "x" + il nome della stanza e poi premi il pulsante "imposta".
![](https://i.imgur.com/RsPCyp7.jpg)
> per esempio metti "xcucina" se la stanza si chiama "cucina"

Quando hai finito di creare la tua planimetria vai su file, proprieta' del documento, nella tab "pagina" vai nella sezione "personalizzata", clicca sul piu' vicino a "Ridimensiona pagina a contenuto..." e premi il pulsante "Ridimensiona pagina a disegno o selezione".
![](https://i.imgur.com/DhUKseD.jpg)

Chiudi la finestra, clicca su file, salva come..., e posiziona il file svg file nella cartella maps:

    /static/img/maps/

# Aggiungere/Cambiare colori dell'interfaccia
Per Aggiungere/Cambiare colori dell'interfaccia puoi andare nella tabella t_colors dentro al database db100_100.

Se vuoi aggiungere un colore nella tabella inserisci il nome del colore e il valore esadecimale

Se vuoi cancellare un colore cancella il record (riga)