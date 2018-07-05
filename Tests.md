## Que dois-je tester ?

* Est-ce que le todo apparaît bien dans la liste une fois saisi ?
* Est-ce que le todo est supprimé de la liste quand on clique sur la croix ?
* Est-ce que le focus est effectué sur le todo sélectionné lorsqu'on veut l'éditer ?
* Les modifications sont-elles sauvegardées que lorsqu'on valide avec la touche entrée ?
* Les modifications sont-elles ignorées lorsqu'on clique sur la touche ESC ?
* Lorsqu'on clique sur le chevron, tous les todos sont-ils marqués comme complétés ?
* Lorsqu'on clique à nouveau sur le chevron, tous les todos redeviennent-ils actifs ?
* Lorsqu'on clique sur un chevron, le todo souhaité est-il affecté ?
* Pour les todos complétés, le bouton "clear" nettoie-t-il efficacement toutes les entrées ?
* Lorsqu'on clique sur les différents onglets de la liste, l'affichage est-il correctement mis à jour ?

## Identifier des comportements

Exemple : 

_Étant donné qu'un utilisateur saisit un todo_

_Quand le texte dépasse 1000 caractères_

_Alors le todo ne doit pas être sauvegardé_

_Et l'utilisateur doit voir un message d'erreur_


Given / When / Then


## Ecrire des tests pour ces comportements

Exemple :

    describe("Saving a todo", function() {
        it("should throw an error if the text is over 1000 characters", function() {
            todo.length = 1200;

            expect(function() {
                todo.save();
            }).toThrowError("text is too long");
        });
    }); 


