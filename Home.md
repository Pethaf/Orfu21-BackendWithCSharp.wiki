# Vecka 1 
## Records 
Kompakt sätt att deklarera klasser. 
Value semantics istället för reference semantics (värden istället för referenser) 
Records => objekten blir imutable (positional records) 
Kan kopiera och ändra värden i Record till en ny variabel efter deklaration med nyckelordet "with". 
record skapar klasser med speciell syntax. 
```csharp 
{
var person1 = new Person("Linus", 35) 
record Person(string Name, int Age); 
class 
}

## Returnera mer än ett värde från en metod? 

```csharp 
{
var valueOfString = GetAString() 
string GetAString() 
{
   return "Hej";
}
}

