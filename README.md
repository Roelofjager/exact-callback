# exact-callback

Doorstuurpagina voor het inloggen bij Exact Online.

Exact Online staat als redirect-URL alleen een openbaar https-adres toe, geen adres op de
eigen pc. Deze pagina ontvangt na het inloggen de eenmalige code van Exact en stuurt die
direct door naar het lokale dashboard op `http://localhost:8000/exact/callback`.

## Waarom dit veilig is

- Er staan **geen geheimen** in deze pagina. De code van Exact is waardeloos zonder het
  Client Secret, dat alleen op de eigen pc staat, en verloopt binnen enkele minuten.
- Het doeladres staat **vast** in de code: de pagina kan nergens anders naartoe sturen.
- De pagina laadt **niets van buiten** (Content Security Policy), heeft geen statistieken
  of trackers, en haalt de code direct uit de adresbalk en browsergeschiedenis.
- Het dashboard controleert de `state`-parameter, zodat alleen een inlogpoging die het
  zelf is begonnen wordt geaccepteerd.
