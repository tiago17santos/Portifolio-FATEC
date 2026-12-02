<h1 align="center">🚀 API 3º Semestre - Banco de Dados</h1>

<p align="center">
  <a href="API-3-semestre.md">← Projeto anterior: 5º Semestre</a>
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

**Funcionalidades previstas:**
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
- **Modelos locais de Machine Learning:** utilizados na proposta de processamento documental, geração de respostas e criação de embeddings para recuperação semântica.
- **Ollama:** utilizado na integração com modelos de linguagem locais para consultas sobre documentos técnicos.
- **RAG:**  utilizado na arquitetura responsável por conectar a recuperação de informações dos documentos à geração de respostas pela IA.
- **Docker:** utilizado para padronização e configuração do ambiente de desenvolvimento.
- **Figma:** utilizado na prototipação das interfaces.
- **Swagger:** utilizado para documentação e consulta dos endpoints da API.
- **Git/GitHub:** utilizados para versionamento e colaboração entre os integrantes.

---

## 👨‍💻 Contribuições Individuais

Durante o desenvolvimento do AkaVision, atuei como **Desenvolvedor Fullstack**, contribuindo para a implementação de funcionalidades no backend e frontend, modelagem do banco de dados e integração de serviços.

<details>
  <summary>🗄️ Modelagem do Banco de Dados</summary>
  <blockquote>
    Participei da modelagem do banco de dados, contribuindo para a estruturação das informações necessárias ao gerenciamento dos documentos, usuários e funcionalidades da plataforma.
  </blockquote>
</details>

<details>
  <summary>🔐 Autenticação e Gerenciamento de Usuários</summary>
  <blockquote>
    Desenvolvi funcionalidades relacionadas ao login e gerenciamento de usuários, além de participar da implementação de assinaturas e envio de e-mails pela plataforma.
  </blockquote>
</details>

<details>
  <summary>📋 Fluxo de Validação de Documentos</summary>
  <blockquote>
    Durante a segunda sprint, desenvolvi funcionalidades relacionadas ao fluxo de validação de documentos. Implementei os estados de validação e o histórico de documentos no banco de dados, além dos endpoints responsáveis pela aprovação e devolução dos documentos.
  </blockquote>
</details>

<details>
  <summary>⚙️ Endpoints de Consulta e Reenvio</summary>
  <blockquote>
    Implementei endpoints para consulta da fila de validação, dos documentos do usuário e dos detalhes de cada documento. Também desenvolvi a funcionalidade que permite ao autor reenviar documentos que foram devolvidos durante o processo de validação.
  </blockquote>
</details>

<details>
  <summary>👤 Tela Meus Dados e Validação por E-mail</summary>
  <blockquote>
    Desenvolvi a tela “Meus Dados”, permitindo que o usuário edite suas informações pessoais. A funcionalidade foi integrada ao envio de e-mails com links de validação que possuem prazo de expiração.
  </blockquote>
</details>

<details>
  <summary>🤝 Apoio Técnico à Equipe</summary>
  <blockquote>
    Atuei como apoio técnico para os demais integrantes, contribuindo com esclarecimentos sobre o funcionamento do sistema, regras de negócio e decisões relacionadas à implementação das funcionalidades.
  </blockquote>
</details>

<details>
  <summary>🤖 Integração com Inteligência Artificial utilizando Ollama</summary>
  <blockquote>
    Participei do desenvolvimento de um chat integrado ao Ollama e arquitetura RAG, permitindo realizar consultas e esclarecer dúvidas sobre documentos técnicos importados para a plataforma. A funcionalidade utiliza o conteúdo dos documentos como contexto para gerar respostas relacionadas às perguntas dos usuários.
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
    Compreensão prática da arquitetura RAG (Retrieval-Augmented Generation) e sua aplicação em sistemas que utilizam documentos como fonte de conhecimento.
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
    Ampliei meus conhecimentos sobre integração de modelos de linguagem locais utilizando Ollama, compreendendo como disponibilizar documentos como contexto para responder perguntas dos usuários.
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
    <td>Desenvolvimento backend, APIs e regras de negócio.</td>
  </tr>
  <tr>
    <td>Vue.js</td>
    <td>★★★★☆</td>
    <td>Sei fazer com ajuda</td>
    <td>Desenvolvimento das interfaces e funcionalidades do frontend.</td>
  </tr>
  <tr>
    <td>PostgreSQL  / SQL</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Modelagem e persistência dos dados de documentos e usuários.</td>
  </tr>
  <tr>
    <td>APIs REST</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Implementação dos endpoints de validação, consulta e gerenciamento.</td>
  </tr>
  <tr>
    <td>Integração de E-mails</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Envio de links de validação e comunicação com usuários.</td>
  </tr>
  <tr>
    <td>Ollama / IA Generativa</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Integração de modelos locais ao chat de consultas documentais.</td>
  </tr>
  <tr>
    <td>Aplicação de arquitetura RAG</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Utilização do conteúdo dos documentos como contexto para respostas.</td>
  </tr>
  <tr>
    <td>Docker</td>
    <td>★★★★☆</td>
    <td>Sei fazer com autonomia</td>
    <td>Configuração e padronização do ambiente de desenvolvimento.</td>
  </tr>
  <tr>
    <td>Git / GitHub</td>
    <td>★★★★★</td>
    <td>Sei fazer com autonomia</td>
    <td>Versionamento de código, organização de branches e colaboração no desenvolvimento.</td>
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
    <td>Proatividade</td>
    <td>Assumi atividades em diferentes partes da aplicação e auxiliei os demais desenvolvedores na resolução de dificuldades técnicas.</td>
  </tr>
  <tr>
    <td>Comunicação</td>
    <td>Esclareci dúvidas sobre o funcionamento do sistema, regras de negócio e implementação das funcionalidades.</td>
  </tr>
  <tr>
    <td>Responsabilidade</td>
    <td>Acompanhei as atividades das sprints e contribuí com as entregas previstas para o projeto.</td>
  </tr>
  <tr>
    <td>Resolução de Problemas</td>
    <td>Trabalhei na implementação de fluxos de validação e na análise de dúvidas e dificuldades relacionadas ao comportamento do sistema.</td>
  </tr>
  <tr>
    <td>Colaboração</td>
    <td>Trabalhei em conjunto com os integrantes na integração entre frontend, backend e banco de dados.</td>
  </tr>
</table>

---

<table width="100%">
  <tr>
    <td width="33%" align="left"><a href="API-3-semestre.md">← Projeto anterior: 5º Semestre</a></td>
    <td width="34%" align="center"><a href="../README.md">Todos os projetos</a></td>
  </tr>
</table>