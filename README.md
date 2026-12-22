# Hospedar bot Discord Python grátis: dá para rodar 24/7 sem cartão? Qual plano escolher e quanto custa no primeiro ano? (com tabela de planos e erros comuns)

O plano gratuito do Bot-Hosting.net roda um bot discord.py 24 horas por dia com 256 MB de RAM e sem cartão de crédito. Um bot de moderação, cargos e tickets raramente passa de 100 MB, então 256 MB costumam bastar.

O preço é zero, mas a renovação é manual, a cada 4 dias, pelo painel. Quem esquece tem o servidor suspenso. Se você quer parar de lembrar dessa data e ter mais folga de memória, o Starter+ custa US$ 3,39/mês ou US$ 33,90/ano (dez meses pagos por doze).

> **Se você quer decidir rápido:** comece no plano grátis (256 MB, US$ 0, sem cartão). Ele cobre bots pequenos e médios. Migre para o Starter+ (US$ 3,39/mês) só se o bot passar de 100–120 MB, precisar de mais de uma implantação ou se a renovação a cada 4 dias já tiver falhado. 👉 [Criar o servidor grátis no Bot-Hosting.net](https://bot-hosting.net/pt-BR/login?aff=vipgo)

## Tabela de planos do Bot-Hosting.net (preços conferidos em dezembro de 2026)

A página de preços lista 7 planos, de Free a Enterprise. Os que têm preço e configuração públicos aparecem abaixo. Valores em dólar americano, sem impostos; a conversão para real depende do câmbio e do meio de pagamento (cartão ou cripto).

| Plano | RAM / CPU | Disco | Implantações | Preço | Contratar |
| --- | --- | --- | --- | --- | --- |
| Free | 256 MB / 25% | 512 MB | 1 | US$ 0, renovação manual a cada 4 dias | [Começar grátis](https://bot-hosting.net/pt-BR/login?aff=vipgo) |
| Starter | 1 GB / 50% | não detalhado | 2 | a partir de US$ 2,29/mês* | [Ver preço no site](https://bot-hosting.net/pt-BR/pricing?aff=vipgo) |
| Starter+ | 2 GB / 100% | 8 GB | 4 | US$ 3,39/mês ou US$ 33,90/ano | [Assinar o Starter+](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo) |
| Pro | 8 GB / 250% | 25 GB | 12 | US$ 8,99/mês ou US$ 89,90/ano | [Ver o Pro](https://bot-hosting.net/pt-BR/pricing?aff=vipgo) |
| Enterprise / Custom | até 20 GB (Enterprise) | sob consulta | sob consulta | sob consulta | [Ver condições](https://bot-hosting.net/pt-BR/pricing?aff=vipgo) |

Os recursos são um pool compartilhado entre as implantações do plano: no Starter+ você divide os 2 GB e as 4 implantações como quiser, em vez de ter um tamanho fixo por bot. O plano anual cobra 10 meses por 12; a página não indica reajuste na renovação.

*US$ 2,29 é o preço inicial de plano pago exibido no topo da página oficial. A configuração de 1 GB, 50% de CPU e 2 implantações é a divulgada para o Starter em avaliação publicada em novembro de 2026. Os planos intermediários não detalhados aqui ficam entre o Starter+ e o Enterprise, com preço exibido apenas no painel ou sob consulta.

## O plano grátis roda um bot Python 24/7 de verdade?

Roda. O processo fica em um contêiner isolado com conexão de saída para o gateway do Discord, e o serviço reinicia sozinho se o bot cair. Não existe modo de repouso nem necessidade de `keep_alive` (aquele servidor Flask com uptime pinger que se usa em outras hospedagens só gasta RAM aqui).

O plano grátis fica online o tempo todo. O que pesa é a renovação manual a cada 4 dias. Se você esquece, o servidor é suspenso e passa por um período de carência; o prazo exato de exclusão não está detalhado na página de preços, então mantenha o código em um repositório Git.

## As letras miúdas do plano grátis

**Renovação manual a cada 4 dias.** Não há botão de renovação automática no Free. É o preço que se paga em tempo.

**Um deploy por conta.** O plano grátis permite uma implantação. Para um bot e um bot de testes ao mesmo tempo, o Starter+ (4 implantações) é o menor plano que resolve.

**Backup de 1 em 1 hora, com 24 horas de histórico.** No Free, o backup não cobre uma semana. Se você não usa Git, um erro de deploy pode custar o código do dia anterior. O Starter+ sobe para backup a cada 15 minutos com 7 dias de histórico. O Pro faz backup a cada minuto com 30 dias.

**Nodes cheios.** Quando todos os servidores gratuitos estão ocupados, a criação de novas implantações Free fica pausada por alguns dias. As implantações que já existem continuam rodando. Se você está começando, pode precisar tentar de novo mais tarde.

**Sem SLA no grátis.** O plano gratuito não tem garantia de uptime. Para um bot de comunidade pequeno, tudo bem; para algo que não pode cair, um plano pago é mais seguro.

## Como colocar seu bot discord.py no ar

1. Crie a aplicação no portal de desenvolvedores do Discord, adicione um bot e copie o token.
2. Crie a conta no Bot-Hosting.net (sem cartão) e escolha Python como runtime.
3. Envie o código por GitHub, arquivo .zip ou SFTP. O ponto de entrada precisa estar claro: `main.py` ou `bot.py` na raiz.
4. Coloque o token em uma variável de ambiente chamada `DISCORD_TOKEN`. Nunca no código.
5. Defina o comando de instalação (`pip install -r requirements.txt`) e o de inicialização (`python3 -u bot.py`).
6. Inicie e acompanhe o console ao vivo.

O `requirements.txt` deve fixar as versões: `discord.py>=2.4.0` evita que um upgrade quebre o login. O `-u` no comando de inicialização desativa o buffer do Python e faz os `print()` aparecerem na hora no console.

👉 [Criar a conta e subir o primeiro bot grátis](https://bot-hosting.net/pt-BR/login?aff=vipgo)

## Os dois erros que mais derrubam bot Python

**Token inválido (`Improper token` ou `TOKEN_INVALID`).** Quase sempre é um token regenerado no portal do Discord que não foi atualizado na variável de ambiente, ou um espaço ou aspas sobrando na hora de colar. Copie de novo, sem espaço no fim. O Bot-Hosting.net tem um botão "Ask AI" que lê o console e explica a falha em vez de só mostrar o traceback.

**`PrivilegedIntentsRequired`.** O código pede uma intent privilegiada (Message Content, Server Members ou Presence) que não está ligada no portal do Discord, na aba Bot. Ligar no código não basta; o interruptor no portal precisa estar ativo. Depois de ligar, reinicie o bot pelo painel.

## Quando vale sair do plano grátis

Fique no Free enquanto o bot couber em 256 MB e uma implantação. Bots de moderação, cargos, tickets e boas-vindas normalmente cabem.

Considere o Starter+ (US$ 3,39/mês) se o bot passa de 100–120 MB em uso normal (cogs pesados, cache de mensagens, Pillow, processamento de imagem), se você quer um bot de testes separado do principal, se a renovação a cada 4 dias já virou esquecimento recorrente ou se quer backup de 15 em 15 minutos em vez de 1 em 1 hora.

O Pro (US$ 8,99/mês) faz sentido para bot de música com muitas conexões de voz, bots que carregam modelos de IA ou frotas com mais de 4 implantações. Para um bot de comunidade médio, os 8 GB e as 12 implantações do Pro são mais do que o necessário.

## Grátis vs. pago: quanto custa no primeiro ano e depois

O Free custa US$ 0 para sempre, desde que você renove. O custo real é o tempo de lembrar a renovação a cada 4 dias.

O Starter+ no plano anual sai por US$ 33,90 no primeiro ano e US$ 33,90 no segundo, se o preço não mudar (a página não indica reajuste). No mensal, são US$ 3,39 × 12 = US$ 40,68 por ano. A diferença entre mensal e anual é de US$ 6,78, ou dois meses.

O Pro anual custa US$ 89,90/ano; no mensal, US$ 8,99 × 12 = US$ 107,88. A economia anual é de US$ 17,98.

Para um bot pequeno, o Free resolve. Para quem já teve o bot suspenso por esquecer a renovação, o Starter+ anual custa menos de US$ 3 por mês e elimina o lembrete.

## Alternativas gratuitas: o que muda

Se o critério é só "grátis", outras opções existem e a diferença está na renovação e no disco. Valores publicados pelas respectivas páginas de preço:

- Daki: 512 MB de RAM, 1 GB de disco, renovação assistindo a anúncios (cada anúncio de cerca de 2 minutos adiciona 3 dias, até 2 por dia e 30 dias acumulados). Só Node.js e Python.
- FadeHost: 256 MB de RAM, 3 GB de disco, sem renovação.
- HOKAS: 256 MB de RAM, 512 MB de disco, renovação por verificação rápida.
- ACLClouds: 315 MB de RAM, 715 MB de disco, renovação manual e gratuita a cada 4 dias.

O Bot-Hosting.net fica no meio: mesma frequência de renovação do ACLClouds, menos disco que o FadeHost, mas com backup horário e ferramentas (console, Ask AI, bancos de dados com um clique) que os planos gratuitos mais enxutos não têm. Se o seu bot precisa de muito disco para arquivos, o FadeHost leva vantagem; se você quer 512 MB de RAM e aceita ver anúncios, o Daki oferece o dobro de memória.

## Perguntas frequentes

**Preciso de cartão de crédito para o plano grátis?**
Não. O cadastro é feito sem cartão. A renovação a cada 4 dias também é gratuita, feita pelo painel.

**O bot fica online 24/7 no plano grátis?**
Fica, enquanto houver tempo de execução. Como a renovação é manual a cada 4 dias, na prática você precisa entrar no painel nesse intervalo. Não há garantia de uptime no Free.

**Posso hospedar um bot de música?**
Sim. O Bot-Hosting.net oferece Lavalink como serviço de um clique; para o seu próprio bot, instale as dependências de áudio via `requirements.txt`. No Free, 256 MB dá para testar; para tocar em vários servidores ao mesmo tempo, um plano pago com mais RAM é mais seguro.

**Qual versão do Python roda?**
O Bot-Hosting.net oferece runtime Python; a versão atual aparece nas opções do painel ao criar o deployment. Se o seu bot exige uma versão específica, confira as opções antes de subir.

**Posso usar banco de dados?**
Sim. MySQL, PostgreSQL, MongoDB e Redis podem ser criados com um clique no mesmo projeto. O custo e os limites de cada banco aparecem no painel; para dados que precisam sobreviver a um deploy, um banco gerenciado é mais seguro do que um arquivo SQLite no disco do bot.

**Preciso de keep_alive ou de um servidor web para o bot não dormir?**
Não. O processo roda nativo e reinicia sozinho. Um `keep_alive.py` com Flask só consome RAM e adiciona superfície de ataque.

**Posso usar um repositório privado do GitHub?**
Sim. Conecte a conta do GitHub e escolha o repositório; o Bot-Hosting.net busca o código a cada deploy.

**O que acontece se eu esquecer de renovar?**
O servidor é suspenso. Há um período de carência para renovar, mas o prazo exato de exclusão não está detalhado na página de preços. Mantenha o código no Git.

## Qual plano escolher no fim

Comece no Free. Ele cobre um bot discord.py de utilidade, não pede cartão e não tem prazo de expiração enquanto você renovar.

Só mude de plano em três situações: o bot passa de 100–120 MB, você precisa de mais de uma implantação, ou a renovação a cada 4 dias já falhou uma vez. Nesses casos, o Starter+ anual (US$ 33,90) é o menor passo que resolve as três coisas de uma vez.

Antes de assinar, confirme no painel o preço em dólar com o imposto do seu país (a página mostra sem impostos) e se o método de pagamento disponível para você é cartão ou cripto. O plano grátis não exige nenhum dos dois. 👉 [Começar pelo plano grátis do Bot-Hosting.net](https://bot-hosting.net/pt-BR/login?aff=vipgo)
