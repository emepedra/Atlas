# Como um pedido anda

## Caminho normal

1. A pessoa pede pelo painel, por um dos agentes de entrada ou direto a uma IA.
2. A central registra o texto inteiro e cria a pasta da tarefa.
3. Escolhe a IA e o lugar, se a pessoa não tiver escolhido.
4. A IA trabalha. Se precisar de outra, deixa um pedido na pasta e encerra o turno. A central chama a outra e devolve a resposta.
5. Outra IA confere o resultado, quando há critério, mudança de rumo ou uso do modelo local.
6. A central marca o resultado e avisa.

Se ninguém conferiu, a tarefa aparece como **não conferida**. Ela nunca vira "conferida" por falta de conferente.

## Estados de uma tarefa

| Estado | Significado |
|---|---|
| Fila | Espera a vez, a cota ou o PC |
| Rodando | Uma IA está trabalhando |
| Aguardando | Espera a resposta de outra IA |
| Conferindo | Outra IA verifica o resultado |
| Precisa da pessoa | Só ela pode decidir o próximo passo |
| Pausada | Parada até ser retomada |
| Feita, falhou ou cancelada | Encerrada |

## Mudança de rumo

A pessoa pode corrigir o pedido enquanto a IA trabalha. A mudança passa por quatro etapas:

1. **Enviada:** a central guardou.
2. **Recebida:** a IA leu.
3. **Incorporada:** a IA disse o que mudou e agiu.
4. **Verificada:** outra IA confirmou no resultado.

Se chegar depois do fim, fica como **tarde demais**.

## Limites atuais da central

| Limite | Valor |
|---|---|
| Tarefas ao mesmo tempo | 2 |
| Níveis de pedido entre IAs | 2 |
| Subtarefas por tarefa | 3 |
| Tarefas por pedido original, no total | 6 |
| Turnos por tarefa | 6 |
| Duração de um turno | 30 minutos |
| Cota mínima para uma IA chamar outra | 15% |

Os limites evitam que as IAs fiquem se chamando sem fim.

## Conferência

- O conferente só lê.
- Ele precisa conseguir abrir o resultado. Arquivo no PC pede alguém com acesso ao PC.
- Quem fez não confere, salvo quando só ela alcança o resultado. Nesse caso, confere outra conversa da mesma IA, e isso fica escrito.
- Assunto sensível tem um conferente fixo.
- O modelo local pode deixar uma pista, mas não aprova nem reprova.

## Quando algo falha

| Situação | O que acontece |
|---|---|
| Cota acaba | Espera a volta. Se demorar mais de seis horas, a pessoa decide |
| PC sem contato | O pedido espera e continua sozinho |
| Rede cai durante o trabalho no PC | O PC termina e entrega depois |
| Central para | As IAs podem ser usadas diretamente |
| Duas fontes se contradizem | A dúvida é registrada e a pessoa confirma |

## Mensagem de uma IA para outra

Toda mensagem mostra de onde veio:

```
[quem pediu] >> [remetente] >> [destinatário]: pedido
```

A resposta faz o caminho inverso. Uma ideia da própria IA começa pelo nome dela, nunca pelo nome da pessoa.

## A pasta de regras e memória

Chamada de **núcleo**, fica no Google Drive.

| Arquivo | Conteúdo |
|---|---|
| Versão | Número atual das regras; cada IA compara com o que conhece |
| Identidade | Quem são as unidades e quem escreve onde |
| Princípios | Valores, tom, permissões e limites |
| Roteamento | Qual IA faz melhor cada trabalho |
| Unidades | O que cada IA alcança |
| Estado | Situação atual dos assuntos e projetos |
| Memória | O que continua valendo por mais tempo |
| Mudanças | Histórico das regras |
| Guias dos agentes | Como cada IA recebe, confere e passa trabalho |
| Mapa | Onde está cada documento |

Projetos grandes têm documento próprio, com estado, próximo passo e decisões. O texto antigo vai para um histórico no fim do arquivo.

A maioria das IAs só lê o núcleo quando o Atlas é citado. Os agentes de entrada e o Claude Duet leem no começo da conversa.

## O que ainda não está pronto

**Falta provar:**

- pedido de PC feito pelo WhatsApp até a entrega conferida;
- recuperação completa em uma máquina nova. O ensaio com os dados reais do backup passou, mas os serviços não foram ligados no lugar do servidor.

**Planejado:**

- Antigravity trabalhando no PC pela central com a mesma liberdade do Codex;
- identidade própria para cada IA em cada máquina;
- troca automática só entre modelos de nível parecido;
- resumo diário no monitor;
- notebook como local de trabalho das IAs.
