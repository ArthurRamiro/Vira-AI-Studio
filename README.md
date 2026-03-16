# ⚡ Vira — Insights de Vídeo Viral com IA

O **Vira** é uma plataforma web experimental desenvolvida para redefinir como criadores de conteúdo identificam e extraem momentos virais de seus vídeos. Através da fusão entre **Inteligência Artificial (Google Gemini)** e o processamento inteligente da **Cloudinary**, o Vira escaneia automaticamente vídeos, transcreve áudio e decide quais segmentos têm maior potencial de engajamento.

> [!NOTE]
> Este projeto foi desenvolvido durante o **NLW Operator 2026** (Trilha Iniciante) da Rocketseat, focando em IA aplicada ao desenvolvimento web.

---

## 🚀 Funcionalidades

- **Análise Semântica:** A IA entende o contexto e o tom do vídeo através da transcrição automática.
- **Detecção de Picos de Engajamento:** Identifica segmentos de 30 a 60 segundos com maior potencial de viralização.
- **Integração com Gemini API:** Utiliza o modelo `gemini-2.5-flash` para processamento de linguagem natural e decisão editorial.
- **Upload via Cloudinary:** Gerenciamento robusto de arquivos de vídeo e transcrição automática de áudio.
- **Interface Premium & Responsiva:** Design moderno com suporte a Dark/Light mode, animações fluidas com GSAP e navegação adaptada para dispositivos móveis (Mobile Drawer).
- **Preview e Exportação:** Visualize o clipe gerado e faça o download diretamente para postar em suas redes sociais.

---

## 🛠️ Tecnologias Utilizadas

- **Frontend:** HTML5, CSS3 (Vanilla com Variáveis e Modern Layouts), JavaScript (ES6+).
- **Animações:** [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/) para transições e efeitos de entrada.
- **Ícones:** [Lucide Icons](https://lucide.dev/).
- **AI Engine:** [Google Gemini API](https://ai.google.dev/).
- **Media Hosting & API:** [Cloudinary Video Upload Widget](https://cloudinary.com/) (com transcrição automática via add-on).
- **Design:** Foco em UX Premium, Glassmorphism e Responsividade.

---

## ⚙️ Como Utilizar

### Pré-requisitos
1. **Chave da API Gemini:** Você precisará de uma chave gratuita obtida no [Google AI Studio](https://aistudio.google.com/).
2. **Navegador Moderno:** Compatível com as APIs de visualização de vídeo e animações modernas.

### Passo a Passo
1. Clone este repositório ou baixe os arquivos.
2. Abra o arquivo `index.html` em seu navegador (ou utilize uma extensão como *Live Server* no VS Code).
3. Na interface da aplicação, cole sua **Chave da API Gemini**.
4. Clique no botão de upload e selecione um vídeo (MP4, MOV ou WebM até 100MB).
5. Aguarde o processamento (A IA irá transcrever o vídeo e selecionar o melhor momento).
6. Assista ao "Momento Viral" e clique em **Baixar Clipe** ou **Compartilhar**.

---

## 📁 Estrutura do Projeto

```text
.
├── index.html        # Estrutura principal e lógica do app
├── styles.css        # Estilização, Design System e Tokenization
└── README.md         # Documentação do projeto
```

---

## 👨‍💻 Autor

Desenvolvido por **Arthur Ramiro Martins** durante o **NLW Operator** (Trilha Iniciante) da Rocketseat.

- **LinkedIn:** [Arthur Ramiro](https://www.linkedin.com/in/arthur-ramiro-4011322a1/)
- **GitHub:** [ArthurRamiro](https://github.com/ArthurRamiro)

---

## 📝 Licença

Este projeto é para fins educacionais. Sinta-se à vontade para explorar e aprender com o código!

---

<p align="center">
  Feito por Arthur Ramiro
</p>
