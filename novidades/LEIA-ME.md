# Novidades do site

A página **Novidades** (`#novidades`) lê os arquivos desta pasta. Não precisa reimportar o tema: um post novo aparece no site uns 5 minutos depois de entrar no GitHub.

## Publicar uma novidade

1. Crie um arquivo `.md` aqui, com o nome no formato `AAAA-MM-DD-assunto.md` (só letras minúsculas, números e hífen). Exemplo: `2026-12-05-evento-de-natal.md`.
2. Escreva o texto. Dá para colar o texto do Discord quase igual:
   - `### Título` vira um subtítulo;
   - `- item` ou `* item` vira lista;
   - `**negrito**` continua negrito;
   - `` `/comando` `` vira um botão que copia o comando;
   - `[texto](#wiki/economia)` vira link.
3. Adicione o post no topo da lista de `indice.json`:

```json
{
  "slug": "2026-12-05-evento-de-natal",
  "titulo": "Evento de Natal",
  "data": "2026-12-05",
  "tipo": "evento",
  "resumo": "Uma ou duas frases que aparecem no cartão da lista.",
  "tags": ["Evento", "Crates"]
}
```

- `slug`: o nome do arquivo, sem o `.md`.
- `data`: no formato `AAAA-MM-DD`. A lista é ordenada por ela.
- `tipo`: `atualizacao` (roxo), `comunidade` (verde), `evento` (amarelo) ou `aviso` (vermelho).
- `tags`: opcional. Mods ou sistemas mexidos.
- `"rascunho": true` esconde o post.

O post mais recente aparece numa faixa "Novidade" na página inicial por 15 dias.
