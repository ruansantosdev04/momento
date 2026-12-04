<img width="3600" height="1866" alt="capa (2)" src="https://github.com/user-attachments/assets/82eb96e2-2d9c-4e63-8bc9-4660dfb802eb" />
<img width="2800" height="1704" alt="modelo-de-dados" src="https://github.com/user-attachments/assets/165b14e6-f01c-4dc9-9c97-d36c70c61ed8" />

# Momento (MongoDB) — Descrições

## 1. README (pronto para colar no repositório)

```markdown
# Momento — Exercícios de MongoDB

Respostas comentadas da atividade de MongoDB do professor Gabriel. A base `momento` simula uma empresa com funcionários, departamentos, cargos, escritórios em vários países, produtos e vendas. Os exercícios vão de consultas simples até relatórios executivos completos com o Aggregation Pipeline.

![Capa](./docs/capa.png)

## 🗂️ Modelo de dados

7 coleções com validação de schema estrita, IDs inteiros, valores em `Decimal128` e datas em `ISODate`. Suprimentos (dentro de escritórios) e dependentes (dentro de funcionários) ficam embutidos nos documentos. As outras relações são feitas por referência e resolvidas com `$lookup`.

![Modelo de dados](./docs/modelo-de-dados.png)

## 📚 Conteúdo

| Nível | Tema | Principais recursos |
|-------|------|---------------------|
| 1 | Conhecendo a empresa | `insertOne`, `countDocuments`, `find` com projeção |
| 2 | Análise financeira básica | `$group`, `$avg`, `$sum`, `$lookup` |
| 3 | Recursos humanos | consultas em arrays embutidos, datas, `$year` |
| 4 | Operações e escritórios | `$unwind`, `$map`, `$setUnion`, `$size` |
| 5 | Produtos e vendas | `$lookup` entre vendas e produtos, receita calculada |
| 6 | Operações de atualização | `updateMany` com pipeline, `$push`, `deleteMany` |
| 7 | Agregações avançadas | `$setWindowFields`, rankings, comparação com a média |
| 8 | Desafios e otimização | `$elemMatch`, `$or`, índice de texto |
| 9 | Desafios ninja | `$expr`, 3 formas de escrever a mesma consulta, índice composto |
| 10 | Casos práticos | expansão internacional, crise financeira, auditoria, relatório executivo |

Cada resposta traz a query, o resultado esperado e uma explicação. Os pontos em que o enunciado não bate com a base (campos do modelo antigo, ambiguidades) também são comentados.

## ▶️ Como usar

No `mongosh`, com a base `momento` carregada:

    use momento

Depois é só rodar as queries do arquivo `respostas_momento.md` na ordem. Os níveis 6 e 10 alteram a base, e os resultados dos níveis seguintes já consideram essas mudanças.
```

---

## 2. Descrição para portfólio

**Momento — Consultas e agregações em MongoDB**

Resolvi uma atividade de 10 níveis sobre uma base MongoDB que simula uma empresa (funcionários, departamentos, cargos, escritórios, produtos e vendas). O trabalho cobre o ciclo completo: inserções que respeitam um schema com validação estrita, consultas com filtros em arrays embutidos, atualizações em massa com pipeline e relatórios com o Aggregation Pipeline (`$lookup`, `$group`, `$unwind`, `$map`, `$setWindowFields`). Também comparei formas diferentes de escrever a mesma consulta, criei índices e documentei inconsistências do enunciado, como referências órfãs depois de um `deleteMany`, já que o MongoDB não tem chave estrangeira.

**Stack:** MongoDB · mongosh · Aggregation Pipeline · JSON Schema

---

## 3. Post curto para LinkedIn

Concluí uma atividade bem completa de MongoDB! 🍃

Foram 10 níveis de exercícios em cima de uma base que simula uma empresa: funcionários, departamentos, escritórios em vários países, produtos e vendas.

✅ Inserções respeitando validação de schema
✅ Consultas em arrays e documentos embutidos
✅ Atualizações em massa e remoções com conferência antes
✅ Relatórios com Aggregation Pipeline: $lookup, $group, $unwind, $setWindowFields
✅ Índices e comparação entre formas de escrever a mesma query

O que mais me marcou foi pensar como banco NoSQL: decidir o que fica embutido e o que vira referência, e lembrar que, sem chave estrangeira, quem cuida da integridade é você.

Código no GitHub: github.com/ruansantosdev04/momento

#MongoDB #NoSQL #BancoDeDados #Backend #Estudos

---

## 4. Uma linha (currículo / bio do repositório)

Respostas comentadas de 10 níveis de exercícios em MongoDB: CRUD, validação de schema, Aggregation Pipeline e índices.

---

## 5. Descrição com tom pessoal

Esse repositório tem as minhas respostas da atividade de MongoDB que o professor Gabriel passou. A base se chama `momento` e simula uma empresa inteira: funcionários, departamentos, cargos, escritórios espalhados por vários países, os suprimentos de cada escritório, produtos e as vendas de cada funcionário.

A atividade é dividida em 10 níveis. Começa leve, com coisas como me inserir como funcionário e contar quantas pessoas trabalham em cada departamento. Depois vai apertando: média salarial por departamento, quem foi contratado há mais tempo, custo de suprimentos por escritório, produto mais vendido, ranking de vendedores. Nos últimos níveis aparecem situações mais próximas da vida real, como abrir um escritório no Brasil e contratar uma equipe, cortar custos numa crise financeira, auditar as vendas e montar um relatório executivo com tudo numa consulta só.

O que mais me fez pensar foi que o enunciado nem sempre batia com a base. Algumas respostas prontas usavam campos de um modelo antigo, que o validador rejeitaria. A promoção de um funcionário acabava sendo, na prática, uma redução de salário. E o campo de custo dos suprimentos podia ser lido de dois jeitos. Em vez de ignorar, deixei isso comentado em cada exercício, com as duas leituras quando fazia sentido.

### Tecnologias que usei

- **MongoDB:** o banco de dados NoSQL da atividade. A base tem 7 coleções (`funcionarios`, `departamentos`, `cargos`, `escritorios`, `paises`, `produtos` e `vendas`). Algumas informações ficam embutidas dentro do documento, como os suprimentos de cada escritório e os dependentes de cada funcionário. Outras são ligadas por referência, como `departamento_id`, `cargo_id` e `gerente_id`.

- **mongosh:** o shell onde rodei as consultas. Usei os comandos de CRUD: `insertOne` e `insertMany` para cadastrar, `find` e `countDocuments` para consultar, `updateOne` e `updateMany` para alterar e `deleteMany` para remover. Antes de apagar qualquer coisa, sempre conferi com um `find` usando o mesmo filtro.

- **Validação com JSON Schema:** a base usa validação estrita (`additionalProperties: false`). Qualquer campo fora do schema faz o insert falhar, então tive que montar cada documento exatamente no formato esperado.

- **Tipos BSON:** valores em dinheiro são `Decimal128` (`NumberDecimal("5000.00")`), para não ter erro de arredondamento, e datas são `ISODate`. No aumento de 10%, usei `$round` para manter só 2 casas decimais.

- **Aggregation Pipeline:** a parte principal da atividade. Usei `$match` e `$project` para filtrar e escolher campos, `$group` com `$sum` e `$avg` para totais e médias, `$lookup` para juntar coleções (por exemplo, vendas com produtos para calcular a receita), `$unwind` e `$map` para trabalhar com os arrays embutidos e `$setWindowFields` para rankings e para comparar cada funcionário com a média do seu departamento. No relatório executivo, usei `$lookup` com `pipeline` para juntar coleções que não têm relação entre si numa única consulta.

- **Operadores de consulta:** `$elemMatch`, `$in`, `$or`, `$gte`/`$lt` com datas e `$expr` para comparar campos do próprio documento. Em um dos desafios, escrevi a mesma consulta de 3 jeitos diferentes.

- **Índices:** criei um índice de texto em `produtos.nome` (com idioma português) para a busca por "Uniforme" e um índice composto em `departamento_id` + `salario` para otimizar consultas por faixa salarial.

Uma coisa que aprendi na prática: o MongoDB não tem chave estrangeira. Quando removi os funcionários contratados antes de 1990, 20 pessoas ficaram com o `gerente_id` apontando para alguém que não existe mais. Escrevi uma consulta com `$lookup` só para encontrar esses casos.
