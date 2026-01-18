# 🎙️ Python Voice Assistant (Alexa Clone)

A smart, conversational voice assistant built with Python that can play music, tell jokes, search Wikipedia, and chat with you.

## ✨ Features
* **Music Player:** Plays songs directly on YouTube.
* **Knowledge:** Searches Wikipedia for summaries of people or things.
* **Web Search:** Performs Google searches for you.
* **Fun:** Tells programming jokes.
* **Daily Updates:** Tells you the current time and date.
* **Personality:** Responds to greetings and questions like "How are you?".

## 🛠️ Built With
* [SpeechRecognition](https://pypi.org/project/SpeechRecognition/) - To understand your voice.
* [pyttsx3](https://pypi.org/project/pyttsx3/) - To speak back to you.
* [pywhatkit](https://pypi.org/project/pywhatkit/) - To automate YouTube and Google searches.
* [Wikipedia](https://pypi.org/project/wikipedia/) - To fetch information.
* [pyjokes](https://pypi.org/project/pyjokes/) - To generate jokes.

## 🚀 Getting Started

### Prerequisites
Make sure you have Python installed. You will also need to install the required libraries.

### Installation
1.  Clone this repository or download the folder.
2.  Open the folder in **VS Code**.
3.  Open the **Terminal** (`Ctrl + ~`) and run:
    ```bash
    pip install speechrecognition pyttsx3 pywhatkit wikipedia pyjokes pyaudio
    ```
    *(Note: If `pyaudio` fails on Windows, run `pip install pipwin` then `pipwin install pyaudio`)*

### How to Run
1.  Make sure your microphone is connected and working.
2.  Run the script in the terminal:
    ```bash
    python main.py
    ```
3.  Wait for the message **"Listening..."** and then speak!

## 🗣️ Voice Commands to Try
* *"Play Believer on YouTube"*
* *"Who is Iron Man?"*
* *"What is the time?"*
* *"Tell me a joke"*
* *"Google search Python tutorials"*
* *"Stop"*

---
Made with ❤️ using Python in VS Code.