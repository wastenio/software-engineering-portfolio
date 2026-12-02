# Perícia Grafotécnica AI

### Plataforma de apoio à perícia grafotécnica

**Estudo de caso de arquitetura e engenharia de software**

[Português](README.md) | [English](README.en.md)

`Java 21` `Spring Boot` `Angular 22` `TypeScript` `PostgreSQL` `Spring Security` `Flyway` `GitHub Actions`

**Participação:** Idealizador, proprietário, arquiteto de software e desenvolvedor Full Stack.

**Estado:** Em desenvolvimento e validação técnica.

**Produção:** Não autorizada — NO-GO operacional.

**Código-fonte:** Privado.

## 1. Visão geral

O Perícia Grafotécnica AI é um projeto independente de engenharia de software voltado ao desenvolvimento de uma plataforma de apoio às atividades do perito grafotécnico.

O projeto combina arquitetura de software, modelagem de domínio especializado, engenharia de segurança, gestão documental, qualidade de software e inteligência artificial responsável.

Sua finalidade é desenvolver instrumentos tecnológicos que auxiliem a organização e a condução do trabalho pericial, preservando a autonomia, a responsabilidade e a fundamentação técnica do profissional humano.

A aplicação não tem como finalidade substituir o perito ou determinar automaticamente a autoria, autenticidade ou falsidade de documentos e assinaturas.

## 2. Contexto e problema

A perícia grafotécnica envolve atividades de organização documental, observação, análise comparativa, registro de elementos técnicos, fundamentação e elaboração de laudos.

A estruturação dessas atividades em uma plataforma especializada representa um desafio de engenharia que exige atenção à integridade documental, à rastreabilidade, à segurança das informações e à separação entre observações, interpretações e conclusões.

O projeto busca desenvolver uma solução que apoie esses fluxos de maneira organizada e tecnicamente controlada.

## 3. Objetivos da solução

- Apoiar a organização de procedimentos periciais.
- Estruturar o gerenciamento de documentos.
- Preservar a integridade e a proveniência dos materiais.
- Apoiar o registro de observações, medições e análises.
- Organizar elementos utilizados na fundamentação pericial.
- Apoiar a elaboração e revisão de laudos.
- Desenvolver mecanismos de segurança, autorização e auditoria.
- Preservar a autonomia decisória do perito humano.
- Investigar possibilidades de utilização responsável da inteligência artificial.

## 4. Minha atuação e contribuições

Como idealizador, proprietário, arquiteto de software e desenvolvedor Full Stack, sou responsável pela concepção do projeto, pela definição de sua direção tecnológica e pela evolução da solução.

Minha atuação contempla:

- Idealização e definição dos objetivos do produto.
- Arquitetura de software.
- Desenvolvimento backend e frontend.
- Modelagem de domínio especializado.
- Modelagem de dados e persistência.
- Desenvolvimento de APIs e integração entre componentes.
- Definição de requisitos de segurança e integridade documental.
- Estratégias de qualidade e validação técnica.
- Governança e controle da evolução do software.
- Avaliação de possibilidades de utilização responsável da inteligência artificial.
- Documentação técnica e decisões arquiteturais.

O projeto representa uma iniciativa própria de engenharia de software aplicada a um domínio especializado.

## 5. Domínios funcionais

| Domínio | Finalidade |
|---|---|
| Gestão de perícias | Organização de procedimentos e informações administrativas. |
| Gestão documental | Organização, preservação e proveniência dos materiais. |
| Exames grafotécnicos | Apoio ao registro de observações, medições e análises. |
| Artefatos técnicos | Organização de elementos utilizados na fundamentação. |
| Laudos | Apoio à elaboração, revisão e organização documental. |
| Identidade e acesso | Controle de acesso às funcionalidades e informações. |
| Auditoria | Apoio à rastreabilidade das atividades. |
| Inteligência artificial | Investigação de recursos assistivos sujeitos à validação. |

Os domínios apresentados representam o escopo arquitetural e funcional do projeto, em diferentes estágios de desenvolvimento e validação.

Sua inclusão neste estudo de caso não implica homologação operacional integral.

## 6. Stack tecnológica

### Backend

- Java 21.
- Spring Boot.
- Spring Web.
- Spring Data JPA.
- Bean Validation.
- Maven.

### Frontend

- Angular 22.
- TypeScript.
- RxJS.

### Persistência

- PostgreSQL.
- JPA.
- Flyway.

### Segurança e identidade

- Spring Security.
- OAuth 2.0.
- JWT.
- Keycloak em ambiente de desenvolvimento.
- Backend for Frontend (BFF) em contexto de laboratório.

### Processamento documental e APIs

- Apache PDFBox.
- SpringDoc OpenAPI.

### Qualidade de software

- JUnit.
- Testcontainers.
- Spring Security Test.
- Vitest.
- jsdom.

### Integração contínua

- GitHub Actions.
- Maven Wrapper.
- Node.js.
- npm.

As tecnologias apresentadas correspondem à base de desenvolvimento do projeto. A presença de uma tecnologia não implica homologação de sua integração operacional ou certificação de segurança.

## 7. Arquitetura de software

O backend principal adota uma arquitetura de monólito modular, com responsabilidades organizadas por domínios de negócio.

Essa abordagem busca reduzir a complexidade de coordenação inicial, favorecer o controle transacional e permitir a evolução incremental da aplicação.

```mermaid
flowchart TD
    P[Perito humano] --> F[Interface Angular]
    F --> B[Backend modular Spring Boot]
    B --> D[Domínios periciais]
    B --> S[Segurança e auditoria]
    B --> DB[(PostgreSQL)]
```

O diagrama apresenta uma visão conceitual simplificada da arquitetura principal.

Componentes de identidade e integração BFF também são estudados e desenvolvidos em contextos controlados de laboratório. Esses componentes não são apresentados como infraestrutura operacional homologada.

## 8. Desafios de engenharia

### Modelagem de domínio especializado

Representação de conceitos relacionados à perícia grafotécnica, preservando a distinção entre informações administrativas, materiais documentais, observações técnicas e conclusões.

### Integridade documental

Desenvolvimento de mecanismos destinados à preservação dos documentos originais e à rastreabilidade dos materiais derivados.

### Segurança e autorização

Estruturação de controles de identidade, acesso contextual, menor privilégio e responsabilidade sobre informações e funcionalidades.

### Consistência de dados

Organização de operações transacionais, persistência relacional e evolução controlada do banco de dados.

### Fundamentação humana

Organização de recursos que apoiem o registro de observações, medições, interpretações e justificativas técnicas, preservando a responsabilidade profissional.

### Evolução controlada

Desenvolvimento incremental com critérios de aceite, registro de evidências e avaliação dos impedimentos técnicos.

## 9. Decisões arquiteturais

| Abordagem | Objetivo |
|---|---|
| Monólito modular | Organizar responsabilidades e reduzir a complexidade inicial. |
| Fronteiras de domínio | Preservar a separação entre responsabilidades de negócio. |
| Persistência relacional | Apoiar consistência e organização dos dados. |
| Migrações versionadas | Controlar a evolução do esquema do banco de dados. |
| Segurança contextual | Restringir o acesso conforme identidade e autorização aplicável. |
| Proveniência documental | Preservar relações entre originais e materiais derivados. |
| IA assistiva | Preservar a autoridade técnica humana. |
| Validação incremental | Avaliar entregas em escopos controlados. |

## 10. Inteligência artificial responsável

A inteligência artificial é considerada uma tecnologia potencialmente assistiva, subordinada à análise e à decisão do perito humano.

O projeto estabelece como princípios:

- Não fabricar observações, medições ou evidências.
- Distinguir informação disponível de interpretação assistida.
- Preservar a rastreabilidade das informações utilizadas.
- Exigir revisão humana de conteúdos assistidos relevantes.
- Não promover automaticamente saídas de IA a conclusões periciais.
- Preservar a possibilidade de condução manual das atividades essenciais.

```mermaid
flowchart TD
    E[Material de análise] --> A[IA assistiva experimental]
    A --> R[Rascunho assistido]
    R --> H[Revisão técnica humana]
    H --> D{Decisão humana}
    D --> AC[Aceitar]
    D --> ED[Editar]
    D --> RE[Rejeitar]
    AC --> V[Conteúdo validado pelo perito]
    ED --> H
```

O diagrama representa um modelo conceitual futuro de assistência e revisão humana.

A estratégia da primeira versão profissional prevê a inteligência artificial desabilitada, priorizando a consolidação e a validação dos fluxos periciais conduzidos pelo profissional humano.

## 11. Governança e qualidade de software

O projeto adota uma abordagem de desenvolvimento orientada por documentação, critérios de aceite, revisão técnica e controle de entregas.

As práticas de engenharia contemplam:

- Registro de decisões arquiteturais.
- Desenvolvimento incremental.
- Testes unitários.
- Testes de integração com banco de dados.
- Testes de frontend.
- Cenários de autorização e comportamento negativo.
- Validação de fluxos em ambientes controlados.
- Integração contínua.
- Revisão de evidências e impedimentos.
- Aprovação humana das etapas relevantes.

O workflow de integração contínua contempla testes e builds do backend e frontend, incluindo testes de integração com PostgreSQL.

A conclusão de testes isolados, validações sintéticas ou atividades de desenvolvimento não representa autorização automática para utilização em produção.

## 12. Segurança e privacidade

O projeto considera princípios de menor privilégio, proteção de informações, integridade documental, rastreabilidade e segurança por padrão.

Os controles de segurança são desenvolvidos e avaliados em escopos específicos, sujeitos à validação técnica e operacional aplicável.

Este estudo de caso não certifica conformidade regulatória, validade jurídica, efetividade integral dos controles de segurança ou aptidão para utilização pericial real.

## 13. Estado atual e limitações

O Perícia Grafotécnica AI permanece em desenvolvimento e validação técnica.

O projeto possui uma base de software e documentação técnica em evolução, incluindo componentes submetidos a validações em cenários controlados e sintéticos.

Esses resultados possuem escopos delimitados e não representam homologação integral do produto.

A utilização em produção permanece expressamente não autorizada.

A liberação operacional depende do atendimento aos critérios técnicos e de governança aplicáveis, da resolução dos impedimentos pertinentes e da aprovação humana correspondente.

## 14. Propriedade intelectual

O código-fonte, os mecanismos proprietários, os documentos internos de governança, as configurações e as evidências técnicas restritas permanecem protegidos.

Este estudo de caso possui finalidade exclusivamente profissional e educacional.

Não são disponibilizados documentos periciais reais, dados pessoais, credenciais, algoritmos proprietários ou informações confidenciais.

## 15. Autor do estudo de caso

**Wastênio da Silva Rocha**

Idealizador, proprietário, arquiteto de software e desenvolvedor Full Stack do Perícia Grafotécnica AI.

Software Engineer | Java Developer | Full Stack Developer

[GitHub](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)

[Voltar ao portfólio](../../README.md)

---

**Aviso:** Este documento constitui uma apresentação de engenharia de software. Não representa homologação pericial, certificação de segurança, validação científica ou autorização de produção.
