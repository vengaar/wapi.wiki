## Description [devel]

Les configurations sont des ensembles de valeurs prédéfini d'extra vars pour un playbook donné.

Une configuration peut ensuite être chargée depuis le formulaire de lancement du playbook, soit
* manuellement via sa sélection dans la dropdown associé
* en passant le nom de la configuration en paramètre dans l'url

La définition d'un configuration se fait dans la structure `wapi` de votre playbook sous la clef `configurations`.

Le fait de définir une configuration, fait automatiquement apparaitre la dropdown dans le formulaire.

## Comportement

Si une extra var n'est pas définie dans un configuration donnée, elle n'est pas changée par rapport la la valeur du moment.

Il existe deux valeurs particulières

* `__default__` pour prendre la valeur par défaut
* `__clear__` pour supprimer toute valeur déjà présente. Dans le cas d'un boolean, se comporte comme le `__default__`

## Exemple

* Playbook d'exemple sous git en devel [test.yml](https://github.com/vengaar/wapi/blob/devel/test/playbooks/test.yml)