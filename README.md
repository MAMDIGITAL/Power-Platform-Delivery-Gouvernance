# pp-d365-marketplace

Marketplace Claude Code contenant le plugin **power-platform-delivery** :
methodologie de livraison et de gouvernance pour projets Dynamics 365 et
Power Platform. Contenu generique et reutilisable, sans donnee client ni
configuration de tenant.

## Contenu du plugin

Skills (declenchement automatique selon le contexte) :
- `architecture-d365` — design de solution, HLD/LLD/ADR, patterns d'integration
  Dataverse, modele de securite multi-BU.
- `gouvernance-power-platform` — environnements, DLP, ALM/pipelines, CoE,
  licences/premium, capacite.
- `copilot-studio` — conception d'agents, instructions, administration, cadrage
  de consommation.
- `livrables` — specs fonctionnelles/techniques, CR, notes de cadrage,
  documentation d'exploitation.

Commandes (`/<nom-du-plugin>:<commande>`) :
- `hld` — squelette de High Level Design.
- `adr` — Architecture Decision Record.
- `dlp-review` — checklist de revue DLP / environnements.
- `cr` — compte-rendu de reunion actionnable.

Agent (sous-agent, contexte isole) :
- `solution-architect` — revues d'architecture approfondies et multi-composants
  (audit de conception, arbitrage de pattern d'integration, modele de securite
  multi-BU, consolidation HLD/LLD/ADR). Le modele n'est pas epingle : l'agent
  herite du modele de la session.

> Le namespace des commandes est le nom du plugin. Avec le nom actuel, on tape
> `/power-platform-delivery:hld`. Pour obtenir `/pp:hld`, renommer le plugin en
> `pp` (champ `name` dans `plugins/power-platform-delivery/.claude-plugin/plugin.json`
> et entree correspondante dans `.claude-plugin/marketplace.json`).

## Tester en local

Depuis ce dossier :

```bash
# ajouter ce depot comme marketplace local
claude plugin marketplace add ./

# installer le plugin
claude plugin install power-platform-delivery@pp-d365-marketplace

# valider la structure et le manifest
claude plugin validate ./plugins/power-platform-delivery
```

Ou, sans marketplace, charger directement le plugin le temps d'une session :

```bash
claude --plugin-dir ./plugins/power-platform-delivery
```

## Partager via GitHub

Le plugin et la marketplace vivent dans le meme depot
(`MAMDIGITAL/Power-Platform-Delivery-Gouvernance`). Le `source` relatif
(`./plugins/power-platform-delivery`) est donc le bon : il reste a l'interieur du
depot connecte. Ne pas le remplacer par `git-subdir` ici — cette forme sert
uniquement si le plugin est heberge dans un depot different, et peut echouer si
elle pointe vers un depot prive.

Publier :

```bash
git init
git add .
git commit -m "Power Platform Delivery & Gouvernance - plugin v0.2.0"
git branch -M main
git remote add origin https://github.com/MAMDIGITAL/Power-Platform-Delivery-Gouvernance.git
git push -u origin main
```

Ajouter et installer depuis le depot :

```bash
claude plugin marketplace add MAMDIGITAL/Power-Platform-Delivery-Gouvernance
claude plugin install power-platform-delivery@pp-d365-marketplace
```

> Le nom apres `@` est le champ `name` de `marketplace.json` (`pp-d365-marketplace`),
> pas le nom du depot.

## Versionnage

SemVer (`MAJOR.MINOR.PATCH`) dans `plugin.json`. Incrementer MINOR a l'ajout
d'un skill ou d'une commande, PATCH pour une correction.

## Licence

MIT (a ajuster selon le choix de diffusion).
