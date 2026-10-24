# Architecture — Elyne Mobile

[English](architecture.en.md) · [Présentation](../README.md)

## Flux simplifié

Entrée voix/texte/image → orchestration sur Android → modèle local et outils autorisés → mémoire continue → réponse ou action validée.

## Composants et frontières

- L'application Android organise l'identité, le moteur de conversation, la continuité, les outils et le journal dans des composants séparés.
- Le site annonce un modèle GGUF multimodal quantifié et un runtime natif C++/NDK arm64. L'accélération NPU et les optimisations de cache sont des objectifs dépendants du matériel et de la version.
- Les permissions Android, l'accès aux messages et la mémoire chiffrée doivent être vérifiés sur chaque build distribué et appareil cible.

Ce schéma textuel décrit l'architecture du produit. Il ne remplace pas une vérification sur un build, un matériel et une configuration précis. Les [éléments de preuve](evidence.md) indiquent ce qui a été effectivement documenté.
