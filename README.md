# estoque-csharp
# 📦 Sistema de Cadastro e Controle de Estoque

Aplicação desenvolvida em **C#** utilizando **Entity Framework Core** e **SQL Server**.  
O objetivo é registrar clientes, produtos e movimentações de estoque, permitindo consultas rápidas e relatórios básicos.

---

## 🚀 Funcionalidades

- **Cadastro:** Clientes, produtos e categorias.  
- **Estoque:** Entradas, saídas e saldo atual.  
- **Relatórios:** Consultas por período, produto e movimentação.  
- **Validações:** Regras básicas de consistência (ex.: não permitir saldo negativo).  
- **Persistência:** ORM com Entity Framework e migrações versionadas.  

---

## 🛠️ Stack Tecnológica

- **Linguagem:** C#  
- **ORM:** Entity Framework Core  
- **Banco de Dados:** SQL Server  
- **Arquitetura:** Camadas (Domain, Data, Application, UI/API)  
- **Padrões:** Repository + Unit of Work, DTOs, Services  

---

## 📂 Estrutura de Pastas
src/
Estoq.Domain/
Estoq.Data/
Estoq.Application/
Estoq.Api/         (ou Estoq.Console/)
tests/
Estoq.Tests/
README.md
.gitignore

---

## ⚙️ Configuração Local

1. **Clonar o repositório**
   ```bash
   git clone https://github.com/seu-usuario/estoque-csharp.git
   cd estoque-csharp
Configurar a conexão com o banco

Edite appsettings.json (API) ou app.config (console) com sua ConnectionString:
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=SEU_SERVIDOR;Database=EstoqueDB;User Id=SEU_USUARIO;Password=SUA_SENHA;TrustServerCertificate=True;"
  }
}

Aplicar migrações

dotnet ef migrations add InitialCreate
dotnet ef database update

Executar o projeto

dotnet run

🧪 Comandos Úteis
Restaurar dependências

dotnet restore

Build

dotnet build

Testes

📈 Roadmap
Autenticação com JWT ou Identity

Relatórios avançados (CSV/PDF)

Logs estruturados e métricas

Docker Compose para subir API + DB localmente

📜 Licença
Este projeto está sob a licença MIT — uso livre com atribuição.


---

👉 Agora você só precisa salvar esse conteúdo em um arquivo chamado **`README.md`** na raiz do seu projeto e fazer o commit/push para o GitHub.  

Quer que eu te mostre o **passo a passo dos comandos Git** para subir esse README em um repositório novo?


Extra: comando rápido para criar solução .NET
Se quiser iniciar do zero com uma solução organizada:

dotnet new sln -n Estoq
dotnet new classlib -n Estoq.Domain -o src/Estoq.Domain
dotnet new classlib -n Estoq.Data -o src/Estoq.Data
dotnet new classlib -n Estoq.Application -o src/Estoq.Application
dotnet new webapi -n Estoq.Api -o src/Estoq.Api

dotnet sln Estoq.sln add src/Estoq.Domain src/Estoq.Data src/Estoq.Application src/Estoq.Api

cd src/Estoq.Api
dotnet add reference ../Estoq.Application ../Estoq.Data ../Estoq.Domain
cd ../Estoq.Data
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design

Depois, configure o DbContext, crie entidades, faça as migrações e siga o passo a passo de publicação acima.


