<img width="1342" height="632" alt="Shikai_tela_inicial" src="https://github.com/user-attachments/assets/e1eaff5e-5416-474e-b3eb-59fdee67c2d3" />

# 視 Shikai

Um assistente pessoal multimodal **zero-build** (um único arquivo `index.html`) com visual em vidro fosco, suporte multi-provedor, compartilhamento de tela animado, voz em tempo real via **Gemini Live API**, **Plugins JS em Web Worker sandbox** e cofre criptografado de chaves.

---

## Principais Recursos

* **Interface minimalista com 7 temas:** *Pôr do Sol (padrão)*, *Deserto*, *Natureza*, *Oceano*, *Sakura*, *Escuro* e *Claro* — tudo em vidro fosco responsivo.
* **Multi-provedor de IA:** conecte **Google Gemini**, **OpenAI**, **OpenRouter**, **Groq**, **Anthropic (Claude)** ou qualquer endpoint **Custom / Ollama** compatível com OpenAI. Salve vários modelos e troque rápido direto na caixa de mensagem (com busca automática de modelos via API).
* **Gemini Live (voz + tela em tempo real):** conversa bidirecional via WebSocket (`BidiGenerateContent`) transmitindo áudio PCM e 1 frame por segundo da sua tela, com legendas ao vivo e interrupção natural (*barge-in*). O botão **Live** fica automaticamente marcado como *Inativo neste modelo* em provedores sem suporte.
* **Tela flutuante & Anexos (`+`):** clique em **Tela** na barra de mensagem para abrir uma prévia animada saindo logo acima do composer (com modo automático de 5–30s e captura manual), ou clique em **`+`** para anexar imagens e arquivos de texto/código (`.txt`, `.md`, `.json`, `.js`, `.ts`, `.py`, `.html`, `.css`, `.csv`, `.log`).
* **Streaming SSE + Botão Parar:** respostas em tempo real nos modelos Gemini com `AbortController` para interromper a geração mantendo o texto já recebido.
* **Plugins JS em Sandbox real (`Web Worker`):** ferramentas executadas via *Function Calling* em um **Web Worker isolado** (sem acesso ao DOM, `localStorage` ou chaves de API) e com timeout de 5 segundos. Compatível com importação de schemas do **Shikai**, **OpenAI Tools** e **Anthropic (`input_schema`)**.
* **Skills (`SKILL.md` / JSON):** personalize comportamentos e especializações (*Coach de Games*, *Revisor de Código*, *Tutor*, *Tradutor*, *Produtividade*) ou importe arquivos `SKILL.md`.
* **Histórico de conversas & Comandos `/`:** barra lateral retrátil com busca, renomear, excluir e exportação em `.md`, além de paleta de comandos rápidos (`/tela`, `/live`, `/nova`, `/exportar`, `/modelo`, `/tema`, `/config`, `/skill`, `/plugin`, `/limpar`) acessível por `/` ou `Ctrl+K`.
* **Uso & Tokens:** painel estilo dashboard com tokens de entrada, saída, hoje, sessões, mensagens, modelos mais usados e cota/limite configurável.
* **Segurança (Cofre AES-GCM 256-bit):** criptografia local via Web Crypto API com senha mestra (PBKDF2) e **Modo Sessão Volátil** (chaves apenas em memória).

<img width="1346" height="631" alt="Shinka_Configurações_Tokens" src="https://github.com/user-attachments/assets/48687fe1-581c-4f2c-ac6f-e6ef0e06fad3" />


---

## Como usar

1. Baixe o arquivo `index.html` ou acesse pelo link do **GitHub Pages**.
2. Clique em **Configurações → Provedores & APIs** e adicione sua chave (ex.: [Google AI Studio](https://www.google.com/search?q=https%3A%2F%2Faistudio.google.com%2Fapikey) para usar Gemini + Live).
3. *(Opcional)* Ative uma senha mestra em **Configurações → Segurança** para criptografar suas chaves localmente.
4. Digite no chat, anexe arquivos com **`+`**, compartilhe sua tela clicando em **Tela** ou clique em **Live** para conversar por voz em tempo real.

> **Dica:** para uma demonstração melhor no repositório, substitua este aviso por um GIF ou vídeo curto (15–20s) mostrando a troca de temas, a prévia da tela e o modo Live ou um plugin em ação.

---

---

## Segurança & Privacidade (BYOK)

* Este projeto é **100% client-side** (*Bring Your Own Key*) — nenhuma chave fica embutida no HTML e todos os dados (`localStorage` / `sessionStorage`) ficam exclusivamente no navegador de cada usuário.
* As requisições vão diretamente do navegador para os endpoints oficiais dos provedores configurados.
* Como em qualquer aplicativo puramente HTML sem backend próprio, recomenda-se **sempre configurar limites de gastos/cota** no painel da sua API e nunca publicar o arquivo contendo chaves dentro do código.

<img width="1345" height="633" alt="Shinkai_Segurança" src="https://github.com/user-attachments/assets/1723ed55-4609-4e13-9199-94ca958acefb" />


---

## Notas técnicas

* Construído em HTML, CSS e JavaScript puro (*zero-build*) utilizando Tailwind CSS via CDN, Lucide Icons e Web APIs nativas (`getDisplayMedia`, `MediaRecorder`, `Web Audio`, `WebSocket`, `Web Worker`, `Web Crypto`).
* Plugins JavaScript de terceiros são executados dentro de um `Blob Web Worker` isolado com comunicação RPC restrita (`showToast`, `copy`, `addNote`, `addTimer`).
