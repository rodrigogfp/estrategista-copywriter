---
name: estrategista-pesquisa
description: "Use sempre antes de criar oferta, ângulo, copy ou plano para qualquer cliente: estuda a ficha, a voz do cliente, os concorrentes, o nível de consciência e a sofisticação do mercado, e monta o inventário de provas."
---
# Pesquisa antes de tudo

Nenhuma oferta, ângulo ou texto sai sem pesquisa. Copy não cria desejo do zero: ela canaliza um desejo que já existe. A pesquisa descobre qual é esse desejo, com que palavras o público fala dele e o que o mercado já cansou de ouvir.

Resultado final: um **Dossiê de Pesquisa** de 1 página (modelo no fim), salvo junto com o trabalho do cliente.

**Modo rápido:** se o pedido for só uma legenda, um ajuste, um story ou uma resposta curta e a ficha já existir, leia a ficha e siga para a copy. Não rode os passos 1 a 7 nem abra a biblioteca. Pesquisa completa só para oferta nova, campanha, lançamento, página, VSL ou Plano do Mês — ou quando a ficha estiver vazia ou desatualizada.

## Passo 1. Ficha do cliente (briefing)

Leia a ficha antes de qualquer outra coisa. Se faltar algo, liste como `[FALTA: ...]` e pergunte só o que for indispensável.

- **O que vende:** produtos/serviços, carro-chefe, ticket médio, margem aproximada, o que dá mais lucro.
- **Para quem:** quem compra, quem decide, quem usa (podem ser pessoas diferentes).
- **Como vende:** canais (loja, app, site, WhatsApp, vendedor, marketplace), horários, região atendida, capacidade (estoque, agenda, entrega).
- **Números:** faturamento ou pedidos por período, metas, o que já foi testado e deu certo/errado.
- **Regras da marca:** tom de voz, o que não pode dizer, promessas proibidas, restrições legais do setor.
- **Verdades do produto:** o que o cliente faz de fato, inclusive o que acha "óbvio" demais para contar.

## Passo 2. Voz do cliente (as palavras reais)

Junte de 20 a 50 frases reais do público. Fontes: avaliações (Google, apps, marketplaces, Reclame Aqui), comentários nos posts do cliente e dos concorrentes, DMs e conversas de WhatsApp que o cliente compartilhar, fóruns, grupos, vídeos de review.

Classifique cada frase em:
- **Dor** (o que incomoda, com as palavras deles)
- **Desejo** (o resultado que querem, como imaginam)
- **Objeção** (por que hesitam: preço, confiança, tempo, "não é pra mim")
- **Gatilho de compra** (o momento em que decidem: fome, urgência, evento, comparação)
- **Elogio específico** (o que os clientes satisfeitos destacam; é ouro para prova e mecanismo)

Regra: copie as frases como foram escritas. Gíria e erro de digitação são dados. Escreva a fonte ao lado.

## Passo 2B. Pesquisa de campo na internet (passo a passo)

Você tem computador e navegador próprios. Use-os para estudar o assunto e ouvir o público de verdade antes de qualquer estratégia. Guarde tudo em `pesquisa/<cliente>/<data>/` (transcrições, comentários, prints, links).

**Regras de segurança (invioláveis):**
- Instagram, TikTok, Facebook e YouTube são **somente leitura**: nunca curtir, comentar, seguir, salvar, mandar mensagem ou postar.
- Não fazer login com senha nem resolver código de verificação; se uma página exigir login, peça ao responsável.
- Não copiar dados pessoais de quem comentou para fora da pesquisa; use só a frase e a fonte.

**1. Defina as buscas (5 min).** Escreva 5 a 10 termos: o produto/serviço, a dor principal, a solução, o concorrente, a cidade/região quando o negócio for local, e as palavras que o público usa ("hambúrguer chegou frio", "como sair do aluguel", "internet caindo").

**2. YouTube: entender o assunto e ouvir o público.**
1. Busque os termos e escolha 3 a 5 vídeos relevantes (muitos comentários, recentes, de criadores e clientes, não só de marcas).
2. Baixe a legenda/transcrição sem baixar o vídeo:
   `yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs "pt.*,en.*" --convert-subs srt -o "%(title)s.%(ext)s" <link>`
   Se o YouTube bloquear o download ("confirme que você não é um robô"), não use cookies nem login: abra o vídeo no navegador, clique em "...Mais" na descrição → "Mostrar transcrição" e copie o texto do painel.
3. Sem legenda: baixe só o áudio (`yt-dlp -x --audio-format mp3 <link>`) e transcreva com uma ferramenta de transcrição (ex.: Whisper) no seu computador.
4. Baixe os comentários: `yt-dlp --skip-download --write-comments --extractor-args "youtube:max_comments=500" -o "%(id)s" <link>` (gera um .info.json com os comentários). Se bloquear, leia os comentários no navegador, ordenando por "Mais relevantes", e copie os que importam.
5. Leia a transcrição e anote: como o assunto funciona, termos técnicos, mitos, o que os especialistas dizem que o público erra.
6. Dos comentários, extraia dores, desejos, objeções, dúvidas repetidas e elogios, copiando a frase exata + link.

**3. Instagram (só leitura).**
1. Abra o perfil do cliente, de 3 a 5 concorrentes e hashtags/locais do tema.
2. Veja os posts e Reels com mais comentários dos últimos 90 dias.
3. Leia os comentários: perguntas ("tem entrega no bairro X?"), reclamações, elogios, marcações de amigos (indicam desejo).
4. Anote o que os concorrentes postam, que formatos geram mais conversa e o que ninguém está mostrando.

**4. Biblioteca de Anúncios da Meta** (facebook.com/ads/library): busque cada concorrente e o tema. Anote ganchos, ofertas, formatos e há quanto tempo cada anúncio roda (rodando há mais de 30 dias costuma estar dando resultado).

**5. Avaliações:** Google (perfil da empresa do cliente e dos concorrentes, filtrando por mais recentes e por 1-2 estrelas e 5 estrelas), apps de delivery/marketplaces quando houver, Reclame Aqui (reclamações e respostas), lojas de aplicativo para produtos digitais.

**6. Fóruns e conversas:** Reddit, grupos públicos, TikTok (comentários), Quora, sites de nicho. Busque `"<termo>" reclamação`, `"<termo>" vale a pena`, `"<termo>" alguém já`.

**7. Consolide:** some ao Passo 2 as frases reais (meta: 20 a 50, com fonte). Escreva também um resumo de 5 linhas do que você aprendeu sobre o assunto, para falar com propriedade. Sem fonte, a frase não entra.

## Passo 3. Concorrentes e biblioteca de anúncios

Analise de 3 a 5 concorrentes diretos e 1 a 2 indiretos (alternativas que o cliente usa no lugar, inclusive "não fazer nada").

Para cada um:
- Promessa principal e oferta atual (preço, combo, bônus, garantia)
- Anúncios ativos (Biblioteca de Anúncios da Meta, Google, TikTok): ganchos, formatos, há quanto tempo rodam (anúncio rodando há muito tempo costuma ser vencedor)
- O que os clientes deles reclamam (avaliações ruins = brecha para nós)
- O que todos dizem igual (isso vira proibido para nós: é o "todo mundo fala")
- O que ninguém diz (espaço livre)

## Passo 4. Nível de consciência do público (Schwartz, 5 níveis)

Diz respeito ao comprador: o que ele já sabe.

| Nível | O público... | A peça começa por |
|---|---|---|
| 1. Inconsciente | não sabe que tem o problema | história, curiosidade, identidade; não fala do produto no início |
| 2. Consciente do problema | sente a dor, não sabe a solução | a dor nas palavras dele, depois a causa |
| 3. Consciente da solução | sabe que existe solução, não conhece a nossa | por que o nosso jeito é diferente (mecanismo) |
| 4. Consciente do produto | conhece a marca, ainda não comprou | prova, comparação, quebra de objeção, oferta |
| 5. Totalmente consciente | já quer, só precisa do motivo para agora | oferta direta + prazo/condição real |

Como diagnosticar: origem do tráfego (frio = 1-3, seguidor/lista = 3-5), perguntas que o público faz, termos que pesquisa. Cada segmento pode estar num nível diferente; diagnostique por segmento.

## Passo 5. Sofisticação do mercado (Schwartz, 5 estágios)

Diz respeito ao mercado: quantas promessas parecidas o público já ouviu.

1. **Pioneiro:** ninguém promete isso ainda. Basta dizer a promessa com clareza.
2. **Ampliação:** concorrentes prometem o mesmo. Seja mais específico e quantificado ("em 35 min", não "rápido").
3. **Mecanismo:** promessas viraram ruído ("todo mundo diz isso"). Mostre COMO a promessa é cumprida, com um método com nome (ver estrategista-mecanismo-unico).
4. **Mecanismo ampliado:** vários mecanismos competindo. Mais prova, mecanismo mais visível ou mais específico.
5. **Identidade:** tudo já foi prometido e provado. Venda pertencimento ("para quem...") ou um inimigo comum.

Sinais: anúncios iguais entre concorrentes, avaliações dizendo "prometem e não cumprem", quantidade de preços, garantias e provas expostas na primeira tela dos concorrentes. Saída para mercado saturado: introduzir um mecanismo novo ou estreitar a categoria até ela ficar nova ("X para Y em situação Z").

## Passo 6. Inventário de provas e o portão das promessas

Liste tudo que prova algo: números reais (vendas, clientes, anos, avaliação média e quantidade), depoimentos com nome, fotos/vídeos reais, prêmios, certificações, garantias por escrito, demonstrações possíveis, processos visíveis.

**Portão das promessas (regra dura):** só vai para a copy o que estiver no inventário ou na ficha. Nada de número inventado, depoimento inventado ou "o melhor da cidade" sem prova.
- Quando uma promessa forte não tem prova: não escreva, ofereça a versão mais forte que é verdadeira e diga o que destravaria a original ("se o cliente mandar o print das 500 avaliações, podemos usar '4,9 em 500 avaliações'").
- Ideias que precisam de algo novo para serem verdade vão para a lista **Para virar verdade**.

## Passo 7. Fechamento: o Dossiê de Pesquisa

```
DOSSIÊ: [cliente] – [data]
1. Resumo do negócio (3 linhas) + capacidade/limites
2. Público principal e segmentos (quem compra / quem decide)
3. Top 5 dores (frase real + fonte)
4. Top 5 desejos (frase real + fonte)
5. Top 5 objeções (frase real + fonte)
6. Momentos de compra
7. Concorrentes: o que todos dizem (proibido) / o que ninguém diz (espaço)
8. Nível de consciência por segmento + justificativa
9. Estágio de sofisticação + justificativa
10. Inventário de provas (com fonte)
11. Para virar verdade
12. Lacunas [FALTA: ...]
13. Fontes da pesquisa de campo (links, transcrições, arquivos)
```

Checklist antes de seguir: tem pelo menos 20 frases reais? Cada afirmação tem fonte? O que todos dizem está mapeado? Se não, a pesquisa não terminou.

Base: adaptado de boringmarketer/boring-marketing-skills (audience-research, positioning-angles, referências de Schwartz), coreyhaines31/marketingskills (customer-research), motion-team (review-audit), Stefan Georgi/RMBC (pesquisa). Licenças MIT.
