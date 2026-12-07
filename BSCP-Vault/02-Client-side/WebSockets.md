---
tags: [bscp, client-side, websockets]
niveau: practitioner
statut: en cours
---
# WebSocket vulnerabilities

## En bref
- Les WebSockets ouvrent un canal bidirectionnel longue durée après une négociation HTTP (`Upgrade: websocket`, réponse `101 Switching Protocols`).
- Toute faille web classique peut transiter par une WebSocket : SQLi, XSS, XXE, désérialisation, contrôle d'accès. Le protocole change, les erreurs applicatives restent.
- Trois surfaces distinctes à tester : le contenu des messages, le handshake, et la logique de session héritée du handshake.
![](WebSockets.png)

## Les trois angles d'attaque
| Surface | À quoi s'attendre | Note dédiée |
| --- | --- | --- |
| Messages WS | XSS, SQLi, blind, escape de parser JSON ; l'encodage client peut tromper le test | [[WebSockets-altering-messages]] |
| Handshake | Bypass par header (`X-Forwarded-For`), reconnection forcée, refresh de jeton | [[WebSockets-altering-handshake]] |
| Session héritée du handshake | Cross-site WebSocket hijacking (CSRF sur le handshake, lecture bidirectionnelle) | [[WebSockets-CSWSH]] |

## Comment détecter
- La détection revient à manipuler la WebSocket dans un sens que l'application n'attend pas, Burp fait le gros du travail :
  - **Proxy > WebSockets history** : voir le flux, tagger les messages de contrôle (`READY`, `PING`) pour les laisser tranquilles.
  - **Proxy > Intercept** : bloquer et éditer chaque message avant forward.
  - **Repeater WS** : rejouer, cloner ou reconnecter avec un handshake modifié (icône crayon à côté de l'URL).
- Checklist rapide :
  1. Les messages client vers serveur : les entrées utilisateur sont-elles filtrées ? Rejouer avec des payloads d'injection standard.
  2. Les messages serveur vers client : du contenu rendu en HTML sans encodage ? XSS stockée côté autres users.
  3. Le handshake : un header custom modifiable change-t-il le comportement ? Un jeton est-il présent, et sinon, le cookie est-il `SameSite=Strict` ?
  4. Les messages de contrôle : `READY`, `SUBSCRIBE`, `AUTH` provoquent-ils un rejeu de données sensibles ?

## Prévention
- Utiliser `wss://` (WebSocket sur TLS).
- Coder en dur l'URL du endpoint WebSocket, sans aucune donnée contrôlable par l'utilisateur.
- Protéger le handshake contre le CSRF (jeton imprévisible lié à la session) et poser le cookie en `SameSite=Strict` pour fermer la porte au CSWSH.
- Valider le header `Origin` côté serveur, allowlist stricte.
- Traiter les données reçues via WebSocket comme non fiables dans les deux sens : échapper côté serveur (anti-SQLi) et côté client (anti-XSS), exactement comme pour du HTTP.

## Labs PortSwigger
- [x] Manipulating WebSocket messages to exploit vulnerabilities → voir [[WebSockets-altering-messages]]
- [x] Manipulating the WebSocket handshake to exploit vulnerabilities → voir [[WebSockets-altering-handshake]]
- [x] Cross-site WebSocket hijacking → voir [[WebSockets-CSWSH]]

## Voir aussi
- [[CSRF]] (le CSWSH est un CSRF sur le handshake)
- [[XSS]] (payloads qui transitent côté messages)
- [[CORS]] (comparaison : SOP vs WS)
