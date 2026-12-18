# Marcos Francisco

**Backend Software Engineer** · Brazil · [LinkedIn](https://www.linkedin.com/in/marcosfranciscosilva/)

I build transactional systems with **Java and Spring Boot** and machine learning APIs with **Python and FastAPI**. I hold a bachelor’s degree in Information Systems.

## Doceria Formiga

`Java` `Spring Boot` `PostgreSQL` `Flyway` `JUnit`

I built a point-of-sale and inventory system for a local bakery. Each checkout saves the sale, updates stock and records a cash ledger entry in one database transaction.

**What happens when two cashiers each try to sell six of the last ten units?** An integration test starts both checkouts together and verifies that only one succeeds, four units remain and the ledger contains a single entry.

<details>
<summary>How checkout handles concurrent sales and failures</summary>

The service groups cart items by barcode before checking availability. It then locks the product rows in barcode order. This keeps two checkouts from selling the same units and reduces the risk of deadlocks when their carts list products in different orders.

To test rollback, I simulate a ledger failure at the last step of checkout. The test checks PostgreSQL for the original stock balance and movement history, with no new sale, line items or ledger entry.

</details>

## GunshotAI

`Python` `FastAPI` `TensorFlow` `Next.js` `Docker Compose`

For my capstone project, I built a REST API that analyzes recordings for possible gunshots. The web interface uses a task ID to track progress, retrieve the model’s prediction and display audio features alongside it.

<details>
<summary>How the API separates upload, processing and results</summary>

| Request | What the client gets |
| --- | --- |
| `POST /api/upload` | A task ID after the server validates the recording |
| `GET /api/status/{task_id}` | The current processing state and progress |
| `GET /api/results/{result_id}` | The prediction, score and available charts |

The task ID doubles as the result ID. If chart generation fails, the service can still return a prediction. If inference raises an exception, the task enters the failed state.

The API test generates a WAV tone, uploads it, polls for completion and checks the result fields. This tests the request flow. Measuring classification accuracy requires labeled recordings.

</details>
