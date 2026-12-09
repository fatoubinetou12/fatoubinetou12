# Fatou Binetou Faye | Portfolio cybersécurité

**Gouvernance, risques et conformité (GRC) · Risques IT · Résilience**

Je m'intéresse aux risques qui se traduisent en décisions concrètes : quel accès vérifier, quelle action prioriser et quelle preuve demander avant de clôturer un écart. Mon stage en risques IT chez Groupama Asset Management m'a amenée à travailler sur les revues d'habilitations et le suivi des corrections. Les projets ci-dessous sont présentés séparément de cette expérience professionnelle.

## Projets à découvrir

- **[Cyber TPRM Platform](https://github.com/fatoubinetou12/Cyber-TPRM-Platform) | Risques fournisseurs.** Application Python, Streamlit et SQLite sur 20 fournisseurs fictifs : questionnaire de sécurité, cotation des risques et suivi des corrections. Exemple : pour un fournisseur cloud coté critique, la vérification prioritaire porte sur le MFA des comptes privilégiés. La preuve attendue est un export daté indiquant leur statut MFA.
- **[Agent IA sous contrôle](https://github.com/fatoubinetou12/agent-ia-sous-controle) | Gouvernance et traçabilité.** Simulation des permissions d’un agent de support IT : accès hors périmètre bloqué, validation humaine avant un envoi externe et journal de décisions horodaté.
- **[NovaBank](https://github.com/fatoubinetou12/novabank-grc) | SMSI et contrôles ISO 27001.** Étude de cas académique : cartographie des risques, plan de traitement et contrôle de retrait des droits lors d'un départ.
- **[Solaris](#solaris--refonte-dun-si-multisite) | Audit d'architecture et continuité.** Étude de cas académique en équipe sur la modernisation d'un SI réparti entre Paris et Lyon.
- **[Cluster Hyper-V](#cluster-hyper-v--haute-disponibilité) | Résilience de l'infrastructure.** Travaux pratiques sur un cluster Windows à deux hôtes et stockage partagé.
- **[SOC open source](#soc-open-source--du-signal-au-dossier-dincident) | Traitement des alertes.** Projet de mémoire sur une chaîne de détection et de suivi des incidents.

## Solaris | Refonte d'un SI multisite

Dans ce scénario académique, l'objectif est de moderniser le réseau tout en gardant les services d'un site disponibles pendant la migration de l'autre. La démarche part de l'inventaire et des écarts relevés dans le scénario : équipements en fin de support, dépendances aux services d'infrastructure et manque de redondance sur certains composants.

| Risque étudié | Décision proposée | Preuve à demander à la recette |
| --- | --- | --- |
| Panne d'un équipement central | Prioriser la redondance sur les fonctions critiques | Compte rendu de bascule et mesures de disponibilité |
| Flux trop ouverts entre zones | Segmenter les usages et n'autoriser que les flux nécessaires | Matrice des flux et résultats des tests d'accès autorisés et refusés |
| Impossibilité de rétablir un service | Préparer un retour arrière et vérifier la restauration avant la migration | Rapport de restauration et temps de rétablissement mesuré |

**Ce que cette fiche montre :** le lien entre un constat d'audit, une décision d'architecture et sa validation. Ces actions sont des propositions du cas d'étude ; la fiche ne présente pas une mise en production réelle.

## Cluster Hyper-V | Haute disponibilité

Ce TP s'appuie sur deux hôtes Hyper-V, Active Directory et un stockage partagé iSCSI. Un volume partagé de cluster héberge les machines virtuelles et un témoin participe au quorum. La question de validation est simple : **si un hôte devient indisponible, la machine virtuelle est-elle reprise sur l'autre, et à quel moment le service redevient-il joignable ?** Le résultat se documente avec l'état du cluster, les événements horodatés et un contrôle de disponibilité du service. Le périmètre est celui d'un laboratoire, sans garantie de temps de reprise en production.

## SOC open source | Du signal au dossier d'incident

Le projet de mémoire étudie une chaîne qui relie la détection et l'analyse (Wazuh et Elastic), le suivi des dossiers (TheHive), l'enrichissement (Cortex) et l'orchestration (Shuffle). L'exemple de décision est de distinguer une alerte à investiguer d'un incident à prendre en charge : vérifier la source, chercher des événements connexes, documenter le contexte et tracer la décision. Ce projet porte sur un environnement de laboratoire.

*Aucun document interne d'employeur ni livrable collectif original n'est publié ici.*
