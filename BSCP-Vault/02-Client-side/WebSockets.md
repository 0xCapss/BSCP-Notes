---
tags: [bscp, client-side, websockets]
niveau: practitioner
statut: à faire
---
# WebSocket vulnerabilities

## En bref
- Les WebSockets sont très utilisés dans les applications web modernes. Ils établissent via HTTP et permettent des connexions de longue durée avec une communication asynchrone dans les deux sens.
- Usages: exécuter des actions utilisateurs, transmettre des informations sensibles.
- Presque toutes les failles web possible avec HTTP classiques peuvent aussi apparaître dans les communications WebSocket.
![](WebSockets.png)

## Types et variantes
### Vulnérabilités liées au WebSocket
- Toute faille web peut apparaitre via du WebSockets:
	- Les entrées utilisateurs 

## Comment détecter
- Détecter une faille WebSocket revient à manipuler les WebSockets d'une façon que l'application n'attends pas avec BurpSuite.
- Burp permet de :
	- Intercepter et modifier les messages WebSocket.
	- Rejouer et générer de nouveaux messages WebSockets
	- Manipuler les connexions WebSockets.
### Intercepter et modifier avec Burp Proxy
1. Ouvrir le navigateur Burp.
2. Utiliser la fonctionnalité de l'application qui passe par WebSocket. Vérifier qu'elle l'utilise bien : des entrées apparaissent dans l'onglet WebSockets history de Burp Proxy.
3. Dans Proxy/Intercept, activer l'interception
4. Chaque message WebSocket (client vers serveur ou serveur vers client) s'affiche dans intercept: on peut le lire ou le modifier.
### Manipuler la connexion (handshake)
- Il faut parfois manipuler le handshake qui établit la connexion WebSocket dans trois cas:
	- élargir la surface d'attaque.
	- Une attaque casse la connexion et il faut en rouvrir une.
	- Les tokens ou autre données de la requête de la handshake initiale sont périmés et doivent être mis à jour.
- Pour cela dans Burpsuite:
	- Envoyer un message WebSocket au Repeater.
	- Cliquer sur l'icône en forme de crayon à coté de l'URL de la WebSocket. L'assistant permet de se connecter à une WebSocket déjà connecté, de cloner une connexion, ou de se reconnecter.
	- Pour un clone ou une reconnexion, l'assistant affiche tous les détails de la requête de handshake: les modifier avant l'envoi.
	- Clic sur Connect: Burp tente le handshake configuré et affiche le résultat. Si la nouvelle connexion est établie, on peut s'en servir pour envoyer des nouveaux messages dans Repeater.
- 
## Comment exploiter (principe)
- 

## Pièges et points d'attention BSCP
- 

## Prévention
- 

## Labs PortSwigger
- [ ] Apprentice
- [ ] Practitioner
- [ ] Expert

## Journal des labs
- 

## Mes notes
- 

## Liens
- [[XSS]]
- [[DOM-based]]
- [[CSRF]]
