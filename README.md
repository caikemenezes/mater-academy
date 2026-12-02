# Mater Academy

Plataforma de estudos que organiza a minha formação em engenharia de IA aplicada: uma trilha de 9 fases (da IA ao desenvolvimento full stack e à cibersegurança), com aulas, anotações, entregas e timer de foco. O progresso sincroniza entre o computador e o celular.

**Demo:** https://caikemenezes.github.io/mater-academy/

## O que ela faz

- **Trilha em fases:** cada fase tem módulos, e cada módulo tem roteiro de aulas, prática e uma entrega com checklist.
- **Aulas em sequência:** vídeos do YouTube organizados por módulo, com progresso marcado.
- **Bloco de notas por aula**, exportável em Markdown.
- **Timer de estudo** (foco e pausa), minutos da semana e sequência de dias.
- **Tema claro e escuro.**
- **Sincronização entre aparelhos** via Supabase, com login por link no e-mail.
- **Backup** do progresso em arquivo JSON.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Interface | HTML, CSS e JavaScript puro (ES Modules), sem framework e sem build |
| Estado local | `localStorage` |
| Nuvem | Supabase (PostgreSQL + autenticação por link mágico) |
| Segurança | Row Level Security: cada usuário só lê e grava a própria linha |
| Vídeos | Integração com o YouTube (`js/youtube.js`) |
| App instalável | Web App Manifest |
| Hospedagem | GitHub Pages |

## Estrutura

```
index.html        página única
css/style.css     estilos e temas
js/data.js        grade: fases, módulos, roteiros e entregas
js/store.js       estado, progresso, timer e sincronização com o Supabase
js/youtube.js     leitura de vídeos e playlists
js/app.js         telas e navegação
```

A chave do Supabase que aparece no código é a chave pública (`anon`), feita para ficar no navegador. Quem protege os dados é o Row Level Security da tabela.

## Como rodar localmente

```bash
npx serve .
# abra http://localhost:3000
```
