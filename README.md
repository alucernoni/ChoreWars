# Hedge Witch Chores (ChoreWars)

A cozy chore game: you walk a hedge witch around her hovel (tap to move), Grime monsters lurk in rooms and jump out when you get close, each chore is a Grime monster, banishing it earns
ingredients for treats and potions for your familiar, who levels up and learns tricks.
The familiar never dies; skipping chores just makes the hearth dusty.

- `index.html` is the whole app (no build step). Opens in any phone browser.
- Saves to the viewer's own Claude account when run as a Claude artifact (`db` capability,
  `data/users/<id>/save`), and to `localStorage` everywhere else, so each person has separate progress.
