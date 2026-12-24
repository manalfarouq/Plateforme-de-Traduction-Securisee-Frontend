# Plateforme de traduction sécurisée : frontend

Traducteur français-anglais présenté comme un vieux terminal : on écrit une phrase, la réponse s'affiche lettre par lettre.

[Voir l'interface en ligne](https://zorohack.vercel.app) · [Code du backend](https://github.com/manalfarouq/Plateforme-de-Traduction-Securisee-Backend)

L'API est hébergée à part, sur Render : si elle est arrêtée, l'interface s'affiche mais la traduction ne répond pas.

## Parcours

1. La page d'accueil ressemble à un traducteur ordinaire, puis se transforme en terminal (une animation, sans effet sur la machine).
2. On crée un compte ou on se connecte.
3. Le traducteur s'utilise avec du texte ou des commandes.

| Commande | Effet |
|---|---|
| `/swap` | inverser le sens de traduction |
| `/clear` | effacer l'écran |
| `/users` | liste des comptes, pour un admin |
| `/help` | aide |

Construit avec Next.js 16 (App Router), React 19 et TypeScript.

## Démarrage

Prérequis : Node.js 20 et le backend lancé sur le port 8000.

```bash
git clone https://github.com/manalfarouq/Plateforme-de-Traduction-Securisee-Frontend.git
cd Plateforme-de-Traduction-Securisee-Frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

Sans `.env.local`, l'interface appelle l'API en ligne.

## Structure

| Dossier | Contenu |
|---|---|
| `app/(auth)` | connexion et inscription |
| `app/(translator)/translator` | traducteur |
| `components/ui` | animations, alerte, liste des comptes |
| `hooks` | authentification, traducteur, animation d'accueil |
| `lib/apiService.ts` | appels à l'API |
| `lib/constants.ts` | textes et commandes |
| `styles` | styles du terminal et des animations |

## Limites

- Le jeton est gardé dans `localStorage`, lisible par tout script de la page.
- La protection des pages se fait dans le navigateur ; c'est l'API qui contrôle réellement les droits.
- Pas de tests automatisés.
