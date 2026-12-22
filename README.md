# AutoLegal — site

Landing page da AutoLegal (regularização de carros e motos antigos), feita pela Oquíron Digital.

- `index.html`: página principal (estilos e scripts no próprio arquivo).
- `assets/img/`: imagens em WebP (hero em 3 tamanhos, galeria, placas, opções do formulário), imagem de compartilhamento `og-autolegal.jpg` e ícone do iPhone.
- `assets/picape.mp4`: vídeo da Seção 03, com placas borradas (576×1024, 3,6 MB).
- `privacidade/`: Política de Privacidade.
- `404.html`: página de erro.

## Pendências

### Antes de publicar (cliente)
- [ ] Confirmar o número da OAB do Vlademir publicado no rodapé (OAB/SC 38.606, tirado do Cadastro Nacional dos Advogados em 22/12/2026).
- [x] Cliente pediu para não usar nenhuma informação do Lucas por enquanto; site mostra só o Vlademir (22/12/2026).
- [ ] Confirmar com o Vlademir se o uso do nome "AutoLegal" está ok perante a OAB/SC (o CNPJ é "Vlademir Bosco Sociedade Individual de Advocacia"; o Código de Ética pede o nome do advogado ou da sociedade + número da OAB na publicidade).
- [x] Política de Privacidade: controlador = Vlademir Bosco Sociedade Individual de Advocacia (CNPJ 62.440.618/0001-20), com a AutoLegal como marca.
- [ ] Quando a AutoLegal tiver CNPJ próprio: trocar o controlador e o CNPJ na Política de Privacidade.
- [ ] Advogado revisar e aprovar: Dúvidas frequentes, Cuidado com atalhos, Glossário do porta-luvas, Política de Privacidade.
- [x] Instagram @autolegaloficial no rodapé e no `sameAs` do Schema (22/12/2026).
- [x] Autorizações de imagem (Gigante, 3100, F1, placas, vídeo da picape amarela) — confirmadas em 22/12/2026.

### Rastreamento (fica para a fase de anúncios: falta criar a página do Facebook e a BM)
- [ ] Instalar GA4 (ID) e pixel da Meta (ID). O formulário já dispara `dataLayer.push({event:'lead_whatsapp'})` e `fbq('track','Lead')` ao enviar.
- [ ] Adicionar aviso de cookies junto com as tags.

### Mudança para o domínio autolegaloficial.com.br
- [x] Domínio registrado (DNS no Registro.br: a.auto.dns.br / b.auto.dns.br).
- [x] Arquivo `CNAME` com `autolegaloficial.com.br` criado.
- [ ] DNS no Registro.br: 4 registros A + 4 AAAA do GitHub Pages no domínio raiz e CNAME `www` → `oquirondigital.github.io`.
- [ ] GitHub › Settings › Pages: conferir o domínio e marcar "Enforce HTTPS" quando o certificado sair.
- [ ] **Remover `<meta name="robots" content="noindex,nofollow">`** do `index.html` e da `privacidade/index.html` depois que o cliente aprovar os textos e o uso do nome.
- [x] Endereços trocados para o domínio em `canonical`, `og:url`, `og:image` e Schema.
- [x] `robots.txt` e `sitemap.xml` criados.
- [ ] Cadastrar no Google Search Console (depois de remover o noindex).
- [ ] (Adiado) E-mail no domínio; por ora segue o Gmail.
- [ ] Rodar o PageSpeed Insights no domínio final.
- [ ] Testar a prévia do link no WhatsApp (pode ser preciso usar o depurador de compartilhamento da Meta para atualizar o cache).

### Operação
- [x] (49) 98412-0770 confirmado para atender os leads.
