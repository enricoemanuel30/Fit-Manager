# FitManager

**Plataforma SaaS para gestão de academias, criação de treinos e acompanhamento da evolução dos alunos.**

## Sobre o projeto

O FitManager é uma plataforma desenvolvida para facilitar a administração de academias e conectar gestores, professores e alunos em um único ambiente digital.

A proposta é oferecer ferramentas para gerenciamento administrativo, organização de treinamentos e acompanhamento do desempenho dos alunos.

## Objetivos

- Gerenciar academias e alunos.
- Cadastrar professores e funcionários.
- Criar e gerenciar fichas de treino.
- Acompanhar a evolução dos alunos.
- Controlar frequência e mensalidades.

## Funcionalidades previstas

### Gestão
- Cadastro e gerenciamento de academias.
- Controle de alunos, professores e funcionários.
- Gerenciamento de mensalidades e frequência.

### Treinamento
- Criação e gerenciamento de fichas de treino.
- Acompanhamento da evolução dos alunos.
- Histórico de atividades e desempenho.

## Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Java 21 | Backend |
| Spring Boot | Desenvolvimento da API |
| React | Interface Web |
| TypeScript | Tipagem e desenvolvimento frontend |
| React Native | Aplicativo Mobile |
| PostgreSQL | Banco de dados |
| Docker | Containerização |

## Estrutura do projeto

```text
Fit-Manager/
├── backend/
├── frontend/
├── database/
├── docs/
│   ├── architecture/
│   └── requirements/
├── tests/
├── .gitignore
└── README.md
```

## Estratégia de branches

O projeto utiliza uma estratégia baseada em Git Flow simplificado.

- `main`: versão estável do projeto.
- `develop`: integração das funcionalidades em desenvolvimento.
- `feature/*`: desenvolvimento de novas funcionalidades.
- `fix/*`: correções de problemas.
- `hotfix/*`: correções urgentes na versão estável.

Novas funcionalidades devem partir da branch `develop` e retornar por meio de Pull Requests.

## Status do projeto

**Em desenvolvimento.**

O projeto encontra-se na fase inicial de estruturação e configuração da arquitetura.