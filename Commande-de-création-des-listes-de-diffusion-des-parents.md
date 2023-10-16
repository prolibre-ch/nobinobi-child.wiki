# Commande de création des listes de diffusion des parents

La commande `create_mailing_lists` est utilisée pour générer des listes de diffusion des parents à partir des informations des enfants. Elle prend en charge plusieurs options pour filtrer les enfants en fonction de critères spécifiques.

## Utilisation

```
docker-compose -f production.yml run --rm django python manage.py create_mailing_lists [OPTIONS]
```

## Options

- `--all` : Crée une liste de diffusion pour tous les enfants.

- `--classroom [NOM_DE_LA_SALLE_DE_CLASSE]` : Crée une liste de diffusion pour les enfants d'une salle de classe spécifique.

- `--age-group [NOM_DU_GROUPE_D'ÂGE]` : Crée une liste de diffusion pour les enfants d'un groupe d'âge spécifique.

## Exemples

1. Créer une liste de diffusion pour tous les enfants :
   ```
   docker-compose -f production.yml run --rm django python manage.py create_mailing_lists --all
   ```

2. Créer une liste de diffusion pour les enfants d'une salle de classe spécifique :
   ```
   docker-compose -f production.yml run --rm django python manage.py create_mailing_lists --classroom Classroom1
   ```

3. Créer une liste de diffusion pour les enfants d'un groupe d'âge spécifique :
   ```
   docker-compose -f production.yml run --rm django python manage.py create_mailing_lists --age-group AgeGroup1
   ```

Assurez-vous d'avoir le fichier `production.yml` présent dans votre répertoire Docker Compose et que votre configuration est correcte.

