# cat-daily

Checklist diário dos cuidados do Juca e da Star, para a cuidadora abrir no celular.

**Página:** https://luisalbino.github.io/cat-daily/

- Um único `index.html` — HTML, CSS e JS inline. Sem build, sem dependência.
- As marcações ficam no `localStorage` do navegador e zeram sozinhas na virada do dia.
- Para mudar a lista: edite os `<li>` em `index.html` e acrescente o `data-id` novo no array `ITEMS` do `<script>`.
- Autoteste da lógica de reset e do limite de treats: abra `index.html?selftest` e veja o console.
