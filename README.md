# Jean-Claude

Un copilote pour Mac : un panneau sur le côté de l'écran qui regarde ce que tu fais, quand tu le lui demandes ou de lui-même, et te conseille avec Claude. Message à écrire, exercice de code, visio, prompt pour une IA : il comprend seul la situation.

**[Télécharger Jean-Claude](https://github.com/armand-d/jean-claude/releases/latest/download/Jean-Claude.dmg)** · macOS 14 ou plus récent · Apple Silicon et Intel

Jean-Claude est un projet indépendant, sans lien avec Anthropic. Il utilise l'API de Claude avec ta propre clé.

## Installer

1. Ouvre le .dmg et glisse Jean-Claude dans Applications. Lance-le depuis Applications, pas depuis le .dmg.
2. Au premier lancement, macOS refuse d'ouvrir l'app, parce qu'elle n'est pas encore notarisée par Apple. Va dans Réglages Système › Confidentialité et sécurité, puis clique sur **Ouvrir quand même**.
3. Suis l'écran d'accueil : crée une clé API sur [console.anthropic.com](https://console.anthropic.com/), colle-la, puis autorise l'enregistrement de l'écran et l'Accessibilité (ranger les fenêtres, lire ce que tu écris, « Insérer »).

Chaque personne utilise son propre compte Anthropic. Une analyse d'écran coûte en général 2 à 3 centimes ; quand il regarde de lui-même, chaque changement examiné coûte une fraction de centime, et un budget par jour (5 $ par défaut) plafonne la dépense.

## Mises à jour

Jean-Claude se met à jour tout seul. La nouvelle version se prépare en arrière-plan, puis une ligne en haut du panneau propose de relancer. Chaque version est signée, et l'app vérifie cette signature avant de l'installer.

Les nouveautés de chaque version sont sur la page [Releases](https://github.com/armand-d/jean-claude/releases).

## Vie privée

- Jean-Claude regarde l'écran de lui-même dès que ta clé est connectée. En pause (⏸ en haut du panneau) ou coupé dans les réglages, il ne le regarde que quand tu le demandes.
- Quand il regarde de lui-même, le texte de la fenêtre active est lu sur le Mac. Il part chez Anthropic seulement quand il y a du nouveau, et ce qui ressemble à un mot de passe ou à une clé est masqué avant l'envoi.
- Ni les captures ni le texte de l'écran ne sont enregistrés sur le disque. Ce que Jean-Claude apprend de toi reste sur le Mac, et tu peux tout voir, modifier et effacer dans Réglages › Mémoire.
- « Insérer » met une réponse dans ton champ seulement quand tu cliques : il n'envoie jamais rien, n'écrit jamais dans un champ de mot de passe et ne lit jamais ton presse-papiers.
- La clé API reste dans le trousseau du Mac.
- Pour ses mises à jour, l'app interroge GitHub avec son nom et sa version, rien d'autre.
- Pendant une visio, préviens les autres participants que Jean-Claude écoute.
