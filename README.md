# LAB-12-Bypass-de-la-D-tection-de-Root-Android-avec-Medusa

<img width="948" height="437" alt="image" src="https://github.com/user-attachments/assets/938181ae-73d0-4768-9535-8621b652ac4e" />

## Étape 1 — Préparer l’environnement Android et Frida

### 1. Installer Frida côté PC:

<img width="877" height="302" alt="image" src="https://github.com/user-attachments/assets/864a0576-4b66-4376-8170-67dbb71c8b15" />

### 2.Installer ADB et vérifier l’appareil:

<img width="146" height="62" alt="image" src="https://github.com/user-attachments/assets/b0e901d3-95c1-4dc4-9743-8728b330c490" />

### 3.Démarrer frida-server sur l’appareil

<img width="268" height="43" alt="image" src="https://github.com/user-attachments/assets/25f8af9b-1e49-4f3f-9372-206a40e217ca" />

<img width="407" height="32" alt="image" src="https://github.com/user-attachments/assets/5f48661b-826d-44a8-966a-cfe24a455d81" />

<img width="397" height="19" alt="image" src="https://github.com/user-attachments/assets/8ee12f68-551b-4709-bb5a-75abf75ffa2d" />

<img width="382" height="479" alt="image" src="https://github.com/user-attachments/assets/17232ae0-e785-40c9-87bf-5224e86fffb9" />


## Étape 2 — Installer Medusa (outil d’instrumentation)

1. Cloner le bon repo

<img width="469" height="136" alt="image" src="https://github.com/user-attachments/assets/c912af53-115c-49e1-85bd-32a8e00b2940" />

2.Installer les dépendances

<img width="948" height="437" alt="image" src="https://github.com/user-attachments/assets/66abf804-75b6-4113-9d98-c5e5960bdad6" />

<img width="547" height="40" alt="image" src="https://github.com/user-attachments/assets/6678f77e-94b1-4862-ab62-fa55dab017eb" />

<img width="461" height="275" alt="image" src="https://github.com/user-attachments/assets/673a3056-104f-4a3b-95cd-9fd5d8a2cd4b" />

## Étape 3 — Lancer l’app avec Medusa et activer le module de bypass root

<img width="455" height="479" alt="image" src="https://github.com/user-attachments/assets/41233714-e0be-4f4b-b688-5c8ed150012b" />

## Étape 4 — Validation du bypass

- Sans Medusa
  
L’application est lancée normalement via ADB.

<img width="440" height="358" alt="image" src="https://github.com/user-attachments/assets/83c69b84-5903-4f3e-b3ce-a87ea8fbd69f" />

Elle s’ouvre sans problème dans l’émulateur et aucun message de type “Root detected” n’est affiché.

- Avec Medusa
  
L’application est analysée avec Medusa, un outil basé sur des scripts et des 

hooks. L’application est bien détectée via des commandes internes comme : load, 

run, hook, search, memops.

## Etape 5 - Problèmes courants avec Medusa et solutions

<img width="935" height="185" alt="image" src="https://github.com/user-attachments/assets/315680dd-b50a-4a86-9e92-c177015964e8" />

- Connexion à l’appareil échoue
  
Vérifier que adb devices affiche bien l’émulateur

S’assurer que frida-server est bien en cours d’exécution

Aligner les versions de Frida (PC et serveur)
