# Tutorials

## Quick start

Welcome to Kaas, this guide will walk you through the installation process and show you how to start chatting with a remote LLM in no time.

### Installation

1. Download the latest release for your operating system from the [Releases page](https://github.com/0xfrankz/Kaas/releases). Kaas currently supports Windows(64-bit), macOS and Linux.
2. Install the application:
   - Windows: Run the Microsoft Installer (.msi file) or [NSIS](https://nsis.sourceforge.io/Main_Page) Installer (-setup.exe file)
   - macOS: Run the .dmginstaller
   - Linux: Use the appropriate package manager for your distribution (e.g., .deb for Debian/Ubuntu, .rpm for Fedora)
3. Launch Kaas from your applications menu or desktop shortcut.

### Set up a Model

1. Hover over the side navigation bar on the left and click **Models**. This will bring you to the Models page.

<div align="center">

![edited models_empty](https://github.com/user-attachments/assets/4ec4e78f-1296-40e4-b4c7-7b830dc75613)

</div>

2. Click **Create new model** button, it will open a dialog that asks you to pick a provider you want to create model with

3. Each provider requires a difference set of fields to be filled, so that you can successfully access its APIs. For example, to use OpenAI, you need to fill it your API Key (_kept in a database on your device_) and name of the model you want to use. For OpenAI and Ollama, you can load available models by clicking the **Load from API" button, or you can choose to fill in the model name manually.  
_Note: if you have enabled Proxy on the Settings page, the request to load models will go through proxy too._

4. Once you filled all the required fields, click **Save**.

5. You should now see the model you just created under the Your Models section.

### Start a Conversation
