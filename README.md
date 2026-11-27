# SWOT shop

Undervisningsmateriale om SWOT-analysen og TOWS-matricen: viden, træningsøvelser og quiz.

Siden er én selvstændig fil uden byggetrin: `index.html`. `skabelon.html` sender videre til fanen Skabelon, så gamle links virker. Åbn den direkte i en browser, eller slå GitHub Pages til for repoet (Settings → Pages → branch `main`, mappe `/`).

## Indhold

- **Overblik** (startfanen): animationen *Fra data til anbefaling* (2:34), der viser semestret fra data over analyserne, SWOT og TOWS til strategiske anbefalinger, med Cykelværket som case. Animationen ligger i `overblik/fra-data-til-anbefaling.html` og vises i fanen som iframe, der selv tilpasser sin højde.
- **SWOT**: SWOT's formål, de to akser, interne og eksterne forhold, kvalitet i SWOT-punkter, prioritering (sandsynlighed × konsekvens, vigtighed × præstation), faldgruber og overgangen til TOWS.
- **Træning**: seks øvelser på den opdigtede case Cykelværket ApS. SWOT: sortering, find fejlen, prioritering. TOWS: kombinér, hvilket felt, find fejlen.
- **Quiz**: to quizzer, om SWOT og om TOWS, hver med 13 spørgsmål, forklaringer og resultat fordelt på emner.
- **TOWS**: en animation i syv trin fra prioriteret SWOT til valgte strategier, de fire strategifelter (SO, ST, WO, WT), fremgangsmåde, kvalitet med tjekliste, valg og faldgruber. Øvelser og quiz ligger under Træning og Quiz.
- **Øvelser**: syv klasseøvelser til sprint 2 (par og grupper) i tre dele, fra kvaliteten af det enkelte punkt til en prioriteret SW for Living Flowers. Hver øvelse kan foldes ud med formål, materialer, trin med minuttal og produkt. Tip til underviseren og tidsplanen ligger i et separat underviserdokument.

## Skabelon med tjek

Fanen Skabelon (tidligere `skabelon.html`) lader de studerende udfylde SWOT (punkt, kilde, betydning, prioritering) og TOWS (strategi, felt, henvisninger, valgt). Et regelbaseret tjek i browseren stiller spørgsmål, når et punkt er vagt, udokumenteret, mangler kilde eller betydning, ligner en handling, eller ser ud til at stå i det forkerte felt. Strategier kan flyttes til det felt, tjekket foreslår, med ét klik. Arbejdet gemmes i browseren og kan gemmes som fil, åbnes igen og kopieres som tekst til rapporten.

## Links til faner og afsnit

`#overblik`, `#viden`, `#tows`, `#traening`, `#quiz`, `#i-timen` og `#skabelon` åbner fanen. Et link til et afsnits id åbner den fane, afsnittet står i, og ruller ned til det, fx `#tr-tows` (Træning i TOWS) og `#tr-swot` (Træning i SWOT).

## Moodle

`moodle/swot-traening.html` er en selvstændig udgave af fanen Træning (casen og de seks øvelser i SWOT og TOWS) til upload i Moodle som fil. Alt CSS og JavaScript ligger i filen. Den er trukket ud af `index.html`; ændres øvelserne på sitet, skal filen laves igen.
