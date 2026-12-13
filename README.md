<div align="center"> <a href="https://github.com/Yuri-Sidney-Forjaz"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=1400&color=58A6FF&center=true&vCenter=true&width=950&height=55&lines=Yuri+Sidney+Forjaz;Engenharia+de+Sistemas+a+Partir+dos+Primeiros+Princ%C3%ADpios;Arquitetura+Determin%C3%ADstica%2C+Baixo+N%C3%ADvel+%26+Sistemas+Cr%C3%ADticos;Modelagem+Matem%C3%A1tica%2C+F%C3%ADsica+e+Engenharia+de+Produ%C3%A7%C3%A3o" alt="Yuri Sidney Forjaz" /> </a> </div>

<div align="center"> <a href="mailto:ysidfor@gmail.com"> <img src="https://img.shields.io/badge/Email-ysidfor%40gmail.com-D14836?style=flat-square&labelColor=161B22&logo=gmail&logoColor=white" alt="Email" /> </a> <a href="https://www.linkedin.com/in/yuri-sidney-forjaz-0431751b4"> <img src="https://img.shields.io/badge/LinkedIn-Yuri%20Sidney%20Forjaz-0A66C2?style=flat-square&labelColor=161B22&logo=linkedin&logoColor=white" alt="LinkedIn" /> </a> <a href="https://github.com/FORSYD-Academy"> <img src="https://img.shields.io/badge/Academy-T0--T25-DA3633?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="FORSYD Academy" /> </a> <a href="https://github.com/FORSYD-Systems"> <img src="https://img.shields.io/badge/Systems-Software-238636?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="FORSYD Systems" /> </a> <a href="https://github.com/FORSYD-Labs"> <img src="https://img.shields.io/badge/Labs-Simula%C3%A7%C3%A3o-1F6FEB?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="FORSYD Labs" /> </a> <a href="https://github.com/FORSYD-Field"> <img src="https://img.shields.io/badge/Field-Sandbox-D29922?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="FORSYD Field" /> </a> </div>

<br>

### Diretriz Técnica e Metodologia de Engenharia

Este perfil centraliza um ecossistema técnico de longo prazo construído sob uma premissa objetiva: **o domínio sólido em engenharia resulta da acumulação disciplinada de fundamentos ao longo dos anos, não da adoção passageira de abstrações opacas.**

Toda arquitetura, biblioteca ou documentação mantida neste ecossistema segue quatro critérios operacionais:

1. **Dedução a Partir dos Primeiros Princípios:** Estruturas de dados, alocadores de memória, protocolos binários, analisadores léxicos e integradores numéricos são deduzidos matematicamente e implementados a partir da especificação formal antes do uso de ferramentas de alto nível.
2. **Determinismo e Previsibilidade de Recursos:** Priorização de gerenciamento explícito de memória, operação *offline-first* / *local-first*, ausência de dependências ocultas e controle rigoroso de complexidade assintótica e modos de falha.
3. **Engenharia de Produção Aplicada ao Ciclo de Vida:** Eliminação sistemática de gargalos, padronização estrutural, rastreabilidade de versões (`SemVer 2.0.0` e `CHANGELOG.md`) e auditoria de integridade.
4. **Arquitetura Modular Extensível:** Particionamento por **domínios perenes de engenharia**, permitindo evoluir, substituir ou incorporar linguagens e ferramentas ao longo das décadas sem comprometer o histórico do acervo.

---

### Topologia Organizacional do Ecossistema

Para manter fronteiras claras entre formação teórica, software determinístico, pesquisa científica e experimentação prática, o ecossistema é estruturado em quatro organizações especializadas vinculadas a este perfil mestre:

```text
github.com/Yuri-Sidney-Forjaz (Perfil Mestre & Coordenação do Ecossistema)
 ├── Organization: FORSYD-Academy   -> Currículo Técnico (T0–T25) e Implementações de Referência
 ├── Organization: FORSYD-Systems   -> Software Local-First, Persistência, Protocolos Binários e CLI
 ├── Organization: FORSYD-Labs      -> Simulação Física, DSP/SDR, Embarcados Bare-Metal e Controle
 └── Organization: FORSYD-Field     -> Estudos Dirigidos, Exercícios de Fixação e Protótipos Rápidos
```

> \[!NOTE\] **Construção Incremental:** Este ecossistema é um projeto plurianual em execução ativa a partir do `Tier 0`. Os repositórios listados abaixo representam o mapa oficial de cada organização e são publicados publicamente conforme atingem especificação e validação técnica.

---

### 1. FORSYD Academy — Currículo Técnico e Primeiros Princípios (`T0`–`T25`)

Organização dedicada à estruturação de engenharia de sistemas em **26 Tiers (`T0` a `T25`)**, partindo da lógica formal e arquitetura de hardware até sistemas distribuídos, controle autônomo e engenharia de missão crítica.

| Repositório / ID | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `FORSYD-ACADEMY` | Governança & DAG | Arquitetura curricular completa (`T0`–`T25`), grafo acíclico de pré-requisitos, templates formais e controle de versionamento. | `Markdown` · `Git` | `Em estruturação` |
| `T0-LOG-01` | Lógica & Circuitos | Álgebra booleana, mapas de Karnaugh, derivação a partir de portas `NAND` e ULA de 8 bits sem sinal simulada. | `Python (Stdlib)` | `Próximo` |
| `T0-NUM-01` | Aritmética Binária | Complemento de dois, anatomia de ponto flutuante IEEE 754 (`NaN`, `Inf`, *subnormals*) e biblioteca de ponto fixo. | `Python` · `C` | `Na fila` |
| `T0-MEM-01` | Gestão de Memória | Modelos Von Neumann/Harvard, alinhamento, *endianness* e alocadores estáticos (`Arena` e `Pool`) em buffer bruto. | `C99` | `Na fila` |
| `T1-ARQ-01` | Arquitetura de CPU | Ciclo *Fetch-Decode-Execute*, registradores, interrupções, MMIO, montador (*Assembler*) e emulador RISC de 16 bits. | `C` · `Python` | `Planejado` |
| `T2-CMP-01` | Compiladores | Análise léxica via autômatos finitos determinísticos (AFD), gramáticas BNF e construção de AST sem geradores externos. | `C` · `Rust` | `Planejado` |

<div align="center">

[![Acessar FORSYD Academy](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Academy-DA3633?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FORSYD-Academy)

</div> <br>

---

### 2. FORSYD Systems — Engenharia de Software, Dados e Infraestrutura

Organização voltada ao desenvolvimento de sistemas determinísticos de alta integridade, motores de persistência *local-first* em disco, protocolos binários e arquiteturas distribuídas.

| Repositório | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `local-assessment-core` | Educação & Dados | Motor *offline-first* para gestão de bancos de questões técnicas, renderização matemática e telemetria analítica. | `Python` · `SQLite` · `KaTeX` | `Em uso local` |
| `curriculum-asset-pipeline` | Automação CLI | Automação determinística em lote para classificação, normalização de nomes e indexação de acervos documentais. | `Python (Stdlib)` · `SQLite` | `Em uso local` |
| `static-arena-allocators` | Primitivas de Sistema | Biblioteca portátil de alocadores determinísticos (`Arena`, `Pool`, `Bump` e `Ring Buffer`) sem alocação dinâmica. | `C99/C11` | `Na fila` |
| `wal-crc-storage-lib` | Persistência em Disco | Escrita atômica em disco com *Write-Ahead Logging* (WAL), recuperação pós-falha e verificação `CRC-32`. | `C99` · `Rust` | `Especificado` |
| `zero-copy-binary-rpc` | Redes & Protocolos | Protocolo binário de enquadramento e serialização *zero-copy* sobre sockets brutos com detecção de corrupção. | `Rust` · `C` | `Planejado` |
| `raft-consensus-engine` | Sistemas Distribuídos | Núcleo determinístico de replicação de estado e consenso distribuído tolerante a partições de rede. | `Rust` | `Planejado` |

<div align="center">

[![Acessar FORSYD Systems](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Systems-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FORSYD-Systems)

</div> <br>

---

### 3. FORSYD Labs — Simulação Física, Sistemas Embarcados e Pesquisa Operacional

Organização dedicada à convergência entre computação de baixo nível, modelagem matemática de sistemas físicos, processamento de sinais, controle em tempo real e otimização industrial.

| Repositório | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `symplectic-ode-integrators` | Cálculo Numérico | Integradores numéricos (Euler simplético, Velocity Verlet, RK4) com monitoramento de conservação de energia. | `C99` · `Python` | `Na fila` |
| `rigidbody-6dof-orbital-sim` | Física Computacional | Dinâmica de corpo rígido 6-DOF, álgebra de quatérnios unitários e propagação orbital de N corpos. | `C++` · `Python` | `Planejado` |
| `baremetal-riscv-rtos` | Tempo Real & Embarcados | Escalonador determinístico preemptivo *bare-metal* sem alocação dinâmica, validado em emulação QEMU/Renode. | `Rust (#![no_std])` · `C` | `Planejado` |
| `kalman-inertial-fusion` | Controle & Estimação | Filtros de Kalman Linear, Estendido (EKF) e Unscented (UKF) para fusão inercial e estimação sob ruído estocástico. | `C99` · `Python` | `Planejado` |
| `operations-research-solver` | Engenharia de Produção | Programação linear (Simplex), fluxo máximo em redes e análise de confiabilidade de sistemas redundantes (`MTBF`). | `Python` · `C` | `Planejado` |

<div align="center">

[![Acessar FORSYD Labs](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Labs-1F6FEB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FORSYD-Labs)

</div> <br>

---

### 4. FORSYD Field — Prática, Estudos Dirigidos e Protótipos Pessoais

Campo de treinamento contínuo para consolidação técnica através de exercícios de fixação (*drills* e *katas*), estudos dirigidos a partir de literatura técnica e protótipos utilitários.

| Repositório | Escopo Técnico | Stack Base | Status |
| :--- | :--- | :--- | :--- |
| `logic-math-physics-drills` | Listas de exercícios de fixação em lógica formal, matemática discreta, cálculo e física. | `Python` · `Markdown` | `Em uso` |
| `personal-scripts-and-utils` | Scripts utilitários para automação de rotina no Windows/Linux, organização de arquivos e produtividade. | `Python` · `PowerShell` · `Bash` | `Em uso` |
| `algorithms-and-ds-katas` | Resolução de problemas de algoritmos, estruturas de dados e desafios clássicos de programação. | `C` · `Python` · `Rust` | `Na fila` |
| `continuing-education-labs` | Laboratórios práticos, implementações e notas técnicas de formação continuada e graduação. | `Diversas` | `Na fila` |

<div align="center">

[![Acessar FORSYD Field](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Field-D29922?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FORSYD-Field)

</div> <br>

---

### Perfil Interdisciplinar e Formação Acadêmica

Minha formação combina a arquitetura de hardware e software da **Engenharia da Computação**, a visão sistêmica de processos e otimização da **Engenharia de Produção**, o rigor analítico da **Física** e da **Matemática** e a estruturação metodológica da **Pedagogia**. Essa interseção permite projetar sistemas computacionais fundamentados fisicamente, matematicamente verificáveis e documentados com clareza estrutural.

| Grau | Curso | Instituição | Status |
| :--- | :--- | :--- | :--- |
| **Bacharelado** | **Engenharia de Produção** | UNIVESP (Pública) | *Em andamento (2026 – 2029)* |
| **Bacharelado** | **Engenharia da Computação** | UNIVESP (Pública) | *Concluído (2026)* |
| **Bacharelado** | **Tecnologia da Informação** | UNIVESP (Pública) | *Concluído (2023)* |
| **Licenciatura** | **Física** | Unifran | *Concluído (2026)* |
| **Licenciatura** | **Matemática** | Unifran | *Em andamento (2024 – 2028)* |
| **Licenciatura** | **Pedagogia** | Unifran | *Concluído (2025)* |

---

### Matriz Tecnológica (Extensível por Camada Arquitetural)

Organizada por função técnica para permitir substituição ou adição de ferramentas ao longo do tempo sem alterar a estrutura do perfil:

* **Linguagens de Sistema & Núcleo:** <p> <img src="https://img.shields.io/badge/C\_(C99/C11)-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C"/> <img src="https://img.shields.io/badge/Rust\_(no__std)-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Assembly\_(RISC--V/x86)-4D4D4D?style=for-the-badge&logo=assemblyscript&logoColor=white" alt="Assembly"/> </p>

* **Dados, Infraestrutura & Virtualização:** <p> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white" alt="QEMU"/> </p>

* **Controle de Versão, Modelagem & Documentação Formal:** <p> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/> <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX"/> <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown"/> </p>

---

<div align="center"> <sub><i>"Aut inveniam viam aut faciam."</i> — Engenharia orientada a fundamentos e acumulação incremental.</sub> </div>
