# Como remontar tudo

Este roteiro serve para reconstruir a estrutura depois de uma perda total. Ele **não substitui o backup**: sem o código guardado em outro lugar, os programas precisam ser escritos de novo a partir destas descrições.

Faça uma etapa por vez. Só avance quando o teste passar.

## O que é preciso

- **Servidor Linux**, sempre ligado. O atual usa Linux Mint, Python 3.12 e systemd.
- **PC com Windows** e placa de vídeo. A atual tem 12 GB de memória, suficiente para o Gemma 4 12B.
- **Celular** para avisos e pedidos.
- **Contas** nos serviços das IAs, no Google Drive, no Tailscale e no GitHub.
- **Gerenciador de senhas**, fora dessas máquinas, com a senha do backup.

No PC: Python 3.11 ou mais novo, Node.js, Git, LM Studio e, para compilar o localizador, Rust com Tauri 2.

## 0. Procurar o backup

1. Recupere o acesso às contas e ao gerenciador de senhas.
2. Configure o rclone com o Drive e a camada de criptografia.
3. Baixe a cópia para uma pasta nova.
4. Abra os pacotes Git com `git clone ARQUIVO.bundle`.
5. Verifique a integridade dos bancos SQLite.

**Teste:** os testes dos programas passam na pasta de ensaio. Se houver backup, use-o e siga as etapas só para religar cada peça.

Nunca ligue duas centrais ou dois monitores ao mesmo tempo.

## 1. Rede privada

1. Instale o Tailscale no servidor, no PC e no celular.
2. Entre com a mesma conta e proteja-a com verificação em duas etapas.
3. Mantenha os painéis só na rede privada.

**Teste:** o celular alcança o servidor com o Tailscale ligado e não alcança com ele desligado.

## 2. Núcleo

1. Crie a pasta de regras no Google Drive com os arquivos descritos em [Como um pedido anda](como-funciona.md#a-pasta-de-regras-e-memória).
2. Escreva primeiro Identidade, Princípios e Roteamento.
3. Ponha nas instruções de cada IA um texto curto que aponte para a pasta. Evite copiar as regras inteiras.

**Teste:** cada IA diz o número da versão e a própria função sem receber essas respostas no pedido.

## 3. IAs no servidor e no PC

1. Instale Claude Code, Codex e Antigravity pelos canais oficiais.
2. Faça o login de cada um na própria máquina.
3. Limite a escrita à pasta da tarefa.
4. Não use modos que desligam as proteções.

**Teste:** cada IA cria um arquivo na pasta permitida e não consegue criar outro fora dela. Confira pelos arquivos, não pela resposta.

## 4. Central de tarefas

Construa nesta ordem:

1. banco com tarefas e eventos;
2. comandos para criar, listar, mostrar, orientar, parar e retomar;
3. chamada de uma IA em modo não interativo, com limite de tempo;
4. fila com no máximo duas tarefas;
5. pedido de uma IA a outra, por arquivo na pasta da tarefa;
6. conferência por outra IA;
7. leitura das cotas e espera;
8. painel e avisos.

O registro de uma tarefa precisa ter, pelo menos: código, tarefa de origem, autor, pedido, critério, IA, modelo, lugar, estado, motivo, pasta, conversa, resultado e prova da conferência.

**Teste:** uma tarefa simples vai da fila até "feita", com arquivo criado e conferido. Reinicie o serviço no meio de outra e veja se ela continua sem se repetir.

## 5. Executor do PC

1. Faça o PC buscar trabalho no servidor, com uma chave própria.
2. Aceite só escolhas de uma lista fechada, nunca uma linha de comando pronta.
3. Guarde as permissões fora da área das IAs.
4. Crie a cópia anterior, o diário, a comparação e o comando de desfazer.
5. Ligue pelo Agendador de Tarefas do Windows.

**Teste:** peça uma mudança num projeto de teste, confira o diário e use `desfazer`. Depois, corte a rede durante outra tarefa e veja se o resultado chega quando ela volta.

## 6. Modelo local e ponte

1. Instale o LM Studio e baixe o modelo escolhido.
2. Deixe-o acessível só dentro do PC.
3. Crie a ponte que aceita apenas o servidor.

**Teste:** a central envia um texto curto, recebe o resumo e outra IA confere. Outro aparelho não consegue usar a ponte.

## 7. Monitor

1. Comece com página e arquivo, que não gastam cota.
2. Acrescente e-mail e novidades.
3. Guarde o que já foi avisado, para não repetir.
4. Ligue a leitura dos diários do executor.

**Teste:** uma vigia acha um texto de teste, avisa uma vez e para.

## 8. Mapa e localizador

1. Faça a varredura dos discos e grave nomes, tamanhos e datas num SQLite.
2. Exclua as pastas reservadas **antes** de copiar qualquer índice ao servidor.
3. Registre os processos das máquinas de tempos em tempos.
4. Crie o comando `mapa`, depois a aba web e, por fim, o programa do Windows.

**Teste:** a busca acha um arquivo comum e não mostra um arquivo de teste posto numa pasta reservada.

## 9. Agentes de entrada e Gemini

1. Dê a cada agente instruções curtas e um único comando ou canal.
2. Preserve quem fez o pedido.
3. No Gemini, use uma ação agendada que lê e responde por e-mail. A central precisa confirmar a autenticidade do remetente.

**Teste:** envie um pedido por cada caminho e confira o número da tarefa, a autoria e a resposta.

## 10. Backup

1. Copie várias vezes por dia bancos, configurações, tarefas e código.
2. Cifre antes de enviar.
3. Inclua **todos** os programas, também os que só existem no PC.
4. Deixe chaves e logins fora da cópia.
5. Restaure numa pasta de ensaio de tempos em tempos.

**Teste:** compare a versão do código no backup com a versão em uso. Backup que nunca foi restaurado não está provado.

## Pronto quando

- Um pedido feito pelo celular termina conferido e gera um só aviso.
- Uma tarefa espera o PC e continua depois.
- `desfazer` devolve um projeto de teste ao estado anterior.
- O monitor avisa sobre um achado de teste.
- O localizador encontra um arquivo nas máquinas.
- O backup abre em outra pasta e passa nos testes.
