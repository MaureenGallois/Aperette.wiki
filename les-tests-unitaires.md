Welcome to the Aperette wiki! (espally for unit tests)

# Utilité des test unitaires

Les tests unitaires sont à part dans la grande famille des tests car ils se placent en amont, au tout début du processus, lors des développements, contrairement aux autres tests (comme par exemple les tests d'intégrations, les tests fonctionnels, les tests d'ergonomies etc.) qui se font lorsque les développements sont terminés.

Un test unitaire permet de s’assurer du fonctionnement correct d’une partie déterminée d’une application ou d’une partie d’un programme. Il a pour objectif d’isoler le comportement de la partie de code à tester de tout facteur extérieur et de vérifier qu’il est conforme à ce qui est attendu.

Le test va donc être écrit pour tester une toute petite partie du code source, indépendamment de l’environnement qui l’entoure. Il doit être déterministe, c’est-à-dire qu’exécuté plusieurs fois, il devra toujours retourner le même résultat.

# Exemple de test unitaire

```
from django.test import TestCase

class TestAperette(TestCase):
    def test_upper(self):
        self.assertEqual('test unitaire'.upper(), 'TEST UNITAIRE')
```

Ici, le but est de vérifier si l'assertion (assertEqual) le premier élément entré en paramètre est bien égal au second paramètre. Dans notre cas, le `.upper` va mettre en majuscule la chaîne de caractère, et donc bien retourner le second paramètre. 
Pour vérifier si le test est correct, on peut le voir dans le terminal :

```
System check identified 1 issue (0 silenced).
.
----------------------------------------------------------------------
Ran 1 test in 0.003s

OK
Destroying test database for alias 'default'...
```

Le test est donc bien passé.

Regardons ce qu'il se passe si, en revanche, les éléments ne sont pas égaux :

```
System check identified 1 issue (0 silenced).
F
======================================================================
FAIL: test_upper (tests.test.Test)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/maureengallois/Epsi/Projet_Web/aperette/tests/test.py", line 5, in test_upper
    self.assertEqual('test'.upper(), 'TEsT')
AssertionError: 'TEST' != 'TEsT'
- TEST
?   ^
+ TEsT
?   ^


----------------------------------------------------------------------
Ran 1 test in 0.004s

FAILED (failures=1)

```

Il faudra donc corriger le test en conséquence.

# Pour créer et lancer des tests

## Création
Pour créer des tests, il est conseillé de créer (à la racine du projet) un répertoire que vous nommerez comme vous le souhaitez (ici dans cet exemple, le répertoire est nommé `tests`)

Ensuite, créer un ou plusieurs fichiers (dans le répertoire `tests`) commençant par `test_(nom).py`, avec (nom) le nom de la table que vous souhaiter tester.
(Par exemple, si vous possédez plusieurs tables comme Test1 et Test2, il est recommandé de créer deux fichiers différents: 
`test_test1.py` et `test_test2.py`)

Dans notre exemple, notre fichier s'appelle `test.py`.

Une fois le fichier python créé, vous pouvez écrire vos tests à l'intérieur.

## Lancement dans le terminal

Placez-vous dans un terminal, à l'endroit où se situe votre `manage.py`, afin de lancer votre commande, qui se compose comme suit:

`python manage.py test [nom du dossier qui contient les tests].[nom du fichier à tester]`

      Cette commande permet de seulement lancer un seul fichier. Il est possible de ne renseigner que le nom du dossier, pour tout exécuter d'un coup, mais il est également possible d'être plus précis. 
Si on prend notre classe(Test) et méthode du début, nous aurons donc comme commande dans le terminal: 
`python manage.py test tests.test.Test.test_upper`

Cela sert dans le cas où on ne veut pas retester toutes les méthodes d'une classe.


# Application à notre cas
Nous avons choisi de ne tester pour le moment qu'un élément dans chaque, à savoir si le nom que l'on entre dans l'objet est un string ou non.
Pour ce faire, voici un exemple avec une classe toute simple : Catégorie.
```
class CategorieTest(TestCase):
   def setUp(self):
      Categorie.objects.create(nom="petit four")

   def str_categorie(self):
      categorie = Categorie.objects.get(nom="petit four")
      self.assertEquals(categorie.nom,str(categorie.nom))
```
Analysons ce test ensemble. La méthode setUp nous permet de créer un objet dans la base de données de test, afin de l'exploiter pour notre test. La méthode sur_categorie va donc récupérer l'objet que l'on vient de créer dans la méthode setUp, et vérifier si nous avions bien une égalité entre les parties gauche et droite.

Prenons maintenant une classe avec un many to many Field.
```
class AperetteTest(TestCase):
   def setUp(self):
      aperetteCreate = Aperette.objects.create(nom="mini quiches",photo="",recette=False,proportions=1,alcoolAssocie="rum")
      categories = aperetteCreate.categories.create(nom="petit four")

   def str_aperette(self):
      aperette = Aperette.objects.get(nom="mini quiches")
      self.assertEquals(aperette.nom,str(aperette.nom))
```
Ici, l'élément complexe était d'insérer une catégorie qui est donc un many to many.
Pour ce faire, dans le setUp, nous avons dans un premier temps créé l'objet Aperette, puis créer la catégorie à part. Cela permet donc d'ajouter une catégorie à l'objet Aperette.
si vous vous demandez pourquoi on ne l'ajoute pas directement dans l'objet, je vous laisse essayer par vous même ;)
Mais tout simplement c'est parce que l'on ne peut pas ajouter une foreign key directement dans l'objet.
Le reste du code est le même que pour catégorie.

