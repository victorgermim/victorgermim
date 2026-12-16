<p align="center">
  <img width="100%" alt="Victor Germim, desenvolvedor full stack" src="https://capsule-render.vercel.app/api?type=waving&color=0:01243a,45:063d5b,75:16567a,100:367aab&height=220&section=header&text=Victor%20Germim&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Desenvolvedor%20Full%20Stack&descSize=20&descAlignY=57&animation=fadeIn" />
</p>

<p align="center">
  <a href="https://victorgermim.com.br">
    <img alt="Arquitetura de software para produção. CI/CD com testes E2E em cada push. Segurança desde o primeiro commit. Interfaces que dispensam manual." src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=3B88C3&center=true&vCenter=true&width=640&height=44&lines=Arquitetura+de+software+para+produ%C3%A7%C3%A3o;CI%2FCD+com+testes+E2E+em+cada+push;Seguran%C3%A7a+desde+o+primeiro+commit;Interfaces+que+dispensam+manual" />
  </a>
</p>

<p align="center">
  <a href="https://victorgermim.com.br"><img alt="Site: victorgermim.com.br" src="https://img.shields.io/badge/victorgermim.com.br-0d1117?style=for-the-badge&logo=googlechrome&logoColor=3b88c3" /></a>
  <a href="https://www.linkedin.com/in/victor-germim"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzNiODhjMyIgZD0iTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDItMy4wNC0xLjg1MC0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczMHYyMC41NEMwIDIzLjIzLjc5IDI0IDEuNzcgMjRoMjAuNDVjLjk4IDAgMS43OC0uNzcgMS43OC0xLjczVjEuNzNDMjQgLjc3IDIzLjIgMCAyMi4yMiAweiIvPjwvc3ZnPg==" /></a>
  <a href="mailto:vitgermim@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-0d1117?style=for-the-badge&logo=gmail&logoColor=3b88c3" /></a>
</p>

## Sobre mim

Sou desenvolvedor full stack pleno na **TMB**, em São José dos Campos/SP. Trabalho do banco de dados à interface. A parte de que mais gosto fica entre as duas pontas: as decisões de arquitetura, os testes que barram um deploy ruim e os detalhes de segurança e usabilidade que ninguém percebe quando estão certos.

## O que eu levo para um projeto

### Arquitetura de software
- Monorepos e monólitos modulares com fronteiras claras. Uso Clean Architecture e DDD quando o domínio pede, e registro o porquê de cada decisão.
- Prefiro a peça simples que dá conta à infraestrutura que ninguém precisa. Um exemplo: fila no próprio PostgreSQL com `FOR UPDATE SKIP LOCKED` antes de pensar em Redis, com idempotência para nada ser processado em dobro.

### Pipelines automatizados
- CI no GitHub Actions que roda checagem de tipos, testes unitários e de integração e E2E com Playwright contra um banco de verdade.
- Cobertura mínima exigida e deploy liberado só quando a esteira inteira passa. Ninguém publica na mão.

### Segurança
- Sessão revogável no servidor, limite de tentativas de login que não se engana com `X-Forwarded-For` forjado, senha com bcrypt e troca obrigatória no primeiro acesso.
- Headers de proteção (CSP, HSTS, `X-Frame-Options`), segredos fora do código, logs com dados sensíveis mascarados e testes de regressão de segurança rodando na CI.

### UI/UX
- Interfaces que se explicam sozinhas: estados de carregamento, vazio e erro pensados desde o início, textos claros e feedback a cada ação.
- Acessibilidade (contraste, navegação por teclado, semântica) e modo escuro. Comecei em design e SEO, e isso ainda pesa em como eu construo.

## Código aberto

| Projeto | O que é | Stack |
|---|---|---|
| [**aegis-ops**](https://github.com/victorgermim/aegis-ops) | Resposta a incidentes com agentes de IA e humano no circuito. Alertas entram por webhook autenticado e viram eventos no Pub/Sub com outbox transacional e DLQ. Agentes do Google ADK fazem triagem, investigação e propõem a correção, com RAG híbrido (pgvector + busca textual) sobre 72 runbooks e citações conferidas pelo código. O LLM só escolhe ações de um catálogo fechado com risco fixo; acima de baixo risco, um humano aprova e código determinístico executa. Failover Gemini → Azure OpenAI com circuit breaker no Redis, avaliações em replay na CI e Terraform para GCP. Roda local com emuladores. | Python · FastAPI · Google ADK · LangGraph · PostgreSQL · pgvector · Redis · GCP · Terraform |
| [**maf-agent-orchestrator**](https://github.com/victorgermim/maf-agent-orchestrator) | Orquestrador visual multi-agente com o Microsoft Agent Framework. Monolito modular hexagonal com o Core sem dependência de framework, garantida por teste. Studio em canvas para montar fluxos Single, Handoff, Sequential e Concurrent, tools HTTP e MCP com credenciais criptografadas, canais Chatwoot e Webhook com idempotência e releases versionadas consumidas por API e SSE. Sobe com `docker compose`. | .NET 10 · C# · Microsoft.Agents.AI · PostgreSQL · Next.js · React Flow |
| [**recado**](https://github.com/victorgermim/recado) | Mensageria transacional para hotelaria e serviços. A fila é o próprio PostgreSQL (`FOR UPDATE SKIP LOCKED`), cada canal tem seu ritmo, opt-out é respeitado e nada é enviado em dobro. CI com 100% de cobertura e E2E. Demo com `docker compose up`. | Node.js · Fastify · Prisma · PostgreSQL · Next.js · Playwright |
| [**site-negocio-local**](https://github.com/victorgermim/site-negocio-local) | Modelo white label de site para negócio local, que gera páginas por serviço, cidade e bairro com dados estruturados para SEO local. | Next.js 16 · Tailwind 4 · GSAP |
| [**portal-cliente-crm**](https://github.com/victorgermim/portal-cliente-crm) | Portal do cliente com CRM de leads num quadro por etapa, financeiro com Pix e modo demo. | Next.js · Node.js · MySQL |
| [**portfolio-dev**](https://github.com/victorgermim/portfolio-dev) | Modelo de portfólio estático e pré-renderizado, com galeria 3D em Three.js. Tudo vem de um arquivo de dados. | HTML · CSS · JavaScript · Three.js |
| [**system-design-explainer-pt**](https://github.com/victorgermim/system-design-explainer-pt) | Tradução completa para pt-BR de um explicador interativo de system design. | TypeScript · React |

## Stack

<p align="center">
  <img alt="TypeScript, JavaScript, Python, Node.js, C#, .NET, React, Next.js, Vue, Tailwind, FastAPI, PostgreSQL, MySQL, Redis, Prisma, Docker, Google Cloud, Terraform, GitHub Actions, Vitest, Linux e Vercel" src="https://skillicons.dev/icons?i=ts,js,py,nodejs,cs,dotnet,react,nextjs,vue,tailwind,fastapi,postgres,mysql,redis,prisma,docker,gcp,terraform,githubactions,vitest,linux,vercel&perline=11&theme=dark" />
</p>

## Livros que recomendo

| Livro | Autor | Sobre o quê |
|---|---|---|
| **Código Limpo** | Robert C. Martin | Nomes, funções, tratamento de erros e testes: como escrever código que outra pessoa consegue manter. |
| **Entendendo Algoritmos** | Aditya Y. Bhargava | Algoritmos e estruturas de dados explicados com ilustrações, da busca binária à programação dinâmica. |

## Atividade

<p align="center">
  <img width="100%" alt="Gráfico 3D das contribuições do último ano" src="profile-3d-contrib/profile-blue-dual.svg" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/victorgermim/victorgermim/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/victorgermim/victorgermim/output/github-snake.svg" />
  <img width="100%" alt="Cobrinha percorrendo o gráfico de contribuições" src="https://raw.githubusercontent.com/victorgermim/victorgermim/output/github-snake.svg" />
</picture>

<p align="center">
  <img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:367aab,45:16567a,75:063d5b,100:01243a&height=120&section=footer" />
</p>
