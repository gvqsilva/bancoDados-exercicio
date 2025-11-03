# catálogo-exercícios

Este repositório contém um catálogo estático de exercícios destinado a ser servido como um pequeno site estático (JSON) para consumo pelo aplicativo GymFlow.

Conteúdo
- `exercises.json` — catálogo de exercícios agrupados (nomes em português). Cada exercício inclui `id`, `name`, `muscle` e `videoUrl` (caminho relativo em `/exercises-catalog/videos/`).
- `meta.json` — versão leve e contagem usada pelo aplicativo para detectar atualizações.
- `videos/` — coloque seus arquivos `.mp4` aqui nomeados pelo id do exercício (por exemplo `ex_0101.mp4`).

Implantação na Vercel (recomendado)
1. Crie um novo repositório GitHub e envie o conteúdo desta pasta.
2. Na Vercel, clique em Importar Projeto → selecione o novo repositório.
3. Defina o Diretório Raiz como `/` (este repositório contém apenas o catálogo).
4. Nenhum comando de build é necessário — os arquivos são estáticos. Defina o Diretório de Saída como a raiz do projeto.

Observações
- O aplicativo espera arquivos de vídeo em `/exercises-catalog/videos/{id}.mp4` quando o catálogo é servido de uma raiz de domínio. Se você hospedar o catálogo na raiz de um projeto Vercel, os caminhos de vídeo serão resolvidos para `https://<seu-dominio-vercel>/exercises-catalog/videos/{id}.mp4`. Se você preferir que as URLs de vídeo estejam na raiz do projeto, atualize os valores `videoUrl` em `exercises.json` adequadamente.
- Se você quiser placeholders criados para cada id de vídeo (para que os caminhos existam antes de adicionar vídeos reais), me peça e eu gerar arquivos placeholder pequenos.

Contato
Se você quiser que eu: (A) crie placeholders para todos os vídeos, (B) gere `exercises.flat.json`, ou (C) prepare um README amigável ao GitHub com comandos push, me diga qual e eu farei.

# catálogo-exercícios (estático)

Este é um pequeno projeto de catálogo estático destinado a ser implantado na Vercel (ou qualquer host estático) para servir um catálogo JSON de exercícios de academia que o aplicativo GymFlow pode consumir.

Como funciona

- `exercises.json` contém o conjunto de dados completo mais `version` e `schemaVersion`.
- `meta.json` é um arquivo pequeno usado para verificar rapidamente se uma nova versão existe.
- `vercel.json` define cabeçalhos Cache-Control para que a Vercel sirva o JSON com cache CDN (s-maxage) enquanto permite que o aplicativo revalide frequentemente.

Implantação na Vercel (rápido)

1. Crie um novo repositório GitHub e envie esta pasta como raiz do repositório (ou uma subpasta).
2. Faça login na Vercel e crie um novo projeto -> Importar do GitHub e selecione este repositório.
3. Implante. Os arquivos JSON estarão disponíveis em `https://<seu-dominio-vercel>/exercises.json` e `/meta.json`.

Notas de integração (aplicativo móvel)

- O aplicativo móvel deve:
  1. Buscar `/meta.json` e comparar `version` com a versão local/seed.
  2. Se a `version` remota for mais nova, buscar `/exercises.json` e persistir (FileSystem ou AsyncStorage).
  3. Usar cópia em cache para `ExercisePicker` e fallback para seed empacotado se nenhuma cópia remota existir.

Cabeçalhos de cache em `vercel.json`

- `s-maxage=86400` (1 dia) significa que o CDN fará cache por 1 dia. `stale-while-revalidate` permite servir conteúdo obsoleto enquanto a revalidação de fundo ocorre.
- Ajuste esses valores com base na frequência que você planeja atualizar o catálogo.

Licença e imagens

- Este seed é conteúdo de exemplo. Se você adicionar imagens/GIFs, certifique-se de que possui ou tem licença para usá-las, ou hospede as suas próprias.

Próximos passos

- Edite `exercises.json` para adicionar/remover itens ou traduzir nomes/descrições.
- Opcionalmente hospede imagens em um CDN e adicione URLs aos campos `images[]`.
