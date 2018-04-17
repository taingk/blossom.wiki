Pour un "SELECT * FROM table" :
- Il faut instancier un objet provenant du models type Users/Products ... bah oui, on veut selectionner une entité de notre bdd ! 
- Ensuite, il faut ... lancer select() : $oUser->select();
- Il vous renvoit un tableau contenant le résultat de "SELECT * FROM users;" donc essayez de faire un print_r($oUser->select()) pour voir vos données :clin_d'œil: vous pouvez le stocker dans un tableau pour boucler dessus etc.

Pour SELECT un/des éléments en particulier avec un where type "SELECT firstname FROM users WHERE blabla = blabla":
- Il faut instancier un objet provenant du models type Users/Products ... et set un attribut avec lequel on veut faire le WHERE ! ex : $oUser->setId(1)
- Ensuite, il faut ... lancer select( array('firstname') ) : $oUser->select( array('firstname') );
- Il vous renvoit un tableau contenant le résultat de "SELECT firstname FROM users WHERE id_user = 1" donc essayez de faire un print_r($oUser->select( array('firstname') )) pour voir vos données :clin_d'œil: vous pouvez le stocker dans un tableau pour boucler dessus etc.

A NOTER > dans ce cas *$oUser->select( array('firstname') );* je demande un *array* et pas pour rien, car vous pouvez select plusieurs éléments si vous en avez besoin ! donc vous pouvez faire *$oUser->select( array('firstname', 'lastname', 'sexe') );* et cela va vous renvoyez le select de ces 3 éléments !

Et petite astuce, si vous voulez TOUT select pour un id précis :
- setId(id que vous avez besoin);
- select( array( '*' ) );
Là ca donne "SELECT * FROM table WHERE id = id";