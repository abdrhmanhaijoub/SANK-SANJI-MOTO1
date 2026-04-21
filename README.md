# 🏍️ Sank Sanji Moto — Site Web

Site vitrine pour **Sank Sanji Moto**, une agence de location de motos basée à Tanger, Maroc. Le site est entièrement en français, responsive, et conçu pour convertir les visiteurs en clients via WhatsApp.

---

## 📁 Structure du Projet

```
sank-sanji-moto/
├── index.html       # Page principale (structure HTML)
├── style.css        # Styles globaux (variables, layout, composants)
├── index.css        # Styles supplémentaires / overrides
└── script.js        # JavaScript (animations, interactions)
```

---

## 🚀 Lancement Rapide

Aucune dépendance requise. Ouvre simplement `index.html` dans ton navigateur :

```bash
# Option 1 — Ouvrir directement
open index.html

# Option 2 — Serveur local (recommandé)
npx serve .
# ou
python3 -m http.server 8080
```

---

## 📄 Sections du Site

| Section | ID | Description |
|---|---|---|
| Navigation | `nav` | Logo, liens, bouton CTA "Réserver" |
| Hero | `.hero` | Accroche principale + stats (24H, 5.0 ⭐, 100%) |
| Pourquoi Nous | `#why` | 4 cartes avantages |
| Notre Flotte | `#fleet` | 3 types de motos avec prix |
| Contact | `#contact` | Adresse, téléphone, avis clients |
| Footer | `footer` | Mentions légales |

---

## 🏍️ Flotte Proposée

| Type | Emoji | Prix de départ |
|---|---|---|
| Scooter Urbain | 🛵 | 150 MAD / jour |
| Moto Routière | 🏍️ | 250 MAD / jour |
| Moto Trail | 🏔️ | 300 MAD / jour |

> Tarifs dégressifs disponibles pour les locations longue durée.

---

## 📞 Informations de Contact

- **Adresse :** 1 Rue 103, Tanger 90000, Maroc
- **Téléphone / WhatsApp :** [+212 7 06 20 19 74](https://wa.me/212706201974)
- **Horaires :** Ouvert 24h/24 — 7j/7

---

## ✏️ Personnalisation

### Modifier les prix
Dans `index.html`, cherche la section `#fleet` et modifie les valeurs `.moto-price`.

### Modifier le numéro WhatsApp
Remplace toutes les occurrences de `212706201974` dans `index.html` par le nouveau numéro (format international sans `+`).

### Ajouter une moto à la flotte
Duplique un bloc `.moto-card` dans la section `#fleet` et adapte l'emoji, le nom et le prix.

### Changer les avis clients
Les avis sont dans la section `#contact`, dans les blocs `.review-card`.

---

## 🛠️ Technologies

- **HTML5** — Structure sémantique
- **CSS3** — Flexbox, Grid, animations
- **JavaScript Vanilla** — Scroll fluide, interactions
- **Google Fonts** — Bebas Neue + Barlow

---

## 📱 Responsive

Le site est optimisé pour :
- 📱 Mobile (320px+)
- 💻 Desktop (1024px+)

---

## 📜 Licence

© 2025 Sank Sanji Moto — Tanger, Maroc. Tous droits réservés.
