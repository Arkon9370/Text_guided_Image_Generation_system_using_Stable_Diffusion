Text-guided Image Generation system using Stable Diffusion
==========================================================

This project demonstrates a text-guided image generation system that utilizes the Stable Diffusion model to create images from user-provided text descriptions.

Description
-----------

The core of this project is a Jupyter Notebook that leverages the power of the pre-trained Stable Diffusion model (runwayml/stable-diffusion-v1-5) to generate images. The user can input any text prompt, and the system will generate a corresponding image. The generated image is then displayed within the notebook.

Features
--------

*   **Text-to-Image Generation:** Creates images from text descriptions.
    
*   **Stable Diffusion Model:** Utilizes the powerful runwayml/stable-diffusion-v1-5 model.
    
*   **GPU Acceleration:** The model is moved to the GPU for faster image generation.
    
*   **Interactive:** Takes user input for the text prompt.
    
*   **Easy to Use:** The entire process is contained within a single Jupyter Notebook.
    

Requirements
------------

The following libraries are required to run this project:

*   diffusers
    
*   torch
    
*   Pillow (PIL)
    

Installation
------------

1.  Bashgit clone https://github.com/your-username/Text\_guided\_Image\_Generation\_system\_using\_Stable\_Diffusion.git
    
2.  Bashpip install diffusers torch pillow
    

Usage
-----

1.  Open the code.ipynb file in a Jupyter Notebook environment.
    
2.  Run the code cell.
    
3.  When prompted, enter your desired text description for the image you want to generate.
    
4.  The generated image will be displayed in the output of the code cell.
    

Example
-------

**Input:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   Type your text here-> cute bunnies   `

**Output:**

An image of "cute bunnies" will be generated and displayed.