---
tags: [bscp, client-side, websockets]
niveau: practitioner
statut: en cours
---
# WebSocket - Altération des messages

## En bref
- La plupart des failles d'entrée (XSS, SQLi, XXE, injections diverses) peuvent transiter par un message WebSocket si le serveur traite les données sans assainissement.
- Côté attaquant, l'exploitation revient à modifier le payload du message dans Burp avant qu'il ne parte.
- Certaines failles blind (SQLi sans retour, XXE out-of-band) passent par les mêmes payloads qu'en HTTP, avec un Collaborator pour récupérer la sortie.

## Principe
- L'application utilise la WebSocket comme un transport bidirectionnel. Si une des extrémités traite l'autre comme une source de confiance, une entrée hostile glisse.
- Exemple chat :
```json
{"message":"Bonjour Carlos"}
```
rendu côté support :
```html
<td>Bonjour Carlos</td>
```
- Un message type `{"message":"<img src=1 onerror='alert(1)'>"}` déclenche une XSS stockée dans le navigateur du support.
- Mêmes payloads qu'en HTTP : adapter le wrapping JSON et contrôler l'encodage côté client (certains chats HTML-encodent avant l'envoi, voir le lab 1).

## Détection avec Burp
1. Ouvrir Burp browser et utiliser la feature WebSocket de l'application.
2. Dans Proxy > WebSockets history, repérer la direction (client→serveur ou inverse) et le format des messages (JSON, texte brut, binaire).
3. Activer l'interception WebSocket dans Proxy > Intercept. Chaque message passe en main propre : lire ou modifier avant forward.
4. Pour rejouer plus confortablement, clic droit > Send to Repeater. Burp ouvre un onglet WebSocket Repeater qui réutilise la connexion existante.

## Pièges BSCP
- Beaucoup de chats HTML-encodent côté JS avant d'envoyer le message. L'encodage se fait dans le navigateur, pas dans le serveur : intercepter **côté client → serveur** pour passer le payload brut. Si tu colles `<img ...>` dans la textarea, Burp verra déjà `&lt;img...&gt;` partir.
- Vérifier aussi les réponses serveur. Un `{"user":"X","content":"..."}` peut servir la XSS au support même si le client est propre : la faille est côté support, pas côté toi.
- Les messages non-JSON (ex : `READY`, `PING`) sont des contrôles applicatifs. Ne pas les altérer au hasard, sinon la connexion se ferme.

## Journal des labs
### Lab: Manipulating WebSocket messages to exploit vulnerabilities
This online shop has a live chat feature implemented using WebSockets.
Chat messages that you submit are viewed by a support agent in real time.
To solve the lab, use a WebSocket message to trigger an `alert()` popup in the support agent's browser.
#### Solution
1. Cliquer "Live chat" et envoyer un message.
2. Dans Proxy > WebSockets history, confirmer que le message passe bien en WS.
3. Envoyer un message qui contient un `<`.
4. Observer dans l'historique que le `<` a été HTML-encodé par le client avant l'envoi (`&lt;`).
5. Activer l'interception WebSocket dans Proxy.
6. Envoyer un nouveau message, intercepter, remplacer le contenu par :
   `<img src=1 onerror='alert(1)'>`
7. Forward. L'alert se déclenche dans ton navigateur et dans celui du support agent, le lab passe en Solved.

## Voir aussi
- [[WebSockets]] (overview)
- [[WebSockets-altering-handshake]]
- [[WebSockets-CSWSH]]
- [[XSS]]
