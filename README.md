# startup-summit-2026

Programação do Startup Summit 2026 (Florianópolis, 26–28 de agosto) organizada por trilha e por horário.

**Página:** https://luisalbino.github.io/startup-summit-2026/

- Um único `index.html` — HTML, CSS e JS inline. Sem build, sem dependência.
- Duas visões: **por trilha** (cards agrupados por eixo temático) e **por horário** (tabela dia × palco).
- Filtros de dia, eixo e busca por título/palestrante; "Minha agenda" com estrelas, salvas no `localStorage` sob a chave `ss2026.mine`.
- A chave de cada sessão é `dia|hora|palco`, não o índice do array — reordenar ou editar a grade não embaralha o que já foi favoritado, e chaves de sessões removidas são descartadas na leitura.
- Autoteste da persistência (carga, chave órfã, JSON corrompido, gravação, unicidade das chaves): abra `index.html?selftest` e veja o console.
- Para mudar a grade: edite o array `S` no `<script>` — cada linha é `[dia, hora, palco, trilha, título, palestrantes, flags]`, com `flags` sendo `o` (abertura de trilha) ou `en` (sessão em inglês). As trilhas ficam em `TRACKS` e os eixos em `FAMILIES`.
- As datas do material de origem vinham como 26/07–28/07; aqui estão corrigidas para agosto.
