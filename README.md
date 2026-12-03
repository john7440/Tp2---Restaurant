# Tp2 : commande de menus

Petit programme Java en console pour composer plusieurs menus. Pour chacun, choisissez une entrée, un plat, un accompagnement, une boisson et un dessert.

## Lancer le programme

Avec un JDK, depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/fr/ex/resto/Menus.java src/fr/ex/resto/MainMenu.java
java -cp out fr.ex.resto.MainMenu
```

Aucune dépendance externe ni base de données. Le programme affiche le récapitulatif, puis l’écrit dans `order.txt` dans le répertoire de travail.

- [`MainMenu.java`](src/fr/ex/resto/MainMenu.java) pilote la saisie et la sauvegarde.
- [`Menus.java`](src/fr/ex/resto/Menus.java) contient les choix proposés pour chaque partie du repas.
