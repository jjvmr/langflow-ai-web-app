# My Langflow Flows
A collection of AI workflows created with Langflow. Three different flows for common use cases using AstraDB and IBM's watson.ai in Langflow 

## 📂 Flows
- **chatbot.json** – Chatbot that receives any input and provides an output based on a simple prompt template.
  ![Chatbot Flow Visual](images/Chatbot.png)

- **VectorStoreRAG.json** – Load your data for chat context with Retrieval Augmented Generation from an AstraDB context.
![VectorRGA Load Flow Visual](images/VectorRGA_Load.png)
![VectorRGA Retriever Flow Visual](images/VectorRGA_Retriever.png)

- **watsonAgent.json** – A simple but powerful agent that looks into an AstraDB files to provide outputs within the collection context.
![watsonAgent Flow Visual](images/watsonAgent.png)


## 🚀 Run Locally

### Option 1: Using Docker
```bash
docker run -p 7860:7860 langflowai/langflow:latest
```

### How to use
To use this flow, download the JSON file and import it into your Langflow instance. You will need to configure your own LLM API key.

Download flow: 
[chatbot.json](flows/chatbot.json)  ||  
[VectorStoreRAG.json](flows/VectorStoreRAG.json)  ||  
[watsonAgent.json](flows/watsonAgent.json) 


### Python API example
```python
import requests

FLOW_ID = "YOUR_FLOW_ID"
API_URL = f"http://localhost:7860/api/v1/run/{FLOW_ID}"
HEADERS = {"Authorization": f"Bearer YOUR_API_KEY"}

payload = {
    "inputs": {
        "chat_input": "Tell me a story using exactly four sentences."
    }
}

response = requests.post(API_URL, headers=HEADERS, json=payload)
print(response.json())
```

---

## 👤 About the Author

**Juan M.**  
Cloud Solutions Engineer | Azure App Services & Function Apps | AI Workflow Enthusiast  

I design and troubleshoot distributed applications using **Azure App Services**, **Function Apps**, and **Langflow** for LLM-driven automation.  
Currently exploring integrations between **Azure OpenAI** and **IBM Watson services** for hybrid AI workloads.

- 💼 [LinkedIn](https://www.linkedin.com/in/jjvmr)
- 🧠 [GitHub](https://github.com/jjvmr)
- ✉️ Reach me at: jjvmamanirojas@gmail.com

---

## 🔗 IBM Watson & Langflow Quicklinks

Here are useful references for anyone extending Langflow pipelines with IBM Watson components:

### 🧰 IBM Watson Documentation
- [IBM Watson Developer Cloud Docs](https://cloud.ibm.com/apidocs)
- [Watson Assistant API Reference](https://cloud.ibm.com/apidocs/assistant)
- [Watson Discovery API Reference](https://cloud.ibm.com/apidocs/discovery)
- [Watson Speech to Text API](https://cloud.ibm.com/apidocs/speech-to-text)
- [Watson Natural Language Understanding](https://cloud.ibm.com/apidocs/natural-language-understanding)

### 🤖 IBM AI Services Tutorials
- [IBM Watson Assistant Tutorials](https://developer.ibm.com/components/watson-assistant/)
- [Integrating Watson with LangChain / Langflow](https://developer.ibm.com/tutorials/connect-ibm-watson-to-langchain/)
- [IBM Cloud SDKs on GitHub](https://github.com/watson-developer-cloud)

### 🧭 Langflow + Watson Integration Ideas
- Use Watson NLU nodes to **analyze text sentiment or entities** before feeding it to an LLM.
- Use Watson STT (Speech to Text) for **voice-enabled pipelines**.
- Combine Langflow’s **custom component** feature with Watson SDKs to extend your flow beyond OpenAI endpoints.
