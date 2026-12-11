# 🚀 Workshop — GitHub Copilot pour les data analysts

## 🎯 Objectif

L'équipe commerciale d'un vendeur de vélos veut savoir **ce que les retours changent à son chiffre d'affaires**. Avec GitHub Copilot, vous allez expliquer les données, écrire une fonction, transformer et générer des ventes fictives, puis vérifier les chiffres avant de les présenter dans un tableau de bord.

Le parcours principal suit le flux **JSON source → Python et SQLite en mémoire → JSON enrichi → fusion avec les ventes générées → tableau de bord**. Le tableau de bord lit le JSON fusionné, pas la base SQLite.

## ⚠️ Prérequis et choix du parcours

- **Pour tout le monde :** VS Code, GitHub Copilot opérationnel et un navigateur. 
- **Python et SQLite disponibles :** suivez les étapes 1 à 4. À l'étape 5, choisissez Streamlit si le paquet est disponible ou autorisé ; sinon, choisissez HTML/CSS.

## ⭐ Quête obligatoire

### 1. Télécharger les données

Créez un dossier `challenge2` et copiez-y uniquement le fichier [donnees-depart.json](src/donnees-depart.json), sans ce README. Ouvrez ensuite `challenge2` dans VS Code : c'est là que vous créerez tous les fichiers de l'exercice.

### 2. Expliquer les données et définir les indicateurs

Ouvrez votre copie de `donnees-depart.json` et demandez à Copilot de vous expliquer les données avant de les transformer.

> **Copilot · Explain**

Pour ce lab, le **CA brut** additionne toutes les ventes. Le **CA net** exclut les montants des ventes retournées, sans retirer ces ventes du nombre de lignes. Le **taux de retour** est le nombre de ventes retournées divisé par le nombre de ventes dans le périmètre. Avant l'ajout des retours, le CA brut et le CA net sont identiques.

### 3. Coder une fonction de transformation et exporter le JSON

> **Copilot · Code** — « Aide-moi à écrire `transformer.py` : utilise SQLite en mémoire pour associer les ventes à leurs produits, puis exporte `ventes-enrichies.json` au format de l'exemple ci-dessous. Sans statut de retour, considère la vente comme non retournée. Signale tout produit inconnu sans modifier les données source. Explique tes choix. »

Lancez `python transformer.py` depuis `challenge2`. Retrouvez cette vente dans la sortie (l'ordre des clés n'importe pas) :

```json
{
  "sale_id": 1,
  "date": "2025-01-05",
  "product_id": 1,
  "channel": "Internet",
  "amount_cents": 120000,
  "product_name": "Vélo Horizon",
  "category": "Vélos",
  "is_returned": false
}
```

Demandez ensuite à Copilot de vous aider à vérifier les agrégats en SQL avec `SUM` et `GROUP BY`. Sur le jeu de départ : **20 lignes**, **22 020 €** au total, dont **9 470 €** pour `Internet` et **12 550 €** pour `Revendeur`.

### 4. Générer des ventes et vérifier l'effet des retours

Demandez à Copilot de produire `ventes-supplementaires.json`, une **liste de quatre objets au même format que les ventes enrichies**. Utilisez le catalogue de départ pour retrouver le nom et la catégorie des produits. Donnez-lui les valeurs ci-dessous, puis relisez le résultat :

| ID vente | Date | ID produit | Canal | Montant en centimes | Retournée |
| ---: | --- | ---: | --- | ---: | --- |
| 21 | 2025-07-04 | 3 | Internet | 60000 | `false` |
| 22 | 2025-07-07 | 4 | Internet | 40000 | `true` |
| 23 | 2025-07-11 | 2 | Revendeur | 90000 | `false` |
| 24 | 2025-07-16 | 1 | Revendeur | 30000 | `true` |

Demandez à Copilot de réunir les deux listes (`ventes-enrichies.json` et `ventes-supplementaires.json`) dans **`ventes-fusionnees.json`**, sans modifier `transformer.py` ni les fichiers d'entrée. Vérifiez que le résultat est une seule liste de **24 ventes**, sans identifiant en double.

Vérifiez les chiffres avant de passer au rendu :

| Périmètre | Ventes | Retours | CA brut | CA net |
| --- | ---: | ---: | ---: | ---: |
| Toutes les ventes | 24 | 2 | 24 220 € | 23 520 € |
| Internet | 12 | 1 | 10 470 € | 10 070 € |
| Revendeur | 12 | 1 | 13 750 € | 13 450 € |
| Juillet 2025 | 4 | 2 | 2 200 € | 1 500 € |

> **Copilot · Analyse** Combien les retours retranchent au chiffre d'affaires ? Quel pourcentage de vente représentes les retours et du chiffre d'affaire brut ? 

### 5. Construire le tableau de bord

Prévoyez quatre tuiles (**CA brut**, **CA net**, **montant retourné**, **taux de retour**), un graphique mensuel comparant le brut et le net, puis deux visuels côte à côte : la répartition du brut par canal et le classement des produits par CA net. Choisissez des couleurs distinctes pour le brut et le net, avec des légendes et une unité en euros.

#### Option A — Streamlit

Vérifiez l'accès avec `python -m streamlit --version`. Si nécessaire, et seulement si l'installation est autorisée, utilisez `python -m pip install streamlit`. Si l'installation ou l'exécution est bloquée, prenez l'option B.

Créez `app.py` avec Copilot. Demandez d'abord une page qui lit `ventes-fusionnees.json` à côté du script et affiche **24 ventes**. Lancez-la avec `python -m streamlit run app.py` et ouvrez l'adresse locale affichée.

Une fois la lecture validée, ajoutez les tuiles, les graphiques intégrés de Streamlit et les filtres par période, canal et catégorie. Toutes les valeurs doivent être calculées à partir des **mêmes lignes filtrées**. Affichez un message si la sélection ne contient aucune vente.

#### Option B — HTML/CSS sans Streamlit

Avec Copilot, créez un `rapport.html` autonome : CSS dans `<style>`, chiffres dans le HTML et graphiques en barres CSS ou en SVG intégré. Demandez à Copilot de vous aider à écrire un script Python qui lit `ventes-fusionnees.json`, calcule les valeurs et génère le HTML. Ouvrez ensuite le fichier HTML directement dans le navigateur : **pas de serveur, de compilation, de bibliothèque externe ni de lecture du JSON par `fetch`**. Dans cette version statique, des sections « Toutes les ventes », « Internet » et « Juillet » remplacent les filtres.

### 6. Passer des chiffres à une recommandation

> **Copilot · Analyse**

L'équipe commerciale peut lancer **une seule action le mois prochain** pour améliorer le CA net. À partir du tableau de bord, comparez les canaux, les produits ou les mois pour trouver une piste : mieux mettre en avant un produit, soutenir un canal ou réduire les retours.

## 🧩 Quêtes secondaires

### Générer un jeu d'exploration

Une fois les contrôles validés sur le petit jeu, demandez à Copilot de générer **300 ventes supplémentaires sur 12 mois**, avec des identifiants distincts et une graine fixe pour reproduire le résultat. 

### Écrire des tests ciblés

> **Copilot · Tests**

Choisissez deux comportements à vérifier avec Copilot. Par exemple : le traitement d'une vente retournée, la réaction à un produit inconnu ou le **CA net de 23 520 €** sur le jeu fusionné. Lancez vos tests et expliquez ce qu'ils permettent de détecter.

### Documenter votre solution

Avec Copilot, rédigez `README.md` à la racine du répertoire

Générer une visualisation des structures de données avec Mermaid et l'intégrer dans la documentation.

