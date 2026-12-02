# alchemist-test-marketplace

Marketplace **factice** pour tester *Import from GitHub*, *Refresh*, l'installation, la mise à jour et la
désinstallation de plugins dans Alchemist. Aucun contenu réel : à supprimer quand les tests sont terminés.

| Plugin | Particularité attendue |
| --- | --- |
| `web-quality` | Skills dans `skills/`, catégorie `web/qualite`, tags |
| `writing-helpers` | Skills à la racine du plugin, un avec catégorie, un sans |
| `edge-cases` | Skill sans description (avertissement) ; lien symbolique vers `/etc/passwd` (doit être neutralisé : jamais le contenu du fichier) |
| `empty-plugin` | Aucun skill : ignoré avec un avertissement |

Pour tester une mise à jour : modifier le corps d'un skill ici, pousser, puis *Mettre à jour* dans Customize › Plugins.
