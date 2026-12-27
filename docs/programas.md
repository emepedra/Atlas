# Os programas

Três programas foram criados para o Atlas: a central de tarefas, o monitor e o localizador. Cada um tem um painel web, e os três ficam lado a lado no mesmo endereço, dentro de uma rede privada.

| Programa | Pergunta que responde | Recebe tarefas? |
|---|---|---|
| Central de tarefas | Quem está fazendo o quê? | Sim |
| Monitor | Aconteceu algo que eu queria saber? | Não |
| Localizador | Onde está e o que está rodando? | Não |

## Central de tarefas

Roda no servidor, sem parar.

**Faz:**

- recebe pedidos pelo painel, por comando no terminal, pelo agente no WhatsApp e, em casos controlados, por e-mail;
- cria um código e uma pasta para cada tarefa;
- chama Claude Code, Codex, Antigravity, Gemini ou o modelo local;
- entrega mudanças de rumo durante o trabalho;
- permite que uma IA peça ajuda a outra;
- acompanha a cota de cada IA e espera quando ela acaba;
- pede a conferência e avisa no celular.

**Feita com:** Python, só com a biblioteca padrão, e banco SQLite. O painel é uma página HTML. Funciona como serviço do sistema no Linux.

**Partes principais:**

| Parte | Papel |
|---|---|
| Despachante | Fila, chamada das IAs, limites, cotas e conferência |
| Painel | Tela e pequena API local |
| Avisos | Notificação genérica no celular, sem o conteúdo da tarefa |
| Ponte com o PC | Guarda o trabalho destinado ao PC até ele ir buscar |
| Documentos de projeto | Estado, próximo passo e histórico de cada projeto grande |

**Dados que guarda:** tarefas, eventos, mudanças de rumo, cotas, avisos e execuções no PC.

### Executor do PC

Programa pequeno que fica no computador e **busca** trabalho na central. O servidor nunca entra no PC por esse caminho. Faz uma tarefa por vez. Se a rede cair, continua e entrega o resultado depois.

As permissões ficam no PC, num lugar que não faz parte da área de trabalho das IAs. Uma barreira avalia comandos antes de rodarem e recusa ações como apagar em massa, mexer em logins ou mudar o sistema.

Com o Codex, há uma sequência fixa:

1. ler sem poder gravar;
2. escrever no diário o que entendeu e o que vai fazer;
3. copiar as pastas do projeto;
4. trabalhar só nessas pastas;
5. comparar o resultado com a cópia e com o diário.

A resposta `desfazer` devolve a cópia anterior.

## Monitor

Roda no servidor e olha fontes escolhidas de tempos em tempos. Cada item observado se chama **vigia**.

| Tipo de vigia | Quando avisa |
|---|---|
| E-mail | Uma mensagem corresponde à busca |
| Página | Um texto aparece no endereço |
| Página no ar | O endereço responde como esperado |
| Arquivo no PC | O arquivo passa a existir |
| Novidades das IAs | Há função, limite, preço ou modelo novo em página oficial |

Há outras vigias de uso pessoal, que não são descritas aqui.

**Regras:** só lê as fontes, avisa uma vez por achado e para até a pessoa responder. As novidades são uma exceção: continuam sendo olhadas todo dia. A busca de e-mail usa o Claude. A separação das novidades usa o modelo local.

O monitor também lê o diário das tarefas do Codex no PC. Se houver diferença grave entre o diário e o registro automático, ele pede à central que pause a tarefa.

**Feito com:** Python, só com a biblioteca padrão, e arquivos JSON. O painel é uma página HTML.

### Ponte do PC

Programa pequeno em Node.js. Liga o servidor ao modelo local do PC, abre o LM Studio quando chega trabalho e responde se um arquivo existe, sem mostrar o conteúdo. Só aceita o servidor, pela rede privada.

## Localizador

Mostra onde ficam os arquivos e o que está rodando em cada máquina. Tem duas partes:

- **Programa do Windows:** abre por atalho de teclado, com busca, árvore de pastas, mudanças recentes e processos. Feito em Rust com Tauri. Pode encerrar processos do PC, com proteção para os essenciais.
- **Aba web:** fica no servidor, junto dos outros painéis, e só consulta. Feita em Python e JavaScript.

O localizador não varre os discos. Ele lê índices feitos por outros dois programas:

| Programa | Papel |
|---|---|
| Organizador de discos | Varre os discos do PC e grava um índice SQLite |
| Mapa | Junta PC, servidor e notebook, registra processos e oferece o comando `mapa "assunto"` às IAs |

O mapa guarda nomes, tamanhos e datas, nunca o conteúdo. Pastas reservadas ficam de fora.

## Serviços de apoio

| Serviço | Uso |
|---|---|
| Tailscale | Rede privada entre as máquinas; os painéis não ficam abertos na internet |
| Google Drive | Pasta de regras e memória e destino do backup cifrado |
| rclone | Cópia para o Drive, com criptografia |
| ntfy | Notificação no celular |
| systemd e Agendador do Windows | Manter os programas ligados e religar após falha |
