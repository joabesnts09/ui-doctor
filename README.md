# UI Doctor

Projeto base com [Next.js](https://nextjs.org), [TypeScript](https://www.typescriptlang.org) e [Tailwind CSS](https://tailwindcss.com).

## Stack

- **Next.js 16** — App Router
- **React 19**
- **TypeScript**
- **Tailwind CSS v4**
- **ESLint**

## Estrutura

```
src/
  app/
    layout.tsx    # Layout raiz
    page.tsx      # Página inicial
    globals.css   # Estilos globais e tema Tailwind
public/           # Arquivos estáticos
```

## Como rodar

Instale as dependências (se ainda não instalou):

```bash
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000) no navegador.

## Scripts

| Comando        | Descrição                    |
| -------------- | ---------------------------- |
| `npm run dev`  | Servidor de desenvolvimento  |
| `npm run build`| Build de produção            |
| `npm run start`| Servidor de produção         |
| `npm run lint` | Verificação com ESLint       |
