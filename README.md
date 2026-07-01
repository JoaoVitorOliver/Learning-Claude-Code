# Learning Claude Code

Um repositório de estudo sobre **subagents**, **hooks** e **skills** no Claude Code, aplicados a um fluxo
real de review de código C# / CQRS.

O objetivo não é uma biblioteca pronta — é registrar o que aprendi montando um review assistido por IA que
me obriga a olhar o que eu deixaria passar, sem substituir o meu julgamento.

## Os três primitivos (e a confusão que quase todo mundo faz)

| Primitivo | Onde roda | Pra quê |
|-----------|-----------|---------|
| **Skill** | No contexto principal | Molda como o Claude age; ocupa o teu espaço de contexto |
| **Subagente** | Em contexto **isolado** | Faz o trabalho pesado numa janela própria e devolve só o resultado |
| **Hook** | Em eventos do ciclo de vida | Garantia **determinística** do que o prompt só sugere |

O detalhe que muda tudo: **subagentes não compartilham contexto entre si.** Cada um abre uma janela limpa.
Quem passa o conhecimento de um pro outro é a **sessão principal** — o único canal é o prompt de invocação.

## O que tem aqui

```
.claude/
├── agents/
│   └── cqrs-code-review.md          # subagente read-only de review de handler CQRS
├── hooks/
│   ├── review_step.py               # SubagentStop: registra qual etapa do review rodou
│   └── review_gate.py               # Stop: garante que o pipeline rode inteiro e na ordem
└── settings.hooks.example.json      # bloco de hooks pra fundir no seu .claude/settings.json
```

### `cqrs-code-review` (subagente)

Um revisor sênior read-only (`Read`, `Grep`, `Glob` — analisa mas nunca modifica o código). Ele:

1. Extrai os padrões do próprio projeto pra julgar contra a convenção real, não teoria genérica de C#
2. Simula um debug mental pra checar se a implementação resolve o problema do card
3. Roda um checklist de 5 pontos (funciona, erros, logs, performance, duplicação)
4. Avalia SOLID e DDD no contexto do projeto
5. Fecha com um veredicto direto

Postura **crítica por padrão**: ele foi instruído a discordar quando faz sentido, não a aprovar por
educação. Tem alguns pontos cegos clássicos embutidos (filtro em memória disfarçado por paginação,
cancelamento cooperativo, custo de cada decisão técnica).

### O pipeline (em construção)

A ideia é quebrar o review em 3 subagentes especializados coordenados pela sessão principal, com um hook
garantindo a sequência:

```
pattern-extractor  →  business-rule-reviewer  →  test-mock-validator
```

Os hooks já estão prontos; os subagentes `pattern-extractor`, `business-rule-reviewer` e
`test-mock-validator` ainda estão sendo desenhados. Por isso o gate só dispara quando eles existirem.

## Instalação

1. Copie a pasta `.claude/` para a raiz do seu projeto.
2. Dê permissão de execução aos hooks: `chmod +x .claude/hooks/*.py`
3. Funda o conteúdo de `settings.hooks.example.json` no seu `.claude/settings.json`.
4. Reinicie a sessão do Claude Code e rode `/agents` e `/hooks` pra confirmar que foram carregados.

> Nota: os hooks usam `python3` no shebang. Em alguns ambientes o comando é `python` — ajuste o
> `command` no settings se precisar.

## O que estou aprendendo com isso

A ferramenta amplifica o julgamento, não substitui. Um subagente de review pode dizer "paginado, ok" e
passar pano no mesmo ponto cego que eu teria. O valor não está em delegar — está em continuar perguntando
"onde isso toca o banco? qual o custo dessa decisão?" mesmo depois do veredito voltar.
