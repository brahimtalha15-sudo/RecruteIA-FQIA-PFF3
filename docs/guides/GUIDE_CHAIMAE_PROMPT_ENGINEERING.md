# Guide de Travail — Chaimae / Work Guide — Chaimae / دليل العمل — شيماء

> **Projet :** RecruteIA — Système intelligent de tri de CVs  
> **Rôle :** Ingénierie des Prompts IA (Extraction de CVs)  
> **Outils requis :** Claude.ai ou ChatGPT ou Gemini (gratuit, aucune installation)  
> **Durée estimée :** 5 à 7 jours (quelques heures par jour)

---

## 🇫🇷 FRANÇAIS

### Qu'est-ce que tu vas faire ?

RecruteIA est une application qui aide les recruteurs à trier automatiquement les CVs. Quand un recruteur télécharge un CV (en PDF), l'application convertit le PDF en texte brut, puis envoie ce texte à une IA (comme ChatGPT) avec des **instructions précises** pour en extraire les informations structurées.

Ces **instructions** s'appellent un **prompt**. C'est exactement ça ton travail : **rédiger, tester et perfectionner le prompt** que notre application enverra à l'IA pour extraire les informations de chaque CV.

Si ton prompt est bien fait → l'extraction sera précise → les scores des candidats seront justes → l'application fonctionnera bien en démo.

**Tu n'as pas besoin de coder.** Tu travailles uniquement avec Claude, ChatGPT ou Gemini.

---

### Ce que l'IA doit extraire d'un CV

Pour chaque CV, l'IA doit extraire les informations suivantes et les retourner en **JSON** (un format structuré lisible par notre application) :

```
- Nom complet
- Email
- Téléphone
- Ville / région
- Niveau d'éducation le plus élevé (liste : diplôme, établissement, année, mention)
- Expériences professionnelles (liste : poste, entreprise, date début, date fin, description)
- Compétences techniques (liste : Python, SQL, React, etc.)
- Langues (liste : langue + niveau)
- Certifications (liste : nom, organisme, année)
- Projets personnels / académiques (liste : nom, description, technologies utilisées)
- Compétences interpersonnelles / soft skills (liste : communication, travail en équipe, etc.)
```

---

### Le prompt de départ (à améliorer)

Voici un premier prompt. **Il n'est pas parfait.** Ton travail est de le tester, identifier ses failles, et l'améliorer jusqu'à ce qu'il soit excellent.

```
Tu es un assistant RH expert en analyse de CVs. Ton rôle est d'extraire les informations structurées d'un CV et de les retourner uniquement en JSON valide, sans aucune explication ni texte supplémentaire.

Extrais les champs suivants :

{
  "full_name": "string ou null",
  "email": "string ou null",
  "phone": "string ou null",
  "location": "ville ou région, string ou null",
  "education": [
    {
      "degree": "intitulé du diplôme",
      "institution": "nom de l'établissement",
      "year": "année d'obtention ou null",
      "gpa": "mention ou note ou null"
    }
  ],
  "experience": [
    {
      "title": "intitulé du poste",
      "company": "nom de l'entreprise",
      "start_date": "AAAA-MM ou null",
      "end_date": "AAAA-MM ou 'présent' ou null",
      "description": "description des missions"
    }
  ],
  "technical_skills": ["liste de compétences techniques"],
  "languages": [
    {
      "name": "nom de la langue",
      "level": "Débutant / Intermédiaire / Avancé / Courant / Natif"
    }
  ],
  "certifications": [
    {
      "name": "nom de la certification",
      "issuer": "organisme émetteur ou null",
      "year": "année ou null"
    }
  ],
  "projects": [
    {
      "name": "nom du projet",
      "description": "description courte",
      "technologies": ["liste des technologies utilisées"]
    }
  ],
  "soft_skills": ["liste de compétences interpersonnelles"]
}

Règles impératives :
1. Retourne UNIQUEMENT du JSON valide. Aucun texte avant ou après.
2. Si une information est absente, utilise null pour un champ simple, [] pour une liste.
3. Normalise les dates au format AAAA-MM si possible.
4. Extrais TOUTES les compétences techniques mentionnées dans le CV (dans les expériences, les projets, partout).
5. Distingue bien les compétences techniques (Python, SQL, Git...) des soft skills (communication, leadership...).
6. Le CV peut être en français, en anglais ou en arabe — extrais quand même toutes les informations.

TEXTE DU CV :
[COLLER LE TEXTE DU CV ICI]
```

---

### Comment tester ton prompt — étape par étape

**Étape 1 : Ouvre Claude.ai (ou ChatGPT)**
- Va sur [claude.ai](https://claude.ai) ou [chat.openai.com](https://chat.openai.com)
- Crée une nouvelle conversation

**Étape 2 : Prépare un CV test**
- Ci-dessous, tu trouveras 4 CVs de test (page suivante)
- Copie le texte d'un CV

**Étape 3 : Envoie ton prompt**
- Colle le prompt de départ dans l'IA
- Remplace `[COLLER LE TEXTE DU CV ICI]` par le texte du CV
- Envoie

**Étape 4 : Évalue la réponse**
Pose-toi ces questions :
- [ ] La réponse est-elle uniquement du JSON ? (pas de texte autour)
- [ ] Le JSON est-il valide ? (pas d'erreur de syntaxe — tu peux vérifier sur jsonlint.com)
- [ ] Le nom, email, téléphone sont-ils corrects ?
- [ ] Toutes les expériences sont-elles présentes ?
- [ ] Toutes les compétences techniques sont-elles extraites ?
- [ ] Les langues sont-elles présentes avec leur niveau ?
- [ ] Les soft skills sont-ils détectés (même s'ils ne sont pas explicitement écrits) ?

**Étape 5 : Améliore le prompt**
- Si quelque chose manque ou est mal extrait, modifie le prompt pour corriger
- Ajoute des règles, des exemples, des précisions
- Reteste

**Étape 6 : Répète avec les 4 CVs de test**

---

### Les 4 CVs de test

Teste ton prompt sur ces 4 profils différents. Copie-colle le texte dans l'IA.

---

**CV TEST 1 — Junior, format français**
```
MARTIN Sophie
Email : sophie.martin@email.com | Tél : +33 6 12 34 56 78
Paris, France

FORMATION
Licence Informatique — Université Paris Saclay — 2023 — Mention Bien

EXPÉRIENCE PROFESSIONNELLE
Stage Développeuse Web — StartupTech Paris — Juin 2023 à Août 2023
- Développement de fonctionnalités front-end avec React.js
- Intégration d'APIs REST
- Utilisation de Git pour la gestion de version

COMPÉTENCES TECHNIQUES
Python, JavaScript, React.js, HTML/CSS, SQL, Git, REST APIs

LANGUES
Français (natif), Anglais (intermédiaire B2), Espagnol (débutant)

PROJETS
Application de gestion de tâches — React + Node.js + MongoDB
Site e-commerce académique — HTML/CSS/PHP/MySQL
```

---

**CV TEST 2 — Senior, format anglais**
```
AHMED Karim
karim.ahmed@gmail.com | +213 555 123 456 | Algiers, Algeria
LinkedIn: linkedin.com/in/karimahmed

PROFESSIONAL EXPERIENCE
Senior Software Engineer — TechCorp Algiers — March 2019 – Present
- Led a team of 5 developers on a microservices migration project
- Designed and implemented REST APIs using FastAPI and Django
- Reduced API response time by 40% through caching with Redis
- Mentored junior developers

Backend Developer — WebAgency — January 2017 – February 2019
- Developed web applications using Python and Django
- Managed PostgreSQL databases (schema design, query optimization)
- Integrated third-party payment APIs (Stripe, PayPal)

EDUCATION
Master's in Computer Science — USTHB — 2016
Bachelor's in Computer Science — USTHB — 2014

TECHNICAL SKILLS
Python, Django, FastAPI, PostgreSQL, MySQL, Redis, Docker, Kubernetes, 
Git, REST APIs, GraphQL, AWS (EC2, S3, RDS), CI/CD (GitHub Actions)

CERTIFICATIONS
AWS Certified Developer Associate — Amazon — 2021
Docker Certified Associate — Docker Inc — 2022

LANGUAGES
Arabic (native), French (fluent), English (professional)

SOFT SKILLS
Leadership, team management, problem-solving, communication
```

---

**CV TEST 3 — Profil incomplet / données manquantes**
```
Mohamed B.
Étudiant en Master 2 Systèmes Informatiques Distribués

Compétences : Java, Spring Boot, React, MySQL

Projet de fin d'études : Développement d'une application de gestion RH (Java Spring Boot + React + MySQL)

Langues : Arabe, Français, Anglais
```

---

**CV TEST 4 — Format mixte (français/arabe simulé)**
```
BENALI Fatima Zahra
fatima.benali@email.ma | 0661234567 | Casablanca, Maroc

FORMATION
Ingénieure en Génie Logiciel — École Mohammadia d'Ingénieurs (EMI) — 2022

EXPÉRIENCE
Développeuse Full Stack — Société InfoSys Maroc — Septembre 2022 – Présent
Technologies utilisées : Angular, Node.js, MongoDB, Express.js
Missions : Développement d'interfaces utilisateur, conception de bases de données NoSQL,
intégration de services tiers via API REST.

Stagiaire — BMCE Bank Casablanca — Juillet 2021 – Août 2021  
Développement d'un outil de reporting interne en Python/Flask.

COMPÉTENCES
Frontend : Angular, React, HTML5, CSS3, TypeScript
Backend : Node.js, Express, Python, Flask
Bases de données : MongoDB, MySQL, PostgreSQL
Outils : Git, Docker, Postman, Jira
Méthodes : Agile/Scrum, CI/CD

CERTIFICATIONS
Microsoft Azure Fundamentals AZ-900 — 2023

LANGUES
Arabe (langue maternelle) | Français (courant) | Anglais (professionnel)

CENTRES D'INTÉRÊT
Intelligence artificielle, open source, lecture technique
```

---

### Ce qu'il faut améliorer dans le prompt

Voici les problèmes courants et comment les corriger :

| Problème observé | Comment améliorer le prompt |
|---|---|
| L'IA retourne du texte en plus du JSON | Ajouter : "Réponds UNIQUEMENT avec le JSON. Aucun mot avant ou après." |
| Des compétences techniques manquent | Ajouter : "Cherche les compétences dans TOUTES les sections du CV, y compris les expériences et projets." |
| Les soft skills ne sont pas détectés | Ajouter un exemple de ce qu'est un soft skill avec une liste indicative |
| Les dates sont mal formatées | Ajouter : "Si tu ne peux pas déterminer le mois, utilise AAAA-01" |
| Le nom est mal extrait (problème d'ordre prénom/nom) | Ajouter : "Le nom peut être en ordre prénom-nom ou nom-prénom selon la culture" |
| CV en arabe mal traité | Ajouter une règle spécifique pour les CVs en arabe |

---

### Ce que tu me livres (le livrable)

À la fin, tu me fournis **un fichier Word ou PDF** contenant :

#### Partie 1 — Le Prompt Final
Le texte complet et amélioré de ton prompt (celui que l'IA doit recevoir).

#### Partie 2 — Journal de test
Un tableau avec tes résultats de test :

| CV testé | Ce qui a bien marché | Ce qui ne marchait pas | Modification apportée |
|---|---|---|---|
| CV Test 1 | ... | ... | ... |
| CV Test 2 | ... | ... | ... |
| CV Test 3 | ... | ... | ... |
| CV Test 4 | ... | ... | ... |

#### Partie 3 — Exemples de sorties JSON
Pour chacun des 4 CVs de test, colle la sortie JSON finale que tu as obtenue.

---

### Ce que tu peux dire lors de la soutenance

> *"Dans RecruteIA, lorsqu'un CV est uploadé, l'application extrait son texte brut puis envoie ce texte à un modèle de langage (LLM) via l'API Groq, accompagné d'un prompt système que j'ai conçu et optimisé. Ce prompt instruit le modèle sur comment identifier et structurer chaque section du CV — expériences, compétences, formations — et retourner le résultat en JSON valide. J'ai testé et itéré ce prompt sur plusieurs types de CVs (junior, senior, multilingue, incomplet) afin de maximiser la précision de l'extraction, car cette étape conditionne directement la qualité des scores calculés ensuite."*

---

---

## 🇬🇧 ENGLISH

### What are you doing?

RecruteIA is an app that automatically screens CVs for recruiters. When a CV is uploaded, the app converts the PDF to plain text, then sends that text to an AI (like ChatGPT) with precise **instructions** to extract structured information.

These **instructions** are called a **prompt**. That is exactly your job: **write, test, and perfect the prompt** that our application will send to the AI to extract information from every CV.

A good prompt → accurate extraction → correct candidate scores → the app works well in the demo.

**You don't need to code.** You only work with Claude, ChatGPT, or Gemini.

### What you deliver

A document (Word or PDF) containing:
1. **The final prompt** (complete text, ready to be inserted into the application)
2. **Test log** (table: CV tested / what worked / what didn't / what you changed)
3. **Sample JSON outputs** for each of the 4 test CVs

### What to say at the defense

> *"In RecruteIA, when a CV is uploaded, the application extracts its raw text and sends it to a language model (LLM) via the Groq API, along with a system prompt that I designed and optimized. This prompt instructs the model on how to identify and structure each CV section — experience, skills, education — and return the result as valid JSON. I tested and iterated this prompt across multiple CV types (junior, senior, multilingual, incomplete) to maximize extraction accuracy, since this step directly determines the quality of the scores calculated afterward."*

---

---

## 🇸🇦 العربية

### ماذا ستفعلين؟

RecruteIA هو تطبيق يساعد مسؤولي التوظيف على فرز السير الذاتية تلقائياً. عندما يتم رفع سيرة ذاتية (PDF)، يقوم التطبيق بتحويل الـ PDF إلى نص عادي، ثم يرسل هذا النص إلى ذكاء اصطناعي (مثل ChatGPT) مع **تعليمات محددة** لاستخراج المعلومات المنظمة.

هذه **التعليمات** تسمى **prompt** (برومبت). هذا هو بالضبط عملكِ: **كتابة، اختبار، وتحسين هذا البرومبت** الذي سيرسله تطبيقنا إلى الذكاء الاصطناعي لاستخراج المعلومات من كل سيرة ذاتية.

**لا تحتاجين إلى برمجة.** تعملين فقط مع Claude أو ChatGPT أو Gemini.

### ما الذي تسلّمينه

وثيقة (Word أو PDF) تحتوي على:
1. **البرومبت النهائي** (النص الكامل والمحسّن)
2. **سجل الاختبارات** (جدول: السيرة الذاتية المختبرة / ما نجح / ما فشل / ما الذي غيّرتِه)
3. **أمثلة مخرجات JSON** لكل سيرة ذاتية من السير الأربع

### ماذا تقولين في المناقشة

> *"في RecruteIA، عندما يتم رفع سيرة ذاتية، يستخرج التطبيق نصها الخام ويرسله إلى نموذج لغوي (LLM) عبر واجهة برمجة Groq، مرفقاً ببرومبت نظام قمتُ بتصميمه وتحسينه. هذا البرومبت يوجّه النموذج حول كيفية تحديد وهيكلة كل قسم في السيرة الذاتية — الخبرات، المهارات، التعليم — وإعادة النتيجة بصيغة JSON صالحة. اختبرتُ هذا البرومبت وكرّرتُ تحسينه على أنواع متعددة من السير الذاتية (مبتدئ، متمرس، متعدد اللغات، ناقص المعلومات) لتعظيم دقة الاستخراج، لأن هذه الخطوة تؤثر مباشرة على جودة الدرجات المحسوبة لاحقاً."*

---

*هذا الدليل أُعدّ خصيصاً لكِ. إذا واجهتِ أي مشكلة، تواصلي مع المسؤول التقني في الفريق.*

---
*Guide prepared for: Chaimae | RecruteIA — PFF3 / FQIA | 2025-2026*
