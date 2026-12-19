<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.svg">
  <img alt="LSR Digital Architecture" src="./assets/logo-dark.svg" width="600">
</picture>

### Méthode, rigueur & sérénité pour vos architectures logicielles.

**Code propre · Gestion méthodique · Esprit serein**

Architecture logicielle et développement pour la fintech, les CGP et la gestion de patrimoine : tech et régulation financière, sans friction.
Les exigences ACPR, AMF, LCB-FT, MIFID II et DORA sont prises en compte dès le premier commit.

[Site](https://lsr-digital-architecture.com) · [CV](https://cv.lsr-digital-architecture.com) · [LSR Tools](https://tools.lsr-digital-architecture.com) · [Contact](mailto:contact@lsr-digital-architecture.com)

</div>

---

## High-Craft Engineering

| Robustesse technique | Précision chirurgicale | Modern craft |
| --- | --- | --- |
| Des fondations pensées pour les charges critiques et pour durer. | Typage strict, architecture modulaire, schémas de type *blueprint*. | Des finitions soignées, du code à l'interface. |

## Ce que nous faisons

| Domaine | Ce que ça couvre |
| --- | --- |
| **Onboarding & souscription** | KYC / KYB, vérification documentaire, screening PPE et gel des avoirs, signature eIDAS |
| **Conformité & réglementation** | Contrôles MIFID II et DDA, flux LCB-FT / TRACFIN, préparation à DORA |
| **Patrimoine & moteurs de calcul** | Agrégation DSP2, simulateurs fiscaux / PER / assurance-vie, allocation d'actifs |
| **Architecture sécurisée** | Piste d'audit immuable, idempotence des opérations financières, chiffrement des données patrimoniales |

6 ans de fintech (Tylia), mission CGP en cours chez Astoria Finance.

## Projets

Toutes les applications vivent dans un **monorepo pnpm** (`monorepo`, privé), qui a remplacé les anciens dépôts `marketing-website`, `tools-webapp` et `curriculum-vitae`, désormais archivés.

| Application | Description | Stack |
| --- | --- | --- |
| Site vitrine | [lsr-digital-architecture.com](https://lsr-digital-architecture.com) : expertise, offres et contact | Next.js 16 (export statique) · Tailwind CSS 4 |
| LSR Tools | [Suite d'outils](https://tools.lsr-digital-architecture.com) (raccourcisseur d'URL pour commencer) en Clean Architecture / DDD | Next.js 16 full-stack · Prisma · Cloud Run |
| CV | [CV en ligne](https://cv.lsr-digital-architecture.com) avec export PDF et HTML autonome | Next.js 16 (export statique) · Tailwind CSS 4 |
| Portail | Point d'entrée vers toutes les applications | Next.js 16 (export statique) · Tailwind CSS 4 |
| Pro·vision | Échéancier fiscal et trésorerie d'une SASU à l'IS | Next.js 16 · moteur de calcul `@lsr/fiscal-fr` en TypeScript pur |
| Petite Cuillère | Guide de diversification alimentaire de bébé, de 4 mois à 3 ans | Next.js 16 (export statique) · Zod |

Les applications partagent un design system Tailwind 4 (`@lsr/design-system`) et la gestion du thème clair / sombre (`@lsr/theme`). Le site, LSR Tools et le CV suivent une même direction artistique, « Blueprint Wada » : des couleurs du _Dictionary of Color Combinations_ de Sanzō Wada, et un accent par app.

L'infrastructure est décrite à part, dans le dépôt `infrastructure` (privé) : Terraform de la plateforme GCP / Firebase / Cloud Run.

## Notre façon de construire

- **Sobriété et justesse** : pas de sur-ingénierie.
- **Clean Architecture et DDD** : le métier reste isolé des frameworks.
- **TypeScript strict**, oxlint / oxfmt, tests Vitest avec **100 % de couverture** exigée sur chaque application.
- **Monorepo pnpm** : un seul lockfile, un catalogue de versions communes, un design system partagé.
- **CI/CD GitHub Actions** avec Workload Identity Federation : aucune clé de service stockée en secret. Déploiement uniquement après le merge d'une pull request, suivi de la qualité et de la couverture sur Qlty.
- **Infrastructure as Code** : GCP, Firebase Hosting et Cloud Run gérés par Terraform.

<sub>LSR Digital Architecture SASU · Conflans-Sainte-Honorine (78) · SIREN 107 484 230</sub>
