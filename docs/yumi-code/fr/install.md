# Installation

[English](../install.md) · **Français** · [中文](../zh/install.md)

## 1. Installer en une ligne

Sur macOS et Linux :

--8<-- "_snippets/yumi-code-install.md"

Le script télécharge le binaire de votre plateforme dans la dernière version publiée, le vérifie avec les sommes de
contrôle de la version, et l'installe sous le nom `yumi-code`. Les plateformes prises en charge sont sur la page
[Compatibilité](compatibility.md) ; Windows est une version expérimentale, à télécharger sur la
[page des versions](https://github.com/Yumi-Lab/Yumi-code-cli/releases){ target=_blank }.

## 2. Premier lancement

```sh
cd votre-projet
yumi-code
```

yumi-code a besoin d'au moins un modèle : [ajoutez-en un](providers.md) d'abord.

## 3. Mettre à jour

Relancez la ligne d'installation : elle installe toujours la dernière version. Les mises à jour automatiques arrivent
bientôt.

## 4. Désinstaller

Supprimez le binaire `yumi-code`. Vos réglages de fournisseurs sont dans `~/.yumi/config.env`.
