# Three Motors in PLC

![TIA Portal](https://img.shields.io/badge/Siemens-TIA_Portal_V17-009999?style=for-the-badge&logo=siemens)
![Project](https://img.shields.io/badge/Project-PLC_Automation-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Educational_Project-success?style=for-the-badge)

Projet Siemens TIA Portal montrant le pilotage de **trois moteurs** avec des temporisations de **mise sous tension différée** et de **mise hors tension différée**.

## Aperçu

L'objectif du projet est de mettre en œuvre une séquence logique permettant de démarrer et d'arrêter plusieurs moteurs de manière commandée, à l'aide de temporisateurs PLC.

Le projet peut être utilisé comme exemple pédagogique pour apprendre :

- l'organisation d'un programme TIA Portal ;
- la gestion de plusieurs sorties moteur ;
- l'utilisation de temporisations TON/TOF ;
- la logique de démarrage séquentiel ;
- les délais d'activation et de désactivation.

## Fonctionnement

Le nom du projet décrit une application composée des éléments suivants :

1. Départ de la séquence ;
2. Activation du premier moteur ;
3. Activation des moteurs suivants après une temporisation ;
4. Maintien de l'état actif pendant la séquence ;
5. Coupure des moteurs selon des délais configurés ;
6. Retour à l'état initial lorsque la séquence est terminée.

Les durées exactes, les adresses matérielles et les noms des variables sont disponibles directement dans le programme TIA Portal.

## Structure du projet

```text
Three Motors/
├── Three Motors.ap17
├── AdditionalFiles/
│   └── PLCM/
├── IM/
│   └── SearchIndex/
├── System/
├── Vci/
├── XRef/
└── README.md
```

| Élément | Description |
|---|---|
| `Three Motors.ap17` | Fichier principal du projet TIA Portal |
| `AdditionalFiles/` | Fichiers supplémentaires du projet |
| `IM/` | Index internes utilisés par TIA Portal |
| `System/` | Données techniques du système |
| `Vci/` | Informations internes du projet |
| `XRef/` | Bases de données pour les références croisées |

> Les dossiers autres que le fichier `.ap17` sont générés et utilisés par TIA Portal. Ils ne doivent pas être supprimés ou modifiés manuellement.

## Prérequis

- Siemens **TIA Portal V17** ou une version compatible ;
- une licence valide si la configuration matérielle ou la compilation nécessite des composants protégés ;
- éventuellement un automate PLC Siemens compatible ;
- TIA Portal installé sur Windows.

## Ouvrir le projet

1. Installer TIA Portal V17.
2. Lancer TIA Portal.
3. Sélectionner **Ouvrir un projet existant**.
4. Choisir le fichier :

   ```text
   Three Motors.ap17
   ```

5. Attendre l'ouverture complète des données du projet.
6. Vérifier la configuration matérielle avant compilation ou téléchargement.

## Utilisation

Avant toute mise en service :

1. Vérifier les types d'entrées et de sorties utilisés.
2. Vérifier les adresses matérielles.
3. Adapter les temporisations aux besoins réels.
4. Configurer les protections moteur et les contacteurs.
5. Compiler le projet.
6. Télécharger le programme uniquement sur un automate autorisé.
7. Tester d'abord à faible puissance ou en mode hors-charge.

## Compilation et téléchargement

Dans TIA Portal :

1. Sélectionner le bloc principal ou l'automate.
2. Lancer **Compiler**.
3. Corriger les avertissements et erreurs éventuels.
4. Connecter un automate compatible au PC.
5. Sélectionner **Télécharger dans l'appareil**.
6. Vérifier le matériel cible avant confirmation.

## Sécurité

Ce projet doit être utilisé uniquement dans un environnement contrôlé.

- Ne jamais relier directement la sortie PLC à un moteur ;
- utiliser les contacteurs, relais de sécurité, disjoncteurs et protections adaptées ;
- respecter les normes électriques locales ;
- prévoir un arrêt d'urgence accessible ;
- faire valider l'installation par une personne qualifiée ;
- effectuer les essais hors charge avant utilisation industrielle.

## Sauvegarde et partage

Pour partager ce projet :

- conserver tous les dossiers générés par TIA Portal ;
- éviter de copier uniquement le fichier `.ap17` ;
- fermer TIA Portal avant de déplacer ou copier le dossier ;
- utiliser une archive ZIP pour transmettre une copie complète ;
- ne pas modifier les bases `Vci.db`, `XRef.db` ou les dossiers internes à la main.

## Auteur

Projet pédagogique TIA Portal — Three Motors.
