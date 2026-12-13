<div align="center"> <a href="https://git.io/typing-svg"> <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=25&pause=1200&color=33FF33&center=true&vCenter=true&width=950&lines=Yuri+Sidney+Forjaz;Engenharia+de+Sistemas+a+Partir+dos+Primeiros+Princ%C3%ADpios;Arquitetura+Determin%C3%ADstica%2C+Baixo+N%C3%ADvel+%26+Sistemas+Cr%C3%ADticos;Modelagem+Matem%C3%A1tica%2C+F%C3%ADsica+e+Engenharia+de+Produ%C3%A7%C3%A3o" alt="Typing Animation"> </a> </div>

<div align="center" style="margin-top: 16px;"> <a href="mailto:ysidfor@gmail.com"> <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"> </a>     <a href="https://www.linkedin.com/in/yuri-sidney-forjaz-0431751b4"> <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"> </a> </div>

---

### Manifesto Técnico e Metodologia de Engenharia

Este repositório centraliza um ecossistema de engenharia construído sob uma premissa de longo prazo: **o domínio técnico profundo resulta da acumulação disciplinada de fundamentos ao longo de décadas, não da adoção superficial de frameworks transitórios.**

Toda arquitetura, biblioteca ou sistema documentado neste perfil segue quatro princípios operacionais:

1. **Dedução a Partir dos Primeiros Princípios:** Nenhum componente crítico é tratado como abstração opaca. Estruturas de dados, alocadores de memória, protocolos de rede, analisadores léxicos e integradores numéricos são deduzidos matematicamente e implementados a partir da especificação formal antes do uso de ferramentas de alto nível.
2. **Determinismo e Previsibilidade de Recursos:** Priorização de gerenciamento explícito de memória, execução *offline-first* / *local-first*, ausência de dependências ocultas e controle rigoroso de complexidade assintótica e modos de falha.
3. **Engenharia de Produção Aplicada ao Software:** Aplicação sistemática de eliminação de gargalos, padronização de processos, rastreabilidade de versões, auditoria de integridade e métricas de confiabilidade (MTBF / tolerância a falhas) no ciclo de desenvolvimento.
4. **Arquitetura Modular Extensível:** A organização dos repositórios é orientada por **domínios perenes de engenharia**, permitindo substituir, aposentar ou incorporar novas linguagens e ferramentas ao longo dos anos sem comprometer a estrutura histórica do acervo.

---

### Topologia Organizacional do Ecossistema

Para evitar acoplamento tecnológico e manter fronteiras claras entre ensino técnico, engenharia de software de produção e pesquisa científica, o ecossistema é particionado em quatro frentes independentes:

```text
github.com/yuri-sidney-forjaz (Perfil Mestre & Utilitários Independentes)
 ├── Organization: FORSYD-Academy   -> Currículo Técnico (T0–T25) e Implementações de Referência
 ├── Organization: FORSYD-Systems   -> Engenharia de Software, Dados, Compiladores e Infraestrutura
 └── Organization: FORSYD-Labs      -> Simulação Física, Embarcados, Controle e Pesquisa Operacional
```

<div align="center"> <a href="https://git.io/typing-svg"> <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=15&duration=300&pause=3000&color=00FFFF&center=true&vCenter=true&width=1050&lines=Roadmap+Incremental%3A+Cada+reposit%C3%B3rio+abaixo+corresponde+a+um+bloco+especificado+na+arquitetura+de+longo+prazo." alt="Nota Arquitetura" /> </a> </div> <br>

---

### 1. FORSYD Academy — Currículo Técnico e Primeiros Princípios (`T0`–`T25`)

Organização dedicada à estruturação de engenharia de sistemas em **26 Tiers (`T0` a `T25`)**, partindo da lógica formal e arquitetura de hardware até sistemas distribuídos, controle autônomo e engenharia de missão crítica.

| Repositório / ID | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `FORSYD-ACADEMY` | Governança & DAG | Arquitetura curricular completa (`T0`–`T25`), grafo acíclico de pré-requisitos, templates formais e controle de versionamento. | `Markdown` · `Git` | `Em execução` |
| `T0-LOG-01-boolean-alu` | Lógica & Circuitos | Álgebra booleana, mapas de Karnaugh, derivação a partir de portas `NAND` e ULA de 8 bits sem sinal simulada. | `Python (Stdlib)` | `Próximo` |
| `T0-NUM-01-ieee754-fixed` | Aritmética Binária | Complemento de dois, anatomia de ponto flutuante IEEE 754 (`NaN`, `Inf`, *subnormals*) e biblioteca de ponto fixo. | `Python` · `C` | `Especificado` |
| `T0-MEM-01-static-allocators` | Gestão de Memória | Modelos Von Neumann/Harvard, alinhamento, *endianness* e alocadores estáticos (`Arena` e `Pool`) em buffer bruto. | `C99` | `Especificado` |
| `T1-ARQ-01-risc16-emulator` | Arquitetura de CPU | Ciclo *Fetch-Decode-Execute*, registradores, interrupções, MMIO, montador (*Assembler*) e emulador RISC de 16 bits. | `C` · `Python` | `Especificado` |
| `T2-CMP-01-recursive-parser` | Compiladores | Análise léxica via autômatos finitos determinísticos (AFD), gramáticas BNF e construção de AST sem geradores externos. | `C` · `Rust` | `Especificado` |

<div align="center">

[![Acessar FORSYD Academy](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Academy-1F6FEB?style=for-the-badge&logo=github&logoColor=white)](https://www.google.com)

</div> <br>

---

### 2. FORSYD Systems — Engenharia de Software, Dados e Infraestrutura

Organização voltada ao desenvolvimento de sistemas determinísticos de alta integridade, motores de persistência em disco, protocolos de comunicação e arquiteturas distribuídas de produção.

| Repositório | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `local-first-storage-engine` | Engenharia de Dados | Motor de armazenamento em disco baseado em B-Trees, transações ACID, *Write-Ahead Logging* (WAL) e verificação CRC-32. | `C` · `Rust` | `Planejado` |
| `deterministic-binary-rpc` | Redes & Protocolos | Protocolo binário de serialização *zero-copy* sobre sockets brutos com detecção de corrupção e controle de fluxo. | `Rust` · `C` | `Planejado` |
| `linux-container-runtime` | Sistemas & SRE | Isolamento de processos e recursos via *namespaces*, *cgroups* e sistemas de arquivos em camadas no kernel Linux. | `C` · `Linux` | `Planejado` |
| `fault-tolerant-raft-node` | Sistemas Distribuídos | Implementação de consenso distribuído (Raft), replicação de logs determinísticos e tolerância a partições de rede. | `Rust` | `Planejado` |

<div align="center">

[![Acessar FORSYD Systems](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Systems-238636?style=for-the-badge&logo=github&logoColor=white)](https://www.google.com)

</div> <br>

---

### 3. FORSYD Labs — Simulação Física, Sistemas Embarcados e Pesquisa Operacional

Organização dedicada à convergência entre computação de baixo nível, modelagem matemática de sistemas físicos, controle em tempo real e otimização industrial.

| Repositório | Domínio | Especificação Técnica e Entregáveis | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `6dof-orbital-dynamics-sim` | Física Computacional | Integradores simpléticos e Runge-Kutta (RK4), álgebra de quatérnios, dinâmica de corpo rígido 6-DOF e mecânica orbital. | `C++` · `Python` | `Planejado` |
| `baremetal-riscv-rtos` | Tempo Real & Embarcados | Escalonador determinístico preemptivo, drivers MMIO e execução *bare-metal* emulado em QEMU/Renode sem alocação dinâmica. | `Rust (#![no_std])` · `C` | `Planejado` |
| `kalman-sensor-fusion` | Controle & Estimação | Filtros de Kalman Estendido (EKF) e Unscented (UKF) para fusão inercial e estimação de estado sob ruído estocástico. | `Python` · `C` | `Planejado` |
| `operations-research-solver` | Engenharia de Produção | Otimização linear, roteamento em grafos, balanceamento de capacidade e análise de confiabilidade de sistemas redundantes. | `Python` · `C` | `Planejado` |

<div align="center">

[![Acessar FORSYD Labs](https://img.shields.io/badge/-Acessar_Organiza%C3%A7%C3%A3o_FORSYD_Labs-8957E5?style=for-the-badge&logo=github&logoColor=white)](https://www.google.com)

</div> <br>

---

### 4. Ferramentas Independentes e Utilitários (Perfil Pessoal)

Projetos utilitários, motores locais de automação e ferramentas desenvolvidas para uso operacional imediato.

| Repositório | Escopo Técnico | Stack Base | Status |
| :--- | :--- | :--- | :--- |
| `curriculum-asset-organizer` | Automação em lote para classificação, renomeação padronizada e indexação estruturada de acervos documentais. | `Python` · `SQLite` | `Em uso local` |
| `local-assessment-engine` | Plataforma *offline-first* para aplicação de avaliações técnicas, renderização matemática e telemetria de desempenho. | `Python` · `SQLite` · `KaTeX` | `Em uso local` |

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
