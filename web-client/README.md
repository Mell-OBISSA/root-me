# Web - Client

Cette catégorie apprend à analyser et contourner le code qui s'exécute dans le navigateur (HTML, JavaScript). Le fil rouge : **tout ce qui tourne côté client est visible et modifiable par l'utilisateur**, donc rien de sensible ne doit y être décidé.

Les manips se font avec les **outils de développement du navigateur** (touche F12) : l'onglet **Console** pour exécuter du JavaScript, l'onglet **Sources** (ou Débogueur) pour lire les fichiers, et l'affichage du code source (Ctrl+U). Pour chaque challenge : le piège, les commandes utilisées, la leçon. Les mots de passe sont masqués.

## Javascript - Authentification

**Le piège.** Une page de connexion qui vérifie login et mot de passe en JavaScript, côté navigateur. Le bouton appelle une fonction `Login()` définie dans un fichier externe `login.js`.

**Comment je l'ai fait.** Dans la Console (F12), on lit le fichier chargé par la page :

```js
fetch('login.js').then(r => r.text()).then(console.log);
```

Le code affiché compare le pseudo et le mot de passe à deux valeurs écrites en clair (masquées ici). On a donc directement les identifiants.

Variante sans console : onglet **Sources** des outils de dev, ouvrir `login.js` et le lire.

**La leçon.** Une authentification ne doit jamais se faire côté client : le JavaScript est téléchargé par le navigateur, donc lisible. La vérification du mot de passe se fait côté serveur.

## Javascript - Source

**Le piège.** La page demande le mot de passe avec une boîte `prompt()` et le compare en JavaScript. La boîte se relance en boucle, ce qui bloque la page et empêche d'utiliser la console normalement.

**Comment je l'ai fait.** On lit le code **sans exécuter la page**. Le plus simple : afficher le code source brut avec **Ctrl+U** (ou `view-source:` devant l'URL). Le mot de passe apparaît dans le script.

Autre méthode, en récupérant le HTML depuis une autre page du même domaine (le `fetch` télécharge le texte sans exécuter les scripts) :

```js
fetch('http://challenge01.root-me.org/web-client/ch1/')
  .then(r => r.text())
  .then(html => {
    const scripts = [...html.matchAll(/<script[^>]*>([\s\S]*?)<\/script>/gi)].map(m => m[1]);
    console.log(scripts.join('\n'));
  });
```

Le mot de passe est codé en dur dans le script affiché (masqué ici).

**La leçon.** Mettre un secret dans le code d'une page, même derrière un `prompt()`, ne le protège pas : il suffit de lire la source. Un secret n'a rien à faire dans du code envoyé au navigateur.

## HTML - boutons désactivés

**Le piège.** Un formulaire d'accès dont le champ et le bouton portent l'attribut `disabled`. La page affiche "fermé temporairement" et le bouton n'est pas cliquable.

**Comment je l'ai fait.** Dans la Console, on retire l'attribut `disabled` de tous les éléments, puis on envoie le formulaire :

```js
document.querySelectorAll('[disabled]').forEach(e => e.removeAttribute('disabled'));
document.querySelector('form').submit();
```

Variante à la main : outils de dev (F12) > onglet **Éléments**, clic droit sur l'input > "Modifier en tant que HTML", et supprimer le mot `disabled`.

Le serveur traite alors le formulaire et renvoie le mot de passe de validation (masqué ici).

**La leçon.** L'attribut `disabled` est purement cosmétique, côté client : il n'empêche rien côté serveur. Une restriction doit être vérifiée par le serveur, jamais seulement masquée dans l'interface.

## Javascript - Authentification 2

**Le piège.** Même idée que le premier challenge, une connexion vérifiée en JavaScript côté navigateur, mais cette fois les identifiants ne sont pas rangés dans deux variables séparées. Le code garde une seule chaîne de la forme `login:motdepasse` et la découpe au moment de la vérification, pour que ce soit moins évident à repérer.

**Comment je l'ai fait.** On lit le fichier externe dans la Console, comme pour le premier :

```js
fetch('login.js').then(r => r.text()).then(console.log);
```

Le code contient une chaîne unique (masquée ici) qu'il coupe sur le caractère `:` :

```js
var TheLists = "LOGIN:MOTDEPASSE";   // valeur reelle masquee
var TheSplit = TheLists.split(":");
var TheUsername = TheSplit[0];        // partie avant le :
var ThePassword = TheSplit[1];        // partie apres le :
```

Le login est la partie avant le `:`, le mot de passe la partie après. Il suffit de refaire le même découpage pour retrouver les deux valeurs. On peut le faire exécuter directement dans la console :

```js
"LOGIN:MOTDEPASSE".split(":");   // ["LOGIN", "MOTDEPASSE"]
```

**La leçon.** Couper une chaîne en deux ou répartir le secret sur plusieurs variables ne protège rien. Le navigateur a tout le code sous les yeux, il suffit de suivre la même logique que lui. C'est de l'obscurcissement, pas de la sécurité.

## Javascript - Obfuscation 1

**Le piège.** Le mot de passe n'est plus écrit en clair dans le code. La page demande le mot de passe avec un `prompt()`, puis le compare à une chaîne stockée sous forme encodée (encodage URL, les caractères remplacés par des `%XX`). Le but est de rendre le secret illisible au premier coup d'œil.

**Comment je l'ai fait.** Je lis la source de la page comme pour les autres (fetch same-origin ou Ctrl+U). Le code contient une variable chiffrée et compare l'entrée à `unescape(pass)` :

```js
var pass = "%63%70%61...";      // chaine encodee, valeur reelle masquee
if (input == unescape(pass)) { ... }
```

`escape()` encode une chaîne en `%XX`, `unescape()` fait l'opération inverse. Le mot de passe est donc simplement `unescape(pass)`. Il suffit de rejouer ce décodage dans la console :

```js
unescape("%63%70%61...");   // rend le mot de passe en clair
```

**La leçon.** L'obfuscation (ici un simple encodage URL) ralentit la lecture mais ne protège rien : le navigateur doit pouvoir décoder le secret pour l'utiliser, donc j'ai accès à la même fonction de décodage. Encoder n'est pas chiffrer. Un vrai secret reste côté serveur.

## Javascript - Obfuscation 2

**Le piège.** Même principe que le précédent, mais l'encodage est empilé sur plusieurs couches pour décourager. Le mot de passe est encodé une première fois, le résultat est lui-même encodé, et le tout est reconstruit avec `String.fromCharCode` (qui transforme une liste de codes ASCII en texte). À la lecture, on ne voit qu'une suite de `%XX` imbriqués.

**Comment je l'ai fait.** Je lis la source et je repère la variable :

```js
var pass = unescape("unescape%28%22String.fromCharCode%2528104%252C68...%2529%22%29");
```

Il suffit de dérouler les couches une par une, dans l'ordre inverse de l'encodage, en rejouant chaque fonction dans la console :

```js
// couche 1 : premier unescape
var a = unescape("unescape%28%22String.fromCharCode...%22%29");
// donne le texte : unescape("String.fromCharCode%28104%2C68%2C...%29")

// couche 2 : deuxieme unescape
var b = unescape("String.fromCharCode%28104%2C68%2C...%29");
// donne : String.fromCharCode(104,68,117,102,...)

// couche 3 : fromCharCode transforme les codes ASCII en texte
String.fromCharCode(104,68,117,102,...);   // rend le mot de passe (masque ici)
```

**La leçon.** Empiler les encodages ne change rien au fond : chaque couche est réversible avec une fonction standard du navigateur. On déroule dans l'ordre inverse et on retombe sur le secret. Plus il y a de couches, plus c'est long à lire, mais ce n'est toujours pas de la sécurité.
