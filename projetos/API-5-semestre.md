<h1 align="center">🚀 API 3º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-3-semestre.md">← Projeto anterior: 4º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
  &nbsp;|&nbsp;
  <a href="API-5-semestre.md">Próximo projeto: 6º Semestre →</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Empresarial:</strong><br>
  SIATT – Sistemas Integrados de Alto Teor Tecnológico
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br>
  <a href="https://github.com/23deFevereiro/FATEC-API-5-Semestre">23deFevereiro/API 5° semestre</a>
</p>

<p align="center"><img src="../imagens/api5.png" alt="Capa" style="width:700px;height:400px;"></p>

---

## 📌 Resumo do Projeto

> **Lunae – Plataforma Analítica para Gestão de Projetos** — solução desenvolvida para integrar, processar e visualizar dados relacionados aos projetos e programas da SIATT. A plataforma transforma arquivos CSV em informações estruturadas e disponibiliza dashboards interativos para acompanhamento de custos, materiais, compras, estoque e horas técnicas.


---

## ⚠️ Problema

> As informações relacionadas a projetos, programas, compras, materiais, estoque, tarefas e horas trabalhadas estavam distribuídas em diferentes tabelas e sistemas. Essa fragmentação dificultava a consolidação dos dados, o acompanhamento dos custos e a análise dos recursos utilizados, prejudicando a obtenção de indicadores para apoiar decisões gerenciais.


---

## 💡 Solução

> Desenvolvimento do Lunae, uma plataforma analítica que importa arquivos CSV, realiza processos de ETL e armazena os dados em um banco PostgreSQL estruturado em modelo dimensional estrela. A solução disponibiliza dashboards com gráficos, indicadores e filtros para análise dos recursos utilizados nos projetos e programas.

**Funcionalidades:**
- Importação de arquivos CSV.
- Tratamento e transformação dos dados.
- Armazenamento em modelo dimensional estrela.
- Dashboards com gráficos e indicadores.
- Filtros para análise de custos, materiais, compras e horas técnicas.
- Integração com ferramentas de rastreabilidade de requisitos.

---

## 🛠 Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
</p>

- **Vue.js:** utilizado no frontend para construção de componentes reutilizáveis e dashboards interativos.
- **Django / Django REST Framework:** utilizados no backend para implementação da API REST, regras de processamento, consultas e comandos de ETL.
- **PostgreSQL:** utilizado para persistência dos dados analíticos, organizados em modelo dimensional estrela.
- **Pandas:** utilizado na leitura, tratamento, correção e transformação dos arquivos CSV.
- **Docker:** utilizado para padronizar o ambiente de desenvolvimento e facilitar a execução dos serviços.
- **Figma:** utilizado para prototipação e planejamento visual das interfaces.
- **Swagger:** utilizado na documentação e consulta dos endpoints da API.
- **Git/GitHub:** utilizados no versionamento e colaboração entre os integrantes.
- **Slack:** utilizado na comunicação com a empresa parceira.

---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do Lunae, atuei como **Desenvolvedor Fullstack**, realizando atividades de ponta a ponta, desde a implementação das funcionalidades no backend até sua integração e apresentação no frontend.

<details>
  <summary>📊 Desenvolvimento dos Dashboards</summary>
  <blockquote>
    Desenvolvi gráficos e componentes para os dashboards analíticos utilizando Vue.js, integrando as interfaces aos dados processados e disponibilizados pelo backend em Django.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem do Banco de Dados</summary>
  <blockquote>
    Participei da modelagem lógica do banco de dados PostgreSQL, contribuindo para a organização das estruturas utilizadas pela plataforma e para a disponibilização das informações analíticas.
  </blockquote>
</details>

<details>
  <summary>🔗 Integração do ReqTrack com Jira</summary>
  <blockquote>
    Fiquei responsável pela implementação e integração do ReqTrack, ferramenta utilizada para rastreabilidade de requisitos. A integração com o Jira permitiu relacionar os commits realizados pela equipe aos requisitos atendidos, facilitando o acompanhamento das implementações e das entregas.
  </blockquote>
</details>

<details>
  <summary>⚙️ Padronização com Pre-commit</summary>
  <blockquote>
    Implementei o uso de pre-commit no ambiente de desenvolvimento do Visual Studio Code, contribuindo para estabelecer mecanismos de padronização dos commits e da criação de branches pela equipe.
  </blockquote>
</details>

<details>
  <summary>🤝 Atuação como Scrum Master</summary>
  <blockquote>
    Em determinado período do projeto, desempenhei o papel de Scrum Master, conduzindo reuniões de Daily e Sprint Planning em conjunto com o Product Owner. Essa atuação envolveu a organização e o alinhamento das atividades previstas para as sprints.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>📊 Processos de ETL e Análise de Dados</summary>
  <blockquote>
    Aprofundei minha compreensão sobre processos de extração, tratamento e transformação de dados, entendendo como informações provenientes de arquivos CSV podem ser preparadas para consultas e análises.
  </blockquote>
</details>

<details>
  <summary>⭐ Modelagem Dimensional</summary>
  <blockquote>
    Desenvolvi conhecimentos sobre modelagem dimensional, especialmente a organização de dados em tabelas fato e dimensão, compreendendo como essa estrutura facilita consultas e análises gerenciais.
  </blockquote>
</details>

<details>
  <summary>📈 Desenvolvimento de Dashboards Analíticos</summary>
  <blockquote>
    Aprendi a transformar dados processados em gráficos, indicadores e filtros interativos, considerando as necessidades de análise dos usuários da plataforma.
  </blockquote>
</details>

<details>
  <summary>🔗 Rastreabilidade de Requisitos</summary>
  <blockquote>
    Compreendi a importância de relacionar requisitos às implementações realizadas, utilizando ferramentas de integração para acompanhar o histórico das alterações e a evolução das entregas.
  </blockquote>
</details>

<details>
  <summary>⚙️ Padronização do Desenvolvimento</summary>
  <blockquote>
    Aprendi a utilizar mecanismos de automação e padronização no fluxo de desenvolvimento, contribuindo para manter maior consistência nos commits e na organização das branches.
  </blockquote>
</details>

<details>
  <summary>🔄 Gestão Ágil de Projetos</summary>
  <blockquote>
    Aprimorei minha experiência com Scrum ao conduzir reuniões de planejamento e acompanhamento, alinhando as atividades da equipe com as prioridades definidas junto ao Product Owner.
  </blockquote>
</details>

---


## 🏆 Competências Desenvolvidas

### 🧠 Hard Skills

> **Escala (Taxonomia de Bloom adaptada):** ★☆☆☆ Ouvi falar (lembrar) → ★★☆☆ Entendi → ★★★☆ Sei fazer com ajuda (aplicar) → ★★★★ Sei fazer com autonomia (aplicar)


<table align="center">
  <tr>
    <th width="270px">Tecnologia/Método</th>
    <th width="85px">Nota</th>
    <th width="200px">Classificação</th>
    <th width="200px">Onde Apliquei</th>
  </tr>
  <tr>
    <td>Python / Django</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Desenvolvimento backend, APIs, regras de negócio e processamento de dados.</td>
  </tr>
  <tr>
    <td>Vue.js</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Construção de interfaces e gráficos para os dashboards.</td>
  </tr>
  <tr>
    <td>Pandas / ETL </td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Tratamento e transformação dos arquivos CSV.</td>
  </tr>
  <tr>
    <td>PostgreSQL  / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Modelagem lógica e organização dos dados analíticos.</td>
  </tr>
  <tr>
    <td>Modelagem Dimensional</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Organização dos dados em modelo estrela.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Configuração e padronização do ambiente de desenvolvimento.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Versionamento de código, organização de branches e colaboração no desenvolvimento.</td>
  </tr>
  <tr>
    <td>Requirements Track / Jira</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Integração e rastreabilidade de requisitos e commits. Padronização do fluxo de commits e branches.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Organização do backlog e facilitação das cerimônias da equipe - Daily, planning, review</td>
  </tr>
</table>


### 🤝 Soft Skills


<table align="center">
  <tr>
    <th width="200px">Habilidade</th>
    <th width="350px">Aplicação no Projeto</th>
  </tr>
  <tr>
    <td>Liderança </td>
    <td>Desenvolvida durante a atuação como Scrum Master, conduzindo reuniões e auxiliando no alinhamento das atividades.</td>
  </tr>
  <tr>
    <td>Comunicação </td>
    <td>Fundamental para facilitar o diálogo entre a equipe e o Product Owner durante o planejamento das sprints.</td>
  </tr>
  <tr>
    <td>Organização </td>
    <td>Exercitada na condução das reuniões, estruturação das atividades e padronização do fluxo de desenvolvimento.</td>
  </tr>
  <tr>
    <td>Adaptabilidade </td>
    <td>Necessária para atuar em diferentes frentes, incluindo desenvolvimento Fullstack, banco de dados, integrações e Scrum.</td>
  </tr>
  <tr>
    <td>Colaboração  </td>
    <td>Importante para alinhar as implementações individuais às necessidades da equipe e às entregas do projeto.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-3-semestre.md">← Projeto anterior: 3º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
    <td width="33%" align="right"><a href="API-5-Semestre.md">Próximo projeto: 5º Semestre →</a></td>
  </tr>
</table>