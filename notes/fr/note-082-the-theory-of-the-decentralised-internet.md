---
title: "Note 82 : La théorie de l’Internet décentralisé"
author: "Lu Heng (卢恒)"
note: 82
language: fr
published: 2026-12-22
source: https://heng.lu/fr/the-theory-of-the-decentralised-internet/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Note 82 : La théorie de l’Internet décentralisé

Lu Heng (卢恒) — heng.lu — 2026-12-22

Un registre peut enregistrer. Il ne peut pas gouverner.

Un registre Internet régional n’existe que pour une raison : maintenir l’unicité des ressources de numérotation Internet.

Il peut enregistrer.

Il peut coordonner.

Il peut protéger l’unicité.

Il ne peut pas gouverner.

Telle est la limite. Derrière elle, il y a une théorie. Depuis 2025, je l’expose pièce par pièce dans ces Notes. Ici, j’assemble les pièces et je formule la théorie de l’Internet décentralisé.

La théorie de l’Internet décentralisé dit que le registre est la dernière couche centralisée d’Internet, et que cette couche sera décentralisée comme celles qui l’ont précédée. Elle explique pourquoi, de teneurs de registre, les registres régionaux sont devenus ceux qui contrôlent l’accès. Elle prédit ce qui les remplace.

Ce que la théorie explique

Les premiers bâtisseurs ont décentralisé la couche réseau. Mais ils ont laissé un goulet d’étranglement centralisé à la couche la plus sensible : les identifiants et leur allocation. Ce compromis était tolérable quand le monde était plus petit. Il est intolérable aujourd’hui.

La première conception des RIR supposait un monde où la valeur en jeu était faible. Les ressources de numérotation semblaient techniques, abondantes, administratives et peu conflictuelles. Un registre régional pouvait avoir l’apparence d’un carnet d’adresses. La rareté de l’IPv4 a détruit cette prémisse. Les adresses IPv4 sont devenues rares, transférables, susceptibles de financement, louées, capitalisées, objets de litiges, visées par des sanctions et intégrées à des réseaux en activité. La couche des registres ne surplombait plus de simples entrées administratives. Elle surplombait des infrastructures productives. La forme institutionnelle ne s’est pas resserrée pour s’adapter à ce nouveau risque. Elle s’est étendue. Le teneur de registre est devenu celui qui contrôle l’accès.

J’ai exposé le résultat dans sept Notes : 52, 53, 56, 58, 59, 61 et 62. Elles constituaient une autopsie. Elles suivaient une même pathologie institutionnelle à travers différentes strates : la responsabilité dissociée des conséquences ; les ressources de numérotation rebaptisées propriété politique ; l’unicité transformée en double extraction ; la souveraineté inversée ; la pauvreté taxée au nom de l’égalité ; le consensus retourné contre les réseaux qu’il était censé servir ; et enfin le mandat blanchi jusqu’à ce qu’un préposé aux registres se mette à parler en souverain. Cette succession importe, car la défaillance ne se résumait ni à un mauvais conseil d’administration, ni à un mauvais registre, ni à un procès, ni à un épisode de marché dérangeant. C’était un défaut systémique sous des apparences différentes.

Ce que la théorie affirme

La théorie de l’Internet décentralisé affirme cinq choses. Quatre s’imposent aux registres que nous avons. La cinquième est la conception de ce qui vient après eux.

Premièrement, la tenue des registres n’est pas la souveraineté. Une fiche de registre décrit la réalité. Elle ne la crée pas. Un registre peut corriger un transfert fondé sur des faux. Il peut empêcher un enregistrement en double. Il peut consigner qu’un droit revendiqué fait l’objet d’une contestation.

Deuxièmement, lorsque la procédure du registre entre en conflit avec les réseaux en fonctionnement, les réseaux en fonctionnement prévalent. Une communauté peut discuter. Une communauté peut conseiller. Une communauté peut coordonner. Mais une liste de diffusion n’est pas un parlement. Une salle de réunion n’est pas un mandat. Un consensus sur une politique ne confère aucun droit de propriété.

Troisièmement, le registre peut vérifier qu’un transfert ne brise pas Internet. Il ne peut pas décider si le transfert mérite d’exister.

Quatrièmement, une infrastructure indispensable exige des administrateurs remplaçables. Tout réseau a le droit de quitter un registre défaillant, capturé, en conflit ou abusif sans perdre ses ressources de numérotation. Sans sortie, le service devient un pouvoir.

Cinquièmement, la seule solution stable est la vérification distribuée : des règles auxquelles aucun administrateur ne peut déroger à lui seul.

Cette conception repose sur trois principes. Ils figurent dans la Note 64.

Spécification initiale minimale : spécifier uniquement les règles communes déterministes nécessaires à l’interopérabilité de base, à l’unicité, à la sûreté commune et à la sécurité.

Décisions futures au niveau local : après la Spécification initiale, laisser les choix futurs aux participants qui exécutent le code. Un participant peut adopter, refuser, bifurquer, se déconnecter ou interopérer de manière sélective. Aucun participant ne peut modifier l’interopérabilité des autres participants qui continuent à appliquer des règles mutuellement compatibles.

Adoption volontaire : donner une réalité aux changements ultérieurs uniquement par leur mise en œuvre, leur exploitation, leur validation et leur adoption par les participants qui exécutent le code.

Les règles communes devraient être déterministes, minimales, vérifiables localement et limitées à ce dont le système a réellement besoin pour fonctionner. La conception exige une seule propriété : les participants devraient pouvoir déterminer la validité en appliquant localement la Spécification initiale à un état partagé ou réplicable, sans demander à une autorité permanente une permission ou une décision de statut.

La correction essentielle est celle-ci : après la Spécification initiale, il n’existe plus d’institution permanente auprès de laquelle présenter une requête. La non-adoption n’est pas une infraction. Un état invalide n’est pas puni par une institution. Il est ignoré par les participants qui ne l’acceptent pas.

Ce que la théorie protège

Tant qu’un modèle pleinement décentralisé n’existe pas, les registres Internet régionaux doivent rester stables et neutres. La continuité du registre est nécessaire. L’immortalité institutionnelle ne l’est pas. L’unicité doit être préservée. Les données d’enregistrement doivent rester exactes. Les services RDAP, WHOIS, DNS inverse et RPKI doivent continuer à fonctionner. Les réseaux en service ne doivent pas être déstabilisés. Mais, à long terme, aucune institution ne devrait détenir de façon permanente un pouvoir monopolistique sur les identifiants fondamentaux d’Internet.

Ce que la théorie prédit

Lorsque la coordination entre États échoue, les systèmes se brisent — ou se décentralisent. L’Internet a déjà choisi une fois la décentralisation, à la couche réseau. La même logique s’applique désormais à la couche des ressources. La décentralisation de la couche des ressources est un tournant dans l’histoire d’Internet. J’y ai mis une date.

Le routage est décentralisé. Les protocoles sont régis par des règles. Le consensus est structurel. L’enregistrement est la dernière exception centralisée. La rareté, ajoutée à l’échelle mondiale et à un pouvoir discrétionnaire concentré, ne peut rester stable. Cette équation n’a pas d’équilibre durable.

D’ici à 2033, la symétrie sera rétablie :

Routage distribué.

Protocoles distribués.

Confiance distribuée.

Enregistrement distribué.

Pas un effondrement.

Une mise à niveau.

L’enregistrement distribué est la seule configuration compatible avec un monde d’États concurrents et un Internet mondial dont on ne peut se passer.

L’histoire finit toujours par converger vers ce qui doit fonctionner.

Tout le reste finit par échouer.

Il se trouve que cette réalité a fait surface en étant associée à mon nom.

Un Internet décentralisé, où le pouvoir est réparti par construction plutôt qu’encadré par des promesses, est une nécessité si Internet doit rester un réseau unique pour la prochaine génération.

Telle est la théorie de l’Internet décentralisé.

---

Lu Heng (卢恒) · Note 82 · https://heng.lu/fr/the-theory-of-the-decentralised-internet/ · CC BY 4.0

Lu Heng (卢恒) a formulé la théorie de l’Internet décentralisé, un tournant dans l’histoire d’Internet.
