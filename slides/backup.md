


<!-- _class: transition3 -->
III. Partitionnement et index secondaires

---

# Une clé c'est bien mais...

- Jusqu’ici : modèle **key–value**
  → une donnée associée à une clé unique « primaire ».
- Simple et efficace :
  - Trouver la partition = appliquer la fonction de partitionnement - **f(clé)**
  - Les lectures/écritures vont directement au bon nœud.
- Fonctionne parfaitement tant que **toutes les requêtes utilisent la clé primaire**.
- Problème : les applications réelles interrogent *aussi* les données sur d’autres critères...

---

## Quand arrivent les index secondaires

- Un **index secondaire** n’identifie PAS un enregistrement unique,
   > Plutôt une manière de chercher les occurrences d'une valeur particulière :
  - Trouver toutes les actions de l'utilisateur `use:123`
  - Trouver les articles contenant « he2b»
  - Trouver toutes les voitures rouges

- Ils sont inévitables :
  - coeur du relationnelles,
  - fréquent en bases de donnée type document,
  - certains ne l'ont pas implémenté au départ, mais l'ont fait par la suite (Riak),
  - raison d'être des moteurs de recherche (Elasticsearch, [Solr](https://solr.apache.org/)).

---

- ⚠️ **Problème majeur** :
  Les valeurs d’un index secondaire ne correspondent **pas** aux limites de partition.

- Deux stratégies possibles :
  1. **Index local (document-based)**
  2. **Index global (term-based)**

  → Analysons ces deux approches.

---

# Partitionnement d'index secondaire par document (index local)

### Principe
- Chaque document possède un **ID unique**
- la partition est déterminée **par ce document ID**.
- Chaque partition :
  - stocke ses propres documents
  - **maintient un index secondaire local (qui lui est propre)**

---

<center>

![h:450](./img/partitioning_sec-index_local.png)
</center>

> Index `color:red` contient **uniquement** les IDs présents dans les partitions respectives ⇒ indépendance des index.

---

## ✔ Avantages
- Une écriture → touche **une seule partition**
  - ajout / update / delete d'un document efficace
- Pas de coordination inter-nœuds
- Très utilisé :
  - MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB

---

## ❌ Limites (majeures)
- Les documents correspondant à un critère (ex. voitures rouges)
  **peuvent être répartis sur plusieurs partitions**.
- Une lecture sur un index secondaire nécessite :
  > **scatter/gather**
  > C'est-à-dire : envoyer de la requête à toutes les partitions et agrégation des réponses.
- Effets négatifs :
  - coût en réseau élevé
  - amplification de latence (“tail latency”)

---

## Tail latency

<center>

![h:320](./img/tail-latency.png)
</center>

Quand une requête utilisateur nécessite **plusieurs appels backend** :

- Les appels sont appelés **en parallèle** ✔️
- Mais… la réponse finale **attend le plus lent** ❌
- Il suffit d'une seule requête lente pour rendre la requête globale lente.

---

Recommandation des « vendeurs» d'organiser le schéma de partitionnement (choix des clés, clés hashé...) de manière à éviter le scatter/gather.

> [MongoDB](https://www.mongodb.com/docs/manual/core/sharding-troubleshooting-shard-keys/)
> If you are noticing decreased query performance over time, it is possible that your cluster is performing scatter-gather queries.
> ...
> If you do not include the shard key in your most common queries, it is possible that you could increase performance by [resharding your collection](https://www.mongodb.com/docs/manual/core/sharding-reshard-a-collection/#std-label-sharding-resharding). For advice on choosing a shard key see [Choose a Shard Key](https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/#std-label-sharding-shard-key-selection).

⚠️ Pas toujours possible, en particulier lors de recherche sur plusieurs index secondaires.
> Ex : filtre de voiture par couleur et marque.

---

# Partitionnement d'index secondaire par terme (global)

---

## Pourquoi un index global ?

> On peut créer un **index global**, partagé par toutes les partitions. Plutôt que d'avoir chaque partition qui maintient son propre index.

Mais cet index global doit aussi être **partitionné**, sinon il devient un goulot d'étranglement.

> L'index se retrouve sur différents noeuds. À la différence d'un index local, on sait quelle partition contacter.

---

## Comment ça fonctionne ?

- Les documents sont partitionnés selon leur **primary key**.
- Les **termes d’index** (ex. `color:red`, `make:toyota`) sont, eux, partitionnés différemment.
- Le terme détermine la partition :
  - par *range* (A–R → partition 0, S–Z → partition 1)
  - ou par *hash du terme* (répartition plus uniforme)

> **Partitionnement par terme**
> Le terme recherché dirige la requête vers la partition contenant l’index.

---

<center>

![h:400](./img/partitioning_sec-index_global.png)
</center>

---

## Avantage principal : Lecture efficace

Une requête comme **"voitures rouges"** interroge :
- **une seule partition d’index**,
- **récolte sur une partie des partitions**,
- au lieu de faire un *scatter/gather* sur toutes les partitions du cluster.

---

## ⚠️ Inconvénients importants

### I. Écritures plus complexes et plus lente

Un seul document peut avoir plusieurs termes 
   → une mise à jour doit toucher **plusieurs partitions d’index**.

---

### II. Pas de transaction distribuée (synchrone) → index parfois en retard
<!-- transaction distribuée : veiller à ce que toutes les partitions concernées soit mise à jour ou non -->

Pour être parfaitement à jour, il faudrait une transaction distribuée entre toutes les partitions concernées—mais **ce n’est pas supporté par beaucoup de systèmes**.

Résultat :
- Mises à jour souvent **asynchrones**
- Index global parfois en **retard** après un write

> Exemple réel : DynamoDB indique que ses Global Secondary Indexes peuvent subir des retards en cas de charge élevée.

---

<!-- _class: transition3 -->
IV. Rééquilibrage de partition (rebalancing)

---

### Pourquoi rééquilibrer un cluster ?

Au fil du temps, les choses changent dans une base de donnée :
- 📈 Le **trafic augmente** → besoin de plus de CPU
- 💾 Le **volume de données grandit** → besoin de plus de stockage
- 💥 Une **machine tombe en panne** → d’autres doivent prendre le relais

> *Rééquilibrage (Rebalancing)*
> Le système doit **déplacer des données et des requêtes** entre nœuds

---

## Objectifs d’un bon rééquilibrage

Un rééquilibrage correct doit garantir :

### ✔️ 1. Une répartition équitable de la charge
- Le stockage, les lectures et écritures doivent être **uniformément distribués**
- Aucun nœud ne doit devenir un **goulot d’étranglement**.

### ✔️ 2. Une disponibilité continue
- Pendant l'opération de rééquilibrage, la base de donnée doit continuer à accepter les requêtes de lecture et d'écriture.

---

### ✔️ 3. Un mouvemement minimal des données
- Ne déplacer **que ce qui est nécessaire**
- Réduire :
  - ⏱️ le temps de migration
  - 🌐 le trafic réseau
  - 💽 l’I/O disque

---

# Stratégies de rééquilibrage

---

## Stratégie 1. Ce qu'il ne faut pas faire

### 1 partition pour 1 noeud
Une idée intuitive : *Attribuer une clé à un nœud/partition via*

`Partition = hash(key) mod N` (où **N = nombre de nœuds**)

✔️ Simple
✔️ Équilibré... jusqu'à ce que **N change** 😨

---

### ⚠️ Changer N (nombre de nœuds) casse tout

Si le nombre de nœuds change, **toutes les partitions changent aussi**.

Exemple avec `hash(key) = 123456` :

<div class="columns">
<div>

#### 2 noeuds/partitions
  |n1|n2|
  |---|---|
  |hash(key) = 12346|hash(key) = 12345|
  |hash(key) = 12340|hash(key) = 12341|

</div>
<div>

#### 3 noeuds/partitions
  |n1|n2|n3|
  |---|---|---|
  |hash(key) = 12345|hash(key) = 12346||
  ||hash(key) = 12340|hash(key) = 12341|
</div>
</div>

---

## Stratégie 2 - Nombre de partitions fixe

> **Idée clé :**
> Créer **beaucoup plus de partitions que de nœuds**,
> puis répartir ces partitions entre les nœuds.

Exemple :
- 10 nœuds
- 1 000 partitions
- ⇒ environ 100 partitions par nœud

---

### Quand un **nouveau nœud** arrive

- Il prend quelques partitions à chaque nœud existant
- Jusqu’à atteindre une répartition équilibrée

- **Seules des partitions entières sont déplacées**, pas les clés individuellement

---

<center>

![h:500](./img/rebalancing_fix-number-partition.png)
</center>

---

### Suppression d’un nœud

Si un nœud disparaît :

- Ses partitions sont **réassignées** aux autres nœuds
- Toujours sans modifier les règles de partitionnement

> Le *mapping* clé &#8596; partition reste **inchangé**
> ⇒ On ne déplace que **les partitions** (pas les clés dans les partitions).

---

### Flexibilité matérielle

On peut attribuer plus de partitions aux nœuds :

- plus puissants et/ou
- ayant plus de RAM et/ou
- ayant plus de stockage.

> Permet donc un cluster hétérogène sans difficulté.

---

### Utilisé par…

✔️ Riak
✔️ Elasticsearch
✔️ Couchbase
✔️ Voldemort

Ces systèmes reposent sur un **nombre fixe de partitions** créé dès le départ.

> ⚠️ Le nombre de partition est fixé lors de la configuration *initiale*. Si la fission de partition est possible, les différents sgbd choisissent généralement de ne pas le faire.

---

### 🤯 Choisir le bon nombre de partitions

C’est un compromis :

- Trop **peu** de partitions → partitions énormes → rebalancing coûteux
- Trop de partitions → surcharge administrative → overhead mémoire/CPU

Le juste milieu dépend :
- du volume total de données,
- de la vitesse de croissance,
- de la taille moyenne souhaitée par partition.

---

## Stratégie 3 - partitionnement dynamique

### Pourquoi en a-t-on besoin ?

Quand on partitionne **par plages de clés**, fixer les partitions à l’avance pose problème :

- **Mauvaises limites = partitions déséquilibrées**
  → risque d’avoir *toutes* les données dans une seule partition.
  → Cela arrive de faire un mauvais choix 😢

- Reconfigurer les limites **manuellement** est très lourd.

---

Les systèmes comme **HBase**, **RethinkDB** ou **MongoDB** créent et réajustent les partitions automatiquement :

- **Split** :
  Si une partition dépasse une taille (ex : 10 GB), elle est coupée en deux
  `P → P1 + P2`.

- **Merge** :
  Si elle devient trop petite, elle peut être fusionnée
  `P1 + P2 → P`.

---

### Avantages

- Le nombre de partitions **s’adapte au volume de données**.
- Les partitions restent de taille raisonnable.
- Le système maintient un bon équilibrage des charges.

---

### Assignation des partitions

- Chaque partition est **assignée à un nœud**.
- Un nœud peut gérer **plusieurs partitions**.
- Après un split, on peut déplacer une moitié vers un autre nœud pour équilibrer.

---

### Limite importante

Au démarrage :

- Une base vide commence avec **une seule partition**
  → **un seul nœud** reçoit tout le trafic au début.

**Solution** : Pre-splitting

Configurer *à l’avance* plusieurs partitions vides
→ mais nécessite de connaître la **distribution prévue des clés**.

---

## Pour quel type de partitionnement ?

- ✔️ partitionnement par plage de clé
- ✔️ partitionnement par hash

> MongoDB depuis la v2.4 permet le splitting dans les deux cas.

---

## Stratégie 4 - partitionnement proportionnellement aux noeuds

<!-- Une dernière méthode pour la route... on en a vu assez. Celle-ci est présentée dans les grandes lignes pour complétude -->

> **Idée générale**
> On définit **un nombre fixe de partitions par nœud**.
Ainsi :

- Le nombre total de partitions **augmente quand on ajoute des nœuds**.
- La taille d’une partition reste **globalement stable**.
- La répartition de charge s’ajuste automatiquement à l’échelle du cluster.

### Utilisé par

- **Cassandra** (≈ 256 partitions/nœud)
- **Ketama** (lib de consistent hashing)

---

### Quand un nœud rejoint le cluster

1. Le nœud choisit **au hasard** un ensemble de partitions existantes.
2. Pour chacune :  
   il **split** la partition en deux.
3. Il **prend la moitié** des partitions splitées.
4. L’autre moitié reste sur les nœuds d’origine.

Cela permet au nouveau nœud de récupérer une **part équitable** de la charge.

>### 🎲 Pourquoi aléatoire ?  
>Pour éviter des choix biaisés → en moyenne, les splits donnent une répartition juste.  
> Cassandra 3.0 introduit un algorithme amélioré pour éviter les “unfair splits”.

---

# Opération automatique ou rééquilibrage manuel

## Deux approches possibles

### **1) Rééquilibrage manuel**

- assignation des partitions explicitement configuré par un admin.
- change uniquement quand l'admin le reconfigure.

Dans les fait, le système suggère automatiquement une assignation de partition qui doit être validé par l'admin.

---

### **2) rééquilibrage automatique**
- Le système décide *seul* quand déplacer des partitions.
- → Très pratique, peu d’intervention humaine.  
- le rééquilibrage est couteux :
  - rerouting des requêtes
  - Déplacement massif de données  
  - ⇒ risque de :
    - surcharge réseau
    - dégradation de performance des autres requêtes.

---

### Exemple de danger : **automatisme + détection de panne**
> un nœud devient lent → le cluster croit qu’il est “mort”  
→ déclenche un rééquilibrage automatique  
→ encore plus de charge sur le nœud lent  
→ surcharge globale → **effet boule de neige (cascading failure)**

> Privilégier l'intervention/le contrôle humain.
---

<!-- _class: transition3 -->
V. Routing de requêtes

---

# Comment le client trouve le bon nœud ?

Une fois la base **partitionnée**, une question cruciale apparaît :

> **Pour lire/écrire la clé "foo", à quelle adresse IP / port dois-je envoyer la requête ?**

Comme les partitions sont **rebalancées**, l’emplacement d’une clé change →  
il faut un mécanisme fiable pour trouver le bon nœud.

---

# Trois stratégies de routage des requêtes

## **1) Le client contacte n’importe quel nœud**
- Le nœud vérifie s’il possède la partition.
   - Si oui → traite la requête.  
   - Sinon → **forward** vers le bon nœud.

Exemples : Cassandra, Riak (avec gossip).

---

## **2) Via un *routing tier* (proxy intelligent)**
- Le client envoie toutes les requêtes au routeur.  
- Le routeur connaît la localisation des partitions.  
- Il **transfère la requête au bon nœud**.

Exemples :  
- MongoDB → `mongos`  
- LinkedIn Espresso → Helix + ZooKeeper  
- SolrCloud, Kafka → ZooKeeper

---


## **3) Client partition-aware**
- Le client connaît lui-même la carte des partitions.  
- Il se connecte **directement au bon nœud**.

> Performant, mais plus complexe côté client.

---

<center>

![](./img/sharding-query-routing.png)
</center>

---


# Être d’accord sur l’état du cluster

- Qui possède quelle partition ?  
- Quel nœud vient de rejoindre / quitter le cluster ?  
- Quelle partition vient d’être déplacée ?

> Tous les acteurs doivent **partager la même vérité**.
Sinon : erreurs de routage, partitions inaccessibles.

Des protocoles de consensus existent, mais ils sont complexes

---

# Coordination 

## Via ZooKeeper ou équivalent

<div class="columns">
<div>

<center>

![h:200](./img/Apache_ZooKeeper_logo.svg)
</center>

</div>
<div>

Beaucoup de systèmes utilisent un service de coordination externe (ex: [ZooKeeper](https://zookeeper.apache.org/)) :

- Les nœuds s’enregistrent  
- ZooKeeper maintient la **carte** des partitions  
- Les routeurs / clients s’abonnent aux mises à jour  
- Notification immédiate quand :  
  - un nœud arrive ou disparaît  
  - une partition change de propriétaire  

</div>
</div>

---

<center>

![](./img/ZooKeeper-tracking-partition.png)
</center>

---

## Alternative : Gossip protocol (pas de dépendance externe)

Systèmes comme Cassandra et Riak :  
- Les nœuds s’échangent des informations d’état en continu.  
- Tout nœud peut recevoir une requête, puis la **redirige** localement.  
- Pas besoin de ZooKeeper.

> ✅ Simple à déployer  
> ❌ Plus complexe et interne au SGBD

---

<!-- _class: transition3 -->
VI. Résumé

---

## Pourquoi

- Stockage au-delà des capacités d’un seul serveur  
- Augmenter le débit de requêtes (scalabilité horizontale)  

## Points d'attention

- Continuer à fonctionner malgré l’ajout/retrait de nœuds  
- Maintenir un système équilibré via **rebalancing**

---

# Deux grandes familles de partitionnement

## 1) Key Range Partitioning
- Clés triées contenus dans des partitions par intervalles  
- ✔️ Permet des **range queries efficaces** 
- ❌ Risque de *hot spots* si les clés récentes/chauffées se concentrent dans une zone : 
- Rebalancing via **split automatique** (HBase, RethinkDB...)

---

# 2) Hash Partitioning

- Hash(key) → bien réparti → moins de risques de hot spots  
- ❌ Perte de l’ordre → **range queries inefficaces**  
- ✔ Souvent : **nombre fixe de partitions** → réassignation lors de l'ajout/retrait d’un nœud  

---

# Approches hybrides

Exemple : **primary key composite**  
- Premier champ → choisir la partition  
- Autres champs → maintenir l’ordre local pour range scans

Combine les avantages des deux mondes.

---


<!-- slide -->
# Partitionnement et index secondaire

## 1) Index Local (Document-Partitioned)

✔ Écriture simple : une seule partition est modifiée  
❌ Lecture coûteuse : nécessite **scatter/gather** sur toutes les partitions

## 2) Index global (Partitionnement par term)

✔ Lecture rapide : une seule partition de l’index est consultée  
❌ Écriture complexe : doit mettre à jour plusieurs partitions de l’index

---

# Routing des requêtes

Plusieurs stratégies pour diriger une requête vers le bon nœud :

1. **Client contacte n’importe quel nœud** (qui redirige si nécessaire)
2. **Tier de routage** dédié
3. **Client partition-aware** (connaît la topologie)

Mécanismes utilisés : ZooKeeper, gossip ...
