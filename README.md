<p align="center"><img src="./assets/banner_top_starry_north.gif" width="100%" alt="Noite Estrelada — Hemisfério Norte em ASCII" /></p>

# Gabriel Campos Berlofa
**Software Engineer | Back-end, Dados e IA local**

Construo sistemas em que o cálculo fica em código testado e o modelo de linguagem só propõe ou narra. Trabalho com arquitetura N-Tier, ingestão de dados que aguenta arquivo grande e dado sujo, segurança em nível de aplicação e IA que roda na máquina do usuário, sem o dado sair dela. Graduando em Análise e Desenvolvimento de Sistemas (SENAI).

## Skills em Destaque

| Skill | Onde está provada |
|---|---|
| **AI Engineering** | LLM local tratado como componente com contrato: o código decide e valida, o modelo propõe ou narra. Kuro Inventory Pricing, Kuro Tracker e o benchmark próprio de modelos locais do Kuro Agentic Workflow. |
| **LLM Orchestration** | Supervisor multiagente em LangGraph com workers locais e aprovação humana (Kuro Agentic Workflow); streaming, cancelamento e papéis configuráveis por preset (Kuro Tracker). |
| **Context Engineering** | Manifestos versionados como código (*Prompt-as-Code*) em 9 domínios, com anatomia fixa de 11 seções, 5 guardrails formais e registro do que foi medido; os manifestos são privados (Kuro Context Engine; [↳ Ver Estudo de Caso](https://github.com/Gabriel-nux/kuro-context-engine-showcase)). |
| **Zero-Data Egress** | Propriedade testada, não promessa: processamento 100% no cliente, cliente de IA que só aceita loopback e recusa proxy e redirecionamento (Kuro SaaS, Kuro Inventory Pricing, Kuro Tracker). |

## Projetos & Estudos de Caso

| Projeto | O que é | Prova medida | Estudo de caso |
|---|---|---|---|
| **Kuro SaaS** | Ecossistema Edge/Cloud: ingestão em Polars com DLQ, processamento 100% no cliente e licenciamento Zero Trust por hardware (HMAC-SHA256) | 81 testes, CI contra PostgreSQL real | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-core-case-study) |
| **Kuro Agentic Workflow** | Agentes que vigiam e testam a infraestrutura do Kuro SaaS fora do caminho dos clientes: ferramentas tipadas via SSH, aprovação humana para ação destrutiva, Red Team em banco sintético | 239 testes; benchmark próprio de modelos locais de 7 a 8B | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-agentic-workflow-case-study) |
| **Kuro Inventory Pricing** | Motor B2B on-premise de precificação com LLaMA 3.1 8B local: o modelo pede até ±30% e o código recalcula em centavos entre piso e teto de margem; executável com OTA assinada em Ed25519 | 488 testes, mutação 43/43, 200 mil linhas em 5,5 s, 0 preços fora da faixa em 20 mil casos | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-inventory-pricing-vitrine) |
| **Kuro Tracker** | Finanças pessoais offline: totais, projeção e anomalias são funções puras; o Llama 3 local só narra os números | 210 testes; abertura de 9 s para 1 s medida | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-tracker-showcase) |
| **Forno & Código** | E-commerce full-stack no ar: React 19 + TypeScript estrito com FSD, API Flask em camadas com JWT, PostgreSQL no Neon | 458 testes; Lighthouse 98–100 no celular | [↳ Demo](https://gabriel-nux.github.io/Forno-e-C-digo/) · [↳ Código](https://github.com/Gabriel-nux/Forno-e-C-digo) |
| **Kuro Fighter** | Jogo de luta 2D em Java puro: simulação determinística em ponto fixo e multiplayer UDP lockstep sem servidor | 0 B alocados por frame; 50% de perda sem divergir | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-fighter-case-study) |
| **Kuro Context Engine** | Contexto versionado como sistema de controle de assistentes de código: manifesto lido antes de agir e atualizado com o que foi executado e medido; garantia vem de testes, CI e histórico do Git | 9 domínios, 11 seções obrigatórias, 5 guardrails formais | [↳ Arquitetura](https://github.com/Gabriel-nux/kuro-context-engine-showcase) |
| **Flappy Drone** | Jogo acessível do projeto de extensão do SENAI, para pessoas com deficiência intelectual, com física escrita à mão em JavaFX | 2,3 s de reação e 196 px de folga calibrados | [↳ Arquitetura](https://github.com/Gabriel-nux/flappy-drone-case-study) |
| **Portfólio Web** | React 19 e TypeScript estrito com Feature-Sliced Design verificada pelo Steiger 0.10 e Zod 4 `jitless` sob CSP estrita; aquário em ASCII renderizado por um shader WebGL2, câmera por capítulo ligada à rolagem e 102 competências ligadas aos 8 projetos | 1 chamada de desenho por quadro; 166 testes; `axe-core` 0 e CSP 0 em 3 larguras | [↳ Ao vivo](https://gabriel-nux.github.io/) · [↳ Código](https://github.com/Gabriel-nux/Gabriel-nux.github.io) |

O que ainda não está provado fica escrito em cada estudo de caso (teste em dois PCs do Kuro Fighter, dados reais no Kuro Inventory Pricing, campo com o público no Flappy Drone).

## Stack & Competências

| Domínio | Competências |
|---|---|
| **Arquitetura** | Edge & N-Tier, SaaS multi-tenant, padrão Supervisor (multiagente), reverse proxy e domínio próprio |
| **Back-end & Dados** | Python, Java, FastAPI (SSE), Flask, SQLAlchemy, Pydantic, asyncio, multithreading, API REST, Gunicorn · Polars (ETL com lazy evaluation), DLQ, Circuit Breaker · PostgreSQL 16 (particionamento, papéis de privilégio mínimo, migrações versionadas), SQLite, Neon |
| **Edge AI & Sistemas Determinísticos** | Ollama com Llama 3, LLaMA 3.1 8B e Qwen, LangGraph, Human-in-the-Loop, Claude API, Gemini API, LLaVA, LangChain, prompt engineering, benchmark de modelos locais, WhatsApp (Meta Cloud API), offline-first · funções puras testadas, ponto fixo, UDP lockstep, máquinas de estado, Java 25, C++ e Unreal Engine 5 |
| **Front-end & Computação Gráfica** | HTML, CSS, TypeScript estrito, React 19, Feature-Sliced Design + Steiger, Tailwind CSS v4, Vite, Zod 4 (jitless, sem `eval`), Motion, Zustand, TanStack Query · WebGL2 / GLSL, Canvas 2D, JavaFX, CustomTkinter · acessibilidade WCAG, Core Web Vitals · OpenCV, NumPy e Pillow com ffmpeg (exportador de GIF em ASCII deste perfil) |
| **AppSec** | Zero Trust, IAM e tokens, Privacy by Design (LGPD/GDPR), CSP sem `unsafe-eval`, CSRF, Argon2id, bcrypt, JWT, HMAC-SHA256, Ed25519, rate limiting, CORS, Zero-Data Egress, defesa contra prompt injection, Red Teaming, menor privilégio |
| **Testes & Qualidade** | pytest, unittest, teste de mutação, Vitest e Testing Library, fuzzing de validadores, testes contra PostgreSQL real, regressão de desempenho, Lighthouse, `axe-core`, análise estática (AST), pip-audit, npm audit, Chrome headless com Puppeteer (auditoria de axe, CSP e chamadas de desenho) |
| **Infraestrutura & Redes** | Docker Compose, Linux, SSH (ufw, fail2ban), GitHub Actions (CI/CD), Dependabot, PyInstaller (onefile e onedir) e PyArmor, instaladores próprios em Python, VirtualBox, Render, Supabase · TCP/IP, Cisco IOS (VLAN, ACL, roteamento) · C# (.NET Framework) em launcher desktop com servidor HTTP e `Range` 206 |

## Contato
* **E-mail:** berlofaspike@gmail.com
* **LinkedIn:** [Gabriel Campos Berlofa](https://www.linkedin.com/in/gabriel-berlofa-b65a31431/)
* **Portfólio:** [gabriel-nux.github.io](https://gabriel-nux.github.io/)

<p align="center"><img src="./assets/banner_bottom_starry_south.gif" width="100%" alt="Noite Estrelada — Hemisfério Sul em ASCII" /></p>
