# <img src="https://dragonball-api.com/characters/goku_normal.webp" alt="Goku" height="56"> Lakehouse Dragon Ball

Projeto final 01 de pleno: um lakehouse no Databricks (Free Edition), da API até a Gold, com dados da [Dragon Ball API](https://dragonball-api.com/api-docs#/).

## A API e a pergunta

**API:** Dragon Ball API, endpoint `/api/characters`. É pública e não usa chave. São 58 personagens, com nome, raça, afiliação, ki base, ki máximo, descrição e imagem.

**Pergunta de negócio:** *quem concentra mais poder no universo Dragon Ball?* Ela tem dois recortes, e cada um virou uma tabela Gold:
- **Por raça:** qual raça é a mais poderosa, e quem é o mais forte de cada uma? (`gold.poder_por_raca`)
- **Por afiliação:** qual grupo concentra mais poder? (`gold.poder_por_afiliacao`)

## Desenho das camadas

```mermaid
flowchart LR
    API["Dragon Ball API<br/>/api/characters?race=X"]
    L["Landing (volume)<br/>JSON bruto por raça e data"]
    B["Bronze<br/>bronze.characters<br/>tudo STRING"]
    S["Silver<br/>silver.characters<br/>contrato + DQ + MERGE"]
    G1["Gold<br/>gold.poder_por_raca"]
    G2["Gold<br/>gold.poder_por_afiliacao"]
    API -->|01_landing| L -->|02_bronze| B -->|03_silver| S -->|04_gold| G1
    S -->|04_gold| G2
```

| Camada | Onde | O que guarda | Conferência |
|---|---|---|---|
| Landing | `/Volumes/dragonball/bronze/landing/characters/race=<raca>/ingestion_date=<data>/characters.json` | JSON exatamente como veio da API | ids recebidos = ids da raça na lista completa da API = linhas no arquivo |
| Bronze | `dragonball.bronze.characters` | Campos da API como texto, mais colunas de controle (`_race_slice`, `_ingestion_date`, `_source_file`, `_loaded_at`) | linhas na Bronze = linhas na landing (por raça) |
| Silver | `dragonball.silver.characters` | Um personagem por linha, tipado, com marcações de qualidade | linhas na Silver = Bronze deduplicada, sem os excluídos |
| Gold | `dragonball.gold.poder_por_raca`, `dragonball.gold.poder_por_afiliacao` | Métricas de poder por raça e por afiliação | somas da Gold = Silver (personagens, personagens com ki conhecido e soma do `max_ki`) |

Unity Catalog: catálogo `dragonball`, schemas `bronze`, `silver` e `gold`, e volume `dragonball.bronze.landing`, criados pelo notebook `00_setup`.

## Decisões

### Fatia: `race`
A fatia é a raça, porque é o filtro natural da API e não tem paginação. O parâmetro `race` define a pasta da landing, o arquivo e o pedaço da Bronze que é substituído. Ninguém escolhe caminho à mão.

Com filtro, a API devolve uma lista simples, sem `meta`, ou seja, sem o total. Por isso a conferência da landing busca a lista completa paginada, que traz `meta.totalItems`, e compara os ids da raça.

### Landing
- O JSON é gravado como veio, sem transformação.
- A pasta inclui `ingestion_date`. Reexecutar no mesmo dia sobrescreve o arquivo, então não gera duplicata. Dias diferentes ficam como histórico.

### Bronze
- **Tudo STRING:** a Bronze guarda o dado como chegou. Isso importa principalmente para o ki, que vem em formatos misturados.
- **Uma tabela só, com `_race_slice`:** a carga usa `replaceWhere _race_slice = <raca>` e substitui só a raça do parâmetro. Isso torna a Bronze idempotente sem mexer nas outras raças.
- Lê a ingestão mais recente da raça. O histórico fica na landing.

### Silver
| Decisão | Escolha |
|---|---|
| **Grão** | Uma linha por personagem |
| **Chave** | `character_id`, o id da API convertido para `INT` |
| **Versão** | A API não tem campo de "última atualização". A Silver guarda `record_hash`, um `sha2` do conteúdo que veio da API, e o `MERGE` só atualiza uma linha quando esse hash muda. |
| **Escopo** | Só personagens (planetas e transformações ficam fora). Se o mesmo id aparecer mais de uma vez, fica a ingestão mais recente. Personagens com `deletedAt` preenchido não entram e, se já estiverem na Silver, o `MERGE` remove. |

**Tipos:** `ki` e `max_ki` viram `DOUBLE`. Os valores chegam a 10²⁷ (octillion), mais do que um `BIGINT` comporta. O conversor `parse_ki`:
- trata os formatos da API: `"60.000.000"`, `"160,000,000"`, `"90 Septillion"`, `"40 septillion"`, `"37.4 septllion"` (com erro de digitação) e espaços sobrando;
- usa a escala curta e reconhece a palavra pelo prefixo (`sept` → 10²⁴), por isso tolera erros de digitação;
- trata ponto e vírgula como separador de milhar quando não há palavra de escala.

O texto original fica em `ki_text` e `max_ki_text`, para dar para rastrear.

**MERGE:**
```sql
WHEN MATCHED AND s.is_deleted                  THEN DELETE
WHEN MATCHED AND t.record_hash <> s.record_hash THEN UPDATE ...
WHEN NOT MATCHED AND NOT s.is_deleted          THEN INSERT ...
```

**Idempotência:** a primeira execução insere 58 linhas. A segunda, com os mesmos dados, altera **0 linhas** (0 inseridas, 0 atualizadas, 0 removidas). O notebook mostra isso no `DESCRIBE HISTORY` da tabela. Veja também [Custo: só processa o que mudou](#custo-só-processa-o-que-mudou).

### Data quality

As regras saíram da análise dos 58 personagens:

| Regra | O que verifica | Linhas violadas | Tratamento | Por quê |
|---|---|---|---|---|
| R1 | `character_id` sem nulo e sem repetição | 0 | **Falha o Job** | Sem chave válida, o `MERGE` não é confiável |
| R2 | `ki` e `maxKi` convertidos para número | 11 | **Marca** `dq_ki_nao_numerico` | "unknown" é informação válida da fonte (10 Kaios/Kaio-shins/Kibito). "969 Googolplex" (Grand Priest) não cabe em `DOUBLE` |
| R3 | `ki` ≤ `max_ki` | 0 | **Marca** `dq_ki_acima_do_max` | Protege os rankings da Gold e pega erro do conversor de escala |
| R4 | URL da imagem sem espaço e com `https` | 5 | **Marca** `dq_image_url_invalida` | A URL está quebrada, mas não é usada nas análises |

**Dados estranhos que não são erro** (mantidos de propósito):
- `ki = 0` em Bulma, Chi-Chi, Launch e Babidi: são personagens que não lutam.
- `race = "Unknown"` no Zeno: veja abaixo.
- `"Marcarita "` e `"Grand Priest "` vinham com espaço no fim do nome, e o `trim` corrige.

### Gold
- As duas tabelas são recriadas com `CREATE OR REPLACE`, e têm `COMMENT` na tabela e em todas as colunas.
- **Só rodam quando a Silver muda.** Se o MERGE alterou 0 linhas, o Job pula a Gold (veja a seção abaixo).
- Colunas: `qtd_personagens`, `qtd_com_ki_conhecido`, `max_ki_maior`, `max_ki_medio`, `soma_max_ki`, `personagem_mais_forte` e `ordem_grandeza_max_ki` (log10 do maior ki).
- Os personagens marcados em R2 entram na contagem, mas ficam fora das métricas de poder.
- **Conferência contra a Silver:**
  - a soma de `qtd_personagens` dá 58;
  - a soma de `qtd_com_ki_conhecido` dá 47;
  - a soma de `soma_max_ki` bate com a soma de `max_ki` na Silver. A comparação usa tolerância relativa de 1e-9, porque somar `DOUBLE` em outra ordem muda o arredondamento.

## O caso Zeno: a raça "Unknown"

Na análise da Silver apareceu uma raça chamada **"Unknown"**. Parecia dado faltando. A investigação na API mostrou outra coisa:

- é **um personagem só: Zeno (id 35)**, o "Rei de Tudo", com ki de **500 Septillion**;
- "Unknown" é um **valor oficial do enum de raças** da API (está no Swagger). Ou seja, é informação da fonte, não dado ausente.

**Decisão: manter.** Trocar para "God" seria inventar dado e quebraria a rastreabilidade entre Silver e Bronze. É o mesmo caso da profundidade negativa nos dados de terremoto: um dado estranho que não é erro.

E é aqui que a decisão faz diferença: **na Gold, a raça mais poderosa é justamente a "Unknown"**, por causa do Zeno (≈ 10^26,7). Se a Silver tivesse "corrigido" a raça dele, a resposta à pergunta de negócio estaria errada.

## ⭐ Custo: só processa o que mudou

O professor levantou em sala: se a fonte tiver 1.000 registros e só 1 mudar, o pipeline não pode reprocessar e regravar tudo por causa dessa 1 mudança. Neste projeto, cada camada faz o mínimo que a fonte permite:

| Camada | O que acontece quando 1 personagem muda em 1.000 | Por quê |
|---|---|---|
| Landing | Baixa a raça inteira | A API não tem campo de "última atualização" nem filtro do tipo "o que mudou desde X". Sem isso, a única forma de saber o que mudou é olhar tudo |
| Bronze | Regrava só a raça (`replaceWhere`) | A Bronze é a foto do que veio da fonte. As outras raças não são tocadas |
| **Silver** | **Grava 1 linha** | O `MERGE` compara o `record_hash` e só atualiza quando o conteúdo mudou. As outras 999 linhas não são reescritas |
| **Gold** | **Recalcula só se a Silver mudou** | Se o MERGE alterou 0 linhas, a Gold daria o mesmo resultado, então o Job pula a task |

**Como a Gold é pulada:**
1. A Silver mede quantas linhas o MERGE mexeu (`num_affected_rows`: inseridas + atualizadas + removidas).
2. Ela publica esse resultado como *task value*: `atualizar_gold = 1` se alguma linha mudou ou se as tabelas Gold ainda não existem, e `0` caso contrário.
3. No Job, uma `condition_task` (`silver_mudou`) lê `{{tasks.silver.values.atualizar_gold}}`. A task `gold` depende do resultado `true` dessa condição.
4. Com `0`, a Gold aparece como **pulada (excluded)** no grafo do run, e o run termina com **sucesso**.

```yaml
- task_key: silver_mudou
  depends_on: [{ task_key: silver }]
  condition_task:
    op: EQUAL_TO
    left: "{{tasks.silver.values.atualizar_gold}}"
    right: "1"

- task_key: gold
  depends_on: [{ task_key: silver_mudou, outcome: "true" }]
```

O teste "ou as tabelas Gold não existem" cobre a primeira execução e o caso de alguém apagar a Gold sem a Silver mudar. Sem ele, a Gold nunca seria recriada.

**Prova:** o Job foi rodado de novo, baixando tudo da API com uma nova data de ingestão:
- o MERGE alterou **0 linhas**, porque a data de ingestão não entra no hash, e só a mudança de conteúdo conta;
- a Gold foi **pulada**, e o run terminou verde.

## Job (Databricks Asset Bundle)

Definido em [resources/lakehouse_dragonball.job.yml](resources/lakehouse_dragonball.job.yml) e roda em Serverless.

```mermaid
flowchart LR
    setup["setup<br/>00_setup.ipynb"]

    subgraph landing["landing · for each raça (3 em paralelo)"]
        landing_race["landing_race<br/>01_landing.ipynb"]
    end

    subgraph bronze["bronze · for each raça (1 por vez)"]
        bronze_race["bronze_race<br/>02_bronze.ipynb"]
    end

    silver["silver<br/>03_silver.ipynb"]
    silver_mudou{"silver_mudou<br/>atualizar_gold == 1 ?"}
    gold["gold<br/>04_gold.ipynb"]
    fim(["Gold pulada<br/>run termina com sucesso"])

    setup --> landing_race --> bronze_race --> silver --> silver_mudou
    silver_mudou -- True --> gold
    silver_mudou -. False .-> fim
```

Todas as tasks rodam em **Serverless**. O caminho `False` é o que acontece quando a API não trouxe nada novo: o MERGE altera 0 linhas e a Gold não é recalculada.

- **Parâmetro do Job:** `races`, a lista JSON das 13 raças.
- **Parâmetro da task:** `race`. O `for_each_task` passa cada item da lista (`{{input}}`) para os notebooks de landing e bronze.
- **`depends_on`** entre todas as camadas.
- A `condition_task` `silver_mudou` só deixa a Gold rodar se a Silver mudou (veja [Custo](#custo-só-processa-o-que-mudou)).
- A landing roda 3 raças em paralelo, porque cada uma grava numa pasta própria.
- A bronze roda uma raça por vez, porque todas gravam na mesma tabela Delta e escritas em paralelo podem conflitar.
- A task `setup` cria catálogo, schemas e volume com `IF NOT EXISTS`. Assim o Job roda num workspace vazio e também pode ser reexecutado.

### Como rodar do zero (máquina nova)

1. Instalar o Databricks CLI e reabrir o VS Code:
   ```
   winget install Databricks.DatabricksCLI
   ```
2. (Opcional) Instalar a extensão **Databricks** do VS Code. Ela é sugerida pelo `.vscode/extensions.json`.
3. Fazer login no workspace (abre o navegador):
   ```
   databricks auth login --host https://dbc-298947d4-4a36.cloud.databricks.com
   ```
   Em outro workspace, troque o `host` no [databricks.yml](databricks.yml) e no comando acima.
4. Validar, publicar e rodar:
   ```
   databricks bundle validate
   databricks bundle deploy
   databricks bundle run lakehouse_dragonball
   ```

No target `dev` (modo development), os arquivos vão para `/Workspace/Users/<usuario>/.bundle/lakehouse_dragonball/dev`. O Job aparece como `[dev <usuario>] lakehouse_dragonball`.

## Estrutura do repositório

```
├── databricks.yml                         # bundle, target dev e include de resources/
├── resources/lakehouse_dragonball.job.yml # Job: setup -> landing -> bronze -> silver -> silver_mudou? -> gold
└── src/
    ├── 00_setup.ipynb                     # catálogo, schemas e volume
    ├── 01_landing.ipynb                   # API -> landing (por raça)
    ├── 02_bronze.ipynb                    # landing -> bronze (por raça)
    ├── 03_silver.ipynb                    # bronze -> silver (DQ + MERGE + sinal para a Gold)
    ├── 04_gold.ipynb                      # silver -> gold
    └── 99_carga_todas_racas.ipynb         # utilitário de desenvolvimento (fora do Job)
```

## Chave de API

A Dragon Ball API é pública e não usa chave, então não há segredo no código nem no histórico do Git. Se uma API com chave fosse usada, a chave ficaria num secret scope do Databricks e seria lida com `dbutils.secrets.get`, sem aparecer em notebook nem em arquivo do repositório.

## Dificuldades

- **A resposta da API muda com filtro:** com `?race=` vem uma lista sem `meta`. A conferência passou a usar a lista completa.
- **Ki em formatos inconsistentes:** escrevi um conversor tolerante e guardei o texto original.
- **Execução do zero pelo Job:** a primeira execução precisava que catálogo e schemas já existissem. Resolvi incluindo a task `setup`, e as escritas da Bronze passaram a rodar uma raça por vez.
