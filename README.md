# ABEC Meeting Open Database

<p align="left">
  <a href="https://doi.org/10.5281/zenodo.23595236"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23595236.svg" alt="Zenodo DOI"></a> <a href="#resumo-técnico"><img src="https://img.shields.io/badge/Status-Em%20curadoria-orange" alt="Status"></a> <img src="https://img.shields.io/badge/Registros-259-blue" alt="Registros"> <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-CC_BY--NC--SA_4.0-lightgrey" alt="CC BY-NC-SA 4.0"></a>
</p>

Base de dados com os 259 trabalhos e resumos publicados nos anais do ABEC Meeting (2013–2025), evento anual da Associação Brasileira de Editores Científicos (ABEC Brasil).

---

## Resumo Técnico

| Atributo | Valor |
| :--- | :--- |
| **Fonte primária** | Portal de eventos da ABEC Brasil (https://abecbrasil.org.br/eventos) |
| **Cobertura** | `2013–2025` — `13/13` edições/anos |
| **Registros** | `259` artigos (`99.2%` com PDF/arquivo, `100.0%` com resumo) |
| **Status** | 🟠 **Em curadoria** (`58` registros sem autor; CI: OK) |
| **Completude** | Autores `77.6%` · Resumos `100.0%` · Keywords `76.4%` · PDF `99.2%` |
| **Paridade de formatos** | 100% sincronizado (JSON, CSV e SQLite + FTS5) |
| **Preservação** | Hash SHA-256 em [`provenance.json`](provenance.json) · Zenodo: [`10.5281/zenodo.23595236`](https://doi.org/10.5281/zenodo.23595236) |

---

## Cobertura por Ano / Edição

- **Edições / anos catalogados:** `13/13` (`100.0%`)  
- **Lacunas identificadas:** Nenhuma lacuna no período.

`🟢 Presente` · `🔴 Lacuna na fonte` · `⚪ Ano sem edição`

```text
2013–2019 | 🟢 2013(22) 🟢 2014(10) 🟢 2015(13) 🟢 2016(13) 🟢 2017(16) 🟢 2018(19) 🟢 2019(23)
2020–2025 | 🟢 2020(11) 🟢 2021(20) 🟢 2022(21) 🟢 2023(21) 🟢 2024(29) 🟢 2025(41)
```

---

## Estrutura dos Dados

Arquivos prontos para uso em `data/`:
- `data/abec_articles.json` — Matriz completa conforme [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json).
- `data/abec_articles.csv` — Tabela UTF-8 com BOM (compatível com Excel, R e pandas).
- `data/abec_articles.sqlite` — Banco SQLite3 com tabela `articles` e índice full-text `articles_fts`.

**Campos principais:** `id`, `doi`, `title`, `authors`, `year`, `abstract`, `keywords`, `url`, `pdf_url`, além de `alternative_titles`, `affiliations`, `issue`, `issue_id`, `section`, `pages`, `references`, `data_sources`, `tools`.

---

## Uso Rápido

```python
import pandas as pd
df = pd.read_json("data/abec_articles.json")
print(len(df), df["year"].min(), df["year"].max())
```

```bash
sqlite3 data/abec_articles.sqlite "SELECT year, COUNT(*) FROM articles GROUP BY year ORDER BY year;"
```

---

## Notas e Limitações

- Base marcada em curadoria (`IN_CURATION`): `58` registros das edições de `2013–2016` (`2013: 22`, `2014: 10`, `2015: 13`, `2016: 13`) vieram sem autoria preenchida nas páginas OJS originais (`authors: []`) e estão em revisão documental.
- Contém 257 links diretos de PDF (`99,2%`) e 259 DOIs registrados no acervo.
- Valores ausentes na origem permanecem vazios/`null` até conferência documental.

---

## Citação e Licença

```bibtex
@misc{abec_open_database_2026,
  author       = {BRAN Org},
  title        = {ABEC Meeting Open Database},
  year         = {2026},
  publisher    = {BRAN Org},
  doi          = {10.5281/zenodo.23595236},
  url          = {https://doi.org/10.5281/zenodo.23595236}
}
```

**ABNT:** BRAN ORG. **ABEC Meeting Open Database**. 2026. DOI: 10.5281/zenodo.23595236. Disponível em: `<https://doi.org/10.5281/zenodo.23595236>`.

Dados sob [CC BY-NC-SA 4.0](LICENSE) (uso acadêmico e científico com atribuição); scripts em `scripts/` sob GPL-3.0.
