# Ajouter un modèle

[English](../providers.md) · **Français** · [中文](../zh/providers.md)

## 1. L'éditeur de fournisseurs

```sh
yumi-code providers
```

Cette commande ouvre une page locale dans votre navigateur, accessible depuis votre machine seulement. Ajoutez un
fournisseur avec son adresse de base et sa clé, laissez la page découvrir les modèles qu'il sert, cochez ceux que vous
voulez et testez la clé. La session `yumi-code` suivante propose les nouveaux modèles ; rien n'est recompilé.

Sur une machine distante, lancez `yumi-code providers --no-open` et faites suivre le port affiché par SSH.

## 2. Quels fournisseurs

Tous les fournisseurs de la page [Compatibilité](compatibility.md) s'ajoutent de la même façon. Les réglages que
l'éditeur écrit, fournisseur par fournisseur, sont dans la
[référence d'utilisation](../reference/usage.md#add-a-model-by-hand) (en anglais).

- **Clés d'API** : Anthropic, OpenAI, Z.ai, Kimi, DeepSeek, OpenRouter, Yumi.
- **Modèles locaux** : donnez à l'éditeur l'adresse de base de votre serveur local compatible OpenAI (Ollama,
  LM Studio, serveur llama.cpp).
- **Tout point d'accès compatible OpenAI** : son adresse de base et sa clé.
- **Abonnement Claude et abonnement ChatGPT** : bientôt.

## 3. Choisir un modèle

```sh
yumi-code models                    # vos fournisseurs et leurs modèles
yumi-code --model <provider>:<model>
```

## 4. Conseiller

Tout modèle joignable, chez n'importe quel fournisseur, peut servir de conseiller à votre session. Le conseiller est
expérimental : activez-le avec `CLAUDE_CODE_ENABLE_EXPERIMENTAL_ADVISOR_TOOL=1`, puis choisissez son modèle avec la
commande `/advisor`.
