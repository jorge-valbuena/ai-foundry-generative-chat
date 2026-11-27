# Develop generative AI solutions in Azure

## Contents

- Home
- Prerequisites
- Create a Microsoft Foundry project
- Deploy a model
- Get the endpoint
- Create a client application to chat with the model
- Summary
- Clean up
- Create a generative AI chat app

## Create a generative AI chat app

In this exercise, you use the OpenAI SDK and the Responses API to create a chat app that connects to a model deployed in a Microsoft Foundry project.

This exercise takes approximately 45 minutes.

> **Note:** Some of the technologies used in this exercise are in preview or in active development. You may experience some unexpected behavior, warnings, or errors.

### Prerequisites

Before starting this exercise, ensure you have:

- An active Azure subscription
- Visual Studio Code installed
- Python version 3.13.xx installed*
- Git installed and configured
- Azure CLI installed

> \* Python 3.14 is available, but some dependencies are not yet compiled for that release. The lab has been successfully tested with Python 3.13.12.

### Create a Microsoft Foundry project

Microsoft Foundry uses projects to organize models, resources, data, and other assets used to develop an AI solution.

In a web browser, open the Microsoft Foundry portal at [https://ai.azure.com](https://ai.azure.com) to start building; signing in using your Azure credentials. Close any tips or quick start panes that are opened the first time you sign in.

If it is not already enabled, in the tool bar at the top of the page, enable the New Foundry option. Then, if prompted, create a new project with a unique name; expanding the Advanced options area to specify the following settings for your project:

- **Foundry resource:** Use the default name for your resource (usually {project_name}-resource)
- **Subscription:** Your Azure subscription
- **Resource group:** Create or select a resource group
- **Region:** Select any of the AI Foundry recommended regions in this list

Wait for your project to be created. Then view its home page.

### Deploy a model

Next, you’re ready to explore models. On the Discover page, select the Models tab to view the Microsoft Foundry model catalog.

In the model catalog, search for gpt-5.2.

Review the model card, and then deploy it using the default settings.

When the model has been deployed, it will open in the model playground - you can test it there if you like.

### Get the endpoint

You’ll need an endpoint to connect to the model from a client application. In this exercise, we’re going to use the OpenAI SDK to chat with the model; and we’ll use the Azure OpenAI endpoint with Entra ID authentication to connect to it.

> **Note:** As an alternative to Entra ID authentication, you could use the API Key for the project. using Entra ID authentication is preferred whenever possible.

On the menu bar, select the Home page.

Note the Azure OpenAI Endpoint displayed there.

> **Tip:** You’ll use the Azure OpenAI Endpoint in this exercise, not the project endpoint!

### Create a client application to chat with the model

Now that you have deployed a model, you can use the OpenAI SDK and the Responses API to develop an application that chats with it.

#### Get the application files from GitHub

The initial application files you’ll need to develop your chat application are provided in a GitHub repo.

Open Visual Studio Code.

Open the command palette (Ctrl+Shift+P) and use the Git:clone command to clone the https://github.com/microsoftlearning/mslearn-ai-studio repo to a local folder (it doesn’t matter which one). Then open it.

You may be prompted to confirm you trust the authors.

#### Prepare the application configuration

In Visual Studio Code, view the Extensions pane; and if it is not already installed, install the Python extension.

Open a terminal in the project folder and create the virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment:

```powershell
# PowerShell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

```bash
# CMD
.venv\Scripts\activate.bat
```

> **Note:** If `Activate.ps1` is blocked, run the `Set-ExecutionPolicy` command above first. This only needs to be done once per user account.

Ensure that the terminal shows the `(.venv)` prefix to indicate that the Python environment is active.

The application files include:

- .env (the application configuration file)
- requirements.txt (the Python package dependencies that need to be installed)
- chat-app.py (the code file for the chat application)
- chat-async.py (the code file for an asynchronous version of the application)

Install the OpenAI SDK, Azure Identity, and other required packages by running the following command:

```bash
pip install -r requirements.txt
```

In the Explorer pane, in the labfiles/foundry-chat/python/chat-app folder, select the .env file to open it. Then update the configuration values to include the Azure OpenAI Endpoint and the name assigned to the deployment for the gpt-5.2 model.

> **Tip:** Copy the Azure OpenAI Endpoint (not the project endpoint!) from the project home page in the Foundry portal, and enter the exact deployment name assigned to your deployment in the MODEL_DEPLOYMENT setting.

Save the modified configuration file.

#### Use the ChatCompletions API to chat with the model

The ChatCompletions API is a well-established way to build client applications for large language models, and has been widely adopted.

In the Explorer pane, in the labfiles/foundry-chat/python/chat-app folder, select the chat-app.py file (not chat-async.py) to open it.

Review the existing code. You will add code to use the OpenAI SDK to access your model.

> **Tip:** As you add code to the code file, be sure to maintain the correct indentation.

At the top of the code file, under the existing namespace references, find the comment Import namespaces and add the following code to import the namespace you will need to use the OpenAI SDK:

```python
# import namespaces
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
```

In the main function, note that code to load the endpoint and key from the configuration file has already been provided. Then find the comment Initialize the OpenAI client, and add the following code to create a client for the OpenAI API:

```python
# Initialize the OpenAI client
token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)

openai_client = OpenAI(
    base_url=azure_openai_endpoint,
    api_key=token_provider
)
```

In the main function, note that code to request a user prompt until the user quits the app has already been provided. Within this loop, find the Get a response comment, and add the following code:

```python
# Get a response
completion = openai_client.chat.completions.create(
    model=model_deployment,
    messages=[
        {
            "role": "system",
            "content": "You are a helpful AI assistant that answers questions and provides information."
        },
        {
            "role": "user",
            "content": input_text
        }
    ]
)
print(completion.choices[0].message.content)
```

Note that the ChatCompletions API uses a JSON collection of messages to encapsulate the conversation. Often, these consist of a system prompt that provides instructions to the model and a user prompt that includes the user’s input.

Save the changes to the code file. Then, in the terminal pane, use the following command to sign into Azure.

```bash
az login
```

> **Note:** In most scenarios, just using az login will be sufficient. However, if you have subscriptions in multiple tenants, you may need to specify the tenant by using the –tenant parameter. See Sign into Azure interactively using the Azure CLI for details.

When prompted, follow the instructions to sign into Azure. Then complete the sign in process in the command line, viewing (and confirming if necessary) the details of the subscription containing your Foundry resource.

After you have signed in, enter the following command to run the application:

```bash
python chat-app.py
```

The program should run in the terminal (if not, resolve any errors and try again).

When prompted, enter the following prompt:

```text
Tell me about the ELIZA chatbot.
```

After a few moments, the app should respond with some information about the ELIZA chatbot created in the 1960s.

Enter the prompt quit to end the application.

#### Use the Responses API to chat with the model

While the ChatCompletions API is widely used, it is increasingly being superseded by the newer Responses API. Let’s update the code to use it.

In the chat-app.py code, in the main function, replace the code under the comment Get a response with the following code that uses the Responses API.

```python
# Get a response
response = openai_client.responses.create(
    model=model_deployment,
    instructions="You are a helpful AI assistant that answers questions and provides information.",
    input=input_text
)
print(response.output_text)
```

Note the simpler syntax in which the system message is assigned to the instructions parameter and the user prompt is assigned to the input parameter.

Save the changes to the code, and in the terminal pane, re-run the application (python chat-app.py).

When prompted, enter the same prompt as before:

```text
Tell me about the ELIZA chatbot.
```

After a few moments, the app should once again respond with some information about the ELIZA chatbot created in the 1960s.

Enter the following prompt to try to continue the conversation:

```text
How does it compare to modern LLMs?
```

The app should respond in a way that indicates it doesn’t understand what “it” refers to. The conversation context has been lost. We’ll fix that.

Enter the prompt quit to end the application.

#### Add conversation tracking

To maintain the conversational context, we need to include references to previous responses in each new request.

In the chat-app.py code, in the main function, find the comment Loop until the user wants to quit, and add the following code above it (before the loop):

```python
# Track responses
last_response_id = None
```

Modify the code under the comment Get a response with the following code to pass the previous response ID on the request, and then obtain the new response ID so it can be added next time.

```python
# Get a response
response = openai_client.responses.create(
    model=model_deployment,
    instructions="You are a helpful AI assistant that answers questions and provides information.",
    input=input_text,
    previous_response_id=last_response_id,
)
print(response.output_text)
last_response_id = response.id
```

Using this technique, you can pass the ID of the previous response to maintain context. You could also implement more complex logic to pass a ID on a request to redirect a conversation or resume a previous conversational thread.

Save the changes to the code, and in the terminal pane, re-run the application (python chat-app.py).

When prompted, enter the same prompt as before:

```text
Tell me about the ELIZA chatbot.
```

After a few moments, the app should once again respond with some information about the ELIZA chatbot created in the 1960s.

Enter the following prompt to try to continue the conversation:

```text
How does it compare to modern LLMs?
```

This time, the app should respond with a comparison of the ELIZA chatbot and modern LLMs. The response may be quite lengthy, and the app waits until it has all been received from the model before displaying it, which may make the app seem unresponsive. We’ll fix that next!

Enter the prompt quit to end the application.

#### Implement streaming responses

To handle long responses, you can use streaming to start processing partial responses before the full text has been returned.

In the chat-app.py code, in the main function, replace the code under the comment Get a response with the following code that uses streaming.

```python
# Get a response
stream = openai_client.responses.create(
    model=model_deployment,
    instructions="You are a helpful AI assistant that answers questions and provides information.",
    input=input_text,
    previous_response_id=last_response_id,
    stream=True
)
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="")
    elif event.type == "response.completed":
        last_response_id = event.response.id
print()
```

Note that the stream=True parameter creates a streamed response in which events occur as each new chunk (or delta) is ready for processing.

Save the changes to the code, and in the terminal pane, re-run the application (python chat-app.py).

When prompted, enter the same prompt as before:

```text
Tell me about the ELIZA chatbot.
```

After a few moments, the app should start responding with some information about the ELIZA chatbot. The response should appear incrementally as each chunk is returned.

Enter the following prompt to try to continue the conversation:

```text
How does it compare to modern LLMs?
```

Again, the response should be displayed incrementally.

Enter the prompt quit to end the application.

#### Use the asynchronous API

The OpenAI SDK offers an asynchronous option that can increase the responsiveness of applications when using long-running model or agent operations.

In the Explorer pane, in the labfiles/foundry-chat/python/chat-app folder, select the chat-async.py file (not chat-app.py) to open it.

Review the existing code. You will add code to use the OpenAI SDK async API to access your model.

> **Tip:** As you add code to the code file, be sure to maintain the correct indentation.

At the top of the code file, under the existing namespace references, find the comment Import namespaces and add the following code to import the namespace you will need to use the OpenAI SDK:

```python
# import namespaces for async
import asyncio
from openai import AsyncOpenAI
from azure.identity.aio import DefaultAzureCredential, get_bearer_token_provider
```

In the main function, note that code to load the endpoint and key from the configuration file has already been provided. Then find the comment Initialize an async OpenAI client, and add the following code to create a client for the OpenAI API:

```python
# Initialize an async OpenAI client
credential = DefaultAzureCredential()
token_provider = get_bearer_token_provider(
    credential, "https://ai.azure.com/.default"
)

async_client = AsyncOpenAI(
    base_url=azure_openai_endpoint,
    api_key=token_provider
)
```

In the main function, note that code to request a user prompt until the user quits the app has already been provided. Within this loop, find the Await an asynchronous response comment, and add the following code:

```python
# Await an asynchronous response
response = await async_client.responses.create(
    model=model_deployment,
    instructions="You are a helpful AI assistant that answers questions and provides information.",
    input=input_text,
    previous_response_id=last_response_id
)
assistant_text = response.output_text
print("Assistant:", assistant_text)
last_response_id = response.id
```

This code awaits an asynchronous response from the model.

At the end of the main function, in the finally block, find the comment Close the async client session and add the following code to close the asynchronous client:

```python
# Close the async client session
await credential.close()
```

Save the changes to the code file. Then, in the terminal pane, use the following command to run the program:

```bash
python chat-async.py
```

The program should run in the terminal (if not, resolve any errors and try again).

When prompted, enter the following prompt:

```text
Tell me about the Turing test.
```

After a few moments, the app should respond with some information about the Turing test.

Enter the prompt quit to end the application.

### Summary

In this exercise, you used the OpenAI SDK and the ChatCompletions and Responses APIs to create a client application for a generative AI model that you deployed in a Microsoft Foundry project. You customized the model’s behavior by tracking conversational context and implemented streaming to deliver a responsive chat experience.

### Clean up
