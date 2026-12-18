# Projet 1: Application de gestion d’une bibliothèque (console)
Une petite bibliothèque associative veut une application console simple pour gérer ses livres et emprunts. Pour répondre à leur demande, nous allons utiliser : 
- Visual Studio Code
- Le SDK .NET (c’est lui qui permet de créer et lancer des programmes C#)
- L’extension C# Dev Kit dans VS Code.
## I.Modélisation des classes 
Pour la conception de l'application,je vérifie d'abord dans VSCode  que SDK.NET est installé avec la commande `dotnet --version` sur le terminal puis j'installe le C# Dev Kit.
Après avoir terminer les vérification,je tape les commandes suivantes sur le terminal afin de créer le projet:
```
cd "C:\Users\Sokhn\OneDrive\C#"
dotnet new console -n Bibliotheque
cd Bibliotheque
code .
```
![image](https://hackmd.io/_uploads/BkrenORg7x.png)
![image](https://hackmd.io/_uploads/By7nhOAxQg.png)
![image](https://hackmd.io/_uploads/SkefRuClQe.png)

Après avoir créer notre projet,nous allons modéliser les classes avec le code suivant:
```
class Livre
{
    public int Id { get; set; }
    public string Titre { get; set; } = "";
    public string Auteur { get; set; } = "";
    public bool EstEmprunte { get; set; }
}


class Program
{
    static void Main()
    {
        
        Livre livre = new Livre
        {
            Id = 1,
            Titre = "Le Petit Prince",
            Auteur = "Antoine de Saint-Exupéry",
            EstEmprunte = false
        };

        
        Console.WriteLine($"Identifiant : {livre.Id}");
        Console.WriteLine($"Titre : {livre.Titre}");
        Console.WriteLine($"Auteur : {livre.Auteur}");
        Console.WriteLine($"Emprunté : {livre.EstEmprunte}");
    }
}
```
Explications:
 `class`est un modèle qui décrit un objet.Ici,chaque livre possède:
 - `Id` : son identifiant ;
- `Titre` : son titre ;
- `Auteur` : son auteur ;
- `EstEmprunte` : son état, true s’il est emprunté et false s’il est disponible.
Les `{ get; set; }` permettent de lire et de modifier ces propriétés.
Ensuite,j'ai mis en place la class `progam` qui est le point de départ du programme.
le modèle `Livre` permet de créer un livre.`Livre` est le modèle alorsque `livre` est un exemplaire créé à partir du modèle.

```Console.WriteLine(...)``` permet l'affichage d'un message et de passer à la ligne. Le `$` devant le texte permet d’insérer la valeur d’une propriété avec `{ }`.

![image](https://hackmd.io/_uploads/rJAcrtAeQx.png)
A près avoir compléter le début du programme,je le teste dans le terminal en tapant la commande `dotnet run`.
![image](https://hackmd.io/_uploads/r1P2EFCgXg.png)

![image](https://hackmd.io/_uploads/B1GJrFReXx.png)
![image](https://hackmd.io/_uploads/S1JtZnAlml.png)
j'ai fait la meme chose avec les classe Membre et Emprunt après avoir vérifié que le teste d'emprunte à fonctionner dans le terminal.

```Membre``` décrit une personne inscrite à la bibliothèque alorsque Emprunt relie un livre à un membre et conserve la date de l’emprunt.Le code  après Emprunt est le constructeur : il est exécuté quand on crée un emprunt avec new Emprunt(livre, membre).

## II.Implémenter l’ajout et la liste des livres
Après obtention du résultat voulu, j'augemente le nombre de livre puis j'ajoute foreach qui parcourt la liste élément par élément. À chaque tour, la variable livre désigne un livre différent.J'ai aussi ajouté Console.WriteLine() vide pour qu'il y'ait de l'espace entre chaque énumération .Après tous ses ajouts,je revérifie dans le terminal.Puis je vérifie avec dotnet run.

![image](https://hackmd.io/_uploads/ry3xcYRgXe.png)
![image](https://hackmd.io/_uploads/HkzfcFAlQx.png)
![image](https://hackmd.io/_uploads/SkgXqKRe7l.png)
![image](https://hackmd.io/_uploads/H1WycFAxXx.png)

## III.Implémenter l’emprunt et le retour d’un livre
Maitenant,j'utilise les commandes suivants:
*  `Console.ReadLine()`lit ce que la personne tape. Cette saisie est du texte `string`.
* `int.TryParse` tente de convertir le texte en entier. Si la conversion réussit, le programme entre dans le premier bloc `if` Sinon, il entre dans `else` et affiche un message d’erreur.

![image](https://hackmd.io/_uploads/BJU_0tRxmg.png)
![image](https://hackmd.io/_uploads/B1LtdLGWml.png)

```
Livre? livreChoisi = livres.Find(l => l.Id == idRecherche);
```
```Find``` recherche dans la liste,le livre dont l'identifiant correspond.Le résultat peut être null si aucun livre n'a été trouvé.De plus `´?` dans `Livre?` indique que cette absence est possible.
```
if (livreChoisi == null)
{
    Console.WriteLine("Livre introuvable.");
}
else if (livreChoisi.EstEmprunte)
{
    Console.WriteLine("Ce livre est déjà emprunté.");
}
else
{
    livreChoisi.EstEmprunte = true;
    Console.WriteLine("Livre emprunté.");
}
```
Les conditions vérifient la situation  autrement dit le programme vérifie dans l'ordre:
1. Le livre existe-t-il ?
2. Est-il déjà emprunté ?
3. Sinon,il peut être emprunté : on passe EstEmprunte à true.

On vérifie ensuite sur le terminal.

![image](https://hackmd.io/_uploads/r1luJcCeXl.png)
![image](https://hackmd.io/_uploads/HkxKJ50xXe.png)
![image](https://hackmd.io/_uploads/HkkoJcAlme.png)
![image](https://hackmd.io/_uploads/r11Ty9Rx7l.png)
![image](https://hackmd.io/_uploads/Hyh1v50g7e.png)
Pour le retournement de livre,le programme recherche le livre avec son identifiant,puis vérifie sont état:
```
if (livreRetour == null)
{
    Console.WriteLine("Livre introuvable.");
}
else if (!livreRetour.EstEmprunte)
{
    Console.WriteLine("Ce livre n'est pas emprunté.");
}
else
{
    livreRetour.EstEmprunte = false;
    emprunts.RemoveAll(e => e.Livre.Id == livreRetour.Id);
    Console.WriteLine($"Livre retourné : {livreRetour.Titre}");
}
```
Le signe ! signifie « non ». Ainsi, !livreRetour.EstEmprunte signifie « le livre n’est pas emprunté ».
Si le livre est bien emprunté, on le rend disponible (false) et on enlève de la liste l’emprunt associé à son identifiant.
![image](https://hackmd.io/_uploads/S1__DqAg7e.png)


![Capture d'écran 2026-12-15 133259](https://hackmd.io/_uploads/B1UpKnAx7g.png)
![Capture d'écran 2026-12-15 134831](https://hackmd.io/_uploads/HJDCFh0eQg.png)
![image](https://hackmd.io/_uploads/HkUzhUMZ7e.png)

Quand un livre disponible est emprunté, le programme demande le nom du membre, crée un objet Membre, puis crée et enregistre l’emprunt :
```
Membre membre = new Membre
{
    Id = emprunts.Count + 1,
    Nom = nom
};

Emprunt nouvelEmprunt = new Emprunt(livreChoisi, membre);
emprunts.Add(nouvelEmprunt);
Console.WriteLine($"{nouvelEmprunt.DateEmprunt:dd/MM/yyyy}");
```
emprunts.Count donne le nombre d’emprunts déjà enregistrés. Le nouvel emprunt est ajouté à la liste avec Add.

La date est conservée dans DateEmprunt.

![image](https://hackmd.io/_uploads/r1fuY2Cx7x.png)
![image](https://hackmd.io/_uploads/rJSo930eml.png)

## IV.Tester avec plusieurs scénarios

| Test | Saisie ou action | Résultat  |
|---|---|---|
| Emprunt réussi | Emprunter le livre `1` | Message de réussite et `EstEmprunte = True`. |
| Livre introuvable | Saisir l’identifiant `99` | Message indiquant que le livre est introuvable. |
| Saisie invalide | Saisir `abc` à la place d’un identifiant | Message demandant un nombre. |
| Livre déjà emprunté | Emprunter à nouveau un livre déjà emprunté pendant la même exécution | Message indiquant qu’il est déjà emprunté. |
| Retour réussi | Retourner un livre emprunté | Message de réussite et `EstEmprunte = False`. |
| Livre pas emprunté | Retourner le livre disponible `2` | Message : « Ce livre n’est pas emprunté. » |

### Diagramme de classes simple
```
Livre
- Id : int
- Titre : string
- Auteur : string
- EstEmprunte : bool

Membre
- Id : int
- Nom : string

Emprunt
- Livre : Livre
- Membre : Membre
- DateEmprunt : DateTime
```
