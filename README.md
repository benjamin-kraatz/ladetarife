# Ladetarife

Preise von Ladetarifen für Elektroautos in Deutschland, von Hand gepflegt. Alles steht in [`Tarife.json`](Tarife.json).

- Preise in Euro: `ac` und `dc` je kWh bei den Betreibern in `operators`, `otherAC` und `otherDC` je kWh bei anderen Betreibern, `monthlyFee` im Monat, `sessionFee` je Ladevorgang.
- `from` ist der Tag, ab dem ein Preis gilt.
- `checked` ist der Tag der letzten Prüfung. `confirmed` ist nur dann `true`, wenn die Seite des Anbieters (`url`) die Preise zeigt.
- Hängt ein Preis von der Säule oder der Uhrzeit ab, fehlt er und steht als Hinweis in `note`.

Alle Angaben ohne Gewähr. Es gelten die Preise des Anbieters.

## Quellen und Lizenz

Die Liste baut auf zwei Listen auf, die beide unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) stehen:

- [Ladetarife Deutschland](https://github.com/scriptor-ger/ev-charging-tariffs-de)
- [Ladekarten-Tarife](https://github.com/jonasdannenmaier/ladekarten-tarife)

Daraus wurden Tarife ausgewählt, in ein eigenes Format gebracht, mit den Seiten der Anbieter verglichen und, wo nötig, geändert. Auch diese Liste steht unter CC BY 4.0.
