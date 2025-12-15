# Skypay Technical Test 1 - Banking Service

Solution pour le test technique "Banking Service".

## Description
Implémentation en Java d'un compte bancaire simple avec :
- Dépôts et retraits d'argent
- Gestion des erreurs (montants invalides, solde insuffisant)
- Affichage du relevé de transactions (dans l'ordre chronologique inverse : plus récente en haut)

## Fonctionnalités respectées
- Interface `AccountService` non modifiée
- Utilisation d'`ArrayList` pour stocker les transactions (comme demandé)
- Gestion des exceptions pour les inputs invalides
- Utilisation de `int` pour les montants
- Format d'affichage du relevé conforme à l'exemple (Date || Amount || Balance)

## Fichiers
- `Account.java` : contient l'interface `AccountService`, la classe `Account` et la gestion des transactions
