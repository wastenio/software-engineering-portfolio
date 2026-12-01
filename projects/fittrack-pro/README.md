# FitTrack Pro

### Plataforma multiplataforma de gestão de treinamento

**Estudo de caso de engenharia de software**

[Português](README.md) | [English](README.en.md)

`React Native` `Expo` `TypeScript` `Supabase` `PostgreSQL`

**Status:** MVP funcional em desenvolvimento contínuo.

**Participação:** Idealizador e desenvolvedor principal.

**Propriedade:** Projeto próprio — código-fonte privado.

## 1. Visão geral

O FitTrack Pro é um projeto independente de software voltado à gestão de treinamentos físicos e ao acompanhamento da evolução de alunos.

Idealizado e desenvolvido principalmente por Wastênio da Silva Rocha, o projeto combina engenharia de software e conhecimento do domínio de treinamento físico para oferecer uma solução integrada de planejamento, organização e acompanhamento de treinos.

A aplicação utiliza uma base de código compartilhada entre web e mobile, contemplando Android e iOS.

## 2. Contexto e problema

A gestão de treinamentos envolve atividades como elaboração de fichas, planejamento semanal, acompanhamento de sessões e registro da evolução dos alunos.

A utilização de ferramentas distintas para essas atividades pode dificultar a organização das informações e o acompanhamento individualizado.

O FitTrack Pro foi idealizado para centralizar esses processos em uma plataforma digital, buscando melhorar a organização, a consistência dos registros e a experiência dos usuários.

## 3. Objetivos da solução

- Centralizar a gestão de alunos e programas de treinamento.
- Organizar fichas e planejamento semanal.
- Registrar sessões e evolução dos treinamentos.
- Representar diferentes metodologias de treinamento.
- Oferecer interfaces adaptadas a diferentes dispositivos.
- Estruturar mecanismos de autenticação e controle de acesso.
- Facilitar a manutenção e a evolução tecnológica da aplicação.

## 4. Minha atuação

Como idealizador e desenvolvedor principal, minha atuação está relacionada à concepção do produto e à evolução de sua solução tecnológica.

O escopo técnico do projeto contempla:

- Desenvolvimento Full Stack e mobile.
- Modelagem de domínio e regras de negócio.
- Desenvolvimento de interfaces responsivas.
- Integração com serviços de backend.
- Modelagem de banco de dados relacional.
- Organização da arquitetura da aplicação.
- Autenticação e controle de acesso.
- Documentação técnica.
- Preparação para distribuição multiplataforma.

O projeto representa uma iniciativa própria de aplicação prática dos conhecimentos de engenharia de software na resolução de problemas de um domínio específico.

## 5. Principais funcionalidades

| Módulo | Descrição |
|---|---|
| Gestão de alunos | Organização do acompanhamento individual. |
| Programas de treinamento | Estruturação de objetivos e planejamento. |
| Fichas de treino | Organização de exercícios, séries, repetições e cargas. |
| Métodos de treinamento | Modelagem de exercícios simples, conjugados e drop sets. |
| Sessões | Registro e acompanhamento dos treinamentos. |
| Agenda | Organização das atividades planejadas. |
| Evolução física | Acompanhamento de indicadores de progresso. |
| Biblioteca de exercícios | Estrutura para demonstrações de movimentos. |
| Notificações | Comunicação e acompanhamento de atividades. |

## 6. Stack tecnológica

| Tecnologia | Aplicação |
|---|---|
| React Native | Desenvolvimento multiplataforma. |
| Expo | Ambiente de desenvolvimento e preparação para distribuição. |
| React | Construção de interfaces. |
| TypeScript | Tipagem estática e modelagem de domínio. |
| Supabase | Integração com serviços de backend. |
| PostgreSQL | Persistência de dados relacionais. |
| Supabase Auth | Autenticação. |
| Supabase Storage | Gerenciamento de arquivos. |
| Edge Functions | Processamento complementar no backend. |

## 7. Arquitetura da solução

A aplicação utiliza uma base compartilhada entre web e mobile, integrada a serviços de autenticação, persistência, armazenamento e processamento no backend.

A organização da aplicação busca separar responsabilidades relacionadas à apresentação, ao domínio e ao acesso a dados.

```mermaid
flowchart TD
    T[Treinador] --> A[Aplicação multiplataforma]
    U[Aluno] --> A
    A --> B[Serviços de backend]
    B --> C[Autenticação]
    B --> D[(PostgreSQL)]
    B --> E[Armazenamento]
```

O diagrama apresenta uma visão conceitual da arquitetura, sem expor configurações ou detalhes operacionais proprietários.

## 8. Desafios de engenharia

### Desenvolvimento multiplataforma

Organização de uma base de código compartilhada, considerando diferentes dimensões de tela, dispositivos e características de navegação.

### Modelagem do domínio de treinamento

Representação de programas, fichas, exercícios e diferentes métodos de treinamento por meio de estruturas tipadas.

### Consistência dos dados

Definição de regras de negócio e restrições de integridade para preservar a consistência dos registros de treinamento.

### Segurança e privacidade

Estruturação de mecanismos de autenticação, autorização e controle de acesso, considerando a natureza das informações tratadas.

### Gerenciamento de conteúdo multimídia

Organização de uma biblioteca de demonstrações de exercícios com mecanismos de acesso controlado.

## 9. Decisões técnicas

| Decisão | Objetivo |
|---|---|
| React Native e Expo | Compartilhar código entre plataformas. |
| TypeScript | Melhorar a previsibilidade dos modelos de negócio. |
| PostgreSQL | Representar relacionamentos e restrições de integridade. |
| Supabase | Integrar serviços de backend e persistência. |
| Hooks e serviços | Organizar responsabilidades de sessão e acesso a dados. |

## 10. Qualidade e segurança

O projeto contempla mecanismos de autenticação, controle de acesso, tipagem estática e restrições de integridade de dados.

A documentação técnica estabelece procedimentos de desenvolvimento e preparação para distribuição.

A efetividade integral dos mecanismos de segurança, os testes ponta a ponta e a prontidão para produção não são certificados por este estudo de caso.

## 11. Resultados técnicos

- Implementação de uma base tecnológica compartilhada entre web e mobile.
- Modelagem estruturada do domínio de treinamento.
- Integração com serviços de backend.
- Estruturas para acompanhamento de sessões e evolução.
- Documentação de desenvolvimento e distribuição.
- Mecanismos de controle de acesso identificados na implementação.

Não são apresentadas métricas de desempenho, quantidade de usuários ou resultados comerciais sem evidências verificadas.

## 12. Estado atual e evolução

O FitTrack Pro encontra-se no estágio de MVP funcional, conforme avaliação do proprietário, e permanece em desenvolvimento contínuo.

A evolução do projeto contempla o aprimoramento das funcionalidades, da experiência do usuário, da arquitetura, da qualidade e da segurança.

A publicação nas lojas de aplicativos e a homologação integral não são afirmadas neste estudo de caso.

## 13. Propriedade intelectual

O FitTrack Pro é um projeto próprio, com código-fonte mantido em repositório privado.

Este estudo de caso possui finalidade exclusivamente profissional e não disponibiliza código-fonte proprietário, credenciais, configurações sensíveis ou informações pessoais de usuários.

## 14. Autor

**Wastênio da Silva Rocha**

Idealizador e desenvolvedor principal do FitTrack Pro.

Software Engineer | Java Developer | Full Stack Developer

[GitHub](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)

[Voltar ao portfólio](../../README.md)
