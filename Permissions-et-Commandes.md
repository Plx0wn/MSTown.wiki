# Commandes et Permissions

Voici la liste des commandes accompagné de leur permissions et de leur description.

### Quelques infos supplémentaire:

- **Les maires et maires fondateurs ont de base les permissions "ville.mayor")**
- **La commande /city peut substituer la commande /ville**

### Villes:
- /ville add [nom de la ville] [nom du joueur]  | city.manage | Créer une nouvelle ville.
- /ville remove [nom de la ville] [nom du joueur]  | city.manage | Supprime une ville.
- /ville mayor [nom de la ville] [nom du joueur] | city.mayor | Défini le maire d'une ville.
- /ville founder [nom de la ville] [nom du joueur] | city.mayor | Défini le maire-fondateur d'une ville.
- /ville info [nom de la ville] | city.infos | Affiche les informations d'une ville.
- /ville list | city.infos | Affiche la liste des villes.

### Résidents:
- /resident add [nom de la ville] [nom du joueur] | city.mayor | Ajoute un résident dans une ville.
- /resident remove [nom de la ville] [nom du joueur] | city.mayor | Supprime un résident d'une ville.

### Système:
- /mstown reload | mstown.admin | Recharge les configs.
