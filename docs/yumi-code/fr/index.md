# yumi-code

[English](../index.md) · **Français** · [中文](../zh/index.md)

yumi-code est un agent de code IA pour le terminal. Il lit votre projet, modifie les fichiers, lance les commandes et
mène une tâche avec vous, sur le modèle de votre choix.

## 1. Ce que c'est

- **Le harnais de Claude Code, écrit en Go.** La même boucle d'agent et les mêmes outils, qui envoient au modèle les
  mêmes requêtes que Claude Code.
- **Léger.** Un seul binaire statique, rien d'autre à installer. Il tourne sur macOS, Linux et les cartes ARM 32 bits.
- **Compatible avec tout.** Anthropic, OpenAI, Z.ai, Kimi, DeepSeek, OpenRouter, les modèles locaux et tout point
  d'accès compatible OpenAI. Un fournisseur s'ajoute dans une page de votre navigateur, sans rien recompiler.

## 2. Démarrer

1. [Installez yumi-code](install.md) en une ligne.
2. [Ajoutez un modèle](providers.md) dans l'éditeur de fournisseurs.
3. Lancez `yumi-code` dans le dossier de votre projet.

## 3. Bientôt

| Fonction | État |
|---|---|
| Abonnement Claude (Pro, Max), par une passerelle locale | Bientôt |
| Abonnement ChatGPT | Bientôt |
| Conseiller : tout modèle joignable comme conseiller | Expérimental : [Ajouter un modèle](providers.md#4-conseiller) |
| Interface web et application de bureau | Bientôt |
| Mises à jour automatiques | Bientôt |

## 4. Dans cette section

- [Compatibilité](compatibility.md) : plateformes et fournisseurs.
- [Comparatif des fonctions](../reference/features.md) et [bancs de performance](../reference/benchmarks.md) face à
  Claude Code et Codex (en anglais).
- [Référence d'utilisation](../reference/usage.md) : chaque commande et chaque réglage de fournisseur (en anglais).
- [Licence et usage commercial](licence.md), et l'[agent illimité Yumi](unlimited-agent.md).
- [FAQ](faq.md).
