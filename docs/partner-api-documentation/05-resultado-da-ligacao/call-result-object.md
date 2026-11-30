# Objeto de envio

## Campos

| Campo                            | Tipo          | Obrigatório | Limite      | O que é                                                         |
| -------------------------------- | ------------- | ----------- | ----------- | --------------------------------------------------------------- |
| `lead_id`                        | string        | **sim**     | 191         | Id do lead, vindo de `GET /partners/leads`.                       |
| `id_chamada`                     | string        | **sim**     | 120         | Único por ligação. É a chave de idempotência.                     |
| `resultado`                      | string        | **sim**     | —           | Um dos cinco valores da tabela abaixo.                            |
| `produto`                        | string        | **sim**     | —           | `imoveis` ou `veiculos`. Precisa bater com o lead.                |
| `autorizou_contato_especialista` | booleano      | **sim**     | —           | Se o anunciante autorizou o contato comercial.                    |
| `resumo`                         | string        | **sim**     | 20.000      | Resumo da conversa, em texto livre.                               |
| `transcricao`                    | string        | **sim**     | 1.000.000   | Transcrição da ligação.                                           |
| `link_gravacao`                  | string        | **sim**     | 2.000       | URL da gravação. **Só `http://` ou `https://`.**                  |
| `data_chamada`                   | data ISO 8601 | **sim**     | —           | Quando a ligação aconteceu, com fuso.                             |
| `quantidade_informada`           | número        | não         | 0 a 1.000.000 | Quantos anúncios o anunciante disse ter.                        |
| `plano_id_ofertado`              | string        | não         | 60          | `plano_id` vindo de `GET /partners/planos`.                       |
| `portais_utilizados`             | string        | não         | 500         | Onde o anunciante anuncia hoje, como ele respondeu. Texto livre.  |
| `investimento_mensal`            | número        | não         | 0 a 10.000.000 | Quanto ele gasta por mês com anúncio, em reais.                |
| `motivo_desqualificacao`         | string        | não         | 2.000       | **Só com os três resultados que encerram a conversa.**            |
| `usuario_destino`                | string        | não         | 191         | Id de quem deve ficar com o lead. Sem ele, quem decide é o CRM.   |
| `tarefa`                         | objeto        | não         | —           | Tarefa de acompanhamento. Sem ele, nenhuma tarefa é criada.       |

## Os valores de `resultado`

| Valor                   | Quando usar                                                      | O que acontece com o card                          |
| ----------------------- | ---------------------------------------------------------------- | -------------------------------------------------- |
| `lead_fechar_negocio`   | O anunciante quer contratar.                                      | Fica em Qualificação, qualificado, troca de dono.   |
| `lead_qualificado`      | Conversa boa, sem fechamento agora.                               | Fica em Qualificação, qualificado, mesmo dono.      |
| `lead_desqualificado`   | O lead não serve.                                                 | Fecha como perda ("Desqualificado pela Rebeca").      |
| `lead_dados_invalidos`  | O número não é mais da empresa, ou quem atende não tem relação.   | **Não muda nada no card.** O contato vai para conferência. |
| `lead_fora_de_segmento` | Falou com a pessoa certa e ela não é do nosso segmento.           | Fecha como perda ("Fora de segmento").              |

A diferença entre os dois últimos está em
[O caminho do lead](../02-como-o-crm-funciona/ciclo-do-lead.md): um é defeito de cadastro, o
outro é desfecho comercial. Usar um pelo outro é o engano que mais custa aqui, porque fechar o
card por telefone errado descarta uma empresa que talvez quisesse comprar.

## Bloco `tarefa`

Opcional. Quando vem, estes são os seus campos:

| Campo       | Tipo          | Obrigatório | Limite  | O que é                                                   |
| ----------- | ------------- | ----------- | ------- | --------------------------------------------------------- |
| `titulo`    | string        | **sim**     | 191     | O que aparece na fila do responsável.                      |
| `tipo`      | string        | **sim**     | —       | `ligacao`, `email`, `reuniao`, `whatsapp` ou `tarefa`.     |
| `prazo`     | data ISO 8601 | **sim**     | —       | Vencimento, com fuso.                                      |
| `descricao` | string        | não         | 16.000  | Contexto para quem vai executar.                           |
| `para`      | string        | não         | 191     | Id de quem fica com a tarefa. Sem ele, o dono do card.     |

## Regras de validação que surpreendem

**`motivo_desqualificacao` vale com `lead_desqualificado`, `lead_dados_invalidos` e
`lead_fora_de_segmento`.** Enviar junto de outro resultado devolve `400`: motivo em lead
qualificado quase sempre significa que o `resultado` foi montado errado do outro lado, e aceitar
em silêncio gravaria no card uma perda que não existe.

Nos dois resultados de cadastro errado o campo não é burocracia: é o texto que a pessoa do Back
Office lê antes de procurar o telefone certo.

**`usuario_destino` deixou de ser obrigatório em `lead_fechar_negocio`.** São dois caminhos:

- **com `usuario_destino`**, o lead passa para quem você indicar;
- **sem `usuario_destino`**, quem decide é o CRM, pela mesma regra da levantada de mão do site: se
  o prazo do vendedor atual ainda está correndo, ele **fica** com o lead e recebe o aviso e a
  tarefa; fora do prazo, o lead vai para a fila e é entregue ao próximo da vez.

Continuar enviando o campo não quebra nada. Nos resultados que não trocam o dono ele é
**conferido** (usuário inexistente ou desligado devolve `400`) mas **não muda o dono**.

**`link_gravacao` só aceita `http` e `https`.** Outros esquemas são recusados com `400`.

**`produto` precisa bater com o lead.** Lead de veículos com `produto: "imoveis"` devolve `400`.

**Texto acima do limite devolve `400`**, não erro interno. A mensagem diz qual campo e qual é o
limite.

**Toda data precisa de fuso.** Veja [Formato de datas](../01-consideracoes-iniciais/date-format.md).

## Onde cada campo vai parar

| Campo enviado                  | Onde aparece no CRM                                    |
| ------------------------------ | ------------------------------------------------------ |
| `resumo`                       | Aba da ligação, no card do lead.                        |
| `transcricao`                  | Aba da ligação, carregada ao expandir.                  |
| `link_gravacao`                | Aba da ligação, como link.                              |
| `quantidade_informada`         | Aba da ligação, em campo próprio.                       |
| `plano_id_ofertado`            | Aba da ligação, em campo próprio.                       |
| `portais_utilizados`           | Aba da ligação, como "Onde anuncia hoje".                |
| `investimento_mensal`          | Aba da ligação, como "Investimento por mês".             |
| `autorizou_contato_especialista` | Aba da ligação, em campo próprio.                     |
| `motivo_desqualificacao`       | Aba da ligação; vira o motivo de perda quando o card fecha, e a explicação da conferência quando não fecha. |
| `data_chamada`                 | Aba da ligação, como a hora da conversa.                |
| `tarefa`                       | Fila de tarefas do responsável.                         |
| `resultado`                    | Situação do card e a anotação na linha do tempo.        |

A anotação na linha do tempo tem duas linhas e aponta para a aba. Mais em
[Tarefas e anotações](../02-como-o-crm-funciona/tarefas-e-anotacoes.md).
