# Leads da campanha

| Método | Endpoint                   | Ação                                           | Escopo                |
| ------ | -------------------------- | ---------------------------------------------- | --------------------- |
| GET    | `/partners/campanha/leads` | Lista os leads do recorte que a operação configurou. | `campaign-leads:read` |

Mesma ficha de lead do [endpoint de leads](lead-endpoints.md), com uma diferença: **o recorte não
vem na chamada**. Ele é o que a operação do Chaves na Mão configurou para a sua integração, no
produto pedido.

::: tip Você usa uma das duas, não as duas
Qual delas vale é a permissão da sua chave. `/partners/leads` é a busca livre, em que você monta o
recorte; `/partners/campanha/leads` entrega o recorte já montado. O que a nossa operação configura
para um parceiro não muda nada do que o outro recebe.
:::

## Parâmetros

| Parâmetro    | Obrigatório | Valores               | Padrão |
| ------------ | ----------- | --------------------- | ------ |
| `produto`    | **sim**     | `imoveis`, `veiculos` | —      |
| `pagina`     | não         | número a partir de 1  | `1`    |
| `por_pagina` | não         | número até 100        | `100`  |

Cada produto tem a campanha dele, e as duas valem ao mesmo tempo: a operação costuma rodar imóveis
e veículos em horários diferentes do dia.

Filtro enviado aqui não é aplicado. Se você mandar `etapa` ou `parado_ha`, eles são ignorados, e o
bloco `recorte` da resposta mostra o que de fato valeu.

## Requisição

```bash
curl --location --request GET \
'https://crm.chavesnamao.com.br/api/v1/partners/campanha/leads?produto=imoveis&pagina=1&por_pagina=100' \
--header 'x-api-key: sua-chave-aqui'
```

## Resposta

```json
{
  "success": true,
  "recorte": {
    "produto": "imoveis",
    "fluxo": "outbound",
    "etapa": "qualificacao",
    "parado_ha": "30-59",
    "regiao": {
      "faixas": ["foco"],
      "cidades": [{ "id": 4823, "cidade": "Sao Carlos", "uf": "SP" }]
    },
    "atualizado_em": "2026-11-30T09:12:00.000Z"
  },
  "pagina": 1,
  "total_paginas": 12,
  "total": 1187,
  "leads": [
    {
      "lead_id": "0a1b2c3d-4e5f-6071-8293-a4b5c6d7e8f9",
      "nome_contato": "Marcia Pitzer Negocios Imobiliarios",
      "nome_empresa": "Marcia Pitzer Negocios Imobiliarios",
      "tipo_lead": null,
      "produto": "imoveis",
      "faixa_quantidade": "21 a 50",
      "telefone": "5516992880000",
      "cidade": "Sao Carlos",
      "uf": "SP",
      "parado_desde": "2026-10-15T14:30:00-03:00",
      "na_etapa_desde": "2026-09-01T10:00:00-03:00",
      "na_base_desde": "2024-05-02T11:00:00-03:00",
      "levantou_a_mao_em": null
    }
  ]
}
```

Os campos do lead são os mesmos, campo a campo em [Objeto do lead](lead-object.md). Os valores
dentro de `recorte` são os mesmos do endpoint livre, descritos em
[Endpoint](lead-endpoints.md#parâmetros).

## O bloco `recorte`

Ele existe para responder "por que vieram estes leads" sem abrir chamado. `atualizado_em` é quando
a operação mexeu na campanha pela última vez.

::: warning O recorte pode mudar entre uma chamada e outra
Quem opera troca o filtro na tela quando quer, inclusive no meio de uma varredura. Se `recorte`
mudar durante a paginação, **recomece a varredura**: o total e a ordem passaram a ser de outra
lista.
:::

## Paginação

Igual à do endpoint livre, inclusive os casos que respondem `200` e parecem erro: fila vazia vem
com `total` 0 e `total_paginas` 1, e página além do fim devolve a lista vazia com o `pagina` que
você pediu.

## Erros

| Código | Quando                                                                         |
| ------ | ------------------------------------------------------------------------------ |
| `400`  | `produto` ausente ou fora dos valores aceitos.                                   |
| `401`  | Chave ausente ou inválida.                                                       |
| `403`  | A chave não tem o escopo `campaign-leads:read`.                                  |
| `404`  | Nenhuma campanha configurada para a sua integração neste produto.                |
| `409`  | A campanha existe e não pode ser aplicada.                                       |
| `429`  | Teto de chamadas por minuto.                                                     |

**`404` não é fila vazia.** Campanha que ninguém montou é configuração faltando, não dia sem lead:
avise a sua contraparte comercial no Chaves na Mão em vez de esperar o dia seguinte.

**`409` acontece em dois casos**: a configuração ficou ilegível, ou ela está presa a cidades que
saíram do nosso catálogo e não alcança mais nenhum lead. A mensagem diz qual é.

```json
{
  "success": false,
  "error": "Campanha não configurada para este produto. Peça à equipe comercial para configurar o recorte antes de buscar os leads."
}
```

::: tip A regra por trás dos dois
Nunca devolvemos uma lista mais larga do que a configurada. Se o recorte não puder ser aplicado
inteiro, recusamos a chamada em vez de entregar leads a mais.
:::
