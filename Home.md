## Wiki Anywhere Server
Bienvenue sur le wiki officiel de Anywhere Server

# Fonction et Description (C#)
## Register
Permet de se connecter au serveur, et de s'enregistrer en même temp.
```Csharp
Manager.Socket.Emit ("Register", NameOfPlayer, ProceduralCode);
```
``` NameOfPlayer ```: (string) le nom du joueur (optionnel) <br />
``` ProceduralCode```: (string) le code procedural du niveau <br />
## Deconnexion
Permet de se déconnecter du serveur. Le second joueur se déconnectera aussi.
```Csharp
Manager.Socket.Emit ("Deconnexion", OtherPlayerName);
```
```OthePlayerName```: (string) Le nom (id) du deuxième joueur <br />
## SendEventTo
Permet d'envoyer un événement à un joueur.
```Csharp
Manager.Socket.Emit ("SendEventTo", NameOfPlayer, EventName, Args);
```
`NameOfPlayer`: (string) Le nom (id) du joueur qui recevra l'événement . <br />
`EventName`: (string) Le nom de l'évènement qui a déclencher . <br />
`Args`: (string) (optional) Les arguments pour l'évènement. <br />