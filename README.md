# MVP — Ofertas públicas de crédito privado no rito automático da CVM

Análise exploratória das ofertas públicas de debêntures, CRI, CRA e notas comerciais registradas no **rito automático da Resolução CVM 160**, a partir dos dados abertos da Comissão de Valores Mobiliários.

**Autor:** Richard Bryan do Nascimento Eulalio
**Entrega:** MVP — Análise de Dados e Boas Práticas

---

## Perguntas

| | Hipótese |
|---|---|
| **H1** | Entre as ofertas de debêntures, CRI, CRA e notas comerciais, as que usam **bookbuilding** têm valor registrado maior do que as que não usam? |
| **H2** | Nas debêntures encerradas, a **pessoa natural** fica com parcela maior da quantidade distribuída quando o título é **incentivado** (Lei 12.431/2011)? |

A unidade de observação é o requerimento de registro de oferta, identificado por `Numero_Requerimento`.

## Dados

| Item | Descrição |
|---|---|
| Fonte | CVM — [Ofertas Públicas de Distribuição](https://dados.cvm.gov.br/dataset/oferta-distrib) |
| Arquivo | `oferta_resolucao_160.csv`, extraído de `oferta_distribuicao.zip` |
| Geração | Arquivo gerado pela CVM em 19/12/2026, obtido em 20/12/2026 |
| Cobertura | Requerimentos de 04/01/2023 a 17/12/2026 |
| Dimensões | 15.618 linhas e 71 colunas na fonte |
| Recorte | 5.516 linhas e 39 colunas (as quatro classes de crédito) |
| Licença | ODbL — Open Data Commons |

Composição do recorte: debêntures (2.049), CRI (2.014), notas comerciais (841) e CRA (612). Ficam de fora cotas de fundos, ações e demais títulos, por não serem dívida corporativa ou de securitização comparável.

A cópia em `dados/` é o CSV original da CVM, **sem alteração de conteúdo**, compactado sozinho para leitura direta pelo pandas. A base é regravada diariamente pela CVM, então um download novo da fonte trará mais linhas do que esta versão.

## Estrutura

```
.
├── MVP_ofertas_cvm160_revisado.ipynb   notebook com toda a análise
├── dados/
│   ├── oferta_resolucao_160.zip        cópia da fonte usada no trabalho
│   └── meta_oferta_resolucao_160.txt   metadados oficiais dos campos
├── .gitattributes
└── .gitignore
```

## Como reproduzir

O notebook lê a cópia deste repositório pelo endereço *raw* do GitHub. Não é preciso conta, credencial nem download manual: basta abrir e executar todas as células.

```python
URL_DADOS = "https://raw.githubusercontent.com/RichardBryanEulalio/mvp-ofertas-cvm160/main/dados/oferta_resolucao_160.zip"
```

Ambiente da execução registrada no notebook:

| Pacote | Versão |
|---|---|
| Python | 3.11.9 |
| pandas | 2.2.2 |
| numpy | 2.0.2 |
| matplotlib | 3.11.2 |
| seaborn | 0.13.2 |

Não há operação aleatória na análise — nenhuma amostragem, divisão ou embaralhamento —, por isso não há semente a fixar.

## Resultados

**H1 — sustentada em três das quatro classes.** Pela mediana do valor registrado, a oferta com bookbuilding é maior na razão de 2,94 (debêntures), 5,49 (CRI) e 5,03 (CRA). Nas notas comerciais a diferença é pequena (1,39) e desaparece pela média (1,00).

**H2 — sustentada, com efeito modesto.** Há pessoa natural em 42,0% das debêntures incentivadas contra 4,3% das não incentivadas, com participação média de 6,7% contra 0,9%. A diferença se mantém quando se olham apenas as ofertas destinadas a investidor profissional (33,1% contra 4,1%). Ainda assim, a mediana é zero nos dois grupos: mais da metade das ofertas incentivadas não tem nenhuma pessoa natural na distribuição.

**Limites.** Os resultados são descritivos e indicam associação, não causa. A base não traz taxa, prazo nem rating do título. O valor analisado é o registrado na oferta, não o efetivamente captado. A alocação por tipo de investidor é declarada pelo coordenador e apresenta inconsistências em 3% a 4% das ofertas. O campo de incentivo fiscal deixou de ser preenchido na maior parte das debêntures de 2026. O último trimestre da série está incompleto.

## Organização do notebook

| Seção | Conteúdo |
|---|---|
| 1 | Problema, unidade de observação e hipóteses |
| 2 | Proveniência dos dados e dicionário das variáveis |
| 3 | Carga e recorte |
| 4 | Análise exploratória: tipos, qualidade, estatísticas e 5 figuras |
| 5 | Pré-processamento e decisões D1 a D4 |
| 6 | Respostas, limitações e referências |
| 7 | Checklist de entrega |
