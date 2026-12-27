# 🎙️ LiveStream AI Translator

> **Tradução e legendagem em tempo real por Inteligência Artificial para qualquer vídeo ou transmissão na web.**

![Status](https://shields.io)
![Licença](https://shields.io)
![Python](https://shields.io)

---

## 📖 Sobre o Projeto

O **LiveStream AI Translator** é uma ferramenta de código aberto projetada para capturar o áudio de qualquer vídeo reproduzido no navegador ou no sistema operacional (YouTube, Twitch, aulas online, reuniões, filmes sem legenda) e gerar legendas traduzidas em tempo real para o idioma de preferência do usuário.

O objetivo é eliminar barreiras linguísticas no consumo de conteúdo digital, oferecendo baixa latência e suporte a processamento local (offline/privado) ou via APIs de IA.

---

## ✨ Funcionalidades Principais

* **Captura de Áudio do Sistema:** Intercepta o som diretamente da saída de áudio do computador ou da aba do navegador, sem precisar de microfone.
* **Transcrição Automática (ASR):** Converte fala em texto com alta precisão utilizando modelos avançados de reconhecimento de voz (como OpenAI Whisper / Faster-Whisper).
* **Tradução Instantânea:** Traduz o texto transcrito em tempo real para dezenas de idiomas.
* **Legenda Flutuante (Overlay):** Exibe uma janela transparente e personalizável sobreposta a qualquer vídeo em tela cheia.
* **Modo Local ou Nuvem:** Escolha entre rodar os modelos na sua própria GPU/CPU para privacidade total ou conectar chaves de API para maior velocidade em máquinas modestas.

---

## 🛠️ Arquitetura e Tecnologias

O fluxo de funcionamento segue três etapas contínuas em baixa latência:

`[Áudio do Vídeo]` ➔ **`Captura (Loopback)`** ➔ **`IA de Transcrição (STT)`** ➔ **`IA de Tradução (LLM/NMT)`** ➔ **`[Overlay de Legenda]`**

* **Linguagem Base:** Python / TypeScript *(ajuste conforme sua stack)*
* **Motor de Transcrição:** `faster-whisper` / `whisper.cpp`
* **Motor de Tradução:** `NLLB-200` / `Argos Translate` / APIs de LLMs
* **Interface / Overlay:** Electron / PyQt6 / Extensão de Navegador

---

## 🚀 Como Instalar e Usar

### Pré-requisitos
* Python 3.10 ou superior (ou Node.js, caso seja extensão/Electron)
* Placa de vídeo NVIDIA com suporte a CUDA *(recomendado para baixa latência local)*

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   cd livestream-ai-translator
   ```

2. **Crie um ambiente virtual e instale as dependências:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # No Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Execute a aplicação:**
   ```bash
   python main.py --source auto --target pt
   ```

---

## 🗺️ Roadmap

- [x] Captura de áudio loopback em tempo real
- [x] Integração com modelo de transcrição Whisper
- [ ] Interface gráfica para configuração de fontes, cores e posição da legenda
- [ ] Suporte nativo como extensão para Chrome/Edge/Firefox
- [ ] Opção de dublagem por voz sintética (Text-to-Speech) em tempo real

---

## 🤝 Como Contribuir

Contribuições são muito bem-vindas! Se você tem ideias para reduzir a latência ou adicionar novos modelos de IA:

1. Faça um **Fork** do projeto.
2. Crie uma branch para sua funcionalidade (`git checkout -b feature/NovaFuncionalidade`).
3. Faça o commit das suas alterações (`git commit -m 'Adiciona nova funcionalidade'`).
4. Envie para o repositório remoto (`git push origin feature/NovaFuncionalidade`).
5. Abra um **Pull Request**.

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
