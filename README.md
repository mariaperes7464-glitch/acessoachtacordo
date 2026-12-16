# Serasa Limpa Nome — landing page

Projeto React + Vite.

## Executar localmente

Requer Node.js 20.19 ou superior.

```bash
npm install
npm run dev
```

## Gerar versão de produção

```bash
npm run build
```

O Vite gera os arquivos finais na pasta `dist/`.

## Deploy na Vercel

1. Envie o conteúdo desta pasta para a raiz do repositório GitHub.
2. Importe o repositório na Vercel.
3. Use as configurações: Framework Preset `Vite`, Build Command `npm run build`, Output Directory `dist` e Install Command `npm install`.
4. Não envie `node_modules` nem a pasta `dist` ao GitHub; a Vercel instala as dependências e gera `dist` durante o deploy.

O arquivo `vercel.json` já define essas configurações para o projeto.
