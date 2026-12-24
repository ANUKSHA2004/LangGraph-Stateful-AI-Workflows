# 🤖 LangGraph – Building Stateful AI Workflows

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-008080?style=for-the-badge&logo=langchain&logoColor=white)
![Agentic AI](https://img.shields.io/badge/Agentic-AI-8A2BE2?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![IBM](https://img.shields.io/badge/IBM-Watsonx.ai-052FAD?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

This project explores the development of stateful AI agents using LangGraph, a Python framework for orchestrating intelligent, graph-based workflows.

The project demonstrates how AI applications can maintain contextual information, perform conditional decision-making, manage execution states, and handle iterative operations through interconnected nodes and edges.

Two practical applications illustrate these concepts.

- User Authentication Workflow
- AI-Powered Question Answering System

The project explores both linear and cyclical workflows to demonstrate how AI agents can adapt their execution based on changing inputs and intermediate results.

## 🎯 Objectives

- Understand the fundamentals of Agentic AI.
- Build stateful AI workflows using LangGraph.
- Implement graph-based execution architectures.
- Design modular and reusable nodes.
- Implement conditional routing and decision-making.
- Manage shared state across workflow components.
- Integrate Large Language Models.
- Develop iterative workflows with error handling.

## 🚀 Key Features

- 🤖 Intelligent AI Agents
- 🔄 Cyclical Workflow Execution
- 🧠 Stateful Memory Management
- 🔀 Conditional Routing
- 🔐 Authentication Workflow
- 💬 Intelligent Question Answering
- 🧩 Modular Node Architecture
- ⚠️ Error Handling and Retry Mechanisms
- 📊 Graph-Based Workflow Visualization
- ⚡ Dynamic Decision-Making

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core Programming Language |
| LangGraph | Stateful Workflow Orchestration |
| LangChain | LLM Integration |
| ChatOpenAI | OpenAI Model Integration |
| ChatWatsonx | IBM Foundation Model Integration |
| IBM Watsonx.ai | AI Model Services |
| TypedDict | State Schema Definition |
| Jupyter Notebook | Interactive Development |
| IPython | Workflow Visualization |
| IBM Skills Network Labs | Development Environment |

## 🏗️ System Architecture

![System Architecture](architecture/langgraph-workflows.png)

## 🧠 Core LangGraph Components

| Component | Description |
|-----------|-------------|
| State | Shared information maintained throughout workflow execution |
| Nodes | Individual functions performing specific operations |
| Edges | Connections defining execution flow |
| Conditional Edges | Dynamic routing based on current state |
| StateGraph | Graph structure for stateful workflows |
| START | Workflow entry point |
| END | Workflow termination point |
| Compile | Converts the graph into an executable application |
| Invoke | Executes the compiled workflow with initial input |

## 📂 Project Modules

### Module 1 – User Authentication Workflow

The authentication workflow demonstrates how LangGraph can implement conditional decision-making, input validation, and error handling using shared state.

#### Functionalities

- User credential input
- Credential validation
- Conditional execution
- Authentication status management
- Invalid input handling
- Retry mechanism
- Successful authentication response

#### Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Receive Credentials]
    B --> C[Validate Credentials]
    C --> D{Valid Credentials?}
    D -->|Yes| E[Authentication Successful]
    D -->|No| F[Handle Authentication Error]
    F --> B
    E --> G([End])
```

#### Example Output

| Input Condition | Expected Response |
|----------------|-------------------|
| Valid Credentials | Authentication Successful |
| Invalid Username | Authentication Failed |
| Incorrect Password | Authentication Failed |
| Invalid Input | Request Corrected Input |

This module is an educational demonstration of workflow logic. Production authentication requires additional security controls.

### Module 2 – AI-Powered Question Answering System

This module demonstrates how Large Language Models can be integrated with LangGraph to process natural language questions and generate contextual responses about LangGraph.

#### Functionalities

- Natural language query processing
- Prompt construction
- LLM integration
- State-based information management
- Intelligent response generation
- Sequential workflow execution

#### Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Receive User Question]
    B --> C[Update Workflow State]
    C --> D[Prepare Prompt]
    D --> E[Invoke Language Model]
    E --> F[Store Generated Response]
    F --> G[Display Answer]
    G --> H([End])
```

## 💬 Example Interaction

### User Query

What is LangGraph?

### Illustrative AI Response

LangGraph is a framework for building stateful AI applications using graph-based workflows. It enables developers to define nodes, edges, shared state, and conditional transitions to manage complex execution processes.

### Additional Example Queries

- What is a node in LangGraph?
- How does state management work?
- What are conditional edges?
- How does LangGraph support cyclic workflows?
- What is the difference between LangChain and LangGraph?

## 🔄 Linear vs Cyclical Workflows

| Feature | Linear Workflow | Cyclical Workflow |
|---------|----------------|-------------------|
| Execution | Sequential | Iterative |
| Control Flow | Forward progression | Can revisit previous nodes |
| Decision-Making | Predetermined sequence | Condition-based routing |
| Retry Mechanism | Requires additional handling | Can use graph loops |
| Example | Question Answering | Authentication Validation |

## 📁 Suggested Project Structure

```text
LangGraph-Stateful-AI-Workflows/
│
├── langgraph_workflows.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── architecture/
│   └── langgraph-workflows.png
│
└── screenshots/
    ├── 01_lab_environment.png
    ├── 02_state_definition.png
    ├── 03_graph_construction.png
    ├── 04_authentication_workflow.png
    ├── 05_workflow_visualization.png
    └── 06_question_answering.png
```

## 📋 Prerequisites

- Python 3.10+
- Jupyter Notebook
- LangGraph
- LangChain
- OpenAI API access for local OpenAI execution
- IBM Watsonx.ai credentials for local Watsonx execution
- Internet Connection

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/LangGraph-Stateful-AI-Workflows.git
```

### 2. Navigate to the Project Directory

```bash
cd LangGraph-Stateful-AI-Workflows
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 6. Execute the Workflow

Open the project notebook and execute the cells sequentially.

When using IBM Skills Network Labs, skip the local API configuration section and follow the hosted lab instructions.

## 📸 Project Screenshots

### 1. Development Environment

![Lab Environment](screenshots/01_lab_environment.png)

### 2. State Schema Definition

![State Definition](screenshots/02_state_definition.png)

### 3. Nodes and Graph Construction

![Graph Construction](screenshots/03_graph_construction.png)

### 4. User Authentication Workflow

![Authentication](screenshots/04_authentication_workflow.png)

### 5. LangGraph Workflow Visualization

![Workflow Visualization](screenshots/05_workflow_visualization.png)

### 6. AI Question Answering System

![Question Answering](screenshots/06_question_answering.png)

## 🧩 Key Concepts Covered

- Agentic Artificial Intelligence
- Large Language Models
- Stateful AI Agents
- Graph-Based Architecture
- Workflow Orchestration
- Conditional Execution
- State Management
- Cyclic Graphs
- Decision-Making Systems
- Prompt Engineering
- Error Handling
- LLM Integration
- Modular Software Design

## 🌍 Real-World Applications

- Intelligent Customer Support Systems
- Enterprise Workflow Automation
- Conversational AI Assistants
- Automated Approval Systems
- Document Processing Agents
- Intelligent Ticket Routing
- Business Process Automation
- Multi-Agent AI Systems
- Human-in-the-Loop Applications

## 🔐 Security Considerations

- Store API credentials securely.
- Exclude sensitive information from public repositories.
- Use synthetic credentials for authentication demonstrations.
- Avoid storing plaintext passwords in workflow state.
- Implement retry limits for production workflows.
- Validate AI-generated responses before critical operations.

## 🔮 Future Enhancements

- Persistent Memory Using Checkpoints
- Multi-Agent Collaboration
- Human-in-the-Loop Approval
- Retrieval-Augmented Generation Integration
- Advanced Error Recovery
- LangSmith Observability
- External API Integration
- Streamlit-Based User Interface
- Database-Backed State Management
- Cloud Deployment

## 📚 Learning Outcomes

This project demonstrates how graph-based AI architectures can support intelligent workflow execution through shared state, conditional routing, and modular components.

It provides practical experience in developing AI applications that maintain context, process user inputs, handle errors, and adapt their execution paths according to intermediate results.

## 🙏 Acknowledgements

- IBM Skills Network
- Coursera
- LangGraph
- LangChain
- IBM Watsonx.ai
- OpenAI

This project is based on the IBM Skills Network hands-on lab, "LangGraph 101: Building Stateful AI Workflows."

## 👨‍💻 Author
Anuksha K 
M.tech Data Science
Interested in Agentic AI, Generative AI, Large Language Models, and Intelligent Workflow Automation.

---

⭐ If you find this project useful, consider starring the repository.
