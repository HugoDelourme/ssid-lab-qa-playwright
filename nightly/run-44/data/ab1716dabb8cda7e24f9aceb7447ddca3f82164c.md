# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/catalog-sort.spec.ts >> Cas 4 : Tri de la categorie vetements par prix sur toutes les pages
- Location: tests/e2e/catalog-sort.spec.ts:8:1

# Error details

```
Error: expect(page).toHaveScreenshot(expected) failed

  Expected an image 1920px by 1156px, received 1920px by 1142px. 95807 pixels (ratio 0.05 of all image pixels) are different.

  Snapshot: order by price desc.png

Call log:
  - Expect "soft toHaveScreenshot(order by price desc.png)" with timeout 10000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - Expected an image 1920px by 1156px, received 1920px by 1142px. 95807 pixels (ratio 0.05 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - Expected an image 1920px by 1156px, received 1920px by 1142px. 95807 pixels (ratio 0.05 of all image pixels) are different.

```

```
Error: expect(page).toHaveScreenshot(expected) failed

  Expected an image 1920px by 1125px, received 1920px by 1212px. 76684 pixels (ratio 0.04 of all image pixels) are different.

  Snapshot: order by price asc.png

Call log:
  - Expect "soft toHaveScreenshot(order by price asc.png)" with timeout 10000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - Expected an image 1920px by 1125px, received 1920px by 1212px. 76684 pixels (ratio 0.04 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - Expected an image 1920px by 1125px, received 1920px by 1212px. 76684 pixels (ratio 0.04 of all image pixels) are different.

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - img "SSID Testing Agency" [ref=e7]
      - link "> Lab.qa" [ref=e8] [cursor=pointer]:
        - /url: "#/"
      - navigation "Navigation principale" [ref=e9]:
        - button "Passer en mode sombre" [ref=e10] [cursor=pointer]
        - link "Wishlist — 0 article" [ref=e13] [cursor=pointer]:
          - /url: "#/wishlist"
        - link "Panier — 0 article" [ref=e16] [cursor=pointer]:
          - /url: "#/cart"
        - button "Se déconnecter" [ref=e19] [cursor=pointer]
    - search "Rechercher un produit" [ref=e23]:
      - generic [ref=e24]:
        - combobox "Rechercher un produit" [ref=e25]
        - button "Lancer la recherche" [ref=e26] [cursor=pointer]
  - generic [ref=e29]:
    - complementary [ref=e30]:
      - generic [ref=e31]:
        - link "Tous les produits" [ref=e32] [cursor=pointer]:
          - /url: "#/catalog"
        - generic [ref=e35]:
          - button "Catégorie" [expanded] [ref=e36] [cursor=pointer]
          - list [ref=e43]:
            - listitem [ref=e44]:
              - link "Vêtements" [active] [ref=e45] [cursor=pointer]:
                - /url: "#/catalog?category=clothing"
            - listitem [ref=e46]:
              - link "Accessoires" [ref=e47] [cursor=pointer]:
                - /url: "#/catalog?category=accessories"
            - listitem [ref=e48]:
              - link "Électronique" [ref=e49] [cursor=pointer]:
                - /url: "#/catalog?category=electronics"
            - listitem [ref=e50]:
              - link "Livres" [ref=e51] [cursor=pointer]:
                - /url: "#/catalog?category=books"
        - link "Wishlist" [ref=e53] [cursor=pointer]:
          - /url: "#/wishlist"
        - link "Mon compte" [ref=e56] [cursor=pointer]:
          - /url: "#/account"
        - link "QA Lab" [ref=e59] [cursor=pointer]:
          - /url: "#/qa-lab"
        - link "À propos" [ref=e62] [cursor=pointer]:
          - /url: "#/about"
        - generic [ref=e65]:
          - paragraph [ref=e66]: Newsletter
          - generic [ref=e67]:
            - textbox "Adresse email pour la newsletter" [ref=e68]:
              - /placeholder: votre@email.com
            - button "S'inscrire" [ref=e69] [cursor=pointer]
        - button "Déconnexion" [ref=e71]
        - button "Réinitialiser la session" [ref=e74]
    - main [ref=e77]:
      - generic [ref=e78]:
        - generic [ref=e79]:
          - heading "Tous les produits (18 produits — page 1/3)" [level=1] [ref=e80]:
            - text: Tous les produits
            - generic [ref=e81]: (18 produits — page 1/3)
          - combobox "Trier les produits" [ref=e83] [cursor=pointer]:
            - option "Sélection"
            - option "Nom A → Z"
            - option "Nom Z → A"
            - option "Prix croissant" [selected]
            - option "Prix décroissant"
        - generic [ref=e84]:
          - group "Filtrer par prix" [ref=e85]:
            - button "Tous les prix" [ref=e86] [cursor=pointer]
            - button "< 20 €" [ref=e87] [cursor=pointer]
            - button "20 – 50 €" [ref=e88] [cursor=pointer]
            - button "50 – 100 €" [ref=e89] [cursor=pointer]
            - button "> 100 €" [ref=e90] [cursor=pointer]
          - generic [ref=e91] [cursor=pointer]:
            - checkbox "En stock uniquement" [ref=e92]
            - text: En stock uniquement
        - generic [ref=e93]:
          - article [ref=e94]:
            - link [aria-hidden] [ref=e95] [cursor=pointer]:
              - /url: "#/product/sauce-onesie"
            - generic [ref=e97]:
              - generic [ref=e98]:
                - link "Combinaison femme" [ref=e99] [cursor=pointer]:
                  - /url: "#/product/sauce-onesie"
                - 'generic "Note : 4 sur 5, 78 avis" [ref=e100]':
                  - generic [ref=e112]: "4.0"
                  - generic [ref=e113]: (78)
              - group "Choisir une taille" [ref=e114]:
                - button "S" [ref=e115] [cursor=pointer]
                - button "M" [ref=e116] [cursor=pointer]
                - button "L" [ref=e117] [cursor=pointer]
              - generic [ref=e118]:
                - button "Diminuer la quantité" [ref=e119] [cursor=pointer]: −
                - generic [ref=e120]: "1"
                - button "Augmenter la quantité" [ref=e121] [cursor=pointer]: +
              - generic [ref=e122]:
                - generic [ref=e123]: 14,99 €
                - generic [ref=e124]:
                  - button "Ajouter Combinaison femme à la wishlist" [ref=e125] [cursor=pointer]
                  - button "Combinaison femme — choisir une taille" [disabled] [ref=e128]: Choisir taille
          - article [ref=e129]:
            - link [aria-hidden] [ref=e130] [cursor=pointer]:
              - /url: "#/product/sauce-bike-light"
              - generic [ref=e132]: Rupture de stock
            - generic [ref=e133]:
              - generic [ref=e134]:
                - link "Éclairage vélo" [ref=e135] [cursor=pointer]:
                  - /url: "#/product/sauce-bike-light"
                - 'generic "Note : 3.5 sur 5, 89 avis" [ref=e136]':
                  - generic [ref=e149]: "3.5"
                  - generic [ref=e150]: (89)
              - generic [ref=e151]:
                - generic [ref=e152]: 17,99 €
                - generic [ref=e153]:
                  - button "Ajouter Éclairage vélo à la wishlist" [ref=e154] [cursor=pointer]
                  - button "Éclairage vélo — rupture de stock" [disabled] [ref=e157]: Rupture de stock
          - article [ref=e158]:
            - link [aria-hidden] [ref=e159] [cursor=pointer]:
              - /url: "#/product/sauce-bolt-shirt"
              - generic [ref=e161]: Stock faible
              - generic [ref=e162]: −20 %
            - generic [ref=e163]:
              - generic [ref=e164]:
                - link "T-Shirt Bolt" [ref=e165] [cursor=pointer]:
                  - /url: "#/product/sauce-bolt-shirt"
                - 'generic "Note : 4 sur 5, 156 avis" [ref=e166]':
                  - generic [ref=e178]: "4.0"
                  - generic [ref=e179]: (156)
              - group "Choisir une taille" [ref=e180]:
                - button "S" [ref=e181] [cursor=pointer]
                - button "M" [ref=e182] [cursor=pointer]
                - button "L" [ref=e183] [cursor=pointer]
              - generic [ref=e184]:
                - button "Diminuer la quantité" [ref=e185] [cursor=pointer]: −
                - generic [ref=e186]: "1"
                - button "Augmenter la quantité" [ref=e187] [cursor=pointer]: +
              - generic [ref=e188]:
                - generic [ref=e189]:
                  - generic [ref=e190]: 19,99 €
                  - generic [ref=e191]: 24,99 €
                - generic [ref=e192]:
                  - button "Ajouter T-Shirt Bolt à la wishlist" [ref=e193] [cursor=pointer]
                  - button "T-Shirt Bolt — choisir une taille" [disabled] [ref=e196]: Choisir taille
          - article [ref=e197]:
            - link [aria-hidden] [ref=e198] [cursor=pointer]:
              - /url: "#/product/test-allthethings-shirt"
              - generic [ref=e200]: Stock faible
            - generic [ref=e201]:
              - generic [ref=e202]:
                - link "T-Shirt Bold" [ref=e203] [cursor=pointer]:
                  - /url: "#/product/test-allthethings-shirt"
                - 'generic "Note : 3.5 sur 5, 124 avis" [ref=e204]':
                  - generic [ref=e217]: "3.5"
                  - generic [ref=e218]: (124)
              - group "Choisir une taille" [ref=e219]:
                - button "S" [ref=e220] [cursor=pointer]
                - button "M" [ref=e221] [cursor=pointer]
                - button "L" [ref=e222] [cursor=pointer]
              - generic [ref=e223]:
                - button "Diminuer la quantité" [ref=e224] [cursor=pointer]: −
                - generic [ref=e225]: "1"
                - button "Augmenter la quantité" [disabled] [ref=e226]: +
              - generic [ref=e227]:
                - generic [ref=e228]: 24,99 €
                - generic [ref=e229]:
                  - button "Ajouter T-Shirt Bold à la wishlist" [ref=e230] [cursor=pointer]
                  - button "T-Shirt Bold — choisir une taille" [disabled] [ref=e233]: Choisir taille
          - article [ref=e234]:
            - link [aria-hidden] [ref=e235] [cursor=pointer]:
              - /url: "#/product/book-agile"
              - generic [ref=e237]: Stock faible
            - generic [ref=e238]:
              - generic [ref=e239]:
                - link "Scrum — Jeff Sutherland" [ref=e240] [cursor=pointer]:
                  - /url: "#/product/book-agile"
                - 'generic "Note : 4 sur 5, 567 avis" [ref=e241]':
                  - generic [ref=e253]: "4.0"
                  - generic [ref=e254]: (567)
              - generic [ref=e255]:
                - button "Diminuer la quantité" [ref=e256] [cursor=pointer]: −
                - generic [ref=e257]: "1"
                - button "Augmenter la quantité" [ref=e258] [cursor=pointer]: +
              - generic [ref=e259]:
                - generic [ref=e260]: 29,99 €
                - generic [ref=e261]:
                  - button "Ajouter Scrum — Jeff Sutherland à la wishlist" [ref=e262] [cursor=pointer]
                  - button "Ajouter Scrum — Jeff Sutherland au panier" [ref=e265] [cursor=pointer]: Ajouter au panier
          - article [ref=e266]:
            - link [aria-hidden] [ref=e267] [cursor=pointer]:
              - /url: "#/product/book-tdd"
              - generic [ref=e269]: −10 %
            - generic [ref=e270]:
              - generic [ref=e271]:
                - link "Test-Driven Development — Kent Beck" [ref=e272] [cursor=pointer]:
                  - /url: "#/product/book-tdd"
                - 'generic "Note : 4.5 sur 5, 923 avis" [ref=e273]':
                  - generic [ref=e286]: "4.5"
                  - generic [ref=e287]: (923)
              - generic [ref=e288]:
                - button "Diminuer la quantité" [ref=e289] [cursor=pointer]: −
                - generic [ref=e290]: "1"
                - button "Augmenter la quantité" [ref=e291] [cursor=pointer]: +
              - generic [ref=e292]:
                - generic [ref=e293]:
                  - generic [ref=e294]: 34,19 €
                  - generic [ref=e295]: 37,99 €
                - generic [ref=e296]:
                  - button "Ajouter Test-Driven Development — Kent Beck à la wishlist" [ref=e297] [cursor=pointer]
                  - button "Ajouter Test-Driven Development — Kent Beck au panier" [ref=e300] [cursor=pointer]: Ajouter au panier
        - navigation "Pagination" [ref=e301]:
          - button "Page précédente" [disabled] [ref=e302] [cursor=pointer]: ‹
          - button "Page 1" [ref=e303] [cursor=pointer]: "1"
          - button "Page 2" [ref=e304] [cursor=pointer]: "2"
          - button "Page 3" [ref=e305] [cursor=pointer]: "3"
          - button "Page suivante" [ref=e306] [cursor=pointer]: ›
  - contentinfo [ref=e307]:
    - generic [ref=e309]:
      - generic [ref=e310]:
        - generic [ref=e311]: "> Lab.qa"
        - paragraph [ref=e312]: Une boutique fictive proposée par SSID - Testing agency conçue pour la pratique des tests automatisés.
      - generic [ref=e313]:
        - heading "SSID - Testing Agency" [level=3] [ref=e314]
        - generic [ref=e315]:
          - generic [ref=e316]: 47 rue de la Fourmisière
          - generic [ref=e317]: 59242 Templeuve-en-Pévèle
      - generic [ref=e318]:
        - heading "Liens" [level=3] [ref=e319]
        - list [ref=e320]:
          - listitem [ref=e321]:
            - link "Site web SSID Testing Agency" [ref=e322] [cursor=pointer]:
              - /url: https://www.ssid.fr
          - listitem [ref=e323]:
            - 'link "Mail contact : fdubois@ssid.fr" [ref=e324] [cursor=pointer]':
              - /url: mailto:fdubois@ssid.fr
      - generic [ref=e325]:
        - heading "Formations" [level=3] [ref=e326]
        - list [ref=e327]:
          - listitem [ref=e328]:
            - link "Playwright augmenté par l'IA" [ref=e329] [cursor=pointer]:
              - /url: https://www.ssid.fr/on-vous-forme/nouveau-playwright-augmentee-par-l-ia-niveau-avance/
          - listitem [ref=e330]:
            - link "ISTQB CT GenAI — Spécialiste Testeur" [ref=e331] [cursor=pointer]:
              - /url: https://www.ssid.fr/on-vous-forme/certification-istqb-ct-gen-ai-intelligence-artificielle/
          - listitem [ref=e332]:
            - link "ISTQB Foundation" [ref=e333] [cursor=pointer]:
              - /url: https://www.ssid.fr/on-vous-forme/certification-istqb-foundation/
    - generic [ref=e334]:
      - generic [ref=e335]: © 2027 SSID Testing Agency
      - generic [ref=e336]: Ceci n'est pas une vraie boutique.
```

# Test source

```ts
  1 | import { expect, type Page } from '@playwright/test';
  2 | 
  3 | export async function takeAndCompareScreenshot(page: Page, screenshotName: string): Promise<void> {
  4 |   await page.waitForLoadState(`networkidle`);
> 5 |   await expect.soft(page).toHaveScreenshot(`${screenshotName}.png`, {
    |                           ^ Error: expect(page).toHaveScreenshot(expected) failed
  6 |     fullPage: true,
  7 |   });
  8 | }
  9 | 
```