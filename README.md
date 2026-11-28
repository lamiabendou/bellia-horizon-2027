# BELL’IA — HORIZON 2027

Proposition AXEM IA pour Bellanger Construction · AXM-20261125-E8F2.

## Lancer le site

Prérequis : Node.js 22 et npm.

```sh
cd site
npm ci
npm run dev
```

Vite affiche l’adresse locale. Le premier accès à l’accueil lance l’introduction, avec possibilité de la passer. Le réglage système de réduction des animations ouvre directement l’accueil. Le mode CODIR est accessible dans l’en-tête. Les flèches du clavier changent de diapositive hors des champs de saisie, et Échap ferme la présentation.

## Construire et déployer

```sh
cd site
npm ci
npm run build
npm run preview
```

Déployer uniquement le contenu de `site/dist/` sur un hébergement statique. Les chemins relatifs permettent un déploiement sous un sous-répertoire. Les démonstrateurs traitent des données fictives dans le navigateur et les exports y sont générés. Aucun service applicatif ni clé d’API n’est requis.

Le site charge la maquette procédurale quand la section approche de la zone visible, et les moteurs Word et Excel lors du premier export correspondant. Le plan interactif reste accessible sans WebGL.

## Prototype Python indépendant

Le dossier `03_Prototype/` contient l’application Streamlit d’origine et ses exemples d’export. Pour l’exécuter dans un environnement Python dédié :

```sh
cd 03_Prototype
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Les décisions d’intégration et les écarts entre les sources figurent dans [CONTROLE.md](CONTROLE.md).
# bellia-horizon-2027
