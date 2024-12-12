# Etape 1 :
Install packages dans le projet de DbContext:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore..Design
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Relational

# Etape 2 :
Install packages dans le projet qui utiliser le DbContext (généralement ça sera le projet console ou bien le projet API):
Microsoft.EntityFrameworkCore.Tools

# Etape 3 :
Mettre en place la classe context :

``` CSharp
public class SalesContext : DbContext
{
    public SalesContext()
    {
        
    }

    public SalesContext(DbContextOptions options) : base(options)
    {

    }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        if (!optionsBuilder.IsConfigured)
        {
            optionsBuilder.UseSqlServer("Integrated Security=SSPI;Persist Security Info=False;Initial Catalog=SalesDb;Data Source=LAPTOP-UR7S8C4K;Encrypt=False");
        }
    }

    public DbSet<Client> ClientDbSet { get; set; }
}
```

# Etape 4 :
Sous Outils -> Nuget Package Manager -> Package Manager Console 

# Etape 5 : 
Choisir le projet qui contient la classe context comme projet par défaut :

![image](https://github.com/user-attachments/assets/5cc91fe0-4f70-4405-90ff-68b913b2bb3b)

# Etape 6 :
Tapez la commande (le nom de la migration est en PascalCase) : Add-Migration "LeNomDelaMigration"
Une classe va être generer avec le nom "LeNomDelaMigration" qui contiendra deux méthodes Up and Down : 

![image](https://github.com/user-attachments/assets/c4974998-694b-491d-a291-dc293501d78f)

Aussi au niveau de l'exploirateure des solutions :

![image](https://github.com/user-attachments/assets/48b743ab-d525-4ab9-a6ad-15ad501498a6)

Etape 7 :

Tapez la commande : Update-Database

Puis vous examinez les changements au niveau de la base de données.



