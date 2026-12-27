# Pedro Bianco

**Desenvolvedor Java Pleno | Sistemas de PDV e gestão de varejo**

Trabalho com sistemas de ponto de venda: aplicações Java desktop, bancos de dados e automações internas. Nos projetos pessoais, desenvolvo APIs com Spring Boot e aplicações web completas, da especificação à entrega.

📍 Ribeirão Preto, SP

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/pedro-alastico-bianco-581707132/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:pedroalasticobianco@gmail.com)

## Projetos

> 🔒 **Sobre os projetos privados:** desenvolvi todos os projetos abaixo, mas parte deles tem o código fechado por envolver informações sensíveis ou regras de negócio. Eles estão marcados com 🔒. Em uma entrevista, posso explicar a arquitetura, as decisões técnicas e os desafios de cada um.

### Java

#### Menu Bot 🔒

Backend que recebe o cardápio de um restaurante pelo WhatsApp, gera uma imagem com IA e a devolve na conversa. O processamento é assíncrono, com novas tentativas em caso de falha, fila para mensagens com erro e proteção contra mensagens duplicadas.

`Java 21` `Spring Boot 3` `RabbitMQ` `Redis` `PostgreSQL` `Docker` `Testcontainers`

#### Prontuário médico multi-clínica 🔒

Sistema de gestão para consultórios, **em desenvolvimento**. A base já isola os dados de cada clínica no próprio banco, com testes automatizados que verificam esse isolamento.

`Java 25` `Spring Boot 4` `PostgreSQL` `Next.js` `GitHub Actions`

#### Filmes do PC na TV 🔒

Servidor doméstico que organiza os filmes do computador e os transmite para a TV. Quando a TV não suporta o formato de um vídeo, ele é convertido automaticamente.

`Java 21` `Maven` `ffmpeg` `Tizen`

### Outros projetos

- **[Metaria](https://github.com/pedrobianco/metaria)**: aplicativo de Windows que traduz METAR, o boletim meteorológico da aviação, para simulação de voo. Tem mais de 400 testes e releases publicadas por CI. `TypeScript` `Electron` `React`
- **FinControl** 🔒: aplicativo web de finanças pessoais, com cartões, parcelas e gráficos. `JavaScript` `Supabase` `PostgreSQL`
- **Amigo Secreto** 🔒: sorteios com link individual protegido por senha, em que nem o organizador vê os pares. `TypeScript` `Next.js` `PostgreSQL`
- **[Ciclo Bot](https://github.com/pedrobianco/ciclo-bot)**: bot de Discord para acompanhar o ciclo menstrual, com previsões testadas e perguntas respondidas por IA. `TypeScript` `Prisma` `Gemini`

## Stack

| Área | Tecnologias |
|---|---|
| **Principal** | Java 8 e 21, Spring Boot, JUnit |
| **Bancos de dados** | PostgreSQL, Firebird, MySQL, Redis |
| **Mensageria e infraestrutura** | RabbitMQ, Docker, GitHub Actions |
| **Web** | TypeScript, React, Next.js, Node.js |
| **Ambiente e automação** | Linux, Shell Script, Git |
| **IA no desenvolvimento** | Claude Code, skills personalizadas |

## Como uso IA para desenvolver

Uso o **Claude Code** no dia a dia, com skills que reúnem a arquitetura, os padrões e as regras de cada projeto. Trabalho com **Spec-Driven Development**: primeiro escrevo a especificação, depois vêm o código e os testes. O [Metaria](https://github.com/pedrobianco/metaria/tree/main/docs/sdd) mostra esse processo na prática.

---

<sub>☕ <code>System.out.println("funciona!");</code></sub>
