# Portfólio — Bruno Parente

Site de portfólio pessoal feito com **HTML, CSS e JavaScript**, sem frameworks.
Bruno Parente · estudante de Ciência da Computação na CESAR School.

🔗 **Site publicado:** <https://bp69-96.github.io/portfolio/>

📁 **Repositório:** <https://github.com/bp69-96/portfolio>

## O que tem no site

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Início | `index.html` | Apresentação, formação, ferramentas que utilizo, o que gosto de fazer e contato |
| Projetos | `projetos.html` | Descrição do artefato do Projeto 1 |
| Sobre mim | `sobre.html` | Minha história, interesses profissionais e o que me inspira |

## Estrutura de arquivos

```
portfolio/
├── index.html
├── sobre.html
├── projetos.html
├── style.css        # estilos de todas as páginas
├── script.js        # comportamento (período do curso, janelas de contato, WhatsApp)
├── README.md
└── img/
    ├── foto-bruno.jpg
    ├── foto-descontraida.jpg
    ├── ultimo-byte.jpg
    └── favicon.svg
```

## Critérios do trabalho e onde foram atendidos

| Critério | Como foi atendido |
| --- | --- |
| Layout bem estruturado, com Flexbox ou Grid | `style.css`: **Grid** no início, nos cartões e na página "Sobre mim"; **Flexbox** na navegação, botões, lista de ferramentas e rodapé |
| Diversidade de componentes (tags semânticas) | `header`, `nav`, `main`, `section`, `article`, `figure`/`figcaption`, `address`, `footer`, além de `ul`, `dl` e títulos `h1`–`h3` em ordem |
| Navegação simples (pelo menos duas páginas além do `index.html`) | Duas páginas além do início: `sobre.html` e `projetos.html`, ligadas pelo menu do topo |
| Recurso em JavaScript (no mínimo um) | `script.js`: período do curso que muda sozinho a cada semestre, janelas de contato, formulário de e-mail e abertura do WhatsApp com mensagem pronta |
| Marcação válida (Markup Validation Service) | Conferir cada página em <https://validator.w3.org/> (veja abaixo) |
| README com mais de um commit de atualização | Este arquivo; atualize-o em commits separados conforme o site evolui |

## Sugestões do trabalho

- **Interesses profissionais:** página `sobre.html`
- **Artefato do Projeto 1:** página `projetos.html`
- **O que me inspira:** página `sobre.html`

## Como ver o site no computador

Basta abrir o `index.html` no navegador. Não precisa instalar nada.

## Como publicar no GitHub Pages

1. Crie um repositório público no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
4. Aguarde alguns minutos: o endereço do site aparece na mesma tela.

## Como validar o HTML

1. Acesse <https://validator.w3.org/> e abra a aba **Validate by URI**.
2. Cole o endereço de cada página publicada (`index.html`, `sobre.html` e `projetos.html`).
3. Corrija o que for apontado e faça um commit com a correção.

## Tecnologias

HTML5 · CSS3 (Grid e Flexbox) · JavaScript · Git e GitHub

## Contato

- GitHub: <https://github.com/bp69-96>
- E-mail: Bparente2007@gmail.com
- LinkedIn: <https://www.linkedin.com/in/bruno-parente-222485428>
