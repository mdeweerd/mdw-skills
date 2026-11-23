# SignalConso — link inventory (verified 2026-11-28)

Support file of the `fr-gdpr-unsolicited-marketing` skill. Inventory of the SignalConso categories
and filing links, kept to avoid re-scanning the site for each report. Re-scan only if the site
structure changes (a filing link 404s, a new category appears on the home page), and re-date this
header after any verification pass; do not re-scan the whole site for each report.

Base: https://signal.conso.gouv.fr/fr

Structure du site : chaque catégorie possède une page d'information à
`https://signal.conso.gouv.fr/fr/{categorie}` et un flux de dépôt en 5 étapes à
`https://signal.conso.gouv.fr/fr/{categorie}/faire-un-signalement`. L'URL générique
`/fr/signalement` n'existe pas (404). Le signalement en cours est perdu en cas de changement
de langue.

Étape 1 du flux : choix du sous-problème (ex. « Rénovation énergétique » pour Travaux et
rénovations ; « Problème de démarchage téléphonique » pour Démarchage abusif). Étapes suivantes :
l'entreprise (recherche par SIREN, la plus fiable), le récit, les coordonnées, la confirmation.

## Catégories de l'accueil (19) et lien de dépôt direct

| Catégorie | Dépôt direct |
| --- | --- |
| Achat en magasin | https://signal.conso.gouv.fr/fr/achat-magasin/faire-un-signalement |
| Achat sur Internet | https://signal.conso.gouv.fr/fr/achat-site/faire-un-signalement |
| Internet (hors achats) | https://signal.conso.gouv.fr/fr/internet/faire-un-signalement |
| Démarchage abusif | https://signal.conso.gouv.fr/fr/demarchage-abusif/faire-un-signalement |
| Travaux et rénovations | https://signal.conso.gouv.fr/fr/travaux-renovation/faire-un-signalement |
| Téléphonie, fournisseur d'accès internet, média | https://signal.conso.gouv.fr/fr/tel-internet-media/faire-un-signalement |
| Accessibilité aux personnes handicapées | https://signal.conso.gouv.fr/fr/accessibilite/faire-un-signalement |
| Transports en commun, voyages, loisirs | https://signal.conso.gouv.fr/fr/voyage-loisirs/faire-un-signalement |
| Banque, assurance, mutuelle | https://signal.conso.gouv.fr/fr/banque-assurance-mutuelle/faire-un-signalement |
| Cafés et restaurants | https://signal.conso.gouv.fr/fr/cafe-restaurant/faire-un-signalement |
| Voiture, vélo, autres véhicules | https://signal.conso.gouv.fr/fr/voiture-vehicule/faire-un-signalement |
| Services aux particuliers | https://signal.conso.gouv.fr/fr/services-aux-particuliers/faire-un-signalement |
| Eau, gaz, électricité, carburant et recharge électrique | https://signal.conso.gouv.fr/fr/eau-gaz-electricite/faire-un-signalement |
| Immobilier | https://signal.conso.gouv.fr/fr/immobilier/faire-un-signalement |
| Démarches administratives | https://signal.conso.gouv.fr/fr/demarches-administratives/faire-un-signalement |
| Intoxication alimentaire | https://signal.conso.gouv.fr/fr/intoxication-alimentaire/faire-un-signalement |
| Secteur de la santé | https://signal.conso.gouv.fr/fr/sante/faire-un-signalement |
| Animaux | https://signal.conso.gouv.fr/fr/animaux/faire-un-signalement |
| Recouvrement amiable de créance | https://signal.conso.gouv.fr/fr/recouvrement-amiable/faire-un-signalement |

Descriptions affichées à l'accueil (utiles pour router un signalement) :
Achat en magasin (prix, promotion, qualité, poids, paiement, garantie) ; Achat sur Internet
(idem + problème de livraison) ; Internet hors achats (influenceur sponsorisé, rémunération,
marque, harcèlement sur Internet) ; Démarchage abusif (appels indésirables incessants,
démarchage à domicile, spams, démarchage SMS) ; Travaux et rénovations (artisan, serrure,
plombier, pompe à chaleur, démarchage téléphonique pour rénovation énergétique) ; Téléphonie,
FAI, média (options non souscrites facturées, forfait, abonnement mobile ou box, frais de
résiliation) ; Accessibilité (achat sur internet, application mobile, billet de transport,
train, ordinateur ou smartphone) ; Transports, voyages, loisirs (annulation, retard, avion,
train, bateau, taxi, hôtel, camping, spectacle, salle de sport) ; Banque, assurance,
mutuelle (frais bancaires, remboursement, sinistre, optique/dentaire, démarchage) ; Cafés et
restaurants (descriptions incorrectes, hygiène, commande, livraison) ; Voiture, vélo, autres
véhicules (airbags Takata, garagiste, auto-école, location, contrôle technique, garantie) ;
Services aux particuliers (CPF, coiffeur, garde d'enfants, nuisibles, ménage, maison de
retraite, envoi de colis) ; Eau, gaz, électricité, carburant et recharge électrique (contrat,
prélèvement, facture excessive, dépassement de consommation) ; Immobilier (loyer, syndic,
copropriété, agence, location, vente, mandat, état des lieux, DPE) ; Démarches
administratives (faux courriers administratifs, services payants Crit'Air, faux frais
d'enregistrement) ; Intoxication alimentaire ; Secteur de la santé (professionnels de santé,
médecines non conventionnelles, parapharmacie) ; Animaux (croquettes, vétérinaire, garde,
assurance santé animaux, élevage, pedigree) ; Recouvrement amiable de créance.

## Pages thématiques (démarchage et énergie)

- Démarchage téléphonique abusif (règles : appels autorisés 10 h-13 h et 14 h-20 h, interdits
  samedi, dimanche et jours fériés ; maximum 4 appels d'un même professionnel sur 30 jours ;
  interdiction sans consentement et après retrait du consentement ; interdiction spécifique
  pour la rénovation énergétique, l'adaptation au vieillissement/handicap et le CPF) :
  https://signal.conso.gouv.fr/fr/demarchage-abusif
- Pompe à chaleur : https://signal.conso.gouv.fr/fr/pompe-a-chaleur-pac
  (dépôt : https://signal.conso.gouv.fr/fr/pompe-a-chaleur-pac/faire-un-signalement)
- Arnaques aux primes à la rénovation énergétique :
  https://signal.conso.gouv.fr/fr/arnaques-primes-energie-renovation
  (dépôt : https://signal.conso.gouv.fr/fr/arnaques-primes-energie-renovation/faire-un-signalement)
- Arnaques à la pose de panneaux photovoltaïques :
  https://signal.conso.gouv.fr/fr/arnaques-pose-panneaux-photovoltaiques
  (dépôt : https://signal.conso.gouv.fr/fr/arnaques-pose-panneaux-photovoltaiques/faire-un-signalement)
- Arnaques liées aux garanties des artisans :
  https://signal.conso.gouv.fr/fr/arnaques-garanties-artisans
  (dépôt : https://signal.conso.gouv.fr/fr/arnaques-garanties-artisans/faire-un-signalement)
- Arnaque ou escroquerie (générique) :
  https://signal.conso.gouv.fr/fr/arnaque-escroquerie
  (dépôt : https://signal.conso.gouv.fr/fr/arnaque-escroquerie/faire-un-signalement)
- CPF : https://signal.conso.gouv.fr/fr/cpf-formation
  (dépôt : https://signal.conso.gouv.fr/fr/cpf-formation/faire-un-signalement)
- Malfaçons et non-conformités dans le bâtiment :
  https://signal.conso.gouv.fr/fr/malfacons-non-conformites-batiment
- Faux site gouvernemental : https://signal.conso.gouv.fr/fr/faux-site-gouvernemental
- Actualité « Arnaques à la rénovation énergétique » (MaPrimeRénov'/CEE, réflexes, sites
  officiels MesAidesReno et France Rénov') :
  https://signal.conso.gouv.fr/fr/actualites/arnaque-reno-energetique

## Pages générales

- Fonctionnement de la plateforme (anonymat possible, transmission à la DGCCRF, réponse de
  l'entreprise) : https://signal.conso.gouv.fr/fr/comment-ca-marche
- Traitement des données du formulaire (conservation 5 ans par la DGCCRF, finalités, droits) :
  https://signal.conso.gouv.fr/fr/suivi-et-vie-privee
- Plan du site (toutes les catégories et pages de dépôt) :
  https://signal.conso.gouv.fr/fr/plan-du-site
- Conseils pour la résolution d'un problème individuel (litige) :
  https://signal.conso.gouv.fr/fr/litige (télécom : /fr/litige/telecom)
- Statistiques : https://signal.conso.gouv.fr/fr/stats
- Calculez votre délai de rétractation :
  https://signal.conso.gouv.fr/fr/delai-de-retractation
- Version anglaise : mêmes pages sous https://signal.conso.gouv.fr/en/

## Routage pour le démarchage (règle de choix)

- Appel, SMS ou visite au prétexte d'économies d'énergie (PAC, isolation, photovoltaïque,
  aides de l'État), société identifiée : « Travaux et rénovations » → « Rénovation
  énergétique » (recommandé ; la carte d'accueil cite explicitement « démarchage téléphonique
  pour rénovation énergétique »). Chemin alternatif : « Démarchage abusif » → « Problème de
  démarchage téléphonique ».
- Démarchage hors énergie (banque, assurance, téléphonie) ou appelant non identifié :
  « Démarchage abusif » → « Problème de démarchage téléphonique » ; ou la catégorie du
  secteur (ex. banque-assurance-mutuelle, sous-thème démarchage).
- Démarchage à domicile : « Démarchage abusif » → « Problème à la suite de la visite d'un
  vendeur à mon domicile ».
- Litige avec un fournisseur d'énergie (contrat, facture) : « Eau, gaz, électricité, carburant
  et recharge électrique », pas le démarchage lui-même.
