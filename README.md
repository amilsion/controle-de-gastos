# 💸 Controla+ — Controle de Gastos Pessoais (PWA)

Aplicativo web progressivo (**PWA**) leve, gratuito e **100% offline-first** para controle de gastos pessoais diários, mensais e anuais. Desenvolvido com **Vue 3** e **Chart.js**, sem necessidade de servidor ou banco de dados externo — todos os lançamentos e comprovantes ficam armazenados localmente no navegador via `localStorage`.

---

## ✨ Funcionalidades

- **Painel Financeiro Completo:** Resumo de gastos do dia, do mês, do ano e média diária do mês corrente.
- **Meta Mensal com Barra de Progresso:** Acompanhe visualmente quanto do orçamento mensal já foi utilizado.
- **Gráficos Interativos (Chart.js):** Evolução dos últimos 6 meses, distribuição por categoria (rosca) e análise diária/mensal nos relatórios.
- **Upload de Comprovantes:** Anexe fotos de notas ou recibos com redimensionamento e compressão automática em JPEG para economizar espaço no `localStorage`.
- **Relatórios e Exportação CSV:** Filtros diários, mensais e anuais com exportação direta para planilhas (`.csv` compatível com Excel).
- **PWA Instalável & Offline:** Pode ser instalado no celular (Android/iOS) ou computador (Chrome/Edge) e funciona mesmo sem internet.
- **Tema Claro e Tema Escuro:** Alternância instantânea com persistência de preferência.

---

## 📁 Estrutura do Projeto

```text
controla-mais/
├── index.html            # Aplicação Vue 3 + SEO completo + registro PWA
├── manifest.webmanifest  # Configuração de instalação PWA (ícones, atalhos, cores)
├── sw.js                 # Service Worker para cache e funcionamento offline
├── netlify.toml          # Cabeçalhos HTTP, cache e MIME types para o Netlify
├── og-image.png          # Imagem de pré-visualização social (1200x630)
├── robots.txt            # Diretivas de indexação para buscadores
├── sitemap.xml           # Mapa do site para SEO
├── README.md             # Documentação do repositório
└── icons/
    ├── favicon.svg
    ├── apple-touch-icon.png
    ├── icon-192.png
    ├── icon-192-maskable.png
    ├── icon-512.png
    └── icon-512-maskable.png
```

---

## 🚀 Como Publicar no Netlify via Git

1. Crie um repositório no **GitHub**, **GitLab** ou **Bitbucket** e envie todos os arquivos desta pasta.
2. Acesse [app.netlify.com](https://app.netlify.com) e clique em **Add new site → Import an existing project**.
3. Conecte seu repositório Git e configure:
   - **Build command:** *(deixe em branco — site 100% estático)*
   - **Publish directory:** `.`
4. Clique em **Deploy site**.
5. *(Opcional)* Após o deploy, substitua `https://seu-projeto.netlify.app/` nos arquivos `index.html` (`<link rel="canonical">`), `robots.txt` e `sitemap.xml` pela URL final gerada pelo Netlify.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & CSS3** (Variáveis CSS, Grid/Flexbox responsivo, Design System Claro/Escuro)
- **Vue.js 3** (CDN Production Build)
- **Chart.js 4** (Gráficos de barras e rosca responsivos)
- **Web Storage API (`localStorage`)** & **Canvas API** (Compressão de imagens)
- **Service Workers & Web App Manifest** (PWA Offline)
