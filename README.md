<div align="center">

![Enzo Almeida em letras pixeladas](./assets/enzo-pixel-banner.svg)

### Enzo Almeida
**Desenvolvedor de Software Júnior | Full Stack**

Java · Spring Boot · JavaScript · React · PostgreSQL

Desenvolvo aplicações web e sistemas internos. Tenho interesse especial em backend, arquitetura de software e inteligência artificial.

[LinkedIn](https://www.linkedin.com/in/enzolara/) · [Portfólio](https://portfolio-enzo-almeida.pages.dev) · [Código do portfólio](https://github.com/oenzoalmeida/portfolio-enzo-almeida) · [Repositórios](https://github.com/oenzoalmeida?tab=repositories)

</div>

---

## Sobre mim

Sou **Desenvolvedor de Software Júnior na Zé Registra** e estudante de **Ciência da Computação na UNIP**, desde 2024, em Ribeirão Preto (SP).

Na Zé Registra, desenvolvo funcionalidades e trabalho na manutenção dos sistemas internos, incluindo correções, testes e melhorias de usabilidade. Também desenvolvo projetos próprios e atuo como freelancer desde 2025.

Tenho trabalhado principalmente com **Java, Spring Boot, JavaScript, React, Node.js e PostgreSQL**. Busco aprofundar meus conhecimentos em **backend, arquitetura de software, cloud e inteligência artificial**.

## Projetos em destaque

Aqui estão sete projetos que desenvolvi. Cada repositório reúne o código e a documentação. As demonstrações podem exigir login ou ficar temporariamente indisponíveis.

### [DevJourney](https://github.com/oenzoalmeida/devjourney) · Plataforma educacional de programação

Plataforma educacional estática para aprender programação e Ciência da Computação: 12 trilhas e 60 desafios com correção automática, laboratórios interativos e visualizadores de algoritmos. Tudo roda no navegador, sem conta e sem servidor, com versão instalável que também funciona offline.

**Stack:** JavaScript, HTML, CSS, Pyodide (Python em WebAssembly), sql.js (SQLite), Web Workers e Service Worker.

**Aspectos técnicos:** execução real de JavaScript, Python e SQL em workers isolados por CSP, sem acesso à rede; pré-visualização de HTML sanitizada em iframe; testes de ponta a ponta, segurança, offline, acessibilidade e desempenho (Chromium e WebKit); CI no GitHub Actions; release 1.0.0 publicado.

[Ver código e documentação](https://github.com/oenzoalmeida/devjourney) · [Acessar demonstração](https://devjourney-app.netlify.app)

### [RouteLab](https://github.com/oenzoalmeida/routelab) · Laboratório de grafos e rotas

Laboratório interativo de rotas em grafos que roda inteiro no navegador: BFS, DFS, Dijkstra, A* e Bellman-Ford sobre cenários prontos ou grafos criados pelo visitante, com exportação e importação em JSON.

**Stack:** TypeScript, React, Vite, Vitest e Playwright, sem backend.

**Aspectos técnicos:** aplicação estática, cenários que isolam cada caso (pesos negativos, ciclo negativo, grafo desconexo, grade com obstáculos) e execução passo a passo com indicadores de vértices expandidos e arestas examinadas; testes unitários e de ponta a ponta, e CI no GitHub Actions.

[Ver código e documentação](https://github.com/oenzoalmeida/routelab) · [Acessar o laboratório](https://routelab-c6r.pages.dev)

### [QueueFlow](https://github.com/oenzoalmeida/queueflow) · Atendimento em tempo real

[![Prévia do QueueFlow](https://raw.githubusercontent.com/oenzoalmeida/queueflow/main/docs/screenshots/02-dashboard.png)](https://github.com/oenzoalmeida/queueflow#capturas-de-tela)

Sistema para emissão e chamada de senhas em estabelecimentos. Atendentes usam o painel operacional, enquanto totens e displays recebem as atualizações em tempo real.

**Stack:** Java, Spring Boot, React, TypeScript, PostgreSQL, WebSocket/STOMP.

**Aspectos técnicos:** autenticação JWT, autorização por perfil, migrações Flyway e testes de interface documentados no repositório.

[Ver código e capturas](https://github.com/oenzoalmeida/queueflow) · [Acessar demonstração](https://queueflow-backend-oe.azurewebsites.net)

### [LedgerFlow](https://github.com/oenzoalmeida/ledgerflow) · Livro-razão e conciliação bancária

[![Painel do LedgerFlow](https://raw.githubusercontent.com/oenzoalmeida/ledgerflow/main/docs/ledgerflow/evidence/screenshots/painel-1440.png)](https://github.com/oenzoalmeida/ledgerflow)

Plataforma multiorganização de livro-razão em partidas dobradas e conciliação bancária, para pequenas organizações. Cada organização tem seus dados isolados, com papéis e permissões.

**Stack:** Java 21, Spring Boot, Thymeleaf, PostgreSQL, Flyway.

**Aspectos técnicos:** lançamentos contábeis, importação de extratos, conciliação por regras (heurística, sem automação total), relatórios, exportação, testes automatizados, verificação de acessibilidade e CI no GitHub Actions. A demonstração pública roda com dados de exemplo, restaurados a cada reinício e a cada 3 horas; a hospedagem tem cota diária de CPU e de saída de dados, e o primeiro acesso após um período parado pode demorar. A conta de acesso está publicada no README.

[Ver código e documentação](https://github.com/oenzoalmeida/ledgerflow) · [Acessar demonstração](https://ledgerflow-demo-oe-ecbweqg6engeg4hx.brazilsouth-01.azurewebsites.net)

### [SyncFlow](https://github.com/oenzoalmeida/syncflow) · Fila de tarefas distribuída

[![Visão geral do SyncFlow](https://raw.githubusercontent.com/oenzoalmeida/syncflow/main/docs/syncflow/screenshots/desktop-visao-geral.png)](https://github.com/oenzoalmeida/syncflow)

Plataforma distribuída de processamento de tarefas: filas com prioridades, agendamento, retentativas com backoff exponencial, recuperação de tarefas abandonadas, fila de falhas (DLQ) e painel responsivo. O PostgreSQL é a única infraestrutura de fila (FOR UPDATE SKIP LOCKED), sem Redis nem RabbitMQ.

**Stack:** Node.js, TypeScript, React e PostgreSQL.

**Aspectos técnicos:** entrega pelo menos uma vez (at-least-once), sem promessa de exactly-once; chave de idempotência, heartbeat com lease, usuários com papéis e isolamento por organização; testes unitários e de integração com PostgreSQL real, experimentos reproduzíveis e CI no GitHub Actions. A demonstração pública usa dados de exemplo, apagados após 6 horas, com contas de operação e leitura publicadas no README; a primeira requisição após um período parado pode demorar.

[Ver código e capturas](https://github.com/oenzoalmeida/syncflow) · [Acessar demonstração](https://syncflow-demo-oe-bzgygpc9h0hub0h5.brazilsouth-01.azurewebsites.net)

### [AutoCiclo](https://github.com/oenzoalmeida/autociclo) · Histórico e manutenção de veículos

[![Prévia do AutoCiclo](https://raw.githubusercontent.com/oenzoalmeida/autociclo/main/docs/screenshots/inicio.png)](https://github.com/oenzoalmeida/autociclo#capturas-de-tela)

Aplicação para registrar manutenções e despesas de veículos. Reúne quilometragem, documentos e alertas em um histórico consultável, com versão web instalável como PWA.

**Stack:** Next.js, React, TypeScript, Supabase e PostgreSQL.

**Aspectos técnicos:** autenticação, armazenamento privado de arquivos, Row Level Security (RLS) e testes de regras de calendário.

[Ver código e capturas](https://github.com/oenzoalmeida/autociclo) · [Acessar demonstração](https://autociclo.vercel.app)

### [ConfereVision](https://github.com/oenzoalmeida/ConfereVision) · Visão computacional aplicada

[![Prévia do ConfereVision](https://raw.githubusercontent.com/oenzoalmeida/ConfereVision/main/docs/screenshots/entrada.png)](https://github.com/oenzoalmeida/ConfereVision#capturas-de-tela)

Sistema que analisa fotos ou vídeos de kits e compara os objetos detectados com as quantidades cadastradas. Aponta possíveis faltas e excedentes nas categorias reconhecidas pelo modelo.

**Stack:** Python, Django, OpenCV, YOLOX-s, ONNX e PostgreSQL.

**Aspectos técnicos:** inferência no servidor, tratamento de arquivos, histórico privado por usuário e limites explícitos para a detecção.

[Ver código e capturas](https://github.com/oenzoalmeida/ConfereVision) · [Acessar demonstração](https://conferevision.vercel.app)

<details>
<summary><strong>Outros projetos e trajetória de aprendizado</strong></summary>

| Projeto | O que explora |
| :--- | :--- |
| [TaskFlow](https://github.com/oenzoalmeida/taskflow) | Tarefas, autenticação, API e persistência de dados |
| [Consumo de Energia](https://github.com/oenzoalmeida/consumo-energia) | Simulação de consumo, cálculos e aplicação web |
| [Sistema de Estoque](https://github.com/oenzoalmeida/sistema-estoque-python) | Orientação a objetos, regras de estoque e evolução para web |
| [Calculadora em Python](https://github.com/oenzoalmeida/calculadora-python) | Aprendizado em Python e evolução de interface |

**Projetos com código privado:** PenteFino (análise de documentos PDF com integração de IA e processamento em segundo plano), Dona Joana Marmitaria (pedidos para negócio familiar), Cofre (gestão interna de credenciais) e MounTrack (acompanhamento de registros pessoais). Esses projetos são mencionados como experiência de desenvolvimento, sem expor código ou dados privados.

</details>

## Tecnologias e práticas

| Área | Tecnologias e ferramentas |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Python, Node.js, FastAPI, Django |
| **Frontend** | JavaScript, TypeScript, React, Next.js, HTML, CSS |
| **Dados** | PostgreSQL, Supabase, Firebase/Firestore |
| **Ferramentas e infraestrutura** | Git, GitHub Actions, Docker, Vercel |
| **Práticas presentes nos projetos** | APIs, autenticação, controle de acesso, testes automatizados, CI e modelagem de dados |

Uso essas tecnologias em contextos diferentes, entre o trabalho, os estudos e os projetos pessoais. Meu nível de experiência varia conforme a ferramenta.

## Experiência e formação

**Zé Registra · Desenvolvedor de Software Júnior / Full Stack**  
Desenvolvimento e manutenção de sistemas internos, implementação de funcionalidades, correção de bugs, testes e melhorias de UX.

**UNIP · Bacharelado em Ciência da Computação**  
Em andamento desde 2024.

**Projetos independentes e trabalhos freelancer**  
Desenvolvimento de aplicações web para necessidades operacionais e administrativas.

## Portfólio

[Conheça meu portfólio online](https://portfolio-enzo-almeida.pages.dev) e consulte o [código-fonte no GitHub](https://github.com/oenzoalmeida/portfolio-enzo-almeida). O site está hospedado na Cloudflare Pages. A disponibilidade das demonstrações depende de cada projeto.

## Contato

- **LinkedIn:** [linkedin.com/in/enzolara](https://www.linkedin.com/in/enzolara/)
- **GitHub:** [github.com/oenzoalmeida](https://github.com/oenzoalmeida)

---
