# Guide de Travail — Mohamed / Work Guide — Mohamed / دليل العمل — محمد

> **Projet :** RecruteIA — Système intelligent de tri de CVs  
> **Rôle :** Conception et justification de l'algorithme de scoring  
> **Outils requis :** Claude.ai ou ChatGPT ou Gemini (gratuit, aucune installation)  
> **Durée estimée :** 5 à 7 jours (quelques heures par jour)

---

## 🇫🇷 FRANÇAIS

### Qu'est-ce que tu vas faire ?

RecruteIA est une application qui aide les recruteurs à trier automatiquement les CVs. Après avoir extrait les informations d'un CV, l'application calcule un **score** pour chaque candidat afin de les **classer du meilleur au moins bon**.

Ce score est calculé à partir de **plusieurs critères**, et chaque critère a un **poids** (une importance en pourcentage). Par exemple, si les compétences techniques comptent pour 30%, ça veut dire qu'elles représentent 30% du score total.

**Ton rôle :** Faire des recherches sur comment les vrais systèmes de tri de CVs fonctionnent, **justifier scientifiquement les poids que nous utilisons**, et si nécessaire **proposer des modifications** avec des arguments solides. Tu produis également les **exemples de calcul** qu'on utilisera dans la démonstration.

**Tu n'as pas besoin de coder.** Tu travailles uniquement avec Claude, ChatGPT ou Gemini.

---

### Comment fonctionne le scoring dans RecruteIA

#### Les 7 critères et leurs poids actuels

| Critère | Poids | Ce que ça mesure |
|---|---|---|
| 🔧 Compétences techniques | **30%** | Combien de compétences requises le candidat possède |
| 💼 Expérience professionnelle | **25%** | Années d'expérience vs ce que le poste demande |
| 🎓 Niveau d'éducation | **20%** | Diplôme du candidat vs niveau requis |
| 🌍 Langues | **10%** | Langues requises que le candidat maîtrise |
| 📜 Certifications | **5%** | Certifications professionnelles pertinentes |
| 📍 Localisation | **5%** | Proximité géographique avec le poste |
| 🤝 Soft skills | **5%** | Compétences interpersonnelles (communication, leadership…) |
| **TOTAL** | **100%** | |

#### La règle des compétences critiques (penalty)

Certaines compétences peuvent être marquées comme **"critiques"** (absolument indispensables) par le recruteur.

**Règle :** Pour chaque compétence critique manquante chez le candidat, le score total est multiplié par **0.6** (réduit de 40%).

- 0 compétence critique manquante → score × 1.0 (aucune réduction)
- 1 compétence critique manquante → score × 0.6 (−40%)
- 2 compétences critiques manquantes → score × 0.6 × 0.6 = × 0.36 (−64%)
- 3 compétences critiques manquantes → score × 0.6 × 0.6 × 0.6 = × 0.216 (−78%)

#### Le tableau de notation des niveaux d'éducation

| Diplôme | Score |
|---|---|
| Doctorat / PhD | 1.00 |
| Master / Bac+5 | 0.90 |
| Diplôme d'Ingénieur / Bac+5 | 0.90 |
| Licence / Bachelor / Bac+3 | 0.70 |
| BTS / DUT / Bac+2 | 0.50 |
| Baccalauréat / Terminale | 0.30 |
| Autre / Non précisé | 0.10 |

---

### Tes tâches — étape par étape

---

#### Tâche 1 : Comprendre les systèmes ATS réels (2–3 heures)

**ATS** = Applicant Tracking System = système de gestion des candidatures. C'est le type d'application que nous construisons.

**Ce que tu fais :**
Va sur Claude.ai ou ChatGPT et pose ces questions (une par une, dans des conversations séparées) :

**Prompt 1 :**
```
Je construis un système de scoring de CVs (ATS) pour un projet académique. 
Explique-moi comment les grands systèmes ATS comme LinkedIn Recruiter, Workday, 
Taleo ou Greenhouse évaluent et classent les candidats. 
Quels critères utilisent-ils ? Quels poids accordent-ils à chacun ?
Donne-moi des informations basées sur la littérature RH et des études publiées.
```

**Prompt 2 :**
```
Dans le recrutement en informatique / tech, quels sont les critères les plus importants 
pour évaluer un CV selon les recruteurs professionnels ? 
Cite des sources ou études si possible (LinkedIn Talent Insights, études RH, rapports).
```

**Prompt 3 :**
```
Comment les algorithmes de matching de candidats fonctionnent-ils dans les systèmes 
de recrutement modernes ? Parle-moi du rôle des compétences techniques, 
de l'expérience, du diplôme, des langues et de la localisation dans le scoring.
```

**Ce que tu notes :**
- Les critères mentionnés
- Les ordres de priorité évoqués (ce qui est le plus important selon les sources)
- Tout chiffre ou pourcentage mentionné
- Les noms d'études ou rapports cités

---

#### Tâche 2 : Justifier chaque poids (3–4 heures)

Pour chacun des 7 critères, tu dois rédiger **1 paragraphe de justification** qui explique pourquoi ce poids est approprié. Utilise tes recherches de la Tâche 1.

**Exemple de justification bien rédigée :**

> *Compétences techniques (30%) : Les compétences techniques constituent le critère le plus déterminant dans le recrutement IT, car elles conditionnent directement la capacité du candidat à exécuter les tâches du poste. D'après le rapport LinkedIn Talent Trends 2023, 87% des recruteurs tech classent les compétences techniques comme priorité numéro 1 dans l'évaluation des CVs. Un poids de 30% reflète cette réalité tout en laissant de la place aux autres critères complémentaires.*

Rédige une justification similaire pour :
- [ ] Expériences professionnelles (25%)
- [ ] Niveau d'éducation (20%)
- [ ] Langues (10%)
- [ ] Certifications (5%)
- [ ] Localisation (5%)
- [ ] Soft skills (5%)

**Astuce :** Tu peux demander à l'IA de t'aider à rédiger, mais assure-toi de comprendre ce que tu écris car le jury te posera des questions.

---

#### Tâche 3 : Valider ou proposer des modifications (1–2 heures)

Après tes recherches, pose-toi cette question : **Les poids actuels semblent-ils cohérents avec ce que tu as trouvé dans la littérature ?**

Si tu penses qu'un poids devrait être différent (ex: les compétences techniques méritent 35% selon tes sources), **c'est très bien de le proposer** — mais tu dois argumenter clairement.

**Format de proposition :**
```
Critère : [nom]
Poids actuel : [X%]
Poids proposé : [Y%]
Justification : [2-3 phrases avec source ou argument logique]
```

---

#### Tâche 4 : Justifier la règle des compétences critiques (1 heure)

La règle "chaque compétence critique manquante × 0.6" est une décision de conception importante. Tu dois :
1. Expliquer pourquoi il est logique de pénaliser fortement un candidat qui manque une compétence indispensable
2. Justifier la valeur 0.6 (pourquoi 40% de réduction et pas 50% ou 20% ?)

**Aide-toi de l'IA :**
```
Dans un système de scoring de CVs, si un recruteur marque une compétence comme 
"obligatoire/critique" et que le candidat ne la possède pas, comment devrait-on 
pénaliser son score ? 
Quelle logique mathématique serait la plus juste : une pénalité fixe, 
une multiplication, une disqualification totale ? Justifie.
```

---

#### Tâche 5 : Valider le tableau des niveaux d'éducation (1 heure)

Le tableau de scoring des diplômes est le suivant (revoir ci-dessus). Tu dois :
1. Vérifier si ces valeurs sont cohérentes avec les standards du marché du travail algérien/maghrébin
2. Justifier pourquoi un Ingénieur et un Master ont le même score (0.90)
3. Justifier l'écart entre Licence (0.70) et Bac+2 (0.50)
4. Proposer des modifications si nécessaire avec justification

---

#### Tâche 6 : Produire 2 exemples complets de calcul de score (2 heures)

Tu dois créer 2 scénarios réalistes montrant comment le score serait calculé. Ces exemples seront utilisés dans la démonstration et dans le rapport.

**Format d'exemple :**

---
**Offre d'emploi :** Développeur Backend Python — 3 ans d'expérience minimum  
**Compétences requises :** Python (critique), Django (critique), PostgreSQL, Docker, REST APIs  
**Niveau requis :** Bac+3 minimum  
**Langues requises :** Français (obligatoire), Anglais (souhaité)  
**Localisation :** Alger

**Candidat :** Karim Benali — Master Informatique USTHB 2022 — 4 ans d'expérience  
**Compétences :** Python ✅, Django ✅, PostgreSQL ✅, Docker ❌, REST APIs ✅  
**Langues :** Arabe (natif), Français (courant) ✅, Anglais (intermédiaire) ✅  
**Localisation :** Alger ✅

| Critère | Poids | Score brut | Contribution |
|---|---|---|---|
| Compétences techniques | 30% | 4/5 = 0.80 | 0.80 × 0.30 = **0.240** |
| Expérience | 25% | 4 ans / 3 demandés = 1.0 (plafonné) | 1.0 × 0.25 = **0.250** |
| Éducation | 20% | Master = 0.90 | 0.90 × 0.20 = **0.180** |
| Langues | 10% | 2/2 langues = 1.0 | 1.0 × 0.10 = **0.100** |
| Certifications | 5% | 0 certification = 0.0 | 0.0 × 0.05 = **0.000** |
| Localisation | 5% | Même ville = 1.0 | 1.0 × 0.05 = **0.050** |
| Soft skills | 5% | Non évalué = 0.0 | 0.0 × 0.05 = **0.000** |
| **Score de base** | | | **= 0.820 (82%)** |
| Compétences critiques manquantes | — | Docker ❌ (non critique) | aucune pénalité |
| **Score final** | | | **= 0.820 (82%)** |

---

Tu dois créer **2 exemples** similaires. Le 2ème exemple doit inclure **au moins une compétence critique manquante** pour illustrer la pénalité.

---

### Ce que tu me livres (le livrable)

Un fichier Word ou PDF contenant :

**Partie 1 — Résultats de recherche**
- Résumé de ce que tu as trouvé sur les systèmes ATS réels (sources citées si possible)

**Partie 2 — Tableau des poids final**
- Le tableau des 7 critères avec tes propositions (modifier ou confirmer) et une justification par critère

**Partie 3 — Justification des règles spéciales**
- Justification de la pénalité compétences critiques (×0.6)
- Justification du tableau de scoring des diplômes

**Partie 4 — Exemples de calcul**
- 2 scénarios complets (offre + candidat + tableau de calcul + score final)

---

### Ce que tu peux dire lors de la soutenance

> *"Dans RecruteIA, après l'extraction des informations du CV, l'application calcule un score de pertinence pour chaque candidat. Cet algorithme de scoring évalue 7 critères pondérés : les compétences techniques (30%), l'expérience professionnelle (25%), le niveau d'éducation (20%), les langues (10%), les certifications (5%), la localisation (5%) et les soft skills (5%). J'ai conçu et justifié ces poids à partir d'une analyse de la littérature RH et des pratiques des systèmes ATS professionnels comme LinkedIn Recruiter et Workday. J'ai également défini la règle de pénalisation des compétences critiques — une réduction de 40% du score pour chaque compétence indispensable manquante — afin de refléter les critères éliminatoires réels du recrutement."*

---

---

## 🇬🇧 ENGLISH

### What are you doing?

RecruteIA calculates a **score** for each candidate to rank them. The score is based on **7 weighted criteria**. Your job is to research how real ATS systems work, **justify our scoring weights** using HR literature, and produce **complete calculation examples** for the demo.

**You don't need to code.** You only work with Claude, ChatGPT, or Gemini.

### The 7 criteria and their weights

| Criterion | Weight | What it measures |
|---|---|---|
| Technical Skills | 30% | Skills match |
| Work Experience | 25% | Years of experience |
| Education | 20% | Degree level match |
| Languages | 10% | Language requirements |
| Certifications | 5% | Professional certifications |
| Location | 5% | Geographic proximity |
| Soft Skills | 5% | Interpersonal skills |

### What you deliver

A document (Word or PDF) containing:
1. **Research summary** — what you found about real ATS scoring systems
2. **Final weights table** — confirmed or updated weights with 1-paragraph justification each
3. **Special rules justification** — critical skills penalty (×0.6) + education scoring table
4. **2 complete scoring examples** — job offer + candidate profile + calculation table + final score

### What to say at the defense

> *"In RecruteIA, after extracting CV data, the application calculates a relevance score for each candidate based on 7 weighted criteria: technical skills (30%), work experience (25%), education (20%), languages (10%), certifications (5%), location (5%), and soft skills (5%). I designed and justified these weights through research into HR literature and professional ATS systems like LinkedIn Recruiter and Workday. I also defined the critical skills penalty rule — a 40% score reduction per missing mandatory skill — to reflect real-world eliminatory criteria in recruitment."*

---

---

## 🇸🇦 العربية

### ماذا ستفعل؟

يقوم RecruteIA بحساب **درجة** لكل مرشح لتصنيفه. تُحسب هذه الدرجة بناءً على **7 معايير موزونة**. مهمتك هي البحث عن كيفية عمل أنظمة ATS الحقيقية، **تبرير أوزان التقييم** التي نستخدمها استناداً إلى أدبيات الموارد البشرية، وإنتاج **أمثلة حسابية كاملة** للعرض التوضيحي.

**لا تحتاج إلى برمجة.** تعمل فقط مع Claude أو ChatGPT أو Gemini.

### المعايير السبعة وأوزانها

| المعيار | الوزن | ما يقيسه |
|---|---|---|
| المهارات التقنية | 30% | تطابق المهارات المطلوبة |
| الخبرة المهنية | 25% | سنوات الخبرة مقابل المطلوب |
| المستوى التعليمي | 20% | مطابقة المؤهل الدراسي |
| اللغات | 10% | اللغات المطلوبة التي يتقنها المرشح |
| الشهادات المهنية | 5% | الشهادات الاحترافية ذات الصلة |
| الموقع الجغرافي | 5% | القرب الجغرافي من مكان العمل |
| المهارات الشخصية | 5% | مهارات التواصل والقيادة وغيرها |

### ما الذي تسلّمه

وثيقة (Word أو PDF) تحتوي على:
1. **ملخص بحثي** — ما وجدته حول أنظمة التقييم الحقيقية
2. **جدول الأوزان النهائي** — الأوزان المؤكدة أو المعدّلة مع فقرة تبرير لكل معيار
3. **تبرير القواعد الخاصة** — عقوبة المهارات الحرجة (×0.6) + جدول تقييم المستويات التعليمية
4. **مثالان كاملان للحساب** — عرض وظيفي + ملف مرشح + جدول الحساب + الدرجة النهائية

### ماذا تقول في المناقشة

> *"في RecruteIA، بعد استخراج بيانات السيرة الذاتية، يحسب التطبيق درجة ملاءمة لكل مرشح بناءً على 7 معايير موزونة: المهارات التقنية (30%)، الخبرة المهنية (25%)، المستوى التعليمي (20%)، اللغات (10%)، الشهادات (5%)، الموقع الجغرافي (5%)، والمهارات الشخصية (5%). قمتُ بتصميم هذه الأوزان وتبريرها من خلال البحث في أدبيات الموارد البشرية وأنظمة ATS الاحترافية. كما حدّدتُ قاعدة عقوبة المهارات الحرجة — خفض بنسبة 40% من الدرجة لكل مهارة إلزامية مفقودة — لتعكس معايير الإقصاء الفعلية في عمليات التوظيف."*

---

*هذا الدليل أُعدّ خصيصاً لك. إذا واجهتَ أي مشكلة، تواصل مع المسؤول التقني في الفريق.*

---
*Guide prepared for: Mohamed | RecruteIA — PFF3 / FQIA | 2025-2026*
