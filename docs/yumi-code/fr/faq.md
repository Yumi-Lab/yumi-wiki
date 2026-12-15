# FAQ

[English](../faq.md) · **Français** · [中文](../zh/faq.md)

## 1. yumi-code, est-ce Claude Code ?

Non. yumi-code est un programme indépendant, écrit en Go. Il reprend le même harnais que Claude Code et envoie les
mêmes requêtes : il marche donc avec tous les modèles, pas seulement Claude.

## 2. Quel modèle choisir ?

Tout modèle qui sait appeler des outils. La qualité du travail dépend du modèle ; yumi-code donne les mêmes outils à
tous les modèles.

## 3. Puis-je utiliser mon abonnement Claude ou ChatGPT ?

Bientôt. Aujourd'hui, yumi-code se connecte par clés d'API et aux modèles locaux.

## 4. Envoie-t-il des statistiques d'usage ?

Non.

## 5. Marche-t-il sans internet ?

Oui, avec un [modèle local](providers.md#2-quels-fournisseurs).

## 6. Où sont mes réglages de fournisseurs ?

Dans `~/.yumi/config.env`, une ligne `NOM=valeur` par réglage. L'éditeur de fournisseurs écrit là.

## 7. Puis-je l'utiliser au travail ?

L'usage non commercial est gratuit. L'usage commercial demande un abonnement Yumi actif : voir
[Licence et usage commercial](licence.md).
