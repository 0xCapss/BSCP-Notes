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
- 

## Comment détecter
- Détecter une faille WebSocket revient à manipuler les WebSockets d'une façon que l'application n'attends pas avec BurpSuite.
- Burp permet de :
	- Intercepter et modifier les messages WebSocket.
	- Rejouer et générer de nouveaux messages WebSockets
	- Manipuler les connexions WebSockets.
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
