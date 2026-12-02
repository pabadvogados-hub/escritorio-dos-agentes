# Escritório dos Agentes

Protótipo do painel que fica na frente do terminal. O gestor vê o escritório inteiro: os agentes com personalidade,
os robôs agendados, as skills e os POPs, todos se movendo conforme as automações rodam. Cada usuário vê só a mesa
do departamento dele (no jurídico: produzir peça, conferir prazo e atualizar cliente) e os agentes que trabalham
para ele.

> Os clientes, processos e valores são fictícios, e o movimento é simulado. A página é um arquivo só
> (`index.html`) e não precisa de chave nem de instalação.

## Implantar com dois comandos

Precisa de Git e Python 3. No Mac ou Linux, use `python3` no lugar de `python`.

```
git clone https://github.com/pabadvogados-hub/escritorio-dos-agentes.git
python -m http.server 8790 --directory escritorio-dos-agentes
```

Depois abra **http://localhost:8790** no navegador. Para desligar, aperte `Ctrl+C` no terminal.

Sem servidor também funciona: é só abrir o `index.html` com dois cliques.

## O que testar

- **Ver como** (canto de cima à esquerda): troque entre Gestor, Jurídico e Financeiro.
- **Minha mesa** do jurídico ou do financeiro: clique em um botão e depois em **Ver no escritório** para ver o
  agente sair para trabalhar.
- **Escritório**: clique em qualquer pessoa ou robô para abrir a ficha. A ficha mostra o que ele faz, o arquivo no
  back-end, o que ele usa e o que está fazendo agora.
- **1x / 2x / 4x** e **Pausar** controlam a velocidade.

## Como fica no ar

| No escritório | No back-end do cliente |
|---|---|
| Pessoa com mesa | Um agente em `.claude/agents/` |
| Robô na base de recarga | Um script agendado em `automacoes/` |
| Porta | Uma ferramenta que o cliente já usa: gestão (ADVBOX, Astrea), disparador (Infinitum, Atende Direito, Leader Hub, Datacrazy), Asaas, Drive |
| Livro na estante | Um POP ou regra (`.md`) |

O painel só aciona o agente e mostra o que ele fez. O trabalho fica gravado na ferramenta do cliente: o painel não
guarda lead nem conversa e não substitui o CRM.
