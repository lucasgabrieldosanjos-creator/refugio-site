O sistema de **Mestres e Aprendizes** junta quem já domina o servidor com quem está começando. O mestre ensina e acompanha, o aprendiz evolui mais rápido, e os dois ganham **Cash** conforme o aprendiz avança no Rank-up.

> [!DICA]
> Está começando agora? Pedir um mestre é um dos jeitos mais rápidos de aprender o ATM10 e o servidor. E, se quiser ver alguém antes de pedir, o `/perfil <nick>` mostra o rank, a guilda e os aprendizes que a pessoa já formou.

## Como funciona

- **Mestres** são jogadores com rank avançado no Rank-up. Só aparece no `/mestres` quem é elegível e tem vaga.
- **Aprendizes** são jogadores no começo da jornada.
- Cada mestre acompanha **até 2 aprendizes** ao mesmo tempo.
- O progresso do aprendiz no **Rank-up** dá Cash aos dois. Ao concluir toda a jornada, o mestre pode receber até **200 Cash** e o aprendiz **130 Cash**.
- Os aprendizes formados ficam registrados para sempre no perfil do mestre e no `/mestre ranking`.

## Quero um mestre

1. Digite `/mestres` para ver os mestres disponíveis e as vagas. Se a lista tiver mais de uma página, use `/mestres <página>`.
2. Escolha um e peça: `/mestre pedir <nick>`. Pode pedir mesmo com o mestre offline.
3. O pedido fica valendo por até **7 dias**, com lembretes para o mestre.
4. Acompanhe com `/mestre pendencias`. Quando ele aceitar, o vínculo começa.

Um mestre também pode convidar você. Nesse caso, responda com `/mestre aceitar <nick>` ou `/mestre recusar <nick>`.

## Quero ser mestre

1. Quando você tiver rank para ser mestre e uma vaga livre, seu nome aparece no `/mestres`, e os novatos podem pedir.
2. Veja os pedidos com `/mestre pendencias` e responda com `/mestre aceitar <nick>` ou `/mestre recusar <nick>`.
3. Também dá para chamar alguém direto: `/mestre convidar <nick>`.
4. Acompanhe seus aprendizes com `/mestre info`.

Não quer receber pedidos agora? Use `/mestre disponibilidade off` para sair da lista, e `/mestre disponibilidade on` para voltar. A escolha fica salva depois dos reinícios, e os vínculos e convites diretos continuam funcionando.

## Encerrar um vínculo

1. Digite `/mestre sair`.
2. Confirme com `/mestre sair confirmar` em até **30 segundos**.
3. Se você tiver mais de um vínculo, use `/mestre sair confirmar <id>` para escolher qual. O `/mestre info` mostra os IDs.

## Regras da mentoria

> [!IMPORTANTE]
> O mestre ensina, mas **não pode bancar** o Rank-up do aprendiz. O mestre pode passar **até 5 unidades de itens monitorados a cada 7 dias** para o aprendiz. Acima disso, a transferência é registrada e analisada pela equipe.

- Os itens monitorados são os recursos do Rank-up. O servidor acompanha as passagens entre o mestre e o aprendiz pelo chão, por baús e pelo correio.
- O sistema tem prevenção de abusos e acompanha as atividades do par.
- Abusos podem cancelar as recompensas e ser punidos conforme as [regras](#regras).
- O jeito certo de ajudar é ensinar: mostrar receitas, explicar mods, ajudar a planejar a base e jogar junto, como em bosses e explorações.

## Comandos

### Encontrar mestre ou aprendiz

| Comando | O que faz |
|---|---|
| `/mestres` | Lista os mestres disponíveis. |
| `/mestres <página>` | Mostra outra página da lista. |
| `/mestre pedir <nick>` | Pede para ser aprendiz do jogador. |
| `/mestre convidar <nick>` | Convida o jogador para ser seu aprendiz. |
| `/mestre pendencias` | Mostra os pedidos e convites pendentes. |
| `/mestre aceitar <nick>` | Aceita um pedido ou convite. |
| `/mestre recusar <nick>` | Recusa um pedido ou convite. |

### Gerenciar seus vínculos

| Comando | O que faz |
|---|---|
| `/mestre disponibilidade on` | Mostra seu nome na lista quando você for elegível e tiver vagas. |
| `/mestre disponibilidade off` | Oculta seu nome da lista. |
| `/mestre info` | Mostra seus vínculos ativos. |
| `/mestre ranking` | Mostra a classificação por aprendizes formados. |
| `/mestre sair` | Inicia o encerramento de um vínculo. |
| `/mestre sair confirmar` | Confirma o encerramento em até 30 segundos. |
| `/mestre sair confirmar <id>` | Confirma o encerramento de um vínculo específico. |
| `/perfil` | Abre o seu perfil. |
| `/perfil <nick>` | Abre o perfil de outro jogador. |
