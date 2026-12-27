# As IAs e os agentes

O Atlas chama cada IA da equipe de **unidade**. Uma unidade recebe tarefas e responde por elas. Modelos e serviços usados só como ferramenta ficam numa lista separada.

## Unidades

| Unidade | Função principal | Onde trabalha | Limite importante |
|---|---|---|---|
| **Claude** (conversa) | Planejar, escrever, revisar e organizar as regras | Aplicativo e site | Não alcança o PC sozinho |
| **Claude Code** | Arquivos, scripts, publicação de sites e manutenção do Atlas | PC e servidor, por terminal | O alcance depende da máquina em que está |
| **Claude Duet** | Assistência pessoal, textos e pesquisas longas | Aplicativo próprio | Não repete avisos que outra IA já mandou |
| **Codex** | Código, testes e revisão com escopo definido | Servidor e PC, por terminal | No PC, trabalha sem internet e não publica |
| **Antigravity** (`agy`) | Aplicativos web, tarefas longas e testes no navegador | PC, em conversa direta; servidor, pela central | Pela central, no PC, só mexe em arquivos de texto |
| **Gemini** | E-mail, agenda, documentos Google, pesquisa, imagem e vídeo | Aplicativo do Google | Não acessa o PC nem o servidor |
| **ChatGPT** | Exatas, pesquisa, imagens e segunda opinião | Aplicativo e site | Precisa receber o contexto no pedido |
| **Agente no ChatGPT** | Assistência pessoal, agenda, pesquisa e encaminhamento de tarefas | Dot, o agente do ChatGPT | O acesso muda conforme a sessão |
| **Agente no WhatsApp** | Pedidos pelo celular, WhatsApp, lembretes e resumos | Muse AI | Só fala com outras pessoas com permissão |

O Muse e o Meta AI são produtos diferentes da mesma empresa. O agente no WhatsApp usa a Muse AI.

Um Dot é um agente do ChatGPT que trabalha em segundo plano, com computador e navegador na nuvem.

## Agentes de entrada

O **agente no WhatsApp** e o **agente no ChatGPT** são as portas de entrada quando a pessoa não está no computador. Eles não fazem o trabalho pesado:

- recebem o pedido;
- passam o texto inteiro à central, sem resumir;
- guardam o número da tarefa;
- levam mudanças de rumo para a mesma tarefa, em vez de abrir outra.

**Claude Duet** ajuda diretamente na conversa. Seu acesso à central não foi comprovado.

## Ferramentas, não unidades

| Ferramenta | Para que serve | Cuidado |
|---|---|---|
| **LM Studio com Gemma 4 12B** | Resumir, separar, classificar e extrair texto no próprio PC | Outra IA sempre confere |
| **ComfyUI** | Gerar imagens no PC | Divide a placa de vídeo com o LM Studio: um trabalho por vez |
| **Google Colab** | Rodar modelos abertos maiores que a placa do PC | Uso pontual; pode faltar vaga |
| **DeepSeek** | Segunda opinião barata | Serviço externo: nada confidencial; o script tem limite de gasto |
| **FreeAI** | Texto simples em volume | Tratar tudo o que é enviado como público |
| **Monid** | Consultar conteúdo público de redes e vídeos | Só ferramentas gratuitas, com trava contra cobrança |

DeepSeek, FreeAI e Monid são chamados por scripts pequenos no PC. A central ainda não os usa.

## Testados ou em espera

- **Nod:** assistente de código aberto instalado no PC. Está em espera e não recebe tarefas.
- **OpenBot:** foi testado e não foi adotado.

## Como escolher quem faz

1. Se a pessoa escolheu uma IA, vale a escolha.
2. Se não escolheu, a central manda texto simples e curto para o modelo local.
3. Nos outros casos, a central olha onde o trabalho precisa acontecer (PC ou servidor) e quem tem mais cota livre.
4. Fora da central, a escolha segue uma tabela por tipo de trabalho. A referência de desempenho é o [LiveBench](https://livebench.ai/#/), junto com privacidade, acesso e cota.

Modelos mudam rápido. Ao remontar o sistema, consulte as notas atuais em vez de copiar os modelos citados aqui.
