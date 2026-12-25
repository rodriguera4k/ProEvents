# 📅 ProEvents

![Angular](https://img.shields.io/badge/Angular-12-DD0031?logo=angular&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-5.0-512BD4?logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

Aplicação full stack para consulta de eventos, com API REST em **ASP.NET Core** e front-end em **Angular**. É um projeto de estudo, ainda em construção.

## 🛠️ Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Back-end | C#, ASP.NET Core 5, Entity Framework Core 5, Swagger |
| Front-end | Angular 12, TypeScript, RxJS, Bootstrap 4, ngx-bootstrap, Font Awesome |
| Banco de dados | SQLite |

## ✅ O que já funciona

- Listagem de eventos e busca por id na API, com dados do SQLite
- Banco versionado com migrations do Entity Framework
- Tela em Angular que consome a API e lista o local de cada evento
- Documentação da API com Swagger

## 🚧 Próximos passos

- Implementar criação, edição e exclusão de eventos (as rotas existem, mas ainda não gravam no banco)
- Desenvolver a tela de palestrantes
- Configurar as rotas do front-end

## 📁 Estrutura

```text
ProEvents/
├── Back/src/ProEventos.API/   # API REST
│   ├── Controllers/           # Endpoints
│   ├── Data/                  # DataContext e migrations
│   └── Models/                # Entidade Evento
└── Front/ProEvents-App/       # Aplicação Angular
    └── src/app/
        ├── eventos/
        └── palestrantes/
```

## ▶️ Como executar

### Back-end

Requer o [SDK do .NET 5](https://dotnet.microsoft.com/download/dotnet/5.0) (versão 5.0.408, definida no `global.json`).

```bash
cd Back/src/ProEventos.API
dotnet run
```

A API sobe em `https://localhost:5001`, e o Swagger fica em `https://localhost:5001/swagger`.

Se o navegador recusar o certificado local, execute `dotnet dev-certs https --trust`.

### Front-end

Com a API em execução, abra outro terminal:

```bash
cd Front/ProEvents-App
npm install --legacy-peer-deps
npm start
```

A aplicação abre em `http://localhost:4200`.

> O `--legacy-peer-deps` é necessário porque o `ngx-bootstrap` 11 pede uma versão mais nova do Angular.
>
> No Node.js 17 ou superior, defina `NODE_OPTIONS=--openssl-legacy-provider` antes do `npm start`.

## 🔗 Endpoints

| Método | Rota | Situação |
| --- | --- | --- |
| `GET` | `/api/eventos` | Lista todos os eventos |
| `GET` | `/api/eventos/{id}` | Busca um evento por id |
| `POST` | `/api/eventos` | Em construção |
| `PUT` | `/api/eventos/{id}` | Em construção |
| `DELETE` | `/api/eventos/{id}` | Em construção |

## 👨‍💻 Autor

**Rodrigo Granzotto** · [GitHub](https://github.com/rodriguera4k) · [LinkedIn](https://www.linkedin.com/in/rodrigo-granzotto-0a6abb216/)
