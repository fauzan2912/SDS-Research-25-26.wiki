# Getting Started

Follow these instructions to set up a local development environment for this project.

### 1. Prerequisites
*   **Git:** You must have Git installed on your system.
*   **Python:** This project uses Python 3.9+. Please ensure you have it installed.
*   **pip:** Python's package installer is required.

### 2. Cloning the Repository
First, clone the repository to your local machine using the following command:
```
git clone https://github.com/YourUsername/YourRepo.git
cd YourRepo
```

### 3. Installing Dependencies
This project's dependencies are listed in the `requirements.txt` file. Install them using pip:
```
pip install -r requirements.txt
```

### 4. Setting Up API Keys
This project requires API keys for services like OpenAI and OpenWeather. For security, we do not store keys in the repository.

1.  Create a file named `.env` in the root directory of the project.
2.  Add the following lines to the `.env` file, replacing `your_key_here` with the actual keys provided to the team:
    ```
    OPENAI_API_KEY="your_key_here"
    OPENWEATHER_API_KEY="your_key_here"
    ```
3.  The `.gitignore` file is already configured to ignore the `.env` file, so you will not accidentally commit your keys.
