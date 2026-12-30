# 🤖 J.A.R.V.I.S.

<img width="799" height="454" alt="image" src="https://github.com/user-attachments/assets/7dcc590d-f51e-4db2-a130-f9959f61d296" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Groq API](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge&logo=lightning&logoColor=white)
![OpenRouter API](https://img.shields.io/badge/OpenRouter_API-6566F1?style=for-the-badge&logo=openai&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini%20Pro-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

> Um assistente virtual interativo inspirado na IA do Homem de Ferro, combinando uma interface visual com **Reator Arc dinâmico**, inferência ultrarrápida via **Groq API** (`openai/gpt-oss-120b`), **fallback automático para OpenRouter API** e APIs nativas do navegador para reconhecimento e síntese de voz em tempo real.

> [!NOTE]
> **⚡ Arquitetura v1.2:** Nova interface visual com **Reator Arc** interativo que alterna dinamicamente entre azul (standby) e vermelho (modo escuta) via filtros CSS, além de back-end resiliente com failover automático entre Groq e OpenRouter e pipeline de CI no GitHub Actions.

---

## 💻 Sobre o Projeto

O **J.A.R.V.I.S.** é uma aplicação full-stack que conecta uma interface futurista (o Reator Arc) a um servidor intermediário em Node.js e Express.

A aplicação captura os comandos de voz do usuário pelo microfone em tempo real via **Web Speech Recognition API**, injeta dinamicamente o contexto de data e hora local no *system prompt* do back-end, consulta o modelo de linguagem principal na **Groq** (acionando o **OpenRouter** automaticamente em caso de falha) e devolve a resposta em áudio utilizando a **SpeechSynthesis API** com prioridade para vozes masculinas do sistema.

---

## 🌎 Teste meu projeto no seu navegador!

- **🔗 J.A.R.V.I.S.:** [VEJA ESTE PROJETO NO SEU NAVEGADOR!](https://jarvis-agent-vert.vercel.app)

> [!TIP]
> Quer rodar na sua máquina? Veja o passo a passo na seção [Como Executar o Projeto Localmente](#-como-executar-o-projeto-localmente) abaixo.

---

## ⚙️ Funcionalidades

- **Interface Reator Arc Dinâmica:** Botão central com imagem do Reator Arc recortada em CSS (`clip-path`) e transição suave para vermelho (`filter: hue-rotate`) durante a captura de áudio.
- **Reconhecimento de Voz em Tempo Real:** Captura de fala pelo microfone via navegador em português (`pt-BR`).
- **Motor Principal via Groq API:** Processamento rápido utilizando o modelo `openai/gpt-oss-120b` com `max_tokens` calibrado para respostas completas sem cortes.
- **Fallback Automático (Contingência):** Caso a API principal falhe ou atinja o limite de uso, o servidor redireciona a requisição automaticamente para o **OpenRouter**.
- **Data e Hora Sincronizadas:** Injeção dinâmica do relógio e calendário do sistema no prompt a cada requisição.
- **Síntese de Voz Masculina (TTS):** Seleção prioritária de vozes com características masculinas, baseada nos nomes e nas opções disponibilizadas pelo navegador, com ajuste de pitch como alternativa.

---

## 📸 Demonstração das Funcionalidades

### 1. Interface Reator Arc & Modo Standby
Ao abrir a aplicação, o **Reator Arc** inicia em azul com efeito *glow*, aguardando o clique do usuário para ativar o microfone via **Web Speech API** (`SpeechRecognition`).

<img width="1440" height="437" alt="image" src="https://github.com/user-attachments/assets/af37f182-9226-4a37-aa91-91ffe31d668c" />

### 2. Captura de Voz em Tempo Real (Modo Escuta)
Durante a fala do usuário, o CSS aplica transição dinâmica de cor (`filter: hue-rotate()`) alterando o reator para vermelho enquanto transcreve o comando de voz em português (`pt-BR`) na legenda inferior.

<img width="1431" height="454" alt="image" src="https://github.com/user-attachments/assets/44719ef1-6e9a-4370-8a02-10cafb355147" /><br>

> "J.A.R.V.I.S. quando foi lançado o primeiro filme do Homem de ferro do UCM (Universo Cinematográfico da Marvel)?"

### 3. Resposta Inteligente & Síntese de Voz (TTS)
O back-end injeta a data e hora atuais no *system prompt*, consulta a **Groq API** (com *fallback* automático para o **OpenRouter**) e reproduz a resposta em áudio usando a **SpeechSynthesis API** com voz masculina.

<img width="1434" height="404" alt="image" src="https://github.com/user-attachments/assets/5b420667-edf5-46c4-b496-23b502473074" />

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação da interface, botão interativo do Reator Arc e legenda de transcrição/resposta.
- **CSS3:** Estilização *dark mode*, efeitos *glow*, `clip-path` circular e manipulação dinâmica de cores com `filter: hue-rotate()`.
- **JavaScript (Vanilla & Node.js):**
  - **Web Speech API:** `SpeechRecognition` para transcrição de voz e `SpeechSynthesis` para leitura das respostas.
  - **Express.js & CORS:** Servidor HTTP e gerenciamento da rota `POST /api/chat`.
  - **Dotenv:** Gerenciamento seguro das chaves de API via variáveis de ambiente.
  - **Groq API & OpenRouter API:** Arquitetura resiliente de LLMs com failover automático.
- **GitHub Actions:** Pipeline de integração contínua (`node.js.yml`) para validação automática do servidor.

---


## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
- [Node.js](https://nodejs.org) (v18 ou superior recomendada) instalado na máquina.
- Extensão **Live Server** instalada no VS Code.
- Uma chave de API gratuita da [Groq](https://console.groq.com) e opcionalmente do [OpenRouter](https://openrouter.ai) para fallback (crie sua própria conta).

### ☕ Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/AliceSilva2012/agente-ia.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd agente-ia
   ```

3. **Instale as dependências do Node.js:**
   (Que vai gerar uma pasta `node_modules`) 
   ```bash
   npm install
   ```

4. **Configure as variáveis de ambiente:**
   Crie um arquivo `.env` na raiz do projeto com suas chaves de API:
   ```bash
   # Obrigatória
   GROQ_API_KEY=sua_chave_aqui
   # Opcional: utilizada como fallback
   OPENROUTER_API_KEY=sua_chave_aqui
   ```

5. **Inicie o servidor Back-end:**
   ```bash
   node server.js
   ```

6. **Inicie a interface Front-end:**
   - Clique com o botão direito no arquivo `index.html` e selecione **Open with Live Server**.
   - Conceda a permissão de uso do microfone ao navegador.
   - Clique no **Reator Arc** e comece a conversar com o J.A.R.V.I.S.!

---

> [!WARNING]
>  **‼️ Detalhes importantes sobre o projeto:**
> - O reconhecimento de voz depende do suporte do navegador à **Web Speech API**.
> - A ordem de iniciação dos servidores importa: Inicie primeiro o servidor Back-end e depois o servidor Front-end. 
> - A disponibilidade de vozes varia conforme o sistema operacional e o navegador (Chrome, Edge, Safari, Firefox, etc.):
>
>   - **Chrome:** suporte recomendado.
>   - **Edge:** suporte recomendado.
>   - **Safari:** suporte variável.
>   - **Firefox:** reconhecimento de voz com suporte limitado.
>
> - O comportamento pode variar conforme o sistema
operacional e as vozes instaladas.
> - O arquivo `.env` precisa ser escrito EXATAMENTE assim! (caso contrário cai direto no fallback e se caso você não tiver a API key da OpenRouter não vai funcionar) . 

---

## 🧠 Fluxo da Arquitetura

```mermaid
flowchart LR
    A[🎙️ Voz do Usuário] -->|Web Speech API| B[💻 Front-end / Vercel]
    B -->|POST /api/chat| C[⚙️ Servidor Express]
    C -->|Injeta Data/Hora| D{Groq API}
    D -->|Sucesso| E[Resposta LLM]
    D -->|Falha / Rate Limit| F[🔄 Fallback OpenRouter]
    F --> E
    E -->|SpeechSynthesis| G[🔊 Áudio J.A.R.V.I.S.]
```

---

## 🤝 Desenvolvimento & Mentoria com IA

Este projeto foi desenvolvido com o auxílio do **Google Gemini Pro**, atuando como tutor técnico e *pair programmer* durante a integração das APIs de voz (`Web Speech API`), configuração do servidor Express com fallback entre Groq e OpenRouter, ajustes de CSS do Reator Arc e deploy na Vercel.

---

## 📁 Estrutura de Arquivos

```text
agente-ia/
├── .github/
│   └── workflows/
│       └── node.js.yml      # Pipeline de CI/CD no GitHub Actions
├── img/
│   └── reactor.png          # Imagem base do Reator Arc
├── .env.example             # Modelo de variáveis de ambiente
├── .gitignore               # Arquivos ignorados pelo Git (node_modules, .env)
├── index.html               # Interface principal e integração com Web Speech API
├── package.json             # Dependências e scripts (start e test)
├── package-lock.json        # Versões exatas das dependências
├── README.md                # Documentação do projeto
├── server.js                # Servidor Node.js/Express e rotas da IA
├── style.css                # Estilização, efeitos glow e filtros do Reator Arc
└── vercel.json              # Configuração de rotas e deploy serverless na Vercel
```

---

<div align="center">
  <p>Gostou? Deixa uma estrela no repositório! ⭐️</p>
</div>
