# Momento: respostas dos exercícios (MongoDB, modelo atual)

Todas as queries seguem o **modelo atual** descrito no `MODELO.md`:

- Os IDs são inteiros (`departamento_id: 6`). Não existe `ObjectId`. Países usam código de texto (`"US"`).
- O funcionário tem `primeiro_nome` + `sobrenome`, `cargo_id`, `departamento_id` e `gerente_id`. Ele **não tem** campo de escritório.
- Dinheiro é Decimal128: use `NumberDecimal("5000.00")`. Datas são BSON Date: use `ISODate("2023-06-01")`.
- Nas vendas não existe preço. A receita é estimada como `quantidade × produtos.preco_unitario` (via `$lookup`).
- A validação é **estrita** (`additionalProperties: false`). Campos que não estão no schema, como `data_nascimento`, `cargo` ou `escritorio`, fazem o insert falhar.

IDs úteis: Tecnologia = `6`, Vendas = `8`. Cargos CEO = `4`, CFO = `7`, CMO = `10`, Web Developer = `9`. Escritório Wayne Offices = `1400`.

> **Sobre os resultados:** os números abaixo foram calculados a partir dos JSONs da base, simulando os exercícios **em sequência**. O nível 1 insere você (aparece aqui como "Ana Silva", `_id: 217`). O nível 6 altera a base, e os níveis 7 a 9 refletem esse estado. O nível 10 parte do estado após 10.1–10.3. Se você fizer escolhas diferentes (por exemplo, quais 2 funcionários transferir em 6.2), alguns números mudam. As queries não foram executadas num servidor MongoDB, então rode cada uma e confira.

```javascript
use momento
```

---

## Nível 1: Conhecendo a Empresa

### 1.1 Inserir você no departamento de Tecnologia

A resposta do enunciado usa o modelo antigo e **seria rejeitada pelo validador**. Ela não informa `_id`, `email`, `senha`, `telefone`, `cargo_id`, `gerente_id` nem `dependentes`, e tem campos proibidos (`nome`, `data_nascimento`, `departamento`, `cargo`, `escritorio`). A versão correta é:

```javascript
db.funcionarios.insertOne({
  _id: 217,                                   // maior _id existente é 216
  primeiro_nome: "Ana",                       // troque pelos seus dados
  sobrenome: "Silva",
  email: "ana.silva@momento.org",             // índice único
  senha: "Kryptonita!Verde2026",
  telefone: "11.91234.5678",
  data_contratacao: ISODate("2026-11-30"),
  cargo_id: 9,                                // Web Developer
  salario: NumberDecimal("5000.00"),
  gerente_id: 103,                            // Alexander Hunold (gerente de Tecnologia)
  departamento_id: 6,                         // Tecnologia
  dependentes: []
})
```

No mongosh, números inteiros como `217` são gravados como `int`, que é o que o schema exige.

### 1.2 Total de funcionários
```javascript
db.funcionarios.countDocuments({})
```
**50** (49 originais + você).

### 1.3 Funcionários de Tecnologia
```javascript
db.funcionarios.countDocuments({ departamento_id: 6 })
```
**9** (8 + você).

### 1.4 Departamentos
```javascript
db.departamentos.find({}, { _id: 0, nome: 1 })
db.departamentos.countDocuments({})
```
**13**: Administração, Marketing, Suprimentos, Recursos Humanos, Transportes, Tecnologia, Relações Públicas, Vendas, Executivo, Finanças, Contabilidade, Biotecnologia e Tecnologias Avançadas.

### 1.5 Escritórios e países
```javascript
db.escritorios.countDocuments({})

db.escritorios.aggregate([
  { $group: { _id: "$pais_id", escritorios: { $sum: 1 } } },
  { $lookup: { from: "paises", localField: "_id", foreignField: "_id", as: "pais" } },
  { $project: { _id: 0, pais: { $first: "$pais.nome" }, escritorios: 1 } },
  { $sort: { escritorios: -1 } }
])
```
**9 escritórios em 5 países:** Estados Unidos (3), Reino Unido (3), Canadá (1), Wakanda (1) e Alemanha (1).

---

## Nível 2: Análise Financeira Básica

### 2.1 Funcionários de Vendas
```javascript
db.funcionarios.countDocuments({ departamento_id: 8 })
```
**5**

### 2.2 Custo total de salários de Vendas
```javascript
db.funcionarios.aggregate([
  { $match: { departamento_id: 8 } },
  { $group: { _id: null, total: { $sum: "$salario" } } }
])
```
**$51.500,00**

### 2.3 Média salarial sem CEO, CMO e CFO
```javascript
// Descobrindo os IDs: db.cargos.find({ nome: { $in: ["CEO", "CMO", "CFO"] } })  → 4, 10, 7
db.funcionarios.aggregate([
  { $match: { cargo_id: { $nin: [4, 7, 10] } } },
  { $group: { _id: null, media: { $avg: "$salario" }, n: { $sum: 1 } } },
  { $project: { _id: 0, n: 1, media: { $round: ["$media", 2] } } }
])
```
**$9.262,34** (47 funcionários).

Versão sem IDs fixos, usando `$lookup`:
```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "cargos", localField: "cargo_id", foreignField: "_id", as: "cargo" } },
  { $match: { "cargo.nome": { $nin: ["CEO", "CMO", "CFO"] } } },
  { $group: { _id: null, media: { $avg: "$salario" } } }
])
```

### 2.4 Média salarial de Tecnologia
```javascript
db.funcionarios.aggregate([
  { $match: { departamento_id: 6 } },
  { $group: { _id: null, media: { $avg: "$salario" } } },
  { $project: { _id: 0, media: { $round: ["$media", 2] } } }
])
```
**$6.588,89** com você incluído ($6.787,50 sem você).

### 2.5 Departamento com maior média salarial
```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$departamento_id", media: { $avg: "$salario" } } },
  { $sort: { media: -1 } },
  { $limit: 1 },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "d" } },
  { $project: { _id: 0, departamento: { $first: "$d.nome" }, media: { $round: ["$media", 2] } } }
])
```
**Tecnologias Avançadas: $21.657,50**

### 2.6 Departamento com menos funcionários
```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$departamento_id", qtd: { $sum: 1 } } },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "d" } },
  { $project: { _id: 0, departamento: { $first: "$d.nome" }, qtd: 1 } },
  { $sort: { qtd: 1 } }
])
```
**Empate com 1 funcionário:** Administração, Recursos Humanos e Contabilidade. Com `$limit: 1` você veria apenas um deles, então vale mostrar o empate.

---

## Nível 3: Recursos Humanos

### 3.1 Funcionários com cônjuge
```javascript
db.funcionarios.countDocuments({ "dependentes.relacionamento": "Cônjuge" })
```
**4**

### 3.2 Funcionários com filhos
```javascript
db.funcionarios.countDocuments({ "dependentes.relacionamento": "Filha(o)" })
```
**30**. Existe ainda um terceiro tipo, `"Father"` (dependente da Zatanna Zatara), que não conta como filho.

### 3.3 Contratado há mais tempo
```javascript
db.funcionarios.find({}, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: 1 }).limit(1)
```
**Madeleine Prior**, em 17/06/1987.

### 3.4 Contratado há menos tempo
```javascript
db.funcionarios.find({}, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: -1 }).limit(1)
```
**Você** (30/11/2026). Sem o seu registro, o resultado empata em 08/11/2024 entre Samus Aran e Dick Grayson.

### 3.5 Top 5 com mais tempo de casa
```javascript
db.funcionarios.find({}, { _id: 0, primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: 1 }).limit(5)
```
1. Madeleine Prior (17/06/1987)
2. Jennifer Whalen (17/09/1987)
3. Neena Kochhar (21/09/1989)
4. Alexander Hunold (03/01/1990)
5. Bruce Ernst (21/05/1991)

### 3.6 Contratados entre 1990 e 1999
```javascript
db.funcionarios.countDocuments({
  data_contratacao: { $gte: ISODate("1990-01-01"), $lt: ISODate("2000-01-01") }
})
```
**37**

### 3.7 Média salarial por ano de contratação
```javascript
db.funcionarios.aggregate([
  { $group: { _id: { $year: "$data_contratacao" }, media: { $avg: "$salario" }, contratados: { $sum: 1 } } },
  { $project: { _id: 0, ano: "$_id", contratados: 1, media: { $round: ["$media", 2] } } },
  { $sort: { ano: 1 } }
])
```
| Ano | Contratados | Média |
|---|---|---|
| 1987 | 2 | 14.200,00 |
| 1989 | 1 | 17.000,00 |
| 1990 | 1 | 9.000,00 |
| 1991 | 1 | 6.000,00 |
| 1993 | 1 | 17.000,00 |
| 1994 | 8 | 12.847,50 |
| 1995 | 2 | 5.500,00 |
| 1996 | 4 | 9.750,00 |
| 1997 | 10 | 6.450,00 |
| 1998 | 6 | 5.816,67 |
| 1999 | 4 | 5.150,00 |
| 2000 | 1 | 19.650,00 |
| 2024 | 8 | 13.687,50 |
| 2026 | 1 | 5.000,00 (você) |

As primeiras contratações (diretoria) e a leva de 2024 (cientistas) puxam a média para cima. Os anos 1995–1999 concentram cargos operacionais com salários menores.

---

## Nível 4: Operações e Escritórios

> **Atenção:** o MODELO.md avisa que o significado de `suprimentos.custo` **não é especificado** (pode ser preço unitário ou custo total do lote). Os exercícios 4.3 e 4.4 tratam esse campo como **preço unitário**, e as respostas abaixo seguem essa leitura: custo total = Σ (quantidade × custo). Se o professor considerar `custo` como total do lote, troque `{ $multiply: ["$suprimentos.quantidade", "$suprimentos.custo"] }` por `"$suprimentos.custo"`. Os resultados dessa outra leitura aparecem entre parênteses.

### 4.1 Custo total de suprimentos por escritório
```javascript
db.escritorios.aggregate([
  { $project: {
      _id: 0, nome: 1,
      custo_total: { $sum: { $map: { input: "$suprimentos", as: "s",
                      in: { $multiply: ["$$s.quantidade", "$$s.custo"] } } } }
  } },
  { $sort: { custo_total: -1 } }
])
```
| Escritório | Σ qtd × custo | (Σ custo) |
|---|---|---|
| Baxter Building | 20.839.750,00 | (403.752,85) |
| Umbrella Corp | 6.155.000,00 | (405.000,00) |
| Shuri's Palace | 5.147.785,00 | (5.505,70) |
| Sala Winter | 4.443.121,00 | (5.050,07) |
| Wayne Offices | 4.164.500,00 | (148.000,00) |
| House of Mystery | 140.000,00 | (4.000,00) |
| Arkham Base | 100.000,00 | (2.000,00) |
| Stark Tower | 0 | (sem suprimentos) |
| Archies Mad House | 0 | (sem suprimentos) |

### 4.2 Escritório com mais tipos diferentes de suprimentos
```javascript
db.escritorios.aggregate([
  { $project: { _id: 0, nome: 1,
      tipos: { $size: { $setUnion: ["$suprimentos.nome", []] } },   // nomes distintos
      itens: { $size: "$suprimentos" } } },
  { $sort: { tipos: -1, itens: -1 } }
])
```
**Empate com 4 tipos distintos:** Umbrella Corp, Wayne Offices, Shuri's Palace e Baxter Building. No desempate pelo número de registros, a **Umbrella Corp** fica à frente, com 10 itens. Os nomes se repetem porque o SQL tem lançamentos duplicados.

### 4.3 Suprimento mais caro
```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $sort: { "suprimentos.custo": -1 } },
  { $limit: 1 },
  { $project: { _id: 0, escritorio: "$nome", item: "$suprimentos.nome", custo: "$suprimentos.custo" } }
])
```
**Computers, a $200.000,00.** Esse valor aparece em 4 registros: 2 na Umbrella Corp e 2 no Baxter Building. Um valor desses para um computador reforça que `custo` provavelmente é o total do lote. Nessa leitura, o mais caro por unidade seria Computers da Umbrella (200.000 / 15 ≈ $13.333,33).

### 4.4 Valor total do inventário
```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: { _id: null, total: { $sum: { $multiply: ["$suprimentos.quantidade", "$suprimentos.custo"] } } } }
])
```
**$40.990.156,00** (ou $973.308,62 somando apenas `custo`).

---

## Nível 5: Produtos e Vendas

### 5.1 Produtos vendidos (únicos)
```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id" } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "p" } },
  { $project: { _id: 0, produto: { $first: "$p.nome" } } }
])
// ou: db.produtos.find({ _id: { $in: db.vendas.distinct("produto_id") } }, { nome: 1 })
```
**11 produtos:** Uniforme do Superman, Fake Batarang, Lança-Teias, Capacete do Homem-Formiga, Nulificador Total, Laço da Verdade, Sabre de Luz (Mace Windu), Sentinelas do Bolivar Trask, Uniforme de Moléculas Instáveis, Laço da Honestidade e Batarangs Oficiais. Nunca vendidos: *Iron-man MK 5 Helmet* e *R do Robin*.

### 5.2 e 5.3 Mais e menos vendido
```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", qtd: { $sum: "$quantidade" } } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "p" } },
  { $project: { _id: 0, produto: { $first: "$p.nome" }, qtd: 1 } },
  { $sort: { qtd: -1 } }        // 5.3: { qtd: 1 }
])
```
- **Mais vendido:** Uniforme do Superman (177 unidades).
- **Menos vendido:** Batarangs Oficiais (3 unidades). Se contar o catálogo inteiro, Iron-man MK 5 Helmet e R do Robin têm 0 vendas.

### 5.4 Produto com maior receita
```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$p.nome", receita: { $sum: { $multiply: ["$quantidade", "$p.preco_unitario"] } } } },
  { $sort: { receita: -1 } },
  { $limit: 1 }
])
```
**Uniforme do Superman: $53.123,01.** Em seguida vêm Nulificador Total ($27.006,84) e Capacete do Homem-Formiga ($24.300,36).

### 5.5 Produto mais caro do catálogo
```javascript
db.produtos.find().sort({ preco_unitario: -1 }).limit(1)
```
**Sabre de Luz (Mace Windu): $990,29**

### 5.6 Faturamento total
```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: null, faturamento: { $sum: { $multiply: ["$quantidade", "$p.preco_unitario"] } } } }
])
```
**$159.186,48** (estimativa com o preço atual do catálogo, como explica o MODELO.md).

### 5.7 Vendas em junho de 2023
```javascript
db.vendas.countDocuments({ data_venda: { $gte: ISODate("2023-06-01"), $lt: ISODate("2023-07-01") } })
```
**9**

### 5.8 Vendedor com mais transações
```javascript
db.vendas.aggregate([
  { $group: { _id: "$funcionario_id", vendas: { $sum: 1 } } },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "f" } },
  { $project: { _id: 0, vendedor: { $concat: [{ $first: "$f.primeiro_nome" }, " ", { $first: "$f.sobrenome" }] }, vendas: 1 } },
  { $sort: { vendas: -1 } }
])
```
**Empate com 4 vendas:** Jonathon Taylor, Karen Partners e John Russell.

### 5.9 Vendedor com maior receita
Use a mesma pipeline do 7.5, ordenada por receita. Resultado: **Jonathon Taylor, com $71.582,80.**

---

## Nível 6: Operações de Atualização

### 6.1 Novo departamento Inovações
```javascript
db.departamentos.insertOne({ _id: 14, nome: "Inovações", escritorio_id: 1400 })   // Wayne Offices
```

### 6.2 Transferir 2 funcionários de Tecnologia para Inovações
```javascript
db.funcionarios.find({ departamento_id: 6 }, { primeiro_nome: 1, sobrenome: 1 })     // escolha 2
db.funcionarios.updateMany({ _id: { $in: [209, 214] } }, { $set: { departamento_id: 14 } })
// 209 = Peter Parker, 214 = Samus Aran → matchedCount: 2, modifiedCount: 2
```

### 6.3 Aumento de 10% em Tecnologia
```javascript
db.funcionarios.updateMany(
  { departamento_id: 6 },
  [ { $set: { salario: { $round: [{ $multiply: ["$salario", NumberDecimal("1.10")] }, 2] } } } ]
)
```
**7 funcionários** atualizados (os 2 transferidos já não estão em Tecnologia). Usar `$mul` também funciona, mas deixa casas decimais extras no Decimal128 (`9900.0000`). A pipeline com `$round` mantém 2 casas.

### 6.4 Promover Bruce Ernst
Não existe cargo "Senior Web Developer" em `cargos`. É preciso criar o cargo antes, porque o funcionário guarda apenas o `cargo_id`.
```javascript
db.cargos.insertOne({
  _id: 22, nome: "Senior Web Developer",
  salario_minimo: NumberDecimal("5000.00"), salario_maximo: NumberDecimal("12000.00")
})
db.funcionarios.updateOne(
  { primeiro_nome: "Bruce", sobrenome: "Ernst" },
  { $set: { cargo_id: 22, salario: NumberDecimal("5000.00") } }
)
```
Note que Bruce ganhava $6.000 (e $6.600 depois do 6.3). Fixar em $5.000 é na verdade uma **redução**. É uma inconsistência do enunciado, que foi escrito para outra base. Vale comentar isso com o professor.

### 6.5 Novo suprimento no Wayne Offices
```javascript
db.escritorios.updateOne(
  { nome: "Wayne Offices" },
  { $push: { suprimentos: { _id: 49, nome: "Headsets", quantidade: 15, custo: NumberDecimal("150.00") } } }
)
```
O maior `_id` de suprimento existente é 48. `custo` recebe o preço unitário, coerente com a leitura usada no nível 4.

### 6.6 Remover os contratados antes de 1990
```javascript
const filtro = { data_contratacao: { $lt: ISODate("1990-01-01") } }
db.funcionarios.find(filtro, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })  // conferir antes!
db.funcionarios.countDocuments(filtro)   // 3
db.funcionarios.deleteMany(filtro)       // deletedCount: 3
```
Serão removidos **Madeleine Prior (CEO), Neena Kochhar e Jennifer Whalen.**

⚠️ O MongoDB não tem chave estrangeira nem cascata. Depois do delete, **20 funcionários ficam com `gerente_id` apontando para quem saiu** (100 ou 101). Para conferir:
```javascript
db.funcionarios.aggregate([
  { $match: { gerente_id: { $ne: null } } },
  { $lookup: { from: "funcionarios", localField: "gerente_id", foreignField: "_id", as: "g" } },
  { $match: { g: { $size: 0 } } },
  { $count: "orfaos" }
])
```
Os logs desses funcionários continuam íntegros, porque guardam o snapshot `autor`.

---

## Nível 7: Análise Avançada com Agregações
*(estado após o nível 6: 47 funcionários)*

### 7.1 Relatório por departamento
```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$departamento_id", funcionarios: { $sum: 1 },
              salario_total: { $sum: "$salario" }, media: { $avg: "$salario" } } },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "d" } },
  { $project: { _id: 0, departamento: { $first: "$d.nome" }, funcionarios: 1, salario_total: 1,
                media: { $round: ["$media", 2] } } },
  { $sort: { departamento: 1 } }
])
```
| Departamento | Func. | Total | Média |
|---|---|---|---|
| Biotecnologia | 2 | 41.300,00 | 20.650,00 |
| Contabilidade | 1 | 12.000,00 | 12.000,00 |
| Executivo | 1 | 17.000,00 | 17.000,00 |
| Finanças | 7 | 59.600,01 | 8.514,29 |
| Inovações | 2 | 16.000,00 | 8.000,00 |
| Marketing | 2 | 19.000,00 | 9.500,00 |
| Recursos Humanos | 1 | 6.500,00 | 6.500,00 |
| Relações Públicas | 2 | 20.000,00 | 10.000,00 |
| Suprimentos | 6 | 24.900,00 | 4.150,00 |
| Tecnologia | 7 | 46.030,00 | 6.575,71 |
| Tecnologias Avançadas | 4 | 86.630,00 | 21.657,50 |
| Transportes | 7 | 41.200,00 | 5.885,71 |
| Vendas | 5 | 51.500,00 | 10.300,00 |

Administração some do relatório porque ficou sem funcionários depois do 6.6. Para mostrar departamentos vazios, comece a pipeline por `db.departamentos` e faça `$lookup` em `funcionarios`.

### 7.2 Os 3 cargos mais comuns
```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$cargo_id", qtd: { $sum: 1 } } },
  { $sort: { qtd: -1 } },
  { $limit: 3 },
  { $lookup: { from: "cargos", localField: "_id", foreignField: "_id", as: "c" } },
  { $project: { _id: 0, cargo: { $first: "$c.nome" }, qtd: 1 } }
])
```
1. **Web Developer:** 7
2. **Cientista:** 6
3. **Contabilidade e Purchasing Clerk:** 5 cada (empate; o `$limit: 3` mostra só um dos dois)

### 7.3 Funcionários acima da média do próprio departamento
```javascript
db.funcionarios.aggregate([
  { $setWindowFields: { partitionBy: "$departamento_id",
      output: { media_depto: { $avg: "$salario" } } } },
  { $match: { $expr: { $gt: ["$salario", "$media_depto"] } } },
  { $project: { _id: 0, primeiro_nome: 1, sobrenome: 1, departamento_id: 1, salario: 1,
                media_depto: { $round: ["$media_depto", 2] } } }
])
```
**16 funcionários:** Alexander Hunold, Dick Grayson (Tecnologia); Nancy Constantine, Shuri Udaku (Tec. Avançadas); Daniel Faviet, Lucius Fox (Finanças); Den Raphaely (Suprimentos); Matthew Weiss, Adam Fripp, Payam Kaufling, Shanta Vollman (Transportes); John Russell, Karen Partners (Vendas); Elisabeth Braddock (Marketing); Spock Sarek (Biotecnologia); Samus Aran (Inovações).

Sem `$setWindowFields` (MongoDB < 5.0), dá para agrupar com `$group` + `$push: "$$ROOT"`, calcular a média, fazer `$unwind` e filtrar.

### 7.4 Contratações por ano
```javascript
db.funcionarios.aggregate([
  { $group: { _id: { $year: "$data_contratacao" }, contratados: { $sum: 1 } } },
  { $sort: { _id: 1 } },
  { $setWindowFields: { sortBy: { _id: 1 }, output: {
      acumulado: { $sum: "$contratados", window: { documents: ["unbounded", "current"] } } } } }
])
```
1990: 1 · 1991: 1 · 1993: 1 · 1994: 8 · 1995: 2 · 1996: 4 · **1997: 10 (pico)** · 1998: 6 · 1999: 4 · 2000: 1 · 2024: 8 · 2026: 1.

O campo `acumulado` mostra o tamanho da empresa ao longo do tempo. Para a taxa de crescimento, divida as contratações do ano pelo acumulado do ano anterior.

### 7.5 Ranking de vendedores
```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$funcionario_id", vendas: { $sum: 1 },
              receita: { $sum: { $multiply: ["$quantidade", "$p.preco_unitario"] } } } },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "f" } },
  { $project: { _id: 0, vendedor: { $concat: [{ $first: "$f.primeiro_nome" }, " ", { $first: "$f.sobrenome" }] },
                vendas: 1, receita: 1 } },
  { $sort: { receita: -1 } }
])
```
| # | Vendedor | Vendas | Receita |
|---|---|---|---|
| 1 | Jonathon Taylor | 4 | 71.582,80 |
| 2 | Karen Partners | 4 | 30.563,65 |
| 3 | Kimberly Grant | 3 | 27.238,26 |
| 4 | John Russell | 4 | 22.552,92 |
| 5 | Jack Livingston | 2 | 7.248,85 |

### 7.6 Produtos vendidos por apenas um vendedor
```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", vendedores: { $addToSet: "$funcionario_id" } } },
  { $match: { vendedores: { $size: 1 } } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "p" } },
  { $project: { _id: 0, produto: { $first: "$p.nome" }, vendedor_id: { $first: "$vendedores" } } }
])
```
**6 produtos:**
- Sabre de Luz, Sentinelas do Bolivar Trask e Fake Batarang: Kimberly Grant
- Uniforme de Moléculas Instáveis: John Russell
- Batarangs Oficiais: Jonathon Taylor
- Laço da Honestidade: Karen Partners

---

## Nível 8: Desafios e Otimização

### 8.1 Funcionários de Vendas com dependentes (cônjuge OU filhos)
```javascript
// 1) $elemMatch com $in: a mais fiel ao enunciado
db.funcionarios.find({ departamento_id: 8,
  dependentes: { $elemMatch: { relacionamento: { $in: ["Cônjuge", "Filha(o)"] } } } })

// 2) $or em campo de array
db.funcionarios.find({ departamento_id: 8,
  $or: [{ "dependentes.relacionamento": "Cônjuge" }, { "dependentes.relacionamento": "Filha(o)" }] })

// 3) Array não vazio (qualquer dependente)
db.funcionarios.find({ departamento_id: 8, "dependentes.0": { $exists: true } })

// 4) $ne com array vazio
db.funcionarios.find({ departamento_id: 8, dependentes: { $ne: [] } })

// 5) $expr + $size (não usa índice no array)
db.funcionarios.find({ departamento_id: 8, $expr: { $gt: [{ $size: "$dependentes" }, 0] } })

// 6) Aggregate
db.funcionarios.aggregate([
  { $match: { departamento_id: 8 } },
  { $match: { "dependentes.relacionamento": { $in: ["Cônjuge", "Filha(o)"] } } }
])
```
**3 funcionários:** John Russell, Karen Partners e Jonathon Taylor. As formas 3 a 5 contam *qualquer* dependente, incluindo `"Father"`. Em Vendas o resultado é o mesmo, mas em outros departamentos pode mudar. Compare as formas com `.explain("executionStats")`: todas usam o índice `departamento_id`, e a forma 5 avalia `$expr` documento a documento.

### 8.2 Funcionários em escritório diferente do departamento
No modelo atual **essa inconsistência não pode existir**. O funcionário não tem campo de escritório: o escritório é sempre derivado de `departamento_id → departamentos.escritorio_id`. A query de verificação mostra o escritório de cada um:
```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "d" } },
  { $match: { d: { $size: 0 } } }       // departamento inexistente → 0 resultados
])
```
Uma variação que **encontra** inconsistências é procurar funcionários cujo **gerente** está em um escritório diferente:
```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "d" } },
  { $lookup: { from: "funcionarios", localField: "gerente_id", foreignField: "_id", as: "g" } },
  { $unwind: "$g" },
  { $lookup: { from: "departamentos", localField: "g.departamento_id", foreignField: "_id", as: "gd" } },
  { $match: { $expr: { $ne: [{ $first: "$d.escritorio_id" }, { $first: "$gd.escritorio_id" }] } } },
  { $project: { _id: 0, primeiro_nome: 1, sobrenome: 1,
                escritorio: { $first: "$d.escritorio_id" }, escritorio_gerente: { $first: "$gd.escritorio_id" } } }
])
```
Resultado: **8 funcionários** (estado após o nível 6).

### 8.3 Relatório completo por escritório
```javascript
db.escritorios.aggregate([
  // { $match: { nome: "Wayne Offices" } },     // descomente para um escritório só
  { $lookup: { from: "paises", localField: "pais_id", foreignField: "_id", as: "pais" } },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "escritorio_id", as: "deptos" } },
  { $lookup: { from: "funcionarios", localField: "deptos._id", foreignField: "departamento_id", as: "func" } },
  { $project: {
      _id: 0, escritorio: "$nome", pais: { $first: "$pais.nome" },
      departamentos: { $size: "$deptos" },
      funcionarios: { $size: "$func" },
      custo_salarios: { $sum: "$func.salario" },
      custo_suprimentos: { $sum: { $map: { input: "$suprimentos", as: "s",
                           in: { $multiply: ["$$s.quantidade", "$$s.custo"] } } } }
  } }
])
```
| Escritório | País | Deptos | Func. | Salários | Suprimentos |
|---|---|---|---|---|---|
| Wayne Offices | EUA | 2 | 9 | 62.030,00 | 4.166.750,00 |
| Stark Tower | EUA | 1 | 7 | 41.200,00 | 0 |
| Sala Winter | EUA | 5 | 15 | 113.500,01 | 4.443.121,00 |
| Arkham Base | Canadá | 1 | 2 | 19.000,00 | 100.000,00 |
| House of Mystery | Reino Unido | 1 | 4 | 86.630,00 | 140.000,00 |
| Shuri's Palace | Wakanda | 1 | 1 | 6.500,00 | 5.147.785,00 |
| Umbrella Corp | Reino Unido | 1 | 5 | 51.500,00 | 6.155.000,00 |
| Archies Mad House | Alemanha | 1 | 2 | 20.000,00 | 0 |
| Baxter Building | Reino Unido | 1 | 2 | 41.300,00 | 20.839.750,00 |

O `$lookup` com `localField` apontando para um array (`deptos._id`) busca os funcionários de todos os departamentos de uma vez.

### 8.4 Departamento mais equilibrado
```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$departamento_id", n: { $sum: 1 },
              amplitude: { $subtract: [{ $max: "$salario" }, { $min: "$salario" }] } } },
  { $match: { n: { $gt: 1 } } },          // com 1 pessoa a diferença é 0 por definição
  { $sort: { amplitude: 1 } },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "d" } },
  { $project: { _id: 0, departamento: { $first: "$d.nome" }, n: 1, amplitude: 1 } }
])
```
**Relações Públicas:** diferença de **$0** (2 pessoas com $10.000). Sem o filtro `n > 1`, Contabilidade, Executivo e Recursos Humanos também aparecem com 0, mas só têm 1 funcionário cada. Considerando apenas departamentos com 3 ou mais pessoas, o mais equilibrado é Finanças, com diferença de $5.100.

### 8.5 Produtos com "Uniforme" no nome
```javascript
// Regex (não precisa de índice)
db.produtos.find({ nome: { $regex: "uniforme", $options: "i" } })

// Text search (exige índice de texto; a base não cria um)
db.produtos.createIndex({ nome: "text" }, { default_language: "portuguese" })
db.produtos.find({ $text: { $search: "Uniforme" } })
```
**2 produtos:** Uniforme do Superman e Uniforme de Moléculas Instáveis.

### 8.6 Vendas no 2º trimestre de 2023
```javascript
db.vendas.find({ data_venda: { $gte: ISODate("2023-04-01"), $lt: ISODate("2023-07-01") } })
```
**9 vendas**, todas em junho. A base só tem vendas de junho e julho de 2023.

---

## Nível 9: Desafios Ninja

### 9.1 Salário entre $6.000 e $10.000 (3 formas)
```javascript
// 1) Operadores de comparação
db.funcionarios.find({ salario: { $gte: NumberDecimal("6000"), $lte: NumberDecimal("10000") } })

// 2) $and explícito
db.funcionarios.find({ $and: [{ salario: { $gte: 6000 } }, { salario: { $lte: 10000 } }] })

// 3) $expr
db.funcionarios.find({ $expr: { $and: [{ $gte: ["$salario", 6000] }, { $lte: ["$salario", 10000] }] } })

// 4) Bônus: aggregate
db.funcionarios.aggregate([{ $match: { salario: { $gte: 6000, $lte: 10000 } } }])
```
**20 funcionários** (estado após o nível 6). O MongoDB compara Decimal128 com números comuns pelo valor, então `6000` e `NumberDecimal("6000")` dão o mesmo resultado.

### 9.2 Opção A vs. Opção B
**A Opção A é muito mais eficiente.**
- **A** envia os dois filtros ao servidor. O MongoDB usa o índice `departamento_id` (já criado pela importação) e só devolve os documentos que satisfazem ambas as condições pela rede.
- **B** filtra só por salário no servidor (não há índice em `salario`, então é um *COLLSCAN*). Depois traz todos os funcionários acima de $7.000 para o cliente e filtra em JavaScript.

A Opção B ainda tem problemas de correção:
1. O cursor do mongosh não tem `.filter()`. Seria preciso `.toArray().filter(...)`.
2. `doc.departamento == ObjectId("...")` compara **referências de objetos** em JS, então o resultado é sempre `false`.
3. No modelo atual o campo é `departamento_id` com valor inteiro.

Versão correta da A:
```javascript
db.funcionarios.find({ departamento_id: 8, salario: { $gt: NumberDecimal("7000") } })
  .explain("executionStats")    // veja IXSCAN em departamento_id e totalDocsExamined
// Índice composto ideal (igualdade antes de faixa):
db.funcionarios.createIndex({ departamento_id: 1, salario: 1 })
```

### 9.3 Sem email ou sem telefone
```javascript
db.funcionarios.find(
  { $or: [{ email: null }, { email: "" }, { telefone: null }, { telefone: "" }] },
  { primeiro_nome: 1, sobrenome: 1, email: 1, telefone: 1 })
```
**13 funcionários.** Todos têm email (o schema obriga), mas 13 estão com `telefone: null`: a equipe de Vendas, Zatanna Zatara e a maioria dos contratados de 2024 (exceto Sabrina Portela Spellman). `{campo: null}` encontra tanto o valor `null` quanto o campo ausente.

### 9.4 Funcionários "solitários" no cargo dentro do departamento
```javascript
db.funcionarios.aggregate([
  { $group: { _id: { depto: "$departamento_id", cargo: "$cargo_id" },
              qtd: { $sum: 1 }, func: { $first: "$$ROOT" } } },
  { $match: { qtd: 1 } },
  { $lookup: { from: "cargos", localField: "_id.cargo", foreignField: "_id", as: "c" } },
  { $lookup: { from: "departamentos", localField: "_id.depto", foreignField: "_id", as: "d" } },
  { $project: { _id: 0, nome: { $concat: ["$func.primeiro_nome", " ", "$func.sobrenome"] },
                departamento: { $first: "$d.nome" }, cargo: { $first: "$c.nome" } } }
])
```
**14 funcionários:** Lex T'Challa, Bruce Ernst, Nancy Constantine, Den Raphaely, Irene Mikkilineni, Elisabeth Braddock, Pat Ferreira, Susan Mavris, Shelley Higgins, Lucius Fox, Sabrina Portela Spellman, Peter Parker, Samus Aran e Dick Grayson.

### 9.5 Relatório por país
```javascript
db.escritorios.aggregate([
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "escritorio_id", as: "deptos" } },
  { $lookup: { from: "funcionarios", localField: "deptos._id", foreignField: "departamento_id", as: "func" } },
  { $project: { pais_id: 1, n_deptos: { $size: "$deptos" }, n_func: { $size: "$func" },
      salarios: { $sum: "$func.salario" },
      suprimentos: { $sum: { $map: { input: "$suprimentos", as: "s", in: { $multiply: ["$$s.quantidade", "$$s.custo"] } } } } } },
  { $group: { _id: "$pais_id", escritorios: { $sum: 1 }, departamentos: { $sum: "$n_deptos" },
              funcionarios: { $sum: "$n_func" }, salarios: { $sum: "$salarios" }, suprimentos: { $sum: "$suprimentos" } } },
  { $lookup: { from: "paises", localField: "_id", foreignField: "_id", as: "p" } },
  { $project: { _id: 0, pais: { $first: "$p.nome" }, escritorios: 1, departamentos: 1, funcionarios: 1,
                total: { $add: ["$salarios", "$suprimentos"] } } },
  { $sort: { total: -1 } }
])
```
| País | Escrit. | Deptos | Func. | Salários + Suprimentos |
|---|---|---|---|---|
| Reino Unido | 3 | 3 | 11 | 27.314.180,00 |
| Estados Unidos | 3 | 8 | 31 | 8.826.601,01 |
| Wakanda | 1 | 1 | 1 | 5.154.285,00 |
| Canadá | 1 | 1 | 2 | 119.000,00 |
| Alemanha | 1 | 1 | 2 | 20.000,00 |

Esse total é **custo**, não receita. O enunciado chama de "receita", mas salários e suprimentos são despesas.

---

## Nível 10: Casos Práticos e Simulações

### Cenário 1: Expansão Internacional

**10.1 Escritório Momento Brasil**
```javascript
db.escritorios.insertOne({
  _id: 4000, nome: "Momento Brasil", endereco: "Av. Paulista, 1000", cep: "01310-100",
  cidade: "São Paulo", estado_provincia: "São Paulo", pais_id: "BR",
  suprimentos: [
    { _id: 50, nome: "Computers", quantidade: 10,  custo: NumberDecimal("4500.00") },
    { _id: 51, nome: "Headsets",  quantidade: 10,  custo: NumberDecimal("150.00") },
    { _id: 52, nome: "Papel",     quantidade: 100, custo: NumberDecimal("25.00") }
  ]
})
```
O país `BR` já existe em `paises`.

**10.2 Departamento Operações LATAM**
```javascript
db.departamentos.insertOne({ _id: 15, nome: "Operações LATAM", escritorio_id: 4000 })
```

**10.3 Contratar 5 funcionários (você + 4 colegas)**

Você já existe (`_id: 217`) e o email é único, então basta transferir seu registro e inserir os 4 colegas:
```javascript
db.funcionarios.updateOne({ _id: 217 }, { $set: { departamento_id: 15, gerente_id: null } })

db.funcionarios.insertMany([
  { _id: 218, primeiro_nome: "Colega", sobrenome: "Um",     email: "colega.um@momento.org",     senha: "Asgard!Bifrost2026",
    telefone: "11.90000.0001", data_contratacao: ISODate("2026-11-30"), cargo_id: 11, salario: NumberDecimal("6000.00"),
    gerente_id: 217, departamento_id: 15, dependentes: [] },
  { _id: 219, primeiro_nome: "Colega", sobrenome: "Dois",   email: "colega.dois@momento.org",   senha: "Hogwarts!Lumos2026",
    telefone: "11.90000.0002", data_contratacao: ISODate("2026-11-30"), cargo_id: 11, salario: NumberDecimal("6000.00"),
    gerente_id: 217, departamento_id: 15, dependentes: [] },
  { _id: 220, primeiro_nome: "Colega", sobrenome: "Três",   email: "colega.tres@momento.org",   senha: "Tardis!Gallifrey2026",
    telefone: "11.90000.0003", data_contratacao: ISODate("2026-11-30"), cargo_id: 11, salario: NumberDecimal("6000.00"),
    gerente_id: 217, departamento_id: 15, dependentes: [] },
  { _id: 221, primeiro_nome: "Colega", sobrenome: "Quatro", email: "colega.quatro@momento.org", senha: "Mjolnir!Worthy2026",
    telefone: "11.90000.0004", data_contratacao: ISODate("2026-11-30"), cargo_id: 11, salario: NumberDecimal("6000.00"),
    gerente_id: 217, departamento_id: 15, dependentes: [] }
])
```
`cargo_id: 11` é "Representante de Vendas para a América Latina". Troque os nomes pelos dos seus colegas.

### Cenário 2: Crise Financeira

**10.4 Os 3 escritórios com maior custo de suprimentos**
```javascript
db.escritorios.aggregate([
  { $project: { _id: 0, nome: 1, custo: { $sum: { $map: { input: "$suprimentos", as: "s",
                in: { $multiply: ["$$s.quantidade", "$$s.custo"] } } } } } },
  { $sort: { custo: -1 } },
  { $limit: 3 }
])
```
1. **Baxter Building:** $20.839.750,00
2. **Umbrella Corp:** $6.155.000,00
3. **Shuri's Palace:** $5.147.785,00

**10.5 Suprimentos com mais de 50 unidades**
```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $match: { "suprimentos.quantidade": { $gt: 50 } } },
  { $project: { _id: 0, escritorio: "$nome", item: "$suprimentos.nome", quantidade: "$suprimentos.quantidade" } },
  { $sort: { quantidade: -1 } }
])
```
- Post-its na Sala Winter: 5.000
- Post-its no Shuri's Palace: 5.000
- Papel no Baxter Building: 5.000
- Planners no Baxter Building: 2.010
- Papel no Momento Brasil: 100 (inserido no 10.1)

Os estoques de 5.000 unidades são os candidatos óbvios a corte.

**10.6 Economia com corte de 20% nos salários acima de $15.000**
```javascript
db.funcionarios.aggregate([
  { $match: { salario: { $gt: NumberDecimal("15000") } } },
  { $group: { _id: null, pessoas: { $sum: 1 }, folha: { $sum: "$salario" },
              economia: { $sum: { $multiply: ["$salario", NumberDecimal("0.20")] } } } }
])
```
São **7 pessoas**: Lex T'Challa, Nancy Constantine, Zatanna Zatara, Susan Storm, Shuri Udaku, Hermione Granger e Spock Sarek. A folha delas soma $144.930,00, e a **economia seria de $28.986,00**. Se o corte valesse só sobre a parte que excede $15.000, a economia seria de $7.986,00.

### Cenário 3: Auditoria de Vendas

**10.7 Vendas sem vendedor**
```javascript
db.vendas.find({ $or: [{ funcionario_id: null }, { funcionario_id: { $exists: false } }] })
```
**0.** O schema obriga `funcionario_id` em toda venda.

**10.8 Vendedores que não existem em funcionarios**
```javascript
db.vendas.aggregate([
  { $lookup: { from: "funcionarios", localField: "funcionario_id", foreignField: "_id", as: "f" } },
  { $match: { f: { $size: 0 } } },
  { $group: { _id: "$funcionario_id", vendas: { $sum: 1 } } }
])
```
**0.** Os 5 vendedores (145, 146, 176, 177 e 178) existem e foram contratados depois de 1990, então não foram afetados pelo 6.6. Repita essa query depois de qualquer `deleteMany`.

**10.9 Produtos com preço muito diferente entre transações**

No modelo atual **não é possível detectar isso**. A venda não guarda preço: o preço vem sempre do catálogo (`produtos.preco_unitario`), então é o mesmo em todas as transações. A query abaixo comprova que a variação é 0%:
```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$p.nome", min: { $min: "$p.preco_unitario" }, max: { $max: "$p.preco_unitario" } } },
  { $project: { variacao_pct: { $multiply: [{ $divide: [{ $subtract: ["$max", "$min"] }, "$min"] }, 100] } } },
  { $match: { variacao_pct: { $gt: 10 } } }    // → nenhum resultado
])
```
Para essa auditoria funcionar, a venda teria que gravar o preço praticado (por exemplo, um campo `preco_unitario` em `vendas`). O MODELO.md diz explicitamente que esse preço histórico não foi inventado.

### Cenário 4: Relatório Executivo

**10.10 Dashboard em uma única agregação**
```javascript
db.funcionarios.aggregate([
  { $group: { _id: null, total_funcionarios: { $sum: 1 }, custo_salarios: { $sum: "$salario" } } },
  { $lookup: { from: "departamentos", pipeline: [{ $count: "n" }], as: "deptos" } },
  { $lookup: { from: "escritorios",   pipeline: [{ $count: "n" }], as: "escrit" } },
  { $lookup: { from: "vendas", as: "vendas", pipeline: [
      { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
      { $unwind: "$p" },
      { $group: { _id: "$p.nome", qtd: { $sum: "$quantidade" },
                  receita: { $sum: { $multiply: ["$quantidade", "$p.preco_unitario"] } } } },
      { $sort: { qtd: -1 } },
      { $group: { _id: null, receita_total: { $sum: "$receita" },
                  mais_vendido: { $first: { produto: "$_id", unidades: "$qtd" } } } }
  ] } },
  { $project: {
      _id: 0, total_funcionarios: 1, custo_salarios: 1,
      departamentos: { $first: "$deptos.n" },
      escritorios: { $first: "$escrit.n" },
      receita_vendas: { $first: "$vendas.receita_total" },
      produto_mais_vendido: { $first: "$vendas.mais_vendido" }
  } }
])
```
Resultado esperado (após 10.1–10.3):
```javascript
{
  total_funcionarios: 51,
  custo_salarios: 465660.01,
  departamentos: 15,
  escritorios: 10,
  receita_vendas: 159186.48,
  produto_mais_vendido: { produto: "Uniforme do Superman", unidades: 177 }
}
```
O `$lookup` com `pipeline` e sem `localField` (subconsulta não correlacionada) permite juntar coleções independentes numa só agregação. Uma alternativa é `$facet` combinado com `$unionWith`.
