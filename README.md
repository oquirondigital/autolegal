# AutoLegal — site

Landing page da AutoLegal (regularização de carros e motos antigos), feita pela Oquíron Digital.

- `index.html`: página principal (estilos e scripts no próprio arquivo).
- `assets/img/`: imagens em WebP (hero em 3 tamanhos, galeria, placas, opções do formulário), imagem de compartilhamento `og-autolegal.jpg` e ícone do iPhone.
- `assets/picape.mp4`: vídeo da Seção 03, com placas borradas (576×1024, 3,6 MB).
- `privacidade/`: Política de Privacidade.
- `404.html`: página de erro.

## Pendências

### Antes de publicar (cliente)
- [ ] Confirmar com os advogados os números da OAB já publicados no rodapé (Vlademir Bosco OAB/SC 38.606; Lucas Natal Guarda OAB/SC 33.685), tirados do Cadastro Nacional dos Advogados em 22/12/2026.
- [ ] Confirmar com o Vlademir se o uso do nome "AutoLegal" está ok perante a OAB/SC (o CNPJ é "Vlademir Bosco Sociedade Individual de Advocacia"; o Código de Ética pede o nome do advogado ou da sociedade + número da OAB na publicidade).
- [ ] Ajustar o controlador de dados na Política de Privacidade para a razão social (hoje diz "AutoLegal").
- [x] Lucas Natal Guarda é advogado (confirmado em 22/12/2026).
- [ ] Advogado revisar e aprovar: Dúvidas frequentes, Cuidado com atalhos, Glossário do porta-luvas, Política de Privacidade.
- [ ] Instagram: informar o @ para incluir link no rodapé e no `sameAs` do Schema.
- [x] Autorizações de imagem (Gigante, 3100, F1, placas, vídeo da picape amarela) — confirmadas em 22/12/2026.

### Rastreamento (antes dos anúncios)
- [ ] Instalar GA4 (ID) e pixel da Meta (ID). O formulário já dispara `dataLayer.push({event:'lead_whatsapp'})` e `fbq('track','Lead')` ao enviar.
- [ ] Adicionar aviso de cookies junto com as tags.

### Mudança para o domínio autolegaloficial.com.br
- [ ] Registrar o domínio no CNPJ do cliente (Registro.br).
- [ ] Criar o arquivo `CNAME` com `autolegaloficial.com.br` e configurar o DNS (registros A do GitHub Pages + CNAME do www).
- [ ] **Remover `<meta name="robots" content="noindex,nofollow">`** do `index.html` e da `privacidade/index.html`.
- [ ] Trocar `https://oquirondigital.github.io/autolegal/` pelo domínio novo em: `canonical`, `og:url`, `og:image` e Schema (`url`, `image`, `logo`).
- [ ] Criar `robots.txt` e `sitemap.xml` e cadastrar no Google Search Console.
- [ ] Criar e-mail contato@autolegaloficial.com.br e trocar o Gmail no rodapé, no Schema e na Política de Privacidade.
- [ ] Rodar o PageSpeed Insights no domínio final.
- [ ] Testar a prévia do link no WhatsApp (pode ser preciso usar o depurador de compartilhamento da Meta para atualizar o cache).

### Operação
- [ ] Confirmar que o (49) 98412-0770 é o número que atende os leads (ideal: WhatsApp Business com respostas rápidas).
