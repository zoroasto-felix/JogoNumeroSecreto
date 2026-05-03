# 🎮 Jogo do Número Secreto

> Uma aplicação interativa de adivinhação com lógica de programação, manipulação do DOM e acessibilidade por voz.

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Linguagem](https://img.shields.io/badge/Linguagem-JavaScript-yellow)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-ResponsiveVoice-blue)

---

## 🧠 Visão Geral do Sistema

Esta é uma **aplicação web interativa** onde o usuário deve descobrir um número aleatório gerado pelo sistema entre 1 e 10. Ela combina uma **interface futurista** com lógica robusta para garantir uma experiência fluida e acessível, incluindo **narração por voz em português brasileiro**.

---

## 🚀 Funcionalidades da Aplicação

### ✅ Lógica e Interatividade
* **Sorteio Inteligente**: Gera um número entre 1 e 10 usando recursão para evitar repetições consecutivas até esgotar o limite.
* **Validação de Chutes**: Informa em tempo real se o número secreto é maior ou menor que o valor inserido.
* **Acessibilidade por Voz**: Integração com a API **ResponsiveVoice** para narrar os textos da tela em português brasileiro.

### 🎲 Controle de Fluxo
* **Contador de Tentativas**: Exibe a quantidade exata de tentativas necessárias para o acerto.
* **Reinício Dinâmico**: O botão "Novo Jogo" é habilitado apenas após o acerto, resetando o estado sem recarregar a página.

---

## 📊 Diagrama de Conexão do Projeto

```mermaid
graph TD
    A[index.html] --> B[style.css]
    A --> C[app.js]
    C --> D[ResponsiveVoice API]
    A --> E[img/]

    classDef htmlStyle fill:#00ccff,stroke:#00ccff,color:#000
    classDef cssStyle fill:#ff00ff,stroke:#ff00ff,color:#000
    classDef jsStyle fill:#ffcc00,stroke:#ffcc00,color:#000
    classDef apiStyle fill:#e0e0e0,stroke:#e0e0e0,color:#000

    A:::htmlStyle
    B:::cssStyle
    C:::jsStyle
    D:::apiStyle
```

---

## 🎨 Estética da Interface

### 🎨 Paleta de Cores
* **Fundo**: Gradiente `#1354A5` → `#041832` → `#01080E`.
* **Destaque Azul**: `#1875E8` (botões, borda do painel e texto em destaque).
* **Input**: Fundo branco `#FFFFFF` com texto `#1875E8`.
* **Botão Desabilitado**: Cinza (`gray`).
* **Textos**: Branco `#FFFFFF`.

### 🅰️ Tipografia
* **Chakra Petch (700)**: Títulos `h1` — estilo tech/futurista.
* **Inter (400 / 700)**: Parágrafos e botões — legibilidade moderna.

---

## 🛠️ Tecnologias Utilizadas

| Linguagem | Finalidade |
| :--- | :--- |
| **HTML5** | Estruturação semântica e interface do usuário. |
| **CSS3** | Gradiente, responsividade e estilização futurista. |
| **JavaScript (ES6+)** | Lógica do jogo, manipulação do DOM e integração de API. |

---

## 🗂️ Estrutura de Arquivos

```text
.
├── img/
│   ├── ia.png          # Personagem principal (IA futurista)
│   ├── code.png        # Overlay de código binário (background)
│   └── Ruido.png       # Textura de ruído do painel central
├── app.js              # Lógica central do jogo
├── style.css           # Estilização e layout
└── index.html          # Estrutura principal da página
```

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais.