## Instructions :

Créez un nouveau fichier dans votre projet, nommez-le `exercices.ts`.

Observez les erreurs (les lignes rouges) directement dans VS Code.

Commentez votre code erroné (avec `//`)

## Mini-calcul (Opérations)

**But** : Voir que TypeScript vérifie aussi les opérations.

Copiez ce code dans votre fichier exercices.ts.

```typescript
const prixCafe: number = 3;
const nombreDeCafes: number = 2;

// TypeScript sait que 'number * number' donne un 'number'
const total: number = prixCafe * nombreDeCafes;

console.log(total); // Affiche 6

// ---

// Essayons avec les mauvais types
const prixCroissant: string = "1.50"; // Oups, c'est un string !
const nombreDeCroissants: number = 2;

// TypeScript nous empêche de faire une bêtise !
const totalCroissants = prixCroissant * nombreDeCroissants; // <-- ERREUR !

// Lisez l'erreur : "The '*' operator cannot be applied to types 'string' and 'number'."
// TypeScript vous dit EXACTEMENT ce qui ne va pas.
```

## À faire :

Lisez l'erreur.

Corrigez le problème en changeant le type de `prixCroissant` pour que le calcul fonctionne.