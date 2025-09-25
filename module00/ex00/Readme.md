Faille : Cross-Site-Scripting (XXS)

L'input de l'utilisateur est mis dans la var "script" qui est un script, sans echappement donc si l'utilisateur rentre du code, le HTML va l'executer.

Danger : - Se faire passer pour une personne avec son cookie.
         - Modifier la page pour recuperer des informations supplementaire (mdp par exemple)