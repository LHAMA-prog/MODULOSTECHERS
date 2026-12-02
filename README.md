# 🌐 Módulos Techers

Projetos que desenvolvi nos módulos de front-end da **Techers**. Cada módulo fica em sua própria pasta, com todo o histórico de commits preservado desde o primeiro arquivo, e o repositório inteiro é publicado no **GitHub Pages**.

**[Ver online](https://lhama-prog.github.io/MODULOSTECHERS/)**

## 📚 Módulos

| Módulo | Projeto | O que pratiquei | Link |
|---|---|---|---|
| **1** | Página "Sobre mim" | HTML semântico, formulário acessível, Git | [Ver online](https://lhama-prog.github.io/MODULOSTECHERS/Modulo1-sobre-mim/) |
| **2** | Cartão de visitas digital | CSS, variáveis, Google Fonts, Box Model | [Ver online](https://lhama-prog.github.io/MODULOSTECHERS/Modulo2-cartao/) |

### Módulo 1 · Página "Sobre mim"

Uma página pessoal feita só com HTML, para praticar a estrutura semântica de um documento.

- Estrutura com `header`, `nav`, `main`, `section` e `footer`
- Menu de navegação com âncoras para cada seção (Sobre mim, Interesses e Contato)
- Formulário de contato acessível: cada campo tem um `label` ligado pelo atributo `for`, com tipos `text` e `email` e campos obrigatórios (`required`)
- Página conferida no [W3C Validator](https://validator.w3.org/)
- Versionada com Git desde o primeiro arquivo

### Módulo 2 · Cartão de visitas digital

Um cartão pessoal com foto, nome, função e links para GitHub, LinkedIn e Instagram.

- Paleta de cores definida em **variáveis CSS** (`:root`), reaproveitada em toda a página
- Fonte **Public Sans** do Google Fonts
- Espaçamentos com o **Box Model** (`margin`, `padding`, `border`) e `box-sizing: border-box`
- Foto redonda com `border-radius` e `object-fit: cover`
- Largura máxima de 360px, adaptando-se a telas de celular

### Página inicial

O `index.html` da raiz é a porta de entrada do GitHub Pages: mostra os módulos como cartões clicáveis, usando a mesma paleta e a mesma fonte do Módulo 2.

## 📁 Estrutura

```
MODULOSTECHERS/
├── index.html               # página inicial com links para os módulos
├── Modulo1-sobre-mim/
│   ├── index.html
│   └── imagens/
└── Modulo2-cartao/
    ├── index.html
    ├── css/
    │   └── style.css
    └── imagens/
```

## ▶️ Como rodar

Não precisa instalar nada. Clone o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/LHAMA-prog/MODULOSTECHERS.git
cd MODULOSTECHERS
xdg-open index.html    # no Windows: start index.html · no macOS: open index.html
```

## 🛠️ Tecnologias

- HTML5
- CSS3
- Google Fonts
- Git e GitHub Pages

---

Feito por **Isac Alves** · [GitHub](https://github.com/LHAMA-prog) · [LinkedIn](https://www.linkedin.com/in/isac8alves)
