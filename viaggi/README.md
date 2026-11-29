# Viaggi

Pianificatore di weekend in città e vacanze a tappe, dentro l'Hub. Gli itinerari vengono creati da Claude con la **tua chiave API di Anthropic** (pulsante "Chiave API" nella pagina).

- La **chiave API** resta solo nel browser in cui la inserisci (mai su GitHub): su un altro dispositivo va reinserita.
- Gli **itinerari salvati** si sincronizzano con GitHub (`viaggi/viaggi.json`) usando il token già impostato in un'altra sezione; vengono riletti all'apertura e da "Aggiorna tutto da GitHub" nella home. Resta disponibile anche "esporta/importa backup".
- Ricerca città: Photon/OpenStreetMap; se non risponde si usa l'elenco `cities.txt` (GeoNames).
- Mappa: Leaflet + OpenStreetMap.
