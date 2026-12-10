# lakehouse-dragonball
Projeto final 01 de pleno: lakehouse no Databricks com a Dragon Ball API.
Decisões para anotar no README:

A fatia é race, porque é o filtro natural da API e não tem paginação.
Como a resposta com filtro não traz o total, a conferência usa o totalItems da lista completa.
A pasta inclui ingestion_date, e reexecutar no mesmo dia sobrescreve o arquivo, então não gera duplicata.

Decisões para anotar no README:

Tudo como STRING na Bronze: a Bronze guarda o dado como chegou. Isso importa principalmente para o ki, que vem em formatos misturados.
Uma tabela só, com a coluna _race_slice: a carga substitui apenas a raça do parâmetro, o que torna a Bronze idempotente.
Lê a ingestão mais recente da raça: o histórico fica guardado na landing.


Decisões da Silver
Grão: uma linha por personagem.
Chave: character_id, o id da API convertido para inteiro.
Versão: a API não tem campo de "última atualização". Por isso a Silver guarda um hash (sha2) do conteúdo que veio da API, e o MERGE só atualiza uma linha quando esse hash muda. Assim o segundo MERGE altera 0 linhas.
Tipos convertidos:
id vira INT.
ki e maxKi viram DOUBLE. Os valores chegam a 10²⁷ (octillion), mais do que um BIGINT comporta.
A conversão trata os vários formatos que a API usa: "60.000.000", "90 Septillion", "40 septillion", "37.4 septllion" (com erro de digitação), espaços sobrando.
O texto original fica guardado em ki_text e max_ki_text, para dar para rastrear.
Escopo:
Só personagens. Planetas e transformações ficam fora.
Se o mesmo id aparecer mais de uma vez na Bronze, fica a ingestão mais recente.
Personagens com deletedAt preenchido (excluídos na API) não entram. Se já estiverem na Silver, o MERGE remove.
O notebook imprime a contagem de cada etapa.
Não é parametrizada: a Silver processa a Bronze inteira, todas as raças.