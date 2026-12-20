<h1 align="center">🚀 API 5º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-4-semestre.md">← Projeto anterior: 4º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
  &nbsp;|&nbsp;
  <a href="API-6-semestre.md">Próximo projeto: 6º Semestre →</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Empresarial:</strong><br>
  SIATT – Sistemas Integrados de Alto Teor Tecnológico
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br>
  <a href="https://github.com/23deFevereiro/FATEC-API-5-Semestre">23deFevereiro/API 5° semestre</a>
</p>

<table align="center">
  <tr><td><strong>Papel</strong></td><td>Desenvolvedor Fullstack</td></tr>
  <tr><td><strong>Equipe</strong></td><td>6 integrantes</td></tr>
  <tr><td><strong>Sprints</strong></td><td>3 sprints (16/03 a 31/05/2026)</td></tr>
  <tr><td><strong>Repositório</strong></td><td><a href="https://github.com/23deFevereiro/FATEC-API-5-Semestre">23deFevereiro/API 5º semestre</a></td></tr>
  <tr><td><strong>Escopo entregue por mim</strong></td><td>Modelagem de dados inicial, gráfico de horas por funcionário no projeto (endpoint, testes e componente), hooks de pre-commit que validam commits e branches, e integração do ReqTrack com o Jira.</td></tr>
  <tr><td><strong>Fora do meu escopo</strong></td><td>Condução do Scrum (Scrum Master: Davi Soares), ETL dos CSVs e os demais dashboards.</td></tr>
</table>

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
  <summary>📊 Gráfico de Horas por Funcionário</summary>
  <blockquote>
    Desenvolvi o gráfico de horas por funcionário na página do projeto: o service e as views no backend em Django, com testes, e o componente do gráfico no frontend em Vue.js.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem do Banco de Dados</summary>
  <blockquote>
    Fiz a modelagem de dados inicial da plataforma no PostgreSQL, base para as estruturas usadas pelos dashboards.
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
    Criei os hooks de pre-commit, no backend e no frontend, que validam o padrão das mensagens de commit e dos nomes de branch de toda a equipe, e ajustei os scripts de validação quando necessário.
  </blockquote>
</details>

<details>
  <summary>🤝 Apoio à Organização das Sprints</summary>
  <blockquote>
    Apoiei a organização das sprints e conduzi dailies quando o Scrum Master estava ausente, mantendo o acompanhamento das atividades previstas.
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
    Aprimorei minha experiência com Scrum ao apoiar a organização das sprints e conduzir dailies na ausência do Scrum Master.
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
    <td>Python / Django</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei o service e as views de horas por funcionário, com testes.</td>
  </tr>
  <tr>
    <td>Vue.js</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Criei o gráfico de horas por funcionário na página do projeto.</td>
  </tr>
  <tr>
    <td>Pandas / ETL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Acompanhei o tratamento dos CSVs feito pela equipe, sem implementar o ETL.</td>
  </tr>
  <tr>
    <td>PostgreSQL / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Fiz a modelagem de dados inicial da plataforma.</td>
  </tr>
  <tr>
    <td>Modelagem Dimensional</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Participei da organização dos dados em modelo estrela, com apoio da equipe.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Usei o ambiente em containers para desenvolver e testar.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★★</td>
    <td>Referência</td>
    <td>Criei os hooks de pre-commit que validam o padrão de commits e de branches de toda a equipe.</td>
  </tr>
  <tr>
    <td>ReqTrack / Jira</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Integrei o ReqTrack ao Jira para ligar os commits aos requisitos atendidos.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Apoiei a organização das sprints e conduzi dailies quando o Scrum Master estava ausente.</td>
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
    <td>Liderança</td>
    <td>Intermediário</td>
    <td>Conduzi dailies quando o Scrum Master estava ausente, mantendo o acompanhamento das tarefas da sprint.</td>
  </tr>
  <tr>
    <td>Comunicação</td>
    <td>Intermediário</td>
    <td>Usei a comunicação para apresentar à equipe o padrão de commits e de branches validado pelo pre-commit.</td>
  </tr>
  <tr>
    <td>Organização</td>
    <td>Avançado</td>
    <td>Defini o padrão de commits e branches que toda a equipe passou a seguir, com validação automática no pre-commit.</td>
  </tr>
  <tr>
    <td>Adaptabilidade</td>
    <td>Intermediário</td>
    <td>Alternei entre backend, frontend, modelagem e ferramentas de rastreio conforme a sprint pedia.</td>
  </tr>
  <tr>
    <td>Colaboração</td>
    <td>Intermediário</td>
    <td>Corrigi os scripts de validação de commits e de branches (#38, #41) para que funcionassem para toda a equipe.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-4-semestre.md">← Projeto anterior: 4º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
    <td width="33%" align="right"><a href="API-6-semestre.md">Próximo projeto: 6º Semestre →</a></td>
  </tr>
</table>
