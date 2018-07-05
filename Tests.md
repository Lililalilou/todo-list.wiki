## Que dois-je tester ?

* Est-ce que le todo apparaît bien dans la liste une fois validé?
* Si le champ est vide, la validation est-elle bien désactivée ?
* Est-ce que le todo est supprimé de la liste quand on clique sur la croix ?
* Est-ce que le focus est effectué sur le todo sélectionné lorsqu'on veut l'éditer ?
* Les modifications sont-elles sauvegardées que lorsqu'on valide avec la touche entrée ?
* Les modifications sont-elles ignorées lorsqu'on clique sur la touche ESC ?
* Lorsqu'on clique sur le chevron, tous les todos sont-ils marqués comme complétés ?
* Lorsqu'on clique à nouveau sur le chevron, tous les todos redeviennent-ils actifs ?
* Lorsqu'on clique sur un chevron, le todo souhaité est-il affecté ?
* Pour les todos complétés, le bouton "clear" nettoie-t-il efficacement toutes les entrées ?
* Lorsqu'on clique sur les différents onglets de la liste, l'affichage est-il correctement mis à jour ?
* Lorsqu'on rafraîchit la page, les données sont-elles conservées ?

## Identifier des comportements

Exemple : 

_Étant donné qu'un utilisateur saisit un todo_

_Quand le texte dépasse 1000 caractères_

_Alors le todo ne doit pas être sauvegardé_

_Et l'utilisateur doit voir un message d'erreur_


Given a user enters a value/ When user confirms the entry/ Then the input is saved.

Given the field is empty/ When user confirms the entry/ Then there is no processing data.

Given an entry saved in the database/ When user clicks the cross/ Then the entry is deleted.

Given an entry saved in the database/ When user double-clicks to edit the entry/ Then the focus is on.

Given a user edits an entry/ When user confirms the change/ Then the new value is saved.

Given a user edits an entry/ When user cancels the change/ Then the previous value is kept.

Given the list has items/ When user clicks the chevron/ Then all items are marked as completed.

Given the list has items/ When user clicks the chevron again/ Then all items become active again.

Given the list has items/ When user checks one entry/ Then only this entry is marked as completed.

Given the list has completed items/ When user clicks the clear button/ Then completed items are deleted.

Given the list has items/ When a user click a nav button/ Then the render is updated.

Given the list has items/ When the page is reloaded/ Then it shows the data.


## Ecrire des tests pour ces comportements

Exemples :

    describe("Saving a todo", function() {
        it("should throw an error if the text is over 1000 characters", function() {
            todo.length = 1200;

            expect(function() {
                todo.save();
            }).toThrowError("text is too long");
        });
    }); 

    describe("Todo removal", function() {
        describe("when user clicks the cross", function() {
            it("should delete the todo from the list", function() {
                expect(todoRemoving).toBe(true);
            };
        });
        describe("when user clicks the clear button", function() {
            it("should delete all completed todos", function() {
                expect(todoRemoving).toBe(true);
            };
        });
    });

