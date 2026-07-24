# cat-daily

Checklist dos cuidados do Juca e da Star, para a cuidadora abrir no celular.

**Página:** https://luisalbino.github.io/cat-daily/

- Um único `index.html` — HTML, CSS e JS inline. Sem build, sem dependência.
- 8 tarefas do dia: ficam no `localStorage` do navegador e zeram sozinhas na virada do dia.
- Petiscos: **2 no total para a estadia inteira** (não por dia) — o contador atravessa o reset diário de propósito. Cada treat serve os dois gatos, dividido no meio.
- Para mudar a lista: edite os `<li>` em `index.html` e acrescente o `data-id` novo no array `ITEMS` do `<script>`.
- Autoteste da lógica de reset, da cota de treats e do estado corrompido: abra `index.html?selftest` e veja o console.
