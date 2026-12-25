# Geschenk

Zwei kleine Seiten für eine Weihnachtsüberraschung:

- `tv.html` läuft am Fernseher: ein Paket schwebt, daneben ein QR-Code. Auf einem iPad im Querformat genügt diese eine Seite: einmal antippen, dann das iPad selbst schütteln.
- `index.html` öffnet sich am Handy nach dem Scannen: Das Handy wird zum Paket, Schütteln lässt es am Fernseher aufgehen.

Die beiden Seiten sprechen über öffentliche MQTT-Vermittler miteinander (ein zufälliger Raum je Aufruf). Der Film liegt nur verschlüsselt hier; der Schlüssel steht allein in der Adresse, mit der der Fernseher die Seite öffnet.
