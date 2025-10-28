# Tutorial LangChain
 
Este proyecto es una guía práctica para aprender a utilizar LangChain con la API de OpenAI y a si bez entender diferentes conceptos que son necesarios para su uso. Incluye ejemplos de configuración, creación de cadenas de prompts, manejo de memoria y generación de contenido educativo.
 
## Estructura 
 
El tutorial está organizado en varios notebooks que cubren diferentes aspectos y conceptos para el uso de LangChain y OpenAI:
 
1. Guia3_IntroAPIsAI_Notebook.ipynb:
   - Introducción a las APIs de OpenAI.
   - Configuración inicial del cliente OpenAI.
   - Ejemplos básicos de generación de texto con parámetros como lo son temperature, max_tokens, y top_p.
 
2. Guia4_Introduccion_LangChain_OpenAI.ipynb:
   - Introducción a LangChain.
   - Creación de cadenas de prompts.
   - Uso de memoria para mantener contexto en conversaciones.
   - Ejemplos de flujos secuenciales y generación de contenido educativo.
 
3. hello_ai.ipynb:
   - Ejercicios prácticos para interactuar con modelos de lenguaje.
   - Generación de texto creativo y respuestas a preguntas específicas.
 
4. setup_hello_ai.ipynb:
   - Instalación de dependencias necesarias para el proyecto.
   - Configuración del entorno virtual y carga de claves API.
 
## Requisitos Previos
 
- Python 3.10 o superior.
- Cuenta en OpenAI con una clave API válida.
- Editor de código como Visual Studio Code o Jupyter Notebook.
 
## Instalación
 
Sigue estos pasos para configurar el proyecto:
 
1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/Daniel-Aldana10/AREP-TUTO-LLM
   cd AREP-TUTO-LLM
    ```
2. **Crear un entorno virtual**:
    ```bash
    # Crear entorno virtual
    python -m venv venv
    # Activar el entorno virtual
    # En Windows:
    venv\Scripts\activate
    # En macOS/Linux:
    source venv/bin/activate
    # Instalar dependencias
    pip install openai python-dotenv jupyter ipykernel
    python -m ipykernel install --user --name AREP-TUTO-LLM
    ```
3. **Configuración de variables de entorno**:
    
    Para el correcto funcionamiento se necesitara una apikey de OpenAI, por lo que se necesita crear un archivo .env en la raiz del proyecto y poner la apiKey, de la siguiente manera:

    OPENAI_API_KEY=su_clave_aqui

Luego de esta serie de pasos ya podra ejecutar los archivos .ipynb en su editor preferido.

# Capturas de pantalla de ejecución

![](images/ej1.png)

![](images/ej2.png)

![](images/ej3.png)

![](images/ej4.png)