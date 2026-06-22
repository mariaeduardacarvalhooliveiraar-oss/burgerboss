# burgerboss
site de uma hamburgeria
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Burger Boss</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <div class="logo">
        🍔 Burger Boss
    </div>
</header>

<div class="container">

<section id="inicio">
    <h1>Bem-vindo ao Burger Boss 🍔</h1>

    <button onclick="mostrar('avaliacao')">⭐ Avaliação</button>

    <button onclick="mostrar('localizacao')">
        📍 Localização do pedido
    </button>

    <button onclick="mostrar('delivery')">
        🛵 Entregar pedido
    </button>

    <button onclick="mostrar('montar')">
        🍔 Montar pedido
    </button>
</section>


<section id="avaliacao" class="pagina">
<h2>Avalie nosso lanche ⭐</h2>

<textarea placeholder="Digite sua avaliação..."></textarea>

<button>Enviar avaliação</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>


<section id="delivery" class="pagina">

<h2>Delivery 🛵</h2>

<p>Ligue para nossa loja física:</p>

<h3>(64) 99999-9999</h3>

<p>Peça seu lanche e retire na loja!</p>

<button onclick="voltar()">⬅ Voltar</button>

</section>



<section id="localizacao" class="pagina">

<h2>Rastreamento 📍</h2>

<p>
Seu pedido está sendo preparado em Mineiros - GO
</p>

<div class="mapa">
📍🍔🛵
</div>

<button onclick="voltar()">⬅ Voltar</button>

</section>



<section id="montar" class="pagina">

<h2>Escolha seu pedido 🍔</h2>

<h3>Combo do dia 🔥</h3>

<div class="card">
🍔 Hambúrguer + 🍟 Batata + 🥤 Guaraná + 🍰 Sobremesa
</div>

<button onclick="mostrar('hamburguer')">
➡ Próximo
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>



<section id="hamburguer" class="pagina">

<h2>Monte seu hambúrguer</h2>

<div class="lista">

<button>Burguerzinha</button>
<button>Cheddar e Bacon</button>
<button>Hambúrguer de Siri</button>
<button>Gringo</button>
<button>Hambúrguer da Casa</button>
<button>Goianão</button>

</div>


<button onclick="mostrar('acompanhamento')">
➡ Próximo
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>



<section id="acompanhamento" class="pagina">

<h2>Acompanhamentos 🍟</h2>

<p>Retire ingredientes:</p>

<label><input type="checkbox"> Tomate</label>
<label><input type="checkbox"> Alface</label>
<label><input type="checkbox"> Cebola</label>

<h3>Adicionar:</h3>

<button>🍟 Batata frita</button>
<button>🍗 Frangos empanados</button>


<button onclick="mostrar('bebidas')">
➡ Próximo
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>




<section id="bebidas" class="pagina">

<h2>Bebidas 🥤</h2>

<button>Coca Zero</button>
<button>Coca Normal</button>
<button>Água com gás</button>
<button>Água sem gás</button>
<button>Sucos</button>


<button onclick="mostrar('sobremesa')">
➡ Próximo
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>




<section id="sobremesa" class="pagina">

<h2>Sobremesas 🍰</h2>

<button>🥤 Milkshake</button>

<button>
🍰 Sobremesa do dia (mais barata)
</button>

<button>🍧 Açaí</button>


<button onclick="mostrar('pagamento')">
➡ Próximo
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>




<section id="pagamento" class="pagina">

<h2>Pagamento 💳</h2>

<button>Dinheiro</button>
<button>Cartão Crédito</button>
<button>Cartão Débito</button>
<button>Pix</button>


<h3>Pedido confirmado! 🎉</h3>

<button onclick="mostrar('localizacao')">
Ver localização
</button>

<button onclick="voltar()">⬅ Voltar</button>

</section>


</div>


<script src="script.js"></script>

</body>
</html>
