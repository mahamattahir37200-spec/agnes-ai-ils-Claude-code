# agnes-ai-ils-Claude-code — copie de Mahamat

## À quoi correspond ce code
Deux outils HTML autonomes différents. Le principal, `Agnes Correcteur — Un Clic (2).html`, est un **correcteur de code en un clic** propulsé par Agnes : on colle du code, on décrit la correction voulue, l'IA renvoie le code corrigé. Le second, `Test.html`, est un générateur « Moebius Film Generator — 100 Images » qui extrait les sujets d'images puis génère une bibliothèque d'images de film.

Ce que produit le correcteur : un code corrigé prêt à copier ou télécharger, avec métriques, logs détaillés et analyse par blocs du code source. On s'en sert ainsi : 1) ouvrir le fichier ; 2) coller jusqu'à 10 clés Agnes (formats `agnes_…`, `sk-…` acceptés) ; 3) coller le code source et les instructions (« corrige les bugs, améliore la perf, assure la compilation ») ; 4) cliquer « Lancer correction complète » ; 5) copier ou télécharger le résultat, vérifier bloc par bloc. Pour `Test.html` : ajouter des images, « Extraire les sujets (img→txt) », puis « Générer le film (txt→img) ».

Clés API : Agnes uniquement (`apihub.agnes-ai.com/v1`, `agnes-2.5-flash`/`agnes-3.0-flash`, image `agnes-image-2.5-flash` pour Test). Limites visibles : correction par un modèle de langage sans exécution ni test réel du code (à vérifier avant usage), gros code découpé en blocs avec risque d'incohérence, deux outils sans rapport dans le même dépôt.

Utilité pour Mahamat : le correcteur peut dépanner sur les codes Laurent et les prototypes de l'outil autonome quand Codex n'est pas là ; pas un remplacement d'un vrai test sur PC.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/agnes-ai-ils-Claude-code
- Lien source : https://github.com/laurentvoanhofficiel-jpg/agnes-ai-ils-Claude-code
- Copie prévue : https://github.com/mahamattahir37200-spec/agnes-ai-ils-Claude-code
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Brique agents / chat llm / orchestration de l'outil autonome.
