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

![](http://images.google.fr/imgres?imgurl=https://i.stack.imgur.com/EzH37.png&imgrefurl=http://stackoverflow.com/questions/29325038/converting-java-code-to-model-view-controller-architecture-pattern&h=647&w=905&tbnid=0nW7AyJNPxJ1KM:&vet=1&tbnh=92&tbnw=128&docid=q29AAbggNQlnRM&usg=__XvFKqAYb6aIFsSQtDz76TdsoUVs=&sa=X&ved=0ahUKEwio7Jnk29DQAhVJChoKHdKABBMQ9QEIMTAE)



