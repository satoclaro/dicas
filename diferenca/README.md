# Imagem Aleatória da Pasta

Página HTML minimalista que exibe **apenas a imagem sorteada** (sem textos, botões ou elementos extras) a cada carregamento.

## Estrutura de pastas

Coloque o arquivo `index.html` na mesma pasta onde está a subpasta com suas imagens:

```text
meu-projeto/
├── index.html
├── README.md
└── imagens/
    ├── foto1.jpg
    ├── foto2.jpg
    ├── foto3.png
    └── foto4.webp
```

## Como configurar

1. Crie uma pasta chamada `imagens` ao lado do arquivo `index.html` e coloque suas fotos lá dentro.
2. Abra o `index.html` em um editor de texto e atualize a lista `imagens` com os nomes exatos dos seus arquivos:

```js
const pasta = 'imagens/';
const imagens = [
  'foto1.jpg',
  'foto2.jpg',
  'foto3.png',
  'foto4.webp'
];
```

3. Abra o `index.html` no navegador. A cada atualização (`F5`), uma imagem diferente será carregada.

## Observações

- **Por que listar os nomes no código?** Por motivos de segurança, navegadores não permitem que uma página HTML pura leia automaticamente os arquivos de uma pasta local ou servidor sem listagem.
- **Sem repetição seguida:** O script usa `sessionStorage` para evitar exibir a mesma imagem duas vezes seguidas ao recarregar a página.
- **Compatibilidade:** Aceita qualquer formato suportado pelo navegador (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.svg`).
