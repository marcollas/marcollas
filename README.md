<img src="./assets/signal.svg" width="100%" alt="Marcos Francisco · Engenheiro de Software · @marcollas" />

Sou o Marcos, paraense e formado em Sistemas de Informação. Durante a graduação, dei aulas de informática por dois anos num projeto de inclusão digital.

Hoje meu foco é o **back-end**. Uso Java no sistema que estou desenvolvendo para uma confeitaria e Python para analisar gravações de áudio.

<p align="center">
  <img src="./assets/java.svg" width="66" alt="Java" />
  <img src="./assets/spring.svg" width="66" alt="Spring" />
  <img src="./assets/postgresql.svg" width="66" alt="PostgreSQL" />
  <img src="./assets/python.svg" width="66" alt="Python" />
  <img src="./assets/fastapi.svg" width="66" alt="FastAPI" />
  <img src="./assets/tensorflow.svg" width="66" alt="TensorFlow" />
  <img src="./assets/docker.svg" width="66" alt="Docker" />
  <img src="./assets/git.svg" width="66" alt="Git" />
</p>

### <img src="./assets/checkout.svg" width="22" alt="" /> &nbsp;Doceria Formiga

A primeira versão rodava no terminal. Eu cadastrava os produtos pelo código de barras e registrava o que entrava e saía do estoque. Quando acrescentei as vendas, apareceu um problema de concorrência.

Escrevi um teste com **dez brigadeiros no estoque e dois pedidos de seis**. Os dois começam ao mesmo tempo. Só um pode ser concluído, com quatro brigadeiros sobrando e uma única entrada no caixa.

<details>
<summary>Como tratei a concorrência no PostgreSQL</summary>

No serviço de vendas, agrupo os itens por código de barras e bloqueio as linhas dos produtos sempre na mesma ordem. Quando a segunda venda consegue o bloqueio, ela já encontra o saldo atualizado.

Com o Spring Boot, mantive a venda, a baixa no estoque e o lançamento no caixa na mesma transação. Em outro teste, simulo uma falha no caixa e confiro se o estoque voltou ao saldo anterior e se o banco desfez os registros da venda.

</details>

### <img src="./assets/audio.svg" width="22" alt="" /> &nbsp;GunshotAI

A onda azul lá em cima é uma referência ao meu TCC. Desenvolvi uma API em Python com FastAPI para identificar possíveis disparos em gravações de áudio. Na tela, dá pra ouvir o trecho e ver o espectrograma ao lado da classificação do modelo.

<details>
<summary>Como testei a API com meio segundo de áudio</summary>

O teste gera um tom de 523,25 Hz, envia o áudio em formato WAV, acompanha o processamento pelo ID da tarefa e confere os campos do resultado.

Assim, consigo testar esse fluxo sem depender de uma gravação externa. Para avaliar se o modelo acertou a classificação, preciso de áudios rotulados.

</details>

---

[Marcos Francisco no LinkedIn](https://www.linkedin.com/in/marcosfranciscosilva/)
