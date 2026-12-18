# 📊 Advanced Player Tracker — statistiques Minecraft en direct

Un tableau de bord web pour ton serveur Minecraft : classements, podium, profils de joueurs, comparateur, statistiques du serveur, fil d'événements en direct, et en option un marché virtuel et un historique du chat.

Il se compose de **3 éléments**, tous gratuits pour un petit serveur :

```
┌─────────────────┐   envoie les stats   ┌──────────────────┐   lit les stats   ┌───────────────┐
│ Mod Fabric      │ ───────────────────▶ │ Base Supabase    │ ◀──────────────── │ Site web      │
│ (sur ton        │   (clé SECRÈTE)      │ (tes données,    │   (clé PUBLIQUE)  │ (hébergé sur  │
│  serveur)       │                      │  chez toi)       │                   │  Vercel)      │
└─────────────────┘                      └──────────────────┘                   └───────────────┘
```

> **Tes données restent chez toi.** Chaque serveur a sa propre base et son propre site : rien n'est partagé avec d'autres serveurs.

Temps d'installation : environ **20 minutes**, sans écrire une ligne de code.

---

## Ce qu'il te faut

- Un serveur **Minecraft Fabric 1.21.11** (Java 21) où tu peux déposer des mods et éditer des fichiers.
- Un compte gratuit sur [Supabase](https://supabase.com) (la base de données).
- Un compte gratuit sur [GitHub](https://github.com) et sur [Vercel](https://vercel.com) (l'hébergement du site).

---

## Installation

### Étape 1 — Créer la base de données (Supabase)

1. Sur [supabase.com](https://supabase.com), crée un compte puis un **New project**.
2. Donne-lui un nom, choisis une **région proche de tes joueurs**, et un mot de passe de base de données (note-le dans un gestionnaire de mots de passe, tu n'en auras normalement plus besoin).
3. Choisis le **plan Free** (voir « Quel plan Supabase choisir ? » plus bas).
4. Attends 1 à 2 minutes que le projet soit prêt.

### Étape 2 — Créer les tables

1. Dans Supabase, ouvre **SQL Editor** → **New query**.
2. Ouvre le fichier [`sql/schema.sql`](sql/schema.sql) de ce dépôt, copie **tout son contenu** et colle-le dans l'éditeur.
3. Clique **Run**. Tu dois voir « Success ». Tu peux relancer ce script sans risque, il ne supprime jamais rien.

Modules optionnels (même méthode, un fichier à la fois, **seulement si tu les veux**) :

| Fichier | À quoi ça sert |
|---|---|
| [`sql/modules/chat.sql`](sql/modules/chat.sql) | Historique du chat et des commandes. ⚠️ Lis la section [Sécurité et vie privée](#-sécurité-et-vie-privée) avant. |
| [`sql/modules/market.sql`](sql/modules/market.sql) | Marché virtuel (nécessite aussi le mod de marché). |

### Étape 3 — Récupérer les clés

Dans Supabase : **Project Settings → API Keys** (le nom exact des menus peut légèrement changer). Tu as besoin de **trois valeurs** :

| Valeur | Où la mettre | Public ? |
|---|---|---|
| **URL du projet** (`https://xxxx.supabase.co`) | le site **et** le mod | oui |
| **Clé publique** (`anon` ou `publishable`) | le **site** uniquement | oui, elle est faite pour ça |
| **Clé secrète** (`service_role` ou `secret`) | le **mod** uniquement | **🚫 JAMAIS** |

> ⚠️ **La clé secrète donne un accès total à ta base** (lire, modifier, tout effacer). Ne la mets jamais sur le site, sur GitHub, dans un message Discord ou une capture d'écran. Si elle fuit, régénère-la immédiatement dans Supabase.
> Le site refuse de se construire si tu la colles par erreur à la place de la clé publique.

### Étape 4 — Mettre le site en ligne (Vercel)

1. **Copie ce dépôt chez toi** : bouton **Fork** en haut de la page GitHub (ou « Use this template »).
2. Sur [vercel.com](https://vercel.com) : **Add New → Project**, choisis ton dépôt.
3. Avant de cliquer sur Deploy, ouvre **Environment Variables** et ajoute :

| Variable | Obligatoire | Valeur |
|---|---|---|
| `TRACKER_SUPABASE_URL` | ✅ | l'URL du projet |
| `TRACKER_SUPABASE_ANON_KEY` | ✅ | la clé **publique** |
| `TRACKER_SERVER_NAME` | recommandé | le nom de ton serveur (ex. `Mon Serveur`) |
| `TRACKER_SERVER_IP` | recommandé | l'adresse du serveur, affichée avec un bouton « copier » |
| `TRACKER_ENABLE_CHAT` | non | `true` pour activer l'onglet Chat (défaut : désactivé) |
| `TRACKER_ENABLE_MARKET` | non | `true` pour activer l'onglet Marché (défaut : désactivé) |
| `TRACKER_ENABLE_LIVE` | non | `false` pour retirer le fil en direct (défaut : activé) |
| `TRACKER_HIDDEN_STATS` | non | stats à masquer, séparées par des virgules, ex. `jumps,items_dropped` |
| `TRACKER_LINKS` | non | liens du menu, en JSON : `[{"label":"Wiki","href":"https://...","icon":"book-open"}]` |
| `TRACKER_LOGO` | non | chemin ou URL de ton logo (défaut : `assets/logo.svg`) |
| `TRACKER_REFRESH_SECONDS` | non | rafraîchissement automatique, de 10 à 600 (défaut : 30) |

4. Clique **Deploy**. Au bout d'une minute, Vercel te donne l'adresse de ton site.

> Si tu modifies une variable plus tard : **Deployments → … → Redeploy**.
>
> Tu n'utilises pas Vercel ? Modifie directement [`js/config.js`](js/config.js) à la main : même contenu, sans variables d'environnement.

**Bouton « Deploy » (pour le mainteneur du dépôt)** — remplace `OWNER/REPO` par ton dépôt :

```markdown
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FOWNER%2FREPO&env=TRACKER_SUPABASE_URL,TRACKER_SUPABASE_ANON_KEY,TRACKER_SERVER_NAME,TRACKER_SERVER_IP&envDescription=Voir%20le%20README%20pour%20ces%20valeurs)
```

### Étape 5 — Installer le mod sur ton serveur

1. Télécharge le fichier `.jar` d'**Advanced Player Tracker** (page **Releases** du [dépôt du mod](https://github.com/TornadeTornade/Advanced-Player-Tracker) ou Modrinth) et dépose-le dans le dossier `mods/` de ton serveur. Le mod est **uniquement côté serveur** : tes joueurs n'ont rien à installer. Il nécessite [Fabric API](https://modrinth.com/mod/fabric-api).
2. **Démarre le serveur une première fois**, puis arrête-le. Le fichier `config/advanced-player-tracker.json` a été créé.
3. Ouvre ce fichier et remplis **deux champs** :

```json
{
  "supabase_url": "https://xxxx.supabase.co",
  "supabase_secret_key": "ta clé SECRÈTE"
}
```

4. Redémarre le serveur et regarde la console. Tu dois voir :
   `Connected to Supabase, the tracker is active.`

Si tu vois un bloc de lignes `=====` à la place, il explique exactement quoi corriger (voir [Dépannage](#️-dépannage)).

**Autres réglages du mod** (tous optionnels) :

| Champ | Défaut | Rôle |
|---|---|---|
| `upload_interval_minutes` | `15` | fréquence d'envoi des stats (1 à 1440) |
| `track_sessions` | `true` | connexions/déconnexions, statut « en ligne », heures de pointe |
| `track_advancements` | `true` | succès débloqués |
| `disabled_stats` | `[]` | colonnes à ne **jamais** envoyer, ex. `["jumps","items_dropped"]` |
| `chat_logging.log_chat` | `false` | enregistrer les messages du chat |
| `chat_logging.log_commands` | `false` | enregistrer les commandes |
| `chat_logging.extra_ignored_commands` | `[]` | commandes à ne jamais enregistrer (s'ajoute à une liste de sécurité intégrée : `login`, `msg`, etc.) |
| `chat_logging.max_message_length` | `500` | longueur maximale conservée par message |
| `debug` | `false` | logs détaillés |

Sur un hébergeur où l'on ne peut pas éditer de fichier, les variables d'environnement `TRACKER_SUPABASE_URL` et `TRACKER_SUPABASE_SECRET_KEY` remplacent les deux champs du fichier.

### Étape 6 — Vérifier que tout marche

1. Connecte-toi à ton serveur Minecraft.
2. Ouvre ton site : tu dois apparaître dans « en ligne » en haut à droite. Les premières statistiques arrivent à la déconnexion ou au bout de l'intervalle d'envoi (15 min par défaut).
3. Si la base est vide, le site affiche un bandeau qui te le dit : c'est normal avant la première connexion.

---

## 💸 Quel plan Supabase choisir ?

**Le plan gratuit (Free) suffit pour un serveur petit ou moyen.** Le site et le mod utilisent l'API de Supabase : c'est donc la base de données officiellement supportée (les autres bases ne sont pas compatibles).

À savoir sur le plan gratuit (vérifie les chiffres actuels sur [supabase.com/pricing](https://supabase.com/pricing), ils peuvent changer) :

- **Environ 500 Mo de base de données.** Les stats seules en consomment très peu ; l'**historique du chat** est ce qui grossit le plus (voir la maintenance ci-dessous).
- **Pause après une semaine d'inactivité** : si ton serveur reste vide très longtemps, le projet se met en pause. Il se réactive en un clic depuis le dashboard, et un serveur actif n'est normalement pas concerné.
- **Pas de sauvegardes automatiques.** Si tes données comptent, exporte-les de temps en temps.
- Le plan **Pro** (payant) n'est utile que pour un très gros serveur, ou si tu veux des sauvegardes et zéro pause.

### Maintenance (une fois, 2 minutes)

Pour ne jamais dépasser la limite, active le nettoyage automatique : dans Supabase **Database → Extensions**, active **pg_cron**, puis dans le **SQL Editor** :

```sql
select cron.schedule('tracker-purge', '0 4 * * *', $$select public.purge_old_data()$$);
-- si tu as installé le module chat :
select cron.schedule('tracker-purge-chat', '10 4 * * *', $$select public.purge_old_chat()$$);
```

Par défaut, l'historique des stats est gardé 1 an, le fil live 30 jours, le chat 90 jours.

---

## 🔒 Sécurité et vie privée

- **Les statistiques sont publiques** : toute personne qui a l'adresse du site peut voir les pseudos, UUID et statistiques de tes joueurs.
- **Le chat est désactivé par défaut**, et il faut l'activer **à deux endroits** (le mod *et* le site) pour une bonne raison : masquer l'onglet ne suffit pas à protéger les messages, car la clé publique du site permet de lire la base directement. Si tu installes `chat.sql` mais veux garder les messages privés (visibles seulement dans ton dashboard Supabase), supprime la policy `public read` de la table `chat_messages`.
- **Prévenir tes joueurs** : si tu enregistres le chat ou les commandes, c'est une donnée personnelle. Informe-les (règlement, message de bienvenue). Le mod n'enregistre jamais les mots de passe ni les messages privés des commandes courantes (`/login`, `/msg`, `/tell`…), mais ne peut pas connaître les commandes de tes autres mods : ajoute-les dans `extra_ignored_commands`.
- **Ne publie jamais** `config/advanced-player-tracker.json` (il contient ta clé secrète) ni tes variables d'environnement.

---

## 🛠️ Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| Console du serveur : « Not configured » | `supabase_url` ou `supabase_secret_key` vide | Remplis le fichier `config/advanced-player-tracker.json`, redémarre |
| « Supabase refused the key » | Mauvaise clé ou clé d'un autre projet | Recopie la clé **secrète** du bon projet |
| « This key cannot write… » | Tu as collé la clé **publique** dans le mod | Utilise la clé **secrète** (`service_role` / `secret`) |
| « The tables do not exist » | `schema.sql` pas exécuté | Étape 2, puis redémarre |
| « Could not reach Supabase » | Réseau coupé, URL fausse, ou projet en pause | Vérifie l'URL ; réactive le projet depuis le dashboard |
| Le site affiche « pas encore configuré » | Variables absentes ou invalides | Étape 4, puis **Redeploy** |
| Le build Vercel échoue avec « clé SECRÈTE » | Tu as mis la clé secrète dans `TRACKER_SUPABASE_ANON_KEY` | Mets la clé **publique**, et **régénère** la secrète par précaution |
| Bandeau « les tables n'existent pas » sur le site | `schema.sql` pas exécuté (ou mauvais projet) | Étape 2 |
| Le site est vide alors que le mod est connecté | Aucun joueur ne s'est encore déconnecté | Attends l'intervalle d'envoi (15 min) ou déconnecte-toi |
| Un joueur reste « en ligne » après un crash du serveur | Session non fermée | Redémarre le serveur avec le mod : il ferme les sessions orphelines |

---

## 🎨 Personnalisation

- **Nom, logo, adresse** : variables `TRACKER_SERVER_NAME`, `TRACKER_LOGO`, `TRACKER_SERVER_IP`. Pour ton logo, dépose l'image dans le dossier `assets/` de ton dépôt et mets `assets/mon-logo.png` dans `TRACKER_LOGO`.
- **Masquer des stats** : `TRACKER_HIDDEN_STATS`. Les clés sont celles de la liste dans [`js/utils.js`](js/utils.js) (`playtime_seconds`, `player_kills`, `jumps`, …). Pour qu'une stat ne soit **jamais envoyée** à la base, utilise aussi `disabled_stats` côté mod.
- **Liens du menu** : `TRACKER_LINKS` (wiki, carte, Discord…). Les noms d'icônes disponibles sont dans [`js/icons.js`](js/icons.js).

**Limites actuelles** : l'interface du site est en **français** uniquement ; le mod fonctionne sur **Minecraft 1.21.11** uniquement.

---

## Licence

À définir par le mainteneur du dépôt.
