# myowlplanner.com

Site de divulgação do [My Owl Planner Lite](https://github.com/gabrielnecastro/my-owl-planner-lite), no ar em https://myowlplanner.com.
Páginas estáticas (HTML, CSS e JS no mesmo arquivo), em inglês e português, tema claro e escuro, sem dependências nem rastreamento.

## Arquivos
- `index.html`: a página principal
- `guia.html`: o guia (instalação passo a passo e cada funcionalidade do app)
- `img/`: prints do app (por idioma e tema), ícones e a imagem de compartilhamento (`og.png`, 1200×630)
- `robots.txt`, `sitemap.xml`: para os buscadores
- `CNAME`: sobra de quando o plano era usar o GitHub Pages (não é usado pela hospedagem)

O botão de download consulta a API do GitHub e aponta direto para o instalador da última release.
Sem release (ou sem internet), ele leva para a página de versões.

O app abre `guia.html#whats-new` no aviso de novidades depois de uma atualização, então essa seção precisa existir no guia.

## Ver localmente
Abra o `index.html` ou o `guia.html` no navegador. `?lang=pt` / `?lang=en` e `?theme=light` / `?theme=dark` forçam idioma e tema.

## Publicar
O site fica numa hospedagem própria. A publicação é automática: a cada Push na `main`, o GitHub Actions
(`.github/workflows/deploy.yml`) envia por FTPS (FTP com TLS) para a pasta `/apresentacao/` só os arquivos que mudaram.
Também dá para rodar na mão em **Actions → Publicar o site → Run workflow**.

O servidor, o usuário e a senha ficam nos segredos do repositório (`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`).
Não vão para o servidor: `README.md`, `.github/`, `.gitignore`, `.gitattributes` e `site-antigo/`.
