# Lázaro Queiroz

<p>Desde 2023, trabalho no <strong>UOL</strong> com publicidade digital. Parte do meu trabalho é criar anúncios interativos e cuidar do desempenho deles. Também desenvolvo ferramentas internas com TypeScript, Express e Next.js.</p>

<p>Antes de trabalhar com publicidade, fiz pesquisa em robótica e visão computacional na UNEB, onde me formei em Sistemas de Informação.</p>

<p><img src="https://skillicons.dev/icons?i=ts,js,react,vue,nextjs,nodejs,express,nestjs,postgres,supabase,aws,docker,wordpress&perline=7" alt="TypeScript, JavaScript, React, Vue, Next.js, Node.js, Express, NestJS, PostgreSQL, Supabase, AWS, Docker e WordPress"></p>

<h2>Projetos</h2>

<h3>Rifa online</h3>
<p><code>React</code> <code>TypeScript</code> <code>Supabase</code></p>
<p>Quem participa escolhe os números numa grade. Quem organiza acompanha as reservas e confirma os pagamentos pelo painel.</p>

<details>
<summary>Como trato as reservas</summary>
<p>Antes de abrir o formulário, verifico se algum dos números escolhidos já aparece como reservado ou pago na grade. A confirmação do pagamento fica a cargo de quem organiza a rifa.</p>
</details>

<h3><a href="https://github.com/lazaroq11/eccomerce_api">API de e-commerce</a></h3>
<p><code>NestJS</code> <code>Prisma</code> <code>PostgreSQL</code></p>
<p>Uma API de loja virtual com catálogo, carrinho, cupons e pedidos.</p>
<details><summary>Como calculo o valor do pedido</summary>
<p>No checkout, o <a href="https://github.com/lazaroq11/eccomerce_api/blob/master/src/orders/orders.service.ts">serviço de pedidos</a> verifica a disponibilidade antes de criar o pedido e usa os preços do catálogo para calcular o subtotal.</p>
<p>Se alguém pedir três unidades e só houver duas, a API responde com HTTP 400. Se o produto não existir, ela devolve 404.</p>
</details>

<h3>Currículo Studio</h3>
<p><code>JavaScript</code> <code>PDF.js</code> <code>Mammoth.js</code></p>
<p>Criei um editor para manter versões do currículo por vaga. Dá para importar um PDF ou Word, revisar o texto e acompanhar a prévia em A4 enquanto você edita.</p>
<details><summary>Como levar os currículos para outro computador</summary>
<p>As versões ficam salvas no navegador. Para continuar em outra máquina, dá para baixar um backup em JSON e importar o arquivo no editor. O PDF fica para enviar na candidatura.</p>
</details>

<h3>ContaImpostos</h3>
<p><code>Next.js</code> <code>React</code> <code>TypeScript</code></p>
<p>Reuni calculadoras de impostos e um simulador de salário líquido. Separei as regras de cálculo da interface para poder testar cada uma por conta própria.</p>
<details><summary>O que testei nas mudanças de faixa</summary>
<p>Um dos testes percorre salários de R$ 0 a R$ 15 mil, de real em real. A cada passo, compara os descontos de INSS e IRRF com os anteriores para detectar quedas inesperadas.</p>
</details>

<hr>
<p>Salvador, BA · <a href="https://www.linkedin.com/in/lazaroq11/">LinkedIn</a></p>
