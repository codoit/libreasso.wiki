Ce module a pour objectif de gérer les resources de l'association.

Une ressource est une propriété constitué d'un type, d'un nom, d'une valeur, d'une période de temps, d'une disponibilité et d'autres propriétés supplémentaires spécifiques à l'utilisation de l'association pour cette ressource.

Par exemple, si l'association connait au sein de ses membres 2 infographistes, alors elle peut utiliser la ressource suivante :

 * type = compétence
 * nom = infographiste
 * valeur = 2
 * disponible = oui

Si l'association a besoin de 2 infographistes pour une activité de type 'développement du site web' alors elle peut utiliser la ressource suivante :

 * type = compétence
 * nom = infographiste
 * valeur = 2
 * disponible = non
 * activité = développement de site web

Une fois les ressources définies, l'association ou les autres modules pourront indiquer s'ils peuvent répondre à la disponibilité des ressources.

Ainsi, il est possible de lier ce module à d'autres modules :

 * [[Financement]] : gère automatiquement des ressources à l'aide d'une propriété 'financement'
 * [[Adhérent]] : gère automatiquement des ressources à l'aide des propriétés 'compétences' d'un adhérent, 'cotisation' s'il y a lieu, etc.
 * [[Activité]] : gère automatiquement des ressources à l'aide d'une propriété 'activité'