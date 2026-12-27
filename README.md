# Atlas

Atlas é um sistema pessoal em que várias inteligências artificiais trabalham como uma equipe. Uma pessoa faz o pedido uma vez. Um programa central escolhe quem executa, acompanha o trabalho, pede que outra IA confira o resultado e avisa quando termina.

Este repositório guarda **só a documentação da estrutura**: quais IAs e programas existem, o que cada um faz, como se ligam e como remontar tudo do zero. O código dos programas, as regras pessoais e os dados não estão aqui.

Situação descrita: 27 de dezembro de 2026.

## Visão geral

```mermaid
flowchart TD
    P[Pessoa responsável] --> E1[Painel web]
    P --> E2[Agente no WhatsApp]
    P --> E3[Agente no ChatGPT]
    E1 --> I[Central de tarefas, no servidor]
    E2 --> I
    E3 --> I
    I --> S[Claude Code, Codex e Antigravity no servidor]
    I --> X[Executor no PC: Claude Code e Codex]
    I --> L[Modelo local, no PC]
    I --> G[Gemini, por e-mail]
    S --> C[Conferência por outra IA]
    X --> C
    L --> C
    G --> C
    C --> I
    I --> N[Aviso no celular]
    A[Monitor de fontes] --> N
    A -. lê o diário das tarefas .-> X
    D[Localizador de arquivos e processos] -. só consulta .-> S
    D -. só consulta .-> X
```

## As peças

| Peça | O que é | Situação |
|---|---|---|
| **Central de tarefas** | Programa que recebe, distribui e acompanha tarefas | Funcionando |
| **Monitor** | Programa que observa e-mails, páginas e arquivos | Funcionando |
| **Localizador** | Busca de arquivos e lista do que está rodando nas máquinas | Funcionando |
| **Agente no WhatsApp** | Entrada de pedidos pelo celular (Muse AI) | Funcionando para tarefas no servidor |
| **Agente no ChatGPT** | Assistência pessoal e entrada de pedidos | Funcionando para encaminhar pedidos |
| **Claude Code e Codex** | Executam trabalho no servidor e no PC | Funcionando |
| **Antigravity** | Executa e revisa trabalho no servidor | Funcionando; no PC, ainda limitado a arquivos de texto |
| **Gemini** | Serviços Google, pesquisa e mídia | Em uso; ligação com a central testada |
| **Modelo local** | Tarefas simples de texto, sem sair do computador | Funcionando |

## Ideias que sustentam o projeto

1. **Uma fonte da verdade.** Regras e memória ficam numa pasta só, que todas as IAs consultam.
2. **Quem faz não confere.** Sempre que possível, outra IA abre o resultado e verifica.
3. **"Terminou sem erro" não prova que deu certo.** A conferência olha o arquivo ou a página de destino.
4. **Tudo deve poder ser desfeito.** Há cópia antes da mudança e diário do que foi feito.
5. **A pessoa decide o que importa.** Apagar de vez, gastar dinheiro, falar com terceiros e mudar permissões dependem dela.
6. **Escolha respeitada.** Se a pessoa escolheu uma IA, o sistema não troca por outra em silêncio.

## Documentos

- [As IAs e os agentes](docs/ias.md)
- [Os programas](docs/programas.md)
- [Como um pedido anda](docs/como-funciona.md)
- [Como remontar tudo](docs/remontar.md)

## Autoria

- **Projeto, decisões e direção:** [@emepedra](https://github.com/emepedra).
- **Documentação deste repositório:** escrita pelo Claude, da Anthropic, a pedido de @emepedra.
- **Código dos programas:** escrito com IAs, na maior parte pelo Claude.

## O que não está aqui

- Código-fonte dos programas.
- Endereços, portas, nomes de máquinas, contas, chaves e senhas.
- Regras e memórias pessoais, tarefas e conversas.

Quem quiser usar a ideia pode seguir [Como remontar tudo](docs/remontar.md) e escrever os próprios programas. Não é um produto pronto para instalar.
