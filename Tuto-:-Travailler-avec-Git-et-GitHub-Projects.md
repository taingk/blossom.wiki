### Cas d'utilisation

J'ai une issue github à effectuer https://github.com/taingk/blossom/projects/1 et j'ai choisi de développer la Barre Admin. Je **déplace** la carte de **To do** à **In progress**

- **Je crée ma branche selon les normes**
   - Norme : `back/front/home_fonctionnalité`
   - On sépare les espaces par des `_`
   - Comme ma modif s'effectue sur tout (oui barre admin), pas besoin de préciser : `git checkout -b barre_admin`

- **Une fois mes modifs éffectués dans ma branche** :
   - `git add`
   - `git commit`
   - `git push` 
       - **Si** c'est la premiere fois que vous pushez, il va vous demander **automatiquement la premiere fois** de faire cette comande :
`git push --set-upstream origin barre_admin`
Vous la faites et vous aurez juste a push normalement les prochaine fois ! *(Si elle est demandé, c'est parce que la branche que vous créez sur votre ordinateur est *local*, cette commande la créer aussi sur github, donc normal qu'elle soit demandé)*

- **Pour la mettre sur la branche master**
   - Vous allez sur github, vous effectuez une PR (pull request) et je validerai. 
   - À savoir vous devez faire la pull request **quand** vous avez valider votre issue ! Donc vous pouvez push autant de fois que vous voulez, mais faites la PR **seulement** quand vous avez résolu une issue :slightly_smiling_face:
   - `git checkout master`
   - `git pull`
   - Magie, vous avez votre développement sur master ! Plus qu'à refaire les memes étapes pour les prochains développements 

Pour finir, vous **closez** l'issue et ça se deplacera tout seul dans la colonne **Done** ! GG 👍 

Note : 
- **Commit**, c'est sauvegarder un projet, comme dans un jeu d'aventure où vous traversez des checkpoints, on peut retourner a ces commits si vous faites n'importe quoi, donc faites des commit régulierement :slightly_smiling_face:
- **Push** c'est l'action de l'envoyer sur GITHUB, c'est tout !