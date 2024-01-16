Grants Content AI Playground
The GCAI Playground project is an AI utility designed to integrate with the LWC UI/UX framework. Its purpose is to generate text content using OpenAI in a GPT-like prompt. This project offers a sample app page that allows users to experience LWC in action.

Within this project, you will find three LWCs (Lightning Web Components). The first component is the Content Generator, which can be added to any page to enable text content generation. The second component is the Model Selector, an additional feature that can be added alongside the Content Generator as optional. This allows users to select a specific LLM (Language Model) for text generation. Third component is Modal Launcher, is a simple button can be placed on page to launch Content Generator component as modal dialog. This saves space on page. Content components UI sample page

Modal component UI sample

Prompt Templates
Templates are text snippets provided as helpers for users to quickly create text content. This feature intended for uses to save best prompt examples for later reuse Prompt Templates

About
To provide the generative text function, this project utilizes the OpenAI API. It's important to note that the project does not provide an OpenAI API key. Users are expected to have their own account and API Key to configure [Salesforce External Credential](https://help.salesforce.com/s/articleView?id=sf.nc_named_creds_and_ext_creds.htm&type=5).

Resources: Thank you to Ross Belmont for sharing detailed article [named-creds-api-key](https://github.com/rossbelmont/named-creds-api-key) that helps to connect the dots.

By default, the Content Generator component uses the gpt-3.5-turbo-instruct model for text generation. While OpenAI offers various LLMs, it's worth mentioning that certain models like gpt4 and others require a pay-use account and may take longer to produce results (over 10 seconds). Salesforce API callouts have a limit of 10 seconds, which can result in timeouts. While users are free to experiment with different models, we recommend using the default model for consistent text responses and to minimize errors.

OpenAI API Usage
This project use [OpenAI API](https://openai.com/) to provide generative text function. The project does not provide OpenAI API key, the user is expected to have their own account and API Key to configure Salesforce External Credential.

The Content Generator component use default model gpt-3.5-turbo-instruct to generate text in simple effective manner. While OpenAI has many LLMs, use of some models like gpt4 and others will require a pay-use account and will typicaly take longer time to produce results (over 10sec). Salesforce API callout has limit 10sec and will cause timeout errors. While users can experiment with various models, for consistent text responses and reduced errors we suggest to use default model.

How it works?
User is the actor who initiates the prompt, makes a request and the review the results. If text is satisfactory user can choose to copy and paste it into the Grant Kit editor. AI Process Flow

Disclaimer
[GCAI Playground] allows you to bring your own ChatGPT Account to integrate with third-party services, infrastructure and functionality from OpenAI (“ChatGPT Account”). By enabling an integration with your own ChatGPT Account, you (and your organization which you have the authority to bind) acknowledge and agree that:

(i) Both this [GCAI Playground] and Your ChatGPT Account are Non-SFDC Applications (“Solutions”) (as that term may be defined in the [Main Services Agreement](https://www.salesforce.com/content/dam/web/en_us/www/documents/legal/Salesforce_MSA.pdf)), and your use of the ChatGPT Account must comply with the applicable terms of your agreement with Open AI;

(ii) Salesforce makes no guarantees about the quality or security of these Solutions. You and your organization are responsible for evaluating these Solutions’ qualities, security, functionalities, and compliance with applicable laws and third-party acceptable use policies; and

(iii) The integration with your ChatGPT Account is not covered by your organization’s MSA with Salesforce, including any security, privacy and/or data recovery measures.

Known Issues
After initial installation on new scratch org or new org, navigating to Playground page will display an error bellow. This is due to missing API Credentials, the page try to display Model Selector component which is calling OpenAI to get list of available models, this requires API Key authentication. (Model Selector is optional and placed on the Playground for demonstration). Known issues error

Installation Instructions
Install the [package TBD] in your org.
Assign the GCAI User Permissions permission set to a user.
Click Setup, Users, and then Permission Sets.
Click GCAI User Permissions.
Click Manage Assignments, and then assign users to that permission set.
Save your changes.
Set up API Key in External Credentials as part of Named Credentials
Named Credentials
This secure management of credential secrets consist of two parts,

Named Credentials
External Credentials
Named credentials is linked as parent to External Credentials, and provide configuration on how these credentials will be used in authentication flows. There are several options that control how authorization headers or custom headers are created. Named Credentials

External credentials is what really stores the secrets securely. Once saved nobody can read or view these secrets, only refernces and use them in Apex or External services with flows. External credentials must be created before Named Credentials. Named Credentials will use this External Credentials. External Credentials

For our use case we need to generate Authorization headers for HTTP REST API requests to OpenAI using API Key. Two values we need to select is Generate Authorization Headers and Allow Formulas in HTTP headers, all these will be already selected after the installation process with metadata. What admin needs to do is on External Credential screen:

Edit Principal Edit Principal

Add API Key as name value pair. Add API Key

For the key parameter name select OpenAIAPIKey, this parameter name mast be exact. The value - OpenAI API Key. This parameter is used in a formula to securely generate Authorization header in Named Credentials {!'Bearer ' & $Credential.GCAIAPICredential.OpenAIAPIKey} Custom Header formula

Developer Documentation
Create a Scratch Org
The GrantsGuides is a Salesforce DX project that can deploy to a target org in 2 methods.

Deploy as metadata using scratch or developer org.

If you are a developer and want to customize or test-drive this app in a scratch org, this repo provides a helper script that allows for Quick Start. Follow bellow commands to set up a new scratch org.

$ git clone https://github.com/SFDO-Community/grant-content-ai.git

$ cd grant-content-ai

$ scripts/dx/dxorg <org alias> <OPTIONAL: days for scratch org. Default 30>
After this script executes the new scratch org will be created from your DevHub and source code pushed to new org. At this point you are ready to test and build. Happy blazing new trails.

There are other useful sfdx helper scripts can be found in scripts/dx directory:

dxtest <org alias> - Script to run all APEX unit tests on scratch org for this project
dxuser <org alias> - Create a QA/Test user on scratch org
Now you have new org and this app deployed, what’s next? Here are some documentation resources to get you started if you are new to SFDX.

Post Installation requirements
Grants Content AI Playground app is using OpenAI API that require authentication by configuring Salesforce Named Credentials. [Named Credentials](https://help.salesforce.com/s/articleView?id=sf.named_credentials_about.htm&type=5)

How Do You Plan to Deploy Your Changes?
Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

Configure Your Salesforce DX Project
The sfdx-project.json file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the Salesforce DX Developer Guide for details about this file.

Developer Resources
[Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
[Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
[Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
[Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)