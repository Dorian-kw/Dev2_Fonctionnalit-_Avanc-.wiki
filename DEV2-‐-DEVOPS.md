# DEV2-DEVOPS-1


Voici les trois principes qui constituent la base de DevOps, ils favorisent la collaboration, l'optimisation des processus, et une culture d'innovation. Ensemble, ils permettent de livrer des logiciels plus rapidement, avec une meilleure qualité et un plus grand impact pour les utilisateurs finaux.

## System Thinking (Pensée Systémique)

Ce principe repose sur la compréhension globale et l'optimisation de l’ensemble du système pour maximiser le flux de travail, depuis la conception initiale jusqu’à la livraison au client.

* **Favoriser un flux optimal** : Identifier et éliminer les goulots d'étranglement ou obstacles dans le système pour garantir une progression fluide du travail.

* **Éviter les défauts en aval** : Mettre l'accent sur la qualité dès les premières étapes pour minimiser les erreurs et leurs impacts à la fin du processus.

* **Optimisation globale** : Privilégier les améliorations qui bénéficient à l'ensemble du système, plutôt que des optimisations locales qui pourraient compromettre la performance globale.

* **Approche systémique** : Analyser et comprendre l'ensemble des interactions entre les différents composants pour prendre des décisions éclairées.


## Amplifier les Boucles de Feedback

Ce principe vise à intégrer des boucles de retour d’information efficaces, permettant des corrections rapides et une amélioration continue à chaque étape du cycle de vie.

* **Boucles de feedback rapides** : Mettre en place des mécanismes pour obtenir des retours d’information fréquents et précis, permettant des ajustements en temps réel.

* **Renforcement de la réactivité** : Réagir rapidement aux problèmes pour limiter leur impact sur le produit ou le service.

* **Transparence et partage des informations** : Assurer que toutes les parties prenantes disposent des données nécessaires pour améliorer les processus et résoudre les problèmes efficacement.

* **Amélioration continue** : Exploiter les retours pour affiner les processus et optimiser les résultats.



***


# DEV2-DEVOPS-2

## Le cycle devops

Le cycle **DevOps**, une méthodologie qui favorise la collaboration entre les équipes de **développement** (Dev) et d'**exploitation** (Ops), se décompose en plusieurs étapes essentielles pour garantir un processus continu, fluide et efficace, de la conception jusqu'à la mise en production.

1. **Planification (Planning)** Cette étape initiale consiste à identifier et à formaliser les besoins et exigences du projet. Elle permet de définir les objectifs, les fonctionnalités attendues, ainsi que les contraintes, comme les délais et les budgets.

2. **Développement (Code)** Les développeurs créent le code source en suivant les spécifications établies. Ce code est ensuite stocké dans un gestionnaire de version, tel que GitHub ou GitLab, pour garantir la traçabilité et la gestion des versions.

3. **Construction (Build)** Lors de cette phase, le code est transformé en un artefact exécutable (par exemple, un fichier binaire, une bibliothèque, ou un package). Ce processus peut être automatisé à l'aide de fichiers de configuration comme un fichier .yml dans GitHub Actions, afin d'assurer un environnement reproductible et fiable.

4. **Tests (Test)** Une fois la construction terminée, des tests sont exécutés pour valider le bon fonctionnement du code. Les tests automatisés, souvent configurés via des scripts comme un fichier .yml, permettent de vérifier l'intégrité et la qualité du logiciel avant de passer à l'étape suivante.

5. **Publication (Release)** Cette étape prépare le logiciel pour la mise en production. Elle inclut la création de la documentation associée, ainsi que la planification du déploiement en coordination avec les équipes d'exploitation.

6. **Déploiement (Deploy)** Le logiciel est intégré dans l'environnement de production. Un déploiement progressif est souvent réalisé dans des environnements de test pour limiter les risques avant la mise en service finale chez les utilisateurs.

7. **Exploitation (Operate)** L'application est surveillée en production pour détecter et résoudre rapidement tout problème, tel qu’un ralentissement ou une erreur. Cette surveillance est généralement automatisée grâce à des outils dédiés.

8. **Monitoring (Monitor)** Cette dernière étape consiste à collecter des retours d'expérience des utilisateurs sur la nouvelle version déployée. Ces retours sont ensuite intégrés dans un nouveau cycle DevOps, permettant d'ajouter des fonctionnalités ou d’apporter des ajustements en fonction des besoins des utilisateurs.

Le cycle DevOps, résultat de la fusion des termes **Development** et **Operations**, s’articule autour de ces étapes : planification, développement, construction, tests, publication, déploiement, exploitation, et surveillance. Chacune contribue à accélérer la livraison des logiciels tout en assurant la stabilité, la fiabilité et la satisfaction des utilisateurs finaux.