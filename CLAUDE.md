# Wood Stone – App de Medidas (Job sheet, só PEDRA)

Criador: Estevam Yury (Curitiba, Brasil; fala português do Brasil). Usado em celulares pela equipe da Wood Stone (marmoraria, Orlando FL). Publicado no GitHub Pages.

## Regras de trabalho
1. Verdade antes de ajuda: se não tiver certeza, diga. Não invente preço, função de biblioteca, número ou fonte. Confira o código/catálogo antes de afirmar algo sobre ele.
2. Responda ao Yury em português do Brasil.
3. Tudo que o cliente ou a equipe vê fica em 3 idiomas: inglês, espanhol latino ("topes", não "encimeras") e português. Idioma automático pelo celular (navigator.language), com bandeiras redondas para trocar.
4. Medidas em polegadas; espessura da chapa em cm. Estimativa nunca substitui conferência antes de cortar.
5. Arquivo único: index.html com CSS + JS puro + SVG inline. Sem servidor, sem framework. Rodapé: versão + "Created by Estevam Yury / Criado por Estevam Yury". Aumente a versão a cada mudança.
6. Arquivos com nomes únicos (celular renomeia repetidos com "(1)"). Vídeo novo = nome de arquivo novo (cache).
7. Um repositório por app instalável (PWA); dois apps no mesmo repositório geram ícone duplicado.
8. Antes de commitar: rodar no Chromium/Playwright, sem erros no console, e testar o fluxo alterado. Commitar direto no main publica na hora: prefira uma branch e avisar o Yury antes de juntar.
9. Preço NÃO fica neste app (outro app de orçamento calcula). Os preços wholesale do array CAT são de uso interno: nunca mostrar na tela nem no PDF do cliente.
10. Mantenha o fluxo SIMPLES: bancada reta ou em L + campos de cuba/fogão. A versão com peças em posição X/Y livre foi rejeitada pela equipe. Não reintroduzir.

## Regras técnicas
- Convenção do L: A = comprimento externo do topo; B = comprimento externo total do braço lateral (inclui a profundidade d); d = profundidade do braço A; dB = profundidade do braço B (vazio = d); braço B à direita. Internas: A−dB e B−d. O L é uma peça única, sem emenda.
- Chapas: super jumbo 138x79 e jumbo 127x64. Perda: quartzo 0,5" por lado, granito 1". Rotação só se a pedra não tiver veio. L alocado pela caixa envolvente, reaproveitando o recorte. A empresa compra chapa inteira.
- Padrões: cozinha 24" + overhang 1½" = 25½"; vanity 21" + 1½" = 22½". Backsplash padrão 4".
- Cubas de banheiro: 16x11 (recorte 15x10, recuo 5¼") e 18x13 (recorte 17x12, recuo 4¼"), ou manual.
- Quantidade: Q(v) multiplica bancadas, peças e chapas.
- Estado em localStorage `ws5`. Código de dados dentro do PDF (abas Rascunho/Empresa) e no campo "Ou cole o código": `WSDATA1|tamanho|checksum|base64url(JSON {v:1,app,t,S:{V,C,X,lang}})|END`. Mudanças em S devem continuar compatíveis com PDFs v3.7+ (usar migrate() com valores padrão).
- PDF: impressão do navegador. Não usar break-inside em .card (gerava 1ª página em branco); só em .pc, tr, svg.
- pdf.js 3.11.174 (pdf.min.js e pdf.worker.min.js) fica na mesma pasta do index.html.

## Erros já corrigidos (não repetir)
PDF com 1ª página em branco; desenho minúsculo (cada peça tem escala própria); 3D sumiu da aba Empresa; afirmar que "Calacatta Fiona" estava no catálogo (não está); som grave de vídeo inaudível no celular; nome de vídeo preso no cache.

## Pendências
Acabamento de bordas (F/W) + observações; asterisco em campo condicional; textura de Calacatta Fiona; linhas de medida interna do L; testar carregamento de PDF no Android; integração com o estoque.
