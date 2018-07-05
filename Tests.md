## Identifier des comportements

Exemple : 

_Étant donné qu'un utilisateur saisit un todo_

_Quand le texte dépasse 1000 caractères_

_Alors le todo ne doit pas être sauvegardé_

_Et l'utilisateur doit voir un message d'erreur_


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


