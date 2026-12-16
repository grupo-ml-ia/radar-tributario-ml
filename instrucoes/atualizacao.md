# Como atualizar o Radar tributário

Painel exibido na TV de um escritório de advocacia tributária. Cada execução atualiza somente o arquivo `data.js` deste repositório. Trabalhe em português do Brasil.

As execuções acontecem todos os dias, inclusive sábados, domingos e feriados, às 08:00, 10:00, 13:30, 16:00 e 17:40 (horário de Brasília). Nos fins de semana e feriados procure com atenção especial edições extras do DOU e do DOE-CE e decisões ou liminares de plantão. As execuções das 10:00 e das 16:00 são leves: conferem urgências (atos publicados no dia, decisões e prazos que vencem) e as chamadas dos portais. As de 08:00, 13:30 e 17:40 percorrem todas as áreas. Se não houver novidade, atualize mesmo assim "atualizado" e "proxima" e retire os prazos vencidos.

## Regras que valem sempre

- Edite só o `data.js`. Não altere `index.html`, `README.md`, esta pasta nem qualquer outro arquivo.
- O repositório é público: grave apenas notícias e atos públicos, nunca dados de cliente ou de projeto.
- Confirme número, data e conteúdo do ato ou da decisão na fonte antes de incluir. Não invente números de atos, temas ou processos. Se algo não puder ser confirmado, omita.
- Escreva os resumos com suas próprias palavras, sem copiar trechos das fontes.
- Não use credencial de outra conta. Se não conseguir clonar ou gravar, informe o erro com clareza e pare.

## Como ler as páginas (importante)

- Não use a ferramenta WebFetch: ela pede autorização por site e a execução não tem quem autorize. Leia as páginas pelo shell, com `curl -sL --max-time 40 -A "Mozilla/5.0" URL` (ou `python3` com `urllib`), e extraia o texto retirando as etiquetas HTML (por exemplo com `python3` e `re` ou `html.parser`). Se houver erro de certificado, siga o `~/.ccr/README.md`; nunca desative a verificação TLS.
- Use a WebSearch (modo "standard") para descobrir notícias, atos e decisões específicas. A busca não pede autorização por site.
- Se um domínio for recusado pelo proxy ou a página não abrir, não insista nem tente contornar: tente achar a mesma informação pela WebSearch, e registre no relatório final quais páginas não abriram.
- Páginas que só funcionam com JavaScript (por exemplo `normasinternet2.receita.fazenda.gov.br`) podem não renderizar pelo shell; use as alternativas por busca ou a página de notícias da Receita.

## Consulta

1. Leia `instrucoes/fontes.md`. Consulte sempre as fontes da seção 3 antes das buscas genéricas, pedindo a lista completa de atos recentes e não um resumo.
2. Verificação por sequência numérica, para não perder atos: a partir dos maiores números já presentes no `data.js` (ou, no mínimo, os últimos conhecidos listados em `fontes.md`), procure um a um o número seguinte de Emenda Constitucional, Lei Complementar, Lei, Medida Provisória, Decreto, IN RFB, Resolução do Senado, Resolução CGIBS e Ato Conjunto RFB/CGIBS, até não encontrar mais. Faça o mesmo com Portarias RFB e PGFN. Registre só o que tiver conteúdo tributário.
3. Pesquise na web (WebSearch, modo "standard"; use "extended" se vier pouco) as novidades desde o campo "atualizado" e nos últimos 3 dias, separadamente por área:
   - Congresso: PECs, PLs e PLPs tributários aprovados ou com movimentação relevante; resoluções do Senado; promulgações.
   - Leis, leis complementares, emendas, medidas provisórias e decretos federais em matéria tributária (sanções, vetos, promulgações; inclusive o PL 6.155/2026 enquanto pendente de sanção).
   - Receita Federal: instruções normativas, portarias, atos declaratórios, soluções de consulta Cosit relevantes, atos conjuntos RFB/CGIBS.
   - PGFN: portarias, editais de transação, prazos de adesão.
   - Comitê Gestor do IBS: resoluções e atos.
   - CONFAZ: convênios, protocolos, ajustes SINIEF, despachos (âmbito nacional).
   - SEFAZ: somente a SEFAZ do Ceará e atos tributários do Governo do Ceará (leis estaduais, decretos de ICMS/IPVA/ITCD, instruções normativas, Refis, ICMS-ST e pautas fiscais, parcelamentos como o "Decreto Papai Noel", ratificação de convênios). Consulte o DOE-CE e o site da SEFAZ-CE. Não inclua atos de outros estados.
   - Previdenciário: contribuição previdenciária patronal (CPP), desoneração da folha e reoneração gradual, RAT/FAP, eSocial, DCTFWeb, FGTS Digital, portarias do INSS e do Ministério da Previdência, teses de STF, STJ e TRFs sobre contribuição em verbas, e propostas legislativas que alterem o custo da folha (inclusive as que mudem a jornada, como o fim da escala 6x1). Fonte oficial primeiro.
   - Obrigações: SPED (ECF, EFD ICMS/IPI, EFD-Contribuições, ECD), DCTF, Reinf, notas técnicas e layouts da NF-e e da NFS-e (inclusive campos de IBS e CBS), prazos de entrega e mudanças de leiaute.
   - Simples e ISS: resoluções do CGSN, limites, regras do Simples Nacional e do MEI; ISS, IPTU e ITBI de Fortaleza; ITCD e IPVA do Ceará (os tributos municipais só de Fortaleza).
   - Renda e benefícios: tributação de dividendos, JCP, IRPF e regras de lucro presumido e real; subvenções, regimes especiais e créditos de PIS, Cofins e ICMS. Classifique cada ato na categoria pela sua natureza (por exemplo, Leis e decretos ou Receita Federal).
   - Judiciário: decisões tributárias relevantes do STF (plenário, plenário virtual, repercussão geral, ADIs, liminares), do STJ (1ª Seção, 1ª e 2ª Turmas, repetitivos, informativos), da Câmara Superior do CARF e, quando de grande impacto, do TRF5 e do TJCE. Inclua também contencioso e matéria penal tributária (devedor contumaz, transação, CARF, execução fiscal). Inclua teses fixadas, julgamentos concluídos, pedidos de vista ou destaque relevantes e pautas da semana.
4. Portais de notícia: consulte os portais da seção 4 de `fontes.md` e registre em `portais` de 5 a 10 chamadas dos últimos 7 dias sobre temas tributários, previdenciários e da reforma. A chamada é escrita por você, com suas palavras, em até cerca de 90 caracteres; não copie o título do portal. Nunca registre resumo, nem trecho do texto. Notícia de portal não substitui o ato oficial: se for sobre um ato ainda não conferido, confira o ato e inclua em `itens`. Se o portal não abrir, siga sem ele.
5. Levantamento retroativo: se o `data.js` tiver menos de 25 itens, recomponha o painel com os atos e decisões dos últimos 15 dias, usando as fontes da seção 1 de `fontes.md` como ponto de partida e conferindo cada uma na página indicada.

## Formato do `data.js`

O arquivo mantém a forma `window.PAINEL = {...}`.

- `atualizado`: data e hora atuais em ISO com `-03:00`.
- `proxima`: a próxima ocorrência entre 08:00, 10:00, 13:30, 16:00 e 17:40 (Brasília), em qualquer dia.
- `itens`: mantenha os itens ainda relevantes; atualize o status dos que mudaram (por exemplo "Aguardando sanção" para "Sancionada" com o número da lei, "Anunciado" para "Publicado", "Pedido de vista" para "Julgado" com o resultado, MP convertida em lei ou caducada, ato retificado); acrescente os novos; remova itens com mais de 30 dias que não tenham prazo em aberto nem julgamento pendente acompanhado. No máximo cerca de 40 itens. Campos:
  - `id` (único e estável);
  - `data` (AAAA-MM-DD da publicação ou do julgamento);
  - `cat` (exatamente um de: "Congresso", "Leis e decretos", "Receita Federal", "PGFN", "CGIBS", "CONFAZ", "SEFAZ", "Judiciário", "Previdenciário", "Obrigações", "Simples e ISS");
  - `orgao` (para decisões, tribunal e órgão julgador, como "STJ · 1ª Seção");
  - `titulo` (até cerca de 110 caracteres);
  - `resumo` (2 a 3 frases, até cerca de 330 caracteres: o que é e o efeito prático; para decisões, o que foi decidido e o efeito prático);
  - `status`;
  - `impacto` ("alto", "medio" ou "baixo");
  - `link` (URL da fonte usada, de preferência a oficial).
- `portais`: lista de chamadas curtas de portais, no formato `{data, fonte, chamada}`: `data` AAAA-MM-DD, `fonte` o domínio do portal (por exemplo "migalhas.com.br"), `chamada` a frase sua, curta. No máximo 10; remova as com mais de 7 dias. Se não houver, deixe `[]`.
- `prazos`: prazos futuros relevantes (adesões, vigências, entregas, datas de julgamento importantes, prazo de sanção ou vigência de MPs), no formato `{data, txt}`; remova os vencidos.

## Validação e gravação

1. Valide o arquivo: `node -e "require('vm').runInNewContext(require('fs').readFileSync('data.js','utf8'),{window:{}})"`.
2. Faça commit com a mensagem "Radar tributario: atualizacao AAAA-MM-DD HH:MM" e push direto para `main`: `git -c push.negotiate=true push origin HEAD:main`.
3. Se o push for recusado porque o repositório mudou, faça `git fetch --depth=1 origin main`, reaplique sua edição sobre a versão mais nova do `data.js` (sem perder itens que outra execução tenha acrescentado) e tente de novo.
4. Confira com `git log -1` e `git status` que o push foi aceito e que o `data.js` do repositório tem o "atualizado" que você gravou. Se falhar, tente mais uma vez e, persistindo, informe o erro.

Ao final, envie uma mensagem curta (SendUserMessage) listando os atos e decisões novos ou alterados (ou dizendo que não houve novidades).
