---
title: "Note 74 : Base du besoin et pré-approbation — Le veto des RIR sur les transferts IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: fr
published: 2026-07-04
source: https://heng.lu/fr/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Note 74 : Base du besoin et pré-approbation — Le veto des RIR sur les transferts IPv4

Lu Heng (卢恒) — heng.lu — 2026-07-04

Pourquoi les FAI et les opérateurs télécoms ne devraient pas avoir besoin de l’autorisation de leur teneur de registre pour investir

Un fournisseur d’accès à Internet (FAI) ne s’adresse pas à un registre pour en faire son comité d’investissement.

Considérons un opérateur qui étend son réseau. Ses ingénieurs ont conçu le déploiement. Son équipe financière a réuni les fonds. Un vendeur est prêt à transférer les ressources IPv4. Les parties ont identifié le bloc, vérifié leurs identités réciproques et convenu des conditions commerciales.

Puis le registre demande à l’opérateur de justifier son besoin commercial.

C’est le problème traité ici : le « need base », ou évaluation des transferts IPv4 fondée sur les besoins, et les procédures de pré-approbation qui l’entourent. Le sujet n’est pas l’authentification d’un transfert. C’est l’obligation pour un acquéreur de satisfaire à l’évaluation d’un registre Internet régional (RIR) sur la quantité d’espace d’adresses qu’il devrait acquérir et le moment où il devrait l’utiliser.

Pour l’opérateur, la question précède la rapidité de traitement ou l’indemnisation : d’où le teneur de registre tire-t-il le droit de prendre cette décision d’investissement ?

Ma réponse, au regard de la Primauté du code en fonctionnement, est que la fonction de registre ne confère aucun droit de ce type. La vérification technique et l’autorisation commerciale sont deux fonctions différentes. L’existence de la première n’établit pas la légitimité de la seconde. C’est la limite développée dans les Notes 64 et 65 et énoncée à l’article VI de la Note 72, La Charte des droits de la coordination de l’unicité.[^doctrine]

Le test des premiers principes : modifier la prévision, maintenir le réseau constant

Commençons par le problème réel de coordination, et non par la description que l’institution préfère donner d’elle-même.

Les enregistrements des ressources de numérotation doivent distinguer les changements autorisés des instructions falsifiées et des revendications incompatibles. Les participants ont besoin d’éléments fiables attestant le contrôle, d’un historique auditable et d’informations de sécurité cohérentes. Ces exigences portent sur la fiabilité d’une modification.

Comparons maintenant deux transferts proposés. Le préfixe est identique. Les parties et leur autorité sont identiques. L’instrument de transfert est authentique. Il n’existe aucune revendication concurrente. Le routage prévu et la transition de sécurité sont identiques.

Seule la prévision de l’acheteur change : déploiement dans les dix-huit mois dans un cas, déploiement sur trente-six mois dans l’autre.

Qu’est-ce qui a changé dans le problème d’unicité ?

Rien.

Une évaluation des besoins peut produire un résultat d’éligibilité commerciale différent. Mais les éléments qui authentifient le changement de contrôle ne sont pas devenus plus faibles. Aucun second détenteur n’est apparu. Aucune signature falsifiée n’est devenue authentique. Aucun défaut de sécurité du routage n’a été corrigé en raccourcissant une prévision commerciale.

Lorsqu’une règle modifie l’éligibilité commerciale sans modifier les conditions techniques pertinentes, sa justification ne peut pas simplement être « l’unicité ».

Cela n’efface pas l’histoire. La RFC 7020 décrit la gestion d’un pool fini, l’allocation hiérarchique et l’enregistrement comme des fonctions distinctes du système de registre des numéros Internet. Le besoin opérationnel faisait partie de ce cadre d’allocation.[^rfc7020] La question est de savoir si cette histoire établit un droit permanent de statuer sur l’achat de ressources déjà détenues par quelqu’un d’autre. Elle n’établit pas ce droit par la seule répétition.

Une règle de distribution d’un pool non alloué décide de la manière dont ce pool est émis. Un transfert sur le marché secondaire est un événement différent. Le registre ne fournit ni la contrepartie du vendeur ni le financement de l’investissement de l’acheteur. Lui appliquer un test hérité de l’époque de l’allocation exige une justification distincte.

Mon principe est plus étroit qu’une affirmation selon laquelle toute transaction de marché serait judicieuse : le jugement commercial n’appartient pas à la couche de coordination obligatoire, sauf si le choix menace effectivement un invariant technique partagé.[^doctrine]

La fraude exige des contrôles probatoires. Les revendications concurrentes exigent une résolution. Les restrictions juridiques contraignantes exigent le respect par ceux qui y sont soumis. Aucune de ces considérations ne crée un mandat général du registre pour décider si le plan d’expansion d’un FAI est suffisamment convaincant.

Ce que signifie « need base » dans les règles publiées

Les différences entre registres comptent. Le « need base » n’est pas une règle identique appliquée partout.

APNIC établit explicitement la distinction à la section 11.1.3 de ses politiques relatives aux ressources de numérotation Internet, APNIC-127, version 015, datée du 20 février 2025. Les bénéficiaires d’un transfert doivent présenter un plan détaillé d’utilisation des ressources dans les vingt-quatre mois. Les détenteurs actuels doivent également démontrer l’utilisation passée et le respect des obligations relatives aux délégations antérieures. La section 11.2.3 applique ces conditions aux transferts inter-RIR entrants.[^apnic-policy]

L’ARIN sépare le transfert initial minimal des acquisitions plus importantes. Son Manuel des politiques de ressources de numérotation, section 8.5.5, prévoit l’accès à un bloc initial ou additionnel plus grand grâce à des documents établissant une utilisation d’au moins 50 % dans les vingt-quatre mois. La section 8.5.6 exige une utilisation efficace d’au moins 50 % des détentions cumulées pour les organisations disposant d’une allocation ARIN qui demandent des adresses supplémentaires. D’autres dispositions offrent des alternatives et exceptions précises. Il ne s’agit pas simplement de vérifier que le vendeur a autorisé le transfert.[^arin-policy]

Les politiques de transfert de ressources du RIPE NCC d’octobre 2023 n’imposent pas de démontrer de manière générale les besoins futurs pour les transferts ordinaires à l’intérieur de la région. La section 3.2 exige séparément un plan d’utilisation d’au moins 50 % dans les cinq ans pour les transferts entrants en provenance de régions qui imposent à la région destinataire de maintenir des politiques fondées sur les besoins. D’autres restrictions de transfert demeurent ; l’absence de test général des besoins ne signifie pas l’absence de règles.[^ripe-policy]

Cette variation ne prouve pas que toute restriction soit illégale. Elle prouve quelque chose de plus fondamental pour l’argument technique : un examen général des besoins n’est pas indissociable du maintien d’un registre de transferts fonctionnel.

Un test des besoins peut aussi passer par des conditions de compatibilité inter-registres. Il s’agit d’une condition attachée à la coopération institutionnelle, non d’une preuve que la prévision de l’acheteur fait partie de l’identité technique d’une adresse.

La distinction importe aux opérateurs, car nos plans de déploiement ne deviennent ni plus ni moins authentiques selon le registre dont provient un bloc.

Le dossier historique contient déjà l’objection

Cet argument n’a pas commencé avec la présente note.

À l’APNIC 31, en 2011, Geoff Huston, s’exprimant explicitement à titre individuel, a averti que des barrières artificielles à l’entrée dans le registre pouvaient pousser les transactions hors du registre et nuire à son exactitude. Dans la même transcription, Nigel Titley a expliqué que les conditions fondées sur les besoins avaient été conservées dans l’ancienne politique de transfert du RIPE pour en obtenir l’adoption : « C’était une concession. »[^apnic31]

C’est la preuve d’un choix institutionnel contesté, non d’une exigence d’ingénierie intemporelle.

En septembre 2017, APNIC a discuté la proposition prop-118, qui visait à supprimer l’évaluation des besoins pour les transferts, sous réserve d’une exception inter-RIR. Le résumé du secrétariat a consigné les arguments relatifs à la tenue des registres, à la distinction avec la distribution d’un pool libre et à la divulgation d’informations commerciales sensibles. Il a également consigné les préoccupations opposées : spéculation, thésaurisation, abus et fraude. La proposition n’a pas obtenu de consensus lors de cette réunion et a finalement été abandonnée en février 2019.[^prop118-history][^prop118-discussion]

Le résumé consignait également l’argument selon lequel un seul transfert avait été refusé pour défaut de démonstration du besoin au cours des douze mois précédents.[^prop118-discussion]

Un faible nombre de refus ne mesure pas le coût de la procédure. Il ne révèle ni le temps consommé par les demandeurs acceptés, ni les engagements réorganisés, ni les demandes réduites, ni les transactions jamais tentées.

De même, la crainte de transferts frauduleux ne répond pas à la distinction entre authentifier l’instruction d’un vendeur et évaluer la prévision de la demande d’un acheteur. Un contrôle proposé doit être confronté au risque précis qu’il prétend prévenir.

La question historique n’est donc pas de savoir si quelqu’un a remarqué la limite. Le dossier montre que c’était le cas. La question non résolue est de savoir pourquoi l’examen de la demande commerciale est demeuré une condition de l’enregistrement des transferts.

Un opérateur achète une préparation opérationnelle, pas seulement une utilisation actuelle

La fenêtre de prévision du registre et l’horizon d’investissement d’un opérateur ne sont pas identiques.

Imaginons un FAI régional qui se prépare à servir un nouveau client professionnel. Le client veut la preuve que la capacité sera disponible avant de s’engager dans une migration. Le FAI veut acquérir les ressources avant de promettre la livraison. Une évaluation des besoins qui exige des preuves plus fortes d’une demande engagée peut faire passer l’intrant après l’engagement même que cet intrant doit permettre d’obtenir.

Cela ne prouve pas que toute demande rencontre ce problème. Cela identifie une voie d’échec : exiger que l’activité soit achevée comme preuve pour acquérir un intrant nécessaire à sa construction.

La même logique s’applique à la capacité de réserve, à l’extension progressive du réseau et aux acquisitions destinées à éviter des achats répétés. Une capacité inutilisée aujourd’hui peut avoir une valeur d’option demain. Son coût de portage donne à l’opérateur une raison de ne pas l’acquérir à la légère. Le seuil d’utilisation d’un registre ne peut pas, à lui seul, déterminer si cette option vaut son prix.

Le risque commercial reste à la charge de l’opérateur. Si la prévision est fausse, il détient un stock excédentaire. Si elle est juste mais que l’acquisition est retardée, il peut perdre le client. Le registre ne prend en charge aucun des deux côtés de cette position d’investissement.

C’est le sens de la Décision future localisée : ces choix commerciaux doivent rester hors des règles communes de validation, et non être rendus à l’opérateur seulement après une approbation centrale.[^doctrine]

La volonté de payer ne constitue pas un test complet du bénéfice social. Elle montre qu’une partie identifiée est prête à engager du capital. L’affirmation de thésaurisation ne constitue pas non plus un test complet du préjudice. Lorsqu’il existe une fraude réelle, une manipulation du marché ou une conduite anticoncurrentielle, les faits et normes juridiques pertinents doivent être examinés. Acheter avant le déploiement ne prouve à lui seul aucune de ces choses.

Il y a aussi le côté du vendeur. Un opérateur qui vend des adresses excédentaires peut convertir une capacité inactive en financement pour la fibre, le transit ou l’équipement. Bloquer l’acheteur peut donc retarder simultanément les décisions de capital de deux entreprises.

Le vendeur peut lui aussi être membre du registre. L’institution ne peut pas établir qu’elle protège ses membres en restreignant simplement ce qu’un membre peut acheter à un autre.

La pré-approbation ne répond pas à la question de l’autorité

La pré-approbation avance dans le temps l’évaluation. Elle n’établit pas que cette évaluation appartient à cet endroit.

APNIC offre aux bénéficiaires la possibilité de faire évaluer leurs besoins avant de trouver un vendeur. Son guide indique que l’approbation dure vingt-quatre mois et qu’un transfert dans la limite de la taille approuvée n’oblige pas le bénéficiaire à fournir de nouveau une justification.[^apnic-preapproval]

L’ARIN propose de même une pré-approbation fondée sur le besoin projeté à vingt-quatre mois et précise que les demandes de transfert admissibles soumises pendant cette période ne feront pas l’objet d’une nouvelle vérification de l’évaluation des besoins.[^arin-preapproval]

Ce sont des engagements utiles dans le cadre de la procédure existante. Un opérateur devrait les préserver lors de ses arrangements commerciaux. Un différend ultérieur sur la réouverture d’une question déjà tranchée est différent de l’objection plus large au contrôle obligatoire des besoins.

Mais même une pré-approbation parfaitement respectée laisse intacte la question fondamentale : pourquoi le plan d’acquisition de l’opérateur devrait-il requérir l’assentiment commercial du teneur de registre ?

Il faut également distinguer un délai de réponse d’un délai d’achèvement. La page de pré-approbation de l’ARIN promet des réponses dans les deux jours ouvrables, y compris les cycles ultérieurs de questions et de réponses ; elle ne promet pas d’achever toute l’évaluation en deux jours.[^arin-preapproval]

Une procédure peut respecter chaque délai de réponse tout en prenant beaucoup plus de temps à aboutir. La justification d’une durée donnée dépend des demandes et des éléments réels. Un opérateur ne peut pas évaluer le risque d’exécution à partir de la seule rapidité des réponses.

Une autorisation plus rapide n’est pas le même produit que l’absence d’une obligation d’autorisation inutile.

L’adhésion ne fait pas du registre le mandant du membre

Un membre d’un RIR entretient plusieurs relations distinctes : avec ses clients, ses fournisseurs, ses investisseurs et le registre. Les fondre dans la « communauté » masque qui a pris quel engagement et qui supporte quelle perte.

Un employé technique peut être autorisé à tenir à jour les enregistrements du registre sans être habilité à déléguer la stratégie d’approvisionnement de l’entreprise. La portée de toute autorité doit être établie à partir de la nomination ou de l’accord effectif. La participation à une discussion ne remplace pas cet examen.

De même, l’adhésion ne signifie pas que chaque autre membre est habilité à approuver l’investissement d’un opérateur. Des concurrents commerciaux peuvent partager un système de référence technique sans partager un comité d’investissement.

La source pratique du levier du registre est la possibilité de substitution. L’opérateur peut-il obtenir la même mise à jour reconnue auprès d’un autre prestataire tout en préservant la ressource et sa continuité ? Ou doit-il abandonner la transaction, remplacer les ressources ou accepter une autre position d’exploitation ?

Acheter un actif différent n’est pas la même chose que remplacer l’administrateur de l’actif déjà contracté.

Cette distinction est centrale pour l’argument de portabilité de la Note 67 : la portabilité au niveau de la ressource concerne l’enregistrement et la preuve de contrôle, non le simple déplacement de l’adhésion d’une entreprise ou de son adresse juridique.[^portability]

Une petite institution peut contrôler une dépendance importante. Le pouvoir de marché s’évalue par les contraintes concurrentielles et les alternatives, non par le nombre de salariés. La Commission australienne de la concurrence et de la consommation identifie explicitement les barrières à l’entrée et l’absence de contraintes exercées par les clients ou les concurrents comme des éléments pertinents.[^accc-market]

La capacité de retenir une mise à jour établit un levier pratique. Elle n’établit pas, à elle seule, un droit légal à chacune des conditions imposées par ce levier.

Exposition juridique : contester la conduite et la règle

Le principe de responsabilité est simple : une institution qui entrave illégalement le commerce doit répondre de la perte économique recouvrable causée par sa conduite. La législation australienne de la concurrence prévoit expressément une voie de dommages-intérêts pour les pertes causées par les contraventions à ses dispositions relatives à la concurrence.[^cca-remedies]

Une action en justice exige néanmoins une cause d’action, une compétence, un lien de causalité et des preuves. L’argument architectural contre l’approbation fondée sur les besoins ne remplace pas ces éléments. Il identifie ce qui devrait être contesté ; le droit détermine le recours disponible.

Il existe deux litiges différents. Le premier concerne une conduite qui s’écarte d’un contrat ou d’un engagement applicable. Le second concerne une restriction qui peut être illégale en elle-même, même lorsque le personnel l’applique exactement comme elle est écrite.

Obligations contractuelles et confiance légitime

L’accord d’adhésion d’APNIC l’oblige à fournir les droits et services conformément à son barème d’adhésion et aux autres documents d’APNIC. L’accord choisit également le droit et les tribunaux du Queensland, sous réserve de son document de règlement des différends.[^apnic-agreement]

Le dossier juridique du membre doit donc identifier l’accord effectivement signé, les documents incorporés et l’approbation précise. Le registre a-t-il exigé quelque chose que ces instruments ne prévoyaient pas ? A-t-il rouvert une évaluation que l’engagement applicable avait réglée ? N’a-t-il pas exécuté une obligation devenue exigible ?

Ce sont des questions d’interprétation et d’exécution contractuelles, non une simple question de savoir si le demandeur est resté courtois dans un ticket d’assistance.

Les dommages-intérêts contractuels comparent normalement la situation réelle du demandeur à celle qu’aurait produite une bonne exécution, sous réserve des limites applicables, notamment l’éloignement du dommage et l’obligation de réduire le préjudice. Ils ne se limitent pas automatiquement au prix du service administratif.[^contract-damages]

Invoquer un engagement existant pour réduire l’exposition ne revient pas à admettre que l’approbation fondée sur les besoins est justifiée comme architecture permanente. Les opérateurs peuvent faire respecter les obligations actuelles tout en contestant la conception qui les a rendues nécessaires.

Pouvoir de marché et atteinte à la concurrence

L’article 46 du Competition and Consumer Act 2010 australien interdit la conduite d’une société disposant d’un pouvoir de marché substantiel lorsqu’elle a pour objet, pour effet ou pour effet probable de réduire substantiellement la concurrence sur un marché relevant de l’article.[^cca46]

L’analyse doit identifier le marché pertinent et son lien avec les services du registre. Elle doit examiner les solutions de remplacement, les barrières à l’entrée et les conséquences concurrentielles de la restriction. Le simple désagrément subi par un opérateur ne prouve pas une violation du droit de la concurrence. L’ACCC le précise : détenir un pouvoir de marché n’est pas en soi illégal et le refus de traiter n’est pas automatiquement interdit.[^accc-market]

Une demande sérieuse chercherait à savoir si les conditions contestées empêchent des opérateurs autrement capables d’entrer ou de se développer, excluent un modèle d’approvisionnement concurrent ou restreignent la mobilité des ressources de manière à nuire matériellement à la concurrence. Ce sont des hypothèses à tester au moyen de transactions, d’éléments clients et d’une analyse de marché — non des conclusions établies par cet essai.

La comparaison pertinente n’est pas « aucune coordination ». C’est une coordination avec contrôle authentifié et enregistrements exacts, mais sans la restriction commerciale contestée fondée sur les besoins. Cette comparaison permet de déterminer si la contrainte supplémentaire apporte quelque chose de nécessaire ou si elle restreint simplement la participation.

Lorsque la contravention légale et la perte sont établies, l’article 82 autorise une action en dommages-intérêts. L’article 80 fournit un mécanisme d’injonction pour les contraventions pertinentes.[^cca-remedies] Un membre n’est pas obligé de considérer une discussion interne de politique comme le seul endroit imaginable pour contester une restriction commerciale.

La clause d’exclusion est une autre question, pas la réponse

L’accord d’APNIC cherche à exclure largement sa responsabilité, dans la mesure permise par la loi et sous réserve d’exceptions précises. Il impose simultanément aux membres de l’indemniser pour les pertes résultant de leurs manquements.[^apnic-agreement]

Le texte établit la répartition du risque recherchée par l’institution. Sa validité et son application à une demande particulière restent à être éprouvées.

Pour les contrats australiens éligibles conclus sur formulaire standard avec de petites entreprises, le régime des clauses contractuelles abusives est particulièrement pertinent. Le cadre postérieur à novembre 2023 inclut les entreprises comptant moins de 100 salariés ou réalisant un chiffre d’affaires annuel inférieur à A$10 millions, sous réserve des conditions relatives au contrat et à l’entrée en vigueur. Il examine le déséquilibre significatif, la nécessité de protéger des intérêts légitimes et le préjudice. Le tribunal considère le contrat dans son ensemble ; une clause défavorable n’est pas automatiquement invalide.[^accc-contracts]

Un opérateur devrait examiner un veto commercial allégué avec le pouvoir revendiqué de modifier ses conditions, la possibilité de sortie et la limitation du recours. Leur effet combiné importe davantage qu’une clause lue isolément.

La défense ne peut pas s’arrêter à « vous avez signé ». De même, la prétention ne peut pas s’arrêter à « nous n’avions pas d’alternative ». Les deux doivent être confrontées à l’accord réel et au droit applicable.

Des institutions techniques privées ont déjà été tenues responsables

La proposition plus large selon laquelle l’expertise technique ou le statut à but non lucratif soustrairait la conduite commerciale à tout contrôle juridique a déjà été mise à l’épreuve ailleurs.

Dans American Society of Mechanical Engineers v. Hydrolevel Corp., 456 U.S. 556 (1982), la Cour suprême des États-Unis a jugé l’organisation de normalisation à but non lucratif civilement responsable, au titre du droit antitrust, des violations commises par ses agents avec une apparence d’autorité. Une interprétation technique avait été utilisée contre un produit concurrent.[^hydrolevel]

Dans Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492 (1988), la Cour a refusé l’immunité antitrust de Noerr pour la manipulation par un fabricant d’une procédure de normalisation privée. L’influence de l’association et l’adoption de son code par les autorités publiques n’ont pas transformé la conduite privée contestée en action gouvernementale protégée.[^allied-tube]

Aucun de ces arrêts ne détermine la validité d’un test des besoins d’un RIR. Ils établissent que l’appareil privé de normalisation n’est pas un refuge juridique général. Le dossier d’un opérateur doit prouver la conduite pertinente, et non emprunter le résultat d’un litige différent.

L’absence de contestation victorieuse d’une pratique particulière d’un registre ne peut pas être traitée comme un jugement la validant. L’absence de mise en œuvre est une circonstance, pas une immunité.

La perte doit figurer dans un dossier de preuve

Un retard du registre doit être analysé à travers le chemin critique de l’opérateur.

Supposons qu’un opérateur ait engagé 2 millions de dollars américains de fonds empruntés qui ne peuvent être restitués ni déployés pendant un délai supplémentaire de soixante jours. À un taux de financement annuel supposé de 10 %, l’intérêt simple pour cette période est d’environ 32 877 dollars américains. Il s’agit d’une illustration, non d’une perte de transfert observée ou d’un devis de financement actuel.

Une demande réelle devrait établir si l’argent a effectivement été immobilisé, quels intérêts ont été supportés et si la conduite contestée a causé la période supplémentaire. Un capital resté librement disponible ne peut pas être présenté comme bloqué simplement pour gonfler la demande.

La même discipline s’applique aux coûts d’adresses de remplacement, au déploiement reprogrammé et à la perte de clientèle. Un chiffre d’affaires perdu n’est pas automatiquement un bénéfice perdu. Le prix d’achat n’est pas automatiquement une perte si l’acquéreur conserve son argent. Les coûts évités et l’atténuation réussie doivent être comptabilisés.[^contract-damages]

Le dossier décisif relie quatre éléments : les exigences et les preuves ; l’action du registre et la raison indiquée ; la transaction qui aurait autrement eu lieu ; et les conséquences financières supplémentaires.

Conservez les versions des règles et de l’approbation invoquées. Séparez le temps consacré à l’obtention d’éléments d’authentification manquants du temps consacré aux questions de besoins commerciaux. Établissez quand le vendeur, le financement et le déploiement en aval étaient prêts. Consignez les obstacles indépendants avec autant de soin que ceux créés par le registre.

Pour une action fondée sur la concurrence, ajoutez des éléments montrant des effets dépassant un seul bilan : l’atteinte au choix des clients, à l’entrée ou à l’expansion. Pour une action contractuelle, identifiez l’obligation précise violée. Les demandes peuvent se recouper factuellement sans devenir juridiquement interchangeables.

Surtout, ne confondez pas une approbation finalement accordée avec l’absence de perte. Des frais de financement déjà payés ou une véritable occasion commerciale perdue ne disparaissent pas lorsqu’un ticket est clôturé.

Le montant doit être prouvé. L’institution ne doit pas être présumée dispensée d’y répondre.

La responsabilité n’achète pas un droit de gouverner

Il existe un piège à s’arrêter à l’indemnisation.

Un registre pourrait accepter davantage de responsabilité tout en conservant le même veto commercial inutile. Cela chiffrerait certaines conséquences. Cela ne corrigerait pas le problème d’autorité.

Ma position n’est pas que les RIR puissent approuver nos plans d’entreprise à condition de souscrire une assurance suffisante. C’est que l’approbation d’un plan d’entreprise n’appartient pas à la fonction commune de coordination. La responsabilité concerne le dommage déjà causé ; l’architecture consiste à supprimer le mécanisme qui peut le causer à nouveau.

Les trois principes restent les contraintes de conception. La Spécification initiale minimale limite les règles communes aux exigences vérifiables d’unicité, de contrôle, de sécurité et d’interopérabilité. La Décision future localisée laisse l’investissement, le calendrier de déploiement et les arrangements commerciaux en dehors de ces règles communes. L’Adoption volontaire empêche que les préférences institutionnelles ultérieures deviennent obligatoires par leur seule publication.[^doctrine]

L’objectif à long terme est un état portable et vérifiable indépendamment, non un comité de remplacement administrant le même test des besoins. La validité ordinaire ne devrait pas exiger l’avis permanent d’une institution sur le plan commercial d’un opérateur.

Cet objectif comporte des obligations d’ingénierie. Il faut résoudre l’authentification, les historiques contradictoires, les clés compromises, la relecture, la succession sécurisée et les frontières de compatibilité. La Note 64 reconnaît expressément les risques de sécurité et de fragmentation ; elle ne promet pas que la décentralisation supprime tous les modes de défaillance.[^doctrine]

Pendant la transition, les registres existants peuvent continuer à tenir des enregistrements utiles et à fournir des services de publication. Ces fonctions doivent rester séparables de l’arbitrage commercial. La seule réplication d’une base de données ne suffit pas à assurer la succession du RPKI : la signature, les certificats et la continuité des parties qui s’y fient exigent également une transition opérationnelle. Cette distinction est développée dans la Note 70.[^continuity]

L’objectif n’est pas de supprimer les preuves. Il est de supprimer le pouvoir discrétionnaire inutile du teneur de registre sur ce que les preuves sont autorisées à décrire.

La conclusion de l’opérateur

Pour un FAI, un opérateur télécom ou tout autre opérateur de réseau, la question n’est pas de savoir si un service d’approbation fondé sur les besoins peut devenir plus conciliant. La question est de savoir si un fournisseur de coordination doit occuper ce point de décision.

Nous supportons le coût de l’acquisition, de la capacité inutilisée, du déploiement et de la livraison aux clients. Le rôle du registre n’est pas de substituer sa prévision à la nôtre. Son rôle utile consiste à rendre le contrôle lisible et les transferts fiables sans devenir le mandant commercial.

Le need base n’est pas une preuve de contrôle. La pré-approbation n’est pas la source du droit d’un opérateur d’investir. L’adhésion ne délègue pas l’activité du membre à son teneur de registre.

Lorsqu’une obstruction ouvrant droit à une action provoque une perte économique, l’institution responsable doit répondre de la demande en vertu du droit ordinaire. Cela ne légitime pas l’obstruction une fois qu’un prix lui est attaché.

Conservez les preuves. Préservez l’unicité et la continuité. Supprimez le veto commercial.

Nos réseaux ont besoin d’enregistrements fiables. Ils n’ont pas besoin de la permission d’un registre pour avoir un avenir.

Sources et dossier historique

Les sources de politique ci-dessous établissent des exigences publiées et des débats consignés, non des constatations juridictionnelles selon lesquelles un registre particulier aurait agi illégalement. Les autorités juridiques identifient les tests et recours applicables ; l’analyse ne rapporte pas de jugement invalidant l’évaluation fondée sur les besoins des transferts de RIR. Les documents ont été examinés le 18 septembre 2026. Les dates ci-dessous identifient le document ou l’événement, sans supposer qu’une page actuelle décrive chaque transaction antérieure.

[^doctrine]: Lu Heng, [Note 64 : Spécification initiale minimale, décision future localisée et adoption volontaire]

[Note 65 : Primauté du code en fonctionnement]

[Note 72 : La Charte des droits de la coordination de l’unicité] 1er juillet 2026, notamment l’article VI. Les principes de l’auteur proviennent de l’exportation intégrale des notes de Heng.lu fournie, exportée le 3 juillet 2026 ; ils constituent le cadre analytique, non des décisions judiciaires.

[^rfc7020]: R. Housley, J. Curran, G. Huston et D. Conrad, [RFC 7020 : Le système de registre des numéros Internet], août 2013, notamment la section 2. Décrit la gestion de ressources finies, l’allocation hiérarchique et l’enregistrement ; il s’agit d’une description technique historique, non d’un jugement sur la responsabilité des transferts privés.

[^apnic-policy]: APNIC, [Politiques APNIC relatives aux ressources de numérotation Internet], APNIC-127, version 015, 20 février 2025, sections 11.1.3 et 11.2.3. Page indiquée comme active lors de l’examen.

[^arin-policy]: ARIN, [Manuel des politiques de ressources de numérotation], sections 8.5.2–8.5.7. La page récupérée affichait « Version 2025.1 – 3 mars 2026 » ; les deux éléments de cet intitulé sont conservés ici sans les réconcilier silencieusement. L’éligibilité initiale de taille minimale, les transferts plus importants ou supplémentaires et les critères alternatifs sont des dispositions distinctes.

[^ripe-policy]: RIPE, [Politiques de transfert de ressources du RIPE](https://www.ripe.net/media/documents/ripe-807.pdf), octobre 2023, sections 2 et 3.2. Note d’identification archivistique : l’URL récupérée se termine par `ripe-807.pdf`, tandis que la couverture du PDF imprime « Document ID: ripe-806 ». La politique est donc identifiée ici par son titre, sa date, ses sections et son URL de récupération. Cette source a été vérifiée visuellement sur ses trois pages.

[^apnic31]: APNIC 31, Hong Kong, [transcription des sessions 1 et 2 du Policy SIG](https://conference.apnic.net/31/31/policy/transcript.html), 2011, discussion des exigences de besoin pour les transferts. Geoff Huston a explicitement présenté son intervention comme une contribution individuelle. Les propos cités de Nigel Titley concernent le compromis de l’ancienne politique du RIPE, et non une décision juridique ni une déclaration sur l’ensemble de la politique ultérieure du RIPE.

[^prop118-history]: APNIC, [prop-118 : Pas de politique de besoin dans la région APNIC](https://www.apnic.net/community/policy/proposals/prop-118/), historique de la proposition : discussion à l’APNIC 44 le 14 septembre 2017 ; abandon le 28 février 2019.

[^prop118-discussion]: Secrétariat d’APNIC, [Discussion communautaire de prop-118](https://www.apnic.net/community/policy/proposals/prop-118/discussion-118/), résumé de la discussion de l’APNIC 44 et des contributions sur la liste, septembre 2017. Les points favorables et défavorables listés sont des arguments consignés. La mention d’un seul refus se rapporte aux douze mois précédents dans cette discussion historique ; ce n’est ni une statistique actuelle ni une mesure du préjudice commercial total.

[^apnic-preapproval]: APNIC, [Guide des transferts IPv4](https://www.apnic.net/manage-ip/manage-resources/transfer-resources/transfer-of-unused-ip-and-as-numbers/transfer-guide/), dispositions relatives à la « pré-approbation des transferts », examiné le 18 septembre 2026.

[^arin-preapproval]: ARIN, [Soumettre une demande de pré-approbation de transfert](https://www.arin.net/resources/registry/transfers/preapproval/), évaluation du besoin projeté, nouvelle vérification, délais de réponse et durée de l’approbation, examiné le 18 septembre 2026.

[^portability]: Lu Heng, [Note 67 : Quand le fournisseur d’eau dit que votre maison lui appartient](https://heng.lu/when-the-water-company-says-your-house-belongs-to-it/), 4 juin 2026. Distinction entre portabilité au niveau de la ressource et migration de l’adhésion dans l’exportation des notes fournie.

[^accc-market]: Commission australienne de la concurrence et de la consommation, [Abus de pouvoir de marché](https://www.accc.gov.au/business/competition-and-exemptions/misuse-of-market-power), examiné le 18 septembre 2026. Pouvoir de marché, contraintes concurrentielles, refus de traiter et restrictions touchant des intrants essentiels.

[^cca46]: Australie, [Competition and Consumer Act 2010, article 46](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_1/document_1.html), compilation du 27 août 2026. Le lien avec le marché et les exigences de réduction substantielle de la concurrence doivent être établis pour chaque demande.

[^cca-remedies]: Australie, [Competition and Consumer Act 2010, articles 80 et 82](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_2/document_2.html), compilation du 27 août 2026. Injonctions pertinentes et actions privées en dommages-intérêts ; le recours dépend des conditions légales et des faits.

[^apnic-agreement]: APNIC, [Accord d’adhésion](https://www.apnic.net/about-apnic/corporate-documents/documents/membership/membership-agreement/), clauses 3.1, 3.3, 5.2 et 5.3, examiné le 18 septembre 2026. Il s’agit du modèle publié ; le demandeur doit établir quel accord exécuté et quels documents incorporés régissent sa propre relation.

[^accc-contracts]: Commission australienne de la concurrence et de la consommation, [Contrats](https://www.accc.gov.au/business/selling-products-and-services/contracts), clauses contractuelles abusives, champ d’application aux petites entreprises et modifications prenant effet le 9 novembre 2023. Les règles d’entrée en vigueur, l’exigence de formulaire standard, les exclusions légales, l’application territoriale et les circonstances de chaque contrat exigent un examen distinct.

[^contract-damages]: Cour suprême de Nouvelle-Galles du Sud, [document sur la mesure des dommages-intérêts pour inexécution contractuelle](https://supremecourt.nsw.gov.au/documents/Publications/Speeches/2025-speeches/20254CLQ3-5.pdf), Commercial Law Quarterly, mars–mai 2025, notamment l’examen du principe indemnitaire, du contrefactuel d’exécution, de l’éloignement, de l’atténuation et de la preuve du préjudice. Il s’agit d’un document explicatif hébergé par la justice, non d’une affaire concernant un RIR.

[^hydrolevel]: Cour suprême des États-Unis, [American Society of Mechanical Engineers, Inc. v. Hydrolevel Corp., 456 U.S. 556](https://supreme.justia.com/cases/federal/us/456/556/), 1982, notamment p. 565–576. Décision primaire reproduite par Justia. Traite de la responsabilité antitrust d’agents agissant avec une apparence d’autorité ; ne concerne pas un RIR.

[^allied-tube]: Cour suprême des États-Unis, [Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492](https://supreme.justia.com/cases/federal/us/486/492/), 1988, notamment p. 499–511. Décision primaire reproduite par Justia. Concerne les limites de l’immunité Noerr pour la conduite privée de normalisation contestée, et non une règle générale invalidant les normes techniques.

[^continuity]: Lu Heng, [Note 70 : Le sophisme de la continuité du registre — protéger le registre, pas le gardien](https://heng.lu/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/), 24 juin 2026. Continuité des fonctions du registre, isolement des litiges et succession du RPKI, d’après l’exportation des notes fournie.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/fr/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) a formulé la théorie de l’Internet décentralisé, un tournant dans l’histoire d’Internet.
