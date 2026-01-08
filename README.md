# Elle 💙 - Mental Health AI Companion

Elle is a compassionate and intelligent mental health assistant designed to provide emotional support, crisis intervention, and therapeutic guidance for students and individuals seeking help. built with **Streamlit** and **Google Gemini AI**, Elle adapts its personality and responses based on the user's emotional state.

## 🌟 Key Features

*   **Adaptive Persona System**: Elle automatically detects your emotional state and switches between specialized roles:
    *   🤗 **Empathetic Companion**: For general chat and emotional support.
    *   🛑 **Suicide Prevention**: Uses QPR (Question, Persuade, Refer) techniques for crisis situations (includes helpline resources).
    *   😡 **Anger Management**: Helps de-escalate frustration and identify triggers.
    *   💪 **Motivational Coach**: combating depression and low self-esteem.
    *   🧠 **CBT & DBT Specialists**: Cognitive Behavioral and Dialectical Behavior Therapy techniques.
*   **Knowledge Base Parsing (RAG)**: Upload your own PDF documents (e.g., self-help guides, textbooks) and ask Elle questions specifically about them.
*   **Multimodal Interaction**:
    *   🗣️ **Voice Interaction**: Speak to Elle and hear her responses (Speech-to-Text & Text-to-Speech).
    *   🖼️ **Visual Calming**: Generates soothing image descriptions and displays relevant therapeutic imagery.
*   **Session Analytics**: Tracks your conversation history and summarizes sessions to monitor your mental well-being over time.

## 🚀 Getting Started

### Prerequisites

*   Python 3.8+
*   A Google Cloud Project with Gemini API access.

### Installation

1.  **Clone the repository** (or download the source code).
2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Set up Environment Variables**:
    *   Create a `.env` file in the root directory.
    *   Add your Google Gemini API key:
        ```env
        GEMINI_API_KEY=your_api_key_here
        ```

### Running the App

```bash
streamlit run Final_Code.py
```

## 🛠️ Built With

*   **Streamlit**: For the interactive web interface.
*   **Google Gemini Pro**: For advanced natural language understanding and generation.
*   **LangChain**: For document processing and RAG implementation.
*   **SpeechRecognition & pyttsx3**: For voice capabilities.

## 🤝 Contribution

Feel free to fork this project and submit pull requests. We welcome improvements to the therapeutic prompts and UI!

## ⚠️ Disclaimer

Elle is an AI assistant, not a licensed mental health professional. If you are in immediate danger, please contact local emergency services or a suicide hotline immediately.