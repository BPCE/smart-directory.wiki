[]{.c2}

smartDirectory (mission smart2) {#h.d64k7oq1co97 .c125 .c17 .c54}
===============================

Document de liaison équipe en date du 13 déc. 2024 {#h.qbwuqspiw4j4 .c67 .c17 .c54}
--------------------------------------------------

Livrables[ envisageables]{.c253 .c44 .c169 .c267 .c100} {#h.8tg6t37q4ekl .c67 .c17 .c54}
-------------------------------------------------------

[]{.c2}

  --------------------- ---------------------------------------------------------------------
  [Juillet 2024]{.c2}   [Proposition du smartDirectory]{.c2}
  []{.c2}               [Spécifications générales du smartDirectory]{.c2}
  []{.c2}               [Encapsulation des fonctions blockchain pour l'app smartphone]{.c2}
  []{.c2}               [Mise à disposition des API sur GitLab]{.c2}
  []{.c2}               [Spécifications des smartTokens]{.c2}
  []{.c2}               [Proposition de l'interface smartphone]{.c2}
  []{.c2}               [smartDirectory avec test python]{.c2}
  []{.c2}               [fonction spécifique smartDirectory pour App smartphone]{.c2}
  []{.c2}               [Application smartphone]{.c2}
  --------------------- ---------------------------------------------------------------------

[]{.c2}

------------------------------------------------------------------------

[]{.c20} {#h.g57y8iy4cip1 .c27 .c17 .c94}
--------

[Rappel des principes initiaux]{.c20} {#h.7uzyvapoymjm .c27 .c17}
-------------------------------------

[]{.c2}

[[Voir le détail complet de la
proposition](https://www.google.com/url?q=https://docs.google.com/document/d/1wPvoksIErxEp9Ai45ywboklO2XrIgIba7xQ4swaSMWc/edit?usp%3Dsharing&sa=D&source=editors&ust=1734179208066998&usg=AOvVaw3-DosO8WkTnsgjxMN6MxDl){.c9}]{.c66}

[]{.c2}

[Avec l\'explosion anticipée du nombre de smartContracts due à la
tokenisation de l\'économie et l\'account abstraction, nous pensons que
la première étape doit être la facilité de création de listes de
références pour des accès privatifs ou publics, hors de la blockchain ou
en interne de la blockchain.]{.c44}

[]{.c2}

[![](SmartDirectory.Images/90d73442c2169f1166c2a5c9fe8191fd30215bb7.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

[En synthèse, nous identifions les besoins génériques suivants :]{.c2}

-   [une facilité de déploiement de nouveaux smartContracts,]{.c2}
-   [une capacité de contrôle de la validité de ces smartContracts par
    un utilisateur externe à la blockchain,]{.c2}
-   [une capacité de contrôle de la validité de ces smartContracts par
    un autre smartContract,]{.c2}
-   [une nécessité d'identifier des écosystèmes de smartContracts pour
    en faire une analyse,]{.c2}
-   [une capacité de maintenir à jour ces écosystèmes.]{.c2}

[]{.c2}

[Cas d'usages]{.c20} {#h.o0vtrmwpkx3s .c27 .c17}
--------------------

[![](SmartDirectory.Images/380a17a4a2d3991cd1fe1d2560fb1e36cb5e2ce5.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

[Le smartDirectory possède un paramètre majeur (AdminCode) non
modifiable qui permet de choisir lors du déploiement entre :]{.c2}

-   [la gestion administrée ("parentsAuthorized")]{.c2}
-   [la gestion ouverte ('selfDeclaration\")]{.c2}

### [Le mode administré (permissioned)]{.c10} {#h.qo11harb1h78 .c46 .c17}

[![](SmartDirectory.Images/a7e9a348e6cc5c6c3131c0678d9289d83617246b.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[Dans le cas de la gestion administré, l'administrateur peut indiquer 2
adresses dites "parent".]{.c2}

### []{.c10} {#h.1sf5vxiyo8rx .c46 .c17 .c156}

### [Le mode ouvert (permissionless)]{.c10} {#h.wyjsih7lgi8x .c46 .c17}

[![](SmartDirectory.Images/e0fa0229b2ceaa9a0f5e955d46eff915b7fcdd56.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[Le périmètre du projet]{.c20} {#h.c2oofqfxs9sk .c27 .c17}
------------------------------

[]{.c2}

[![](SmartDirectory.Images/56b0f3b512d52c5a3cac7407b94938f0f235337d.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

### []{.c10} {#h.w13a49w8z25a .c46 .c17 .c156}

### [Les points de vigilances]{.c10} {#h.5ih4sgf2yipr .c46 .c17}

[]{.c2}

[L'utilisation d'un smartDirectory implique cependant des points de
vigilance complémentaires :]{.c2}

[]{.c2}

-   [Assurer un niveau de sécurité et de résilience]{.c44}[ du système
    d\'autorisation et de vérification des informations
    enregistrées.]{.c2}

[]{.c2}

-   L'adresse du déclarant est importante mais bien moindre que celle de
    l'administrateur. La [validité et la permanence de l'adresse de
    l'administrateur est essentielle]{.c44}[ et notre réponse passe par
    l'utilisation d'un wallet hybride décrit plus loin. Ce wallet
    hybride peut être personnel ou d'entreprise. De la même manière, un
    déclarant peut mettre en œuvre un wallet hydride.]{.c2}

[]{.c2}

-   [L'autre point réside dans la capacité de l'administrateur à
    enregistrer de nouveaux "déclarants" et de les désactiver le cas
    échéant.]{.c2}

[]{.c2}

[]{.c2}

-   [Considérer l'utilisation d'un système de stockage
    décentralisé]{.c44}[ au cas où il serait nécessaire de stocker des
    données plus importantes.]{.c2}

[]{.c2}

-   [Le smartDirectory ne gère que des adresses et, de manière limitée,
    des URI comme point d'entrée sur le Web2.]{.c2}

[]{.c2}

-   En cas de nécessité de réaliser un écosystème plus large, il est
    possible de coupler un smartToken de type [ERC721]{.c44}[ qui va
    lister des fichiers identifiés en tant que NFT et gérer les
    autorisations d'accès vers le stockage. Les fichiers sont
    potentiellement sur IPFS mais de manière plus pragmatique dans un
    monde professionnel, sur un  "conservateur de fichiers",
    c'est-à-dire un serveur de fichiers qui ne délivre des fichiers
    qu'en fonction des autorisations lues sur le NFT correspondant. De
    plus, l\'authentification des requêtes vers le conservateur de
    fichiers se fait au travers du wallet hybride pour plus de sécurité
    : ainsi le conservateur de fichiers opère sans nécessité de lui
    adjoindre des fonctions d'administration.]{.c2}

[]{.c2}

[]{.c2}

-   Architecture et fonctionnement dans un [écosystème
    multichain.]{.c13}

[]{.c13}

-   [La gestion multichain se fait manuellement par l'administrateur au
    travers de la création de plusieurs smartDirectory.]{.c2}

[]{.c2}

-   [Une deuxième étape pourrait aborder la faisabilité d'un smartToken
    d'une chaîne pour lire un smartDirectory d'une autre chaîne. L'ajout
    d'un paramètre "chainID" en plus de "contractVersion" et de
    "contractType" serait un minimum. L'utilisation des informations "on
    chain" par des smartcontracts nécessiterait une passerelle
    inter-chain.]{.c56}

[]{.c56}

-   [Évaluer l\'architecture de la solution pour un système
    de]{.c71}[blockchains permissionnées]{.c71
    .c44}[ (Consortium).]{.c56}

[]{.c56}

-   [La proposition s'accorde bien sur une architecture permissionnée
    car, même dans un cadre de consortium, il est nécessaire de
    permettre à ses membres d'exposer l\'état de leur smartcontracts
    (actif, inactif, version ...). L'utilisation des informations du
    smartDirectory par les smartcontracts permet de restreindre les
    accès à un sous-ensemble des membres.]{.c56}

[]{.c56}

-   [Utilisation éventuelle d'un système d']{.c71}[autorisation
    multipartite]{.c71 .c44}[ (DAO, Multisig).]{.c56}

[]{.c56}

-   [Ceci est possible avec un wallet hydride. Nous pensons qu'il reste
    préférable que les fonctions du système d'autorisation multipartite
    restent externes et non intégrées au smartDirectory.]{.c56}

[]{.c56}

### []{.c10} {#h.kkv83aajowtr .c46 .c17 .c156}

------------------------------------------------------------------------

### []{.c10} {#h.r3tc3ok2w14d .c46 .c17 .c156}

### [Zoom sur le wallet hybride (hors proposition)]{.c10} {#h.n91bjk1xb40 .c46 .c17}

[]{.c2}

[Hybride signifie ici que le wallet est scindé en 2 parties: une partie
sur un moyen d\'accès (mobile ou web) et une partie sur un smart
contract.]{.c2}

[]{.c2}

[Le smart contract représente la personne ou la société sur la
blockchain et son adresse ne change pas. Les clés d\'accès à ce contrat
ne sont attribuées qu\'après validation auprès d'un fournisseur
d\'identité numérique. La réattribution en cas de perte suit le même
mécanisme.]{.c2}

[]{.c2}

[L'utilisation d'un wallet hybride permet donc la permanence et la
conservation des assets même en cas de perte des clés d'accès. Ceci
répond aux interrogations sur la sécurité et la résilience.]{.c2}

[]{.c2}

[Le schéma suivant présente sommairement son fonctionnement.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/cff33d896e9bf1fac9ed2cf635afb28da4c06434.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

[Le wallet hybride permet de décliner ensuite un wallet pour les
administrateurs et collaborateurs d'une entreprise.]{.c2}

------------------------------------------------------------------------

[]{.c20} {#h.nz4x6nhuq8ic .c27 .c17 .c94}
--------

[Présentation du smartDirectory]{.c20} {#h.9wvj52shav0a .c27 .c17}
--------------------------------------

[]{.c2}

[Le smartDirectory est un smartContract qui va faire office de référence
et de sommaire pour des adresses de la blockchain utilisée.]{.c2}

### [Définitions et nommage]{.c10} {#h.466xpcimh9fm .c46 .c17}

-   [smartDirectoryAddress]{.c44}[: adresse du smart contract
    "smartDirectory".]{.c2}
-   [déclarant ("registrant")]{.c44}[: acteur externe identifié par son
    adresse et à même d'enregistrer des "references"]{.c2}
-   [registrantAddress]{.c44}[ : adresse du déclarant.]{.c2}
-   [Reference:]{.c44} adresse de smart contract déclarée et conservée
    dans la liste des "references" du smartDirectory[.]{.c2}
-   [projectId]{.c44}[ : code projet du déclarant associé à l\'adresse
    du smartContract déclaré.]{.c2}

[]{.c2}

[]{.c2}

[Les structures du smartDirectory]{.c20} {#h.d3k6n9cew5j5 .c27 .c17}
----------------------------------------

[]{.c2}

[![](SmartDirectory.Images/c274f18555936aafd71cae771f33c4605d514c8a.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

### [Table des références]{.c10} {#h.mnso439rvz5z .c46 .c17}

[Cette table contient tous les référencements sur la base du "record"
suivant :]{.c2}

-   [registrantAddress]{.c44}[ : adresse du déclarant (EOA ou
    smartContract), utilisation possible comme index de lecture de la
    table.]{.c2}
-   [referenceAddress]{.c44}[ : adresse du smartContract déclaré
    (référence). Cette adresse peut aussi être une EOA. index de
    lecture.]{.c2}
-   [projectId]{.c44}[ : une chaîne de caractères représentant le code
    projet.]{.c2}

[]{.c2}

[Variables complémentaires associées à ce record, écrites une fois et
non modifiables :]{.c2}

[]{.c2}

-   [referenceType]{.c44}[ : chaîne de caractères.]{.c2}
-   [referenceVersion]{.c44}[: chaîne de caractères.]{.c2}
-   [referenceStatus]{.c44}[ : sous-liste qui peut être parcourue
    (premier index : 1) et comprenant]{.c2}

```{=html}
<!-- -->
```
-   [status]{.c176}[ : le statut du référencement. Champ string,
    modifiable uniquement par le déclarant. La sémantique de ce statut
    est à la main du déclarant, une signification explicite est
    conseillée (par ex: en production, en suspens, abandonné, etc...) ou
    une URI d'explication.]{.c2}
-   [timestamp]{.c176}[ : horodatage de l'écriture lors de la création
    ou du changement de statut.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/d0ae2d40289aa6e73d2a0b7030e0b3daa06659a4.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

#### []{.c16} {#h.f5k25i46syxy .c28 .c17}

------------------------------------------------------------------------

#### []{.c16} {#h.jq64zjyp0g9r .c28 .c17}

#### .smartDirectoryReferenceEoaCreate [(smartDirectoryAddress, referenceAddress, projectId, referenceType, referenceVersion, status)]{.c16} {#h.qffe8lv4iiry .c33 .c17 .c54}

[]{.c2}

Cette fonction permet la création[ d'un nouvel enregistrement dans la
table des référencements.]{.c2}

[]{.c2}

-   [L'adresse du déclarant n'est pas explicitement dans les paramètres
    car c'est l'adresse qui signe la transaction de création]{.c2}
-   [l'horodatage (timestamp) est mis automatiquement lors de la
    création du record.]{.c2}
-   [le statut (status) est une chaîne de caractère libre qui peut être
    sous forme d'un "URI"]{.c2}
-   [Valeur de retour: retour un tx\_hash pour vérifier le minage côté
    client.]{.c2}

[]{.c2}

[S'il existe déjà un record de l'adresse déclarée (référence) par ce
déclarant alors faire un "revert".]{.c2}

[]{.c2}

[Il existe 2 stratégies d'utilisation de cette fonction suivant le
paramétrage du smartDirectory au moment de sa création :]{.c2}

[]{.c2}

-   [Mode permissionné]{.c44} ("parentAuthorized") : enregistrement
    préalable des déclarants^[\[43\]](#ftnt43){#ftnt_ref43}^[  par les
    adresses parent du smartDirectory ("AdminCode = 0") :]{.c2}

```{=html}
<!-- -->
```
-   [Si le déclarant n'est pas présent lorsqu'il déclare une référence
    -\> rejet de la référence.]{.c2}
-   [Si le déclarant est bien présent dans la table des déclarants
    lorsqu'il déclare une référence -\> ajout de la référence.]{.c2}

[]{.c2}

-   [Mode permissionless]{.c44}[ ("self Declaration") : enregistrement
    en simultané du déclarant ("AdminCode = 1") :]{.c2}

```{=html}
<!-- -->
```
-   [Si le déclarant n'est pas présent -\> ajout dans la table des
    déclarants et ajout de la référence.]{.c2}
-   [Si le déclarant est présent -\> ajout de la référence.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/ed10a08162d45b7dec6d5966c6bd960a003bc0f2.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 353.00px; height: 153.00px;"}

[]{.c2}

La fonction solidity appelée est "[createReference\"]{.c106}du
smartContract"SmartDirectory.sol\" [:]{.c124}

[]{.c80 .c85 .c106}

+-----------------------------------------------------------------------+
| [ \@SimpleFunction(description = \"create a new smartContract         |
| reference in the SmartDirectory\")]{.c2}                              |
|                                                                       |
|     public String [smartDirectoryReferenceEoaCreate]{.c117}[ (String  |
| smartDirectoryAddress, String referenceAddress,]{.c2}                 |
|                                                                       |
| [                                                    String           |
| projectId, String referenceType, String referenceVersion,]{.c2}       |
|                                                                       |
| [                                                    String status)   |
| {]{.c2}                                                               |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String tx\_hash;]{.c2}                                       |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            tx\_hash = doTransaction(]{.c2}                          |
|                                                                       |
|                     folderContract.[createReference]{.c106}[(]{.c2}   |
|                                                                       |
| [                            referenceAddress,]{.c2}                  |
|                                                                       |
| [                            projectId,]{.c2}                         |
|                                                                       |
| [                            referenceType,]{.c2}                     |
|                                                                       |
| [                            referenceVersion,]{.c2}                  |
|                                                                       |
| [                            status]{.c2}                             |
|                                                                       |
| [                    ),]{.c2}                                         |
|                                                                       |
| [                    \"createReference\");]{.c2}                      |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryReferenceEoaCreate: \" + e.getMessage();]{.c2}          |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            tx\_hash = message;]{.c2}                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return tx\_hash;]{.c2}                                       |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

[]{.c2}

#### [.smartDirectoryReferenceStatusEoaUpdate (smartDirectoryAddress, referenceAddress, status)]{.c16} {#h.orj9w5n4ejiq .c33 .c17 .c54}

[]{.c2}

Cette fonction permet d'ajouter un nouveau [statut]{.c135} et le
[timestamp]{.c135} associé dans la sous-liste
[referenceStatus]{.c44}[ pour la referenceAddress passée en paramètre
:]{.c2}

[]{.c2}

-   [Si la referenceAddress n'existe pas faire un "revert".]{.c2}
-   Si la referenceAddress existe dans la table des déclarants, la
    transaction d'update est signée par l'adresse du déclarant et un
    nouvel enregistrement est fait dans la sous-liste
    [referenceStatus]{.c44}[ avec le nouveau statut et l'horodatage
    associé.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/600d0d479e2d45e76270eea1edcd49b6037c66db.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 387.00px; height: 101.00px;"}

[]{.c2}

La fonction solidity appelée est "[updateReferenceStatus\"]{.c124}du
smartContract"SmartDirectory.sol\" [:]{.c124}

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"update status of a                  |
| reference\")]{.c2}                                                    |
|                                                                       |
|     public String                                                     |
| [smartDirectoryReferenceStatusEoaUpdate]{.c117}[ (String              |
| smartDirectoryAddress, String referenceAddress,]{.c2}                 |
|                                                                       |
| [                                                       String        |
| status) {]{.c2}                                                       |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String tx\_hash;]{.c2}                                       |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            tx\_hash = doTransaction(]{.c2}                          |
|                                                                       |
|                                                                       |
| folderContract.[updateReferenceStatus]{.c124}[(referenceAddress,      |
| status),]{.c2}                                                        |
|                                                                       |
| [                    \"updateReferenceStatus\");]{.c2}                |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryReferenceStatusEoaUpdate: \" + e.getMessage();]{.c2}    |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            tx\_hash = message;]{.c2}                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return tx\_hash;]{.c2}                                       |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

[]{.c2}

#### [.smartDirectoryReferenceGet (smartDirectoryAddress, referenceAddress)]{.c16} {#h.9hhohs7kt2kl .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet la lecture d'une "reference" en connaissant
uniquement l'adresse du smartContract référencé (la referenceAddress).
C'est la fonction principale d'utilisation du smartDirectory.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/d73462676f4eb563ea4e150317a26f7aaaf00936.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 307.00px; height: 75.00px;"}

[]{.c2}

[La fonction retourne un dictionnaire contenant :]{.c2}

-   [registrantAddress]{.c44}[ : l'adresse du déclarant.]{.c2}
-   [registrantIndex]{.c44}[ : l'index du déclarant (si = à 0, le
    déclarant est désactivé et ne peut plus ajouter de référence).]{.c2}
-   [projectId]{.c44}[ : l'identification du projet auquel appartient le
    smartContract référencé.]{.c2}
-   [referenceType]{.c44}[ : le type de smartContract (champ libre à la
    main du déclarant).]{.c2}
-   [referenceversion]{.c44}[ : la version du smartContract (champ libre
    à la main du déclarant).]{.c2}
-   [latestStatus]{.c44}[ : le dernier statut déclaré dans la sous-liste
    referenceSatus.]{.c2}
-   [latestTimeStamp]{.c44}[ : le timestamp associé au dernier statut
    déclaré dans la sous-liste referenceSatus.]{.c2}
-   [lastStatusIndex]{.c44}[ : l'index de ce dernier statut.]{.c2}

[]{.c2}

[Si la référence n'existe pas, le dictionnaire retourné comporte un code
erreur]{.c2}

[]{.c2}

[]{.c2}

  -------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
  [paramètres]{.c137 .c68}         []{.c137 .c68}
  [retour valide]{.c137 .c68}      []{.c137 .c68}
  [retour en erreur]{.c137 .c68}   [{\"Error smartDirectoryReferenceGet\":\"Contract Call has been reverted by the EVM with the reason: \'execution reverted: unknown reference\'.\"}]{.c166}
  -------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------

[.]{.c2}

[]{.c2}

La fonction appelle les fonctions "[getReference]{.c124}" et
\"[getReferenceLastStatusIndex\"]{.c124}[du smartContract
"SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"get smartContract reference         |
| details\")]{.c2}                                                      |
|                                                                       |
| [    public Object smartDirectoryReferenceGet(String                  |
| smartDirectoryAddress, String referenceAddress) {]{.c2}               |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Tuple8\<String, BigInteger, String, String, String, String,  |
| String, BigInteger\> reference;]{.c2}                                 |
|                                                                       |
| [        BigInteger lastStatusIndex;]{.c2}                            |
|                                                                       |
| [        Map\<String, String\> result\_dict = new                     |
| HashMap\<\>();]{.c2}                                                  |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            reference =                                              |
| folderContract.getReference(referenceAddress).send();]{.c2}           |
|                                                                       |
| [            lastStatusIndex = folde                                  |
| rContract.getReferenceLastStatusIndex(referenceAddress).send();]{.c2} |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [            result\_dict.put(\"registrantAddress\",                  |
| reference.component1());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"registrantIndex\",                    |
| reference.component2().toString());]{.c2}                             |
|                                                                       |
| [            result\_dict.put(\"referenceAddress\",                   |
| reference.component3());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"projectId\",                          |
| reference.component4());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"referenceType\",                      |
| reference.component5());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"referenceVersion\",                   |
| reference.component6());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"lastStatus\",                         |
| reference.component7());]{.c2}                                        |
|                                                                       |
| [            result\_dict.put(\"lastTimestamp\",                      |
| reference.component8().toString());]{.c2}                             |
|                                                                       |
| [            result\_dict.put(\"lastStatusIndex\",                    |
| lastStatusIndex.toString());]{.c2}                                    |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            result\_dict.put(\"Error smartDirectoryReferenceGet\",   |
| e.getMessage());]{.c2}                                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result\_dict;]{.c2}                                   |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartDirectoryReferenceStatusAtIndexGet (smartDirectoryAddress, referenceAddress, statusIndex)]{.c16} {#h.py78jmacoqou .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet la lecture d'un index de la sous-liste des
statuts.]{.c2}

[]{.c2}

[La fonction .smartDirectoryReferenceGet renvoie le triplet (dernier
statut, dernier timestamp, dernier index) ce qui devrait subvenir à la
plupart des besoins. Cependant, en ayant le dernier index, il devient
facile de faire une boucle dans la requête d'interrogation pour obtenir
si besoin l'historique des statuts.]{.c2}

[]{.c2}

[La fonction .smartDirectoryReferenceStatusGet retourne donc :]{.c2}

-   [le statut à l'index de la requête]{.c2}
-   [le timestamp à l'index de la requête]{.c2}

[![](SmartDirectory.Images/cabfa2a2efdde2ec014a7c11412ff4ae232a7be5.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 478.00px; height: 118.00px;"}

La fonction solidity appelée est "[getReferenceStatus\"]{.c124}du
smartContract"SmartDirectory.sol\" :

[]{.c2}

+-----------------------------------------------------------------------+
| [   \@SimpleFunction(description = \"return reference status and      |
| timestamp at a given index\")]{.c2}                                   |
|                                                                       |
|     public Object [smartDirectoryReferenceStatusGet]{.c117}[(String   |
| smartDirectoryAddress, String referenceAddress,]{.c2}                 |
|                                                                       |
| [                                                   int statusIndex)  |
| {]{.c2}                                                               |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Tuple2\<String, BigInteger\> results\_raw;]{.c2}             |
|                                                                       |
| [        Map\<String, String\> result\_dict = new                     |
| HashMap\<\>();]{.c2}                                                  |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             results\_raw =                                            |
| folderContract.[getReferenceStatus]{.c124}[(referenceAddress,         |
| BigInteger.valueOf(statusIndex)).send();]{.c2}                        |
|                                                                       |
| [            result\_dict.put(\"status\",                             |
|  results\_raw.component1());]{.c2}                                    |
|                                                                       |
| [            result\_dict.put(\"timestamp\",                          |
| results\_raw.component2().toString());]{.c2}                          |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            result\_dict.put(\"error\",                              |
|  \"smartDirectoryReferenceStatusGet \" + e.getMessage());]{.c2}       |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result\_dict;]{.c2}                                   |
|                                                                       |
|     }                                                                 |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ----------------------------- ----------------
  [paramètres]{.c137 .c68}      []{.c137 .c68}
  [retour valide]{.c137 .c68}   []{.c2}
  ----------------------------- ----------------

[.]{.c2}

[]{.c2}

#### .smartDirectoryReferencesLists[Get (smartDirectoryAddress, registrantAddress)]{.c16} {#h.ijcxrb1csorq .c33 .c17 .c54}

[]{.c2}

Cette fonction donne les deux listes (liste des adresses déclarées,
liste des codes projets associés) pour l' adresse de déclarant passée en
paramètre.

[]{.c2}

[![](SmartDirectory.Images/6814c22d686bdf3183bd4510d49824d29ea81911.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 344.00px; height: 82.00px;"}

[]{.c2}

[⚠️]{.c98}[Comme à chaque adresse déclarée (reference) correspond un
code projet (projectId), ces deux listes ont la même taille et sont
ordonnées pour que l'index de la liste des adresses déclarées
corresponde à l'index du code projet.]{.c2}

[]{.c2}

La fonction solidity appelée est "[getReferencesLists\"]{.c124}du
smartContract"SmartDirectory.sol\" :

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"return a list of                    |
| reference/projectId for a given registrant address\")]{.c2}           |
|                                                                       |
|     public Object [smartDirectoryReferencesListsGet]{.c117}[(String   |
| smartDirectoryAddress,]{.c2}                                          |
|                                                                       |
| [                                                   String            |
| registrantAddress) {]{.c2}                                            |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Tuple2\<List\<String\>, List\<String\>\> results\_raw;]{.c2} |
|                                                                       |
| [        Map\<String, List\<String\>\> result\_dict = new             |
| HashMap\<String, List\<String\>\>();]{.c2}                            |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             results\_raw = folderC                                    |
| ontract.[getReferencesLists]{.c124}[(registrantAddress).send();]{.c2} |
|                                                                       |
| [            List\<String\> listAddresses = new                       |
| ArrayList\<String\>();]{.c2}                                          |
|                                                                       |
| [            List\<String\> listProjetIDs = new                       |
| ArrayList\<String\>();]{.c2}                                          |
|                                                                       |
| [            for (int i = 0; i\< results\_raw.component1().size();    |
| i++){]{.c2}                                                           |
|                                                                       |
| [                                                                     |
| listAddresses.add(results\_raw.component1().get(i));]{.c2}            |
|                                                                       |
| [                                                                     |
| listProjetIDs.add(results\_raw.component2().get(i));]{.c2}            |
|                                                                       |
| [            }]{.c2}                                                  |
|                                                                       |
| [            result\_dict.put(\"referenceList\",                      |
| listAddresses);]{.c2}                                                 |
|                                                                       |
| [            result\_dict.put(\"projectIdList\",                      |
| listProjetIDs);]{.c2}                                                 |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            List\<String\> listErrors = new                          |
| ArrayList\<String\>();]{.c2}                                          |
|                                                                       |
| [            listErrors.add(\"smartDirectoryReferencesListsGet: \" +  |
| e.getMessage());]{.c2}                                                |
|                                                                       |
| [            result\_dict.put(\"Error\", listErrors);]{.c2}           |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result\_dict;]{.c2}                                   |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

+-----------------------------------+-----------------------------------+
| [paramètres]{.c2}                 | []{.c137 .c68}                    |
|                                   |                                   |
|                                   | []{.c137 .c68}                    |
+-----------------------------------+-----------------------------------+
| [retour valide]{.c2}              | []{.c137 .c68}                    |
+-----------------------------------+-----------------------------------+

[.]{.c2}

#### [.smartDirectoryReferencesCountGet (smartDirectoryAddress, registrantAddress)]{.c16} {#h.n1la6zornivf .c33 .c17 .c54}

[]{.c2}

Cette fonction donne la taille de la liste précédente. Cela peut être
utile pour modifier l'UX de l'utilisateur en cas de taille importante.

[]{.c2}

[![](SmartDirectory.Images/f8c82e6179c5a30a796bb7770ecff4b7bfa45ea0.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 350.00px; height: 77.00px;"}

[]{.c2}

La fonction solidity appelée est
"[getRegistrantReferencesCount\"]{.c124}du
smartContract"SmartDirectory.sol\" :

[]{.c80 .c85 .c124}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"get registrant references       |
| count\")]{.c2}                                                        |
|                                                                       |
|     public int [smartDirectoryReferencesCountGet]{.c117}[(String      |
| smartDirectoryAddress, String registrantAddress) {]{.c2}              |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        BigInteger result;]{.c2}                                     |
|                                                                       |
| [        int resultInt;]{.c2}                                         |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             result = folderContract.[g                                |
| etRegistrantReferencesCount]{.c124}[(registrantAddress).send();]{.c2} |
|                                                                       |
| [            resultInt = result.intValue();]{.c2}                     |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryReferencesCountGet: \" + e.getMessage();]{.c2}          |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            resultInt = -1;]{.c2}                                    |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return resultInt;]{.c2}                                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

------------------------------------------------------------------------

### []{.c10} {#h.qfzg6mhogluq .c46 .c17 .c156}

### [Table des déclarants (registrants Table)]{.c10} {#h.okc367tpmj .c46 .c17}

[![](SmartDirectory.Images/c2a6ef869384680365daa71d67a2249a1b4ef01b.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

Une table des déclarants est créée et mise à jour soit explicitement
pour chaque nouveau déclarant soit le cas échéant à chaque nouvelle
création de record dans la table des référencement, ceci en fonction de
la stratégie d'utilisation (voir la fonction
[.]{.c309}[smartDirectoryReferenceEoa]{.c120}[Create]{.c120}[)]{.c161
.c216 .c191}

[]{.c2}

[La stratégie d'utilisation est donnée par le paramétrage de l'
"AdminCode" du smartDirectory :]{.c2}

[]{.c2}

-   [Mode permissionné ("parentAuthorized") :]{.c44} l' ["AdminCode" =
    0]{.c51}[. Les adresses des déclarants doivent être au préalables
    enregistrées par un des parents (parentAddress1 ou 2). Si les
    parents veulent être eux-mêmes des déclarants, ils doivent
    s'auto-déclarer dans la table.]{.c2}
-   [Mode permissionless ("selfDeclaration") :]{.c44} l' ["AdminCode" =
    1]{.c51}[. Toutes les adresses se déclarent automatiquement lors de
    la première déclaration.]{.c2}

[]{.c2}

[Cette table des déclarants est constituée de 3 éléments :]{.c2}

1.  [l'adresse d'un déclarant,]{.c2}
2.  [une chaîne de caractère à la disposition du déclarant afin d'y
    déposer une URI d'information. Cette chaîne de caractère est mise à
    jour dans un deuxième temps par le déclarant.]{.c2}
3.  [Un index, représentant le n°d'ordre de l'enregistrement du
    déclarant dans la table.]{.c2}

#### []{.c16} {#h.nj7jkxvecs3b .c28 .c17}

------------------------------------------------------------------------

#### []{.c16} {#h.brgun3yljivs .c28 .c17}

#### .smartDirectoryRegistrantEoaCreate (smartDirectoryAddress, registrantAddress) {#h.391q5yn45vsd .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet la création d'un nouveau déclarant par une
adresse parent.]{.c2}

[]{.c2}

[L'usage de cette fonction est conditionné :]{.c2}

[]{.c2}

-   [Le SmartDirectory doit être dans un état activé
    (ActivationCode.active). Cela empêche des modifications si le
    smartDirectory est déployé mais inactif.]{.c2}
-   [Cette fonction n'est disponible que dans le mode "parentAuthorized"
    (AdminCode=0) : seuls les administrateurs (parentAddress1 ou 2)
    peuvent créer un registrant.]{.c2}
-   [L\'adresse donnée (registrantAddress) ne doit pas déjà être
    enregistrée.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/206ec43eff1c62d10f2a86f5fba878f14d876ffa.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 349.00px; height: 80.00px;"}

La fonction solidity appelée est \"[createRegistrant]{.c124}[\" du
smartContract "SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"create a registrant address in      |
| registrants data structure, only parents\")]{.c2}                     |
|                                                                       |
|     public String [smartDirectoryRegistrantEoaCreate]{.c117}[(String  |
| smartDirectoryAddress, String registrantAddress) {]{.c2}              |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String tx\_hash;]{.c2}                                       |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            tx\_hash = doTransaction(]{.c2}                          |
|                                                                       |
|                                                                       |
| folderContract.[createRegistrant]{.c124}[(registrantAddress),]{.c2}   |
|                                                                       |
| [                    \"createRegistrant\");]{.c2}                     |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryRegistrantEoaCreate: \" + e.getMessage();]{.c2}         |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            tx\_hash = message;]{.c2}                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return tx\_hash;]{.c2}                                       |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[.]{.c2}

------------------------------------------------------------------------

[]{.c2}

#### [.smartDirectoryRegistrantEoaDisable (smartDirectoryAddress, registrantAddress)]{.c16} {#h.hiltf1sb4icb .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet de désactiver un déclarant, charge au
vérificateur de voir s'il continue de faire confiance aux références
même si le déclarant n'est plus autorisé.]{.c2}

#### [![](SmartDirectory.Images/905c23bd70862c3a5d4d4c4261c034a99cd905ac.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 433.00px; height: 94.00px;"} {#h.mb99ukpm3l3x .c33 .c17 .c54}

[La désactivation d'un déclarant se traduit par la mise à 0 de l'index
associé à son adresse dans la table des déclarants (et non par
l'effacement de son adresse dans la table) :]{.c2}

[]{.c2}

[        Index  = 0 =\> déclarant enregistré mais invalidé (ne peut plus
créer de référence).]{.c2}

[        Index  \>= 1 =\> déclarant enregistré et valide (peut créer des
références).]{.c2}

[]{.c2}

[L'usage de cette fonction est conditionné :]{.c2}

[]{.c2}

-   [Le SmartDirectory doit être dans un état activé
    (ActivationCode.active).]{.c2}
-   [L'index de l'adresse donnée en paramètre est \> à 0.]{.c2}
-   [Cette fonction n'est disponible que dans le mode "parentAuthorized"
    (AdminCode=0) : seuls les administrateurs (parentAddress1 ou 2)
    peuvent l'utiliser et invalider un déclarant (registrant).]{.c2}

[]{.c2}

La fonction solidity appelée est \"[disableRegistrant]{.c124}[\" du
smartContract "SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"del a registrant address in     |
| registrants data structure, only parents\")]{.c2}                     |
|                                                                       |
|     public String [smartDirectoryRegistrantEoaDisable]{.c117}[(String |
| smartDirectoryAddress, String registrantAddress) {]{.c2}              |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String tx\_hash;]{.c2}                                       |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            tx\_hash = doTransaction(]{.c2}                          |
|                                                                       |
|                                                                       |
| folderContract.[disableRegistrant]{.c106}[(registrantAddress),]{.c2}  |
|                                                                       |
| [                    \"delRegistrant\");]{.c2}                        |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error smartDirectoryRegistrantEoaDel: |
| \" + e.getMessage();]{.c2}                                            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            tx\_hash = message;]{.c2}                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return tx\_hash;]{.c2}                                       |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
|                                                                       |
| []{.c2}                                                               |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

#### .smartDirectoryRegistrantLastIndexGet (smartDirectoryAddress) {#h.3gcupnn4bvm8 .c33 .c17 .c54}

[]{.c2}

Cette fonction permet de connaître le dernier index de la liste des
déclarants.

[]{.c2}

[![](SmartDirectory.Images/23245915b02b46c0b01f421b883f8346162b2de0.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 359.00px; height: 57.00px;"}

La fonction solidity appelée est \"[getRegistrantLastIndex]{.c124}[\" du
smartContract "SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"get the last index of the declared  |
| registrants\")]{.c2}                                                  |
|                                                                       |
|     public int [smartDirectoryRegistrantLastIndexGet]{.c117}[(String  |
| smartDirectoryAddress) {]{.c2}                                        |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3, transactionManager,  |
| new DefaultGasProvider());]{.c2}                                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        BigInteger result;]{.c2}                                     |
|                                                                       |
| [        int resultInt;]{.c2}                                         |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             result =                                                  |
| folderContract.[getRegistrantLastIndex]{.c124}[().send();]{.c2}       |
|                                                                       |
| [            resultInt = result.intValue();]{.c2}                     |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            android.util.Log.e(LOG\_TAG, \"Exception:                |
| smartDirectoryRegistrantLastIndexGet\" + e.getMessage());]{.c2}       |
|                                                                       |
| [            resultInt = -1;]{.c2}                                    |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return resultInt;]{.c2}                                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[.smartDirectoryRegistrantAtIndexGet (smartDirectoryAddress,
index)]{.c16}

[]{.c2}

Cette fonction permet de lire l'adresse d'un déclarant en donnant son
index. Avec le [lastIndex]{.c44}[, il est donc possible de reconstituer
la liste complète des déclarants.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/4706a472659748aec8a92370fc93efaafeed8dc1.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 349.00px; height: 78.00px;"}

[]{.c2}

La fonction solidity appelée est "[getRegistrantAtIndex\"]{.c124}du
smartContract"SmartDirectory.sol\" :

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"return registrant address and   |
| uri at the given index\")]{.c2}                                       |
|                                                                       |
|     public Object [smartDirectoryRegistrantAtIndexGet]{.c117}[(String |
| smartDirectoryAddress, String index) {]{.c2}                          |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Tuple2\<String, String\> results\_raw;]{.c2}                 |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Map\<String, String\> result\_dict = new HashMap\<String,    |
| String\>();]{.c2}                                                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             results\_raw =                                            |
| folderContract.[getRegistrantAtIndex]{.c124}[(new                     |
| BigInteger(index)).send();]{.c2}                                      |
|                                                                       |
| [            result\_dict.put(\"registrantAddress\",                  |
| results\_raw.component1());]{.c2}                                     |
|                                                                       |
| [            result\_dict.put(\"registrant\_uri\",                    |
| results\_raw.component2());]{.c2}                                     |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryRegistrantAtIndexGet: \" + e.getMessage();]{.c2}        |
|                                                                       |
| [            android.util.Log.e(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            result\_dict.put(\"error\", message);]{.c2}              |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result\_dict;]{.c2}                                   |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

#### [.smartDirectoryRegistrantIndexGet ((smartDirectoryAddress, registrantAddress)]{.c16} {#h.2oxbuh9yylwi .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet de connaître l'index d'un déclarant.  Elle permet
aussi de savoir si une adresse valide (autorisée à créer des références)
:]{.c2}

-   [si le retour de cette fonction est "0" (zéro), l'adresse du
    déclarant n'est pas valide.]{.c2}

#### [![](SmartDirectory.Images/9a9c234d917141dba3bcb713c3b9cf0f67bd9140.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 345.00px; height: 83.00px;"} {#h.4si6g8a6rqty .c33 .c17 .c54 .c74}

[]{.c2}

La fonction solidity appelée est "[getRegistrantIndex\"]{.c124}du
smartContract"SmartDirectory.sol\" :[ ]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [     \@SimpleFunction(description = \"return registrant index given  |
| its address\")]{.c2}                                                  |
|                                                                       |
|     public int [smartDirectoryRegistrantIndexGet]{.c238}[(String      |
| smartDirectoryAddress, String registrantAddress) {]{.c2}              |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress,]{.c2}                      |
|                                                                       |
| [                                                            web3,    |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                                                            new      |
| CustomGasProvider());]{.c2}                                           |
|                                                                       |
| [        int result=0;]{.c2}                                          |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             result = folderContract.[ge                               |
| tRegistrantIndex]{.c124}[(registrantAddress).send().intValue();]{.c2} |
|                                                                       |
| [            return result;]{.c2}                                     |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryRegistrantIndexGet: \" + e.getMessage();]{.c2}          |
|                                                                       |
| [            android.util.Log.e(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result;]{.c2}                                         |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------------- ----------------
  [paramètres]{.c2}      []{.c137 .c68}
  [retour valide]{.c2}   []{.c137 .c68}
  ---------------------- ----------------

[]{.c20} {#h.9ciacom1237q .c27 .c17 .c94}
--------

### [Enregistrement de l'URI d'un "déclarant" (registrants Table)]{.c10} {#h.y1rgzedota0w .c46 .c17}

[Une fois déclaré, l\'enregistrement peut être modifié directement par
le déclarant.]{.c2}

#### [.smartDirectoryRegistrantUriEoaWrite (smartDirectoryAddress, registrant\_uri)]{.c16} {#h.pax5z3lmwdno .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet la mise à jour de la chaîne de caractère de la
table des déclarants. La transaction doit être signée par le déclarant
(donc l'adresse du déclarant n'est pas dans les paramètres).]{.c2}

[Sinon, faire un revert.]{.c2}

[]{.c2}

[Si l'adresse de la transaction n'est pas dans la table, faire un
revert.]{.c2}

#### [![](SmartDirectory.Images/c6e5dd636eae8ddfa3b08cbf4d23d3eae71431da.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 351.00px; height: 77.00px;"} {#h.kqcljoh29e0w .c33 .c17 .c54}

La fonction solidity appelée est ["updateRegistrantUri"]{.c124}du
smartContract "SmartDirectory.sol" :

[]{.c2}

+-----------------------------------------------------------------------+
| [ \@SimpleFunction(description = \"update uri associated to a         |
| registrant\")]{.c2}                                                   |
|                                                                       |
|     public String                                                     |
| [smartDirectoryRegistrantUriEoaWrite]{.c117}[(String                  |
| smartDirectoryAddress, String registrantUri) {]{.c2}                  |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String tx\_hash;]{.c2}                                       |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            tx\_hash = doTransaction(]{.c2}                          |
|                                                                       |
|                                                                       |
| folderContract.[updateRegistrantUri]{.c124}[(registrantUri),]{.c2}    |
|                                                                       |
| [                    \"updateRegistrantUri\");]{.c2}                  |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error                                 |
| smartDirectoryRegistrantUriEoaWrite: \" + e.getMessage();]{.c2}       |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            tx\_hash = message;]{.c2}                                |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return tx\_hash;]{.c2}                                       |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

[]{.c2}

#### [.smartDirectoryRegistrantUriGet (smartDirectoryAddress, registrantAddress)]{.c16} {#h.gyn75z9mtm6g .c33 .c17 .c54}

[]{.c2}

[Cette fonction renvoie l'URI de la table des déclarants pour un
déclarant donné.]{.c2}

[]{.c2}

La fonction retourne un dictionnaire [:]{.c2}

-   [dictionnaire vide si l'adresse demandée n'existe pas dans la
    table]{.c2}
-   [ {"registrant\_uri" : "\<string\>"} si l'adresse est dans la
    table]{.c2}

[]{.c2}

[![](SmartDirectory.Images/c5832514cd61b98937b070ec55fe1027291d2440.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 325.00px; height: 80.00px;"}

[]{.c2}

La fonction solidity appelée est \"[getRegistrantUri]{.c124}[\" du
smartContract "SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Get uri of the given registrant |
| address\")]{.c2}                                                      |
|                                                                       |
|     public String [smartDirectoryRegistrantUriGet]{.c117}[(String     |
| smartDirectoryAddress, String registrantAddress) {]{.c2}              |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        String result;]{.c2}                                         |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             result = folde                                            |
| rContract.[getRegistrantUri]{.c124}[(registrantAddress).send();]{.c2} |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error smartDirectoryRegistrantUriGet: |
| \" + e.getMessage();]{.c2}                                            |
|                                                                       |
| [            android.util.Log.e(LOG\_TAG, message);]{.c2}             |
|                                                                       |
| [            result = message;]{.c2}                                  |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result;]{.c2}                                         |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

  ---------------------- ----------------
  [paramètres]{.c2}      []{.c137 .c68}
  [retour valide]{.c2}   []{.c137 .c68}
  ---------------------- ----------------

.

------------------------------------------------------------------------

[Obtention de la liste des déclarants désactivés]{.c10}

Quand le SmartDirectory est déployé en mode permissionné
("parentAuthorized"), un déclarant considéré comme n'étant plus légitime
pour enregistrer de nouvelles références peut-être désactivé (disabled).
Cf. \"smartDirectoryRegistrantEoaDisable[\"]{.c120
.c44}[ci-dessus.]{.c2}

#### [.smartDirectoryDisabledRegistrantsListGet (smartDirectoryAddress)]{.c16} {#h.5utbidyia0wy .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet de lister les déclarants ayant le statut
"désactivé".]{.c2}

#### [Copie écran qaxh\_eth]{.c16} {#h.3suntgmxuco5 .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["getDisabledRegistrants"]{.c124}[du
smartContract "SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [     \@SimpleFunction(description = \"get disabledRegistrants        |
| list\")]{.c2}                                                         |
|                                                                       |
| [    public Object smartDirectoryDisabledRegistrantsListGet(String    |
| smartDirectoryAddress) {]{.c2}                                        |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new CustomGasProvider());]{.c2}                      |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        Map\<String, List\<String\>\> result\_dict = new             |
| HashMap\<\>();]{.c2}                                                  |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
| [            List\<String\> results\_raw =                            |
| folderContract.getDisabledRegistrants().send();]{.c2}                 |
|                                                                       |
| [            result\_dict.put(\"disabledRegistrants\",                |
| results\_raw);]{.c2}                                                  |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            List\<String\> listErrors = new ArrayList\<\>();]{.c2}   |
|                                                                       |
| [                                                                     |
| listErrors.add(\"smartDirectoryDisabledRegistrantsListGet: \" +       |
| e.getMessage());]{.c2}                                                |
|                                                                       |
| [            result\_dict.put(\"Error\", listErrors);]{.c2}           |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return result\_dict;]{.c2}                                   |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

[]{.c2}

[]{.c2}

------------------------------------------------------------------------

[]{.c2} {#h.s5y8ta437dhy .c27 .c17 .c94}
-------

[​​]{.c68}[Création du smartDirectory]{.c20} {#h.kunb2zpn97np .c27 .c17}
--------------------------------------------

[Le smartDirectory est un smartContract qui met en œuvre des paramètres
afin d'en faciliter la gestion dans les cas d'usage privatifs.]{.c2}

[]{.c2}

### [Variables d'entête]{.c10} {#h.wn5dyerifi8e .c46 .c17}

[![](SmartDirectory.Images/6f54a329a14d8e35d485dd6a32aaf61dd1ef5560.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

-   [parent\_address1]{.c44}[ : Première adresse du créateur du contrat
    ou adresse demandée lors de la requête API de création du
    contrat]{.c2}
-   [parent\_address2]{.c44}[ : Deuxième adresse du créateur du contrat
    ou adresse demandée lors de la requête API de création du
    contrat]{.c2}
-   [contract\_version]{.c44}[ du contrat pour identifier les évolutions
    sûrement nécessaire]{.c2}
-   [contract\_type]{.c44}[ : numéro arbitrairement fixé à "42"
    permettant de reconnaître en "machine readable" que c'est un
    smartDirectory]{.c2}
-   [activation\_code]{.c44}[ : code mis à jour exclusivement par une
    des deux adresses Parent pour indiquer la validité du smartDirectory
    :]{.c2}

```{=html}
<!-- -->
```
-   ["0" en cours de création, pas encore validé. Aucune référencement
    ne peut être enregistré]{.c2}
-   ["1" smartDirectory validé par une parentAddress : toutes les
    fonctions sont accessibles]{.c2}
-   ["2" smartDirectory clôturé par une parentAddress : aucune
    transaction ni mise à jour ne peut se faire]{.c2}

```{=html}
<!-- -->
```
-   [contract\_uri]{.c44}[ : string non modifiable à l'usage du créateur
    du smartDirectory]{.c2}
-   [admin]{.c44}[\_code]{.c44}[ : entier inscrit au déploiement et non
    modifiable :]{.c2}

```{=html}
<!-- -->
```
-   ["0" uniquement les adresses de déclarants enregistrées au préalable
    par un parent peuvent déclarer]{.c2}
-   "1" toute adresse peut être déclarant (accès d'autodéclaration)

[]{.c2}

[]{.c2}

  ----------------------------- ----------------
  [exemple (retour API)]{.c2}   []{.c68 .c137}
  ----------------------------- ----------------

[]{.c137 .c68}

[]{.c2}

#### .smartDirectoryActivationCodeEoaUpdate (smartDirectoryAddress, activationCode) {#h.gvezxx8nxiu7 .c33 .c17 .c54}

[]{.c2}

[Cette fonction permet de changer l'activationCode du smartDirectory de
"0" vers "1" (ou "2" le cas échéant)]{.c2}

[Le retour de cette fonction est le tx\_Hash de la transaction de mise à
jour.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/65e5ff1f292c003fc3928a009d571a40bae4a05e.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 381.00px; height: 78.00px;"}

La fonction solidity appelée est
\"[setSmartDirectoryActivationCode]{.c124}[\" du smartContract
"SmartDirectory.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Set smartDirectory\'s           |
| activation code\")]{.c2}                                              |
|                                                                       |
|     public String                                                     |
| [smartDirectoryActivationCodeEoaUpdate]{.c117}[(String                |
| smartDirectoryAddress, int activationCode) {]{.c2}                    |
|                                                                       |
| [        SmartDirectory folderContract =                              |
| SmartDirectory.load(smartDirectoryAddress, web3,                      |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [                new DefaultGasProvider());]{.c2}                     |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [        return doTransaction(]{.c2}                                  |
|                                                                       |
|                 folderContract.[setSmartDirect                        |
| oryActivationCode]{.c124}[(BigInteger.valueOf(activationCode)),]{.c2} |
|                                                                       |
| [                \"setSmartDirectoryActivationCode\");]{.c2}          |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    }]{.c2}                                                          |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

[]{.c2}

[]{.c2}

#### .smartDirectoryHeadersGet (smartDirectoryAddress) {#h.g22bi6tgvboe .c33 .c17 .c54}

[]{.c2}

Cette fonction permet la lecture des variables contenues dans les
en-têtes sous forme d'un dictionnaire.

[]{.c2}

[![](SmartDirectory.Images/3ab4a819f5df0ac390d48528bdcd35f1116a7c79.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 345.00px; height: 62.00px;"}

[Le dictionnaire retourné est constitué de plusieurs appels aux getters
solidity dédiés à chaque variables du SmartDirectory :]{.c2}

[]{.c2}

-   [smartDirectoryGetParent1]{.c117} appelle la fonction solidity
    \"[getParent1]{.c124}[\".]{.c2}
-   [smartDirectoryGetParent2]{.c117} appelle la fonction solidity
    \"[getParent2]{.c124}[\".]{.c2}
-   [smartDirectoryGetContractVersion]{.c117} appelle la fonction
    solidity \"[getContractVersion]{.c124}[\".]{.c2}
-   [smartDirectoryGetContractType]{.c117} appelle la fonction solidity
    \"[getContractType]{.c124}[\".]{.c2}
-   [smartDirectoryGetActivationCode]{.c117} appelle la fonction
    solidity \"[getActivationCode]{.c124}[\".]{.c2}
-   [smartDirectoryGetContractUri]{.c117} appelle la fonction solidity
    \"[getContractUri]{.c124}[\".]{.c2}
-   [smartDirectoryGetAdminCode]{.c117}  appelle la fonction solidity
    \"[getAdminCode]{.c124}[\".]{.c2}

[]{.c2}

L'ensemble des retours de ces appels est ensuite assemblé dans le
dictionnaire "[smartDirectoryCreateVariablesMap]{.c117}" lui-même
invoqué par la fonction \"[smartDirectoryHeadersGet]{.c117}[\".]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [\@SimpleFunction(description = \"get information about the deployed  |
| SmartDirectory\")]{.c2}                                               |
|                                                                       |
|     private Map\<String, String\>                                     |
| [smartDirectoryCreateVariablesMap]{.c117}[(String                     |
| smartDirectoryAddress) {]{.c2}                                        |
|                                                                       |
| [        final Map\<String, String\> variables = new HashMap\<String, |
| String\>() {]{.c2}                                                    |
|                                                                       |
| [            {]{.c2}                                                  |
|                                                                       |
|                 put(\"parentAddress1\",                               |
| [smartDirectoryGetParent1]{.c117}[(smartDirectoryAddress));]{.c2}     |
|                                                                       |
|                 put(\"parentAddress2\",                               |
| [smartDirectoryGetParent2]{.c117}[(smartDirectoryAddress));]{.c2}     |
|                                                                       |
|                 put(\"contractVersion\", [sma                         |
| rtDirectoryGetContractVersion]{.c117}[(smartDirectoryAddress));]{.c2} |
|                                                                       |
|                 put(\"contractType\",                                 |
| [                                                                     |
| smartDirectoryGetContractType]{.c117}[(smartDirectoryAddress));]{.c2} |
|                                                                       |
|                 put(\"activationCode\", [sm                           |
| artDirectoryGetActivationCode]{.c117}[(smartDirectoryAddress));]{.c2} |
|                                                                       |
|                 put(\"contractUri\",                                  |
| [smartDirectoryGetContractUri]{.c117}[(smartDirectoryAddress));]{.c2} |
|                                                                       |
|                 put(\"adminCode\",                                    |
| [smartDirectoryGetMintCode]{.c117}[(smartDirectoryAddress));]{.c2}    |
|                                                                       |
| [            };]{.c2}                                                 |
|                                                                       |
| [        };]{.c2}                                                     |
|                                                                       |
| [        return variables;]{.c2}                                      |
|                                                                       |
| [    }]{.c2}                                                          |
|                                                                       |
| []{.c2}                                                               |
|                                                                       |
| [    \@SimpleFunction(description = \"get all variables of            |
| smartDirectory in a dictionary\")]{.c2}                               |
|                                                                       |
|     public Object [smartDirectoryHeadersGet]{.c117}[(String           |
| smartDirectoryAddress) {]{.c2}                                        |
|                                                                       |
|         return [sm                                                    |
| artDirectoryCreateVariablesMap]{.c117}[(smartDirectoryAddress);]{.c2} |
|                                                                       |
| [    }]{.c2}                                                          |
|                                                                       |
| []{.c2}                                                               |
+-----------------------------------------------------------------------+

[]{.c2}

En voici un exemple de retour avec AI2

[]{.c2}

[]{.c2}

  ---------------- ----------------
  [exemple]{.c2}   []{.c137 .c68}
  ---------------- ----------------

[]{.c2}

### []{.c10} {#h.fmkru4pqvgvm .c46 .c17 .c156}

------------------------------------------------------------------------

### []{.c10} {#h.n4goyvqx6get .c46 .c17 .c156}

### API de création d'un smartDirectory {#h.y0j5xoffl9w3 .c46 .c17}

[Cet APi permet pour un utilisateur de créer un smartDirectory
facilement sans connaissance préalable de la Blockchain.]{.c2}

#### /smart-directory/smartdirectorycreate? {#h.pglrg3wlv6t6 .c33 .c17 .c54}

[]{.c2}

+-----------------------------------------------------------------------+
| [API endpoint:]{.c71 .c292 .c44 .c268}[ POST                          |
| /smart-directory/smartdirectorycreate]{.c35}                          |
|                                                                       |
| []{.c35}                                                              |
|                                                                       |
| [This API is used to create a smartDirectory smartContract]{.c35}     |
|                                                                       |
| []{.c35}                                                              |
|                                                                       |
| [Request Body:]{.c319 .c71 .c292 .c44 .c169 .c268}                    |
+-----------------------------------------------------------------------+
| [{]{.c35}                                                             |
|                                                                       |
| [\"]{.c136 .c71 .c51}[parent\_address1]{.c51}[\"]{.c136 .c71 .c51}[:  |
| "0x..",]{.c35}                                                        |
|                                                                       |
| [\"]{.c136 .c71 .c51}[parent\_address2]{.c51}[\"]{.c136 .c71 .c51}[:  |
| "0x..",]{.c35}                                                        |
|                                                                       |
| ["contract\_uri"]{.c136 .c71 .c51}[: "uri attaché au                  |
| smartContract",]{.c35}                                                |
|                                                                       |
| ["admin\_code"]{.c136 .c71 .c51}[: \" 1\",]{.c35}                     |
|                                                                       |
| [\"]{.c136 .c71 .c51}[chain\_id]{.c51}[\"]{.c136 .c71 .c51}[:         |
| "80002",]{.c35}                                                       |
|                                                                       |
| [}]{.c136 .c71 .c268}                                                 |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

\"https://smart-directory.qaxh.io/smart-directory/smartdirectorycreate?parent\_address1=\<parentAddress1\"&
parent\_address2=\<parentAddress2\>&contract\_uri=\<string\>&mint\_code=\<1,
2\>&chain\_Id=\<chainId\>

[]{.c2}

[Les autres paramètres nécessaires sont gérés directement par le serveur
de déploiement :]{.c2}

-   [contract\_version : version du code du contrat pour identifier les
    évolutions]{.c2}
-   [contract\_type : numéro arbitrairement fixé à "42" permettant de
    reconnaître en "machine readable" que c'est un smartDirectory]{.c2}
-   activation\_code : mis à "0" lors du déploiement

[]{.c2}

+-----------------------------------------------------------------------+
| [Responses:]{.c319 .c71 .c292 .c44 .c169 .c268}                       |
|                                                                       |
| [Success - 200:]{.c319 .c71 .c292 .c44 .c169 .c268}                   |
+-----------------------------------------------------------------------+
| [{]{.c35}                                                             |
|                                                                       |
| ["return\_code"]{.c136 .c71 .c51}[: 200,]{.c35}                       |
|                                                                       |
| ["tx\_hash"]{.c136 .c71 .c51}[: "0x....",]{.c35}                      |
|                                                                       |
| [}]{.c136 .c71 .c268}                                                 |
+-----------------------------------------------------------------------+
| [Failures:]{.c2}                                                      |
|                                                                       |
| -   [500 -\> mauvais argument dans le call d'API]{.c2}                |
| -   [400 -\> timer déclenché pendant la déploiement]{.c2}             |
| -   405 -\> déploiement en échec                                      |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2 .c37}

[]{.c2}

[La réponse du serveur peut se faire avant la confirmation du
déploiement. C'est à l'entité qui a invoqué l'API de s'assurer que le
déploiement est correct en analysant le statut de la transaction de
déploiement (tx\_hash) dans la réponse.]{.c2}

[]{.c2}

[]{.c2}

### [Gestion du smartDirectory pour finaliser le déploiement]{.c10} {#h.1vxhsxv681xh .c46 .c17}

[]{.c2}

+-----------------------------------+-----------------------------------+
| []{.c2}                           | [Commentaires]{.c2}               |
|                                   |                                   |
| [Etapes]{.c2}                     |                                   |
+-----------------------------------+-----------------------------------+
| [sur l'APP, remplir les           | []{.c2}                           |
| différents éléments de            |                                   |
| l'API]{.c2}                       |                                   |
+-----------------------------------+-----------------------------------+
| [valider l'envoi de l'API]{.c2}   | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| [en retour de l'API, attendre la  | [sur la base du tx\_hash          |
| fin du minage du                  | reçu]{.c2}                        |
| smartDirectory]{.c2}              |                                   |
+-----------------------------------+-----------------------------------+
| [enregistrer l'adresse du         | []{.c2}                           |
| smartDirectory dans la base de    |                                   |
| données de l'APP]{.c2}            |                                   |
+-----------------------------------+-----------------------------------+
| [Après fin du déploiement lire    | #### \[.smartDirectoryHeadersG    |
| les éléments du smartDirectory et |                                   |
| les comparer aux éléments         | et                                |
| demandés et aux                   | (smartDirectoryAddress)\]{.c16}   |
| spécifications]{.c2}              | {\#h.4iogghcb8yoe .c33 .c17 .c54} |
|                                   |                                   |
|                                   | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| [Si tous les contrôles sont ok,   | []{.c2}                           |
| proposer à l'utilisateur de       |                                   |
| valider l'activation du           |                                   |
| smartDirectory (écran APP)]{.c2}  |                                   |
+-----------------------------------+-----------------------------------+
| [signer la transaction            | #### \[.smartDirectoryActi        |
| d'activation du smartDirectory    |                                   |
| (nécessite du GAS)]{.c2}          | vationCodeEoaUpdate (smartDirecto |
|                                   | ryAddress,                        |
|                                   | activationCode)\]{.c16}           |
|                                   | {\#h.pu3ymlu945eu .c33 .c17 .c54} |
+-----------------------------------+-----------------------------------+
| [Récupérer le tx\_hash de la      | []{.c2}                           |
| transaction précédente et         |                                   |
| attendre le minage]{.c2}          |                                   |
+-----------------------------------+-----------------------------------+
| [Si le minage est ok, informer    | []{.c2}                           |
| l\'utilisateur de l'APP, sinon    |                                   |
| l'entrée dans la base de données  |                                   |
| peut être effacée.]{.c2}          |                                   |
+-----------------------------------+-----------------------------------+

[]{.c2}

------------------------------------------------------------------------

### []{.c10} {#h.s8wt1gvgubzk .c46 .c17 .c156}

### [Diffusion et import de l'adresse du smartDirectory]{.c10} {#h.2ekuhqx2l92 .c46 .c17}

[]{.c2}

+-----------------------------------+-----------------------------------+
| []{.c2}                           | [Commentaires]{.c2}               |
|                                   |                                   |
| [Etapes]{.c2}                     |                                   |
+-----------------------------------+-----------------------------------+
| [sur l'APP, proposer la liste des | []{.c2}                           |
| smartDirectory]{.c2}              |                                   |
+-----------------------------------+-----------------------------------+
| Après sélection par l'utilisateur | []{.c2}                           |
| afficher l'adresse du             |                                   |
| smartDirectory dont un QRcode     |                                   |
| ethereum:\<adresse du             |                                   |
| smartDirectory\>\[@\<chain\_Id\>  |                                   |
| (EIP 681)\]{.c2}                  |                                   |
+-----------------------------------+-----------------------------------+
| [l'écran de détail doit prévoir   | []{.c2}                           |
| un bouton "partager" qui permet   |                                   |
| l'envoi du QRcode et de l'adresse |                                   |
| en chaîne de caractères vers un   |                                   |
| email, whatsapp,\...]{.c2}        |                                   |
+-----------------------------------+-----------------------------------+

[]{.c2}

[]{.c2}

+-----------------------------------+-----------------------------------+
| []{.c2}                           | [Commentaires]{.c2}               |
|                                   |                                   |
| [Etapes]{.c2}                     |                                   |
+-----------------------------------+-----------------------------------+
| [sur l'APP, proposer une fonction | []{.c2}                           |
| d'import de smartDirectory qui    |                                   |
| renvoie sur l'appareil            |                                   |
| photo]{.c2}                       |                                   |
+-----------------------------------+-----------------------------------+
| Analyser le QRcode et le retenir  | []{.c2}                           |
| s'il est de la forme              |                                   |
| \"ethereum:\<adresse du sm        |                                   |
| artDirectory\>[\[@\<chain\_Id\>\] |                                   |
| (EIP 681) \[entre crochet est     |                                   |
| optionnel\]]{.c2}                 |                                   |
+-----------------------------------+-----------------------------------+
| [EN cas de syntaxe correcte, lire | []{.c2}                           |
| l'adresse pour voir si elle       |                                   |
| correspond à un smartDirectory et |                                   |
| proposer sa sauvegarde à          |                                   |
| l\'utilisateur]{.c2}              |                                   |
+-----------------------------------+-----------------------------------+

[]{.c2}

------------------------------------------------------------------------

[]{.c20} {#h.2syv1g4zek4a .c27 .c17 .c94}
--------

[SmartTokens]{.c20} {#h.yqtlacyi4348 .c27 .c17}
-------------------

[]{.c2}

[![](SmartDirectory.Images/dc9073889f0daedd7d62aacc6807df74af25ad57.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

[]{.c2}

### Paramètrage des smartToken {#h.1rg1r38jiv9s .c46 .c17}

[Tout contrat et donc tout token peut être enregistré comme référence
dans le smartDirectory, un smartToken est un token (fongible ou non) qui
peut utiliser les méthodes liées au smartDirectory. Pour cela, en plus
de son fonctionnement de token, il comprend 2 variables spécifiques à sa
création lui permettant la consultation lors de son usage :]{.c2}

-   [smart\_directory]{.c13}

```{=html}
<!-- -->
```
-   [=0x000000 ...]{.c13}
-   [= adresse de smartDirectory valide \<smartDirectoryAddress\>]{.c44}

```{=html}
<!-- -->
```
-   [r]{.c44}[egistrant\_address]{.c13}

```{=html}
<!-- -->
```
-   [=0x000000...]{.c44}
-   [=\<registrant\_address\>]{.c44}[, adresse EOA ou
    smartContract]{.c13}

[]{.c13}

[Le smartToken paramétré avec un smartDirectory et un déclarant doit
refuser une transaction si le déclarant a été invalidé par
l'administrateur du smartDirectory.]{.c2}

[]{.c2}

[]{.c2}

[![](SmartDirectory.Images/871331304455ff6f6d4ac875a12674ed35216fd1.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

[               ]{.c216 .c224 .c134}

### Déploiement pour tokenisation  {#h.yekmllo48dii .c46 .c17}

[Nous allons limiter la tokenisation au déploiement de tokens non
fongibles et de token comptable (token fongible pouvant être
négatif).]{.c2}

[]{.c2}

[![](SmartDirectory.Images/88db4d7bca9397fefc18cddf369e8132c34867fd.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

### API de création d'un smartToken non fongible (smart721) {#h.n976w0ojgp41 .c46 .c17}

#### /smart721create? {#h.v1bjs8kzot0d .c33 .c17 .c54}

[]{.c2}

[Cette API permet de faire créer au serveur un NFT ayant des fonctions
ERC721 et aussi les fonctions lui permettant de consulter le
smartDirectory :]{.c2}

[]{.c2}

-   [VARIABLE permettant la vérification de la chaîne utilisée par le
    serveur]{.c2}

```{=html}
<!-- -->
```
-   [chain\_id=]{.c44}[ number of the chain to be used for
    deployment]{.c2}

[]{.c2}

-   [VARIABLES du nftFolder (collection de NFT)]{.c2}

```{=html}
<!-- -->
```
-   [max\_token]{.c44}[: maximum number of tokens in this nftFolder. if
    equal to "0", the number of tokens has no limit]{.c2}
-   [parent\_address1]{.c44}[: (habituellement nommée "owner")]{.c2}

```{=html}
<!-- -->
```
-   [0X..., first parentAddress of the folder. usually the EOA address
    of the user requesting the creation of the smart721]{.c2}
-   [or 0x0000000 .]{.c2}

```{=html}
<!-- -->
```
-   [parent\_address2]{.c44}[:  ("owner" secondaire)]{.c2}

```{=html}
<!-- -->
```
-   [0X..., second parentAddress of the folder. usually the EOA of
    another device the user requesting the creation of the
    smart721]{.c2}
-   [or 0x0000000....folder]{.c2}

[]{.c2}

-   [VARIABLES liées au smartToken]{.c2}

```{=html}
<!-- -->
```
-   [smart\_directory]{.c44}
-   [registrant\_address]{.c44}

[]{.c13}

-   [VARIABLES de l'ERC721 de base]{.c2}

```{=html}
<!-- -->
```
-   [name]{.c44}[: nom de l'ERC721]{.c2}
-   [symbol]{.c44}[: symbole de l'ERC721]{.c2}
-   [base\_uri]{.c44}: URI du serveur de téléchargement des fichiers
    (mis dans base\_uri de l'ERC721)

[]{.c2}

Exemple:

[]{.c50}

[[https://smart-directory.qaxh.io/smart-director/smart721create?parent\_address1=0x52103544224a2ec194ca9673506b350D927057B4&parent\_address2=0x52103544224a2ec194ca9673506b350D927057B4&max\_token=0&smart\_directory=0x314b51087ce7d40182cf0671264fff0395a25a96&registrant\_address=0x88D65F27e269b4f92CE2Ccf124eAE8648635a67A&name=test\_TK721\_556&symbol=TKT721\_556&base\_uri=https://nftserver.qaxh.io/nftindexread&chain\_id=80002](https://www.google.com/url?q=https://smart-directory.qaxh.io/smart-directorydirectory721create?parent_address1%3D0x52103544224a2ec194ca9673506b350D927057B4%26parent_address2%3D0x52103544224a2ec194ca9673506b350D927057B4%26max_token%3D0%26smart_directory%3D0x0000000000000000000000000000000000000000%26registrant_address%3D0x0000000000000000000000000000000000000000%26name%3DDIR721_556%26symbol%3DDIR721_556%26base_uri%3Dhttps://nftserver.qaxh.io/nftindexread%26chain_id%3D80002&sa=D&source=editors&ust=1734179208160607&usg=AOvVaw2_A-IZ7zQ33EES9KrmBT5R){.c9}]{.c66
.c110}

[]{.c2}

[en POST.]{.c2}

------------------------------------------------------------------------

[]{.c2}

[]{.c2}

[{]{.c13}

[\"]{.c44}[return\_code\": 200,  ]{.c44}

[\"]{.c44}[tx\_hash":"0x....\"]{.c44}[,]{.c13}

[}]{.c44}

[]{.c2}

-   [Return code]{.c2}

```{=html}
<!-- -->
```
-   [200 Success]{.c2}

### []{.c10} {#h.hyftmxa4y1zs .c46 .c17 .c156}

### Lecture des variables du smart721 {#h.dhus298bqet7 .c46 .c17}

[]{.c2}

[Chaque variable peut être lue directement en AI2 :]{.c2}

[]{.c2}

[![](SmartDirectory.Images/c987f2acdf0c7daedf4ddb680310dc6f21876b61.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 603.00px; height: 385.00px;"}

[]{.c2}

[Les fonctions listées ci-dessous permettent de retourner les
différentes variables du token :]{.c2}

#### [.smartToken721GetType (String tokenContractAddress)]{.c16} {#h.ov7ktkgsga9i .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["get\_type"]{.c124}[du smartContract
"SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [   ]{.c44 .c424 .c104}[ \@SimpleFunction(description = \"Returns the |
| type.\")]{.c2}                                                        |
|                                                                       |
|     public String [smartToken721GetType]{.c238}[(String               |
| tokenContractAddress) {]{.c2}                                         |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c2}                                             |
|                                                                       |
| [            new CustomGasProvider());]{.c2}                          |
|                                                                       |
| [        String type;]{.c2}                                           |
|                                                                       |
| [        try {]{.c2}                                                  |
|                                                                       |
|             type = smartToken721.[get\_type]{.c124}[().send();]{.c2}  |
|                                                                       |
| [        } catch (Exception e) {]{.c2}                                |
|                                                                       |
| [            String message = \"Error when calling get\_type          |
| (SmartToken721): \" + e.getMessage();]{.c2}                           |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c2}            |
|                                                                       |
| [            return message;]{.c2}                                    |
|                                                                       |
| [        }]{.c2}                                                      |
|                                                                       |
| [        return  type;]{.c2}                                          |
|                                                                       |
|     }                                                                 |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartToken721GetParent1 (String tokenContractAddress)]{.c16} {#h.3vpvyotgd7cb .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["get\_parent1"]{.c124}[du
smartContract "SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the parent1.\")]{.c80   |
| .c85 .c78}                                                            |
|                                                                       |
| [    public String]{.c78}[smartToken721GetParent1]{.c117}[(String     |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        String parent;]{.c80 .c85 .c78}                              |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            parent =                                                 |
| smartToken721.]{.c78}[get\_parent1]{.c124}[().send();]{.c80 .c85      |
| .c78}                                                                 |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling get\_parent1       |
| (SmartToken721): \" + e.getMessage();]{.c80 .c85 .c78}                |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        return  parent;]{.c80 .c85 .c78}                             |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartToken721GetParent2 (String tokenContractAddress)]{.c16} {#h.y10roq2uei0x .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["get\_parent2"]{.c124}[du
smartContract "SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the parent1.\")]{.c80   |
| .c85 .c78}                                                            |
|                                                                       |
| [    public String]{.c78}[smartToken721GetParent2]{.c117}[(String     |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        String parent;]{.c80 .c85 .c78}                              |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            parent =                                                 |
| smartToken721.]{.c78}[get\_parent2]{.c124}[().send();]{.c80 .c85      |
| .c78}                                                                 |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling get\_parent2       |
| (SmartToken721): \" + e.getMessage();]{.c80 .c85 .c78}                |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        return  parent;]{.c80 .c85 .c78}                             |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartToken721GetMaxToken (String tokenContractAddress)]{.c16} {#h.eq7p3ug3r621 .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["get\_max\_token"]{.c124}[du
smartContract "SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the max\_token          |
| value.\")]{.c80 .c85 .c78}                                            |
|                                                                       |
| [    public String]{.c78}[smartToken721GetMaxToken]{.c117}[(String    |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        BigInteger maxToken;]{.c80 .c85 .c78}                        |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            maxToken =                                               |
| smartToken721.]{.c78}[get\_max\_token]{.c124}[().send();]{.c80 .c85   |
| .c78}                                                                 |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling get\_max\_token    |
| (SmartToken721): \" + e.getMessage();]{.c80 .c85 .c78}                |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        //TODO convert]{.c80 .c85 .c78}                              |
|                                                                       |
| [        return  maxToken.toString();]{.c80 .c85 .c78}                |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

[]{.c2}

#### .smartToken721GetSmartDIrectoryAddress (String tokenContractAddress) {#h.1j9tr6nn5d79 .c33 .c17 .c54}

[]{.c2}

[![](SmartDirectory.Images/084aba0abbf130fef42970bcc993df280c9b6487.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 607.00px; height: 69.00px;"}

[]{.c2}

La fonction solidity appelée est ["get\_smart\_directory"]{.c124}[du
smartContract "SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the smart directory     |
| address.\")]{.c80 .c85 .c78}                                          |
|                                                                       |
| [    public                                                           |
| String]{.c78}[smartToken721GetSmartDirectoryAddress]{.c117}[(String   |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        String smartDirectoryAddress;]{.c80 .c85 .c78}               |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            smartDirectoryAddress =                                  |
| smartToken721.]{.c78}[get\_smart\_directory]{.c124}[().send();]{.c80  |
| .c85 .c78}                                                            |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling                    |
| get\_smart\_directory (SmartToken721): \" + e.getMessage();]{.c80     |
| .c85 .c78}                                                            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        return  smartDirectoryAddress;]{.c80 .c85 .c78}              |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

[]{.c2}

#### .smartToken721GetRegistrantAddress (String tokenContractAddress) {#h.ar0btrb3id7w .c33 .c17 .c54}

[]{.c2}

[Il est nécessaire d'ajouter un bloc donnant les différentes variables
spécifiques du smartToken :]{.c2}

-   smart\_directory
-   [registrant\_address]{.c2}

[]{.c2}

Ainsi par lecture de ces variables, il est possible de connaître le
fonctionnement des fonctions "Directory" du token.

[]{.c2}

[![](SmartDirectory.Images/d55d34dd59137658cf79dc5ef27cba449308a55f.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 585.00px; height: 81.00px;"}

[]{.c2}

La fonction solidity appelée est ["get\_registrant\_address"]{.c124}[du
smartContract "SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the registrant          |
| address.\")]{.c80 .c85 .c78}                                          |
|                                                                       |
| [    public                                                           |
| String]{.c78}[smartToken721GetRegistrantAddress]{.c117}[(String       |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        String registrantAddress;]{.c80 .c85 .c78}                   |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            registrantAddress = sm                                   |
| artToken721.]{.c78}[get\_registrant\_address]{.c124}[().send();]{.c80 |
| .c85 .c78}                                                            |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling                    |
| get\_registrant\_address (SmartToken721): \" + e.getMessage();]{.c80  |
| .c85 .c78}                                                            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        return  registrantAddress;]{.c80 .c85 .c78}                  |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

#### []{.c16} {#h.kateeh1rsti4 .c28 .c17}

#### [.blockchainERC721Name (String contractAddress)]{.c16} {#h.hyylg4h72jjh .c33 .c17 .c54}

[]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Get contract name\")]{.c80 .c85 |
| .c104}                                                                |
|                                                                       |
| [    public String]{.c104}[blockchainERC721name]{.c238}[(String       |
| contractAddress) {]{.c80 .c85 .c104}                                  |
|                                                                       |
| [        final Function function = new                                |
| Function(\"]{.c104}[name]{.c124}[\",]{.c80 .c85 .c104}                |
|                                                                       |
| [                Collections.\<Type\>emptyList(),]{.c80 .c85 .c104}   |
|                                                                       |
| [                Arrays.\<TypeReference\<?\>\>asList(new              |
| TypeReference\<Utf8String\>() {]{.c80 .c85 .c104}                     |
|                                                                       |
| [                }));]{.c80 .c85 .c104}                               |
|                                                                       |
| [        List\<Utf8String\> lst = callViewFunction(contractAddress,   |
| function);]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return lst.get(0).getValue().toString();]{.c80 .c85 .c104}   |
|                                                                       |
| [    }  ]{.c104}                                                      |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.blockchainERC721symbol (String contractAddress)]{.c16} {#h.h7vw30idfe6a .c33 .c17 .c54}

[]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [        \@SimpleFunction(description = \"Get contract                |
| symbol\")]{.c80 .c85 .c104}                                           |
|                                                                       |
| [    public String]{.c104}[blockchainERC721symbol]{.c238}[(String     |
| contractAddress) {]{.c80 .c85 .c104}                                  |
|                                                                       |
| [        final Function function = new                                |
| Function(\"]{.c104}[symbol]{.c124}[\",]{.c80 .c85 .c104}              |
|                                                                       |
| [                Collections.\<Type\>emptyList(),]{.c80 .c85 .c104}   |
|                                                                       |
| [                Arrays.\<TypeReference\<?\>\>asList(new              |
| TypeReference\<Utf8String\>() {]{.c80 .c85 .c104}                     |
|                                                                       |
| [                }));]{.c80 .c85 .c104}                               |
|                                                                       |
| [        List\<Utf8String\> lst = callViewFunction(contractAddress,   |
| function);]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return lst.get(0).getValue().toString();]{.c80 .c85 .c104}   |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartToken721GetVersion (String tokenContractAddress)]{.c16} {#h.5sn2kclgdfi4 .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["version"]{.c124}[du smartContract
"SmartToken721.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Returns the version             |
| string.\")]{.c80 .c85 .c78}                                           |
|                                                                       |
| [    public String]{.c78}[smartToken721GetVersion]{.c117}[(String     |
| tokenContractAddress) {]{.c80 .c85 .c78}                              |
|                                                                       |
| [        SmartToken721 smartToken721 =                                |
| SmartToken721.load(tokenContractAddress, web3,                        |
| transactionManager,]{.c80 .c85 .c78}                                  |
|                                                                       |
| [            new CustomGasProvider());]{.c80 .c85 .c78}               |
|                                                                       |
| [        String version;]{.c80 .c85 .c78}                             |
|                                                                       |
| [        try {]{.c80 .c85 .c78}                                       |
|                                                                       |
| [            version =                                                |
| smartToken721.]{.c78}[version]{.c124}[().send();]{.c80 .c85 .c78}     |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c78}                     |
|                                                                       |
| [            String message = \"Error when calling version            |
| (SmartToken721): \" + e.getMessage();]{.c80 .c85 .c78}                |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85 .c78} |
|                                                                       |
| [            return message;]{.c80 .c85 .c78}                         |
|                                                                       |
| [        }]{.c80 .c85 .c78}                                           |
|                                                                       |
| [        return  version;]{.c80 .c85 .c78}                            |
|                                                                       |
| [    }]{.c78}                                                         |
+-----------------------------------------------------------------------+

#### []{.c16} {#h.vomvm5yf56et .c28 .c17}

------------------------------------------------------------------------

### []{.c10} {#h.tmtnlj769qef .c46 .c17 .c156}

### API de création d'un token fongible /smartErc20Acreate? {#h.4bp5y5p875oe .c46 .c17}

Le déploiement d'un smarttoken fongible se fait avec le recours à une
API /[smartErc20Acreate]{.c44 .c309 .c264 .c475}[?]{.c2}

[]{.c2}

[Cette API doit comprendre tous les paramètres pour créer le
smartContract.]{.c2}

[]{.c2}

-   [API]{.c2}

```{=html}
<!-- -->
```
-   [chain\_id=80002]{.c2}

[]{.c2}

-   [VARIABLES]{.c2}

```{=html}
<!-- -->
```
-   [chain\_id:]{.c13}
-   [decimals]{.c44}[: number of decimals of the token // pas encore
    fait: 18 decimales pour l'instant]{.c2}
-   [name]{.c44}[: name of the token (ERC20 full name)]{.c2}
-   [symbol]{.c44}[(symbol of the ERC20)]{.c2}
-   [parent\_address1]{.c44}[:]{.c2}

```{=html}
<!-- -->
```
-   [ 0X..., EOA ou adresse de l'utilisateur demandant la création du
    smartAToken]{.c2}

```{=html}
<!-- -->
```
-   [parent\_address2]{.c44}[:  ]{.c2}

```{=html}
<!-- -->
```
-   [EOA ou adresse d'un autre appareil de l'utilisateur demandant la
    création du smartAToken]{.c2}

```{=html}
<!-- -->
```
-   [smart\_directory]{.c44}
-   [r]{.c44}[egistrant\_address]{.c44}
-   [allow\_non\_zero\_total\_balance]{.c13}

```{=html}
<!-- -->
```
-   [ce paramétrage est une option du token fongible et permet
    d'autoriser des balances négatives.]{.c2}

[]{.c13 .c60}

[]{.c2}

[Le serveur va créer un Accounting Token :]{.c2}

-   avec (name, symbol, decimals) fonction des paramètres  donnés par
    l'API
-   [avec parent\_address1, parent\_address2, smart\_directory et
    registrant\_address fonction des paramètres données par l'API]{.c2}

[]{.c2}

[Les décimales ne sont qu'une donnée permettant de définir la virgule
dans les tokens.]{.c2}

[]{.c2}

[{\"]{.c44}[return\_code\": 200,
 ]{.c44}[\"]{.c44}[tx\_hash":"0x....\"]{.c44}[}]{.c44}

[]{.c2}

-   [Return code]{.c2}

```{=html}
<!-- -->
```
-   200 Success

[]{.c2}

[]{.c2}

Pour le type et la version, appeler get\_type() ou version() après
création du token

[]{.c2}

[Exemple, en utilisant le serveur de test]{.c2}

[GET
/smart-directory/smartErc20Acreate?chain\_id=80002&allow\_non\_zero\_total\_balance=True&parent\_address1=0xe3f1413e071332840db2735f809cf3240c4a4255&parent\_address2=0x8a5f2f59a281751965C90d3AEbB4Ba853e1E64bb&smart\_directory=0x17da3871714bC7754fcA06002fF483Df63d8F9cc&registrant\_address=0x88D65F27e269b4f92CE2Ccf124eAE8648635a67A&name=testERC20APython&symbol=ERC20ATP]{.c2}

[]{.c2}

### Lecture des variables du smartERC20[A]{.c10} {#h.qhv6b7xwx6lr .c46 .c17}

[![](SmartDirectory.Images/cbcbdef21ab7e916599b6a2616593b420f62306f.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 629.00px; height: 395.00px;"}

[]{.c2}

[Les fonctions listées ci-dessous permettent de retourner les
différentes variables du token :]{.c2}

#### [.smartTokenERC20AGetType (String tokenContractAddress)]{.c16} {#h.h2ysggh1efnc .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_type]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Type is defined within the      |
| token source code\")]{.c80 .c85 .c104}                                |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20AGetType]{.c117}[(String    |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String type;]{.c80 .c85 .c104}                               |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            type =                                                   |
| smartTokenERC20A.]{.c104}[get\_type]{.c106}[().send();]{.c80 .c85     |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling get\_type          |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return  type;]{.c80 .c85 .c104}                              |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

#### [.smartTokenERC20AGetParent1 (String tokenContractAddress)]{.c16} {#h.5i2tbp6thtfr .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_parent1]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Parent1 is defined at token     |
| creation and allows some alterations\")]{.c80 .c85 .c104}             |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20AGetParent1]{.c117}[(String |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String parent;]{.c80 .c85 .c104}                             |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            parent =                                                 |
| smartTokenERC20A.]{.c104}[get\_parent1]{.c106}[().send();]{.c80 .c85  |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling get\_parent1       |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return  parent;]{.c80 .c85 .c104}                            |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20AGetParent2 (String tokenContractAddress)]{.c16} {#h.3oeehpyalywn .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_parent2]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Parent2 is defined at token     |
| creation and allows some alterations\")]{.c80 .c85 .c104}             |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20AGetParent2]{.c117}[(String |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String parent;]{.c80 .c85 .c104}                             |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            parent =                                                 |
| smartTokenERC20A.]{.c104}[get\_parent2]{.c106}[().send();]{.c80 .c85  |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling get\_parent2       |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return  parent;]{.c80 .c85 .c104}                            |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20AGetSmartDirectoryAddress (String tokenContractAddress)]{.c16} {#h.222apps9rj5s .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_smart\_directory]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"SmartDirectoryAddress is        |
| defined at creation time\")]{.c80 .c85 .c104}                         |
|                                                                       |
| [    public                                                           |
| St                                                                    |
| ring]{.c104}[smartTokenERC20AGetSmartDirectoryAddress]{.c117}[(String |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String address;]{.c80 .c85 .c104}                            |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            address = sma                                            |
| rtTokenERC20A]{.c104}[.get\_smart\_directory]{.c106}[().send();]{.c80 |
| .c85 .c104}                                                           |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling                    |
| get\_smart\_directory (SmartTokenERC20A): \" + e.getMessage();]{.c80  |
| .c85 .c104}                                                           |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return address;]{.c80 .c85 .c104}                            |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20AGetRegistrantAddress (String tokenContractAddress)]{.c16} {#h.ckt8pawuadlk .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_registrant]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"RegistrantAddress is defined at |
| token creation time\")]{.c80 .c85 .c104}                              |
|                                                                       |
| [    public                                                           |
| String]{.c104}[smartTokenERC20AGetRegistrantAddress]{.c117}[(String   |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String address;]{.c80 .c85 .c104}                            |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            address = smartT                                         |
| okenERC20A.]{.c104}[get\_registrant]{.c106}[\_address().send();]{.c80 |
| .c85 .c104}                                                           |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling                    |
| get\_registrant\_address (SmartTokenERC20A): \" +                     |
| e.getMessage();]{.c80 .c85 .c104}                                     |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return address;]{.c80 .c85 .c104}                            |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20AName (String tokenContractAddress)]{.c16} {#h.rrp033zck0dt .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_name]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Name is defined at token        |
| creation time\")]{.c80 .c85 .c104}                                    |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20AName]{.c117}[(String       |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String name;]{.c80 .c85 .c104}                               |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            name =                                                   |
| smartTokenERC20A.]{.c104}[get\_name]{.c106}[().send();]{.c80 .c85     |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling get\_name          |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return name;]{.c80 .c85 .c104}                               |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20ASymbol (String tokenContractAddress)]{.c16} {#h.g2i26sp55fdf .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est
[\"]{.c124}[get\_symbol]{.c104}[\"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Symbol is defined at token      |
| creation time\")]{.c80 .c85 .c104}                                    |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20ASymbol]{.c238}[(String     |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String symbol;]{.c80 .c85 .c104}                             |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            symbol =                                                 |
| smartTokenERC20A.]{.c104}[get\_symbol]{.c106}[().send();]{.c80 .c85   |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling get\_symbol        |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return symbol;]{.c80 .c85 .c104}                             |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

#### [.smartTokenERC20AGetVersion (String tokenContractAddress)]{.c16} {#h.x3nri1l8x6nd .c33 .c17 .c54}

[]{.c2}

La fonction solidity appelée est ["version"]{.c124}[du smartContract
"SmartTokenERC20A.sol" :]{.c2}

[]{.c2}

+-----------------------------------------------------------------------+
| [    \@SimpleFunction(description = \"Version refers to the token     |
| source code\")]{.c80 .c85 .c104}                                      |
|                                                                       |
| [    public String]{.c104}[smartTokenERC20AGetVersion]{.c238}[(String |
| tokenContractAddress) {]{.c80 .c85 .c104}                             |
|                                                                       |
| [        SmartTokenERC20A smartTokenERC20A =                          |
| SmartTokenERC20A.load(tokenContractAddress, web3,                     |
| transactionManager,]{.c80 .c85 .c104}                                 |
|                                                                       |
| [                new CustomGasProvider());]{.c80 .c85 .c104}          |
|                                                                       |
| [        String version;]{.c80 .c85 .c104}                            |
|                                                                       |
| [        try {]{.c80 .c85 .c104}                                      |
|                                                                       |
| [            version =                                                |
| smartTokenERC20A.]{.c104}[version]{.c124}[().send();]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [        } catch (Exception e) {]{.c80 .c85 .c104}                    |
|                                                                       |
| [            String message = \"Error when calling version            |
| (SmartTokenERC20A): \" + e.getMessage();]{.c80 .c85 .c104}            |
|                                                                       |
| [            android.util.Log.d(LOG\_TAG,  message);]{.c80 .c85       |
| .c104}                                                                |
|                                                                       |
| [            return message;]{.c80 .c85 .c104}                        |
|                                                                       |
| [        }]{.c80 .c85 .c104}                                          |
|                                                                       |
| [        return  version;]{.c80 .c85 .c104}                           |
|                                                                       |
| [    }]{.c104}                                                        |
+-----------------------------------------------------------------------+

[]{.c2}

[]{.c2}

[Plan de test]{.c20} {#h.pz5xbpram5sn .c27 .c17}
--------------------

### [SmartDirectory administré]{.c10} {#h.12gvw7oqr3yw .c46 .c17}

  ------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------
  [Créer un smartDirectory Administré]{.c2}   [en utilisant l'API sur le serveur de déploiement]{.c2}
  []{.c2}                                     [vérifier que l'ensemble des paramètres demandés au serveur sont correctes dans le smartDirectory (utilisation des getters)]{.c2}
  []{.c2}                                     [activer le smartDirectory avec l'adresse parent1]{.c2}
  []{.c2}                                     [vérifier l'impossibilité de déclarer une "reference" avec l'adresse parent1]{.c2}
  []{.c2}                                     [vérifier l'impossibilité de déclarer une référence avec l'adresse parent2]{.c2}
  []{.c2}                                     [vérifier l'impossibilité de déclarer une "reference" avec une EOA quelconque]{.c2}
  []{.c2}                                     [vérifier l'impossibilité de modifier une registrantURI avec une EOA]{.c2}
  []{.c2}                                     [insérer l'adresse parent1 comme déclarant avec l'adresse parent2 comme signature (emetteur)  de la transaction de demande]{.c2}
  []{.c2}                                     [lire la liste des déclarants (registrantsList) et vérifier que l'adresse parent1 est bien déclarée]{.c2}
  []{.c2}                                     [vérifier que l'adresse parent1 peut maintenant inscrire une regsitrantURI]{.c2}
  []{.c2}                                     [insérer l'adresse parent2 comme déclarant avec parent2 comme signature]{.c2}
  []{.c2}                                     [lire la liste des déclarants (registrantsList) et vérifier que les 2 adresses parent1 et parent2 sont bien déclarées]{.c2}
  []{.c2}                                     [déclarer comme "référence" l'adresse parent2 avec parent1 (qui est toujours déclarant)]{.c2}
  []{.c2}                                     [lire la référence pour récupérer le statut et vérifier que le statut corresponde et que l'horodatage soit correct]{.c2}
  []{.c2}                                     [écrire un nouveau statut avec parent1 comme signature]{.c2}
  []{.c2}                                     [relire la référence et la liste des statuts pour vérifier à nouveau les index et les horodatages]{.c2}
  []{.c2}                                     [écrire une référence (parent1 ou une EOA)  avec parent2]{.c2}
  []{.c2}                                     [lire la référence pour récupérer le statut et vérifier que le statut corresponde et que l'horodatage soit correct]{.c2}
  []{.c2}                                     [Invalider l'adresse parent2 dans la liste des registrants]{.c2}
  []{.c2}                                     [lire la liste des "déclarants" pour vérifier qu'il ne reste que parent1]{.c2}
  []{.c2}                                     [lire la liste des déclarants non valide pour vérifier qu'il y a bien parent2]{.c2}
  []{.c2}                                     [tenter de faire une transaction d'ajout de statut sur la référence créée par parent2 (elle doit échouer)]{.c2}
  ------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------

[]{.c2}

### [SmartDirectory ouvert]{.c10} {#h.l4a5ugn021l5 .c46 .c17}

  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------
  [Créer un smartDirectory ouvert]{.c2}   [en utilisant l'API sur le serveur de déploiement]{.c2}
  []{.c2}                                 [vérifier que l'ensemble des paramètres demandés au serveur sont correctes dans le smartDirectory (utilisation des getters)]{.c2}
  []{.c2}                                 [activer le smartDirectory avec l'adresse parent1]{.c2}
  []{.c2}                                 [déclarer comme "référence" l'adresse parent2 avec parent1]{.c2}
  []{.c2}                                 [ajouter une registrant URI avec l'adresse parent1]{.c2}
  []{.c2}                                 [ajouter avec parent1 un nouveau statut sur la "référence" parent2]{.c2}
  []{.c2}                                 [lister les statuts de parent2]{.c2}
  []{.c2}                                 []{.c2}
  []{.c2}                                 []{.c2}
  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------

[]{.c2}

### [SmartToken721]{.c10} {#h.vaqqctl82rf9 .c46 .c17}

### []{.c10} {#h.tr464ycf3nuj .c46 .c17 .c156}

+-----------------------------------+-----------------------------------+
| [Créer un smartToken721]{.c2}     | [en utilisant l'API sur le        |
|                                   | serveur de déploiement]{.c2}      |
|                                   |                                   |
|                                   | []{.c2}                           |
|                                   |                                   |
|                                   | [avec comme paramétrage le        |
|                                   | smartDirectory administré         |
|                                   | précédemment déployé et l'adresse |
|                                   | parent1 comme                     |
|                                   | "regsitrant\_address"]{.c2}       |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier que l'ensemble des      |
|                                   | paramètres demandés au serveur    |
|                                   | sont correctes dans le smartToken |
|                                   | (utilisation des getters)]{.c2}   |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier qu'il est possible de   |
|                                   | créer un NFT si on utilise        |
|                                   | parent1]{.c2}                     |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier qu'il n'est pas         |
|                                   | possible de créer un NFT si l'on  |
|                                   | utilise parent2 (car              |
|                                   | invalidée)]{.c2}                  |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [la réalisation de la conformité  |
|                                   | avec l'ensemble des fonctions     |
|                                   | d'un NFT est hors périmètre de ce |
|                                   | plan de test]{.c2}                |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| [Créer un smartToken721]{.c2}     | [en utilisant l'API sur le        |
|                                   | serveur de déploiement]{.c2}      |
|                                   |                                   |
|                                   | []{.c2}                           |
|                                   |                                   |
|                                   | [avec comme paramétrage le        |
|                                   | smartDirectory ouvert             |
|                                   | précédemment déployé et l'adresse |
|                                   | 0x000... comme                    |
|                                   | "registrant\_address"]{.c2}       |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier que l'ensemble des      |
|                                   | paramètres demandés au serveur    |
|                                   | sont correctes dans le smartToken |
|                                   | (utilisation des getters)]{.c2}   |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier qu'il est possible de   |
|                                   | créer un NFT si on utilise        |
|                                   | parent2 car déclarée dans le      |
|                                   | smartDirectory (pas de contrôle   |
|                                   | du déclarant)]{.c2}               |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier qu'il n'est pas         |
|                                   | possible de créer un NFT si l'on  |
|                                   | utilise parent2 (car non          |
|                                   | déclarée)]{.c2}                   |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+

[]{.c2}

### [SmartTokenErc20]{.c10} {#h.o0ejvhckqx2g .c46 .c17}

### []{.c10} {#h.fwwgelg941qc .c46 .c17 .c156}

+-----------------------------------+-----------------------------------+
| [Créer un smartTokenErc20]{.c2}   | [en utilisant l'API sur le        |
|                                   | serveur de déploiement]{.c2}      |
|                                   |                                   |
|                                   | []{.c2}                           |
|                                   |                                   |
|                                   | [avec comme paramètres le         |
|                                   | smartDirectory administré         |
|                                   | précédemment déployé et l'adresse |
|                                   | parent1 comme                     |
|                                   | "regsitrant\_address"]{.c2}       |
|                                   |                                   |
|                                   | []{.c2}                           |
|                                   |                                   |
|                                   | [avec la case "Allow no zero      |
|                                   | total balance" cochée]{.c2}       |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | [vérifier que l'ensemble des      |
|                                   | paramètres demandés au serveur    |
|                                   | sont correctes dans le smartToken |
|                                   | (utilisation des getters)]{.c2}   |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+
| []{.c2}                           | []{.c2}                           |
+-----------------------------------+-----------------------------------+

------------------------------------------------------------------------

[]{.c2}

[Bilan économique]{.c20} {#h.d364sqxa2esq .c27 .c17}
------------------------

[![](SmartDirectory.Images/fe10ce5598c4f6d863c595b842b933b18ec859ca.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 699.21px; height: 393.33px;"}

[]{.c2}

------------------------------------------------------------------------

[]{.c113 .c44 .c100} {#h.fmqrqvhiwfes .c17 .c199 .c54 .c408}
====================

[App de démonstration du smartDirectory (Bêta)]{.c113 .c44 .c100} {#h.uhwqxrt9dezr .c408 .c17 .c54}
=================================================================

[L'application de démonstration du smartDirectory est une extension de
l'application de test du projet Qax.io. Cette application a été
développée en App Inventor 2. Elle est composée de 2 écrans (screen1 et
screen7). Seul le Screen7 a été spécifiquement développé pour le projet
smartDirectory.]{.c2}

[]{.c2}

### [Périmètre de l'application]{.c10} {#h.l3k9j3n3qeqs .c46 .c17}

[Cette application a eu pour objet de tester les API et l'ensemble des
fonctions du smartDirectory dans un fonctionnement nominal. Cela reste
une application pour développeurs qui peut comporter des bogues.]{.c2}

[]{.c2}

### [A propos d'App Inventor 2 (AI2)]{.c10} {#h.ta8fjti867n8 .c46 .c17}

AI2 est un langage de blocs mis au point par le
[[MIT](https://www.google.com/url?q=https://appinventor.mit.edu/&sa=D&source=editors&ust=1734179208227436&usg=AOvVaw2Rr0szlB1vt2_2b6GXaTHi){.c9}]{.c66} en
utilisant l'éditeur de programmation visuel
[[BLOCKLY](https://www.google.com/url?q=https://developers.google.com/blockly?hl%3Dfr&sa=D&source=editors&ust=1734179208227595&usg=AOvVaw0SHyHlsKWa4XLUaflz19jm){.c9}]{.c66}[.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/21d0e6b402e6432785bc2866a886dc1c12b21a44.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 604.50px; height: 489.09px;"}

[]{.c2}

[AI2 permet l'ajout d'extensions spécifiques  (voir en bas à gauche de
l'écran) qui permettent l'accès aux différentes fonctions des
blockchains EVM.]{.c2}

[]{.c2}

[Le choix d'un outil de programmation visuel a été fait pour favoriser
une approche "low code" devant favoriser l\'appropriation des
contraintes et opportunités de la blockchain par les équipes
métiers.]{.c2}

[]{.c2}

[]{.c2}

### [Première ouverture de l'App]{.c10} {#h.tiqvwj6m4vmc .c46 .c17}

[L'APK disponible sur le GitHub permet d'essayer immédiatement
l'application.]{.c2}

[]{.c2}

[A la première ouverture, l'app initialise un nouveau compte (couple clé
privée, adresse) et demande à l'utilisateur de choisir la blockchain.
Seule AMOY est proposée.]{.c2}

[]{.c2}

[Il revient ensuite à l'utilisateur de sélectionner dans le menu
"smartMission" pour accéder à l'écran du smartDirectory.]{.c2}

### [Le menu principal]{.c10} {#h.62ig2a78r74 .c46 .c17}

[Il comporte 3 sections :]{.c2}

-   [la création et la gestion d'un ou plusieurs smartDirectory]{.c2}
-   [la visualisation des écosystèmes à partir d'un smartDirectory]{.c2}
-   [la création de smartTokens]{.c2}

[]{.c2}

[![](SmartDirectory.Images/c40bf1dc6bdd3397ad8a129906904454a9f437e6.jpg)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 230.63px; height: 514.19px;"}

[]{.c2}

[En complément l'APP permet :]{.c2}

-   [la consultation d'une log pour le développeur]{.c2}
-   [le listage des transactions manipuler par l'APP et un lien direct
    vers un Explorer AMOY]{.c2}
-   [une log des coûts permettant de reconstituer un bilan
    économique]{.c2}
-   [un accès à la documentation]{.c2}

[![](SmartDirectory.Images/1d0248c1abf3b57433aaca1b089bd07848acf2ec.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 56.21px; height: 60.13px;"}[ Menus Administrateur]{.c253 .c44 .c169 .c267 .c100} {#h.bb4drjp0ga5n .c67 .c17 .c54}
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [Deploy smartDIrectory]{.c10} {#h.pf3n9odzne5e .c46 .c17}

[Cet écran permet de saisir les paramètres nécessaires à l'appel de
l'API de déploiement d'un smartDirectory.]{.c2}

[A réception du retour du serveur, l'APP attend le minage de la
transaction et propose l'activation du smartDirectory.]{.c2}

### [Manage smartDirectory]{.c10} {#h.4a9cy9l8jfjo .c46 .c17}

[Cet écran offre la possibilité d'ajouter un nouveau déclarant
(registrant) lorsque le smartDirectory est administré.]{.c2}

[Cet écran permet aussi d'invalider un déclarant si besoin.]{.c2}

[]{.c253 .c44 .c169 .c267 .c100} {#h.x4v0rv9eyqyt .c67 .c17 .c94 .c54}
--------------------------------

[![](SmartDirectory.Images/8bf52a7105bc765e36484bbb5d881487e52c0035.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 55.22px; height: 58.92px;"}[ Menus "Registrant"]{.c253 .c44 .c169 .c267 .c100} {#h.qtpsu6pdggy2 .c67 .c17 .c54}
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [Import smartDirectory]{.c10} {#h.lt452aika6wq .c46 .c17}

[Cet écran permet d'importer l'adresse d'un smartDirectory créé par une
autre entité.]{.c2}

### [My RegistrantAddress]{.c10} {#h.99zij6g9d3qc .c46 .c17}

[Cet écran permet l'affichage de son adresse de déclarant et son envoi,
accompagné éventuellement d'une adresse de smartDirectory.]{.c2}

[]{.c2}

[En complément, l'écran permet la mise à jour de l'URI d'un déclarant
déjà enregistré dans un smartDirectory]{.c2}

### [Change Status Reference]{.c10} {#h.5xsrn3xx2tww .c46 .c17}

[Cet écran liste les références déclarées par l'utilisateur de l'APP et
permet la mise à jour du statut de chaque référence.]{.c2}

[]{.c2}

[]{.c253 .c44 .c169 .c267 .c100} {#h.8lx7ej56jx09 .c67 .c17 .c94 .c54}
--------------------------------

[![](SmartDirectory.Images/d42bebf295f6f31902b1129faea8ee2e31a289e3.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 56.21px; height: 58.25px;"}[ Menus Utilisateur]{.c253 .c44 .c169 .c267 .c100} {#h.yx6f2q3mfo6 .c67 .c17 .c54}
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [Explore Ecosystems]{.c10} {#h.gnkw43yh26v .c46 .c17}

[Cete écran offre une vision des références par smartDirectory]{.c2}

[]{.c2}

### [Scan Address in Ecosystem]{.c10} {#h.be76vsdvklxj .c46 .c17}

[Cet écran permet la saisie d'une adresse quelconque et va analyser les
différents smartDirectories connues pour identifier d'éventuelles
déclarations]{.c2}

[]{.c2}

[![](SmartDirectory.Images/ceece640e1ff646eb7983db00969608545be1eeb.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 80.00px; height: 66.00px;"}[ Menus smartTokens]{.c253 .c44 .c169 .c267 .c100} {#h.7v1u5f8uh8b1 .c17 .c54 .c67}
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [Deploy smart721]{.c10} {#h.nef4itndl7nj .c46 .c17}

[Permet le déploiement d'un ERC721 avec les fonctions complémentaires de
smartToken]{.c2}

[]{.c2}

### [Deploy smart020 (en construction)]{.c10} {#h.dsukdt6r3323 .c46 .c17}

[Permet le déploiement d'un ERC020 avec les fonctions complémentaires de
smartToken]{.c2}

[]{.c2}

### [Register smartToken]{.c10} {#h.bch1oytippbx .c46 .c17}

[Permet de référencer une adresse de smartToken nouvellement créée (ou
de saisir une adresse externe).]{.c2}

[]{.c2}

------------------------------------------------------------------------

[]{.c253 .c44 .c169 .c100 .c443} {#h.mrerb8q6827p .c67 .c17 .c94 .c54}
--------------------------------

[⚙]{.c443}[ Menu d'administration de l'APP]{.c253 .c44 .c169 .c267 .c100} {#h.tnmn1soj658p .c67 .c17 .c54}
-------------------------------------------------------------------------

### [Faucet / Explorer Amoy]{.c10} {#h.iwircqtnlr0r .c46 .c17}

[L'ensemble des transactions et adresses sont mémorisées dans le code et
ainsi disponibles en liste dans cet écran. Il suffit de cliquer sur une
des lignes pour accéder directement à l'explorateur AMOY. Ceci permet à
un utilisateur méfiant d'avoir un contrôle indépendant de
l'application.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/30352300836a0a82b4996346a93ec4cc310a012c.jpg)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 227.91px; height: 507.50px;"} [![](SmartDirectory.Images/3cdfeabbfc21b36c0d28196bdeb0b1f69d0b42f8.jpg)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 229.46px; height: 511.50px;"}

[]{.c2}

[Deux boutons permettent respectivement de filtrer les adresses ou les
transactions.]{.c2}

[]{.c2}

### [Documentation]{.c10} {#h.8vjdcfxd89f5 .c46 .c17}

[Ce menu fournit un lien vers ce fichier de documentation dans une
fenêtre externe.]{.c2}

### [Cost Log]{.c10} {#h.btb8xx20lsur .c46 .c17}

[Toutes les TxHash des transactions sont mémorisées et lors de leur
analyse, le coût de la transaction est conservé dans un journal dédié
(cost log). Ce journal est structuré sous forme de CSV ce qui doit
permettre une utilisation plus facile sous Excel (Une filtrage manuel,
est sûrement nécessaire.)]{.c2}

[]{.c2}

[En complément des coûts de GAS, un équivalent Euro ether et Euro POL
est calculé sur la base d'API donnant le taux au lancement de
l'APP.]{.c2}

[]{.c2}

[Cette cos log permet une vision exhaustive des coûts car les API de
déploiement retournent systématiquement le txHash]{.c2}

[]{.c2}

[![](SmartDirectory.Images/4c76ca8ce0153401a449e7a953f995d8fa54c78b.jpg)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 192.50px; height: 427.91px;"}

[]{.c2}

[Une fois accédé, cet écran permet de mettre à jour les informations de
Eur/Eth et Eur/POL, effacer le fichier et envoyer le fichier.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/481801a8e6f66a0d1ddb7d729ceacc98949dc5b4.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 118.67px;"}

[exemple de résultat avec Excel]{.c2}

### [App Log]{.c10} {#h.3xfhlkp1e3xc .c46 .c17}

[AU choix du développeur, différents éléments sont enregsitrés pendant
le déroulement des blocks. EN particulier, si la fonction de LOG est
appelé, elle permet de mémoriser le dernier block avant un éventuel
plantage de l'APP (cela arrive !)]{.c2}

[]{.c2}

[La visualisation de la Log ne change rien à l'écran en cours, il est
donc possible de retourner sur l'écran de départ.]{.c2}

[]{.c2}

[![](SmartDirectory.Images/873496fd6a11faa893a3d1fd5bdc50f626855095.jpg)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 235.49px; height: 524.95px;"}

------------------------------------------------------------------------

[]{.c253 .c44 .c169 .c267 .c100} {#h.o2pdrdcnxl8g .c67 .c17 .c94 .c54}
--------------------------------

[Compléments pour Citizen Developper]{.c253 .c44 .c169 .c267 .c100} {#h.cp3puxgi5naz .c67 .c17 .c54}
-------------------------------------------------------------------

[L'app a été créée en AI2 pour faciliter les évolutions et les mises au
point dans un cadre de démonstration, de validation du fonctionnement et
de garantie que l'ensemble présente une forme de pertinence pour un
utilisateur non développeur.]{.c2}

### [Mise à jour de l'App]{.c10} {#h.ba3z405uczmd .c46 .c17}

Pour mettre à jour l'application, il est nécessaire d'utiliser le
fichier .aia disponible sur le GitHub. Pour éditer ce fichier, il n'est
pas possible d'utiliser directement l'éditeur du
[[MIT](https://www.google.com/url?q=https://accounts.google.com/o/oauth2/v2/auth?response_type%3Dcode%26client_id%3D835377224499-p6kuf1tm823g8vmvkpl7urs5r0gfasns.apps.googleusercontent.com%26scope%3Dopenid%2520email%26redirect_uri%3Dhttps://login.appinventor.mit.edu/return%26state%3D350364e7-160f-4915-b42b-436cafc71ee4%26nonce%3D82fc5d15-4066-4004-8be6-4fac1b389f11%26&sa=D&source=editors&ust=1734179208234466&usg=AOvVaw1o5iPZsA_QH-32Yr3qEvEC){.c9}]{.c66} qui
présente des limites dans l'acceptation de taille de fichier. Il est
donc nécessaire d'utiliser [[l'éditeur du projet
Qaxh.io](https://www.google.com/url?q=http://qaxh2020.qaxh.io:8888/login/&sa=D&source=editors&ust=1734179208234630&usg=AOvVaw0JZ73yZKOtQ6uvYKM9JRAq){.c9}]{.c66}[ ]{.c2}

### [Bonnes pratiques de survie dans le code]{.c10} {#h.jicxbfmzn2g8 .c46 .c17}

[Le code fait plus de 5000 blocs. Pour s'y retrouver, l\'éditeur possède
2 commandes importantes dans le menu click-droit.]{.c2}

[![](SmartDirectory.Images/2bc40bb99b1537ae1fce02ebabf6643ce96bf6f9.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 291.28px; height: 417.97px;"}

-   [Sort blocks by categories]{.c44}[, permet de lister les blocks dans
    l'ordre alphabétiques de leurs appellation]{.c2}
-   puis [Sort Blocks Vertically]{.c44}[, permet de mettre tous les
    blocks en vertical ce qui simplifie la recherche]{.c2}

[]{.c2}

[Tous les éléments de l'interface sont nommés sous la forme de lettre
pour un domaine de regroupement puis des chiffres qui permettent de
suivre (à peu près) l'ordre chronologique des traitements.]{.c2}

### [Interaction Blockchain]{.c10} {#h.8idof0b4khfs .c46 .c17}

[Comme toute application smartphone, il est nécessaire de gérer les
interactions clients dont la séquence est bien souvent aléatoire vu du
développeur.]{.c2}

[Concernant les interactions écrans ou les interactions API, le langage
AI2 offrent toutes les facilités pour bien gérer cette programmation
événementielle.]{.c2}

[]{.c2}

[En complément, il est aussi nécessaire de prendre en compte les
interactions avec la blockchain. Celle-ci se fait de manière générique
:]{.c2}

-   [au départ, il y a la récupération du txHash d'une transaction (soit
    faite par l'APP soit en retour d'API)]{.c2}
-   [ce TxHash est un paramètre d'un module générique qui nécessitent
    aussi]{.c2}

```{=html}
<!-- -->
```
-   [le nom du block à lancer en cas de minage réussi]{.c2}
-   [le nom du block à lancer en cas de minage]{.c2}
-   [un libellé, défini par le développeur, utilisé pour la costLog
    permettant ainsi de voir l'origine de la transaction (nouveau NFT,
    transfert d'ERC20, changement de statut, ...)]{.c2}

[]{.c2}

[Deux modules complémentaires permettent :]{.c2}

-   [de lire périodiquement la blockchain pour connaître l'état de la
    transaction, soit minée soit en erreur, soit "pending" et la lecture
    périodique continue]{.c2}
-   [de router vers le block adéquat dès lors que la transaction est
    soit minée soit en erreur]{.c2}

[]{.c2}

[Le Block de lecture périodique alimente en parallèle la costLog et la
liste des transactions pour l'explorateur.]{.c2}

[]{.c2}

------------------------------------------------------------------------

