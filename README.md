<img src="./banner.svg" width="100%" alt="Lázaro Queiroz — Desenvolvedor Full Stack | TypeScript, Node.js e React">

<p>Desde 2023, trabalho no <strong>UOL</strong> com publicidade digital. Parte do meu trabalho é criar anúncios interativos e cuidar do desempenho deles. Também desenvolvo ferramentas internas com TypeScript, Express e Next.js.</p>

<p>Antes de trabalhar com publicidade, fiz pesquisa em robótica e visão computacional na UNEB, onde me formei em Sistemas de Informação.</p>

<h2>Dois projetos que desenvolvi</h2>

<h3>Rifa online</h3>
<p><code>React</code> <code>TypeScript</code> <code>Supabase</code></p>
<p>Quem participa escolhe os números numa grade. Quem organiza acompanha as reservas e confirma os pagamentos pelo painel.</p>

<details>
<summary>O que acontece se eu escolher um número já reservado?</summary>
<p>Antes de abrir o formulário, a tela confere se algum número da seleção já aparece como reservado ou pago. Se estiver tudo livre, você pode preencher os dados e enviar a reserva.</p>
<p>Separei a reserva da confirmação do pagamento. Assim, quem organiza consegue ver o que ainda precisa conferir.</p>
</details>

<h3><a href="https://github.com/lazaroq11/eccomerce_api">API de e-commerce</a></h3>
<p><code>NestJS</code> <code>Prisma</code> <code>PostgreSQL</code></p>
<details><summary>Como funciona o checkout</summary>
<p>No checkout, o <a href="https://github.com/lazaroq11/eccomerce_api/blob/master/src/orders/orders.service.ts">serviço de pedidos</a> verifica a disponibilidade antes de criar o pedido e usa os preços do catálogo para calcular o subtotal.</p>
<p>Se alguém pedir três unidades e só houver duas, a API responde com HTTP 400. Se o produto não existir, ela devolve 404.</p>
</details>

<hr>
<p>Salvador, BA · <a href="https://www.linkedin.com/in/lazaroq11/">LinkedIn</a></p>
