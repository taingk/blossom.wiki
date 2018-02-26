## Structure

On différencie notre CMS comme suit : 
   - front : développement sur front-office
   - back : développement sur back-office
   - home : développement sur site CMS

La structure nous sert de `tag` pour mieux comprendre où fonctionne un fichier.

## Fichier CSS

La norme sera celle-ci : `fonctionnalité.css`

Si le fichier est un template : `template.structure.css`

Si le fichier est pour une view : `structure/view.css`

Si le fichier est pour un module : `structure/module.css`

Si le fichier est général tels que `grid.css` ou `adminBar.css`, on ne renseigne pas de structure.

## Fichier JS

La norme sera celle-ci : `fonctionnalité.structure.js`

Si le fichier est général, on ne renseigne pas de structure.

## Fichier View

La norme sera celle-ci : `fonctionnalité.view.php`

Chaque fichier views appartiendra à son dossier Structure : `app/views/back/addProducts.view.php`

## Fichier Template

La norme sera celle-ci : `fonctionnalité.tpl.html`

À la fin, il n'y aura seulement que 3 fichiers templates : 
   - `front.tpl.html`
   - `back.tpl.html`
   - `home.tpl.html`

## Fichier PHP

La norme sera celle-ci : `ClassName.class.php`

*Ne s'applique pas aux fichiers views qui ont une extension php.*