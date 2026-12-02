<h1 align="center">🚀 API 3º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-3-semestre.md">← Projeto anterior: 3º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
  &nbsp;|&nbsp;
  <a href="API-5-semestre.md">Próximo projeto: 5º Semestre →</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Empresarial:</strong><br>
  Prefeitura de São José dos Campos
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br>
  <a href="https://github.com/Vortek-API/Cimob-parent">VORTEK/API 4° semestre</a>
</p>

<p align="center"><img src="../imagens/api4.png" alt="Capa" style="width:700px;height:400px;"></p>

---

## 📌 Resumo do Projeto

> **Cimob - Sistema de Monitoramento de Tráfego** — plataforma web voltada ao monitoramento e à análise de dados de trânsito de São José dos Campos. O sistema utiliza informações coletadas por radares para disponibilizar indicadores, dashboards, mapas e alertas que auxiliam no acompanhamento do fluxo viário.



---

## ⚠️ Problema

> O grande volume de dados gerados pelos radares de trânsito dificultava o acompanhamento e a interpretação das condições viárias. A ausência de uma plataforma centralizada, com dashboards e alertas, tornava mais difícil identificar pontos críticos e apoiar a tomada de decisões dos gestores.


---

## 💡 Solução

> Desenvolvimento de um sistema web com frontend em Vue.js e Nuxt.js e backend em Java com Spring Boot. A plataforma disponibiliza dashboards dinâmicos, mapas georreferenciados, autenticação e endpoints para consulta e filtragem dos dados de tráfego.

**Funcionalidades:**
- Monitoramento de indicadores de tráfego.
- Dashboards com gráficos dinâmicos.
- Mapas georreferenciados.
- Tela de login e controle de acesso.
- Consulta e filtragem dos dados dos radares.
- Preparação e população do banco de dados para testes e demonstrações.

---

## 🛠 Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Nuxt-00DC82?style=for-the-badge&logo=nuxt&logoColor=white">
  <img src="https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white">
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
</p>

- **Java:** utilizados no desenvolvimento do backend e da API REST, incluindo processamento, consulta e disponibilização dos dados dos radares.
- **Spring:** framework utilizado na estruturação e desenvolvimento dos serviços backend.
- **Vue.js:** utilizados na construção do frontend, dashboards e interfaces responsivas.
- **Nuxt.js:** framework utilizado no desenvolvimento e organização da aplicação frontend.
- **TypeScript:** utilizado para organização e tipagem do código frontend.
- **Tailwind CSS:** utilizado na estilização das interfaces.
- **Oracle Database:** utilizado para armazenamento e gerenciamento dos dados da aplicação.
- **Redis:** utilizado como mecanismo de cache integrado ao Spring, armazenando temporariamente os resultados de consultas pesadas realizadas no Oracle.
- **Docker:** utilizado para configuração e execução dos serviços em containers.
- **Git/GitHub:** utilizados para versionamento e colaboração no desenvolvimento.
- **Figma:** utilizado na prototipação e planejamento das interfaces.

---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do projeto, atuei tanto no backend quanto no frontend, contribuindo para o processamento dos dados dos radares e para a apresentação das informações por meio dos dashboards.

<details>
  <summary>⚙️ Desenvolvimento de Endpoints REST</summary>
  <blockquote>
    Desenvolvi endpoints no backend em Java para consulta e filtragem dos dados coletados pelos radares, permitindo que o frontend consumisse as informações de forma estruturada.
  </blockquote>
</details>

<details>
  <summary>🔄 Tratamento e Processamento dos Dados</summary>
  <blockquote>
    Implementei lógicas de negócio relacionadas ao tratamento e à normalização dos dados brutos dos radares, considerando filtros por período, localização e indicadores de tráfego.
  </blockquote>
</details>

<details>
  <summary>📥 Integração e Preparação dos Dados</summary>
  <blockquote>
    Participei da construção dos mecanismos de ingestão e processamento das informações coletadas pelos radares de trânsito, contribuindo para disponibilizar os dados à aplicação.
  </blockquote>
</details>

<details>
  <summary>🗄️ Scripts de Banco de Dados</summary>
  <blockquote>
    Criei scripts para popular o banco de dados, garantindo volume e variedade de informações para testar as funcionalidades e realizar as demonstrações do sistema durante as sprints.
  </blockquote>
</details>

<details>
  <summary>⚡ Implementação de Cache com Redis</summary>
  <blockquote>
    Implementei uma estratégia de cache utilizando Redis integrado ao Spring, por meio da anotação `@Cacheable`. Configurei o armazenamento temporário dos resultados de três consultas pesadas ao Oracle, com tempo de expiração de 10 minutos. Dessa forma, quando uma nova solicitação utiliza o mesmo identificador, o sistema recupera o resultado diretamente do cache, evitando executar novamente a consulta no banco de dados e reduzindo a sobrecarga da aplicação.
  </blockquote>
</details>

<details>
  <summary>🔐 Desenvolvimento da Tela de Login</summary>
  <blockquote>
    Desenvolvi a tela de login no frontend em Vue.js, contribuindo para o fluxo de autenticação e redirecionamento conforme o perfil de acesso do usuário.
  </blockquote>
</details>

<details>
  <summary>📊 Desenvolvimento dos Dashboards</summary>
  <blockquote>
    Desenvolvi componentes de visualização de dados no frontend, utilizando gráficos e indicadores dinâmicos integrados à API para facilitar o acompanhamento das informações de tráfego.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>🔄 Processamento e Integração de Dados</summary>
  <blockquote>
    Aprimorei minha compreensão sobre o fluxo de dados em uma aplicação, desde a coleta das informações dos radares até seu tratamento, armazenamento e disponibilização para consulta.
  </blockquote>
</details>

<details>
  <summary>⚙️ Desenvolvimento Backend com Java</summary>
  <blockquote>
    Desenvolvi experiência na implementação de endpoints REST e regras de negócio para consulta, filtragem e processamento de informações provenientes de fontes externas.
  </blockquote>
</details>

<details>
  <summary>⚡ Cache e Otimização de Consultas</summary>
  <blockquote>
    Aprendi a implementar estratégias de cache utilizando Redis integrado ao Spring. Compreendi como armazenar temporariamente resultados de consultas pesadas, configurar tempo de expiração e evitar acessos repetitivos ao banco de dados. Essa implementação demonstrou na prática como o cache pode reduzir a carga sobre o Oracle e melhorar o desempenho da aplicação.
  </blockquote>
</details>

<details>
  <summary>📊 Visualização e Análise de Dados</summary>
  <blockquote>
    Aprendi a organizar informações de tráfego em indicadores e gráficos, facilitando a interpretação dos dados e a identificação de situações relevantes.
  </blockquote>
</details>

<details>
  <summary>🗄️ Preparação de Dados para Testes</summary>
  <blockquote>
    Compreendi a importância de preparar e popular o banco de dados com informações variadas para validar funcionalidades e simular cenários de utilização do sistema.
  </blockquote>
</details>

<details>
  <summary>🔗 Integração entre Camadas</summary>
  <blockquote>
    Aprimorei minha capacidade de trabalhar com backend e frontend, considerando contratos de API, estrutura das respostas e necessidades de apresentação das informações.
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
    <td>Java</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Desenvolvimento do backend e implementação das regras de negócio da aplicação.</td>
  </tr>
  <tr>
    <td>Spring Framework</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Construção dos serviços backend, integração com banco de dados e implementação de funcionalidades.</td>
  </tr>
  <tr>
    <td>Vue.js / Nuxt.js</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Desenvolvimento das interfaces e componentes do frontend.</td>
  </tr>
  <tr>
    <td>TypeScript </td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Organização e tipagem dos componentes frontend.</td>
  </tr>
  <tr>
    <td>Oracle Database / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Consultas e recuperação de dados utilizados pelas funcionalidades da aplicação.</td>
  </tr>
  <tr>
    <td>Redis / Spring Cache</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementação de cache com @Cacheable, armazenando resultados de três consultas pesadas ao Oracle por 10 minutos e evitando consultas repetidas para o mesmo identificador.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Utilização de containers para configuração e execução dos serviços da aplicação.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Versionamento de código, organização de branches e colaboração no desenvolvimento.</td>
  </tr>
  <tr>
    <td>Figma</td>
    <td>★★★☆☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Consulta e utilização de protótipos para orientar a implementação das interfaces.</td>
  </tr>
  <tr>
    <td>APIs REST</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementação de endpoints e integração entre frontend e backend.</td>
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
    <td>Versatilidade</td>
    <td>Atuei tanto no backend quanto no frontend, adaptando minhas atividades conforme as necessidades das sprints.</td>
  </tr>
  <tr>
    <td>Visão de Produto</td>
    <td>Compreendi o fluxo dos dados desde a coleta pelos radares até sua apresentação nos dashboards.</td>
  </tr>
  <tr>
    <td>Atenção aos Detalhes</td>
    <td>Trabalhei com tratamento e normalização de dados, buscando manter a consistência das informações.</td>
  </tr>
  <tr>
    <td>Trabalho em Equipe</td>
    <td>Colaborei com os demais desenvolvedores no alinhamento das APIs, estruturas de dados e integrações.</td>
  </tr>
  <tr>
    <td>Proatividade </td>
    <td>Assumi a criação dos scripts de banco de dados para preparar o ambiente de testes e demonstrações.</td>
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