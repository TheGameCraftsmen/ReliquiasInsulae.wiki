# Bonnes pratiques pour l'utilisation du tracker GitHub

* L'extension ZenHub doit être installée

* Les pipelines (colonnes) de ZenHub sont utilisés pour décrire le _statut_ des tickets
  * Tous les tickets doivent être créés dans le pipeline "Nouveau"
  * Chaque ticket du pipeline "Nouveau" doit ensuite être déplacé par un développeur (différent du créateur du ticket)
    * Soit vers le pipeline "A discuter" si la demande nécessite des précisions ou si la pertinence de la demande n'est pas certaine 
(un commentaire dans le ticket est alors attendu)
    * Soit vers le pipeline "Gelé" si le ticket a atteint un consensus parmi les développeurs
    * Soit vers le pipeline "Clos" avec un label indiquant la raison de la clôture (doublon, invalide, ...)
  * Au démarrage de chaque sprint, tous les tickets attendus pour le sprint en cours sont déplacés vers le pipeline "A traiter"
  * Quand un développeur commence à travailler sur un ticket, il le déplace vers le pipeline "En cours"
  * Quand il termine son travail, il le déplace vers "A tester"
  * Quand un testeur (différent du développeur) termine les tests, il le déplace vers "Validé"
  * Les tickets validés sont clos lorsqu'une release est produite

* Tous les tickets liés à un même thème sont regroupés dans des Epic

* Pour gérer la priorité des tickets (au sein d'un sprint, pas globalement), les parties du code impactées et le type de besoin, on utilise des labels GitHub.
  * Chaque ticket devrait avoir une et une seule priorité définie
  * Chaque ticket devrait avoir un et un seul type défini
    * Le type "bug " est réservé aux tickets pour lesquels une fonctionnalité n'a pas le comportement attendu
    * Le type "feature" est utilisé pour les demandes de nouvelle fonctionnalité
    * Le type "performance" doit être utilisé pour les fonctionnalités qui répondent au besoin mais pourraient le faire avec de meilleures optimisations ou en consommant moins de ressources
    * Le type "quality assurance" est prévu pour les demandes qui contrôlent l'intégrité des données et diminuent les risques de bugs (tests automatisés, benchmarks, ...)
  * Chaque ticket devrait impacter au moins une couche applicative (et éventuellement plusieurs)