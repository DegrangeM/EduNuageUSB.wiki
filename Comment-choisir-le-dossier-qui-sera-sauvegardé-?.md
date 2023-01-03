EduNuageUSB va sauvegarder le dossier parent.

Ainsi, si vous placez le dossier `EduNuageUSB` à la racine de votre clef USB, le logiciel sauvegardera l'intégralité de votre clef USB.

Si mettez le dossier `EduNuageUSB` dans un dossier Cours, alors seul le dossier Cours sera sauvegardé.

### Exemple n°1

Le dossier du logiciel du logiciel est placé à la racine

Le logiciel sauvegardera l'intégralité de la clef USB

```diff
+ ├── Administratif
+ ├── Cours
+ │   ├── Première
+ │   ├── Seconde
+ │   │   ├── Chapitre_1.pdf
+ │   │   └── Chapitre_2.pdf
+ │   └── Terminale
+ ├── EduNuageUSB
+ │   ├── EduNuageUSB.exe
+ │   └── ...
+ ├── Programme
+ ├── Programmes
+ └── Plan_de_classe_vierge.pdf
```

### Exemple n°2

Le dossier du logiciel du logiciel est placé dans le dossier Cours.

Le logiciel sauvegardera uniquement le contenu du dossier Cours

```diff
- ├── Administratif
+ ├── Cours
+ │   ├── EduNuageUSB
+ │   │   ├── EduNuageUSB.exe
+ │   │   └── ...
+ │   ├── Première
+ │   ├── Seconde
+ │   │   ├── Chapitre_1.pdf
+ │   │   └── Chapitre_2.pdf
+ │   └── Terminale
- ├── Programme
- ├── Programmes
- └── Plan_de_classe_vierge.pdf
```

```diff
# ├── Administratif
+ ├── Cours
+ │   ├── EduNuageUSB
+ │   │   ├── EduNuageUSB.exe
+ │   │   └── ...
+ │   ├── Première
+ │   ├── Seconde
+ │   │   ├── Chapitre_1.pdf
+ │   │   └── Chapitre_2.pdf
+ │   └── Terminale
# ├── Programme
# ├── Programmes
# └── Plan_de_classe_vierge.pdf
```

<!-- 
https://www.text-tree-generator.com/

=Administratif
=Cours
== Première
== Seconde
=== Chapitre_1.pdf
=== Chapitre_2.pdf
== Terminale
=EduNuageUSB
== EduNuageUSB.exe
== ...
= Programme
= Programmes
= Plan_de_classe_vierge.pdf

-->