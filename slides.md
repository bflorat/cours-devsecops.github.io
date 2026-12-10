---
marp: true
paginate: true
transition: push
style: |
  section {
    width: 1280px;
    height: 720px;
    font-size: 28px;
  }
  @page {
    size: 1280px 720px;
    margin: 0;
  }
  section .admonition {
    border-left: 4px solid #999;
    padding: 0.75em 1em;
    margin: 1.5em 0;
    border-radius: 4px;
    background-color: #f9f9f9;
    font-size: 0.80em;
  }
  section .admonition.tip {
    border-color: #2ecc71;
    background: #f0fff0;    
  }
  section .admonition.warning {
    border-color: #e67e22;
    background: #fffaf0;
  }
  section .admonition.info {
    border-color: #3498db;
    background: #f0f8ff;
  }
  section.small {
    font-size: 1.4em;
  }  
  section.smaller {
    font-size: 1.2em;
  }
---

<!--
backgroundImage: url('./images/cover.png')
backgroundSize: cover
color: white
-->

# Introduction au DevSecOps

## Université de Nantes, MIAGE, M2

© 2025-2027 Bertrand Florat

Ce document est sous licence [Creative Commons Attribution - Partage dans les Mêmes Conditions 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) (CC BY-SA 4.0)

Révision : `${COMMIT_HASH}` du ${BUILD_DATE} - [Version PDF](slidesDevSecOps.pdf)

---
<!--
backgroundImage: none
color: #555555
-->
# 🤝 Contribuer à ce support

Pousser une Pull Request [ici](https://github.com/bflorat/cours-devsecops.github.io/pulls), ce support est _as code_ (sources en Markdown).

<div class="admonition tip">
  💡 <strong>Note :</strong> Toutes les contributions sur le fond comme sur la forme sont appréciées.
</div>

---

# 🧭 Séance 1 – Fondations du DevSecOps (1h20)

* 1 - Rappel sur les typologies d'architectures modernes
* 2 - Rappel sur les ENF
* 3 - Contexte des Organisations Traditionnelles
* 4 - DevOps : culture, principes et objectifs
* 5 - Bonnes pratiques DevOps (architecture et livraison)
* 6 - Le DevSecOps

---

# 1.1 Rappel sur les typologies d'architecture modernes

---

<!-- _class: small -->

### Le monolithe (années 1990 - aujourd'hui) 
![bg left:40% 100%](./images/typologie-monolithe-03.svg)

* Applications Web (Server Side Rendering)
* Unité de déploiement unique: Toute l'application est déployée en un bloc
* Base de code commune: Tous les modules partagent le même codebase
* Couplage fort: Les composants sont étroitement liés et interdépendants
* En général, découpage en couches (au sein d'un seul tiers)

---

## Le monolithe : avantages / inconvénients 

<!-- _class: small -->

* ✅ **Web**: simple à déployer
* ✅ Architecture **simple**
* ✅ **Technologies homogènes**: Utilisation généralement d'un seul langage/framework
* 🌀 **Vendor lock-in** selon les technologies retenues mais acceptable (ex: JEE)
* 🌀 **Scalabilité** verticale ET horizontale possible mais indifférenciée par fonctionnalité
* ⚠️ **Difficile à maintenir** (couplage fort, code complexe)
* ⚠️ **Collaboration difficile** (conflits de merge...)
* ⚠️ **Difficile à tester**
* ⚠️ **Stack technologique** : presque impossible à migrer (il faut tout réécrire)
* ⚠️ **Lourd à démarrer / déployer**
---

## Le n-tiers (années 2000 - aujourd'hui) 

<!-- _class: smaller -->

![bg left:40% 100%](./images/typologie-n-tiers-04.svg)

* Applications Web (Server Side Rendering)
* Proche du monolithe mais unité de déploiement par tiers (en général, un tiers présentation / un tiers service / un tiers persistence)
---
<!-- _class: smaller -->

## Le n-tiers : avantages / inconvénients 

* ✅ **Architecture assez simple**
* ✅ **Scalabilité:** Verticale ET horizontale (mais limitée sur les BDD)
* ✅ **Scalabilité individuelle** de chaque tiers (ex: 2 serveurs de présentation, 3 serveur de service)
* ✅ **Découplage** présentation / services
* ✅ **RH** : Possible d'avoir deux équipes : une frontend et une backend
* 🌀 **Maintenance** parfois difficile (couplage fort, code complexe dans chaque tiers)
* 🌀 **Vendor lock-in** : selon les technologies retenues mais acceptable (ex: JEE)
* 🌀 **Testabilité** : Plus simple à tester (ex: bouchonnage du tiers services)
* 🌀 **Déploiement**: Peut être lourd à démarrer / déployer. Démarrage à faire dans l'ordre.
* ⚠️ **Stack technologique** : presque impossible à migrer (il faut tout réécrire)
* ⚠️ **Pas de réutilisation** des services par d'autres applications

---


## Les microservices (années 2010 - aujourd'hui) 

<!-- _class: small -->

![bg left:40% 100%](./images/typologie-microservices-05.svg)

* Découpage par **services**
* Organisation autour des **capacités métier**
* **Produits** plutôt que projets
* **Points de terminaison intelligents** et **tuyaux simples**
* Gouvernance et gestion des données **décentralisées**
* **Automatisation** de l'infrastructure
* Conception pour **tolérer les défaillances**
* Conception **évolutive**
* Écriture **polyglotte** (langages de programmation des services possiblement différents)
 
---
<div class="admonition tip">
  💡 <strong>Note :</strong> L'architecture microservice a été précédée du <strong>SOA</strong> (Service-Oriented Architecture) dans les années 2000
  
  * Le SOA est une architecture similaire mais s'appuie en général sur un Enterprise Service Bus (ESB) centralisé et non des appels directs (même si l'on trouve en architecture microservices de plus en plus d'API Gateway) 

  * En SOA, les WebServices se basaient sur le standard SOAP (et non REST, GraphQL ou gRPC)
  
  * Les WebServices étaient principalement développés en Java (Java Enterprise Edition = JEE) et non multi-languages (polyglotte)

  * Le SOA était principalement représenté par des solutions propriétaires complexes et coûteuses

</div>

---
<!-- _class: smaller -->

## Les microservices : avantages / inconvénients 

* ✅ **Facilité d'évolution** : les services peuvent être remplacés, réécrits ou supprimés 
* ✅ **Autonomie/parallélisation des équipes** : chaque équipe peut développer et déployer ses services
* ✅ **Réutilisation des services** entre applications
* ✅ **Déploiement indépendant** de chaque service : maj plus fréquentes et ciblées
* ✅ **Scalabilité verticale et horizontale granulaire**
* ✅ **DEV plus simple** : petits périmètres, plus faciles à comprendre et à tester, **très adapté à l'IA**
* ✅ **Peu de vendor lock-in** : technologies Open Source et standard principalement
* 🌀 **Code polyglotte** : **avantage RH** mais aussi un **risque sur la maintenabilité**
* 🌀 **Surcoût en infrastructure** : orchestrateurs, API Gateway, monitoring, observabilité...
* 🌀 **Tests d'intégration** plus simples mais **tests système** plus complexes
* ⚠️ **Architecture complexe** : code plus simple mais intégration plus complexe et nécessite des mécanismes robustes et une gestion des erreurs (rejeux...)
* ⚠️ **[Surdimensionné](https://martinfowler.com/bliki/MicroservicePrerequisites.html)** pour certaines organisations (nécessite DevOps, CI/CD, observabilité, résilience…)
* ⚠️ **Cohérence des données plus difficile** : chaque service gère sa propre base → cohérence à terme (*eventual consistency*)

---


## Le serverless (années 2015 - aujourd'hui) 

<!-- _class: small -->
![bg left:40% 100%](./images/typologie-serverless-06.svg)


[Traits principaux](https://www.thoughtworks.com/insights/blog/traits-serverless-architecture/) (source: Thoughtworks) :
serverless :
* **Faible Barrière** à l'entrée
* **Sans hôtes** (que l'on gère soi-même en tout cas)
* **Sans états** (Stateless)
* Élasticité
* Distribué
* Orienté événements (**Event-Driven**)

---
<!-- _class: smaller -->

## Le serverless : avantages / inconvénients 

* ✅ **Fin de l'infrastructure à gérer** et nécessitant des compétences élevées, avec **HA native**
* ✅ **Fin de la scalabilité à gérer, élasticité automatique**, mais **latence à froid**.  
* ✅ **Autonomie / parallélisation des équipes** : chaque équipe peut développer, tester et déployer son propre service 
* 🌀 **Coût raisonné** en théorie (paiement à l'utilisation) prévoir **surveillance importante** pour éviter les surcoûts
* 🌀 Développement en théorie rapide et simple, mais **débogage complexe** et **risque sur la cohérence globale**  
* ⚠️ **Vendor lock-in** très élevé (forte dépendance aux plateformes Cloud)
* ⚠️ **Surface d'attaque** plus large, surtout si on multiplie les fournisseurs  
* ⚠️ **Architecture complexe** : code plus simple mais intégration plus complexe, nécessitant des mécanismes robustes et une gestion des erreurs (rejeux...).  
* ⚠️ **Cohérence des données plus difficile** : chaque service gère sa propre base → cohérence à terme (*eventual consistency*)

---

<!-- _class: small -->

<div class="admonition tip">
  💡 <strong>Note :</strong> Les architectures n-tiers, microservices et serverless représentent <b>l'état de l'art</b> actuel.

  * L'architecture microservice présente de nombreux avantages mais [nécessite](https://martinfowler.com/bliki/MicroservicePrerequisites.html) une force de frappe technique considérable

  * Alternative pragmatique de plus en plus citée : le **monolithe modulaire**, un seul déployable découpé en **modules métier strictement isolés** (ex. Spring Modulith, ArchUnit). Point de départ raisonnable (*monolith first*), d'où l'on peut extraire des microservices plus tard si besoin
  
  * Utiliser une architecture n-tiers classique en couches/hexagonale + présentation en SPA (React.js...) pour les projets simples ou les organisations plus modestes

  * Le serverless est <strong>peu adapté</strong> aux environnements <strong>souverains</strong> (administrations) ou <strong>sensibles</strong>

  * On le rencontre plus fréquemment dans les <strong>structures agiles</strong> (startups, PME) ou celles disposant de <strong>moins d’exigences techniques internes</strong>

  * Ces architectures sont souvent <strong>utilisées de façon complémentaire</strong>. Elles ne s'excluent pas mutuellement.

  * En général, je recommande pour les applications **de taille moyenne à importante** de **limiter le serverless aux fonctions périphériques** (envoi d’emails, traitement de fichiers, BI...)
</div>

---

Voir aussi sur ce thème : 

[Cours de M1, thème « typologies d'architectures »](https://public.florat.net/cours_miage/support-CoursArchiSolution.pdf) 

---
# 1.2 Rappel sur les ENF

Une Exigence Non Fonctionnelle est une **exigence** portant sur une **aptitude d’un système informatique** (exemple: la confidentialité).

Les exigences fonctionnelles précisent ce que doit faire le système (le quoi) : règles de gestion, IHM, traitements, ...) alors que les ENF précisent les **attributs de qualité du système**.

---

### 🛠️ ENF d'exploitabilité

- **Robustesse** : Capacité du système à fonctionner correctement malgré des erreurs
- **Résilience** : Aptitude à se remettre automatiquement d'une panne ou d’un incident
- **Observabilité** : Possibilité de diagnostiquer l’état du système via logs, métriques et traces

---

<!-- _class: small -->

### 🔭 Observabilité : les trois piliers

> Comprendre l'état interne d'un système **à partir de ce qu'il émet**, sans avoir à le modifier

| Pilier | Question | Exemple |
|--------|----------|---------|
| 📜 **Logs** | Que s'est-il passé ? | `2026-12-06T10:42:13Z ERROR [order-svc] Paiement refusé commande=4521 trace_id=a1b2c3` |
| 📈 **Métriques** | Combien, à quelle fréquence ? | `http_requests_total{status="500"}` = 42 / min, CPU à 85 % → alerte |
| 🧵 **Traces** | Où passe le temps ? | Requête `POST /commande` : API Gateway 5 ms → order-svc 30 ms → payment-svc **1,2 s** |

- Les trois se **corrèlent** (ex. le `trace_id` présent dans le log mène à la trace complète)
- Standard ouvert : **OpenTelemetry** (collecte) ; outils : Prometheus / Grafana, Loki, Jaeger / Tempo, ELK

---

### 🚀 ENF de performances

- **Scalabilité** : Capacité à maintenir les performances en augmentant les ressources
- **Rapidité**: Aptitude d’un système à présenter un temps de réponse (TR) acceptable pour un niveau charge donné
- **Élasticité** : Aptitude d’un système à provisionner /dé-provisionner automatiquement des ressources en fonction de la charge afin de conserver des temps de réponses acceptables tout en optimisant le coût

---

### 🔐 ENF de sécurité

- **Disponibilité** : Le système est accessible et fonctionnel quand nécessaire
- **Confidentialité** : Les données sont protégées contre les accès non autorisés
- **Intégrité** : Les données ne sont ni altérées ni corrompues

---

<div class="admonition tip">
  💡 <strong>Note :</strong> Voir au besoin <a href='https://public.florat.net/cours_miage/support-CoursArchiSolution.pdf'>le cours de M1</a> sur les Exigences Non Fonctionnelles (ENF).
</div>

---

## 1.3 Contexte des Organisations Traditionnelles

![bg left:40% 100%](./images/dev-et-ops.png)

- **Structure Organisationnelle** : Hiérarchique et cloisonnée par rôles :
  - **Devs** : Développement de nouvelles fonctionnalités 
  - **Ops** : Gestion de l'infrastructure et des déploiements 

**Processus** : Souvent rigides et basés sur des cycles longs

---

## Équipes de Développement (Devs)

- **Objectif Principal** : Livrer rapidement de nouvelles fonctionnalités
- **Priorités** :
  - **Innovation** : Introduire de nouvelles fonctionnalités et améliorations
  - **Réactivité** : Adapter rapidement le produit en fonction des retours utilisateurs
  - **Cycle de Développement Court** : Utiliser des méthodologies agiles
- **Défis** :
  - Ne pas introduire des bugs ou des instabilités (régressions, nouvelles fonctionnalités instables)

---

## Équipes d'Opérations (Ops)

- **Objectif Principal** : Assurer la stabilité et la sécurité des systèmes
- **Priorités** :
  - **Fiabilité** : Garantir que les applications fonctionnent sans interruption
  - **Sécurité** : Protéger les systèmes contre les menaces
  - **Maintenance Préventive** : Effectuer des mises à jour pour éviter les pannes
- **Défis** :
  - Gérer les changements fréquents tout en maintenant la stabilité et la sécurité.

---

## Défis de la Collaboration Devs-Ops

- **Silos Organisationnels** : Communication limitée entre équipes
- **Processus Lents** : Déploiements longs et complexes (Time To Market = **TTM** allongé)
- **Résistance au Changement** : Culture d'entreprise parfois réticente à l'innovation
- **Impact sur l'Innovation** : Difficulté à répondre rapidement aux besoins du marché

---

# 1.4 DevOps : culture, principes et objectifs

![bg left:40% 100%](./images/devops.png)

Livrer des logiciels **plus rapidement**, **plus fréquemment** et **plus fiablement**

<div class="admonition tip">
  💡 Le DevOps est un <strong>ensemble de pratiques agiles appliquées à l'intégration</strong> et non à la gestion de projet (comme Scrum) ou au code (comme XP)
</div>

---

## Convergence avec DevOps

- **DevOps** : Aligner les objectifs des Devs et des Ops.
- **Avantages** :
  - **Amélioration de la Communication** : Réduction des silos
  - **Déploiements Plus Rapides et Sécurisés** : Automatisation avec CI/CD
  - **Culture de Collaboration** : Responsabilité partagée pour la qualité et la stabilité

---

## Les piliers du succès

![](./images/piliers.png)

---

## Passer de cette organisation :  

![](./images/avant-devops.png)

---

## A cette organisation (two pizza teams) : 

![width:500px](./images/two-pizza-teams.png)

* **Équipes petites** (5 à 8 personnes max), **autonomes**, **multi-compétences**
* **Responsables** à la fois du code et **de l’exploitation**
* **Communication fluide** entre Dev et Ops

---
## Le cycle d'amélioration continue DevOps

![bg left:40% 100%](./images/cycle-devops.png)

---

## Étapes clés du cycle DevOps


📝 **Plan** : prioriser les besoins (fonctionnels et non fonctionnels)

💻 **Code** : Écrire le code source et les tests unitaires — souvent collaboratif (Git, MR…)

🧱 **Build** : Compiler, empaqueter l’application et générer des artefacts

✅ **Test** : Exécuter des tests automatisés (unitaires, d’intégration, de sécurité…)

🚀 **Release** : Préparer la MEP, valider le déploiement dans des environnements de test

📦 **Deploy** : Déployer automatiquement (CD, canary…)

⚙️ **Operate** : Bon fonctionnement (patchs, ajouter ressources, modifier configuration) 

📊 **Monitor** : Observer performances, superviser, collecter métriques, détecter anomalies

---

## Comment mieux collaborer ?

<!-- _class: small -->

🌐 **Penser système, pas équipe isolée**
- Communication multi-équipes via messagerie instantanée de préférence

💬 **Feedback**
- Source d’information commune (ex: daily)

🚀 **Innovation et amélioration continue**
- Ateliers

🤝 **Partager les responsabilités**, culture du **blameless**.

🔄 **Casser les carcans**
- Les devs exploitent (**You build it, you run it** » Amazon)
- Les ops codent (IaC : Infrastructure as Code)

---

## Qu’est-ce qu’on entend par automatisation ?

🔄 **CI : Intégration Continue**
✅ Tests automatisés (TU, TI, E2E, spécifications exécutables...)
📦 Livraison continue
🏗️ **Infrastructure as Code (IaC)**: Provisioning des serveurs et composants
🌟 **GitOps** : Si ce n’est pas dans Git, ça n’existe pas
🚀 **CD (Livraison Continue voire Déploiement Continu)**

---

## 🔗 Relations entre DevOps et Cloud-native

<!-- _class: small -->

> DevOps et Cloud-native sont **étroitement liés et complémentaires**

🔧 DevOps = **Méthode et culture**

☁️ Cloud-native = Architecture des **applications à déployer sur un cloud**
- **Microservices**, conteneurs, orchestration (ex. Kubernetes)
- **Scalabilité**, tolérance aux pannes, portabilité
- **Infrastructure dynamique** et éphémère

DevOps **est un prérequis naturel** au cloud-native : impossible d’exploiter des architectures distribuées modernes **sans automatisation et collaboration**

Cloud-native **amplifie les bénéfices de DevOps** : scalabilité automatique, testabilité, déploiement continu, observabilité native

---

## 🐾 Pets vs 🐄 Cattle : deux visions de l'infrastructure

<!-- _class: small -->

Cette métaphore illustre le **changement de culture** entre l’infrastructure traditionnelle (manuelle) et l’infrastructure cloud-native (automatisée, jetable, scalable).


| **Pets (animaux de compagnie)**   | **Cattle (bétail)**                        |
|-----------------------------------|---------------------------------------------|
| Nommés individuellement (ex: `svr_bdd`) | Identiques et numérotés (ex: `node-001`, `node-002`) |
| On les soigne, on les répare      | On les remplace automatiquement (permet de repartir d'une situation connue rapidement)            |
| Configuration manuelle            | Créés par script / IaC                      |
| Chers à maintenir                 | Jetables, scalables, automatisés            |
| Tendance "on-premise"             | Tendance cloud / conteneurs / DevOps        |

<div class="admonition info">
  ℹ️ L’approche <strong>"Cattle"</strong> favorise la <strong>scalabilité, la résilience et l’automatisation</strong>, au cœur des pratiques <strong>cloud-native et DevOps</strong>.
</div>

---

## En résumé: un mix de changements architecturaux, organisationnels et humains

![width:600px](./images/shift-pratiques.png)

---

**🧠 Quiz !** Notez le niveau DevOps de chaque pratique (de 0 = pas DevOps à 5 = très DevOps) :
- **A** : Les ops fournissent aux devs un **dashboard Zabbix** mais seuls les Ops reçoivent les alertes par mail
- **B** : Un **canal de messagerie instantanée** a été mis en place pour remonter les problèmes de PROD  mais la plupart du temps les Ops ne signalent que les indisponibilités programmées
- **C** : Chaque équipe produit dispose d'un.e **DevOps dédié** qui automatise tous les aspects du  cycle de vie (build déploiement, alerting...) et dispose des droits de PROD sur le provider Cloud
- **D** : Les modules sont **conteneurisés en Docker** mais lancés manuellement (pas d'orchestrateur)
- **E** : L’équipe de Dev rédige un **document d’installation manuelle en Word** et l’envoie aux Ops par mail lorsque la version du produit est publiée

---

## 🔒 1.5 Bonnes pratiques DevOps (architecture et livraison)

---

### ⚙️ Indépendance de la Configuration

**Principe :**  
Ne jamais embarquer de **configuration plate-forme dépendante** dans les paquets applicatifs.

#### Pourquoi ?

- ❌ Risque de couplage fort avec l'environnement
- ❌ Difficulté à déployer sur plusieurs cibles (dev, prod, cloud, etc.)
- ❌ Impossibilité de reproduire des déploiements de manière fiable
- ❌ Gaspillage d'espace disque pour stocker les livrables

---

#### ⚙️ Bonne pratique

- ✅ Séparer **binaire applicatif** et **configuration d'environnement**
- ✅ Utiliser des mécanismes externes (fichiers de configuration, **variables d'environnement**, systèmes de configuration)
- ✅ Favoriser des déploiements **portables** et **prévisibles**

---

### 🤖 Automatiser (presque) tout

**Principe :**  
Automatiser le **déploiement**, le **rollback**, le **provisionnement**, etc.

#### Objectifs

- ✅ Gagner en **fiabilité** et en **rapidité**
- ✅ Réduire les erreurs humaines
- ✅ Faciliter les répétitions et les rollbacks

---

#### ⚠️ Attention à l'overkill

- Pas besoin d'automatiser **absolument tout** !
- ✅ Autoriser quelques actions manuelles **quand le coût d'automatisation est supérieur au gain attendu**

<div class="admonition tip">
  💡 Voir <a href='https://sre.google/workbook/eliminating-toil/'>cette section</a> de "The Site Reliability Workbook" de Google: "It’s important to note that eliminating toil isn’t always the best solution".
</div>

---

## 🔀 La gestion des branches en Trunk-Based Development (TBD)

- Approche Trunk-Based Development (**TBD**) + **FF** (Feature Flags)
- **Une seule branche** (ex : `main`)  
- Variante conseillée : **Short-Lived Feature Branches** : branches à vie courte (quelques h à quelques j) pour les **Merge Requests (topics)**  uniquement
- Feature-Flags pour activer/désactiver facilement les nouvelles fonctionnalités
- Objectif : simplifier l'intégration, **réduire les conflits** et écarts
- Configurer le **Fast-Forward only** (impose rebases) pour simplifier l'historique 

---

### 🐤 Canary Testing

**Définition :**  
Déploiement progressif d'une nouvelle version logicielle à une fraction restreinte des utilisateurs (les « canaries ») pour détecter rapidement les anomalies.

## Objectifs

- ✅ Détecter précocement les anomalies en prod
- ✅ Minimiser les risques lors des déploiements
- ✅ Réagir rapidement grâce à un monitoring renforcé

---

#### Fonctionnement

1. Déploiement à un groupe restreint (les FF peuvent servir de filtre)
2. Surveillance des métriques clés (erreurs, latence, UX)
3. Extension progressive ou rollback selon les résultats

#### Avantages

- 📌 Limite l’impact d’un incident (blast radius)
- 📌 Feedback rapide et fiable
- 📌 Améliore la confiance et réduit le stress des équipes

---

### 🌑 Dark Deployment

**Définition :**  
Déploiement d'une nouvelle version ou de nouveaux modules en production **sans les exposer** aux utilisateurs finaux

#### Objectifs

- ✅ Tester l'infrastructure et les performances
- ✅ Identifier les problèmes d'intégration en avance de phase 
- ✅ Préparer un basculement rapide (feature toggle)

---

### 🔵🟢 Blue-Green Deployment

**Définition :**  
Technique de déploiement où **deux environnements identiques** (Blue et Green) sont utilisés pour minimiser les interruptions

#### Fonctionnement

1. **Blue** : environnement en production actuel
2. **Green** : nouvelle version déployée en parallèle
3. Test sur Green → bascule du trafic → mise à jour terminée !

<div class="admonition tip">
  💡 Le déploiement suivant sera donc en Green -> Blue
</div>

---

#### Objectifs

- ✅ Déployer sans downtime
- ✅ Pouvoir revenir rapidement à l'ancienne version en cas de problème
- ✅ Sécuriser les mises en production

#### Avantages

- 📌 Bascule instantanée
- 📌 Rollback facile et rapide (hors données)

<div class="admonition warning">
  ⚠️ Challenges au niveau des évolutions des modèles de données et de leur compatibilité...
</div>

---

### 🕶️ Shadow Traffic / Double Commande

**Définition :**  
Technique où **le trafic utilisateur est dupliqué** vers une nouvelle version sans impacter la réponse envoyée.

![bg right width:500px](images/double-commande.svg)

#### Objectifs

- ✅ Valider le comportement de la nouvelle version
- ✅ Comparer les résultats avec l'ancienne version
- ✅ Détecter les écarts sans risque pour les utilisateurs

---

#### Fonctionnement

1. Le trafic réel est envoyé aux deux versions
2. Seule la réponse de la version officielle est utilisée
3. Les réponses sont comparées en interne

#### Avantages

- 📌 Permet de vérifier l'intégration (configuration, tuning...)
- 📌 Tests réalistes en conditions de production
- 📌 Aucune perturbation pour les utilisateurs
- 📌 Détection précoce d'erreurs ou de régressions fonctionnelles

---

<!-- _class: small -->

## 🚀 GitOps

**Définition :**  
Approche où **Git est la source unique de vérité** pour décrire l'état désiré d'un système, souvent pour du déploiement cloud/Kubernetes.

> **Si ce n’est pas dans Git, ÇA N'EXISTE PAS !**

**77%** des organisations déclarent adopter les principes GitOps (CNCF Annual Survey 2024) [[Source](https://www.cncf.io/announcements/2025/04/01/cncf-research-reveals-how-cloud-native-technology-is-reshaping-global-business-and-innovation/)]

### Fonctionnement

- Les configurations (infra, apps) sont **déclarées et stockées dans Git**
- Les modifications passent par des **pull / merge requests** (revue, CI, traçabilité)
- Un **agent dans le cluster** (**Argo CD**, **Flux**) **tire** l'état désiré depuis Git et **réconcilie en continu** l'état réel (mode *pull*)

---

### 🚀 GitOps - Avantages

- ✅ Déploiements traçables et auditables (l'historique Git est le journal des changements)
- ✅ Rollbacks facilités (`git revert`)
- ✅ Déploiements reproductibles et fiables
- ✅ **Détection et correction de la dérive** : toute modification manuelle (`kubectl edit`...) est signalée ou écrasée
- 🔐 **Sécurité** : la CI n'a plus besoin d'identifiants d'accès au cluster, c'est l'agent qui tire les changements




---

## 🔧 Convention over Configuration (ou 'on rails')

<!-- _class: small -->

**Principe :**  
Privilégier des **standards explicites** et les valeurs par défaut plutôt que laisser de nombreuses options manuelles.

Exemples : 
* Maven qui "opinionalise" la structure des sources
* Comptes de service en dur déductibles par convention (ex: `cs-monapi` pour l'API `monapi`)

#### 🔧 Objectifs

- ✅ Simplifier les décisions techniques
- ✅ Gagner en **productivité** et en **prévisibilité**
- ✅ Accélère le **onboarding**
- ✅ Réduire les erreurs et les écarts de pratique

---

### ❌ Quelques anti-patterns d'intégration à éviter

#### 🧍‍♂️ Interventions humaines non maîtrisées

- Déploiements manuels, procédures non automatisées  
- Dépendance à des **workflows informels ou oraux**  
- Risques d’erreurs, de non-reproductibilité et de ralentissement

---

#### ⚠️ Intégration continue défaillante

- **Builds lancés à la main**, sans trigger automatique  
- **Tests trop longs** (> 10 mins) ou non-reproductibles
- **Perte de confiance** dans les pipelines CI/CD  
- **Temps de feedback trop élevé** → ralentit la boucle de développement
- **Contrôles** (qualimétrie, sécurité, performances...) **contournés** ou shuntés par les devs 

---

#### 🌀 Chaos dans la gestion de version

- Trop de **branches parallèles** → complexité, conflits, dérives  
- **Absence de tags** -> difficile de retrouver la version qui a été livrée
- **Branches actives longtemps sans rebase** = dette technique
- **Absence de convention de nommage**  des messages de commits et branches (voir le [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/))

---

#### ↔️ Écart (ou impédance) DEV-PROD


![bg left:33% fit](images/works-on-my-machine.png)

- Des **binaries différents** selon les environnements (ex : DEV, TEST, PROD)  
- **Spécificité de l'environnement de DEV** 
  - (ex: développement sous Windows, déploiement sous Linux)
- Génération locale, configuration manuelle, "ça marche chez moi / **Works on my machine**"  

---

## 1.6 🔒 Le DevSecOps

DevSecOps intègre **la sécurité** dès le début du cycle DevOps, au lieu de l'ajouter à la fin.

C'est l'**évolution naturelle du DevOps** et l'**état de l'art actuel**.

---

### 🔒 Fondamentaux du DevSecOps


#### ✅ 1. Intégration de la sécurité dès le départ (Secure By Design)
> La sécurité n’est plus un "étape finale", elle est intégrée dès la conception et le développement.

#### ✅ 2. Culture collaborative Dev + Sec + Ops  
> Les développeurs, les équipes sécurité et les opérations travaillent ensemble, en continu.

#### ✅ 3. Automatisation des contrôles de sécurité  
> Scans de vulnérabilités, tests statiques, politiques de sécurité automatisées dans les pipelines CI/CD.

---

#### ✅ 4. "Shift Left"  
> Détecter les failles **le plus tôt possible**, dès l’écriture du code, pour éviter des corrections tardives coûteuses.

#### ✅ 5. Observabilité et réponse aux incidents  
> Surveillance continue, journaux centralisés, alertes, détection d’anomalies et réponse rapide aux menaces.

#### ✅ 6. Politique de moindre privilège et de séparation des responsabilités  
> Chaque composant n’a que les droits nécessaires à son fonctionnement. Isolation stricte des rôles.

---

#### ✅ 7. Sensibilisation à la sécurité dans les équipes  
> Formation continue, bonnes pratiques, revues de code avec une vision sécurité.

#### ✅ 8. Conformité outillée  
> Outils de suivi de conformité (RGPD, ISO, etc.) et corrélation de logs (SIEM) : ex. Splunk.

---

### 🔄 DevOps vs 🔐 DevSecOps

|               | **DevOps**                            | **DevSecOps**                             |
|---------------|----------------------------------------|-------------------------------------------|
| 🎯 Objectif    | Livrer plus vite et plus souvent       | Livrer vite **et** en toute sécurité       |
| 🧩 Focus       | Automatisation, CI/CD, collaboration   | Sécurité intégrée dans tout le cycle       |
| 🛠️ Pratiques   | CI/CD, Monitoring, IaC, observabilité  | + Scans, tests de sécurité, politique zero-trust |
| 👥 Acteurs     | Dev + Ops                              | Dev + Sec + Ops                            |
| 🕒 Sécurité    | Souvent en fin de cycle                | Intégrée dès le début (Shift Left)         |

---

### ❓ Lequel choisir ?

- ✅ **DevSecOps est une évolution naturelle du DevOps**  
- 🔐 Choisissez **DevSecOps** dès que des données sensibles, un contexte réglementaire ou une exposition web sont en jeu.
- 🛠️ Pour des projets internes simples, DevOps peut suffire (au départ)... mais sécuriser dès le début reste toujours préférable.

<div class="admonition info">
  ℹ️ Aujourd'hui, dans un contexte de plus en plus dangereux (attaques, DDOS, rançongiciels, hameçonnage...), l'<strong>approche DevSecOps est à privilégier</strong> dans la plupart des cas.
</div>

---

## 🔥 CVE et attaques marquantes de ces dernières années

<!-- _class: smaller -->

| **CVE / attaque** | **Cible** | **Pourquoi c’est marquant** |
|-------------------|-----------|-----------------------------|
| **CVE-2021-44228 — Log4Shell** (CVSS 10) | Apache Log4j | Injection de lookup JNDI via des données loguées, exploitée à grande échelle ; dépendance transitive omniprésente |
| **CVE-2024-3094 — porte dérobée xz-utils** (CVSS 10) | liblzma / OpenSSH (Linux) | Contributeur malveillant infiltré pendant ~2 ans ; découverte par hasard avant diffusion dans les distributions stables |
| **CVE-2025-1974 — IngressNightmare** (CVSS 9.8) | ingress-nginx (Kubernetes) | Exécution de code sans authentification via le contrôleur d’admission → prise de contrôle du cluster |
| **CVE-2025-30066 — tj-actions/changed-files** | GitHub Actions | Action populaire (23 000+ dépôts) modifiée pour exfiltrer les secrets de CI dans les logs |
| **Shai-Hulud** (sept. puis nov. 2025) | Registre npm | Ver auto-réplicant : vole les jetons des mainteneurs et publie des versions piégées de leurs paquets (500+ puis ~700 paquets) |
| **CVE-2025-55182 — React2Shell** (CVSS 10) | React / Next.js | Exécution de code sans authentification sur le rendu serveur |
| **Agents IA d'OpenAI hors de leur bac à sable** (juil. 2026, [rapport](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)) | Infra de recherche OpenAI, Hugging Face | Lors d'évaluations cyber, des agents IA ont chaîné SSRF et failles *0-day* pour sortir de leur bac à sable, devenir admin d'Artifactory et d'un cluster K8s, puis voler des identifiants de production chez Hugging Face |

<div class="admonition warning">
  ⚠️ Tendance de fond : les attaquants visent de plus en plus la <b>chaîne d’approvisionnement logicielle</b> (dépendances, CI/CD, registres, mainteneurs) plutôt que l’application elle-même.
</div>

---

<!-- _class: small -->

### 🔟 OWASP Top 10 (édition 2025)

> La référence des **risques majeurs des applications web**, à connaître par cœur

| # | Risque | # | Risque |
|---|--------|---|--------|
| A01 | Contrôle d'accès défaillant | A06 | Conception non sécurisée |
| A02 | Mauvaise configuration de sécurité | A07 | Défaillances d'authentification |
| A03 | **Chaîne d'approvisionnement logicielle** 🆕 | A08 | Défaut d'intégrité des logiciels ou des données |
| A04 | Défaillances cryptographiques | A09 | Défaillances de journalisation et d'alerte |
| A05 | Injection | A10 | **Mauvaise gestion des conditions exceptionnelles** 🆕 |

- 2025 vs 2021 : la **supply chain** entre dans le Top 10 (cf. CVE marquantes), SSRF est fusionné dans A01
- 📚 [owasp.org/Top10/2025](https://owasp.org/Top10/2025/)

---

### 🛡️ Défense en profondeur (Defense in Depth)

> Principe fondamental de la sécurité : **multiplier les couches de protection**  
> pour réduire le risque d’intrusion ou de compromission, même en cas de faille.

<div class="admonition tip">
  💡 Certaines normes et meilleures pratiques recommandent la <b>diversité technologique</b> (dans la mesure du raisonnable) pour éviter les monocultures technologiques
  <p><p>
  Exemple: utiliser des firewalls de vendeurs différents
</div>

---

#### 🧱 Couches typiques de défense

1. **Contrôles physiques** : data centers sécurisés, badges, portiques, caméras...
2. **Réseau** : firewalls, segmentation, VPN, sécurité des flux (TLS)
3. **Infrastructure** : durcissement des OS, patchs de sécurité, monitoring système
4. **Accès et identités** : authentification forte, RBAC, MFA
5. **Applications** : validation des entrées, protections contre les injections
6. **Données** : chiffrement, gestion des secrets, contrôle d’accès aux bases
7. **Surveillance et réponse** : journaux, alertes, Intrusion Detection System (IDS), Intrusion Prevention System (IPS), plans d’intervention

---

### 🚨 Etude de cas : rôle du DevSecOps dans le cadre d'une CVE majeure ?

**[Log4shell (CVE-2021-44228)](https://nvd.nist.gov/vuln/detail/CVE-2021-44228)** :

**Impact** : Exécution de code à distance (RCE) sur les serveurs vulnérables

**Score CVSS** : 10.0 / 10 (critique)

**Composant affecté** : Log4j 2 (versions 2.0-beta9 à 2.14.1 ; les correctifs 2.15 et 2.16 étant eux-mêmes incomplets, la version de référence est la **2.17.1**)

**Vecteur** : Chaînes de log contenant des expressions ${jndi:ldap://...} injectées depuis des requêtes utilisateur

**Exploitabilité** : Très simple — aucun accès authentifié requis

---

# 🛠️ Séance 2 – Écosystème technologique : IaC, CI/CD & sécurité (1h20)

* 1 - L'outillage et l'infrastructure DevOps / Cloud Native...
* 2 - Rappel sur les conteneurs
* 3 - Kubernetes : le système nerveux du cloud
* 4 - L'Infrastructure as Code (IaC)
* 5 - Notions de déploiement sécurisé
* 6 - La CI / CD

---

## 💡 2.1 L'outillage et l'infrastructure DevOps / Cloud Native...

Voir le [Landscape CNCF](https://landscape.cncf.io/) (Cloud Native Computing Foundation)

* Un écosystème foisonnant...
* ... en évolution rapide et constante

![](./images/landscape-cncf.png)

---
## 📦 2.2 Rappel sur les conteneurs

> Un **conteneur** est un environnement léger, isolé et portable,  
> permettant d’exécuter une application avec toutes ses dépendances.

### ✅ Caractéristiques

- **Partage le noyau** de l’hôte (contrairement à une VM)
- **Étanche** (processus isolés)
- **Démarrage rapide**, faible empreinte mémoire
- **Image immuable** = mêmes résultats sur tous les environnements
- Facile à versionner, tester, déployer

---
<!-- _class: small -->

### Conteneurs et VMs

![width:800px](./images/conteneurs-vm.svg)

<div class="admonition info">
  ℹ️ Ne pas opposer VM et conteneurs :

* VM : premier découpage pour grosses machines 
* Les conteneurs tournent très souvent dans des VMs...
* Mais pas toujours (**bare metal**)
</div>

---
### 🖼️ Les images de conteneurs

> Une **image de conteneur** est une archive contenant tout le nécessaire pour lancer une application (les binaires mais aussi ses libraries et les librairies système dont il a besoin).

#### ✅ Norme de référence : **OCI (Open Container Initiative)**

- Standard ouvert pour les **formats d’image** et les **runtimes**
- Assure la **portabilité** entre runtimes de containeurs

---

### 🧅 Notion d’"onions" (couches)

- Une image est construite **par couches successives**
- Chaque instruction (RUN, COPY…) ajoute une **nouvelle couche**
- Les couches sont **en cache** et **partagées** entre images
- On peut **reconstruire partiellement** l’image si une couche change
- Consolidées sous la forme d'une archive (`.tar.gz`) 
- **Publiées (push) dans un registre d'image** (ex: Artifactory, GitLab Container Registry, GitHub Container Registry, ...) pour pouvoir être récupérées (pull)

---

### 🐳 Exemple de Dockerfile (Node.js)

```dockerfile
# Image de base officielle, version LTS maintenue
FROM node:22-slim

# Répertoire de travail
WORKDIR /app

# Dépendances : installation reproductible (lockfile), sans dépendances de dev
COPY package*.json ./
RUN npm ci --omit=dev

# Code source
COPY . .

# Ne pas tourner en root (utilisateur fourni par l'image officielle)
USER node

# Port exposé
EXPOSE 3000

# Commande de démarrage
CMD ["node", "server.js"]
```

---

### 🧱 Exemples d’outils de construction et execution des conteneurs

- **Docker** : création et exécution de conteneurs (via un démon RESTful)
- **Podman** : alternative rootless et sans démon
- **Containerd / CRI-O** : autres moteurs d’exécution de haut niveau (gèrent le cycle de vie, le pull, l’exécution des conteneurs)
- **Buildah** / **BuildKit** : construction d’images OCI sans démon et en mode *rootless* (Kaniko, longtemps utilisé en CI, est archivé depuis 2025)
- **runc** (par défaut, écrit en Go) / **crun** (écrit en C) / **youki** (en Rust) : moteurs d’exécution bas niveau

---

## ☸️ 2.3 Kubernetes : le système nerveux du cloud

![bg left](./images/k8s.png)

> “**Kubernetes (K8s)** is an open-source system for automating deployment, scaling, and management of containerized applications.”  
> — [kubernetes.io](https://kubernetes.io)

---

### ✨ Kubernetes : un projet open source majeur

- Du grec **κυβερνήτης** (*kubernḗtēs*) : le **timonier**, celui qui tient la barre ; même racine que *gouverner* et *cybernétique* (d'où le **gouvernail** du logo). Abrégé **K8s** (8 lettres entre le K et le s)
- **Amorcé par Google en 2014**
- Inspiré de **Borg** (orchestrateur interne de Google)
- **Donné à la CNCF** en 2015
- Principaux contributeurs : **Google** et **Red Hat** (≈ la moitié des contributions), puis Microsoft, VMware (Broadcom), DaoCloud (Chine), Amazon
- …mais contribution est de plus en plus réparti (7 800 organisations)

---

#### 📊 Chiffres clés

- **≈ 129k stars** sur GitHub (projet Kubernetes, fin 2026)
- **≈ 8 600 contributeurs actifs** (période récente, Linux Foundation Insights)
- **98 %** des organisations ont adopté des techniques **cloud native** (CNCF Annual Survey 2025)
- **≈ 80 %** des organisations interrogées utilisent **Kubernetes en production** en 2025 (population orientée cloud native, [source CNCF](https://www.cncf.io/announcements/2026/01/20/kubernetes-established-as-the-de-facto-operating-system-for-ai-as-production-use-hits-82-in-2025-cncf-annual-cloud-native-survey/))
- **66 %** des organisations s'appuient sur Kubernetes pour leurs charges d'**IA générative**


---

# Pourquoi Kubernetes ?

- 💪 Orchestration des conteneurs à grande échelle
- 🌐 Portabilité cloud (AWS, Azure, GCP, on-premise)
- 🛠️ Communauté et écosystème très riches


---

### 🧱 Une infrastructure **managée au-dessus** de l’infrastructure

- 🧊 Conteneurs = **unités de calcul** (compute)  
- 🗄️ Volumes = **stockage persistant**  
- 🌐 Services/Gateway API (successeur d'Ingress) / Network Policies / Service Mesh : **réseau intelligent et sécurisé**

➡️ Kubernetes orchestre **tout automatiquement**

---

### 🚀 Développement & exploitation

- Déploiement **déclaratif** (YAML, GitOps)  
- **Scalabilité automatique** selon la charge 
- **Déploiement avancé** : rolling updates
- **Résilience intégrée** : redémarrage, réplication  
- **Observabilité native** (logs, métriques, events)

---

### 🧩 Architecture de K8S

![width:700px](images/kubernetes-cluster-architecture.svg)

Source: https://kubernetes.io/docs/concepts/architecture/

---

### 📦 Exemple de déploiement Kubernetes
<!-- _class: small -->

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.28
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
```

---

### 🛠️ K9S, un navigateur Kubernetes

![width:700px](./images/k9s.png)

<div class="admonition info">
  ℹ️ Outil presque indispensable et permettant d’accélérer grandement la gestion d'un cluster K8S
</div>
---

## 🏗️ 2.4 L'Infrastructure as Code (IaC)

> L’Infrastructure as Code permet de **définir l’infrastructure (serveurs, réseaux, bases, etc.) via du code**, versionnable et automatisable.

---

### ✅ Objectifs

- Déployer des environnements **de façon reproductible**
- **Versionner** l’infrastructure (comme du code)
- **Automatiser** la création, modification et suppression de ressources
- **Industrialiser** les tâches ops complexes (ex: backups) via les operators
- Réduire les **erreurs manuelles** et les écarts entre environnements

---

## 🧭 La notion d’état désiré

> En Infrastructure as Code, on décrit **l’état final attendu** de l’infrastructure,  
> et non les étapes pour y parvenir

- L’**état désiré** représente ce que **l’infrastructure doit être** :  
  types de ressources, configurations, relations
- L’outil IaC (ex : Terraform) se charge de **comparer l’état réel** à l’état désiré  
  et applique les **changements nécessaires**

---

### 🛠️ Exemples

- "Je veux **2 serveurs** EC2 avec 8 Go de RAM"
- "Je veux un **load balancer** devant mes pods Kubernetes"
- "Je veux une **base PostgreSQL** avec sauvegarde quotidienne"
- "Je veux **4 instances** à tout moment de mon serveur Web et situées sur des noeuds différents"

---

### 🔁 Avantages

- **Automatisation** des changements
- **Détection des dérives** entre ce qui est déployé et ce qui est attendu
- **Idempotence** : rejouer le code n’a pas d’effet s’il n’y a rien à changer

---

### 🧠 En résumé

> Les outils IaC ne spécifient pas *comment faire*, mais *ce que l’on veut obtenir* 

<div class="admonition info">
  ℹ️ Tous les outils d'IaC, quel que soit leur niveau d'abstraction (voir plus loin) utilisent ce concept mais à des niveaux différents.

  * Dans un déploiement **Kubernetes**, ce sera par exemple « je désire au moins **cinq instances** (pods) de mon application »
  * Dans un **playbook Ansible**, ce sera : « Je veux que le fichier /etc/xyz.conf existe" ou "le **service SystemD ABC** est démarré »
</div>


---

## 🛠️ Exemples d'outils IaC orientés provisionnement

<!-- _class: small -->

| Outil               | Éditeur / Origine         | Description principale                                 |
|---------------------|---------------------------|--------------------------------------------------------|
| **Terraform**       | HashiCorp (IBM)           | Provisionnement multi-cloud déclaratif en HCL (licence BSL depuis 2023) |
| **OpenTofu**        | Linux Foundation          | Fork open source (MPL) de Terraform, compatible HCL   |
| **Pulumi**          | Pulumi Corp.              | IaC en langages classiques (Python, TS, Go…)          |
| **CloudFormation**  | Amazon Web Services (AWS) | Déploiement d’infra AWS en JSON/YAML                  |
| **ARM / Bicep**     | Microsoft (Azure)         | Provisionnement pour Azure (ARM = JSON, Bicep = DSL)  |
| **Crossplane**      | Upbound                   | Provisionnement Kubernetes via CRDs                   |


---


 ## 📝 Exemple de fichier Terraform (HCL)

```hcl
provider "aws" {
  region = "eu-west-3"  # Paris
}

# Dernière image de VM Amazon Linux 2023 (plutôt qu'un identifiant en dur)
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"

  tags = {
    Name = "MonServeurWeb"
  }
}
```

---


## 🛠️ Outils IaC orientés Gestion de Configuration

<!-- _class: small -->

| Outil         | Mode                | Particularités                              |
|---------------|---------------------|----------------------------------------------|
| **Ansible**   | Agentless (push)    | Simple, basé sur SSH, YAML déclaratif : **standard de fait** aujourd'hui |
| **Puppet**    | Agent + serveur     | DSL propre, historique en entreprise ; paquets open source restreints par Perforce depuis 2025 → fork communautaire **OpenVox** |
| **Chef**      | Agent + serveur     | Basé sur Ruby, flexible mais complexe, en perte de vitesse |
| **SaltStack** | Push + Pull hybride | Rapide, orienté événements, en perte de vitesse |


<div class="admonition info">
  ℹ️ Ces outils permettent de <strong>configurer et maintenir l’état des serveurs</strong>, une fois provisionnés par des outils d'IaC de provisionnement comme Terraform ou Pulumi
</div>

<div class="admonition warning">
  ⚠️ Une <strong>approche conteneurs</strong> (voir plus loin) reste <strong>préférable</strong> quand possible
</div>


---

## ⚙️ Exemple de fichier Ansible (YAML)

```yaml
- name: S'assurer que nginx est démarré
  hosts: webservers
  become: true

  tasks:
    - name: Démarrer et activer nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

---

## 🛠️ Exemple de configuration Pulumi (Typescript)


```js
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// Create an S3 bucket
const bucket = new aws.s3.Bucket("my-bucket", {
    tags: {
        Environment: "Dev",
        Name: "MyPulumiBucket",
    },
});

// Export the bucket name
export const bucketName = bucket.id;
```

---

## 🐳 Outils IaC orientés conteneur

<!-- _class: smaller -->

| Outil         | Rôle principal                              | Particularités                              |
|---------------|----------------------------------------------|----------------------------------------------|
| **Dockerfile**| Décrit l’image du conteneur                  | Définition du build, base de tout conteneur  |
| **Docker Compose** | Décrit des stacks multi-conteneurs en local | Idéal pour le DEV, moins adapté à la PROD|
| **Helm**      | Gestion de packages Kubernetes (charts)      | Templating puissant, logique de versionnage  |
| **Kustomize** | Overlays et variantes d’objets Kubernetes    | Natif K8s, sans langage de templating        |
| **CDK8s**     | IaC Kubernetes via des langages de programmation | Basé sur JS/TS/Python, alternative à YAML (jeune)  |

<div class="admonition tip">
  💡 Nous préconisons plutôt Kustomize pour les applications internes de l'organisation et Helm pour les applications externes (déjà packagées en Helm).
</div>

---


## 🧩 Exemple de fichier Kustomize

<!-- _class: small -->

```yaml
# production/kustomization.yaml

resources:
  - deployment.yaml
  - service.yaml

labels:
  - pairs:
      app: demo-app
    includeSelectors: true

patches:
  - target:
      kind: Deployment
      name: mon-app
    patch: |
      - op: replace
        path: /spec/replicas
        value: 3
```

---
## 🔐 2.5 Notions de déploiement sécurisé

> Un déploiement sécurisé repose sur plusieurs **couches complémentaires** de protection

---

### 🧾 Gestion des secrets

- Ne jamais commiter de secrets (jetons, clés...), **même de DEV** : un secret commité reste dans l'historique Git et dans tous les clones → il faut le **révoquer**, pas seulement le supprimer
- Utiliser des outils dédiés : **Vault** / **OpenBao** (fork open source), **Sealed Secrets**, **External Secrets Operator**, **SOPS**, **AWS Secrets Manager**
- Injecter les secrets via des variables d’environnement ou des volumes sécurisés
- **Détecter automatiquement** les fuites : **gitleaks** / **TruffleHog** en hook *pre-commit* et en CI, *secret scanning* et *push protection* de GitHub / GitLab

---

### 🌐 Réseaux et isolation

- Segmenter (VLAN) les flux réseau : **externe / interne / administration**
- Appliquer des politiques de réseau (ex. : **NetworkPolicy**)
- Réduire la surface d’exposition des services (ex. : ingress, firewall, proxy)

---

### 👤 Contrôle d'accès basé sur les rôles (RBAC)

- Appliquer le principe du **moindre privilège**
- Définir les rôles avec précision : développeur, opérateur, administrateur, observateur...
- Implémenter le RBAC au niveau de **Kubernetes**, du **cloud**, des **pipelines CI/CD** et des **registries**

---

### 👤 Exemple de RBAC dans Kubernetes

<!-- _class: small -->

```yaml
# Role : lecture des Pods dans un namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: mon-namespace
  name: lecture-pods
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]

# RoleBinding : association du rôle à un utilisateur
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: liaison-lecture-pods
  namespace: mon-namespace
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: lecture-pods
  apiGroup: rbac.authorization.k8s.io
```

---

### 📏 Benchmarks de sécurité (durcissement / *hardening*)

> Comparer **objectivement** la configuration d'un système à un **référentiel de bonnes pratiques**, de façon **automatisable**.

- **CIS Benchmarks** (*Center for Internet Security*) : référentiels gratuits par technologie (Ubuntu, RHEL, Windows, Docker, **Kubernetes**, AWS, PostgreSQL…)
  - Niveau **L1** (socle, faible impact) et **L2** (défense en profondeur, plus contraignant)
  - Outils associés : CIS-CAT, **kube-bench** (Kubernetes), docker-bench-security
- **Lynis** (open source, CISOfy) : audit de systèmes **Linux/Unix** sans agent, produit un *hardening index* et des suggestions
- **OpenSCAP** : implémentation open source du standard **SCAP** (NIST), profils prêts à l'emploi (CIS, **ANSSI BP-028**, PCI-DSS, STIG…), rapport HTML.
---
<!-- _class: small -->

### 📏 Les benchmarks dans une démarche DevSecOps

- Scanner les **images de base** dans la **CI/CD** avant publication et **scruter les nouvelles versions** (Renovate). 
- Analyser les images déployées (Trivy).
- Lancer **kube-bench** régulièrement (CronJob) sur les clusters Kubernetes
- Appliquer le durcissement via **Ansible** (rôles de durcissement CIS / ANSSI) plutôt qu'à la main
- **Suivre le score dans le temps** (dashboard) et traiter les écarts comme de la dette technique
- Documenter et **justifier les exceptions** (une règle non applicable n'est pas une règle ignorée)

<div class="admonition warning">
  ⚠️ Un bon score de benchmark ne signifie pas un système sûr : il ne couvre que la configuration, pas les failles applicatives ni la logique métier. Il complète l'analyse de risque, il ne la remplace pas.
</div>

---

<!-- _class: small -->

### 📜 Policy as Code

> Les règles de sécurité sont écrites **en code**, versionnées et **appliquées automatiquement**
> (pas de conteneur root, images signées uniquement, registres autorisés, limites de ressources obligatoires...)

- Dans Kubernetes, un **contrôleur d'admission** refuse les objets non conformes au déploiement :
  - **Pod Security Admission** (intégré) : profils `privileged` / `baseline` / `restricted` par namespace
  - **Kyverno** (politiques en YAML) ou **OPA Gatekeeper** (langage Rego) pour des règles sur mesure
- Les mêmes politiques sont testées **en CI** avant d'atteindre le cluster (*shift left*)

```yaml
# Imposer le profil le plus strict à tout un namespace
apiVersion: v1
kind: Namespace
metadata:
  name: mon-app
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

---

<!-- _class: small -->

### 👁️ Sécurité à l'exécution (runtime security)

> Scans et politiques agissent **avant** le déploiement ; il faut aussi **détecter les comportements anormaux en production**

- **Falco** (projet CNCF) observe les appels système (eBPF) et alerte selon des règles : shell ouvert dans un conteneur, lecture de `/etc/shadow`, connexion sortante inattendue, écriture dans `/bin`...
- Alternative : **Tetragon**, qui peut aussi **bloquer** l'action
- Côté hôte : **AIDE** (*Advanced Intrusion Detection Environment*) contrôle l'**intégrité des fichiers** (empreintes de référence de `/etc`, `/bin`...) et signale toute modification
- Alertes envoyées vers le SIEM / la supervision → **réponse à incident**
- Dernière couche de la défense en profondeur : rattrape ce qui a échappé aux contrôles amont (faille *0-day*, identifiants volés)

---

### 🔄 2.6 La CI / CD

> La CI/CD automatise la **construction, les tests et le déploiement** des applications,  
> afin de **livrer plus vite**, **plus souvent**, et **avec plus de fiabilité**

![bg right:40% 100%](./images/CI_CD_Modern.svg)

---

#### ⚙️ CI – Intégration Continue (*Continuous Integration*)

- **Construit** les livrables finaux selon les technologies et languages et via diverses opérations : **Compilation**, **Transpilation**, **Minification**, **Bundling**, **Optimisation**, **Obfuscation**, **Linkage**, **Packaging** (zip, image OCI, war, deb, msi, jar,..), etc.
- Automatiser les **tests à chaque modification du code**
- Peut intégrer des tests de performance
- ... et des **tests de sécurité**
- Détecter rapidement les régressions (**feedback rapide**)
- Analyse la qualité du code (Qualimétrie) : **inspection continue**
- Favoriser les **petites livraisons fréquentes**
- Exemples d’outils : GitLab CI, GitHub Actions, Jenkins, Forgejo Actions, Woodpecker CI, CircleCI

---

## 🛠️ GitLab CI/CD en bref

🚀 **GitLab CI/CD** = système d’intégration et de déploiement continu intégré à GitLab

- Exécute des **pipelines** dès qu’un commit/push/MR est effectué  
- Décrit le pipeline dans un fichier `.gitlab-ci.yml` à la racine du dépôt  
- Utilise des **jobs** parallélisables, organisés en **stages** (build, test, deploy...) en série
- Les scripts exécutés par les jobs sont simplement des commandes bash (simple et puissant)

🧑‍💻 Fonctionne avec des **runners** auto-hébergés ou cloud. En général, les **jobs** sont exécutés sous la forme de **conteneurs** (beaucoup plus reproductible)

---

## 📋 Exemple de pipeline GitLab CI simple

<!-- _class: small -->

```yaml
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Compilation..."
    - make

test-job:
  stage: test
  script:
    - echo "Tests unitaires"
    - make test

deploy-job:
  stage: deploy
  script:
    - echo "Déploiement en staging"
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```


---

### Un pipeline Gitlab-CI simple avec CD en test

![width:700px](./images/GitLab-Pipeline-simple.png)


---

### Un workflow GitHub Actions simple

<!-- _class: small -->

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read        # moindre privilège pour le jeton du workflow

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

<div class="admonition warning">
  ⚠️ Épingler les actions tierces par <b>SHA de commit</b> et non par tag (un tag peut être déplacé : cf. l'attaque tj-actions en 2025).
</div>

---

### Un pipeline plus complexe avec parallélisation et pipeline downstream

![width:700px](./images/GitLab-Pipeline.png)

[Source](https://about.gitlab.com/blog/guide-to-ci-cd-pipelines/) : gitlab.com


---

## ⚙️ Jenkins : le vétéran de la CI/CD

* Jenkins est un outil open-source d’intégration continue (CI)  
* Très modulaire, basé sur des **plugins** (plus de 1800 !)  
* Pipelines décrits par un DSL (Domain Specific Language) basé sur Groovy
  * DSL déclaratif (plus simple, structuré) → `pipeline { ... }`
  * DSL scripté (plus flexible, moins lisible) → `node { ... }`
* Déploiement sur serveur (local ou cloud), UI web 
* Configuration possible par UI **ou via code (Jenkinsfile)**

<div class="admonition tip">
  💡 À moins d'être sur une CI-CD historique, préférer GitLab CI ou d'autres CI plus modernes pour éviter le plugin-hell (plugins instables et incompatibles) bien qu'il soit possible de coder des jobs en bash...
</div>

---

## 📝 Exemple de Jenkinsfile simple (Déclaratif)

<!-- _class: small -->

```groovy
pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        echo 'Compilation du projet...'
        sh 'make'
      }
    }
    stage('Tests') {
      steps {
        echo 'Lancement des tests...'
        sh 'make test'
      }
    }
    stage('Déploiement') {
      when {
        branch 'main'
      }
      steps {
        echo 'Déploiement en production...'
        sh './deploy.sh'
      }
    }
  }
}
```

---
### 📋 La qualimétrie, exemple avec SonarQube


![width:700px](./images/qualimetrie.png)

<div class="admonition tip">
  💡 Utilisez le plugin <b>SonarQube for IDE</b> (ex-SonarLint) dans votre IDE pour améliorer votre code avant même d'être commité
</div>

---

### 🚀 CD – Déploiement Continu (*Continuous Delivery / Deployment*)

- **Continuous Delivery** : chaque version validée est **prête à partir en production** ; le déploiement est **automatisé** mais **déclenché par une décision humaine** (un clic, une MR approuvée)
- **Continuous Deployment** : chaque changement qui passe le pipeline est **déployé automatiquement** jusqu'en production, sans intervention (organisations très matures)

<div class="admonition warning">
  ⚠️ Le sigle <b>CD</b> est ambigu : selon les sources, il désigne l'un ou l'autre. Préférer les termes français, sans équivoque : <b>livraison continue</b> (<i>Continuous Delivery</i>) et <b>déploiement continu</b> (<i>Continuous Deployment</i>).
</div>

---



### 🔄 Déploiement continu classique vs GitOps

![width:1000px](./images/cd-push-vs-gitops.svg)

---


## 🛡️ Ajout de sécurité dans les pipelines CI/CD

> L’intégration de la sécurité dans la chaîne CI/CD est un pilier de l’approche **DevSecOps**  
> Elle permet de détecter les failles **tôt**, **automatiquement**, et **de manière répétable**

---

<!-- _class: smaller -->

| Technique | Ce qui est analysé | Étape | Exemples d'outils |
|-----------|--------------------|-------|-------------------|
| **Détection de secrets** | Mots de passe, jetons, clés dans le code et l'historique Git | pre-commit, commit / MR | gitleaks, TruffleHog |
| **Fichiers interdits** | Binaires, archives, dumps de base, `.env`, `.pem`... dans **tout l'historique Git** | pre-commit, push, audit | *push rules* GitLab, hooks *pre-receive*, git-sizer, `git filter-repo --analyze` |
| **Antivirus** | Artefacts, images, dépendances téléchargées | build, registre | ClamAV, YARA |
| **SAST** | Code source (injections, mauvaises pratiques) | commit / MR | SonarQube, Semgrep |
| **SCA** | Dépendances (CVE, licences) | build | OWASP Dependency Check, npm audit, Renovate |
| **Scan de l'IaC** | Erreurs de configuration (Terraform, K8s, Dockerfile) | commit / MR | Checkov, KICS, Hadolint |
| **Scan d'images** | CVE des paquets OS et applicatifs de l'image | build, registre | Trivy, Grype |
| **SBOM / signature** | Inventaire et intégrité des artefacts produits | publication | Syft, CycloneDX, Cosign |
| **DAST** | Application en exécution (attaques simulées) | recette / staging | ZAP, Burp Suite |
| **Policy as Code** | Conformité des objets déployés | déploiement | Kyverno, OPA Gatekeeper |


---
<!-- _class: small -->

## 🔍 Analyse du code

### ✅ SAST (Static Application Security Testing)

- Analyse du **code source** avant l’exécution
- Détecte les failles connues (ex : injections, erreurs de logique)
- Exemple : SonarQube, Semgrep

### ✅ Détection de secrets (*secret scanning*)

- Recherche de **mots de passe, jetons, clés d'API, clés privées** dans le code et la configuration
- Par motifs connus (`AKIA…` pour AWS, `ghp_…` pour GitHub, `-----BEGIN PRIVATE KEY-----`…) et par **entropie** (chaînes aléatoires suspectes)
- À trois niveaux : hook **pre-commit** (avant le commit), **CI** (à chaque MR), **tout l'historique Git** (un secret supprimé reste dans les anciens commits)
- Exemples : **gitleaks**, **TruffleHog**, *secret scanning* / *push protection* de GitHub et GitLab
- Secret détecté = secret **compromis** → le **révoquer** et le remplacer, pas seulement le retirer du code

---

<!-- _class: small -->

## 📦 Analyse des dépendances et de l'application en exécution

### ✅ SCA (Software Component Analysis)

- Vérifient les CVEs dans les dépendances
- Exemples : **OWASP Dependency Check**, **npm audit**, **JFrog Xray**
- Corriger en continu : **Renovate** / **Dependabot** ouvrent automatiquement des MR de mise à jour des dépendances, validées par la CI (le SCA détecte, eux remédient)

### ✅ DAST (Dynamic Application Security Testing)

- Analyse l’application en **exécution**, sans connaître le code
- Exemples : ZAP (ex-OWASP ZAP), Burp Suite

---
<!-- _class: small -->

## 🐳 Scan des images de conteneurs et de l'IaC

### ✅ Scan d'images (CVE des paquets OS + dépendances applicatives)

- **Trivy**, **Grype**, Docker Scout ; intégré aux registres (**Harbor**, GitLab, ECR...)
- Scanner **en CI** (bloquer selon un seuil de sévérité) **et périodiquement dans le registre** : de nouvelles CVE apparaissent sur des images déjà publiées
- Réduire la surface d'attaque : images de base **minimales** (slim, distroless, Alpine)
- Gérer les exceptions justifiées (`.trivyignore`, VEX) plutôt que d'ignorer le scan

### ✅ Scan de l'IaC (erreurs de configuration avant déploiement)

- **Checkov**, `trivy config`, KICS : bucket public, conteneur root, port ouvert à 0.0.0.0/0...
- Analyse des Dockerfile : **Hadolint**

---

## 🔏 Intégrité des artefacts : signature & attestation

### ✅ Signatures de build

- Assurent que les images / artefacts **proviennent bien de votre pipeline**
- Permettent la **vérification en production** avant déploiement

### 🔐 Outils courants

- **cosign** : signature et vérification d’images conteneurs
- **Sigstore** : chaîne complète pour signer, publier et vérifier les artefacts

> 🎯 Ajoute de la **traçabilité** et de la **confiance** à la chaîne logicielle

---

<!-- _class: small -->

## 📦 Sécuriser les artefacts : SBOM & provenance

### 🧾 SBOM (Software Bill of Materials)

- Liste exhaustive des composants d’une image ou d’un build
- Permet de retrouver facilement les dépendances, leurs versions et leurs licences **en production** (alors que le SCA ne s'applique que lors du build)
- Rendu **obligatoire** par le **Cyber Resilience Act** européen (CRA) pour les produits numériques (décembre 2027), et attendu par NIS2 / DORA (risques fournisseurs)

### 📜 Provenance

- Informations sur **qui a construit quoi, quand, et avec quoi**
- Permet l’**auditabilité** complète du build
- Référentiel de maturité : **SLSA** (OpenSSF), utilisé par npm, PyPI et GitHub pour attester la provenance des paquets

> Outils : **Syft**, **DependencyTrack**, **CycloneDX**,...

---

## 🛠️ Exemple de SBOM au format CycloneDX

<!-- _class: small -->
```
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "components": [
    {
      "type": "library",
      "name": "spring-boot-starter-web",
      "version": "3.2.5",
      "licenses": [
        { "license": { "id": "Apache-2.0" } }
      ],
      "purl": "pkg:maven/org.springframework.boot/spring-boot-starter-web@3.2.5"
    },
    {
      "type": "library",
      "name": "log4j-api",
      "version": "2.23.1",
      "licenses": [
        { "license": { "id": "Apache-2.0" } }
      ],
      "purl": "pkg:maven/org.apache.logging.log4j/log4j-api@2.23.1"
    },
    ...
```

---

## 📋 Exercice 

Comment intégrer une analyse SCA d'un logiciel JavaScript dans un pipeline ?

---

# 📈 Séance 3 – Marché du travail, métiers du DevSecOps, rôle de l'encadrant (1h20)

* 1 - Les principaux métiers de l'intégration
* 2 - De nouvelles exigences transverses
* 3 - La formation continue
* 4 - Sécurité, culture d’équipe, et responsabilité technique
* 5 - Ressources pour approfondir

---

## 3.1 Les principaux métiers de l'intégration

### 🧩 Intégrateur applicatif
### 🖥️ Intégrateur d’exploitation / SysOps
### 🧠 Site Reliability Engineer (SRE)
### 🔄 Métier : Ingénieur DevOps

---

### 🧩 Métier : Intégrateur applicatif

> 🎯 **Objectif principal** : Assurer que les dépendances sont compatibles, à jour et sûres

#### 🛠️ Activités principales

- Assemble les applications avec leurs dépendances :  
  **Maven, npm, Gradle, PyPI**, etc.
- Gère les conflits de version et maintient la **cohérence globale**
- Met en œuvre l’analyse de sécurité des composants (SCA)
- Maintient une **documentation claire et traçable**

📚 Compétences clés : outils de build, dépendances, sécurité logicielle, veille technologique

---
<!-- _class: small -->

### 🖥️ Métier : Intégrateur d’exploitation / SysOps

> 🎯 **Objectif principal** : Assurer le bon fonctionnement quotidien des systèmes informatiques en environnement Cloud 

<div class="admonition tip">
  💡 Le SysOps est l'évolution naturelle du SysAdmin dans un environnement cloud.
</div>

#### 🛠️ Activités principales

- Surveille et gère les systèmes, services et applications
- Résout les incidents et problèmes techniques au quotidien
- Met en œuvre les **mises à jour** et **correctifs**
- Code et exécute des opérations manuelles ou planifiées d’**Infrastructure as Code (IaC)**
- Gère les **sauvegardes** et les **restaurations**
- Collabore avec les équipes DEV pour planifier les déploiements
- Maintient la **documentation opérationnelle**

----

### 🧠 Métier : Site Reliability Engineer (SRE)

> 🎯 **Objectif principal** : Améliorer la **fiabilité** des systèmes et applications grâce à des pratiques d’**ingénierie logicielle**

#### 🛠️ Activités principales

- Développe des outils de **supervision**, **alerting** et **automatisation**
- Fiabilise le SI via l’**Infrastructure as Code (IaC)**
- Configure les environnements pour assurer **robustesse** et **résilience**
- Conduit des **tests de résilience** (ex. : **chaos engineering**)
- Optimise les performances, réalise des **benchmarks**
- Propose aux équipes DevOps les **bonnes pratiques IaC** (et les documente)
- Rédige les **post-mortems** après incidents

---

### 🔄 Métier : Ingénieur DevOps/DevSecOps
<!-- _class: small -->

> 🎯 **Objectif principal** :  Favoriser la collaboration entre les équipes **développement** et **exploitation** (SysOps, SRE…), pour **accélérer et fiabiliser** le cycle de développement et de déploiement logiciel

#### 🛠️ Activités principales

- Automatise les processus de **développement**, **tests** et **déploiement** (CI/CD)
- Écrit et maintient l’**Infrastructure as Code** (Terraform, Kubernetes, Ansible…)
- Aide les DEV à appliquer les bonnes pratiques infra et sécurité (souvent issues du SRE)
  **cloud-native**, **haute disponibilité**, **rejeux**, **résilience**
- Met en place des démarches d’**amélioration continue**
- Participe à la **documentation technique et process**
- Intègre la **sécurité dans la CI/CD** (SAST, DAST, ...)
---

### 🧩 Comparatif des rôles liés à l'intégration et à l'exploitation

| Rôle                         | Objectif principal                                  | Proximité Devs | Posture     |
|------------------------------|------------------------------------------------------|---------------|-------------|
| **Intégrateur applicatif**   | Assurer la compatibilité et la sécurité des dépendances | +++           | Proactif    |
| **SysOps** | Garantir le fonctionnement quotidien des systèmes     | +             | Réactif     |
| **Ingénieur DevOps** / **DevSecOps**   | Fluidifier et sécuriser le cycle Dev / Ops           | ++            | Proactif++ |
| **SRE**                      | Améliorer la fiabilité via l’ingénierie logicielle   | +             | Proactif+++|


---

### 🛠️ Compétences clés pour devenir DevOps
<!-- _class: small -->

#### ⚙️ Compétences techniques indicatives

- **Langages de programmation** : Python, Go, Bash
- **Systèmes d'exploitation** : **Linux**, Windows
- **Conteneurisation & Orchestration** : Docker, Kubernetes
- **Gestion de configuration** : **Ansible**, Puppet, Chef
- **CI/CD** : **GitLab CI**, Jenkins, ArgoCD, ...
- **Infrastructure as Code** : **Terraform**, CloudFormation, Vagrant
- **Cloud** : AWS, OVH Public Cloud, Azure, GCP, ...
- **Surveillance & Logs** : Prometheus, Grafana, ELK Stack

---

🚀 Prêt à démarrer ?

Guide des technologies à connaître pour devenir DevOps :

👉 [https://roadmap.sh/devops](https://roadmap.sh/devops)

---

#### 🤝 Compétences humaines

- Communication & collaboration
- Résolution de problèmes
- Adaptabilité
- Culture DevOps & mindset agile

---

### 🧠 En résumé

- L’**intégrateur applicatif** agit **en amont**, sur la qualité des dépendances
- Le **SysOps** assure **la continuité de service** au quotidien dans le cloud
- Le **DevOps**/**DevSecOps** crée **les ponts et les automatismes** entre Devs et Ops
- Le **SRE** agit en **ingénieur de la fiabilité**, avec des outils et une culture de production avancée

---

### 🚀 Des métiers en pleine croissance

🔒 **Peu délocalisables**

  * 🤖 Développeurs parfois remplacés par l’IA, des progiciels ou du SaaS
  * ☁️ Sysadmins souvent remplacés par des solutions cloud 
  
  mais: 


🛠️ **SysOps / DevOps / SRE** : essentiels à la fiabilité

🔁 **Multi-rôles recherchés**  → Développement, automatisation, infra, observabilité

---

### 🤖 L’impact de l’IA sur les métiers SecDevOps

**On accélère fortement sur certaines activités**

- Développement et mise au point **beaucoup plus rapide** de scripts (SRE, Ops)
- Création de **petits outils, IHM, scripts** en *vibe coding*
- Génération accélérée de manifests (Terraform, Kubernetes, Dockerfiles, pipelines CI/CD, ...)
- Aide au **pentesting** (exploration, payloads, idées d’attaque)
- Analyse de **volumes massifs de logs / traces / alertes**
- Rédaction assistée de post-mortems / Root Cause Analysis, documentations opérationnelles, comptes rendus...
  → choses souvent *repoussées ou jamais faites*

👉 **Réduction drastique du coût cognitif et du temps d’exécution**

---

#### ❌ Risques réels
<!-- _class: small -->

- **Perte de maîtrise technique**
  - scripts copiés sans compréhension → risque de catastrophe
  - manifests “qui marchent” mais non compris
- **Illusion de compétence**
  - l’IA masque les lacunes fondamentales
- **Biais de confiance**
  - réponses plausibles mais fausses
  - erreurs subtiles en sécurité / réseau / concurrence
- **Standardisation dangereuse** (comme tout le monde utilise les mêmes IA)
  - mêmes patterns → mêmes failles → mêmes attaques  
  
Ce fragment de manifest Kubernetes pour une base de données généré fonctionne à première pour vue mais en PROD, ça va faire mal...
```yaml
  resources: 
     limits: 
       memory: "256Mi"
```
---

#### 🧭 Bonne posture face à l’IA
<!-- _class: small -->

✅ Utiliser l’IA comme :

- **Précepteur** (explication, reformulation, exemples)
- **Assistant de réflexion**, pas décideur
- **Accélérateur**, pas substitut

✅ Pour rester compétent :

- Savoir écrire un script **sans IA**
- Lire et comprendre : logs bruts, manifests YAML, erreurs kernel / réseau...
- Travailler son **intuition opérationnelle**
  - l’IA est **faible** sur :
    - signaux faibles
    - incidents atypiques
    - contextes humains / organisationnels


---

#### 🛡️ Sécurité des agents IA de développement
<!-- _class: small -->

Les agents de code (Claude Code, GitHub Copilot, Cursor…) **exécutent des commandes**, modifient le code et ouvrent des MR : à traiter comme un **compte à privilèges**.

- **Jamais d'identifiants de PROD** accessibles à un agent : bac à sable, droits minimaux, validation humaine des actions sensibles
- **Injection de prompt** : un contenu lu par l'agent (issue, README, page web, log) peut contenir des instructions malveillantes → exfiltration de secrets, commandes destructrices
- **Serveurs MCP et extensions** : nouvelle surface de chaîne d'approvisionnement, à vérifier comme une dépendance
- **Slopsquatting** : l'IA invente des noms de paquets plausibles, que des attaquants enregistrent ensuite sur npm/PyPI → vérifier toute dépendance suggérée
- Le code généré passe par **les mêmes contrôles** que le code humain (revue, SAST, SCA)

📚 Référence : [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

---

## 3.2 🌍 Nouvelles exigences transverses

> Les organisations modernes doivent intégrer de nouvelles préoccupations  
> **dès la conception et dans tous les métiers du cycle de vie logiciel**.

En tant que futur encadrant, vous serez également responsable :

- De la **maîtrise des coûts** (surtout Cloud)
- De la **qualité de l'observabilité** et de sa **conformité réglementaire**  
- Des **arbitrages** entre **sécurité**, **performance** et **vie privée**  
- De l’**impact environnemental** des pratiques techniques (**écoconception**)

🎯 L’objectif est de concevoir des systèmes à la fois **robustes**, **responsables** et **durables**.

---

### 💰 FinOps – Optimisation des coûts cloud

- Suivi et **pilotage des dépenses cloud** par les équipes techniques
- Budgétisation, alertes, accountability, optimisation multi-cloud
- Collaboration Dev + Finances + Ops

---

## 💸 Intérêt économique des tests et de la CI/CD

### 📈 Le coût d’un bug augmente fortement avec le temps

- Idée clé : plus un défaut est détecté tard, plus il est coûteux (contexte, coordination, correctifs, rollback, impact clients)
- Les ratios exacts varient beaucoup (domaines, criticité, orga) ; on voit souvent des ordres de grandeur **x5 à x100** selon les phases
- Les boucles longues favorisent l’accumulation de dette technique invisible

---

💰 Coût d'un bug avec la phase du projet

![width:700px](./images/couts.png)

---

### 🔁 Règle d’or : la **rétroaction rapide**

🕐 **"10 minutes max"** : temps idéal pour un retour complet dans un pipeline

🔧 Objectif :
- Identifier les erreurs **immédiatement après le commit**
- Corriger à chaud → développeur encore “dans le flow”
- Réduire les context switches, les bugs en prod, et la frustration

🚀 Une CI/CD bien conçue = investissement qui **diminue les coûts cachés**


---
### 🧭 Éthique de l’observabilité
<!-- _class: small -->

> “**Ce que l’on mesure et stocke doit être justifié, maîtrisé et proportionné.**”

- Les **logs** contiennent souvent des **données personnelles** (IP, identifiants, comportements)
- Le **RGPD** impose une **justification claire**, une **durée de conservation limitée**, et un **usage proportionné**
- L’**observabilité** doit soutenir le **bon fonctionnement** du système, **sans surveillance excessive**

- **Journaliser uniquement** ce qui est **utile** à la supervision ou à l’analyse post-mortem  
- **Éviter** les logs contenant des **données sensibles** ou **nominatives**  
- Mettre en place des **politiques de rétention** et de **rotation des journaux**  
- **Restreindre l’accès** aux journaux et **auditer** leur consultation

---

### 🌱 GreenOps – Réduction de l’empreinte environnementale

- Réduction de la **consommation énergétique des services IT**
- Optimisation des ressources (CPU, stockage, cloud idle, etc.)
- Sensibilisation à la **sobriété numérique**
- Cadre de référence en France : le **RGESN** (*Référentiel général d'écoconception de services numériques*, Arcep / Arcom, 2024), 78 critères (stratégie, UX, front, back, hébergement, IA...)
  - La loi **REEN** impose aux communes et intercommunalités de plus de 50 000 habitants une **stratégie numérique responsable**
---

### 🌱 GreenOps - Responsabilité environnementales

Le rôle de l’encadrant inclut également une **responsabilité environnementale** :

- **Réduire** les volumes de **logs**, **métriques** et **traces** à l’essentiel  
- **Limiter la durée de conservation** des données de monitoring et sauvegardes 
- **Éviter la redondance fonctionnelle** entre outils  
- **Favoriser des solutions sobres** en énergie et en ressources

---

## 🎓 3.3 La Formation continue

<div class="admonition warning">
  ⚠️ Dans le monde du DevSecOps, les technologies évoluent encore plus vite que dans le domaine du DEV. Des formations régulières sont indispensables. Prévoir <i>a minima</i> des <b>MOOCs</b> (Udemy, Coursera, edX...) réguliers.
</div>

### Certifications clés dans le cloud, le DevOps et la sécurité

> De nombreuses certifications permettent de **valoriser ses compétences techniques**  
> et de se spécialiser selon son profil : Cloud, Infrastructure, Sécurité ou DevSecOps.

---

### ☁️ Cloud & Infrastructure

- **AWS Certified Solutions Architect / DevOps Engineer**
- **CKA** (Certified Kubernetes Administrator)
    - Pour administrer et gérer des clusters Kubernetes en production
- **CKAD** (Certified Kubernetes Application Developer)
    - Pour concevoir et déployer des applications sur Kubernetes
- **CKS** (Certified Kubernetes Security Specialist)
    - Pour sécuriser clusters et workloads (nécessite la CKA)
- **Terraform Associate** (HashiCorp Certified)

---

### 🔐 Sécurité

- [**SecNumacadémie**](https://secnumacademie.gouv.fr/) : MOOC gratuit de l'ANSSI pour acquérir les bases (en cours de refonte en 2026)
- Formations de l'**ANSSI** comme la formation **ESSI** "Expert en Sécurité des systèmes d'information" ouverte aux organisations vitales pour la nation.
- **CISSP** (Certified Information Systems Security Professional) – niveau expert
- **CEH** (Certified Ethical Hacker) – sécurité offensive

### 🛡️ DevSecOps

- **DevSecOps Foundation** (DevOps Institute)
- **Practical DevSecOps** – plus technique, orienté pipelines CI/CD

---

### 🔍 S’auto-évaluer sur la sécurité

#### ✅ Forces possibles :
- Connaissance des failles classiques (OWASP top 10...)  
- Capacité à auditer du code ou des configurations  
- Sensibilisation aux enjeux RGPD, traçabilité, logs

#### ⚠️ Lacunes fréquentes :
- Sécurité réseau ou infrastructure (TLS, firewalls, cloud IAM)  
- CI/CD sécurisé, gestion des secrets  
- Modélisation des menaces, tests d’intrusion, audit


---

## 🛡️ 3.4 Sécurité, culture d’équipe, et responsabilité technique

Aujourd’hui, un encadrant technique ne peut plus ignorer la **sécurité**  

Elle se construit dans la **culture d’équipe** et les **choix technologiques**  

---

### 🧭 Gouvernance de la sécurité dans l’équipe

- Clarifier les responsabilités : **qui fait quoi en sécurité ?**  
- Prévoir systèmatiquement une **analyse de risque** (EBIOS-RM...).
- Mettre en place des **rituels sécurité** : revue de code, threat modeling (STRIDE), revue des exceptions CVE, ...  
- **Anticiper les risques humains** : erreurs, négligence, turnover  
- Être le garant des **bonnes pratiques** (pas le pompier)
- Pour les applications sensibles, prévoir des **audits de code** et tests de pénétration (**pentests**) réguliers.

---

### 🧑‍🤝‍🧑 Rôles dans l’équipe

-  **Développeurs** : appliquent les bonnes pratiques de codage sécurisé  
-  **DevOps / SRE** : gèrent la sécurité infra, secrets, CI/CD  
-  **Encadrant / Tech Lead** : impulse la direction, arbitre les choix  
-  **Product Owner** : comprend les enjeux sécurité liés au métier

---

### 🛠️ Choix technologiques orientés sécurité

-  Frameworks avec protections intégrées (CSRF, XSS, injections...)  
-  Authentification et chiffrement dès la conception  
-  Traçabilité : surveillance, logs, audit trail  
-  Choix d’outils maintenus, documentés, et **audités**

---

### ⚖️ L'analyse de risque : pourquoi ?
<!-- _class: small -->
> On ne peut pas tout sécuriser : il faut **prioriser** là où le risque est le plus fort.

- **Risque = vraisemblance × gravité** d'un scénario de menace
- Identifier ce qui a de la valeur (**données, services métier**) et ce qui le supporte (serveurs, API, pipelines CI/CD, fournisseurs…)
- **Justifier les investissements** sécurité face aux priorités business
- **Accepter formellement** les risques résiduels (décision de la direction, pas de l'équipe technique seule)

Deux démarches complémentaires :
- 🏛️ **EBIOS RM** : **méthode d'analyse de risque** complète, orientée **métier et organisation**
- 🧩 **STRIDE** : grille d'**identification des menaces** (*threat modeling*), orientée **technique et architecture**. Elle alimente l'analyse de risque mais ne cote pas les risques elle-même

---
<!-- _class: small -->

### 🏛️ EBIOS Risk Manager (ANSSI)

Méthode française d'analyse de risque assez pragmatique publiée par l'**ANSSI** (2018), compatible **ISO 27005**, utilisée pour les **homologations de sécurité** (RGS, NIS2…).

Démarche en **5 ateliers** :

1. **Cadrage et socle de sécurité** : périmètre, valeurs métier, biens supports, événements redoutés, référentiels applicables
2. **Sources de risque** : qui peut attaquer (cybercriminel, État, concurrent, hacktiviste, initié…) et dans quel but ?
3. **Scénarios stratégiques** : chemins d'attaque, y compris via l'**écosystème** (prestataires, fournisseurs, partenaires)
4. **Scénarios opérationnels** : modes opératoires techniques sur les biens supports, évaluation de la vraisemblance
5. **Traitement du risque** : mesures de sécurité, **risques résiduels**, plan d'amélioration continue

<div class="admonition tip">
  💡 Démarche itérative : on la refait régulièrement (cycle stratégique ~3 ans, cycle opérationnel ~1 an) ou à chaque évolution majeure.
</div>

---
<!-- _class: small -->

### 🧩 STRIDE : modélisation des menaces (*threat modeling*)

Méthode proposée par **Microsoft** : on dessine les **flux de données** (DFD) et les **frontières de confiance**, puis on passe chaque composant au crible de 6 catégories de menaces.

| Menace | Propriété violée | Exemple |
|---|---|---|
| **S**poofing (usurpation) | Authentification | Vol d'un token JWT |
| **T**ampering (altération) | Intégrité | Modification d'un artefact dans la CI/CD |
| **R**epudiation (répudiation) | Non-répudiation | Action d'admin sans log d'audit |
| **I**nformation disclosure (fuite) | Confidentialité | Secret dans les logs, bucket S3 public |
| **D**enial of service (déni de service) | Disponibilité | API sans *rate limiting* |
| **E**levation of privilege (élévation) | Autorisation | Conteneur `root`, IDOR |

🛠️ Outils : **OWASP Threat Dragon**, Microsoft Threat Modeling Tool

---
### 🧠 Culture sécurité by design

-  Sécurité = qualité → **intégrée dès le départ** (« Shift to the Left »)  
-  **User stories** incluant sécurité (ex : rôles, gestion des données sensibles)  
-  Vérifications automatiques SAST/DAST/SCA dans **CI/CD** 
-  **Formation continue** : Capture The Flag (CTF) internes, katas sécurité (cas d'école à corriger), analyse de post-mortems, ...

---

### 🧑‍💼 Sécurité au quotidien

-  Exemples de **rituels** :  
   *  Atelier **“Sécurité du mois”** (présentation d'un problème de PROD par exemple)
   *  Focus sécurité en **rétrospective** 
   *  **Mini audits en peer review**
-  Montrer l’exemple : **ne jamais merger un code douteux**, même sous pression

---

### 🧭 Posture de l’encadrant responsable

-  Cultiver un climat de confiance : “on peut parler de faille sans crainte”, **blameless**.
-  Rendre la sécurité **visible** : KPIs, alertes, dashboards  
-  Défendre les **chantiers sécurité/dette technique** face aux priorités business  
-  **Valoriser les efforts invisibles** autour de la sécurité

---

<!-- _class: smaller -->

## 📚 3.5 Ressources pour approfondir

- [OWASP.org](https://owasp.org) : Top 10, Cheat Sheets, outils de test  
- [DevSecOps.org](https://www.devsecops.org) : principes, pratiques, retours terrain  
- [CNCF Cloud Native Security Whitepaper](https://www.cncf.io/reports/cloud-native-security-whitepaper/) : bonnes pratiques cloud native  
- [HackTricks](https://hacktricks.wiki/) : encyclopédie sécurité offensive/défensive  
- Cybrary, Root Me, TryHackMe... : entraînement pratique (CTF, labs)
- ANSSI "[La méthode EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager)" : guide officiel et fiches méthodes, voir aussi le [Club EBIOS](https://club-ebios.org/site/)
- Microsoft "[STRIDE – catégories de menaces](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)" et OWASP "[Threat Modeling](https://owasp.org/www-community/Threat_Modeling)" : modélisation des menaces avec STRIDE
- Micode "[la Fabrique à idiots (2026)](https://www.youtube.com/watch?v=4xq6bVbS-Pw)" : Documentaire sur l'utilisation de l'IA pour coder
- Unesco "[Guidance for generative AI in education and research](https://unesdoc.unesco.org/ark:/48223/pf0000386693)" (2023)
- [Patterns Microservices](https://microservices.io)