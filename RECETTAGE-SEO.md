# Tableau de recettage SEO/GEO

**Périmètre :** audit du dépôt et de la version publiée, le 10 décembre 2026. URL contrôlée : `https://agrygorowicz.github.io/hoteldetoulouse/`.

## Contrôle page par page

| Page | Title, description, canonical | Hn et mots-clés | Images et ALT | Navigation, liens et CTA | Statut global / correction restante |
|---|---|---|---|---|---|
| Accueil `/` | Uniques ; canonical absolu corrigé dans le dépôt | 1 H1, niveaux ordonnés ; cible « hôtel Besançon » présente | 2 ALT descriptifs, visuels provisoires | Liens vers les pages clés ; CTA réservation renvoie vers Contact | **À corriger** — remplacer les visuels et rendre la réservation/contact réellement actionnable. Le canonical publié est encore `/` jusqu'au déploiement. |
| Chambres `/chambres/` | Uniques ; canonical absolu corrigé dans le dépôt | 1 H1, niveaux ordonnés ; cibles chambres présentes | 1 ALT descriptif, visuel provisoire | Liens internes présents ; CTA renvoie vers Contact sans coordonnées de réservation | **À corriger** — photo réelle et canal de réservation à renseigner. Ponctuation superflue du title retirée dans le dépôt, pas encore publiée. |
| Séminaires `/seminaires-reunions/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; mots-clés séminaire présents | 1 ALT descriptif, visuel provisoire | Liens internes présents ; demande de devis renvoie vers Contact | **À corriger** — photo réelle et coordonnées/formulaire de devis à fournir. |
| Réceptions et mariages `/receptions-mariages/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; cibles réception/mariage présentes | 1 ALT descriptif, visuel provisoire | Liens internes présents ; CTA projet renvoie vers Contact | **À corriger** — photo réelle ; confirmer les espaces, capacités et prestations. |
| Spa `/spa/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; cible spa présente | 1 ALT descriptif ; l'image est explicitement annoncée comme illustration, pas comme spa existant | Liens internes présents ; CTA Contact présent | **À corriger** — remplacer l'illustration par un visuel réel/validé, ou supprimer l'image. Le texte précise correctement que le spa est un projet. |
| Restaurant `/restaurant-gastronomique/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; cible restaurant gastronomique présente | 1 ALT descriptif ; aucune offre de restauration n'est présentée comme certaine | Liens internes présents ; CTA d'information présent | **À corriger** — photo réelle seulement si pertinente et confirmer les services disponibles. |
| Tourisme `/visiter-besancon/` | Uniques ; canonical absolu corrigé dans le dépôt | 1 H1, niveaux ordonnés ; cibles tourisme présentes | 1 ALT descriptif, visuel provisoire | Maillage interne présent ; liens externes officiels ajoutés dans le dépôt ; site de la Citadelle à revalider (réponse 403 au contrôle automatisé) | **À corriger** — photo réelle de Besançon et revalidation des liens externes après publication. Le lien vers l'office de tourisme a été vérifié. |
| Situation et accès `/situation-acces/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; cibles hôtel centre/accès présentes | 1 ALT descriptif, visuel provisoire | Liens internes présents ; CTA vers Contact | **À corriger** — adresse exacte, carte et informations pratiques réelles à intégrer ; remplacer le visuel. |
| Galerie photos `/galerie-photos/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; rubriques H2/H3 alignées sur le plan | 7 ALT renseignés et descriptifs des illustrations affichées | Liens internes présents ; pages accessibles depuis le menu | **À corriger** — les 7 images sont provisoires ; fournir les photos réelles et adapter les ALT/captions aux espaces réellement photographiés. |
| Contact `/contact/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés ; cible contact hôtel présente | 1 ALT descriptif, visuel provisoire | Liens internes présents ; coordonnées et formulaire absents | **À corriger** — renseigner téléphone, adresse, e-mail et connecter un moyen de contact/réservation. |
| Mentions légales `/mentions-legales/` | Uniques ; canonical présent | 1 H1, niveaux ordonnés | Aucune image | Accessible depuis le pied de page ; `noindex,follow` présent | **À corriger** — le noindex est conforme ; remplacer les champs juridiques fictifs par les informations réelles avant publication. |

## Contrôles transversaux

| Point contrôlé | Statut | Correction apportée / action restante |
|---|---|---|
| Minimum de 10 pages de contenu | Conforme | 10 pages éditoriales et une page Mentions légales sont présentes. |
| Title et meta description uniques | Conforme | 11 titles et 11 descriptions renseignés et uniques dans le code. |
| Un seul H1 et hiérarchie Hn sans saut | Conforme | Vérifiés sur les 11 pages. Les rubriques H2/H3 détaillées ont été ajoutées à la galerie ; quelques autres intitulés restent des reformulations du plan. |
| ALT sur chaque image | Conforme au code actuel | 18 images sur 18 ont un ALT non vide. Les visuels Unsplash restent des illustrations provisoires : remplacer les images et adapter les ALT à leur contenu réel. |
| Barre de navigation identique et liens internes | Conforme en local | Navigation normalisée sur les 11 pages ; toutes les routes sont liées et aucun lien interne cassé n'a été détecté. Le libellé d'accueil a été harmonisé avec le brief. |
| Appels à l'action | À corriger | Les CTA sont visibles, mais les actions de réservation/devis aboutissent à une page Contact dont les coordonnées et formulaires sont encore des espaces réservés. Ne pas ajouter de réservation de table tant que le service n'est pas confirmé. |
| Mentions légales non indexables | Conforme dans le code | `<meta name="robots" content="noindex,follow">` présent ; vérifier son effet sur la version publiée. |
| Self-canonical | À redéployer | Le dépôt contient maintenant 11 canonicals auto-référents absolus, préfixés par `/hoteldetoulouse/`. La version publiée renvoie encore des chemins racine incorrects. |
| Fichier `llms.txt` | À redéployer | Fichier ajouté à la racine du dépôt, avec des liens absolus. L'URL publique renvoie encore 404 avant déploiement. |
| Sitemap et déclaration dans `robots.txt` | À redéployer / vérifier | `sitemap.xml` avec les 10 pages indexables et la déclaration ont été ajoutés au dépôt. L'URL publique du sitemap renvoie encore 404. Sur GitHub Pages projet, `robots.txt` à `/hoteldetoulouse/robots.txt` ne remplace pas le fichier attendu à la racine du domaine ; soumettre le sitemap directement dans Search Console. |
| Crawl des pages publiées | Conforme sur les URL testées | Les 11 pages répondent 200 ; les 11 destinations internes distinctes testées répondent 200 ; aucun ALT manquant et un H1 par page. Les changements du dépôt ne sont pas encore publiés. |
| Affichage mobile | Conforme au test rapide | À 390 px, aucune largeur de page supérieure au viewport et le menu mobile s'ouvre. |
| PageSpeed Insights mobile | Audit effectué ; SEO à corriger sur la version publiée | Résultats au 10/12/2026 : Performance 99, Accessibilité 96, Bonnes pratiques 100, SEO 92. L'audit SEO signale le canonical publié `/` non absolu. Les canonicals absolus ont été corrigés dans le dépôt ; relancer après déploiement. Ahrefs/Semrush restent à faire. |
| Vérification Google Search Console, soumission du sitemap et demandes d'indexation | À faire après publication | Nécessite la propriété vérifiée et l'accès au compte Search Console ; aucune validation ni demande d'indexation ne peut être confirmée ici. |
| Exactitude des informations commerciales et légales | À confirmer par l'établissement | Coordonnées, photos authentiques, détails des chambres, capacités, parking/recharge, restauration, réception et mentions légales doivent être validés avant publication. |
| Exactitude des informations commerciales et légales | À confirmer par l'établissement | Coordonnées, photos authentiques, détails des chambres, capacités, parking/recharge, restauration, réception et mentions légales doivent être validés avant publication. |

## Corrections effectuées pendant cet audit

- Harmonisation du lien d'accueil de la barre de navigation sur « Accueil » et du CTA d'en-tête sur les pages concernées.
- Suppression du point d'exclamation parasite dans le title de la page Chambres.
- Remplacement des liens de recherche Google de la page Tourisme par les sites de l'office de tourisme, de la Citadelle et de l'UNESCO.
- Ajout du fichier `llms.txt`, du `sitemap.xml`, de la déclaration de sitemap et de canonicals absolus adaptés au chemin GitHub Pages.
- Les fichiers et corrections locaux ne sont pas encore visibles sur la version publiée ; un déploiement est nécessaire avant de recontrôler leur effet.
