# Link da bio do Azor - Getearia

Página: https://bio.getearia.com.br/ (desde 09/12/2026; o endereço antigo https://getearia.github.io/ redireciona para ele, com o caminho e o ?v=. Domínio próprio do GitHub Pages: registro `bio` CNAME → `getearia.github.io` na Cloudflare, só DNS/nuvem cinza; o domínio fica nas configurações do Pages, não num arquivo CNAME, porque a publicação é por Actions. Repositório público `Getearia/getearia.github.io`, da organização Getearia, para o endereço não mostrar o usuário pessoal do GitHub).

O que ela mostra:
- os botões do YouTube e do TikTok, que abrem os apps;
- os links fixados à mão (`links.json`);
- o vídeo novo, os Shorts recentes e mais vídeos do canal (`videos.json`).

O `videos.json` se atualiza sozinho: a cada 30 min, o GitHub lê o feed do canal (`atualizar.py`, rodado pelo `.github/workflows/publicar.yml`) e republica a página quando aparece vídeo novo.
Na prática o GitHub roda essa checagem só 2-3 vezes por dia; por isso, desde 09/12/2026, a página também pergunta os vídeos ao serviço `bio-feed` da Cloudflare (pasta `ferramentas/bio-feed`) quando abre, e o vídeo novo aparece em até ~10 min. Se o serviço falhar, fica o `videos.json`.

Os links de vídeo passam pela página https://bio.getearia.com.br/yt/, que abre o app do YouTube em vez do navegador do Instagram.

## Fixar um link no topo
```
python adicionar.py <link do YouTube ou do TikTok> [--etiqueta "Vídeo novo"] [--titulo "..."]
python adicionar.py --listar
python adicionar.py --remover 1
```
Ele grava o `links.json`, faz o commit e o push. A página muda em 1 a 2 minutos.

## Página que abre o app do YouTube
`yt/index.html` (https://bio.getearia.com.br/yt/?v=ID, ?s=ID, ?c=@canal). É a mesma página do antigo `duugagno/yt`, que continua no ar só para os links de story já postados.
