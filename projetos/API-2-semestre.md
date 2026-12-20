<h1 align="center">🚀 API 2º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-1-semestre.md">← Projeto anterior: 1º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
  &nbsp;|&nbsp;
  <a href="API-3-semestre.md">Próximo projeto: 3º Semestre →</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Acadêmico:</strong><br>
  FATEC São José dos Campos - Prof. Jessen Vidal
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br> 
  <a href="https://github.com/API-2-Semestre/API-FATEC-2-SEM.-2024">CyberNexus/API 2° semestre</a>
</p>

<table align="center">
  <tr><td><strong>Papel</strong></td><td>Desenvolvedor</td></tr>
  <tr><td><strong>Equipe</strong></td><td>5 integrantes</td></tr>
  <tr><td><strong>Sprints</strong></td><td>4 sprints (1 a 4)</td></tr>
  <tr><td><strong>Repositório</strong></td><td><a href="https://github.com/API-2-Semestre/API-FATEC-2-SEM.-2024">CyberNexus/API 2º semestre</a></td></tr>
  <tr><td><strong>Escopo entregue por mim</strong></td><td>Regras de negócio em Java (datas das sprints, bloqueio de critérios, pontuações negativas, botões de sprint), ajustes de telas JavaFX, participação na modelagem e geração do executável .jar.</td></tr>
  <tr><td><strong>Fora do meu escopo</strong></td><td>Condução do Scrum (Scrum Master: Victor Souza) e a maior parte das telas, feitas por outros integrantes.</td></tr>
</table>

<p align="center"><img src="../imagens/api2.png" alt="Capa" style="width:700px;height:400px;"></p>

---

## 📌 Resumo do Projeto

> **PACER** — sistema desktop para avaliação de desempenho de alunos em projetos organizados por sprints. A plataforma permite que professores gerenciem turmas, grupos e critérios de avaliação, enquanto os alunos acompanham suas pontuações e histórico de desempenho.

---

## ⚠️ Problema

> A ausência de uma ferramenta padronizada para gerenciar avaliações de grupos ao longo das sprints dificultava o acompanhamento do desempenho dos alunos. O processo manual tornava mais trabalhoso registrar pontuações, consultar históricos e gerar relatórios.

---

## 💡 Solução

> Desenvolvimento de uma aplicação desktop em Java, com interface gráfica em JavaFX e persistência de dados em MySQL. O sistema disponibiliza ambientes para professores e alunos, permitindo gerenciar turmas, grupos, critérios de avaliação, pontuações por sprint e relatórios.

**Funcionalidades:**
- Login e controle de acesso por perfil.
- Cadastro e gerenciamento de turmas, alunos e grupos.
- Cadastro e gerenciamento de critérios de avaliação.
- Registro de pontuações por sprint.
- Consulta ao histórico de avaliações.
- Geração de relatórios em CSV.

---

## 🛠 Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/JavaFX-3776AB?style=for-the-badge">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
</p>

- **Java:** linguagem principal utilizada no desenvolvimento da aplicação e implementação das regras de negócio com orientação a objetos.
- **JavaFX:** utilizado na construção das interfaces gráficas desktop, telas, modais e componentes visuais.
- **MySQL:** banco de dados relacional utilizado para armazenar usuários, turmas, grupos, critérios e pontuações.
- **Scene Builder:** ferramenta auxiliar para construção visual dos layouts FXML utilizados pelo JavaFX.
- **Figma:** utilizado na prototipação das telas antes da implementação.
- **Git/GitHub:** utilizados para versionamento do código e colaboração entre os integrantes, com organização por branches de sprint.


---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do PACER, atuei como **Desenvolvedor**, contribuindo com regras de negócio em Java, ajustes nas telas JavaFX, modelagem do banco de dados e empacotamento da aplicação.


<details>
  <summary>⚙️ Implementação das Regras de Negócio</summary>
  <blockquote>
    Desenvolvi funcionalidades no backend em Java, incluindo validações de datas das sprints, bloqueio de critérios após o encerramento da primeira sprint, impedimento de pontuações negativas e controle de disponibilidade dos botões de sprint conforme o andamento do projeto.
  </blockquote>
</details>

<details>
  <summary>🖥️ Desenvolvimento das Interfaces com JavaFX</summary>
  <blockquote>
    Contribuí para a construção das telas e componentes visuais da aplicação, realizando ajustes de interface e implementando elementos como dropdowns e barras de rolagem nas listagens de critérios e sprints.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem do Banco de Dados</summary>
  <blockquote>
    Participei da elaboração da modelagem do banco de dados, contribuindo para a definição das tabelas, relacionamentos entre entidades e criação dos diagramas MER documentados no repositório.
  </blockquote>
</details>

<details>
  <summary>📦 Empacotamento da Aplicação</summary>
  <blockquote>
    Fiquei responsável pela geração do executável `.jar`, configurando o empacotamento da aplicação e verificando a inclusão das dependências necessárias para sua distribuição.
  </blockquote>
</details>

<details>
  <summary>🤝 Integração com as Telas da Equipe</summary>
  <blockquote>
    Integrei as minhas regras de negócio às telas desenvolvidas por outros dois integrantes e ajustei as classes de modelo quando a estrutura do banco mudou, sem gerar retrabalho nas telas.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>☕ Programação Orientada a Objetos</summary>
  <blockquote>
    Aprofundei meus conhecimentos em orientação a objetos com Java, aplicando a organização de classes e responsabilidades na construção de uma aplicação desktop.
  </blockquote>
</details>

<details>
  <summary>🖥️ Desenvolvimento de Interfaces Desktop</summary>
  <blockquote>
    Aprendi a construir interfaces gráficas com JavaFX, trabalhando com componentes visuais, layouts, navegação entre telas e integração com as regras de negócio.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem de Banco de Dados</summary>
  <blockquote>
    Desenvolvi uma compreensão mais prática sobre modelagem relacional, definição de entidades, relacionamentos e estruturação de dados para atender às funcionalidades de um sistema.
  </blockquote>
</details>

<details>
  <summary>📦 Distribuição de Aplicações Java</summary>
  <blockquote>
    Aprendi sobre o processo de empacotamento de aplicações Java em arquivos `.jar`, considerando dependências e preparação do sistema para execução fora do ambiente de desenvolvimento.
  </blockquote>
</details>

<details>
  <summary>🔄 Metodologia Ágil e Scrum</summary>
  <blockquote>
    Aprimorei minha experiência com Scrum ao participar das quatro sprints como desenvolvedor, planejando as minhas tarefas pelo backlog de cada sprint e entregando as regras de negócio dentro do prazo.
  </blockquote>
</details>

---


## 🏆 Competências Desenvolvidas

### 🧠 Hard Skills

> **Escala (Taxonomia de Bloom adaptada):** ★☆☆☆☆ Ouvi falar (lembrar) → ★★☆☆☆ Entendi (compreender) → ★★★☆☆ Sei fazer com ajuda (aplicar) → ★★★★☆ Sei fazer com autonomia (aplicar) → ★★★★★ Referência (defino o padrão e oriento os outros)


<table align="center">
  <tr>
    <th width="270px">Tecnologia/Método</th>
    <th width="85px">Nota</th>
    <th width="200px">Classificação</th>
    <th width="200px">Onde Apliquei</th>
  </tr>
  <tr>
    <td>Java</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei regras de negócio e validações, como o bloqueio de critérios após a primeira sprint.</td>
  </tr>
  <tr>
    <td>JavaFX</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Ajustei telas e implementei dropdowns e barras de rolagem nas listagens de critérios e sprints.</td>
  </tr>
  <tr>
    <td>MySQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Participei da modelagem e da persistência dos dados de turmas, grupos, critérios e pontuações.</td>
  </tr>
  <tr>
    <td>Scene Builder</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Usei o editor visual para ajustar os layouts FXML das telas.</td>
  </tr>
  <tr>
    <td>Modelagem MER</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Defini entidades e relacionamentos nos diagramas MER documentados no repositório.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Trabalhei com branches por sprint e integrei as minhas regras às telas dos colegas.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Participei das quatro sprints como desenvolvedor e, durante um período, conduzi as dailys. O backlog de cada sprint está documentado no repositório.</td>
  </tr>
</table>


### 🤝 Soft Skills



> **Níveis das soft skills:** Básico (pratico quando a situação pede) → Intermediário (pratico com consistência e com evidência no projeto) → Avançado (conduzo outras pessoas nessa competência)

<table align="center">
  <tr>
    <th width="180px">Habilidade</th>
    <th width="120px">Nível</th>
    <th width="350px">Aplicação no Projeto</th>
  </tr>
  <tr>
    <td>Visão Sistêmica</td>
    <td>Intermediário</td>
    <td>Atuei no backend, nas telas e no banco, e entendi como uma mudança de regra afetava as três camadas.</td>
  </tr>
  <tr>
    <td>Atenção aos Detalhes</td>
    <td>Intermediário</td>
    <td>Implementei validações e regras de negócio para evitar pontuações inválidas e comportamentos inesperados.</td>
  </tr>
  <tr>
    <td>Trabalho em Equipe</td>
    <td>Intermediário</td>
    <td>Integrei as minhas regras de negócio às telas feitas por outros dois integrantes e ajustei as classes de modelo quando o banco mudou, sem retrabalho nas telas.</td>
  </tr>
  <tr>
    <td>Proatividade</td>
    <td>Intermediário</td>
    <td>Assumi a geração do executável .jar e a conferência das dependências para a entrega final.</td>
  </tr>
  <tr>
    <td>Organização</td>
    <td>Intermediário</td>
    <td>Planejei as minhas tarefas de acordo com o backlog de cada uma das quatro sprints.</td>
  </tr>
  <tr>
    <td>Gestão do Tempo</td>
    <td>Intermediário</td>
    <td>Entreguei as regras de negócio dentro do prazo de cada sprint.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-1-semestre.md">← Projeto anterior: 1º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
    <td width="33%" align="right"><a href="API-3-semestre.md">Próximo projeto: 3º Semestre →</a></td>
  </tr>
</table>
