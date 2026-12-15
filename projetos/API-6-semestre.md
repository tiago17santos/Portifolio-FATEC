<h1 align="center">🚀 API 6º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-5-semestre.md">← Projeto anterior: 5º Semestre</a>
  &nbsp;|&nbsp;
  <a href="../README.md">📂 Todos os projetos</a>
</p>

<p align="center">
  🎓 <strong>Parceiro Empresarial:</strong><br>
  AKAER
</p>

<p align="center">
  🔗 <strong>Repositório:</strong><br>
  <a href="https://github.com/DenariusData/API-6SEM">DenariusData/API 6° semestre</a>
</p>

<table align="center">
  <tr><td><strong>Papel</strong></td><td>Desenvolvedor Fullstack</td></tr>
  <tr><td><strong>Equipe</strong></td><td>7 integrantes</td></tr>
  <tr><td><strong>Sprints</strong></td><td>3 sprints (07/09 a 22/11/2026)</td></tr>
  <tr><td><strong>Repositório</strong></td><td><a href="https://github.com/DenariusData/API-6SEM">DenariusData/API 6º semestre</a></td></tr>
  <tr><td><strong>Escopo entregue por mim</strong></td><td>13 tarefas: benchmark dos modelos locais, banco separado de dados pessoais, back-end de login, fluxo de validação de documentos, edição de dados pessoais com confirmação por e-mail, filtro de permissão antes da IA, existência mínima e teste com dois usuários.</td></tr>
  <tr><td><strong>Fora do meu escopo</strong></td><td>Pipeline do RAG, OCR, telas do chat e da tela Meus Dados e infraestrutura, feitos por outros integrantes. A meta de 10 s por resposta não foi atingida: as respostas levaram de 29 a 45 s no hardware disponível.</td></tr>
</table>

<p align="center"><img src="../imagens/api6.png" alt="Capa" style="width:700px;height:400px;"></p>

---

## 📌 Resumo do Projeto

> **AkaVision - Classificador de Documentos Técnicos** — Plataforma inteligente para classificação e recuperação de documentos técnicos, utilizando OCR, busca semântica e arquitetura RAG (Retrieval-Augmented Generation) com modelos de Inteligência Artificial executados localmente. A solução permite consultar documentos importados e obter respostas contextualizadas com referências às fontes, considerando também os níveis de acesso e a confidencialidade das informações.


---

## ⚠️ Problema

> O gerenciamento de documentos técnicos exige que profissionais realizem leituras individuais, associem documentos a normas e referências e classifiquem manualmente as informações. Esse processo demanda tempo e está sujeito a erros. Além disso, o controle de acesso conforme os níveis de confidencialidade e os requisitos da LGPD tornam a organização e recuperação dos documentos ainda mais complexas.


---

## 💡 Solução

> Desenvolvimento de uma plataforma para envio, classificação e recuperação de documentos técnicos, com recursos de extração de texto, OCR, RAG e busca semântica e consultas em linguagem natural. A solução também contempla controle de acesso por usuários, grupos, áreas e níveis de classificação, além de mecanismos de auditoria e proteção de dados.

**Funcionalidades entregues:**
- Envio e gerenciamento de documentos técnicos.
- Extração de texto e OCR.
- Classificação e organização dos documentos.
- Busca semântica e recuperação de informações.
- Consultas em linguagem natural com apoio de IA.
- Controle de acesso por usuários, grupos e níveis de classificação.
- Histórico e rastreabilidade das informações.

---

## 🛠 Tecnologias Adotadas

<p>
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge">
  <img src="https://img.shields.io/badge/RAG-6A5ACD?style=for-the-badge&logo=rag&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
</p>

- **Vue.js:** utilizado no desenvolvimento do frontend e na construção das interfaces de interação com os usuários.
- **Django / Django REST Framework:** utilizados no backend para implementação da API REST, regras de negócio e funcionalidades relacionadas ao processamento dos documentos e ao chat com IA.
- **PostgreSQL:** utilizado para persistência dos dados e organização das informações de documentos e usuários.
- **Modelos locais de Machine Learning:** utilizados no processamento de documentos, geração de respostas e criação de embeddings para recuperação semântica.
- **Ollama:** utilizado na integração com modelos de linguagem locais para consultas sobre documentos técnicos.
- **RAG:** utilizado na arquitetura responsável por conectar a recuperação de informações dos documentos à geração de respostas pela IA.
- **Docker:** utilizado para padronização e configuração do ambiente de desenvolvimento.
- **Figma:** utilizado na prototipação das interfaces.
- **Swagger:** utilizado para documentação e consulta dos endpoints da API.
- **Git/GitHub:** utilizados para versionamento e colaboração entre os integrantes.

---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do AkaVision, atuei como **Desenvolvedor Fullstack**, contribuindo para a implementação de funcionalidades no backend e frontend, modelagem do banco de dados e integração de serviços.

<details>
  <summary>📏 Benchmark de Modelos Locais (AKA-10)</summary>
  <blockquote>
    Comparei dois modelos de linguagem locais de 3 bilhões de parâmetros, registrando tempo de resposta, consumo de memória e fidelidade às fontes, para apoiar a escolha do modelo usado pela plataforma.
  </blockquote>
</details>

<details>
  <summary>🗄️ Banco Separado de Dados Pessoais</summary>
  <blockquote>
    Criei um banco separado só para os dados pessoais, deixando no banco dos documentos apenas o identificador do usuário, e atualizei a modelagem de dados com os estados e o histórico dos documentos.
  </blockquote>
</details>

<details>
  <summary>🔐 Back-end de Login</summary>
  <blockquote>
    Desenvolvi o back-end de login, validando as credenciais e abrindo a sessão, e conectei a tela de login do frontend ao backend.
  </blockquote>
</details>

<details>
  <summary>📋 Fluxo de Validação de Documentos</summary>
  <blockquote>
    Durante a segunda sprint, desenvolvi o fluxo de validação de documentos: os estados de validação e o histórico no banco e os endpoints de aprovação e devolução com as regras do fluxo.
  </blockquote>
</details>

<details>
  <summary>⚙️ Endpoints de Consulta e Reenvio</summary>
  <blockquote>
    Implementei os endpoints da fila de validação, dos documentos do usuário e dos detalhes de cada documento (AKA-52), além do endpoint que permite ao autor reenviar um documento devolvido (AKA-47).
  </blockquote>
</details>

<details>
  <summary>👤 Edição de Dados Pessoais com Confirmação por E-mail</summary>
  <blockquote>
    Desenvolvi no back-end o CRUD para o usuário editar as próprias informações pessoais, com o serviço de dados pessoais e a confirmação por e-mail. A tela “Meus Dados” que consome esse serviço foi feita por outro integrante.
  </blockquote>
</details>

<details>
  <summary>🤝 Apoio Técnico à Equipe</summary>
  <blockquote>
    Atuei como apoio técnico para os demais integrantes, contribuindo com esclarecimentos sobre o funcionamento do sistema, regras de negócio e decisões relacionadas à implementação das funcionalidades.
  </blockquote>
</details>

<details>
  <summary>🛡️ Permissão Antes da IA</summary>
  <blockquote>
    Implementei o filtro que remove os trechos que o usuário não pode ver antes de montar o contexto do RAG, a regra de existência mínima (documento sem permissão mostra apenas "acesso não autorizado") e o teste que faz a mesma pergunta com dois usuários de permissões diferentes e compara as respostas.
  </blockquote>
</details>

---


## 📚 Aprendizados Efetivos

<details>
  <summary>📋 Fluxos de Validação e Histórico de Documentos</summary>
  <blockquote>
    Aprimorei minha capacidade de desenvolver fluxos de negócio com diferentes estados, considerando etapas de aprovação, devolução e reenvio de documentos, além da necessidade de manter um histórico das alterações.
  </blockquote>
</details>

<details>
  <summary>🔗 Desenvolvimento de APIs e Regras de Negócio</summary>
  <blockquote>
    Desenvolvi experiência na criação de endpoints para diferentes etapas de um processo, compreendendo a importância de organizar as operações e garantir que respeitem as regras definidas para cada perfil e situação.
  </blockquote>
</details>

<details>
  <summary>📥 Arquitetura RAG</summary>
  <blockquote>
    Compreendi na prática a arquitetura RAG (Retrieval-Augmented Generation) e sua aplicação em sistemas que utilizam documentos como fonte de conhecimento, especialmente o cuidado de filtrar o que entra no contexto do modelo.
  </blockquote>
</details>

<details>
  <summary>📧 Integração com Serviços de E-mail</summary>
  <blockquote>
    Aprendi a integrar funcionalidades de envio de e-mails a fluxos da aplicação, incluindo links de validação com prazo de expiração para confirmar alterações realizadas pelos usuários.
  </blockquote>
</details>

<details>
  <summary>🤖 Integração com Modelos de IA Locais</summary>
  <blockquote>
    Ampliei meus conhecimentos sobre modelos de linguagem locais executados com o Ollama ao comparar dois modelos no benchmark, considerando tempo de resposta, memória e fidelidade às fontes.
  </blockquote>
</details>

<details>
  <summary>📄 Consulta Inteligente a Documentos</summary>
  <blockquote>
    Desenvolvi uma compreensão mais prática sobre o uso de documentos como fonte de contexto para consultas, relacionando informações armazenadas com perguntas realizadas em linguagem natural.
  </blockquote>
</details>

<details>
  <summary>🤝 Colaboração e Apoio Técnico</summary>
  <blockquote>
    Aprimorei minha capacidade de explicar regras de negócio e decisões técnicas, contribuindo para que outros integrantes compreendessem o funcionamento do sistema e conseguissem avançar em suas atividades.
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
    <td>★★★★★</td>
    <td>Referência</td>
    <td>Entreguei 13 tarefas com testes e fui o apoio técnico da equipe nas regras do fluxo de validação.</td>
  </tr>
  <tr>
    <td>Vue.js</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Conectei a tela de login ao backend e configurei o pre-commit do frontend.</td>
  </tr>
  <tr>
    <td>PostgreSQL / SQL</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Criei o banco separado de dados pessoais e os estados e o histórico dos documentos.</td>
  </tr>
  <tr>
    <td>APIs REST</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei os endpoints da fila de validação, aprovação, devolução e reenvio.</td>
  </tr>
  <tr>
    <td>Integração de E-mails</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementei a confirmação por e-mail na edição de dados pessoais.</td>
  </tr>
  <tr>
    <td>Ollama / IA Generativa</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Comparei dois modelos locais no benchmark e consumi o serviço de IA no filtro de permissão.</td>
  </tr>
  <tr>
    <td>Aplicação de arquitetura RAG</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Filtrei os trechos por permissão antes de montar o contexto do RAG, sobre o pipeline feito pela equipe.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Configurei e usei o ambiente em containers para desenvolver e testar.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★★</td>
    <td>Referência</td>
    <td>Implementei o rastreio de requisitos nos PRs e o pre-commit do frontend usado pela equipe.</td>
  </tr>
  <tr>
    <td>Scrum / Metodologia Ágil</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Entreguei 13 tarefas nas três sprints, cada uma ligada ao Jira e ao seu PR.</td>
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
    <td>Proatividade</td>
    <td>Intermediário</td>
    <td>Assumi a separação dos dados pessoais logo na sprint 1, antes de existir qualquer tela.</td>
  </tr>
  <tr>
    <td>Comunicação</td>
    <td>Avançado</td>
    <td>Expliquei aos colegas as regras do fluxo de validação e do filtro de permissão para que eles avançassem nas próprias tarefas.</td>
  </tr>
  <tr>
    <td>Responsabilidade</td>
    <td>Intermediário</td>
    <td>Entreguei as 13 tarefas atribuídas a mim nas três sprints, todas com PR e testes.</td>
  </tr>
  <tr>
    <td>Resolução de Problemas</td>
    <td>Intermediário</td>
    <td>Coloquei o filtro de permissão antes do contexto da IA, para que um trecho proibido nunca chegasse ao modelo.</td>
  </tr>
  <tr>
    <td>Colaboração</td>
    <td>Intermediário</td>
    <td>Integrei os meus endpoints às telas feitas pelos colegas de frontend.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-5-semestre.md">← Projeto anterior: 5º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
  </tr>
</table>
