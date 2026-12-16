# Wiserael — Finanças Pessoais

App web de finanças pessoais inspirado em interfaces mobile de controle de gastos. Funciona **100% no navegador** (sem servidor/backend), é **responsivo** (mobile e desktop), salva tudo em `localStorage` e permite **compartilhar dados entre dispositivos** via JSON hospedado em uma URL.

---

## ✨ Funcionalidades

### Home
- **Resumo do mês atual**: Tinha / Gastei / Ganhei / Sobrou
- **Contas**: saldo calculado de cada conta (saldo inicial + ganhos pagos − gastos pagos)
- **Recentes**: últimos 5 lançamentos do mês
- **Gráfico de rosca**: distribuição de gastos por categoria no mês
- **FAB `+`**: cria novo lançamento

### Lançamentos
- Tipo **GASTO** ou **GANHO**
- **Categoria** (pré-definidas + criar novas)
- **Conta** (pré-definidas + criar novas)
- **Data** (date picker nativo)
- **Descrição** livre
- **Pago** / **Repete** (checkboxes)
- **Valor** digitado via teclado numérico customizado (formato BRL)
- Editar e excluir lançamentos existentes

### Detalhes do gráfico (`VER DETALHE`)
- Seletor de **mês** (incluindo opção **"Todos os meses"**) e **ano**
- **Gráfico de rosca** por categoria (do mês ou do ano consolidado)
- **Lista de categorias** com valores e percentuais
- **Estatísticas do período**:
  - Gasto total, ganho total, média diária/mensal
  - Maior gasto, categoria top
  - Variação vs. período anterior (mês ant. ou ano ant.)
  - Lançamentos, saldo
- **Top 5 categorias com mais gastos** (com barra proporcional e % do total)
- **Top 5 variações** vs. período anterior (▲/▼, valor absoluto, % ou `novo`)
- **Gráfico de barras anual** (gastos × ganhos mês a mês), com destaque do mês selecionado
- **Estatísticas anuais**: totais, saldo, lançamentos, categoria top, melhor mês

### Contas
- Lista completa com saldo calculado
- Adicionar conta com **nome + saldo inicial**
- Excluir conta (lançamentos ligados permanecem, mas sem conta)

### Configurações
- **Saldo inicial do mês (Tinha)** — editável
- **Sincronização via JSON**:
  - Importar de uma URL (fetch)
  - Auto-sync ao abrir o app (ON/OFF)
  - Exportar JSON atual (download)
  - Importar arquivo JSON local
- **Zona de perigo**: apagar todos os dados

---

## 📱 Responsividade

| Viewport | Layout |
|---|---|
| **Mobile** (`< 900px`) | Coluna única, estilo app, modais em bottom sheet |
| **Desktop** (`≥ 900px`) | Container central `1100px`, home em 2 colunas, modais centralizados |

---

## 🚀 Como usar

### Instalação
Não requer build nem dependências. Basta salvar o arquivo `index.html` e abrir no navegador (ou hospedar em qualquer servidor estático — GitHub Pages, Netlify, Vercel, etc.).

```bash
# opcional: servir localmente
npx serve .
# ou
python3 -m http.server 8000