# MMIStats — Statistiques MMI : tableaux de bord, marges, commerciaux et produits.

> Module Dolibarr **MMIStats** (version 1.0.1), branche `20.0`.

## Fonctionnalités

### Fonctionnalités principales

- Tableaux de bord commerciaux et produits (`commerciaux.php`, `produits.php`).
- Analyse des marges (`margin/agentMarginsEnhanced.php`) et indicateurs.

### Écrans et menus

- **Statistiques** — `/mmistats/mmistatsindex.php` (menu mmistats, droit `1`)
- **Commerciaux** — `/mmistats/commerciaux.php` (menu mmistats, droit `$user->rights->mmistats->myobject->read`)
- **Produits** — `/mmistats/produits.php` (menu mmistats, droit `$user->rights->mmistats->myobject->read`)

### Pages

- `admin/about.php`
- `admin/setup.php`
- `commerciaux.php`
- `mmistatsindex.php`
- `produits.php`

### Classes et composants

- `lib/mmistats.lib.php`

## Prérequis

- Dolibarr >= 11.0 (branche `20.0` : Dolibarr 20.0).
- Modules MMI : `mmicommon`. **`mmicommon` doit être activé en premier.**

## Installation

1. Copier le module dans `htdocs/custom/mmistats` :

   ```sh
   cd htdocs/custom
   git clone <dépôt> mmistats
   ```

2. Dans Dolibarr : **Configuration → Modules**, activer d'abord `mmicommon`, puis ce module.
3. Vérifier les permissions dans la fiche des utilisateurs concernés.

## Licence

GPLv3 ou ultérieure — voir `COPYING`. Documentation sous GFDL.

## Changelog

Voir [CHANGELOG.md](CHANGELOG.md) (évolutions datées).
