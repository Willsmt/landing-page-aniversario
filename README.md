> 👉 **Acesse aqui:**  
>🔗 https://landing-page-aniversario-eight.vercel.app/
> ## 🎬 Demonstração
> ![Demonstração da Landing Page Nexcel](./assets/landing-page-aniversario.gif)
---

---

# 🎂 Willians 30 Anos - Convite Digital

Este projeto é uma **Landing Page de Convite Digital** interativa e elegante, desenvolvida para celebrar os 30 anos do Willians. A aplicação combina uma estética premium com funcionalidades práticas para facilitar a confirmação de presença (RSVP) e o engajamento dos convidados.

## ✨ Funcionalidades em Destaque

*   **Timer de Contagem Regressiva:** Sistema inteligente que calcula dias, horas, minutos e segundos até 26/12/2026, com efeito visual de "flip" nos números.
*   **Partículas Dinâmicas:** Sistema de partículas gerado via JavaScript para criar um fundo atmosférico e festivo na seção inicial.
*   **RSVP com WhatsApp:** Integração que coleta dados de acompanhantes e restrições alimentares, formatando automaticamente uma mensagem profissional para o WhatsApp.
*   **UX & Micro-interações:**
    *   **Feedback de Erro:** Efeito de vibração (*shake*) e mudança de cor em campos obrigatórios não preenchidos.
    *   **Animações On-Scroll:** Entrada suave de elementos utilizando a biblioteca **AOS**.
*   **Design Responsivo:** Tipografia fluida e layout adaptável para mobile e desktop.

## 🚀 Tecnologias e Ferramentas

*   **Frontend:** HTML5, SCSS (Arquitetura Modular) e JavaScript (ES6+).
*   **Bundler:** **Parcel** para automação de tarefas e otimização de assets.
*   **Bibliotecas:**
    *   **AOS (Animate On Scroll):** Para gerenciamento de animações de entrada.
    *   **Sass:** Pré-processador para estilização avançada.

## 🛠️ Instalação e Uso

1.  **Clone o projeto:**
    ```bash
    git clone https://github.com/seu-usuario/willians30.git
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Ambiente de Desenvolvimento (Live Reload):**
    ```bash
    npm run dev
    ```

4.  **Build para Produção (Otimizado):**
    ```bash
    npm run build
    ```

## 📂 Estrutura do Projeto

*   `src/scripts/main.js`: Contém a lógica de animações, timer, geração de partículas e manipulação do DOM.
*   `src/styles/`: Organizado em módulos SCSS para fácil manutenção.
*   `src/index.html`: Estrutura principal com atributos `data-aos` para gatilhos de animação.

---

### 💡 Nota de Configuração (RSVP)
Para que o botão de confirmação funcione corretamente, certifique-se de alterar a variável `numero` no arquivo `main.js` para o número de WhatsApp que receberá as confirmações:
```javascript
// Exemplo: 55 + DDD + Número
const numero = '55119XXXXXXXX';
```
