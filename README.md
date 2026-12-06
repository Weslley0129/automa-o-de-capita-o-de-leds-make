# Automação de captação de leads: QuasarTcode

Prospecção B2B no LinkedIn com um vendedor IA no Make, para a QuasarTcode (https://quasartcode.com.br/). Meta: no mínimo 2 contratos por mês.

## Como funciona
1. **Prospecção:** o Claude busca decisores em 3 nichos (clínicas, advocacia/contabilidade e imobiliárias) e envia até 20 convites por dia com nota personalizada, sem link.
2. **Vendedor IA (Make):** o cenário `QuasarTcode | Vendedor LinkedIn (resposta de fechamento)` recebe a mensagem do lead e devolve uma resposta curta de vendedor. Ela tenta fechar por mensagem e, em último caso, marca reunião.
3. **Rotina diária (8h37):** o Claude lê a caixa do LinkedIn, gera as respostas no Make, prepara a primeira mensagem para quem aceitou o convite e os follow-ups, e manda tudo para o Weslley aprovar antes de enviar.

## Por que não é 100% automático
O LinkedIn não tem API pública para ler ou enviar mensagens diretas. O app do LinkedIn no Make só publica posts. Para respostas imediatas, 24h, seria preciso uma ferramenta paga ligada ao Make, como Aimfox, HeyReach ou La Growth Machine. Nesse caso, basta trocar o gatilho do cenário pelo "Watch New Replies" da ferramenta e a ação final por "Send Message".

## Arquivos
| Arquivo | Para quê |
|---|---|
| `prompts/vendedor_quasartcode.md` | Roteiro do vendedor: tom, tabela de preços 2027, objeções e formato de saída |
| `make/blueprint_vendedor_linkedin.json` | Blueprint do cenário do Make (importar em Make → Create scenario → Import blueprint) |
| `rotina/rotina_3_dias.md` | Texto da tarefa agendada que roda todo dia |
| `leads/prospects.csv` | Lista de leads, status e diagnóstico do site de cada um |

## Cenário no Make
- Organização 8941258, time 2916904, cenário ID 7327522, sob demanda.
- Entradas: `nome`, `empresa`, `nicho`, `diagnostico`, `historico`, `mensagem_lead`.
- Saída: `resposta_completa` (RESPOSTA / ACAO / RESUMO).
- Modelo: GPT-6 Luna, pelo provedor de IA do próprio Make (cerca de 1,4 crédito por resposta). A conexão própria com a OpenAI está sem créditos.

## Para editar o vendedor
Altere `prompts/vendedor_quasartcode.md` e cole o texto novo no módulo de IA do cenário, no campo "Text prompt", mantendo o bloco `LEAD/EMPRESA/...` no final.

## Pacotes de Social Media
| Pacote | Entrega | Preço | Por post |
|---|---|---|---|
| **Apollo** | 12 posts por mês (3 por semana) | R$ 990/mês (2x R$ 495). Natal: R$ 800 (2x R$ 400) | R$ 82,50 (Natal: R$ 66,67) |
| **Apollo Premium** | 60 posts por mês, 3 por dia (7h, 15h e 20h, ajustáveis), 5 dias por semana | R$ 2.990/mês (2x R$ 1.495) | R$ 49,83 |

Referência de mercado (mLabs e tabelas de freelancers em 2026): de R$ 1.000 a R$ 2.500 por 12 posts e de R$ 2.500 a R$ 5.000 por 30 posts com legenda.
