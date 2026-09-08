# n8n Email Assistant

Workflow [n8n](https://n8n.io/) qui lit les emails reçus dans les dernières 24 heures, en fait un résumé avec un LLM et l'envoie sur Telegram chaque matin.

Projet personnel, né de l'envie d'arrêter de parcourir ma boîte mail tous les matins.

## Ce que fait le workflow

1. **Declencheur10h** — déclenchement planifié chaque jour à 10h
2. **LireLesMails** — récupère les emails Gmail des dernières 24 heures
3. **FormatterLesMails** — met en forme expéditeurs et objets, écarte newsletters et spams
4. **YatilDesMails** — s'il n'y a rien, envoie un message court et s'arrête
5. **PrepareResume / CallGroqResume** — construit le prompt et appelle l'API Groq
6. **ExtraireResume** — extrait le texte de la réponse
7. **EnvoyerResumeTelegram** — envoie le résumé sur Telegram

## Stack

- **n8n** — orchestration du workflow
- **Gmail API** — lecture des emails, via OAuth2
- **Groq** — résumé généré par Llama 3.3 70B
- **Telegram Bot API** — notification

## Prérequis

- Une instance n8n, cloud ou auto-hébergée
- Une clé API Groq — [console.groq.com](https://console.groq.com)
- Un bot Telegram, créé via [@BotFather](https://t.me/BotFather)
- Un compte Gmail connecté à n8n en OAuth2

## Installation

**1. Importer le workflow**

Dans n8n : *Add Workflow* puis *Import from File*, et choisir `workflow/emailresume.json`.

**2. Connecter les comptes**

- Gmail : connecter le compte via OAuth2
- Telegram : renseigner le token du bot

**3. Remplacer les placeholders**

| Nœud | Placeholder | Valeur à mettre |
|---|---|---|
| `CallGroqResume` | en-tête `Authorization` | `Bearer` suivi de ta clé Groq |
| Nœuds Telegram | `TON_CHAT_ID` | ton Chat ID, obtenu via [@userinfobot](https://t.me/userinfobot) |

**4. Activer**

Basculer le bouton *Active* en haut à droite. Le workflow tourne ensuite tous les jours à 10h.

## Personnaliser

- L'heure d'envoi se change dans le nœud `Declencheur10h`
- Le ton et le format du résumé se règlent dans le prompt du nœud `PrepareResume`
- Les règles de filtrage des newsletters sont dans `FormatterLesMails`

## Sécurité

Le JSON versionné ne contient ni clé API ni identifiant personnel : les valeurs sensibles sont des placeholders. Avant de repartager un export de ce workflow, vérifier que la clé Groq et le Chat ID n'y figurent pas.
