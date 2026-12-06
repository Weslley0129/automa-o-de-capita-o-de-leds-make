# Rotina de vendas (LinkedIn + Instagram): QuasarTcode (diária, todo dia às 8h37)

Este é o texto da tarefa agendada que o Claude executa todo dia às 8h37. Ela usa o Chrome do Weslley (Claude in Chrome), onde o LinkedIn já está logado, e o cenário do Make "QuasarTcode | Vendedor LinkedIn (resposta de fechamento)" (ID 7327522, time 2916904).

## Passo 1: ler a caixa de mensagens
1. Abra https://www.linkedin.com/messaging/ no Chrome.
2. Para cada conversa com mensagem nova do lead, ou seja, onde a última mensagem é dele, e cujo lead esteja em `leads/prospects.csv` ou seja dono de clínica, escritório de advocacia ou contabilidade, imobiliária ou incorporadora:
   - copie o histórico da conversa (mais antigo primeiro) e a última mensagem do lead;
   - pegue nome, empresa, nicho e diagnóstico do site no CSV. Se o diagnóstico estiver "a analisar", abra o site da empresa (página da empresa no LinkedIn → Site) e escreva em 1 frase o principal problema: sem site, lento, sem WhatsApp, sem formulário, desatualizado ou sem automação.

## Passo 1b: ler a caixa do Instagram (@quasartcode)
1. Abra https://www.instagram.com/direct/inbox/ no Chrome. Confira se a conta logada é @quasartcode. Se não for, pare e avise o Weslley, sem enviar nada.
2. Veja as abas "Primary", "General" e "Pedidos". Para cada conversa com resposta nova de um negócio de `leads/social_media.csv`, copie o histórico e a última mensagem.
3. Use `nicho: "social media"` e, como `diagnostico`, a situação do Instagram que está no CSV (seguidores, último post, frequência).
4. Se o lead aceitar as "3 ideias de post grátis", crie 3 ideias curtas e específicas para o negócio (tema, formato feed/reels/carrossel, legenda de 1 linha) e coloque na mesma lista de aprovação.

## Passo 2: gerar a resposta de vendedor no Make
Para cada conversa, chame `mcp__Make__scenarios_run` com `scenarioId: 7327522`, `responsive: true` e
`data: {nome, empresa, nicho, diagnostico, historico, mensagem_lead}`.
A saída `resposta_completa` vem no formato:
```
RESPOSTA: ...
ACAO: fechar | proposta | reuniao | follow-up | encerrar
RESUMO: ...
```

## Passo 3: primeira mensagem para quem aceitou o convite
Em https://www.linkedin.com/mynetwork/invite-connect/connections/, veja quem do CSV com status `convite_enviado` já virou conexão. Para cada um, prepare a primeira mensagem do roteiro (máx. 3 parágrafos curtos): elogio + problema real do site, solução da QuasarTcode com o link https://quasartcode.com.br/, e uma pergunta de baixo atrito.

## Passo 4: aprovação e envio
Monte UMA lista com todas as mensagens prontas (canal LinkedIn ou Instagram, lead, empresa, ACAO, RESUMO, texto) e mande ao Weslley pedindo aprovação. Só envie no LinkedIn as que ele aprovar, exatamente como aprovadas. Sem aprovação, nada é enviado: deixe a lista pronta para quando ele responder.
Quando ACAO = `encerrar`, não envie nada além de um agradecimento curto (se aprovado) e marque o lead como encerrado.

## Passo 5: follow-up
Para quem recebeu a primeira mensagem há 3 dias ou mais e não respondeu, prepare o follow-up curto do roteiro, que também passa pela aprovação. No máximo 2 follow-ups por lead. Depois disso, marque como `sem_resposta`.

## Regras
- Máximo de 20 ações (convites + mensagens) por dia na conta.
- Nunca prometa preço fechado, desconto ou prazo fora da tabela 2027 do prompt do vendedor.
- Se o LinkedIn mostrar aviso de restrição ou de verificação, pare e avise o Weslley.
- No fim, mande um resumo: respostas recebidas, propostas, reuniões marcadas e próximos passos.
