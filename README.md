# FinancasApp

Projeto desenvolvido em **C# com .NET 9** para simular a base de um **sistema de controle financeiro**, com estrutura separada em **API REST**, **camada de domínio**, **infraestrutura de dados** e **interface web com Blazor WebAssembly**.

O objetivo deste projeto é praticar organização em camadas, modelagem de entidades, mapeamento com Entity Framework Core, criação de API e estruturação de uma aplicação web integrada ao back-end.

---

## Sobre o projeto

O **FinancasApp** foi criado como projeto de estudo prático para reforçar conhecimentos em:

- C#
- .NET 9
- ASP.NET Core Web API
- Blazor WebAssembly
- Entity Framework Core
- OpenAPI
- Swagger
- Scalar
- Arquitetura em camadas

A solução foi organizada em múltiplos projetos para representar melhor a separação de responsabilidades entre domínio, API, dados e interface.

---

## Estrutura da solução

```bash
FinancasApp/
├── FinancasApp.Api
├── FinancasApp.Domain
├── FinancasApp.Infra.Data
├── FinancasApp.WEB
└── FinancasApp.sln
