<img src="./assets/signal.svg" width="100%" alt="Marcos Francisco · Backend Software Engineer · @marcollas" />

<p align="right"><a href="https://github.com/marcollas">English</a> &nbsp;·&nbsp; <b>Português (BR)</b></p>

## Oi, eu sou o Marcos 👋

Sou do **Pará**, formado em Sistemas de Informação. Desenvolvo sistemas de vendas e estoque com **Java e Spring Boot** e APIs de inteligência artificial com **Python e FastAPI**.

Passei dois anos ensinando informática em um projeto de inclusão digital. Ainda gosto de explicar como os sistemas funcionam, então separei dois exemplos dos meus projetos abaixo.

[Vamos conversar no LinkedIn ↗](https://www.linkedin.com/in/marcosfranciscosilva/)

<p align="center">
  <img src="./assets/java.svg" width="76" alt="Java" />
  <img src="./assets/spring.svg" width="76" alt="Spring" />
  <img src="./assets/postgresql.svg" width="76" alt="PostgreSQL" />
  <img src="./assets/python.svg" width="76" alt="Python" />
  <img src="./assets/fastapi.svg" width="76" alt="FastAPI" />
  <img src="./assets/tensorflow.svg" width="76" alt="TensorFlow" />
  <img src="./assets/docker.svg" width="76" alt="Docker" />
  <img src="./assets/git.svg" width="76" alt="Git" />
</p>

## Projetos em destaque

### <img src="./assets/checkout.svg" width="24" alt="" /> &nbsp;Doceria Formiga

Desenvolvi um sistema para uma confeitaria local. Ao finalizar uma venda, o sistema registra os itens, atualiza o estoque e lança o valor no caixa em uma única transação no PostgreSQL.

<details>
<summary><b>E se dois caixas tentarem vender 6 das últimas 10 unidades ao mesmo tempo?</b></summary>

O serviço agrupa os itens pelo código de barras e bloqueia as linhas dos produtos sempre na mesma ordem. Assim, o segundo caixa confere o saldo atualizado. A ordem fixa também reduz o risco de deadlock quando os carrinhos têm produtos em comum.

Um teste de integração com JUnit inicia as duas vendas juntas e verifica três resultados.

- Uma única venda é concluída.
- Sobram quatro unidades no estoque.
- O caixa recebe um único lançamento.

Outro teste simula uma falha no lançamento de caixa e verifica se o banco desfaz a venda e restaura o estoque e o histórico de movimentações.

</details>

### <img src="./assets/audio.svg" width="24" alt="" /> &nbsp;GunshotAI

No meu TCC, desenvolvi uma API para identificar possíveis disparos em gravações de áudio. A interface em Next.js mostra a previsão do modelo TensorFlow ao lado do espectrograma. Esse projeto inspirou a onda sonora em forma de **M** no topo do perfil.

<details>
<summary><b>Como a gravação chega ao modelo e o resultado volta para a tela?</b></summary>

A API em FastAPI valida o áudio e devolve um identificador. A interface usa esse mesmo ID para acompanhar a análise e buscar o resultado.

| Requisição | Resposta |
| --- | --- |
| `POST /api/upload` | Identificador da tarefa |
| `GET /api/status/{task_id}` | Estado e progresso da análise |
| `GET /api/results/{result_id}` | Classificação, pontuação e gráficos disponíveis |

Se a geração dos gráficos falhar, a análise pode continuar. Se a inferência lançar uma exceção, a tarefa registra a falha. Um teste com um tom sintético em WAV verifica o fluxo da API. Para medir a precisão do modelo, é preciso avaliar gravações rotuladas.

</details>

---

**Tem uma vaga de back-end ou quer trocar uma ideia sobre os projetos?** [Fale comigo ↗](https://www.linkedin.com/in/marcosfranciscosilva/)
