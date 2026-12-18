# 🎁 Sorteio de Amigo Secreto

Site estático (um único `index.html`, sem dependências) para sortear amigo secreto.

## Como funciona

1. Cole os nomes dos participantes, um por linha.
2. (Opcional) Adicione restrições no formato `Ana > Bruno` — Ana não pode tirar Bruno.
   Ninguém tira a si mesmo, sempre.
3. Clique em **Sortear**.
4. Copie o link individual de cada pessoa e envie só para ela.
   Ao abrir o link, ela revela quem tirou — sem ver os outros resultados.

Tudo roda no navegador: nenhum dado é enviado para servidor algum.
Os nomes ficam salvos no navegador do organizador para facilitar o próximo sorteio.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `amigo-secreto`).
2. Envie o `index.html` para a branch `main`.
3. No repositório, vá em **Settings → Pages** e, em *Build and deployment*,
   escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`. Salve.
4. Em alguns minutos o site estará em
   `https://SEU-USUARIO.github.io/amigo-secreto/`.

Os links individuais gerados já apontam para o endereço onde o site estiver hospedado.
