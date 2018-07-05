Dans cette section, l'attention est portée sur les différentes classes de notre application.

![schema](https://lh3.googleusercontent.com/ofd0LrufOiQnneenZIxmbekSDdq4L3OnItlX0FoCeylHji8FhpHP11CBW6r1nnpcRa17p2UWU7ga2bQS9Sag=w968-h960-rw)

Pour chaque fichier, le descriptif présente rapidement le rôle de chacun et ce que font les principales fonctions.

**app.js**

Instanciation d’un objet de la classe Todo  + appel de la fonction setView() au chargement de la page et lorsque l’ancre de l’URL est modifiée. 

* Todo(name) : déclaration de la classe Todo, qui instancie un objet pour chacune des autres classes de l’application
* setView() : appel de la méthode setView() de la classe Controller

**store.js**

Création d’une base de données et gestion de ces dernières. 

* find(query, callback) : trouver un item dans la base
* findAll(callback) : retourner l’ensemble des données
* save(updateData, callback, id) : sauvegarder
* remove(id, callback) : supprimer
* drop(callback) : afficher l’ensemble des données après refresh 

**model.js**

Création d’un modèle de données, en relation avec la classe Store.

* create(title, callback) : créer un modèle pour le stockage d’un item
* read(query, callback) : trouver et retourner un modèle dans la base
* update(id, data, callback) : mettre à jour un modèle de données
* remove(id, callback) : supprimer un modèle de données
* removeAll(callback) : supprimer l’ensemble des données
* getCount(callback) : retourner le nombre d’items

**controller.js**

Gestion du modèle et de la vue. 

* setView(locationHash) : charger et définir la vue
* showAll() / showActive() / showCompleted() : afficher les items
* addItem() : ajouter un item
* editItem(id) / editItemSave(id, title) / editItemCancel(id) : modifier un item, sauvegarder une modification ou l’annuler
* removeItem(id) / removeCompletedItems() : supprimer un item / tous les items complétés
* toggleComplete(id, completed, silent) / toggleAll(completed) : mettre à jour un item / tous, en fonction de l’état de la checkbox (terminés ou non)
* _updateCount() : mettre à jour le nombre d’items restants
* _filter(force) : afficher les éléments de la page courante en fonction des changements
* _updateFilterState(currentPage) : mettre à jour la page en fonction du filtre 

**view.js**

Affichage des données. 

* _removeItem(id) : supprimer un item
* _clearCompletedButton(completedCount, visible) : afficher le bouton « clear »
* _setFilter(currentPage) : modifier la classe du filtre sélectionné
* _elementComplete(id, completed) : modifier la classe d’un item terminé
* _editItem(id, title) : modifier les classe, focus et valeur d’un item
* _editItemDone(id, title) : modifier un item de la liste
* render(viewCmd, parameter) : afficher le rendu des éléments en fonction des événements ou modifications
* _itemId(element) : retourner l’ID d’un item
* _bindItemEditDone(handler) / _bindItemEditCancel(handler) : permettre la perte du focus quand l’édition d’un item est terminée ou annulée
* bind(event, handler) : gérer les événements de l’application

**template.js**

Définition des templates par défaut. 

* show(data) : afficher une donnée avec la template par défaut
* itemCounter(activeTodos) : afficher le compteur des items restants
* clearCompletedButton(completedTodos) : mettre à jour le texte du bouton « clear »