# 🇧🇷 Gírias dos Estados Brasileiros

Um site interativo e educativo que apresenta as gírias regionais de todos os 27 estados brasileiros (26 estados + Distrito Federal).

## ✨ Características

- **🗺️ Mapa Interativo**: Clique em qualquer estado para descobrir suas gírias regionais
- **📝 270+ Gírias**: Mais de 10 gírias autênticas por estado
- **🔍 Sistema de Busca**: Procure gírias por termo ou significado
- **📱 Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **🌐 Offline**: Funciona completamente sem conexão com internet
- **🎨 Design Brasileiro**: Cores inspiradas na bandeira do Brasil
- **⚡ Rápido**: Construído com React, Vite e Tailwind CSS

## 🚀 Início Rápido

### Pré-requisitos
- Node.js 16+ ([Baixar](https://nodejs.org/))
- pnpm (`npm install -g pnpm`)

### Instalação

1. **Clone ou baixe o projeto**
   ```bash
   git clone <url-do-repositorio>
   cd girias-brasil
   ```

2. **Instale as dependências**
   ```bash
   pnpm install
   ```

3. **Inicie o servidor de desenvolvimento**
   ```bash
   pnpm dev
   ```

4. **Abra no navegador**
   ```
   http://localhost:3000/
   ```

## 📂 Estrutura do Projeto

```
girias-brasil/
├── client/
│   ├── public/
│   │   └── girias-data.json          # Base de dados com todas as gírias
│   └── src/
│       ├── components/
│       │   ├── BrazilMap.tsx         # Componente do mapa interativo
│       │   └── ui/                   # Componentes shadcn/ui
│       ├── pages/
│       │   ├── Home.tsx              # Página principal
│       │   └── Home.test.tsx         # Testes da página
│       ├── App.tsx                   # Componente raiz
│       ├── main.tsx                  # Ponto de entrada
│       └── index.css                 # Estilos globais
├── package.json                       # Dependências do projeto
├── vite.config.ts                    # Configuração do Vite
├── vitest.config.ts                  # Configuração dos testes
└── GUIA_INSTALACAO.md               # Guia completo de instalação
```

## 🎮 Como Usar

1. **Selecione um Estado**: Clique em qualquer estado no mapa
2. **Veja as Gírias**: A lista de gírias do estado aparecerá à direita
3. **Busque Gírias**: Use a barra de busca para encontrar gírias específicas
4. **Leia o Significado**: Cada gíria tem sua tradução para português padrão

## 📊 Dados

O projeto contém gírias de todos os 27 estados:

**Região Norte**: Acre, Amapá, Amazonas, Pará, Rondônia, Roraima, Tocantins

**Região Nordeste**: Alagoas, Bahia, Ceará, Maranhão, Paraíba, Pernambuco, Piauí, Rio Grande do Norte, Sergipe

**Região Centro-Oeste**: Distrito Federal, Goiás, Mato Grosso, Mato Grosso do Sul

**Região Sudeste**: Espírito Santo, Minas Gerais, Rio de Janeiro, São Paulo

**Região Sul**: Paraná, Rio Grande do Sul, Santa Catarina

## 🛠️ Comandos Disponíveis

```bash
# Desenvolvimento
pnpm dev              # Inicia servidor de desenvolvimento
pnpm dev --port 3001 # Inicia em porta diferente

# Build
pnpm build           # Cria versão otimizada para produção
pnpm preview         # Visualiza versão de produção

# Testes
pnpm test            # Executa testes unitários
pnpm test -- --ui    # Executa testes com interface visual

# Qualidade
pnpm check           # Verifica erros de TypeScript
```

## 🎨 Tecnologias Utilizadas

- **React 19**: Framework UI
- **TypeScript**: Tipagem estática
- **Vite**: Build tool rápido
- **Tailwind CSS 4**: Framework CSS
- **shadcn/ui**: Componentes UI reutilizáveis
- **Wouter**: Roteamento leve
- **Vitest**: Framework de testes

## 📝 Exemplos de Gírias

### São Paulo (SP)
- **Daora**: Legal
- **Rolê**: Dar uma volta, um passeio
- **Mano**: Gíria usada para chamar alguém

### Bahia (BA)
- **Oxe ou oxente**: Interjeição de espanto
- **Vixe**: Expressão de espanto
- **Comer água**: Beber

### Rio Grande do Sul (RS)
- **Tchê**: Saudação
- **Guri/Guria**: Menino/menina
- **Bah**: Interjeição de admiração

## 🌐 Funcionalidade Offline

O site funciona completamente offline! Todos os dados das gírias estão armazenados localmente em `girias-data.json`, então você pode usar o site sem conexão com a internet.

## 🧪 Testes

O projeto inclui testes unitários para validar as funcionalidades principais:

```bash
pnpm test
```

Resultado esperado: **7 testes passando** ✅

## 📱 Responsividade

O site é totalmente responsivo e funciona em:
- ✅ Desktop (1920px+)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (320px - 767px)

## 🎓 Objetivo Educativo

Este projeto foi criado para fins educativos e culturais, com o objetivo de:
- Preservar as expressões regionais do Brasil
- Divulgar a riqueza linguística de cada estado
- Facilitar o aprendizado sobre a diversidade cultural brasileira

## 📄 Licença

Este projeto é de código aberto e pode ser usado livremente para fins educacionais.

## 🤝 Contribuições

Sugestões de melhorias são bem-vindas! Você pode:
- Adicionar mais gírias
- Melhorar o design
- Corrigir erros
- Sugerir novas funcionalidades

## 📞 Suporte

Se encontrar problemas:
1. Verifique se tem Node.js e pnpm instalados
2. Tente deletar `node_modules` e executar `pnpm install` novamente
3. Limpe o cache do navegador
4. Consulte o arquivo `GUIA_INSTALACAO.md`

---

**Desenvolvido com ❤️ para preservar a cultura linguística do Brasil** 🇧🇷
