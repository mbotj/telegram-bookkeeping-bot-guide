# Telegram Bot de comptabilité · Guide d’utilisation

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · **Français** · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Enregistrez les revenus et les dépenses du groupe par nom. Affichez les registres et gérez les autorisations et les paramètres des bots dans un tableau de bord dédié.

[Page du produit](https://krgbot.com/intl/fr/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_fr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tous les bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/fr.md)

## Fonctionnalités

- Enregistrez les revenus, les dépenses, les noms et les notes. Calculez les montants avant d'enregistrer si nécessaire.
- Afficher toutes les entrées, les 1 à 7 derniers jours ou les enregistrements pour un nom spécifique.
- Annuler la dernière entrée ou effacer un grand livre de groupe sélectionné. Prévisualisez et confirmez d'abord les actions Web.
- Attribuez des opérateurs et contrôlez l'accès au grand livre et les autorisations par groupe.
- Modifiez le nom et les commandes du bot. Le bot et le site web partagent un seul registre.

## Guide d’utilisation

### 1. Opérations quotidiennes

Ajoutez le bot avec le droit d’envoyer. Le propriétaire lance 开始记账 ; les autres doivent être autorisés. +100#货款 inscrit une recette, -50#运费 une dépense, +1000 张三 une écriture nommée. +89\*6.3#货款 calcule et inscrit ; 2+5\*3 calcule seulement. Vérifiez montant, note et total retournés.

### 2. Messages et paramètres

查账 affiche tout, 查账3 les trois derniers jours et 查账/张三 cherche noms ou notes ; 1–7 jours possibles. Après modification des commandes, utilisez les valeurs enregistrées. /start et /help figurent au menu si valides ; envoyez les commandes chinoises sans barre supplémentaire. Remplir une commande web la prépare sans l’exécuter.

### 3. Vérification et permissions

Sélectionnez un groupe ou saisissez son ID vérifié, renseignez sens, montant, note et multiplicateur facultatif, prévisualisez la commande d’origine puis confirmez. Les résultats web restent dans l’espace sans message supplémentaire au groupe. 撤回 supprime la dernière ligne ; 清账 vide le groupe choisi. Les opérateurs de groupe ne peuvent vider ni gérer les droits. Donnez des clés individuelles aux seuls autorisés ; une clé révoquée cesse de fonctionner. En file ne signifie pas terminé.

## Questions fréquentes

### Les commandes web envoient-elles des messages au groupe ?

Les résultats apparaissent uniquement dans le tableau de bord. Aucun message supplémentaire n'est envoyé au groupe.

### Pourquoi le grand livre de groupe est-il manquant ?

Ajoutez le bot au groupe. Le propriétaire ou un opérateur autorisé doit commencer à enregistrer les entrées. Rechargez ensuite la liste des groupes.

### Les opérateurs de groupe peuvent-ils gérer tous les groupes ?

Ils peuvent uniquement accéder aux groupes assignés. Ils ne peuvent pas effacer les grands livres, modifier les paramètres globaux ou gérer les autorisations.

### Les données sont-elles partagées avec le bot tout-en-un ?

Non. Chaque bot de comptabilité a son propre grand livre et ses propres autorisations.
