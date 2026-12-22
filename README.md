# Scarto
[Confronta due listini CSV](https://scarto-listini.pages.dev/) per codice articolo. I file vengono letti nel browser. Filtra ed esporta aumenti, ribassi, nuovi articoli, assenti e invariati.

Usa CSV UTF-8 fino a 5 MB con intestazioni Codice e Prezzo. Una riga per codice univoco, rispettando maiuscole e zeri iniziali. Prezzi in euro con al massimo due decimali, senza separatori delle migliaia. Le variazioni percentuali sono calcolate sul prezzo precedente se diverso da zero. Nessun campo multilinea.

Per eseguire il confronto offline apri public/index.html. Il modello si trova in public/esempio.csv.
