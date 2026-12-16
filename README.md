[readme_md.md](https://github.com/user-attachments/files/36411418/readme_md.md)
# Estudo de Caso (Parte 2): Defesa Arquitetural e ADRs

Estudo de caso teórico e de modelagem (100% conceitual, sem código) aprofundando a escolha de estilos arquiteturais para três sistemas — **E-commerce**, **App Bancário** e **Jogo Multiplayer** — com refinamento de requisitos não-funcionais (RNFs), atributos de qualidade (**ISO/IEC 25010**), registros de decisão arquitetural (**ADRs**), simulação de crise e defesa executiva para *stakeholders*.

## Estrutura do Repositório

* `README.md`: Visão consolidada da Parte 2, RNFs priorizados, ADRs, simulação de crise e reflexão arquitetural.
* `docs/estudo-de-caso-parte-2-adrs.pdf`: Documento completo da defesa arquitetural e ADRs.
* `adr/`: Registros individuais de decisão arquitetural (`adr-001-ecommerce.md`, `adr-002-app-bancario.md`, `adr-003-jogo-multiplayer.md`).
* `slides/`: Apresentação em PDF / slides para a defesa oral (incluindo visão C4 Model e simulação de crise).

---

## Parte 1 – Refinamento dos RNFs e Atributos de Qualidade (ISO 25010)

| Sistema | RNFs Priorizados | Atributo Principal (ISO 25010) | Foco da Priorização |
| :--- | :--- | :--- | :--- |
| **E-commerce** | **1.** Escalabilidade elástica e tolerância a falhas<br>**2.** Desempenho de leitura e consistência eventual<br>**3.** Consistência estrita em vitrines | **Confiabilidade / Disponibilidade** e **Escalabilidade** | Absorver picos (ex.: *Black Friday*) e isolar falhas sem derrubar vendas. |
| **App Bancário** | **1.** Segurança extrema, consistência forte (ACID) e auditoria<br>**2.** Disponibilidade e previsibilidade<br>**3.** Fragmentação independente | **Segurança** (integridade, confidencialidade e rastreabilidade) | Impedir inconsistência de saldos, fraudes e falhas regulatórias. |
| **Jogo Multiplayer** | **1.** Latência ultrabaixa, tempo real e sincronização de estado<br>**2.** Estabilidade de sessão e reconexão<br>**3.** Consistência forte em dados não críticos | **Desempenho** (eficiência temporal) | Manter resposta imediata e estado sincronizado durante partidas ativas. |

---

## Parte 2 – Architecture Decision Records (ADRs)

### ADR-001: E-commerce — Microsserviços (com Comunicação Assíncrona por Eventos)
* **Contexto:** O e-commerce lida com picos concentrados de acesso em campanhas e datas promocionais, com áreas distintas (catálogo, carrinho, pedidos, pagamentos e notificações) evoluindo em ritmos e equipes próprias.
* **Decisão:** Adotar o estilo de **Microsserviços** com comunicação assíncrona por eventos entre domínios.
* **Status:** Aceito.
* **Consequências:**
  * **Prós:** Escalabilidade independente dos serviços sob maior pressão, autonomia de *deploy* por equipe e isolamento de falhas em módulos secundários.
  * **Contras:** Maior complexidade operacional, de rede e de observabilidade distribuída, além da necessidade de lidar com consistência eventual.

### ADR-002: App Bancário — Monolito Modular
* **Contexto:** O aplicativo bancário exige integridade estrita de contas e lançamentos financeiros, segurança rigorosa, trilha de auditoria completa e operações transacionais coesas.
* **Decisão:** Adotar um **Monolito Modular** com fronteiras de domínio explícitas e transações ACID centralizadas.
* **Status:** Aceito.
* **Consequências:**
  * **Prós:** Consistência forte (ACID) mais simples de garantir, segurança e auditoria centralizadas e menor sobrecarga operacional inicial.
  * **Contras:** Exige disciplina constante da equipe para evitar acoplamento entre módulos e coordenação cuidadosa de *release* no núcleo.

### ADR-003: Jogo Multiplayer — Cliente-Servidor em Tempo Real
* **Contexto:** Partidas multiplayer exigem troca contínua de ações e atualização rápida de estado entre jogadores simultâneos, onde atrasos perceptíveis degradam a experiência competitiva.
* **Decisão:** Adotar o estilo **Cliente-Servidor em Tempo Real** com conexões persistentes (WebSocket/UDP) e servidor de partida autoritativo apoiado por estado rápido em memória.
* **Status:** Aceito.
* **Consequências:**
  * **Prós:** Latência baixa, sincronização ágil do estado da partida e validação autoritativa contra trapaças.
  * **Contras:** Exige gestão de sessões ativas, balanceamento de carga para conexões contínuas e tratamento de quedas de rede.

---

## Parte 3 – Síntese da Apresentação, C4 Model e Simulação de Crise

* **Visão de Alto Nível (C4 Model):** Os slides apresentam a visão de contexto e containers/serviços de cada sistema, destacando atores, canais de comunicação e pontos de armazenamento/cache.
* **Simulação de Crise — "O que acontece se o sistema crescer 10x em 1 mês?":**
  * **E-commerce:** Aguenta bem se *auto-scaling*, filas e isolamento de recursos estiverem ativos; exige atenção a bancos compartilhados e gateways externos durante o pico.
  * **App Bancário:** Sustenta leituras com réplicas e cache, mas exige atenção a *locks*, I/O de escrita transacional e evolução modular sob alto volume de transações.
  * **Jogo Multiplayer:** Exige multiplicar instâncias de servidores de partida e balancear salas para evitar filas de *matchmaking* ou aumento de latência.

---

## Parte 4 – Reflexão: Importância do ADR e Defesa para Stakeholders

Registrar uma decisão arquitetural em um **ADR** é tão importante quanto o diagrama porque o diagrama mostra **como** as partes se conectam hoje, enquanto o ADR preserva o **porquê** daquela escolha, o contexto do negócio e os *trade-offs* aceitos. Sem esse registro, equipes futuras podem desfazer decisões importantes sem entender os riscos envolvidos ou repetir discussões antigas.

Ao defender uma escolha técnica para *stakeholders* focados em **dinheiro e prazos**, o argumento deve traduzir a arquitetura em impacto de negócio: mostrar como a decisão protege a receita e evita prejuízos ou multas (segurança e consistência no banco, escalabilidade nos picos do e-commerce), como controla custos de infraestrutura e como respeita o *time-to-market* alinhando a complexidade técnica ao tamanho e à maturidade da equipe.
