# 📄 Gerador de Currículo Profissional Multi-Layout

Uma aplicação web moderna, interativa e 100% *client-side* desenvolvida em português para criação de currículos profissionais. Permite preencher seus dados, alternar entre 5 modelos visuais com pré-visualização instantânea em formato A4 e exportar o documento final diretamente para PDF.

---

## ✨ Funcionalidades

- **Pré-visualização em Tempo Real:** Todas as informações digitadas no formulário atualizam automaticamente a visualização do currículo em proporções reais de folha A4 (`210mm x 277mm`).
- **5 Modelos de Layout Exclusivos:**
  1. **Classic Blue (Padrão):** Layout tradicional com foto circular, cabeçalho destacado em azul e divisão em duas colunas.
  2. **Modern Minimalist (Sem Foto):** Visual limpo, centralizado, focado em tipografia e sem imagem de perfil.
  3. **Sidebar Elegant (Duas Colunas):** Modelo moderno com barra lateral escura para foto, dados de contato, habilidades e idiomas.
  4. **Executive Charcoal (Bloco Superior):** Design corporativo com cabeçalho escuro de alto contraste e leitura objetiva.
  5. **Creative Emerald (Moderno):** Estilo contemporâneo com cartões arredondados e destaques em verde esmeralda.
- **Seções Dinâmicas:** Adicione ou remova quantas experiências profissionais e formações acadêmicas forem necessárias.
- **Upload de Foto Local:** Carregamento instantâneo de imagem de perfil via `FileReader` (exibida nos layouts compatíveis).
- **Exportação Direta para PDF:** Geração e download do arquivo `.pdf` diretamente no navegador, sem necessidade de servidor ou cadastro.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — Estrutura semântica da aplicação (`lang="pt-BR"`).
- **Tailwind CSS (via CDN)** — Estilização responsiva e moderna da interface do formulário.
- **JavaScript (Vanilla JS)** — Motor dinâmico de renderização dos templates, manipulação do DOM e leitura de arquivos locais.
- **[html2pdf.js](https://ekoopmans.github.io/html2pdf.js/)** — Biblioteca *client-side* para conversão do currículo em documento PDF.
- **Google Fonts (`Inter`)** — Tipografia limpa para a interface de preenchimento.

---

## 🚀 Como Executar o Projeto

Como o projeto funciona inteiramente no navegador (sem back-end ou etapa de *build*):

1. **Clone o repositório** (ou baixe o arquivo HTML):
   ```bash
   git clone [https://github.com/seu-usuario/gerador-curriculo-multilayout.git](https://github.com/seu-usuario/gerador-curriculo-multilayout.git)
