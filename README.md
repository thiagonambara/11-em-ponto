# 11 em Ponto

O radar semanal de cultura, tendências e oportunidades da 11ag. Uso interno.

Site estático publicado no Vercel (time 11ag). Não tem build: o Vercel serve os arquivos como estão.

- `index.html`: a página (edição, matérias por `#AAAA-MM-DD-sN`, arquivo).
- `data/db.json`: todo o conteúdo, em coleções `editions`, `materias`, `prompts`, `config`. Mesmo formato do banco do artifact.
- `_blob/`: imagens e vídeos, referenciados no JSON como `/_blob/<nome>.<ext>`.

Publicar uma edição nova = atualizar `data/db.json`, adicionar as mídias em `_blob/` e dar push na `main`. Quem faz isso toda segunda é a tarefa agendada "11 em Ponto (newsletter semanal)".

## Marco v0 (10 dez 2026)

Estrutura padrão da página, nesta ordem: header fixo (logo com ponteiros, slogan, edição + período, "Arquivo ↓") · título + manchete + período + botão · capa estática com legenda e rótulo de IA · 5 sinais (imagem, força, clientes, "Ler a matéria →", fontes) · Radar com foto real (sinal pequeno, saturação, ativação) · Da Mesa (refs do Repositório Criativo, se a edição tiver `mesa`) · Oportunidades por cliente · Arquivo · rodapé. Matéria por sinal em `#AAAA-MM-DD-sN`.

Referência: branch `v0` no GitHub (congelada) e versão `1796939846-1c85` do artifact. Mudança de estrutura só com pedido do Thiago; o agente semanal mexe só em `data/db.json` e `_blob/`.
