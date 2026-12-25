<p align="center"><img src="./assets/banner_top_starry_north.gif" width="100%" alt="Noite Estrelada — Hemisfério Norte em ASCII" /></p>

# Gabriel Campos Berlofa
**Software Engineer | Back-end, Dados e IA local**

Construo sistemas em que o cálculo fica em código testado e o modelo de linguagem só propõe ou narra. Trabalho com arquitetura N-Tier, ingestão de dados que aguenta arquivo grande e dado sujo, segurança em nível de aplicação e IA que roda na máquina do usuário, sem o dado sair dela. Graduando em Análise e Desenvolvimento de Sistemas (SENAI).

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-gabriel--nux.github.io-161B22?style=flat-square&logo=googlechrome&logoColor=E6EDF3&labelColor=1E3A5F)](https://gabriel-nux.github.io/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-161B22?style=flat-square&logo=linkedin&logoColor=C9D1D9)](https://www.linkedin.com/in/gabriel-berlofa-b65a31431/) [![E-mail](https://img.shields.io/badge/E--mail-161B22?style=flat-square&logo=gmail&logoColor=C9D1D9)](mailto:berlofaspike@gmail.com)

![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=C9D1D9) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=C9D1D9) ![TypeScript](https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=C9D1D9) ![React](https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=C9D1D9) ![WebGL](https://img.shields.io/badge/WebGL-161B22?style=flat-square&logo=webgl&logoColor=C9D1D9) ![Docker](https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=C9D1D9)

## Skills em Destaque

| Skill | Onde está provada |
|---|---|
| **AI Engineering** | LLM local tratado como componente com contrato: o código decide e valida, o modelo propõe ou narra. Kuro Inventory Pricing, Kuro Tracker e o benchmark próprio de modelos locais do Kuro Agentic Workflow. |
| **LLM Orchestration** | Supervisor multiagente em LangGraph com workers locais e aprovação humana (Kuro Agentic Workflow); streaming, cancelamento e papéis configuráveis por preset (Kuro Tracker). |
| **Context Engineering** | Manifestos versionados como código (*Prompt-as-Code*) em 9 domínios, com anatomia fixa de 11 seções, 5 guardrails formais e registro do que foi medido; os manifestos são privados (Kuro Context Engine; [↳ Ver Estudo de Caso](https://github.com/Gabriel-nux/kuro-context-engine-showcase)). |
| **Zero-Data Egress** | Propriedade testada, não promessa: processamento 100% no cliente, cliente de IA que só aceita loopback e recusa proxy e redirecionamento (Kuro SaaS, Kuro Inventory Pricing, Kuro Tracker, Kuro Veil). |

## Projetos & Estudos de Caso

**Kuro SaaS** · [Arquitetura](https://github.com/Gabriel-nux/kuro-core-case-study)  
Ecossistema Edge/Cloud: ingestão em Polars com DLQ, processamento 100% no cliente e licenciamento Zero Trust por hardware (HMAC-SHA256)  
`81 testes` · `CI contra PostgreSQL real`

**Kuro Agentic Workflow** · [Arquitetura](https://github.com/Gabriel-nux/kuro-agentic-workflow-case-study)  
Agentes que vigiam e testam a infraestrutura do Kuro SaaS fora do caminho dos clientes: ferramentas tipadas via SSH, aprovação humana para ação destrutiva, Red Team em banco sintético  
`239 testes` · `benchmark próprio de modelos locais de 7 a 8B`

**Kuro Inventory Pricing** · [Arquitetura](https://github.com/Gabriel-nux/kuro-inventory-pricing-vitrine)  
Motor B2B on-premise de precificação com LLaMA 3.1 8B local: o modelo pede até ±30% e o código recalcula em centavos entre piso e teto de margem; executável com OTA assinada em Ed25519  
`488 testes` · `mutação 43/43` · `200 mil linhas em 5,5 s` · `0 preços fora da faixa em 20 mil casos`

**Kuro Tracker** · [Arquitetura](https://github.com/Gabriel-nux/kuro-tracker-showcase)  
Finanças pessoais offline: totais, projeção e anomalias são funções puras; o Llama 3 local só narra os números  
`210 testes` · `abertura de 9 s para 1 s medida`

**Forno & Código** · [Demo](https://gabriel-nux.github.io/Forno-e-C-digo/) · [Código](https://github.com/Gabriel-nux/Forno-e-C-digo)  
E-commerce full-stack no ar: React 19 + TypeScript estrito com FSD, API Flask em camadas com JWT, PostgreSQL no Neon  
`458 testes` · `Lighthouse 98–100 no celular`

**Kuro Fighter 2.0** · [Arquitetura](https://github.com/Gabriel-nux/kuro-fighter-case-study) · [Download v2.0.0](https://github.com/Gabriel-nux/kuro-fighter-case-study/releases/tag/v2.0.0)  
Jogo de luta 2D com motor híbrido próprio em Java 22+ e Java2D: simulação determinística em ponto fixo a 60 Hz separada do render HD, online UDP lockstep e replays determinísticos; 9 lutadores, 9 arenas com plataformas, 36 visuais, Modo História e Treino F1; distribuído com `kuro_data.pak` (SHA-256), ProGuard e instalador Inno Setup  
`0,0 B/frame` · `áudio 0 B` · `replay de 3,5 KB` · `1.304 testes Java + 92 Python` · `soak de 1.000 lutas`

**Kuro Context Engine** · [Arquitetura](https://github.com/Gabriel-nux/kuro-context-engine-showcase)  
Contexto versionado como sistema de controle de assistentes de código: manifesto lido antes de agir e atualizado com o que foi executado e medido; garantia vem de testes, CI e histórico do Git  
`9 domínios` · `11 seções obrigatórias` · `5 guardrails formais`

**Kart Lap Timer (ESP32 + Web 3D)** · [Estudo de caso](https://github.com/Gabriel-nux/kart-lap-timer-showcase) · [App 3D ao vivo](https://gabriel-nux.github.io/kart-lap-timer-showcase/)  
Cronômetro de kart GPS 100% embarcado em MicroPython: NEO-M8N a 10 Hz em UBX, cruzamento da linha por produto vetorial em inteiros de 10⁻⁷ grau e guia 3D com central no navegador que converte GIF em `.bin` igual byte a byte ao conversor em Python  
`401 testes Python` · `mutação 146/146` · `222 Vitest` · `18–40 draw calls` · `32/32 casos do tracks.json em Python e Zod`

**Flappy Drone** · [Arquitetura](https://github.com/Gabriel-nux/flappy-drone-case-study)  
Jogo acessível do projeto de extensão do SENAI, para pessoas com deficiência intelectual, com física escrita à mão em JavaFX  
`2,3 s de reação e 196 px de folga calibrados`

**Órbita (projeto pessoal)** · [Estudo de caso](https://github.com/Gabriel-nux/orbita-case-study)  
Utilitário de desktop que uso no dia a dia, em C#/.NET 10 WPF: skins declarativas em JSON sem código dentro, controle de mídia pelo WinRT GSMTC, notas e agenda em SQLite e mini-HUD de telemetria lido do MSI Afterburner  
`593 testes` · `69 MiB em repouso` · `menu radial p95 35,1 ms`

**Kuro Veil** · [Página do projeto](https://gabriel-nux.github.io/projeto/kuro-veil/) · [Código](https://github.com/Gabriel-nux/kuro-veil)  
CLI e console offline em Python, só com a biblioteca padrão, que mascaram dados pessoais e credenciais em logs, CSVs e dumps SQL antes de o texto sair da máquina e devolvem os originais depois; validação por dígito verificador, Luhn e Mod-97 e vault local por tarefa  
`2.618 testes` · `26 detectores, 40 no modo estrito` · `p95 de 27,2 ms em 50 KB` · `0 dependências em execução` · `zero egress verificado por AST`

**Portfólio Web** · [Ao vivo](https://gabriel-nux.github.io/) · [Código](https://github.com/Gabriel-nux/Gabriel-nux.github.io)  
React 19 e TypeScript estrito com Feature-Sliced Design verificada pelo Steiger 0.10 e Zod 4 `jitless` sob CSP estrita; aquário em ASCII renderizado por um shader WebGL2, câmera por capítulo ligada à rolagem e 113 competências ligadas aos 10 projetos  
`1 chamada de desenho por quadro` · `174 testes` · `axe-core 0 e CSP 0 em 3 larguras`

O que ainda não está provado fica escrito em cada estudo de caso (teste em dois PCs do Kuro Fighter, dados reais no Kuro Inventory Pricing, campo com o público no Flappy Drone, hardware físico no Kart Lap Timer, que ainda não rodou num ESP32 de verdade).

## Stack & Competências

| Domínio | Competências |
|---|---|
| **Arquitetura** | Edge & N-Tier, SaaS multi-tenant, padrão Supervisor (multiagente), reverse proxy e domínio próprio |
| **Back-end & Dados** | Python, Java, FastAPI (SSE), Flask, SQLAlchemy, Pydantic, asyncio, multithreading, API REST, Gunicorn · Polars (ETL com lazy evaluation), DLQ, Circuit Breaker · PostgreSQL 16 (particionamento, papéis de privilégio mínimo, migrações versionadas), SQLite, Neon · Databricks, Apache Spark / PySpark, Delta Lake (ACID, _delta_log, MERGE INTO, Time Travel, Liquid Clustering, DEEP CLONE), Medallion Architecture (Bronze/Silver/Gold), Unity Catalog (RBAC, Data Lineage, Column Masking LGPD) e SQL Warehouses (Photon) |
| **Domínio Aplicado (Seguros & Contabilidade)** | Modelagem contábil auditável, conciliação financeira, Write-Audit-Publish, fechamento mensal reproduzível e operações de seguros, SUSEP, FIP e LGPD |
| **Edge AI & Sistemas Determinísticos** | Ollama com Llama 3, LLaMA 3.1 8B e Qwen, LangGraph, Human-in-the-Loop, Claude API, Gemini API, LLaVA, LangChain, prompt engineering, benchmark de modelos locais, WhatsApp (Meta Cloud API), offline-first · funções puras testadas, ponto fixo, UDP lockstep, máquinas de estado, Java 25, C++ e Unreal Engine 5 |
| **Sistemas Embarcados** | MicroPython no ESP32, GPS u-blox em UBX-NAV-PVT, UART, I2C a 400 kHz e SPI, aritmética de ponto fixo contra `float32`, escrita atômica com `.bak`, compatibilidade de runtime verificada por AST (sem hardware físico ainda) |
| **Front-end & Computação Gráfica** | HTML, CSS, TypeScript estrito, React 19, Feature-Sliced Design + Steiger, Tailwind CSS v4, Vite, Zod 4 (jitless, sem `eval`), Motion, Zustand, TanStack Query · WebGL2 / GLSL, Three.js com PBR procedural e `InstancedMesh`, decodificador GIF89a e dither Bayer 4×4 no navegador, Canvas 2D, JavaFX, CustomTkinter, C# / .NET 10 com WPF e WinRT (GSMTC) · acessibilidade WCAG, Core Web Vitals · OpenCV, NumPy e Pillow com ffmpeg (exportador de GIF em ASCII deste perfil) |
| **AppSec** | Zero Trust, IAM e tokens, Privacy by Design (LGPD/GDPR), CSP sem `unsafe-eval`, CSRF, Argon2id, bcrypt, JWT, HMAC-SHA256, Ed25519, rate limiting, CORS, Zero-Data Egress, defesa contra prompt injection, Red Teaming, menor privilégio |
| **Testes & Qualidade** | pytest, unittest, xUnit (.NET), teste de mutação, Vitest e Testing Library, fuzzing de validadores, fuzz com oráculo independente, paridade Python ↔ TypeScript por fixture comum, testes contra PostgreSQL real, regressão de desempenho, Lighthouse, `axe-core`, análise estática (AST), pip-audit, npm audit, Chrome headless com Puppeteer (auditoria de axe, CSP e chamadas de desenho) |
| **Infraestrutura & Redes** | Docker Compose, Linux, SSH (ufw, fail2ban), GitHub Actions (CI/CD), Dependabot, PyInstaller (onefile e onedir) e PyArmor, instaladores próprios em Python, VirtualBox, Render, Supabase · TCP/IP, Cisco IOS (VLAN, ACL, roteamento) · C# (.NET Framework) em launcher desktop com servidor HTTP e `Range` 206 · Win32 / P/Invoke (bandeja, janelas em camadas, `WS_EX_NOACTIVATE`) e instalador Windows transacional com rollback |

## Contato
* **E-mail:** berlofaspike@gmail.com
* **LinkedIn:** [Gabriel Campos Berlofa](https://www.linkedin.com/in/gabriel-berlofa-b65a31431/)
* **Portfólio:** [gabriel-nux.github.io](https://gabriel-nux.github.io/)

<p align="center"><img src="./assets/banner_bottom_starry_south.gif" width="100%" alt="Noite Estrelada — Hemisfério Sul em ASCII" /></p>
