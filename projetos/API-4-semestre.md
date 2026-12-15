<h1 align="center">🚀 API 4º Semestre - Banco de Dados</h1>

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

<table align="center">
  <tr><td><strong>Papel</strong></td><td>Desenvolvedor (back-end)</td></tr>
  <tr><td><strong>Equipe</strong></td><td>8 integrantes</td></tr>
  <tr><td><strong>Sprints</strong></td><td>3 sprints (1 a 3)</td></tr>
  <tr><td><strong>Repositório</strong></td><td><a href="https://github.com/Vortek-API/Cimob-parent">VORTEK/API 4º semestre</a></td></tr>
  <tr><td><strong>Escopo entregue por mim</strong></td><td>Quatro indicadores de tráfego, entidade e CRUD de usuário e bot de alertas no Telegram, além dos scripts de banco da sprint 1.</td></tr>
  <tr><td><strong>Fora do meu escopo</strong></td><td>Ingestão dos dados dos radares, cache, tela de login e telas do frontend, feitas por outros integrantes. Os quatro indicadores foram um recorte do que o CIMOB pedia.</td></tr>
</table>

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

- **Java:** utilizado no desenvolvimento do backend e da API REST, incluindo processamento, consulta e disponibilização dos dados dos radares.
- **Spring:** framework utilizado na estruturação e desenvolvimento dos serviços backend.
- **Vue.js:** utilizado na construção do frontend, dashboards e interfaces responsivas.
- **Nuxt.js:** framework utilizado no desenvolvimento e organização da aplicação frontend.
- **TypeScript:** utilizado para organização e tipagem do código frontend.
- **Tailwind CSS:** utilizado na estilização das interfaces.
- **Oracle Database:** utilizado para armazenamento e gerenciamento dos dados da aplicação.
- **Redis:** utilizado pela equipe como mecanismo de cache integrado ao Spring.
- **Telegram:** utilizado para o envio dos alertas de tráfego por meio de um bot.
- **Docker:** utilizado para configuração e execução dos serviços em containers.
- **Git/GitHub:** utilizados para versionamento e colaboração no desenvolvimento.
- **Figma:** utilizado na prototipação e planejamento das interfaces.

---

## 👨‍💻 Contribuições Individuais

**Contribuições Pessoais:** No back-end, implementei quatro indicadores de tráfego (fluxo de veículos por ponto e período, horários de pico, variação de velocidade e mapa de fluxo), a entidade e o CRUD de usuário com service, repository e controller, e o bot que envia alertas de tráfego pelo Telegram, com ajuste de mensagem e de intervalo de envio. Os scripts de banco de dados que eu havia criado na sprint 1 sustentaram as demonstrações.

<details>
  <summary>📊 Indicadores de Tráfego</summary>
  <blockquote>
    Implementei no back-end quatro indicadores calculados sobre os registros dos radares: fluxo de veículos por ponto e por período, horários de pico, variação de velocidade por período e mapa de fluxo. Cada indicador é disponibilizado por endpoint para o frontend montar os gráficos e o mapa.
  </blockquote>
</details>

<details>
  <summary>👤 Entidade e CRUD de Usuário</summary>
  <blockquote>
    Criei a entidade Usuário e as camadas de service, repository e controller do CRUD de usuários.
  </blockquote>
</details>

<details>
  <summary>🤖 Bot de Alertas no Telegram</summary>
  <blockquote>
    Criei o bot que envia alertas de tráfego pelo Telegram e ajustei o texto das mensagens e o intervalo de envio dos alertas.
  </blockquote>
</details>

<details>
  <summary>🗄️ Scripts de Banco de Dados</summary>
  <blockquote>
    Criei, na sprint 1, scripts para popular o banco de dados, garantindo volume e variedade de informações para testar as funcionalidades e realizar as demonstrações do sistema durante as sprints.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>📊 Indicadores a partir de Dados Brutos</summary>
  <blockquote>
    Aprendi a transformar registros de radares, já carregados no banco, em indicadores que respondem perguntas de gestão: onde há mais fluxo, quando acontecem os picos e onde a velocidade varia.
  </blockquote>
</details>

<details>
  <summary>⚙️ Desenvolvimento Backend com Java</summary>
  <blockquote>
    Desenvolvi experiência na organização de um back-end em camadas (entidade, repository, service e controller) e na exposição dos resultados por endpoints REST.
  </blockquote>
</details>

<details>
  <summary>🤖 Integração com Serviços de Mensagem</summary>
  <blockquote>
    Aprendi a integrar a aplicação a um bot do Telegram, cuidando do conteúdo das mensagens e da frequência de envio para que os alertas fossem úteis.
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
    Aprimorei minha capacidade de trabalhar em conjunto com o frontend, considerando contratos de API, estrutura das respostas e necessidades de apresentação das informações.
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
    <td>Implementei os quatro indicadores de tráfego e o bot de alertas.</td>
  </tr>
  <tr>
    <td>Spring Framework</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Criei a entidade, o service, o repository e o controller de usuário.</td>
  </tr>
  <tr>
    <td>Oracle Database / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Escrevi as consultas dos indicadores sobre as tabelas de registros dos radares.</td>
  </tr>
  <tr>
    <td>API do Telegram</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Criei o bot que envia os alertas de tráfego e ajustei a mensagem e o intervalo de envio.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Subi os serviços da aplicação em containers para desenvolver e testar.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Commits e PRs ligados às tarefas do Jira.</td>
  </tr>
  <tr>
    <td>APIs REST</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Expus os indicadores e o CRUD de usuário como endpoints para o frontend.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Entreguei as US das três sprints referenciando as tarefas do Jira nos commits.</td>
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
    <td>Visão de Produto</td>
    <td>Intermediário</td>
    <td>Escolhi indicadores que respondem perguntas do gestor de trânsito: onde há mais fluxo, quando é o pico e onde a velocidade varia.</td>
  </tr>
  <tr>
    <td>Atenção aos Detalhes</td>
    <td>Intermediário</td>
    <td>Ajustei o texto e o intervalo de envio dos alertas do Telegram depois da primeira versão do bot.</td>
  </tr>
  <tr>
    <td>Trabalho em Equipe</td>
    <td>Intermediário</td>
    <td>Entreguei os indicadores como endpoints para que os colegas do frontend montassem os gráficos.</td>
  </tr>
  <tr>
    <td>Proatividade</td>
    <td>Intermediário</td>
    <td>Criei os scripts de banco da sprint 1 que sustentaram as demonstrações do sistema.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-3-semestre.md">← Projeto anterior: 3º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
    <td width="33%" align="right"><a href="API-5-semestre.md">Próximo projeto: 5º Semestre →</a></td>
  </tr>
</table>
