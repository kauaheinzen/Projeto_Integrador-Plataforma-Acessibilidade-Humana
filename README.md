# Plataforma de Acessibilidade Humana

Projeto integrador do curso Técnico em Desenvolvimento de Sistemas do SENAC. A proposta é apoiar a consulta e o compartilhamento de informações sobre acessibilidade em estabelecimentos e caminhos, aproximando conteúdos de Algoritmos, Banco de Dados, Programação Orientada a Objetos e Requisitos.

> **Estado atual:** o código deste repositório é um protótipo executado no terminal. O documento de requisitos descreve uma plataforma mais ampla; funcionalidades como interface web, mapa, pesquisa com filtros e fluxos de denúncias ainda não estão integradas ao menu da aplicação.

## Funcionalidades disponíveis

- Cadastro de usuário e autenticação por e-mail e senha.

- Cadastro, listagem, busca por ID ou CNPJ, atualização e exclusão de estabelecimentos.

- Registro e consulta de avaliações de estabelecimentos, com nota, comentário opcional e cálculo da média.

- Cadastro, listagem por estabelecimento, busca, atualização e exclusão de caminhos associados a estabelecimentos.

- Persistência de dados com Entity Framework Core e MySQL.

O projeto também contém um modelo de denúncias, mas não há um fluxo de denúncias disponível no menu principal do protótipo.

## Tecnologias

- C# e .NET 10

- Entity Framework Core 10

- MySQL

## Pré-requisitos

- .NET 10 SDK

- MySQL Server em execução

- Git (opcional, para clonar o repositório)

## Como executar

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone https://github.com/kauaheinzen/Projeto_Integrador-Plataforma-Acessibilidade-Humana.git
   cd Projeto_Integrador-Plataforma-Acessibilidade-Humana
   ```

1. Crie no MySQL o banco de dados esperado pela aplicação:

   ```sql
   CREATE DATABASE PI_Acessibilidade_Urbana;
   ```

1. **Configure a conexão com o banco antes de executar.** Atualmente, os parâmetros de conexão estão definidos diretamente em `Data/AppDbContext.cs`. Ajuste-os para o seu ambiente local e não publique senhas nem outros segredos no repositório. Para uso compartilhado, recomenda-se mover a connection string para configuração local ou variável de ambiente.

1. Instale a ferramenta de linha de comando do Entity Framework Core, se ainda não estiver instalada, e aplique as migrations:

   ```bash
   dotnet tool install --global dotnet-ef --version 10.0.0
   dotnet ef database update
   ```

   Se a ferramenta já estiver instalada, atualize-a com `dotnet tool update --global dotnet-ef --version 10.0.0`.

1. Execute a aplicação:

   ```bash
   dotnet run
   ```

A aplicação apresenta as opções de cadastro, login e saída no terminal. Depois do login, os menus de estabelecimentos e caminhos ficam disponíveis.

## Estrutura do projeto

```
.
├── Data/            # Contexto do Entity Framework Core
├── Migrations/      # Migrações do banco de dados
├── Models/          # Modelos e operações de domínio
├── Program.cs       # Menus e fluxo da aplicação de console
├── FuncoesAdicionais.cs
├── Documento_Requisitos_Plataforma_Acessibilidade_Humana.pdf
└── Projeto_Integrador-Plataforma-Acessibilidade-Humana.csproj
```

## Documento de requisitos

O arquivo [`Documento_Requisitos_Plataforma_Acessibilidade_Humana.pdf`](Documento_Requisitos_Plataforma_Acessibilidade_Humana.pdf) registra a visão planejada, os atores, os requisitos funcionais e não funcionais e os fluxos esperados para a plataforma. Consulte-o para entender o escopo pretendido e diferenciar requisitos futuros das funções já disponíveis no protótipo.

## Segurança

As credenciais do MySQL não devem ser armazenadas em código versionado. Antes de compartilhar ou reutilizar o projeto, mova a connection string para uma configuração local não versionada ou para variáveis de ambiente. Se uma senha real já foi publicada, troque-a e remova o segredo do histórico conforme necessário.

Além disso, o protótipo atualmente compara e persiste a senha do usuário diretamente, sem hash. Ele não deve ser utilizado com dados pessoais reais ou exposto como serviço antes de implementar armazenamento seguro de senhas e outras proteções apropriadas.

## Licença

Este repositório inclui uma licença [CC0 1.0 Universal](LICENSE). Consulte o arquivo `LICENSE` para os termos completos.
