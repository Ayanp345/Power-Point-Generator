# Power-Point-Generator
PowerPointGenerator is a Python-based tool that automates the creation of professional PowerPoint presentations using generative AI models, integrating text/content synthesis with slide and image generation




Features------>
Generates detailed presentation outlines for any topic using the Gemini API.​

Automates slide creation, including title, content, image, and conclusion slides.​

Suggests and downloads suitable images to enhance slides by using AI-powered descriptions and Pexels API integration.​

Flexible customization: specify topic, number of slides, and API keys for Gemini and Pexels.​

Saves output directly as a standard .pptx file.​

Technologies Used----------------->

Python 3

google-generativeai

python-pptx

Pillow

requests

python-dotenv

Pexels API (for image retrieval)​





Installation-->

bash
pip install google-generativeai python-pptx Pillow requests python-dotenv
Set up your API keys for the Gemini (Google Generative AI) and Pexels services in a .env file or pass them directly to the script.​



Usage----->

python
from PowerPointGenerator import PPTGenerator

generator = PPTGenerator(apikey="your_gemini_api_key")
generator.generate_presentation(
    topic="Your Topic Here",
    numslides=6,
    outputpath="output.pptx"
)
Slides are automatically generated with AI-powered outlines and optional images, resulting in a polished presentation ready for use.​






Results----->

The generated PPT includes:---->

Well-structured content slides (e.g., Introduction, Background, Key Concepts, Applications, Conclusion).​

Relevant images with descriptive content suggested by generative AI.​

Direct export as a .pptx file usable in all major presentation software.​

Credits------>

Developed by Ayan Panja (OG AI Engineer) and available for adaptation by anyone interested in automating presentation generation with AI.​

