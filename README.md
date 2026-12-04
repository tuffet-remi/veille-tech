# Ma veille technologique

Sources suivies : Blog du Modérateur, Developpez.com, CERT-FR, The Hacker News, JavaScript Weekly.

---

## 2026-12-04 - Les 10 erreurs de l'IA en développement web
**Source :** [Top 10 things AI gets wrong in web development, Philip Walton (Chrome for Developers)](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev) (repéré dans [JavaScript Weekly #811](https://javascriptweekly.com/issues/811))
**Thème :** Tendances / Sécurité / Accessibilité
**Sujet :** L'équipe Chrome teste régulièrement les agents de code IA. Sans aide, ils ne réussissent qu'environ 50 % des vérifications de bonnes pratiques et moins de la moitié des contrôles de sécurité. Avec Modern Web Guidance, un ensemble de règles que Google intègre aux agents, le taux monte à environ 90 %. L'article liste les dix domaines les plus problématiques : gestion du focus au clavier, animations, formulaires, mode sombre, performance, protection contre le XSS ou encore passkeys. Dans chaque cas l'IA reprend des techniques dépassées au lieu des fonctionnalités modernes du navigateur.
**Ce que j'en retiens :** Même les modèles les plus récents ne suivent pas les bonnes pratiques de façon fiable. Le code généré par l'IA doit être relu et vérifié comme n'importe quel code, surtout en sécurité et en accessibilité. Les outils progressent, mais la responsabilité reste celle du développeur.
**Lien avec mes projets :** J'ai utilisé l'IA comme tuteur sur mon projet météo, et j'ai déjà dû la corriger sur un code météo de la norme OMM. Deux points de l'article concernent directement mon projet. Les animations devraient respecter `prefers-reduced-motion` : c'est une amélioration déjà notée dans mon README. Et j'utilise des unités `vh`, que l'article déconseille au profit de `dvh` et `svh` sur mobile ; sur un écran fixe de transport, le problème ne se pose pas. Pour le XSS `textContent` évite d'insérer du HTML donc je n'ai pas besoin de nettoyer les données.

---

## 2026-12-03 - npm audit ne voit pas toutes les dépendances
**Source :** [Your Tools Are Hiding npm Audits From You, Zach Leatherman](https://www.zachleat.com/web/npm-audit-report) (repéré dans [JavaScript Weekly #813](https://javascriptweekly.com/issues/813))
**Thème :** Sécurité / Tests
**Sujet :** `npm audit` vérifie si les dépendances d'un projet contiennent des failles connues. L'auteur montre qu'une application Next.js toute neuve peut afficher zéro vulnérabilité alors que certaines dépendances ne sont pas inspectées. Ce sont les dépendances « vendorisées » : leur code est copié directement dans un paquet au lieu d'être déclaré comme dépendance et l'outil ne les voit pas.
**Ce que j'en retiens :** Un résultat « zéro vulnérabilité » ne veut pas dire « aucun risque ». C'est un principe du test : l'absence de défaut détecté ne prouve pas l'absence de défaut comme je l'ai appris dans le test logiciel. Il faut savoir ce qu'un outil vérifie et surtout ce qu'il ne vérifie pas.
**Lien avec mes projets :** Mon projet météo n'a aucune dépendance npm, donc `npm audit` n'a rien à analyser. Pourtant il dépend de Lottie, chargé depuis un CDN que l'outil ne peut pas voir. C'est le même angle mort et ça confirme l'intérêt de deux améliorations notées dans mon README : l'attribut `integrity` (SRI) pour vérifier le fichier chargé ou une copie locale de Lottie.

## 2026-11-28 – Six failles de sécurité corrigées dans Git
**Source :** [GitHub Blog](https://github.blog/open-source/git/git-security-vulnerabilities-announced-7)
**Recoupé avec :** [The Hacker News](https://thehackernews.com/2026/11/git-patches-flaw-that-lets-malicious.html)
**Thème :** Sécurité / Outils de développement
**Sujet :** six failles corrigées dans Git dont une permettant d'exécuter du code malveillant au clonage d'un dépôt piégé.
**Ce que j'en retiens :** même les outils de base du développeur doivent être mis à jour régulièrement, et il faut se méfier des dépôts dont on ne connaît pas l'origine.
**Action réalisée :** j'avais Git 2.56.0 vulnérable. J'ai mis à jour vers la version corrigée.
**Lien avec mes projets :** j'utilise Git et GitHub Actions sur tous mes projets.

---

## 2026-11-27 – L'accessibilité dans les projets open source
**Source :** [GitHub Blog](https://github.blog/open-source/maintainers/the-best-things-in-open-source-are-built-together)
**Thème :** Accessibilité / Open source
**Sujet :** GitHub présente un cadre pour rendre les projets open source accessibles construit avec des personnes concernées par le handicap autour d'un fichier ACCESSIBILITY.md.
**Ce que j'en retiens :** l'accessibilité doit être pensée et documentée dès le début d'un projet en précisant aussi ses limites et la manière de signaler un problème.
**Action réalisée :** j'ai ajouté un fichier ACCESSIBILITY.md à mon projet météo qui documente mes choix d'accessibilité (contraste, grandes polices, textes alternatifs, messages d'erreur clairs), leurs limites connues et la manière de signaler un problème. J'ai aussi vérifié le contraste de mes couleurs avec le Contrast Checker de WebAIM. <<<<Lien vers le fichier accessibility>>>>
**Lien avec mes projets :** mon écran météo utilise des textes alternatifs, un fort contraste et de grandes polices. Je pourrais ajouter un fichier ACCESSIBILITY.md pour documenter ces choix.

---

## 2026-11-26 - Attaque sur npm
**Source :** [TanStack](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)
**Thème :** Sécurité
**Sujet :** Compromission de paquets npm de TanStack via GitHub Actions (post-mortem, mai 2026)
**Ce que j'en retiens :** Se méfier des workflows qui exécutent du code venu de l'extérieur et surveiller soi-même ce qui est publié, au lieu de l'apprendre par d'autres.
**Lien avec mes projets :** j'utilise GitHub Actions et une bibliothèque chargée depuis un CDN, deux points à sécuriser.

---

## 2026-11-18 - La faille Java4Shell
**Source :** [The Hacker News](https://thehackernews.com/2026/11/cisa-urges-immediate-patching-of.html)
**Recoupé avec :** Bleeping Computer
**Thème :** Sécurité
**Sujet :** une faille dans le décodeur Base64 de Java qui touchait Jira, Confluence et Jenkins.
**Ce que j'en retiens :** l'importance de connaître ses dépendances, de les mettre à jour et la recommandation de valider les données reçues.
**Lien avec mes projets :** J'utilise Jira dans mon projet de tests logiciel.

---

## AAAA-MM-JJ - Titre du sujet
**Source :** [Nom de la source](lien)
**Thème :** JavaScript / Sécurité / Tests / Tendances
**Sujet :** Lorem ipsum dolor sit amet, consectetur adipiscing elit.
**Ce que j'en retiens :** Mauris tempor euismod ipsum ut tincidunt.
**Lien avec mes projets :** In auctor, massa vel vestibulum facilisis, turpis urna lobortis ante, at ultricies turpis ex vitae tellus.
