<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Galeria de comidas</title>
</head>
<body>
    <header>
        <h1>Galeria de comidas</h1>
    </header>
    <main>
        <div class="conteiner-galeria">
            <a href="comida.jpg" class="item-galeria">
                <img src="imagens/comida.jpg" alt="porção">
            </a>
            <a href="imagens/comida2.jpg.jpg" class="item-galeria">
                <img src="imagens/comida2.jpg.jpg" alt="lasanha">
            </a>
            <a href="imagens/comida3.jpg" class="item-galeria">
                <img src="imagens/comida3.jpg" alt="japonesa">
            </a>
            <a href="imagens/comida4.jpg" class="item-galeria">
                <img src="imagens/comida4.jpg" alt="salgadinho">
            </a>
            <a href="imagens/comida5.jpg" class="item-galeria">
                <img src="imagens/comida5.jpg" alt="mexicana">
            </a>
            <a href="imagens/comida6.jpg" class="item-galeria">
                <img src="imagens/comida6.jpg" alt="lanche">
            </a>
        </div>
    </main>
</body>

.conteiner-galeria {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}
.item-galeria {
    margin: 10px;
    width: 200px;
}
.item-galeria img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 10px;
}
header{
    height: 150px;
    display: flex;
    justify-content:center;
    align-items: center;
}
header h1{
    font-family: Arial, Helvetica, sans-serif;
    font-size: 3rem;
    font-weight: 900;
    color: #000;
}
.conteiner-galeria{
    display: flex;
    flex-wrap: wrap;
    justify-content: space-evenly;
    gap: 2vw;
    padding: 01vw;
}
.item-galeria{
    width: 750px;
    height: 500px;
    border: 10px solid #fff;
}
.item-galeria img{
    width: 100%;
    height: 100%;
    object-fit: cover;
}
