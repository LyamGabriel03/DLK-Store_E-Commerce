# 🛍️ DLK Store — E-Commerce Front-End

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)

Interface moderna e responsiva de uma loja virtual (**DLK Store**), desenvolvida com foco em experiência do usuário, código limpo, modularização em JavaScript (ES Modules) e consumo dinâmico de produtos via API externa.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Autor](#-autor)

---

## 📖 Sobre o Projeto

A **DLK Store** é uma aplicação web de e-commerce que simula uma loja completa com catálogo dinâmico, filtragem por categorias, conversão de preços para o Real brasileiro (BRL), simulação de parcelamento sem juros e controle interativo de itens no carrinho de compras. O projeto também conta com uma página institucional (*Sobre Nós*).

---

## ✨ Funcionalidades

- **Cabeçalho Interativo:** Logotipo com efeito de transição, barra de pesquisa estilizada, perfil de usuário e contador dinâmico na sacola de compras.
- **Banner Hero & Benefícios:** Seção de destaque promocional seguida por 6 quadros informativos sobre os diferenciais da loja (Frete Grátis, Suporte 24/7, Troca Grátis por 30 dias, Pagamentos Seguros, Garantia de Qualidade e Eco-Sustentável).
- **Catálogo Dinâmico via API:** Carregamento automático de produtos e categorias diretamente da *Fake Store API*.
- **Filtro por Categorias:** Alternância fluida entre *Todos os produtos*, *Eletrônicos*, *Joalheria*, *Moda Masculina* e *Moda Feminina* com tradução automática.
- **Detalhes do Produto & Parcelamento:**
  - Conversão automática de Dólar (USD) para Real (BRL).
  - Exibição de avaliação em estrelas e contagem de avaliações.
  - Simulador de parcelas de **1x até 5x sem juros** através de seletor interativo.
- **Carrinho de Compras:** Botão *"Adicionar ao carrinho"* com feedback visual instantâneo e atualização em tempo real do contador no cabeçalho.
- **Navegação Completa:** Rodapé com botão de retorno suave ao topo (*Home*) redefinindo os filtros iniciais e redirecionamento para a página institucional (*About*).
- **Design Responsivo:** Adaptação para desktop, tablets e smartphones via CSS Grid e Flexbox.

---

## 🚀 Tecnologias Utilizadas

- **HTML5:** Estruturação semântica das páginas (`index.html` e `about.html`).
- **CSS3:** Estilização modular, variáveis CSS, Flexbox, CSS Grid e Media Queries para responsividade.
- **JavaScript (ES6+):** Manipulação do DOM, requisições assíncronas (`fetch` / `async-await`) e arquitetura dividida em **ES Modules** (`import`/`export`).
- **Lucide Icons:** Biblioteca de ícones minimalistas via CDN.
- **BootStrap:** Biblioteca de estilização via CDN.
- **Fake Store API:** API REST gratuita utilizada para simulação de produtos e categorias.

---

## 📁 Estrutura de Pastas

O projeto foi organizado separando responsabilidades (componentes, serviços de API e utilitários) para facilitar a manutenção e escalabilidade:

```text
DLK-Store-E-Commerce/
├── .vscode/
│   └── settings.json
├── css/
│   ├── style.css              # Estilos principais da loja
│   └── abouts.css             # Estilos da página Sobre Nós
├── imgs/                      # Imagens, ícones de benefícios e avatares
├── js/
│   ├── main.js                # Ponto de entrada e inicialização da aplicação
│   ├── components/            # Módulos de interface e interação
│   │   ├── cart.js            # Controle e contador do carrinho
│   │   ├── header.js          # Eventos de navegação e rodapé
│   │   └── productCard.js     # Renderização dinâmica dos cards de produtos
│   ├── services/              # Comunicação com serviços externos
│   │   └── api.js             # Requisições à Fake Store API
│   └── utils/                 # Funções auxiliares e formatações
│       ├── formatters.js      # Conversão monetária (BRL), estrelas e parcelas
│       └── translators.js     # Tradução das categorias da API
├── index.html                 # Página principal da loja
├── about.html                 # Página institucional
└── README.md                  # Documentação do projeto


## 👨‍💻 Autor

Desenvolvido por **Lyam Gabriel**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LyamGabriel03)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/lyam-gabriel-sousa-chaves-50a7983a2

)
