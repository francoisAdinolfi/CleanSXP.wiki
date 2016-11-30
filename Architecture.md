# Dossiers et fichiers 

- src/main/java : le backend
- src/main/js : le frontend

# Modules

- app.js : defini un controller type, celui de "home", déclare tout les autres modules ainsi que le configHeader
- contact.js : module app.contact avec state 'contact'
- contracts.js : module app.contracts avec state [contracts, addContract]
- messages.js : module messages avec state [messages, addMessage]
- myItems.js : module app.myItems avec state [MyItemsView, myItemsViewOne, myItemsAdd, myItemsEdit, myItemsSub]
- restAPI.js : module services.rest
- search.js : module search avec state [search, searchViewItem]
- settings.js : module app.settings avec state [settings, password]
- users.js : module app.users avec state [subscribe, login, logout, account]

# Conseil

Tout d'abord, le plus important est de bien comprendre l'architecture MVC (Modele-View-Controller) qui est la base de l'organisation du code de l'intégralité de la GUI.

![](https://i.stack.imgur.com/EzH37.png)

Le reste du travail d'amélioration réside principalement dans la prise en main du framework Angular qui semble complexe à comprendre et à utilisé de prime abord
