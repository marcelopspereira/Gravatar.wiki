## How to use

#### Add Package
```
dotnet add package MPS.Gravatar
```

#### Code
```csharp
using Gravatar;

pubic class MyClass
{
   public void MyMethod(string email)
   {
       var gravatar = email.ToGravatar();
   }
}

```