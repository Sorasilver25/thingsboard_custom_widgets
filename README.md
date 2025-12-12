# ThingsBoard Custom Widgets

Ce repository contient quatre widgets personnalisés pour ThingsBoard, conçus pour améliorer la visualisation et la présentation des données de vos entités IoT.

---

## Liste des Widgets

### 1. **Table Without Entity Name** (tableau_whiteout_entityname)

Un widget de type tableau qui affiche les dernières valeurs des clés de données sans afficher le nom de l'entité. Idéal pour une présentation épurée et concentrée sur les données essentielles.

**Caractéristiques :**
- Affichage vertical des données sous forme de tableau
- Support de multiples entités
- Personnalisation des décimales et unités par clé de données
- Design responsive avec ajustement automatique de la taille des polices
- Bordures et mise en forme professionnelle

![Table Without Entity Name](placeholder_entity_name.png)
---

### 2. **Widget Tableau Horizontal Custom**  (tableau_horizontal_custom)

Un widget innovant qui présente les données sur deux lignes horizontales. Les données sont organisées en colonnes avec une alternance entre ligne 1 (indices pairs) et ligne 2 (indices impairs), permettant une utilisation optimale de l'espace horizontal. Ce widget est très utile dans le cas ou l'on veut mettre des données dynamiques sur les 2 lignes.

**Caractéristiques :**
- Organisation horizontale sur deux lignes
- Alternance automatique des données (pair/impair)
- Cellules vides automatiques si nombre impair de données
- Design avec bordures noires et fond blanc
- Idéal pour les dashboards larges

![Widget Tableau Horizontal Custom](placeholder_horizontal_custom.png)


---

### 3. **Tableau Horizontal** (widget_tableau_horizontal)

Un widget tableau horizontal avec une présentation en deux lignes : une ligne d'en-tête pour les labels et une ligne pour les valeurs. Toutes les données sont affichées côte à côte sur une seule ligne de valeurs, parfait pour une vue d'ensemble rapide. Ce widget est très utile dans le cas ou l'on veut mettre seulement un jeu de données dynamiques sur la 2nd ligne, la première ligne aura la valeur du champs label dans la configuration du widget.

**Caractéristiques :**
- Organisation horizontale classique (labels en haut, valeurs en bas)
- Une colonne par clé de données
- Design avec bordures noires et en-têtes gris clair
- Largeur de colonnes fixes et équilibrées
- Parfait pour afficher plusieurs métriques sur une seule ligne
- Responsive avec ajustement automatique de la taille des polices

![Tableau Horizontal](placeholder_horizontal.png)

---

### 4. **Event Logs** (event_logs)

Un widget de type journal d'événements avec une apparence de terminal/console. Affiche l'historique des valeurs avec horodatage dans un style dark theme professionnel.

**Caractéristiques :**
- Interface style terminal (fond sombre #1e1e1e)
- Affichage de l'horodatage complet pour chaque événement
- Code couleur pour les différents éléments (timestamp, nom de clé, valeur)
- Auto-scroll vers le bas pour suivre les nouveaux événements
- Police monospace pour un look professionnel
- Support des multiples clés de données

![Event Logs](placeholder_logs.png)

---

## Comment Importer les Widgets dans ThingsBoard

### Méthode d'importation :

1. **Accéder à la bibliothèque de widgets**
   - Connectez-vous à votre instance ThingsBoard
   - Allez dans **Widget Library** (Bibliothèque de widgets)

2. **Importer le widget**
   - Cliquez sur le bouton **"+"** en bas à droite
   - Sélectionnez **"Import widget type"** (Importer un type de widget)
   - Cliquez sur **"Browse"** et sélectionnez l'un des fichiers JSON fournis :
     - `table_without_entity_name.json`
     - `widget_tableau_horizontal.json`
     - `tableau_horizontal_custom.json`
     - `event_logs.json`

3. **Confirmer l'importation**
   - Cliquez sur **"Import"**
   - Le widget apparaîtra dans votre bibliothèque de widgets

4. **Utiliser le widget**
   - Créez ou éditez un dashboard
   - Ajoutez un nouveau widget
   - Recherchez le widget importé par son nom
   - Configurez vos sources de données et clés
   - Personnalisez selon vos besoins

### Conseils d'utilisation :

- **Table Without Entity Name** : Parfait pour afficher des données de capteurs sans encombrer l'interface
- **Widget Tableau Horizontal** : Idéal pour les écrans larges ou les murs d'affichage avec alternance sur deux lignes
- **Tableau Horizontal Custom** : Excellent pour une vue synthétique avec tous les labels visibles en en-tête
- **Event Logs** : Excellent pour le monitoring en temps réel et l'historique d'événements

---

## Licence

Ces widgets conçus par moi-même sont **open source** et **libres de droits**. Vous êtes libre de :
- Utiliser ces widgets dans vos projets personnels ou commerciaux
- Modifier et adapter le code selon vos besoins
- Redistribuer et partager avec la communauté
- Contribuer avec vos améliorations

**Aucune garantie n'est fournie. Utilisez à vos propres risques.**

---

## Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :
- Signaler des bugs
- Proposer des améliorations
- Partager vos modifications
- Créer des variantes de ces widgets

---

## Support

Pour toute question ou assistance, n'hésitez pas à ouvrir une issue sur ce repository.

---

**Créé pour la communauté ThingsBoard**
