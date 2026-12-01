# Rapport d'Audit & Rescue Mobile - PeakClimb

* **Membre(s) du groupe :** Aurélien DESUMEUR
* **URL GitHub Pages :** https://...

---

## 1. Enquête : Défauts cachés identifiés

| # | Fichier concerné | Symptôme observé (DevTools / Lighthouse / Mobile) | Cause racine dans le code | Correction appliquée |
| :---: | :--- | :--- | :--- | :--- |
| 1 | index.html| Mise en page défectueuse (Devtools & Mobile) | viewport="width=1024, user-scalable=no"| width=device-width, initial-scale=1, viewport-fit=cover|
| 1.5  | tarif.html          | Mise en page défectueuse (Devtools & Mobile)                                             | viewport="width=1024, user-scalable=no"                           | width=device-width, initial-scale=1, viewport-fit=cover                                |
| 2 | styles.css| Scroll horizontal sous 1120px (Mobile) | .page-shell et .header-inner en width: 1120px.| width:min(100-2rem, 70rem) et un box-sizing: border-box|
| 3  | styles.css |    Hero section coupé et contenu invisible (Mobile)                             | .hero-section: height: 100vh;  overflow: hidden; avec deux colonnes fixes | min-block-size:100dvh; height: auto; overflow: visible; |
| 4 | | Bloc de la semaine a droite de la grid (Mobile)| | |
| 5 | | Tableau des formules débordant (Mobile) | | |
| 6 | | Affichage déformé du footer et de la section avis (Mobile)  | | |
| 7 | | Header déformé + boutons minuscule et invisible (Mobile)| | |
| 8 | index.html| Image de la hero section agissement bizarre (Mobile)    |                             loading="lazy"|               fetchpriority="high"              width="1800"              height="1080"|
| 9 | index.html| Les images sont toutes chargées en même temps, même si elles ne sont pas affichées. (Lighthouse)| aucun loading="lazy"| loading="lazy" a chaque image|
| 10 | index.html| Mauvais clavier pour les champs adresse mail et téléphone (Lighthouse)| type="text" pour les deux champs| Champ adresse mail en  type="email" et type="tel" pour le champs de téléphone|
| 11 | assets\images| format des images (Lighthouse) | format en .png| Conversion en .webp|
| 12   | index.html             | taille des images changeant                               | aucune définition dans l'index.html              |  loading="lazy"                width="1000"                height="750"                   |

---

## 2. Preuves mesurées (Lighthouse Mobile & Smartphone réel)

* **Scores Lighthouse Mobile AVANT :** Performance `73` / Accessibilité `89` / Bonnes Pratiques `74`
* **Scores Lighthouse Mobile APRÈS (sur GitHub Pages) :** Performance `...` / Accessibilité `...` / Bonnes Pratiques `...` *(joindre capture si possible)*
* **Test sur smartphone réel :** Vivo Y35 + Android + Chrome + constat après déploiement

---

## 3. Deux arbitrages techniques justifiés (2 à 4 lignes chacun)

### Arbitrage 1 - Ergonomie mobile (navigation, tableau des tarifs ou formulaire)
*(Expliquez votre choix et pourquoi il fonctionne mieux sur smartphone que les autres options) *

### Arbitrage 2 - Performance ou CSS avancé (images/CLS, `@container`, mode sombre ou PWA)
*(Expliquez votre choix technique et l'impact concret mesuré)*
