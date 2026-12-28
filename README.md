# Evidenta-Elevilor-Desktop
Evidența elevilor și a reușitei școlare

Evidența elevilor și a reușitei școlare

Aplicație desktop destinată secretariatului unei instituții de învățământ pentru gestionarea centralizată a fișelor elevilor, a notelor pe scala 1–10, a absențelor și a situației școlare pe semestre

Prototip interactiv Figma

• Prototip interactiv (Figma): Deschide prototipul Evidența elevilor și a reușitei școlare (https://www.figma.com/design/4n2BKKRZys7wdnO5CmdofQ/Eduno?node-id=4-27&t=yGiCLqIf9JKqYsWw-0)
• Export PDF: figma/prototip-evidenta-elevi.pdf
• Specificații tehnice și funcționale: docs/specificatii-tehnice-si-functionale.pdf

Ecrane incluse

1. Hello Page — ecranul de deschidere a aplicației
2. Lista elevilor și căutare — lista elevilor cu căutare după nume sau IDNP și filtrare după grupă
3. Adăugare/editare elev — fereastră modală pentru adăugarea și editarea datelor elevului
4. Vizualizare a situației școlare — situația școlară detaliată pe discipline, note curente și absențe.

Rolurile utilizatorilor


Rol	Responsabilități și permisiuni
Secretar școlar	Caută și filtrează elevi, adaugă și editează fișele personale, verifică situația școlară și exportă fișele în format PDF.
Administrator de sistem	Gestionează conturile autorizate, drepturile de acces și copiile de siguranță ale bazei de date.
Director / Conducere	Consultă situația școlară și rapoartele de reușită și frecvență la nivel de clasă sau instituție.

Rolurile utilizatorilorExportă în Foi de calcul

Cerințe funcționale

• Aplicația permite căutarea elevilor după nume, prenume sau cod matricol și filtrarea listei după clasă și statut.
• Aplicația permite adăugarea unui elev nou prin fereastra modală dedicată.
• Aplicația permite editarea datelor unui elev existent, cu validarea câmpurilor obligatorii înainte de salvare.
• Aplicația afișează situația școlară a elevului selectat (note curente, teze, medii pe scala 1–10 și absențe), filtrată după an școlar și semestru.
• Aplicația permite exportul situației școlare în format PDF.

Cerințe non-funcționale

• Interfața respectă principiile de ergonomie, accesibilitate și coerență vizuală (contrast ridicat, aliniere pe grilă, ierarhie clară și ținte de click de cel puțin 40 px).
• Căutarea, filtrarea, deschiderea ferestrei modale și navigarea între ecrane răspund rapid, fără blocaje perceptibile.
• Datele personale ale elevilor și părinților sunt protejate prin acces autorizat, iar închiderea ferestrei modale fără salvare nu modifică datele existente.

Structura repository-ului

• README.md — descrierea proiectului, rolurile utilizatorilor, cerințele și linkul către prototipul Figma
• docs/specificatii-tehnice-si-functionale.pdf — documentul de specificații tehnice și funcționale
• figma/prototip-evidenta-elevi.pdf — prototipul interactiv exportat în format PDF
