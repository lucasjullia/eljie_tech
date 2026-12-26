# POLITIQUE DE CONFIDENTIALITÉ

**Dernière mise à jour : 26 décembre 2026**



La présente Politique de Confidentialité décrit la manière dont l’Éditeur collecte, utilise et protège les données personnelles des utilisateurs (ci-après « l’Utilisateur ») de l’application mobile **Ask TikiStata** (ci-après « l’Application »), conformément au Règlement (UE) 2016/679 (RGPD) et à la loi Informatique et Libertés.



---



## 1. IDENTITÉ DU RESPONSABLE DE TRAITEMENT

Le responsable du traitement des données est :



* **Identité :** Lucas JULLIA - EI

* **Nom commercial :** Eljie Tech

* **Statut juridique :** Entrepreneur Individuel (Micro-entrepreneur)

* **Numéro SIRET :** 99927439200011
* **Numéro DUNS :** 285865545

* **Siège social :** 31 RUE DE SAINTONGE 75003 PARIS FRANCE

* **Adresse e-mail :** contact@eljietech.fr

* **📩 Contact RGPD :** contact@eljietech.fr

* **Mention fiscale :** TVA non applicable, art. 293 B du CGI.



---



## 2. DONNÉES PERSONNELLES COLLECTÉES

L’Éditeur collecte uniquement les données strictement nécessaires au fonctionnement de l’Application :



### 2.1 Données de compte

* Adresse email

* Identifiant utilisateur unique (via Firebase Authentication)

* Pseudo choisi par l'Utilisateur lors de l'inscription (affiché publiquement dans le classement hebdomadaire de **TikiDribble** lorsque l'Utilisateur participe au mini-jeu)

* Club favori sélectionné et statistiques de progression ludique (série du Quiz Quotidien, boucliers de série, meilleur score TikiDribble, badges débloqués)

* Jetons de notification (FCM Tokens) : identifiants techniques uniques générés par le service Firebase Cloud Messaging permettant l'envoi de messages de service et d'informations sur l'appareil de l'Utilisateur

* Certaines données (nom, photo de profil, numéro de téléphone) peuvent être transmises à l’Éditeur lorsque l’Utilisateur choisit de s’inscrire via un fournisseur d’authentification tiers (Google, Apple)

* Préférences utilisateur : langue, paramètres de notifications, choix relatifs à l’expérience utilisateur




### 2.2 Données de transaction

* Type d’abonnement (Captain / Legend) ou Pass 30 jours Legend (date d'expiration)

* Préférences de clubs suivis (1 à 5 clubs) et compteur journalier de recharge vidéo chat (date et nombre de vidéos)

* Statut et historique des paiements (via RevenueCat)



> **⚠️ ATTENTION :** L’Éditeur n’a jamais accès aux coordonnées bancaires, celles-ci étant traitées exclusivement par Apple App Store et Google Play Store.



### 2.3 Données liées à l’utilisation de l’IA

* Les conversations avec l’intelligence artificielle ne sont pas conservées par défaut sur les serveurs de l’Éditeur. Cependant, l'Utilisateur a le choix, de manière totalement facultative, d'accepter que ses interactions soient stockées afin de pouvoir retrouver et reprendre ses anciennes discussions.

* L'Utilisateur peut dicter ses questions vocalement. La transcription s'effectue localement ou de manière sécurisée sans que la voix ou les enregistrements audio ne soient jamais collectés, conservés ni stockés sur nos serveurs.

* Certaines requêtes textuelles peuvent être temporairement traitées par des prestataires IA afin de générer une réponse.



### 2.4 Données de modération, retours qualité et télémétrie technique

En cas de signalement via le bouton « Flag » ou d'évaluation d'une réponse (pouce vers le haut `thumbs_up` ou pouce vers le bas `thumbs_down`), la question, la réponse concernée, la note attribuée et les métadonnées techniques associées peuvent être conservées à des fins de modération, de sécurité et d'amélioration de la pertinence du service. Des journaux techniques d'usage API (nombre de jetons, modèle utilisé, durée d'exécution, niveau d'offre) sont également enregistrés à des fins de pilotage technique.



### 2.5 Données publicitaires

* Identifiant publicitaire (IDFA / AAID)

* Données liées au consentement publicitaire (via Google AdMob)


### 2.6 Données de conformité

* Date et horodatage de l’acceptation des Conditions Générales d’Utilisation et de la prise de connaissance de la Politique de Confidentialité.



---



## 3. FINALITÉS ET BASES LÉGALES DES TRAITEMENTS

Ci-dessous se trouvent la finalité et la base légale des données collectées, au format "**Finalité :** Base légale" :

* **Création et gestion du compte utilisateur :** Exécution du contrat

* **Gestion des abonnements payants :** Exécution du contrat

* **Fourniture du contenu sportif et IA :** Exécution du contrat

* **Modération, sécurité, prévention des abus :** Intérêt légitime

* **Amélioration du service :** Intérêt légitime

* **Affichage de publicités personnalisées :** Consentement

* **Respect des obligations légales :** Obligation légale

* **Envoi de notifications de service (réinitialisation des quotas) :** Exécution du contrat

* **Envoi de notifications d'actualité (événements sportifs) :** Consentement



---



## 4. PRESTATAIRES TIERS (SOUS-TRAITANTS)

L’Application repose sur les prestataires suivants :



* **Hébergement & Backend :** Google Cloud Platform / Firebase

* **Authentification :** Firebase Authentication

* **Paiements & abonnements :** RevenueCat

* **Traitement des paiements sécurisés :** Apple (App Store) et Google (Google Play). L'Éditeur n'a jamais accès aux données bancaires.

* **Publicité :** Google AdMob

* **Intelligence artificielle :** Google Cloud Vertex AI (modèles Google Gemini et Meta Muse Ember) à titre principal ; uniquement en cas d'indisponibilité technique exceptionnelle de Vertex AI (bascule de secours / fallback), Baseten (modèle DeepSeek) et DeepInfra (modèle OSS-120B).

* **Données sportives :** api-football.com (aucune donnée personnelle transmise)



Chaque prestataire agit en tant que sous-traitant au sens du RGPD et applique ses propres mesures de conformité.



---



## 5. TRANSFERTS DE DONNÉES HORS UNION EUROPÉENNE

Certains prestataires tiers et sous-traitants peuvent traiter des données en dehors de l’Union européenne / Espace Économique Européen (EEE) :

* **États-Unis :** prestataires d'hébergement, d'authentification, de paiement, de publicité et d'IA (Google Cloud Platform / Vertex AI, RevenueCat, GitHub ; ainsi que Baseten et DeepInfra uniquement en cas de bascule de secours technique exceptionnelle).

L’Éditeur s’assure que l’ensemble de ces transferts respecte les exigences du RGPD :

* l'utilisation de garanties appropriées telles que des Clauses Contractuelles Types (CCT) adoptées par la Commission européenne ou des mécanismes de protection reconnus ;

* une politique stricte de minimisation des données transmises : l’Éditeur ne transmet **aucune donnée de compte ni d'identité** (telles que l'adresse email, le nom, le pseudo, l'adresse IP ou l'identifiant utilisateur) aux prestataires et modèles d'IA. Seul le texte brut de la question saisie par l'Utilisateur est transmis afin de générer la réponse. L’Utilisateur est invité à ne pas intégrer spontanément d'informations personnelles sensibles dans le texte de ses questions.



---



## 6. DURÉE DE CONSERVATION DES DONNÉES

* **Données de compte :** conservées tant que le compte est actif.

* **Données de transaction :** conservées conformément aux obligations légales (jusqu’à 10 ans).

* **Signalements et données de modération :** conservés jusqu’à 12 mois après clôture du dossier.

* **Données publicitaires :** selon les paramètres de consentement de l’Utilisateur.



L’Utilisateur peut demander la suppression de ses données à tout moment.



---



## 7. SÉCURITÉ DES DONNÉES

L’Éditeur met en œuvre des mesures techniques et organisationnelles appropriées afin de protéger les données personnelles, notamment via :

* le chiffrement des échanges

* les protocoles de sécurité de Google Cloud Platform

* des accès restreints aux données



---



## 8. DROITS DES UTILISATEURS

Conformément au RGPD, l’Utilisateur dispose des droits suivants :

* Droit d’accès, de rectification et d'effacement.

* Droit à la limitation et à l'opposition du traitement.

* Droit à la portabilité des données.



📩 **Pour exercer ces droits :** contact@eljietech.fr

L’Utilisateur peut également introduire une réclamation auprès de la **CNIL**.



---



## 9. PUBLICITÉ, CONSENTEMENT ET COOKIES

L’Application utilise une plateforme de gestion du consentement (CMP) certifiée par Google pour les utilisateurs de l’Espace Économique Européen. L’Utilisateur peut accepter ou refuser la publicité personnalisée et modifier ses choix à tout moment depuis les paramètres de l’Application.

L’Utilisateur peut choisir de recevoir des notifications push lors du premier lancement de l'Application ou ultérieurement via les paramètres de son appareil ou de l'Application. L’Utilisateur dispose de la faculté de distinguer les alertes de service (quotas) des alertes d'actualité (événements) et peut retirer son consentement à tout moment.



---



## 10. INTELLIGENCE ARTIFICIELLE – TRANSPARENCE ET RESPONSABILITÉ

L’Utilisateur est informé qu’il interagit avec une intelligence artificielle. Les contenus générés :

* sont fournis à titre informatif ;

* ne constituent ni un conseil professionnel, ni une information contractuelle ;

* peuvent contenir des erreurs malgré les bases de données utilisées.



L’Éditeur ne saurait être tenu responsable des conséquences liées à l’utilisation ou à l’interprétation des réponses générées. Tout usage visant à produire des contenus illégaux, haineux, diffamatoires ou dangereux est strictement interdit.



---



## 11. PROPRIÉTÉ INTELLECTUELLE

L’Application, son interface, ses algorithmes, son nom et ses éléments graphiques sont la propriété exclusive de l’Éditeur. Les logos, noms de clubs ou marques tiers sont utilisés à des fins strictement descriptives et demeurent la propriété de leurs ayants droit respectifs.



---



## 12. DROIT APPLICABLE ET JURIDICTION

La présente Politique de Confidentialité est régie par le **droit français**. En cas de litige, et après tentative de résolution amiable, les tribunaux français seront seuls compétents.



---



## 13. LANGUE ET VERSION DE RÉFÉRENCE

La présente Politique de Confidentialité est rédigée en langue française et peut faire l’objet d’une traduction en langue anglaise à titre informatif.



En cas de divergence d’interprétation entre la version française et une version traduite, **la version française fera foi**.



