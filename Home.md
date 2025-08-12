**Lightweight JSON Q&A Engine (C#)**

This C# project offers a simple and cost-efficient way to query data from local JSON files, without the need for high-end GPUs.
By using system prompt engineering, it delivers effective natural language responses from your local data.


---

✨ Features

Low-cost operation – Minimal hardware requirements, ideal for budget projects.

Local data processing – Reads directly from .JSON files in the dummydata folder.

LLM-ready – Works with any basic Large Language Model API.

Quick setup – Just drop in your files, set your API credentials, and go.



---

🚀 Getting Started

1. Place your files
Add all your .JSON files to the **dummydata** folder.


2. Configure credentials
Open the config file and add your API Key and Token for the LLM you want to use.


3. Run the project
Start the application and begin asking questions in natural language.




---

💻 Example Usage

Sample JSON (dummydata/products.json)

[
  { "id": 1, "name": "Laptop", "price": 550, "stock": 25 },
  { "id": 2, "name": "Keyboard", "price": 30, "stock": 100 }
]

Sample Question

What is the price of the Laptop?

Sample Answer

The price of the Laptop is $550.

Another Question

How many Keyboards are in stock?

Sample Answer

There are 100 Keyboards in stock.


---

🛠 Notes

This project focuses on minimal GPU usage and low operating cost.

You can integrate it with any LLM endpoint by simply replacing the API connection details.

Works well for offline or low-budget scenarios.





