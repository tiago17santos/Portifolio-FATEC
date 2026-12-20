<h1 align="center">🚀 API 3º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-2-semestre.md">← Projeto anterior: 2º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
  &nbsp;|&nbsp;
  <a href="API-4-semestre.md">Próximo projeto: 4º Semestre →</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Empresarial:</strong><br>
  ALTAVE
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br>
  <a href="https://github.com/Vortek-API/API3Sem">VORTEK/API 3° semestre</a>
</p>

<table align="center">
  <tr><td><strong>Papel</strong></td><td>Desenvolvedor Fullstack</td></tr>
  <tr><td><strong>Equipe</strong></td><td>8 integrantes</td></tr>
  <tr><td><strong>Sprints</strong></td><td>3 sprints (1 a 3)</td></tr>
  <tr><td><strong>Repositório</strong></td><td><a href="https://github.com/Vortek-API/API3Sem">VORTEK/API 3º semestre</a></td></tr>
  <tr><td><strong>Escopo entregue por mim</strong></td><td>Endpoints de empresas e profissionais (busca, cadastro, exclusão, DTOs, foto do colaborador), edição de pontos com justificativa, filtros e ordenação, exportação de relatórios em PDF e CSV e container do MySQL.</td></tr>
  <tr><td><strong>Fora do meu escopo</strong></td><td>Tela de dashboards e autenticação, feitas por outros integrantes.</td></tr>
</table>

<p align="center"><img src="../imagens/api3.png" alt="Capa" style="width:700px;height:400px;"></p>

---

## 📌 Resumo do Projeto

> **TimeSync - Sistema de Ponto** — aplicação web para controle de jornada de trabalho de colaboradores de empresas terceirizadas. A plataforma permite gerenciar empresas e profissionais, registrar pontos, consultar históricos, gerar relatórios e acompanhar indicadores por meio de dashboards.


---

## ⚠️ Problema

> A falta de um sistema integrado para gerenciar o ponto dos colaboradores dificultava o acompanhamento das horas trabalhadas, gerando retrabalho e inconsistências nas informações. A ausência de relatórios filtráveis e indicadores também prejudicava a análise gerencial e a tomada de decisões.


---

## 💡 Solução

> Desenvolvimento de um sistema web com frontend e backend integrados, oferecendo funcionalidades para cadastro de empresas e profissionais, registro de ponto, consulta histórica de jornadas, geração de relatórios e visualização de indicadores.

**Funcionalidades:**
- Cadastro e consulta de empresas e profissionais.
- Autenticação de usuários.
- Registro e consulta de pontos.
- Filtros por data, empresa e profissional.
- Relatórios históricos de horas trabalhadas.
- Exportação de relatórios.
- Dashboards com gráficos e indicadores.

---

## 🛠 Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
</p>

- **Java:** linguagem utilizada no desenvolvimento do backend, implementação das regras de negócio e operações relacionadas ao controle de ponto.
- **Spring:** utilizado na estruturação do backend e desenvolvimento dos serviços e endpoints da API REST.
- **Angular:** utilizado na construção das interfaces frontend, componentes de cadastro, filtros e dashboards interativos.
- **MySQL:** banco de dados relacional utilizado para armazenar informações de usuários, empresas, profissionais e registros de ponto.
- **Figma:** utilizado na prototipação e planejamento visual das interfaces da aplicação.
- **Git/GitHub:** utilizados para versionamento do código, organização dos repositórios e colaboração entre os integrantes da equipe.


---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do Sistema de Ponto, atuei como **Desenvolvedor Fullstack**, contribuindo para a construção das funcionalidades do backend e frontend, modelagem do banco de dados e integração entre as diferentes partes da aplicação.

<details>
  <summary>⚙️ Desenvolvimento dos Endpoints Backend</summary>
  <blockquote>
    Implementei endpoints da API com Java e Spring para busca, cadastro e exclusão de profissionais e empresas, com DTOs, validação de CPF e CNPJ como componentes e envio da foto do colaborador (aceitando também cadastros sem foto). Também criei o endpoint de edição dos pontos.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem do Banco de Dados</summary>
  <blockquote>
    Participei da modelagem do banco de dados MySQL, corrigindo o mapeamento dos atributos das entidades de profissionais, empresas e registros de ponto, e criei o container com a imagem do MySQL usado pela equipe.
  </blockquote>
</details>

<details>
  <summary>🖥️ Desenvolvimento do Frontend com Angular</summary>
  <blockquote>
    Desenvolvi componentes da interface em Angular: ordenação alfabética, filtro por data de cadastro, filtro de profissionais pelo status e avisos quando não há empresas ou colaboradores cadastrados.
  </blockquote>
</details>

<details>
  <summary>✏️ Edição de Pontos com Justificativa</summary>
  <blockquote>
    Criei o modal de edição de pontos, que carrega os dados do colaborador, exige uma justificativa para a alteração, destaca os campos incorretos antes de salvar e mostra mensagens de erro claras.
  </blockquote>
</details>

<details>
  <summary>📄 Geração e Exportação de Relatórios</summary>
  <blockquote>
    Implementei a exportação de relatórios com escolha entre PDF e CSV, incluindo o layout e a estilização do relatório em PDF com os dados filtrados.
  </blockquote>
</details>

<details>
  <summary>🧪 Testes e Validação das Funcionalidades</summary>
  <blockquote>
    Realizei testes dos fluxos da aplicação e das interfaces, verificando o funcionamento dos endpoints, os retornos das operações e a integração entre frontend e backend.
  </blockquote>
</details>

<details>
  <summary>📚 Documentação Técnica</summary>
  <blockquote>
    Contribuí para a documentação técnica do projeto, registrando informações sobre endpoints, modelos de dados e instruções necessárias para instalação e utilização do sistema.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>☕ Desenvolvimento Backend com Java e Spring</summary>
  <blockquote>
    Aprofundei meus conhecimentos no desenvolvimento backend com Java e Spring, implementando endpoints REST, regras de negócio e operações relacionadas ao gerenciamento de usuários, empresas, profissionais e registros de ponto.
  </blockquote>
</details>

<details>
  <summary>🖥️ Desenvolvimento Frontend com Angular</summary>
  <blockquote>
    Aprimorei minha experiência na construção de interfaces web utilizando Angular, trabalhando com componentes, formulários, filtros e integração com os serviços disponibilizados pelo backend.
  </blockquote>
</details>

<details>
  <summary>🔗 Integração entre Frontend e Backend</summary>
  <blockquote>
    Compreendi melhor como as diferentes camadas de uma aplicação se comunicam, desde a implementação dos endpoints até o consumo das informações pelo frontend, considerando os formatos de requisição e resposta.
  </blockquote>
</details>

<details>
  <summary>🗄️ Modelagem e Persistência de Dados</summary>
  <blockquote>
    Desenvolvi experiência prática com modelagem relacional utilizando MySQL, criando tabelas, relacionamentos e estruturas para armazenar informações de empresas, profissionais e jornadas de trabalho.
  </blockquote>
</details>

<details>
  <summary>✏️ Formulários e Validação no Frontend</summary>
  <blockquote>
    Aprendi a validar dados no frontend antes de enviá-los ao backend, destacando campos incorretos e exibindo mensagens de erro que orientam o usuário na correção.
  </blockquote>
</details>

<details>
  <summary>📄 Geração de Relatórios</summary>
  <blockquote>
    Desenvolvi conhecimentos sobre a geração e exportação de relatórios em diferentes formatos, considerando filtros e informações históricas para facilitar o acesso aos dados.
  </blockquote>
</details>

<details>
  <summary>🧪 Testes e Validação de Sistemas</summary>
  <blockquote>
    Aprendi a validar os fluxos de uma aplicação integrada, verificando o comportamento dos endpoints, as respostas do backend e a comunicação com as interfaces.
  </blockquote>
</details>

<details>
  <summary>📚 Documentação de Software</summary>
  <blockquote>
    Compreendi a importância de documentar endpoints, estruturas de dados e instruções de instalação para facilitar a manutenção e a continuidade do desenvolvimento por outros integrantes.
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
    <td>Implementei os endpoints de empresas e profissionais e a edição de pontos.</td>
  </tr>
  <tr>
    <td>Spring Framework</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Estruturei controllers, DTOs e validações de CPF e CNPJ como componentes.</td>
  </tr>
  <tr>
    <td>Angular</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Desenvolvi filtros, ordenação, o modal de edição de pontos e a exportação de relatórios.</td>
  </tr>
  <tr>
    <td>MySQL / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Mapeei as entidades no banco e subi o MySQL em container para o time.</td>
  </tr>
  <tr>
    <td>Exportação de Relatórios</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei a escolha entre PDF e CSV e o layout do relatório em PDF.</td>
  </tr>
  <tr>
    <td>Documentação Técnica</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Registrei endpoints e instruções de uso no repositório.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Commits ligados às tarefas do Jira e organização dos pacotes do backend.</td>
  </tr>
  <tr>
    <td>Figma</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Consultei os protótipos para implementar o modal e os filtros.</td>
  </tr>
  <tr>
    <td>APIs REST</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei endpoints e os integrei ao frontend em Angular.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Trabalhei com as tarefas no Jira nas três sprints, mantendo os cards atualizados.</td>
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
    <td>Resolução de Problemas</td>
    <td>Intermediário</td>
    <td>Ajustei o cadastro para aceitar profissionais sem foto (VTK-125).</td>
  </tr>
  <tr>
    <td>Pensamento Analítico</td>
    <td>Intermediário</td>
    <td>Implementei os filtros por data de cadastro e por status e a ordenação alfabética para facilitar a consulta dos registros.</td>
  </tr>
  <tr>
    <td>Trabalho em Equipe</td>
    <td>Intermediário</td>
    <td>Integrei os meus endpoints de empresas, profissionais e pontos às telas feitas pelos colegas.</td>
  </tr>
  <tr>
    <td>Comunicação</td>
    <td>Básico</td>
    <td>Tirei dúvidas de integração entre front e back nos alinhamentos técnicos da equipe.</td>
  </tr>
  <tr>
    <td>Gestão do Tempo</td>
    <td>Básico</td>
    <td>Entreguei as tarefas VTK de cada sprint dentro do prazo planejado.</td>
  </tr>
  <tr>
    <td>Adaptabilidade</td>
    <td>Intermediário</td>
    <td>Atuei no backend em Spring e no frontend em Angular conforme a necessidade da sprint.</td>
  </tr>
  <tr>
    <td>Atenção aos Detalhes</td>
    <td>Intermediário</td>
    <td>Destaquei os campos incorretos antes de salvar e escrevi mensagens de erro claras na edição de pontos.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-2-semestre.md">← Projeto anterior: 2º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
    <td width="33%" align="right"><a href="API-4-semestre.md">Próximo projeto: 4º Semestre →</a></td>
  </tr>
</table>
