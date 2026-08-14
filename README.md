# 📄 Conversor de Arquivos

Aplicação web **100% client-side** para manipulação de PDF: visualize, reordene, gire, comprima, marque d'água, numere, extraia texto, exporte para Word e salve o PDF final — tudo direto no navegador, **sem enviar arquivos para nenhum servidor**.

> 🔒 Privacidade por padrão: os documentos nunca saem da máquina do usuário.

---

## ✨ Funcionalidades

| Categoria | Recursos |
|---|---|
| **Importação** | ➕ Múltiplos PDFs por botão, arrastar-e-soltar na janela, botão `+` entre páginas e card tracejado "Adicionar arquivos" |
| **Visualização** | 🖼️ Miniaturas estilo SmallPDF (folha pequena, checkbox solto, etiqueta rosa com nome, numeração), spinner de carregamento e preview ampliado com rotação |
| **Organização** | 🔀 Reordenar por arraste, mover ◀ ▶, girar ↺ ↻ (individual e em lote), excluir ✕ (individual e em lote), seleção individual / "selecionar tudo" |
| **Exportação** | 💾 Salvar PDF mesclado • 🗜️ Comprimir (re-render como imagem, com relatório de redução) • 📄 Exportar Word `.docx` |
| **Ferramentas** | 💧 Marca d'água • 🔢 Numeração de páginas • 📝 Extração de texto `.txt` |
| **Interface** | 🎨 3 temas (Agro, Azul Claro, Noite) • 📏 Zoom das miniaturas (S/M/G) • ⌨️ Atalhos de teclado • ♿ ARIA/semântica |

---

## 🗂️ Estrutura do projeto

```
📁 projeto
 ├── index.html          # Estrutura (somente marcação)
 ├── css
 │    └── styles.css     # Apresentação (temas, layout, componentes)
 └── js
      └── app.js         # Comportamento (módulos lógicos, serviços, renderização)
```

### Módulos do `app.js`

```
CONFIGURAÇÕES → ESTADO → UTILITÁRIOS → SERVIÇOS (CDN/worker/render)
→ RENDERIZAÇÃO (grade/miniaturas) → AÇÕES → EVENTOS → UI → MODAIS
→ PREVIEW → FERRAMENTAS → WORD → BOOTSTRAP
```

---

## 🚀 Como executar

> ⚠️ **Não abra o `index.html` direto pelo `file://`.** A aplicação usa *web worker*, `fetch` e CDNs — execute sempre através de um servidor local.

```bash
# Opção 1 — Python
python -m http.server 8000

# Opção 2 — Node
npx serve -p 8000

# Opção 3 — VS Code
# Extensão "Live Server" → clique direito no index.html → "Open with Live Server"
```

Acesse `http://127.0.0.1:8000` (ou a porta do seu servidor).

> 🌐 Requer conexão com a internet no primeiro carregamento: as bibliotecas são baixadas de CDNs com **fallback automático** (unpkg → jsDelivr → cdnjs).

---

## 🧰 Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| **JavaScript Vanilla** | ES2020+ | Toda a lógica (sem frameworks, sem build) |
| **pdf.js** (`pdfjs-dist`) | 3.11.174 | Renderização das páginas em canvas |
| **pdf-lib** | 1.17.1 | Mesclar, girar, comprimir, marca d'água, numeração |
| **JSZip** | 3.10.1 | Geração do pacote `.docx` (Word) |
| **CSS Custom Properties** | — | Sistema de temas e design tokens |

---

## ⌨️ Atalhos de teclado

| Tecla | Ação |
|---|---|
| `Ctrl + A` | Selecionar todas as páginas |
| `Esc` | Fechar preview / modal |
| `Del` / `Backspace` | Excluir páginas selecionadas |
| Duplo clique na miniatura | Abrir preview ampliado |
| Arrastar card | Reordenar página |

---

## 🎨 Temas

Alternáveis no cabeçalho, sem re-renderizar os PDFs (apenas repintura das miniaturas):

- 🌿 **Agro** (verde)
- 🔵 **Azul Claro**
- 🌙 **Noite** (escuro)

---

## 🔐 Segurança

- ❌ **Sem `eval()` / `new Function()`** no código da aplicação.
- 🧱 `innerHTML` usado **somente** para templates 100% estáticos (sem interpolação de dados externos).
- 🛡️ Todo dado do usuário (nomes de arquivo, textos, contadores) entra no DOM **via `textContent`** — anti-XSS.
- 🧵 Worker do pdf.js via **Blob same-origin** (sem eval no thread principal).
- 🩹 Política defensiva de `try/catch` com logs controlados; erros de render **não são silenciados**.

---

## ⚡ Performance

- Cache central de elementos do DOM (zero queries repetitivas).
- Acesso O(1) aos cards via `grid.children[i]`.
- `DocumentFragment` no rebuild → **1 repaint** por reconstrução da grade.
- Troca de tema/zoom **sem re-renderizar** o PDF (reaproveita o canvas em cache).
- Renderização **cooperativa** (uma página por tick, sem travar a main thread).
- Buffer das miniaturas determinístico (`zoom × devicePixelRatio`, teto 2×) — elimina buffers `1×1`.

---

## 🧪 Compatibilidade

| Navegador | Status |
|---|---|
| Chrome (recente) | ✅ |
| Edge (recente) | ✅ |
| Firefox (recente) | ✅ |

A faixa de diagnóstico sob a toolbar exibe o modo do worker e a contagem de páginas com conteúdo — útil para troubleshooting.

---

## 🗺️ Roadmap (sugestões)

- [ ] Lazy rendering via `IntersectionObserver` para documentos muito grandes
- [ ] Suporte direto a imagens (JPG/PNG → PDF)
- [ ] Dividir PDF por intervalos de páginas
- [ ] Modo offline via Service Worker (cache dos CDNs)
- [ ] i18n (pt-BR / en-US)
- [ ] Testes automatizados (Vitest/Playwright)

---

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch: `git checkout -b feature/minha-melhoria`
3. Commit: `git commit -m "feat: descrição clara"`
4. Push: `git push origin feature/minha-melhoria`
5. Abra um Pull Request

Convenção de commits sugerida: [Conventional Commits](https://www.conventionalcommits.org/).

---

## 📄 Licença

Distribua livremente para uso pessoal e comercial. *(Substitua por MIT/GPL conforme a política do seu repositório.)*

---

Feito com ☕ e JavaScript puro.
