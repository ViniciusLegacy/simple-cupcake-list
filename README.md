# Cookie List 🧁

Projeto de estudo de **HTML e CSS**, desenvolvido a partir de um desafio da [Rocketseat](https://www.rocketseat.com.br/). A proposta é montar a página de uma receita (no caso, um *Cupcake de café com chantilly*), exercitando estruturação semântica de conteúdo e estilização com CSS puro.

## O que o projeto trabalha

- **Estrutura semântica em HTML**: uso de `header`, `main`, `section`, `footer`, listas (`ul`/`li`) e títulos hierárquicos (`h1`/`h2`) para organizar o conteúdo de uma receita (sobre o prato, ingredientes e modo de preparo).
- **Estilização com CSS**:
  - Reset básico de margens/paddings e `box-sizing: border-box`.
  - Importação e uso de fontes externas via Google Fonts (fonte *Alice*).
  - Cores customizadas através de variáveis no `:root`.
  - Layout centralizado com largura fixa, bordas arredondadas e espaçamentos entre seções.
  - Imagem de fundo (`background-image`) e imagens de conteúdo com `border-radius`.
  - Combinadores CSS (`+`) para espaçamento entre elementos irmãos (ex: `section + section`, `#about p + p`).

## Estrutura de arquivos

```
cookie-list/
├── index.html        # Página principal com o conteúdo da receita
├── style.css         # Estilos da página
└── assets/
    ├── main-image.png       # Imagem principal do cupcake
    ├── bg-image.png         # Imagem de fundo da página
    └── ph_heart-fill.svg    # Ícone de coração usado no rodapé
```

## Como visualizar

Basta abrir o arquivo `index.html` em um navegador — não há dependências, build ou servidor necessários.

## Observações

- O projeto está em português (`lang="pt-br"`) e foi feito puramente para fins de aprendizado, sem preocupação com responsividade ou compatibilidade entre navegadores.
- A `<title>` da página ainda está com o valor padrão (`Document`) e pode ser atualizada para refletir o conteúdo (ex: "Cupcake de café com chantilly").
