# 📖 Guia de Instalação e Execução

## Como Rodar o Site no Seu Computador

### Pré-requisitos

Você precisa ter instalado:
- **Node.js** (versão 16 ou superior) - [Baixar aqui](https://nodejs.org/)
- **pnpm** (gerenciador de pacotes) - Execute no terminal: `npm install -g pnpm`
- **VS Code** (editor de código) - [Baixar aqui](https://code.visualstudio.com/)
- **Git** (opcional, para clonar repositórios)

---

## Opção 1: Baixar os Arquivos Diretamente

### Passo 1: Baixar o Arquivo ZIP
1. Acesse o link do projeto
2. Clique em "Download" ou "Code" → "Download ZIP"
3. Extraia o arquivo em uma pasta no seu computador

### Passo 2: Abrir no VS Code
1. Abra o VS Code
2. Clique em **File** → **Open Folder**
3. Selecione a pasta `girias-brasil` que você extraiu
4. Clique em **Select Folder**

### Passo 3: Instalar Dependências
1. Abra o terminal no VS Code:
   - **Windows/Linux**: Pressione `Ctrl + '` (aspas simples)
   - **Mac**: Pressione `Cmd + '`
2. Na pasta do projeto, execute:
   ```bash
   pnpm install
   ```
3. Aguarde a instalação de todas as dependências (pode levar alguns minutos)

### Passo 4: Iniciar o Servidor de Desenvolvimento
No terminal, execute:
```bash
pnpm dev
```

Você verá uma mensagem como:
```
➜  Local:   http://localhost:3000/
```

### Passo 5: Abrir no Navegador
1. Abra seu navegador (Chrome, Firefox, Safari, Edge)
2. Acesse: **http://localhost:3000/**
3. Pronto! O site está rodando! 🎉

---

## Opção 2: Usar Git (Se Tiver Git Instalado)

### Passo 1: Clonar o Repositório
No terminal, execute:
```bash
git clone <URL-do-repositorio>
cd girias-brasil
```

### Passo 2: Instalar Dependências
```bash
pnpm install
```

### Passo 3: Iniciar o Servidor
```bash
pnpm dev
```

### Passo 4: Acessar no Navegador
Abra: **http://localhost:3000/**

---

## Estrutura de Pastas

```
girias-brasil/
├── client/
│   ├── public/
│   │   └── girias-data.json          # Dados de todas as gírias
│   └── src/
│       ├── components/
│       │   └── BrazilMap.tsx         # Mapa interativo
│       ├── pages/
│       │   └── Home.tsx              # Página principal
│       └── index.css                 # Estilos globais
├── package.json                       # Dependências do projeto
└── vite.config.ts                    # Configuração do Vite
```

---

## Comandos Úteis

| Comando | Descrição |
|---------|-----------|
| `pnpm dev` | Inicia o servidor de desenvolvimento |
| `pnpm build` | Cria a versão otimizada para produção |
| `pnpm preview` | Visualiza a versão de produção localmente |
| `pnpm test` | Executa os testes unitários |
| `pnpm check` | Verifica erros de TypeScript |

---

## Troubleshooting (Solução de Problemas)

### ❌ "pnpm: command not found"
**Solução**: Instale o pnpm globalmente:
```bash
npm install -g pnpm
```

### ❌ "Port 3000 is already in use"
**Solução**: A porta 3000 já está sendo usada. Você pode:
1. Fechar a aplicação que está usando a porta 3000
2. Ou usar uma porta diferente:
   ```bash
   pnpm dev -- --port 3001
   ```

### ❌ "Module not found"
**Solução**: Certifique-se de que instalou as dependências:
```bash
pnpm install
```

### ❌ Node.js não está instalado
**Solução**: [Baixe e instale Node.js](https://nodejs.org/) - escolha a versão LTS (Long Term Support)

---

## Funcionalidades do Site

✅ **Mapa Interativo**: Clique em qualquer estado para ver suas gírias
✅ **Busca de Gírias**: Procure por termo ou significado
✅ **270+ Gírias**: Mais de 10 gírias por estado
✅ **Responsivo**: Funciona em desktop, tablet e mobile
✅ **Offline**: Funciona completamente sem internet
✅ **Cores Brasileiras**: Design inspirado na bandeira do Brasil

---

## Precisa de Ajuda?

Se encontrar algum problema:
1. Verifique se tem Node.js e pnpm instalados: `node --version` e `pnpm --version`
2. Tente deletar a pasta `node_modules` e executar `pnpm install` novamente
3. Limpe o cache do navegador (Ctrl + Shift + Delete)
4. Reinicie o VS Code

---

**Divirta-se explorando as gírias brasileiras!** 🇧🇷
