

# Create multi agent system with ADK, deploy in Agent Engine and get started with A2A protocol



Create multi agent system with ADK, deploy in Agent Engine and get started with A2A protocol is a lab that start from [Codelab](https://codelabs.developers.google.com/codelabs/create-multi-agents-adk-a2a), and adapt form this workshop to be execute in a single project starting form Google Cloud Workstation.

You can get Google Cloud credits to run this lab outside the hakaton enviroments [Click here](https://bit.ly/49EnJ1q) to get the credits. Refer [this to check how to claim Google Cloud Credits](https://codelabs.developers.google.com/codelabs/cloud-codelab-credits?utm_campaign=CDR_0x0a7a9056_default&utm_medium=external&utm_source=blog).

## About this lab

_subject_ Last updated feb 01, 2026

Written by Haren Bhandari
Update by Marangoni Christian

## 1\. Objective of this lab

In this hands-on lab you will build a multi agent application using [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) that generates an image, based on your prompt and evaluates it against your prompt. If the image does not satisfactorily meet the requirements described in the prompt, the agent will continuously generate images until the image that meets your requirements is generated. Each of the agents in this hands-on have a single purpose, the agents co-operate with each other to achieve the overall goal. You will learn how to test the application locally and deploy in [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview).

Some challanges are introduce like hakaton style to execute the lab and challange comprension about, what ADK provide, what Agent Engine offer to build and get a real status of Agents & models.

## What you'll learn

- Understand the basics of [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) and learn how to create a multi-agent system.
- Learn how to easily deploy and use the agents in [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview).
- Understand the basics of [A2A protocol](https://a2a-protocol.org/)
- Learn how to use [A2A protocol](https://a2a-protocol.org/) and [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) together to create open agents.

## 2\. Project Setup

# Setting up your Cloud Workstation

To set up your Cloud Workstation you are going to perform the following steps :

1.  **Locate the Workstation:** Open the workstation section in your Cloud Console by either searching for it in the search bar or selecting it in the navigation menu on the left .
2.  **Verify Name:** In the workstations section you should see your workstation called “lab-workstation”.
3.  **Start the Workstation:** The workstation is powered down to preserve compute resources when it is not in use . Go ahead and launch your workstation by clicking the "START" button.
4.  **Launch:** The workstation is now starting up and after a few minutes you should see its status change to “Running” and you can click the “LAUNCH” button .

> **Note:** If you used Cloud Workstations for a team, you would probably set a hot-pool of pre-initialized workstations such that you don’t have to wait for the workstation to boot up from scratch .

### Browser Configuration
> **Important:** Watch for browser warnings about third-party cookies being blocked. The browser-based development environment requires cookies to function correctly. Please ensure that you explicitly allow third party cookies in the browser. You may have to explicitly allow third-party cookies in the browser, especially if you're using a private browsing or incognito mode of your web browser.
>
> If you reload the browser tab after allowing cookies, you may have to activate the Cloud Shell again and repeat the above command to launch the Cloud Shell Editor .

---

## Sign In and Authorization

When your Cloud Workstation is ready in its new tab and the Cloud Code Extension finishes its first initialization, you will need to sign in with your lab credentials.

1.  Click on “Cloud Code - Sign in” at the lower left corner of your window and click on the “Proceed to sign in” on the popup dialog.
2.  This will open a terminal with the sign in link .
3.  **Ctrl-click** (or Cmd-click if you're using MacOS) on the sign in URL to open the authorization site .
4.  If a dialog shows up that asks you if you are sure you want to open an external website, click on the “Open” button.
5.  In the permissions dialog click on “Allow” and then use the “Copy” button to copy the authorization code to your clipboard.
6.  Go back to the terminal in your cloud workstation where you clicked the sign in link and paste your authorization code and hit ENTER.

---

## Configuring your Cloud Workstation 

**Attention:** Because we will use our Cloud Workstation  you need to make sure that the commands in this lab are executed from the **terminal in the Cloud Workstation** and not in the Cloud Shell Editor.

1.  Open a new terminal via the **Menu > Terminal > New Terminal**.
2.  Verify your user credentials were correctly propagated to your shell by running:
    ```bash
    gcloud auth list
    ```


3.  If you don't see your qwiklabs student listed in the output run the following command to authenticate gcloud in your shell context :
    ```bash
    gcloud auth login
    ```
 

4.  Configure your GCP Project automatically by querying your workstation’s GCE metadata server :
    ```bash
    export GCP_PROJECT_ID="$(curl "[http://metadata.google.internal/computeMetadata/v1/project/project-id](http://metadata.google.internal/computeMetadata/v1/project/project-id)" -H "Metadata-Flavor: Google")"
    ```
    

5.  Clone the code and configuration you'll need for the lab from the Cloud Source Repositories in your project :
    ```bash
    gcloud config set project $GCP_PROJECT_ID
    mkdir -p "$HOME/build-whats-next-dojo" && cd "$_"
    for repo in run-api run-web assets; do
      gcloud source repos clone "$repo"
      (cd "$repo" && git checkout main)
    done
    ```

6.  Configure your developer environment to ensure the environment is set up correctly for the rest of the lab :
    ```bash
    "$HOME"/build-whats-next-dojo/assets/workstation/bootstrap_workstation.bash
    source ~/.bashrc
    ```
    

7.  Now open your workspace in the workshop directory by running the following command :
    ```bash
    code $WORKDIR
    ```
   

8.  Re-open the terminal via the **Menu > Terminal > New Terminal** .

---


## 3\. Enable APIs

We need to enable some API services to run this lab. Run the following command in Cloud Shell.

```
gcloud services enable aiplatform.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
```

## **Introducing the APIs**

- Vertex AI API (`aiplatform.googleapis.com`) enables access to the Vertex AI platform, allowing your application to interact with Gemini models for text generation, chat sessions, and function calling.
- Cloud Resource Manager API (`cloudresourcemanager.googleapis.com`) allows you to programmatically manage metadata for your Google Cloud projects, such as project ID and name, which is often required by other tools and SDKs to verify project identity and permissions.

## 4\. Introduction to Agent Development Kit

[Agent Development Kit](https://google.github.io/adk-docs/) offers several key advantages for developers building agentic applications:

1. **Multi-Agent Systems**: Build modular and scalable applications by composing multiple specialized agents in a hierarchy. Enable complex coordination and delegation.
2. **Rich Tool Ecosystem**: Equip agents with diverse capabilities: use pre-built tools (Search, Code Execution, etc.), create custom functions, integrate tools from third-party agent frameworks (LangChain, CrewAI), or even use other agents as tools.
3. **Flexible Orchestration**: Define workflows using workflow agents (`SequentialAgent`, `ParallelAgent`, and `LoopAgent`) for predictable pipelines, or leverage LLM-driven dynamic routing (`LlmAgent` transfer) for adaptive behavior.
4. **Integrated Developer Experience**: Develop, test, and debug locally with a powerful CLI and an interactive dev UI. Inspect events, state, and agent execution step-by-step.
5. **Built-in Evaluation**: Systematically assess agent performance by evaluating both the final response quality and the step-by-step execution trajectory against predefined test cases.
6. **Deployment Ready**: Containerize and deploy your agents anywhere – run locally, scale with Vertex AI Agent Engine, or integrate into custom infrastructure using Cloud Run or Docker.

While other Gen AI SDKs or agent frameworks also allow you to query models and even empower them with tools, dynamic coordination between multiple models requires a significant amount of work on your end.

Agent Development Kit offers a higher-level framework than these tools, allowing you to easily connect multiple agents to one another for complex but easy-to-maintain workflows.

![e97ad3e26ceb7a2f.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/e97ad3e26ceb7a2f.png)

Figure 1: Positioning of [ADK (Agent Development Kit)](https://google.github.io/adk-docs/)

## 5\. Introduction to Vertex AI Agent Engine

[Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview) is a fully managed service to deploy agents in Google Cloud. With [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview), developers can develop, customize, deploy, serve, manage OSS AI agents( [ADK (Agent Development Kit)](https://google.github.io/adk-docs/), LangChain, LangGraph, CrewAI, AutoGen, and more!) on [Vertex AI](https://cloud.google.com/vertex-ai).

Agent Engine also provides services to handle the user data also known as agent memory. Currently two kinds of memory services are available.

- **Short-term memory**: With [Agent Engine Sessions](https://docs.cloud.google.com/agent-builder/agent-engine/sessions/overview) you can store, manage, and retrieve the ongoing conversation history (state) within a single session as short-term memory.
- **Long-term memory**: With [Agent Engine Memory Bank](https://docs.cloud.google.com/agent-builder/agent-engine/memory-bank/overview), Store, transform, and retrieve memories (state), particularly across multiple sessions as long-term memories.

You can deploy Agents in other Google Cloud services such as Cloud Run or GKE as well, you should consider using [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview) for following use cases.

- **Stateful managed runtime**: If you need a stateful, fully managed runtime for your agent deployment [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview) is a good choice as it abstracts away common tasks such session management, persistence for AI Agents.
- **Code Execution**: If your Agent needs to execute code that is dynamically generated during the user session, Agent Engine provides a secure Sandbox where you can execute the code.
- **Flexible long term memory**: If you need flexible long term memory for your agents, Vertex AI Memory Bank that can be used with [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview) can provide a flexible way to remember the information about your user that can be used across the sessions.

You can also combine [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview) with other runtimes like [Cloud Run](https://cloud.google.com/run) to create a flexible application architecture. Below is an example of a reference architecture using various services to build an agent.

![d8eb74a6d8a055f9.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/d8eb74a6d8a055f9.png)

Figure 2: A sample reference architecture for building Agents using multiple services.

## 6\. Introduction to A2A

The [Agent2Agent (A2A)](https://a2a-protocol.org/latest/) protocol is an open standard designed to enable seamless and secure communication and collaboration between autonomous AI agents from different frameworks, vendors, and domains.

1. **Universal Interoperability:** A2A allows agents to work together regardless of their underlying technologies, fostering a truly multi-agent ecosystem. This means agents built by different companies on different platforms can communicate and coordinate.
2. **Capability Discovery:** Agents can advertise their capabilities using "Agent Cards" (JSON documents), which describe their identity, supported A2A features, skills, and authentication requirements. This allows other agents to discover and select the most suitable agent for a given task.
3. **Secure by Default:** Security is a core principle. A2A incorporates enterprise-grade authentication and authorization mechanisms, utilizing standards like HTTPS/TLS, JWT, OIDC, and API keys to ensure secure interactions and protect sensitive data.
4. **Modality Agnostic:** The protocol supports various communication modalities, including text, audio, and video streaming, as well as interactive forms and embedded iframes. This flexibility allows agents to exchange information in the most appropriate format for the task and user.
5. **Structured Task Management:** A2A defines clear protocols for task delegation, monitoring, and completion. It supports grouping related tasks and managing them across different agents using unique task IDs. Tasks can transition through defined lifecycles (e.g., submitted, working, completed).
6. **Opaque Execution:** A significant feature is that agents don't need to reveal their internal reasoning processes, memory, or specific tools to other agents. They only expose their callable services, promoting modularity and privacy.
7. **Built on Existing Standards:** A2A leverages established web technologies such as HTTP, Server-Sent Events (SSE) for real-time streaming, and JSON-RPC for structured data exchange, making it easier to integrate with existing IT infrastructure.
8. **Asynchronous Communication:** The protocol is designed with asynchronous communication as a primary consideration, facilitating flexible task progression and enabling push notifications for updates even when a connection isn't persistently maintained.

## 7\. Agent Architecture

In this lab, you will create a multi-agent application that generates an image according to your specification and evaluates the image before presenting it to you.

The system is structured with a main agent called **image\_scoring** that orchestrates the entire process. This main agent has a sub-agent called **image\_generation\_scoring\_agent** which in turn has its own sub-agents for more specific tasks. This creates a hierarchical relationship where the main agent delegates tasks to its sub-agents. ![bfed5e21e0b66d26.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/bfed5e21e0b66d26.png)

Figure 3: Overall Agent flow.

**List of All Agents**

|     |     |     |
| --- | --- | --- |
| **Agent** | **Purpose** | **Sub-agents** |
| **image\_scoring (Main Agent)** | This is the root agent that manages the overall workflow. It repeatedly runs the **image\_generation\_scoring\_agent** and the **checker\_agent** in a loop until a termination condition is met. | **image\_generation\_scoring\_agent**<br>**checker\_agent\_instance** |
| **image\_generation\_scoring\_agent** (Sub-agent of image\_scoring) | This agent is responsible for the core logic of generating and scoring images. It executes a sequence of three sub-agents to achieve this. | **image\_generation\_prompt\_agent**<br>**image\_generation\_agent**<br>**scoring\_images\_prompt** |
| **checker\_agent\_instance** (Sub-agent of image\_scoring) | This agent checks if the image scoring process should continue or terminate. It uses the **check\_tool\_condition** tool to evaluate the termination condition. | **-** |
| **checker\_agent\_instance** (Sub-agent of image\_scoring) | This agent is an expert in creating prompts for image generation. It takes an input text and generates a detailed prompt suitable for the image generation model. | **-** |
| **image\_generation\_prompt\_agent** (Sub-agent of image\_generation\_scoring\_agent) | This agent is an expert in creating prompts for image generation. It takes an input text and generates a detailed prompt suitable for the image generation model. | **-** |
| **scoring\_images\_prompt**(Sub-agent of image\_generation\_scoring\_agent): | This agent is an expert in evaluating and scoring images based on various criteria. It takes the generated image and assigns a score to it. | **-** |

**List of All the Tools used**

|     |     |     |
| --- | --- | --- |
| **Tool** | **Description** | **User Agent** |
| **check\_tool\_condition** | This tool checks if the loop termination condition is met or if the maximum number of iterations has been reached. If either of these is true, it stops the loop. | **checker\_agent\_instance** |
| **generate\_images** | This tool generates images using the Imagen 3 model. It can also save the generated images to a Google Cloud Storage bucket. | **image\_generation\_agent** |
| **get\_policy** | This tool fetches a policy from a JSON file. The policy is used by the **image\_generation\_prompt\_agent** to create the image generation prompt and by the **scoring\_images\_prompt** to score the images. | **image\_generation\_agent** |
| **get\_image** | This tool loads the generated image artifact so that it can be scored. | **scoring\_images\_prompt** |
| **set\_score** | This tool sets the total score of the generated image in the session state. | **scoring\_images\_prompt** |

## 8\. Install ADK and set up your environment

In this Hands on we will use Cloud Workstation as already used yesterdayto perform the tasks.

### Prepare a worksation 

After execute the setup, and open the .....HERE

### Download and install the ADK and code samples for this lab

1. Execute the following commands to clone the needed source from github and install necessary libraries. Run the commands in the Terminal opened in Cloud Shell Editor.

```
#create the project directory
mkdir ~/imagescoring
cd ~/imagescoring
#clone the code in the local directory
git clone https://github.com/haren-bh/multiagenthandson.git
```

2. We will use uv to create python environment (Run in Cloud Shell Editor Terminal):

```
#Install uv if you do not have installed yet

curl -LsSf https://astral.sh/uv/install.sh | sh

#Create the virtual environment
uv venv .adkvenv

source .adkvenv/bin/activate

#go to the project directory
cd ~/imagescoring/multiagenthandson

#install dependencies
uv pip install -r pyproject.toml
```

3. If you do not have a cloud storage bucket, create a new one in [Google Cloud Storage](https://console.cloud.google.com/storage/). You can also create the bucket using gsutil command. Grant Agent Engine access to Google Cloud Storage (Run in Cloud Shell Editor Terminal).

```
# First, make sure your PROJECT_ID variable is set
PROJECT_ID=$(gcloud config get-value project)

# Now, create the bucket with a unique name
# We'll use the project ID to help ensure uniqueness
gsutil mb gs://${PROJECT_ID}-imagescoring-bucket

#Now lets give Agent Engine the permission to access Cloud Storage
# 1. Get the current Project ID (text) and Project Number (numeric)
PROJECT_ID=$(gcloud config get-value project)
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format="value(projectNumber)")

# 2. Construct the Reasoning Engine Service Account email
SA_EMAIL="service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com"
# 3. Create Agent Engine Service account if not already created
gcloud beta services identity create --service=aiplatform.googleapis.com --project=${PROJECT_NUMBER}

# 3. Grant GCS Access
gcloud projects add-iam-policy-binding $PROJECT_ID --member="serviceAccount:$SA_EMAIL" --role="roles/storage.objectUser" --condition=None
```

4. In the editor go to View->Toggle hidden files. And in the **image\_scoring** folder create a .env file with the following content. Add the required details such as your project name and cloud storage bucket (Run in Cloud Shell Editor Terminal).

```
#go to image_scoring folder
cd ~/imagescoring/multiagenthandson/image_scoring
```

```
cat <<EOF>> .env
GOOGLE_GENAI_USE_VERTEXAI=1
GOOGLE_CLOUD_PROJECT=$(gcloud config get-value project)
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_CLOUD_STORAGE_BUCKET=$(gcloud config get-value project)-imagescoring-bucket
GCS_BUCKET_NAME=$(gcloud config get-value project)-imagescoring-bucket
SCORE_THRESHOLD=40
IMAGEN_MODEL="imagen-3.0-generate-002"
GENAI_MODEL="gemini-2.5-flash"
EOF
```

5. In the Cloud Shell Editor menu, select **File > Open Folder**.
6. In the box that pops up, add the following folder information after your username: `imagescoring/`. Click **OK**. You should now see your complete project structure in the explorer pane on the left.
7. Navigate to the image\_scoring folder in the Explorer side pane. Click on [agent.py](http://agent.py/) file to open it and look at the agent structure there. This agent contains the root agent that will connect to the other sub agents. ![bb0c3b10a31e9d14.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/bb0c3b10a31e9d14.png)

Figure 4: The folder structure that can be seen from the Explorer Side Pane. You can simply click on a file to see the content of the file.

8. Go back to the top directory **multiagenthandson** in the terminal and execute the following command to run the agent locally (Run in Cloud Shell Editor Terminal).

```
#go to the directory multiagenthandson
cd ~/imagescoring/multiagenthandson

# run refresh autentication for recive api access 

gcloud auth application-default login --scopes=openid,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/sqlservice.admin

# Run the following command to run agents locally
adk web
```

![dfda0b40b44e9230.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/dfda0b40b44e9230.png)

Figure 5: ADK application startup

9. **Ctrl+Click** ( **CMD+Click** for MacOS) on the http:// url displayed on the terminal to open the ADK's browser based GUI client. It should look like Figure 5
10. Select image\_scoring on the dropdown menu on the top left side (see Figure 5). Now let's generate some images! You should find the images in Google Cloud Storage bucket as well. Try the following prompts or your own prompts.

- A peaceful mountain landscape at sunset
- A cat riding a bicycle

![c159623ad45f37cf.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/c159623ad45f37cf.png)

Figure 6: Sample output

## 9\. Deploy to Agent Engine

Now we deploy the agent to the Agent Engine. [Agent Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview) is a fully managed service for deploying agents in GCP. Agent Engine is compatible with [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) so the agents built with [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) can be deployed in Agent Engine.

1. Before moving to the steps below at the Cloud Shell Editor terminal, shutdown the ADK server with **Ctrl+C**.
2. Create the **requirements.txt** file using poetry. Poetry will use **pyproject.toml** to create **requirements.txt** file. After running the command check if **requirements.txt** file has been created (Run in Cloud Shell Editor Terminal).

```
# Go to the parent folder containing pyproject.toml file
cd ~/imagescoring/multiagenthandson

# install poetry-plugin-export
uv pip install poetry-plugin-export

#Create requirements.txt file
python3 -m poetry export -f requirements.txt --output requirements.txt --without-hashes
```

3. Create the package. We need to bundle our app into a **.whl** python package. We will use poetry to do that. Once you execute the command make sure a dist folder is created and it contains the **.whl** file (Run in Cloud Shell Editor Terminal).

```
# Go to the parent folder containing pyproject.toml file
cd ~/imagescoring/multiagenthandson

#Create python package, to create whl file
python3 -m poetry build
```

4. Now we will prepare the script that deploys our image-scoring agent to the Agent Engine service. Within the **deploy** directory, locate **deploy.py** in the Cloud Shell Editor side pane and click to open it. Verify its content as follows

```
import vertexai
from image_scoring.agent import root_agent
import os
import glob # To easily find the wheel file
from dotenv import load_dotenv

# Load environment variables from image_scoring/.env
env_path = os.path.join(os.path.dirname(__file__), "..", "image_scoring", ".env")
load_dotenv(env_path)

PROJECT_ID = os.getenv("GOOGLE_CLOUD_PROJECT")
LOCATION = os.getenv("GOOGLE_CLOUD_LOCATION", "us-central1")
STAGING_BUCKET = f"gs://{os.getenv('GOOGLE_CLOUD_STORAGE_BUCKET')}"

from vertexai import agent_engines

client=vertexai.Client(
    project=PROJECT_ID,
    location=LOCATION,
)
remote_app = client.agent_engines.create(
    agent=root_agent,
    config={
        "display_name": "image-scoring",
        "staging_bucket": STAGING_BUCKET,
        "requirements": open(os.path.join(os.getcwd(), "requirements.txt")).readlines() + ["./dist/image_scoring-0.1.0-py3-none-any.whl"],
        "extra_packages": [\
            "./dist/image_scoring-0.1.0-py3-none-any.whl",\
        ],     "env_vars":{"GCS_BUCKET_NAME":os.getenv('GOOGLE_CLOUD_STORAGE_BUCKET')}
    }
)
print(f"DEBUG: AgentEngine attributes: {dir(remote_app)}")
try:
    print(remote_app.api_resource.name)
except AttributeError:
    print("Could not find resource_name, check DEBUG output above.")
```

5. We can now run the deploy script. First go to the top folder **multiagenthandson** (Run in Cloud Shell Editor Terminal).

```
#go to multiagenthandson folder
cd ~/imagescoring/multiagenthandson

#run deploy script from the parent folder containing deploy.py
python3 -m deploy.deploy
```

After you deploy you should see something like below, ![57d86995465cdcda.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/57d86995465cdcda.png)

Figure 7: Sample output

```
#in the log termina find the line
INFO:vertexai_genai.agentengines:View progress and logs at ....

#copy the URL and open a new chrome tab to see the delpoyment status of your agent in Cloud Logging

#wait the end of the deployment 

#copy the agent location from the deploy output in the terminal#It should look something like this, _projects/85469421903/locations/us-central1/reasoningEngines/7369674597261639680_ 

```



6. Browse Agent Engine services and caracteristics 

When the agent is deployed we can open a new tab whith google cloud console and in the main search bar inser "Agent Engine"

<img width="1510" height="519" alt="Screenshot 2026-02-02 at 21 37 40" src="https://github.com/user-attachments/assets/462d4e94-7580-4d1b-ab7e-fa719ea6865d" />

In the agents name click on “configure” under “Telemetry collection
Enable instrumentation…  and Enable Logging … .
Click on “Update”.
Wait, it take some time to become active!

<img width="1080" height="661" alt="Screenshot 2026-02-02 at 22 03 30" src="https://github.com/user-attachments/assets/79f2b49b-2f5c-4887-aa50-f6daf0189766" />

When you see enable in green ( refresh page to get real status ) like below all is ok

 <img width="1510" height="519" alt="Screenshot 2026-02-02 at 21 37 40" src="https://github.com/user-attachments/assets/462d4e94-7580-4d1b-ab7e-fa719ea6865d" />

Click on the agents Name url
New window is open, here you see all the information needed to manage agents, metrics, session, invocation, model information, tools call, usage and logs.

```
NB: When you open the console if in the right pane you see a message like “enable trace click on it.
```
Trace enable you to get every steps to every conversation turn
Session shoe how many session are active 
The playground is where starting from the session you get every information about that Or Test in the right pane the agent 
Memory is long term memory management ad status to retain information and context for multiple session 
Evaluation enable you to create with a guided or free evaluation scenario for your agents ( golden dataset ecc .. )



7.  Now let's test the deployed agent. In order to test the remotely deployed agent engine first copy the agent location from the deploy output in the terminal. It should look something like this, _projects/85469421903/locations/us-central1/reasoningEngines/7369674597261639680_ .

    Navigate to the **testclient** folder in worksation editor click on remote\_test.py to open it, then edit the following lines:

```
REASONING_ENGINE_ID = "projects/xxx/locations/us-central1/reasoningEngines/xxx" 
```

8. From the **multiagenthandson** root directory, run the following command in the Cloud Shell Editor Terminal. Your output should match Figure 8.

```
#go to multiagenthandson folder
cd ~/imagescoring/multiagenthandson

#execute remote_test.py
python3 -m testclient.remote_test
```

![c612b8a79a7120ae.png](https://codelabs.developers.google.com/static/codelabs/create-multi-agents-adk-a2a/img/c612b8a79a7120ae.png)

Figure 8: Sample output


## It's Challenge Time !!
Starting from the Agent Engine Service, you need to prepare a presentation and describe as deep as possible all the conversation interaction with real data get from the session that you have establised use Agent Engine to understand and document, already with screen shot or with other the overall conversation.

## 10\. Create an A2A agent

In this step we are going to create a simple A2A agent based on the agent we created in the previous steps. Existing [ADK (Agent Development Kit)](https://google.github.io/adk-docs/) agents can be published under [A2A](https://a2a-protocol.org/latest/) protocol. These are the key things you will learn in this step.

- Learn the basics of [A2A](https://a2a-protocol.org/latest/) protocol.
- Learn how ADK and [A2A](https://a2a-protocol.org/latest/) protocols work with each other.
- Learn how to interact with [A2A](https://a2a-protocol.org/latest/) protocol.

In this hands on we will use the code in **image\_scoring\_adk\_a2a\_server** folder. Before you start the task please change your directory to this folder (Run in Cloud Shell Editor Terminal).

```
#change directory to image_scoring_adk_a2a_server
cd ~/imagescoring/multiagenthandson/image_scoring_adk_a2a_server

#copy the env file
cp ~/imagescoring/multiagenthandson/image_scoring/.env remote_a2a/image_scoring
```

**1\. Create A2A agent card**

[A2A](https://a2a-protocol.org/latest/) protocol requires an [agent card](https://a2a-protocol.org/latest/tutorials/python/3-agent-skills-and-card/) that contains all the information about the agent such as agent capabilities, agent usage guide etc. Once an [A2A](https://a2a-protocol.org/latest/) agent is deployed the agent card is viewable using the " **.well-known/agent-card.json**" link. Clients can refer to this information to send the request to agents.

Navigate to the **remote\_a2a/image\_scoring** directory and locate agents.json in the **Cloud Shell Editor** side pane. Click the file to open it and verify that the content matches the following:

```
{
 "name": "image_scoring",
 "description": "Agent that generates images based on user prompts and scores their adherence to the prompt.",
 "url": "http://localhost:8001/a2a/image_scoring",
 "version": "1.0.0",
 "defaultInputModes": ["text/plain"],
 "defaultOutputModes": ["image/png", "text/plain"],
 "capabilities": {
   "streaming": true,
   "functions": true
 },
 "skills": [\
   {\
     "id": "generate_and_score_image",\
     "name": "Generate and Score Image",\
     "description": "Generates an image from a given text prompt and then evaluates how well the generated image adheres to the original prompt, providing a score.",\
     "tags": ["image generation", "image scoring", "evaluation", "AI art"],\
     "examples": [\
       "Generate an image of a futuristic city at sunset",\
       "Create an image of a cat playing a piano",\
       "Show me an image of a serene forest with a hidden waterfall"\
     ]\
   }\
 ]
}
```

**2\. Create A2A agent** Inside the **image\_scoring\_adk\_a2a\_server** root directory, verify that the a2a\_agent.py file exists. You can open it by clicking the filename in the Cloud Shell Editor side pane. This file serves as the entry point for the A2A agent and should have the following content:

```
#change directory to image_scoring_adk_a2a_server
cd ~/imagescoring/multiagenthandson/image_scoring_adk_a2a_server
```

```
from google.adk.agents.remote_a2a_agent import RemoteA2aAgent

root_agent = RemoteA2aAgent(
   name="image_scoring",
   description="Agent to give interesting facts.",
   agent_card="http://localhost:8001/a2a/image_scoring/.well-known/agent.json",

   # Optional configurations
   timeout=300.0,          # HTTP timeout (seconds)
   httpx_client=None,      # Custom HTTP client
)
```

**3\. Run A2A agent**

Now we are ready to run the agent! To run the agent execute following command from inside the top folder **image\_scoring\_adk\_a2a\_server** (Run in Cloud Shell Editor Terminal).

```
#following command runs the ADK agent as a2a agent
adk api_server --a2a --port 8001 remote_a2a
```


### 4. Test A2A agent

Once the agent is running we can now go and test the agent. First of all, let's go ahead and check the agent card. Open a new terminal using Terminal>New Terminal and run the following command (Run in the newly opened Cloud Shell Editor Terminal).

```
#Execute the following
curl http://localhost:8001/a2a/image_scoring/.well-known/agent.json
```

Executing the above should show the agent card for our [A2A](https://a2a-protocol.org/latest/) agent, which is mainly the content of **agent.json** that we created in the previous step.

Let's now send a request to the agent. We can use curl to send request to the agent (Run in the newly opened Cloud Shell Editor Terminal),

```
curl -X POST   http://localhost:8001/a2a/image_scoring   -H 'Content-Type: application/json'   -d '{
    "id": "uuid-123",
    "params": {
      "message": {
        "messageId": "msg-456",
        "parts": [{"text": "Create an image of a cat"}],
        "role": "user"
      }
    }
  }'
```

## It's Challenge Time !!
In the above request,  change the prompt by changing the " **Create an image of a cat**" line in what you want to generate.
One you run the command get the image generate here and attach to the presentation with the A2A Card 

## 11\. Clean up

Shutdown the project from the lab start console


## **Recap**

In this lab you learned to:

- Create multi agent application using [ADK (Agent Development Kit)](https://google.github.io/adk-docs/)
- Deploy the application to [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview)
- Create an Agent that can communicate using [A2A](https://a2a-protocol.org/latest/) protocol.

**Useful resources**

- [Official ADK Documentation](https://google.github.io/adk-docs/)
- [Vertex AI Agent Engine](https://docs.cloud.google.com/agent-builder/agent-engine/overview)
- [A2A protocol](https://a2a-protocol.org/latest/)
- [Cloud Run](https://cloud.google.com/run)
