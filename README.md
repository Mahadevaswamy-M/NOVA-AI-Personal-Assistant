# NOVA – Voice-Driven Desktop Assistant

NOVA is an AI-powered desktop personal assistant developed using Python and PySide6. It combines natural-language conversations with selected local desktop productivity commands.

The project integrates the OpenAI API for AI-powered interaction and provides a desktop interface for supported assistant features.

## Features

- **AI Conversation:** Interact with NOVA using natural-language prompts.
- **Desktop Interface:** Graphical user interface developed with PySide6.
- **Local Commands:** Perform supported tasks such as date/time queries and calculations.
- **Application Launching:** Open supported installed applications on macOS.
- **Voice Interaction:** Optional voice input and output.
- **File Generation:** Generate code and text files in a dedicated workspace.
- **Contextual Conversation:** Maintain recent conversation context using local memory.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PySide6 | Desktop GUI |
| OpenAI API | AI-powered conversations |
| python-dotenv | Environment configuration |
| psutil | System information and process utilities |
| unittest | Testing |

## Project Structure

```text
NOVA-AI-Personal-Assistant/
│
├── app/
├── tests/
├── ui/
├── .env.example
├── .gitignore
├── main.py
├── requirements.txt
├── requirements-voice.txt
├── launch_mac.command
└── README.md
```

## Requirements

- Python installed on your computer.
- An OpenAI API key for AI-powered features.
- Internet connection for cloud AI functionality.
- macOS for the documented operating-system-specific application-launching features.

The PySide6 interface is described as cross-platform, but the operating-system-specific features have not been verified on Windows or Linux.

## Installation and Setup (macOS)

**1. Clone the repository**

```bash
git clone https://github.com/Mahadevaswamy-M/NOVA-AI-Personal-Assistant.git
cd NOVA-AI-Personal-Assistant
```

**2. Create a virtual environment**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**4. Configure the API**

Copy `.env.example` to `.env` and enter the required configuration values shown in the example file.

Keep your API key private. Never upload your `.env` file to GitHub.

**5. Launch NOVA**

```bash
python main.py
```

## Optional Voice Setup

Install the additional voice dependencies:

```bash
python -m pip install -r requirements-voice.txt
```

Grant microphone permissions when prompted by your operating system.

## Example Commands

Try interacting with NOVA using prompts such as:

- Hey NOVA
- Explain machine learning in simple terms.
- Open YouTube.
- Calculate 25 * 4.
- Create a Python file containing a prime-number program.
- Create an HTML portfolio page.

## Testing

Run the existing test suite:

```bash
python -m unittest discover -s tests -v
```

Check Python files for compilation errors:

```bash
python -m compileall -q .
```

## Security and Limitations

- API keys should remain in local environment configuration.
- API usage may incur charges.
- Generated files are saved in a dedicated workspace.
- NOVA does not overwrite existing generated files or execute generated programs.
- Generated code should be reviewed before execution.
- NOVA is not an unrestricted computer-control system.
- Some desktop actions are specific to macOS.

## Future Improvements

- Improve cross-platform compatibility.
- Add more desktop productivity features.
- Improve voice interaction.
- Expand automated testing.
- Enhance the desktop user interface.

## About the Developer

**Mahadevaswamy M**

MCA Student | Aspiring Software Developer

GitHub: https://github.com/Mahadevaswamy-M

Developed as a personal academic software project.
