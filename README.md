# 11 em Ponto

O radar semanal de cultura, tendências e oportunidades da 11ag. Uso interno.

Site estático publicado no Vercel (time 11ag). Não tem build: o Vercel serve os arquivos como estão.

- `index.html`: a página (edição, matérias por `#AAAA-MM-DD-sN`, arquivo).
- `data/db.json`: todo o conteúdo, em coleções `editions`, `materias`, `prompts`, `config`. Mesmo formato do banco do artifact.
- `_blob/`: imagens e vídeos, referenciados no JSON como `/_blob/<nome>.<ext>`.

Publicar uma edição nova = atualizar `data/db.json`, adicionar as mídias em `_blob/` e dar push na `main`. Quem faz isso toda segunda é a tarefa agendada "11 em Ponto (newsletter semanal)".
