# Controle de Estoque de Obras

Aplicação web para gerenciamento de materiais em canteiros de obras, desenvolvida para substituir controles manuais feitos em planilhas e pranchetas.

O sistema permite registrar entradas e saídas de materiais, acompanhar quantidades disponíveis e consultar o histórico de movimentações, oferecendo maior controle e visibilidade sobre o estoque de cada obra.

## Objetivo

Reduzir perdas, desperdícios e falhas no controle de materiais, evitando que a falta de insumos prejudique o andamento da construção.

O sistema busca centralizar as informações do almoxarifado e permitir que os responsáveis pela obra acompanhem a situação do estoque de maneira organizada.

## Funcionalidades do MVP

- **Cadastro de materiais:** registro de materiais por obra, com nome, unidade de medida, categoria e especificação técnica.
- **Controle de estoque inicial:** registro da quantidade inicial disponível de cada material.
- **Registro de recebimentos:** lançamento de entradas de materiais, com informações da nota fiscal, data e quantidades recebidas.
- **Registro de saídas:** controle de retiradas de materiais, identificando quem realizou a retirada, a quantidade e o destino do material.
- **Histórico de movimentações:** consulta dos registros de recebimentos, saídas e respectivos estornos.
- **Estornos:** correção de lançamentos com justificativa obrigatória, preservando o histórico.
- **Gerenciamento de obras e usuários:** cadastro e controle de acesso conforme o perfil de cada usuário.
- **Controle de permissões:** acesso diferenciado para administradores, engenheiros, almoxarifes e mestres de obras.

## Tecnologias utilizadas

### Front-end
- HTML5
- CSS3
- JavaScript

### Back-end
- Node.js
- Express

### Banco de dados
- PostgreSQL

### Autenticação e segurança
- Autenticação por e-mail e senha.
- JWT (JSON Web Token), previsto para o controle de sessões.
- Controle de acesso baseado em perfis e permissões.

## Estrutura do projeto

*A estrutura de diretórios será documentada conforme o desenvolvimento do projeto avançar.*

## Como executar o projeto

As instruções de instalação, configuração e execução serão adicionadas após a implementação do ambiente de desenvolvimento.

## Status do projeto

**Em desenvolvimento.**

O projeto está na fase de preparação do ambiente e implementação do back-end.

## Próximas etapas

- Preparação do ambiente Node.js.
- Configuração da conexão com PostgreSQL.
- Desenvolvimento da API REST.
- Implementação das regras de negócio.
- Desenvolvimento da interface.
- Testes e validações.

---

Projeto desenvolvido com o objetivo de aplicar conhecimentos em desenvolvimento web, modelagem de banco de dados e construção de APIs REST em um cenário real de controle de estoque.
