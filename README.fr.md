<p align="center"><img src="assets/banner.png" alt="Flight Deals : trouver un vol en un message avec vos connecteurs de vols" width="100%"></p>

# Flight Deals

**Trouvez un vol en un seul message.** Le skill interroge tous les connecteurs
de vols de votre agent (lastminute.com, Expedia, eDreams…) et répond par un
tableau court et lisible : chaque prix avec sa source.

Un skill pour Claude (et tout agent qui lit le format `SKILL.md`). Il
**n'invente jamais un prix** et **n'aspire jamais les sites de voyage**.

🇬🇧 [Read in English](README.md) · ⭐ [Flight Deals Pro sur Agensi](https://www.agensi.io/skills/flight-deals-pro) — vrai total avec bagages, comparaison de dates, point de rencontre, EU261

```bash
npx skills add abdillahbo54-commits/flight-deals --skill flight-deals
```

## Ce qu'il vous faut

Au moins un **connecteur de vols** installé dans votre agent (par exemple le
connecteur lastminute.com). Sans connecteur, le skill ne peut pas chercher :
il le dit et vous donne une ligne qui résume votre trajet, à saisir sur le
site de votre choix.

Le nombre de sources comparées dépend des connecteurs installés et de ce qui
est disponible dans votre région.

## Pourquoi ce skill

- **Un seul message suffit.** Départ, arrivée et mois → résultats. Au plus
  une question, après avoir montré les vols.
- **Sources officielles uniquement.** Les prix viennent de vos connecteurs, ou
  des chiffres que vous donnez vous-même (signalés comme tels).
- **N'invente jamais un prix.** Chaque prix a sa source et l'heure de
  recherche. Aucune source disponible ? Il le dit.
- **Ne réserve jamais à votre place.** Vous recevez le lien et vous décidez.
- **Honnête sur ce qui manque.** Les frais de bagage inconnus sont marqués
  « à vérifier » ; escales longues et billets séparés sont signalés.
- **Clair.** Top 5 d'abord, liste complète sur demande.
- **Multilingue.** Répond dans votre langue (français, anglais, arabe…).
- **Conseils par région.** Europe, Maghreb, Amérique du Nord, Golfe, Afrique,
  Asie, Amérique latine, Océanie : périodes de pointe, bagages, aéroports
  alternatifs, correspondances.

## Installation

Avec la CLI `skills` :

```bash
npx skills add abdillahbo54-commits/flight-deals --skill flight-deals
```

À la main (Claude Code) :

```bash
git clone https://github.com/abdillahbo54-commits/flight-deals.git
mkdir -p ~/.claude/skills
cp -r flight-deals/skills/flight-deals ~/.claude/skills/
```

Sur claude.ai : zippez le dossier `skills/flight-deals` et importez-le dans
**Paramètres → Capacités → Skills**.

## Exemples de demandes

- « vol Casablanca Paris en décembre »
- « Billet d'avion pas cher Bruxelles – Nador cet été, 2 adultes, bagage 23 kg »
- « Vols pour Lisbonne autour du 12 juillet, direct uniquement »
- « Préviens-moi si Paris → Bangkok passe sous 500 € »
- « Vol + hôtel 5 nuits à Istanbul en juin »

## Voyageurs, aller simple, dates…

Écrivez-le simplement dans votre phrase, dans n'importe quel ordre. Ce que
vous ne précisez pas prend la valeur par défaut.

| Vous voulez | Écrivez par exemple | Par défaut |
|---|---|---|
| Voyageurs et âges | « 2 adultes », « à deux », « 2 adultes + enfants de 5 et 9 ans », « un bébé de 10 mois », « un ado de 15 ans » | 1 adulte |
| Type de trajet | « aller simple » / « aller-retour » / « retour depuis Marrakech » | aller-retour |
| Escales | « direct uniquement », « 1 escale max », « escale de moins de 3 h », « pas d'escale de nuit » | toutes |
| Stopover | « stopover de 2 jours à Istanbul » / « pas de stopover » | aucun |
| Dates | « en décembre » (souple ±3 jours) ou « du 18 au 28 décembre » (exactes) | souples |
| Bagage | « avec une valise de 23 kg », « bagage en soute » | non inclus |
| Classe | « business », « premium » | économie |

Exemples :
- *« vol Paris Marrakech aller simple le 12 avril, 2 adultes et 1 enfant de
  6 ans, avec bagage »*
- *« Paris Bangkok en mars, 1 escale max, pas d'escale de nuit »*
- *« Casablanca Montréal en juillet avec un stopover de 2 jours à Lisbonne »*

Les filtres possibles dépendent du connecteur. Si un filtre ne laisse aucun
vol, le skill le dit et propose les options les plus proches.

Un oubli ? Après les résultats, répondez simplement « à deux, aller simple » :
la recherche est relancée avec les nouveaux réglages. Les prix affichés sont
toujours le total pour tous les voyageurs.

## Fonctionnement

1. **Mode rapide.** Par défaut : 1 adulte, économie, aller-retour, ±3 jours,
   codes ville (PAR, LON, NYC…) pour couvrir tous les aéroports.
2. **Recherche.** Tous les connecteurs de vols disponibles, en parallèle.
   Quand au moins deux répondent, les mêmes vols sont présentés côte à côte.
3. **Robuste.** Une seule relance par source, puis l'échec est signalé en une
   ligne et la recherche continue. Jamais de contournement de connexion, de
   captcha ou de protection.
4. **Regroupement et classement.** Doublons fusionnés ; les faits utiles sont
   mis en avant, dans le respect des règles de chaque outil.
5. **Présentation.** Tableau compact qui respecte les règles d'affichage de
   chaque outil (prix exact, lien de réservation non modifié).

Les liens de réservation viennent des sites partenaires et peuvent contenir
des paramètres de suivi ; le skill le signale et ne les modifie pas.

## Pourquoi plus de lecture des sites ?

Jusqu'à la version 1.12, le skill lisait des sites comparateurs avec un outil
navigateur. Les conditions de ces sites limitent l'accès automatisé sans
accord écrit : la version 2.0 l'a retiré. Pour comparer avec un site,
ouvrez-le vous-même et collez les prix dans la conversation : le skill les
ajoute au tableau, signalés comme vos chiffres.

## En option, sur demande

Alertes de prix · total vol + hôtel · sauvegarde dans Sheets / Notion ·
réservation provisoire dans l'agenda.

## Version Pro

[**Flight Deals Pro**](https://www.agensi.io/skills/flight-deals-pro) (sur
Agensi) ajoute à tout ce qui est décrit ici :

- **Vrai total avec bagages** pour chaque voyageur, à partir de frais
  vérifiables. Les frais introuvables sont marqués « à vérifier ».
- **Comparaison de dates** : les prix sur plusieurs dates d'un mois.
- **Point de rencontre** : où un groupe parti de plusieurs villes peut se
  retrouver au total le plus bas trouvé.
- **Droits en cas de retard ou d'annulation (EU261 / UK261)** : éligibilité,
  montant et brouillon de réclamation que vous envoyez vous-même.

## Sécurité

- Ne réserve et ne paie jamais sans votre accord explicite
- Ne saisit jamais de données de paiement, de passeport ou de connexion
- N'invente jamais de prix, d'horaires ou de disponibilités
- N'aspire et n'automatise jamais les sites de voyage
- Ne contourne jamais connexions, captchas ou protections
- Ne modifie jamais le lien de réservation fourni par un outil

## Contribuer

Issues et pull requests bienvenues : nouveaux connecteurs, codes ville,
conseils régionaux, traductions.

## Licence

MIT
