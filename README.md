<img src="./assets/signal.svg" width="100%" alt="Marcos Francisco · Backend Software Engineer · @marcollas" />

<p align="right"><b>English</b> &nbsp;·&nbsp; <a href="https://github.com/marcollas/marcollas/blob/main/README.pt-BR.md">Português (BR)</a></p>

## Hi, I'm Marcos 👋

I'm a backend engineer from **Pará, Brazil**, with a degree in Information Systems. I build sales and inventory systems with **Java and Spring Boot** and machine learning APIs with **Python and FastAPI**.

I spent two years teaching computer skills in a digital inclusion program. I still enjoy breaking down how software works, so I’ve included a closer look at two projects below.

[Let's connect on LinkedIn ↗](https://www.linkedin.com/in/marcosfranciscosilva/)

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

## Selected projects

### <img src="./assets/checkout.svg" width="24" alt="" /> &nbsp;Doceria Formiga

I built a point-of-sale system for a local bakery. Every checkout records the sale, updates inventory and adds a cash ledger entry in a single PostgreSQL transaction.

<details>
<summary><b>What if two cashiers each try to sell six of the last ten items?</b></summary>

The checkout service groups items by barcode and locks product rows in a consistent order. The second checkout then reads the updated stock level. A fixed locking order also reduces the risk of deadlocks when carts contain the same products in different orders.

A JUnit integration test starts both sales together and checks three outcomes.

- Exactly one sale succeeds.
- Four units remain in stock.
- The cash ledger contains one entry.

A separate test simulates a ledger failure and checks that PostgreSQL rolls back the sale, stock changes and inventory history.

</details>

### <img src="./assets/audio.svg" width="24" alt="" /> &nbsp;GunshotAI

For my capstone project, I built an API that analyzes audio recordings for possible gunshots. The Next.js interface displays the TensorFlow model’s prediction alongside a spectrogram. This project inspired the **M**-shaped sound wave at the top of my profile.

<details>
<summary><b>How does a recording get from the browser to the model and back?</b></summary>

The FastAPI service validates the upload and returns a task ID. The interface uses the same ID to track progress and retrieve the result.

| Request | Response |
| --- | --- |
| `POST /api/upload` | Task ID |
| `GET /api/status/{task_id}` | Processing state and progress |
| `GET /api/results/{result_id}` | Prediction, score and available charts |

If chart generation fails, inference can still run. If inference raises an exception, the task reports a failure. An API test uses a synthetic WAV tone to check the request flow. Measuring classification accuracy requires labeled recordings.

</details>

---

**Hiring for a backend role or curious about a project?** [Get in touch ↗](https://www.linkedin.com/in/marcosfranciscosilva/)
