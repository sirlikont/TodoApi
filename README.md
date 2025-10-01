# TodoApi

See on harjutusülesanne, mis on tehtud **Programmeermine I** aine raames.  
Ülesanne on pärit Microsoft Learn juhendist:  
[Get started with ASP.NET Core Web API](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-8.0&tabs=visual-studio)

## Tehnoloogia
- ASP.NET Core 8.0 (LTS)
- Entity Framework Core (InMemory Database)
- Swagger / OpenAPI dokumentatsioon

## Funktsionaalsus
- **GET** /api/TodoItems – tagastab kõik todo kirjed
- **GET** /api/TodoItems/{id} – tagastab ühe todo kirje
- **POST** /api/TodoItems – lisab uue todo
- **PUT** /api/TodoItems/{id} – uuendab olemasolevat todo
- **DELETE** /api/TodoItems/{id} – kustutab todo

Projektis on kasutatud **DTO mustrit**, et vältida ülepostitamist ja peita `Secret` väli vastustes.

## Käivitamine
1. Ava projekt Visual Studio’s või Visual Studio Code’s.
2. Käivita rakendus (`dotnet run` või **F5**).
3. Ava brauseris:  
   - Swagger UI: [http://localhost:5077/swagger](http://localhost:5077/swagger)  
   - API otse: [http://localhost:5077/api/TodoItems](http://localhost:5077/api/TodoItems)

## Märkused
- Kasutatakse **in-memory** andmebaasi – rakenduse taaskäivitamisel kõik andmed kaovad.
