# Singlish Transliteration Accuracy Testing

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue)
![Playwright](https://img.shields.io/badge/Automation-Playwright-green)
![Assignment](https://img.shields.io/badge/IT3040--ITPM-SLIIT-orange)

## Project Overview

This project is part of the **IT3040-ITPM Assignment 1** at SLIIT. The objective is to assess the accuracy of the chat-style Singlish-to-Sinhala transliteration tool provided by [Pixelssuite Chat Translator](https://www.pixelssuite.com/chat-translator). This repository contains **50 automated negative test cases** designed to identify scenarios where the transliteration fails to produce the expected Sinhala output.

## Prerequisites

To run this project, you need the following installed on your system:

- **Python:** Version 3.11 or 3.12
- **Google Chrome:** (Recommended) or allow Playwright to install its default Chromium browser

## Installation

1. Open your terminal or command prompt.

2. Navigate to the project directory:
   ```bash
   cd test_automation
   ```

3. Install the required Python libraries:
   ```bash
   pip install playwright openpyxl
   ```

4. Install the Playwright browser binaries:
   ```bash
   playwright install
   ```

## Running the Automation

To execute the tests and record results in the Excel file, use the following command:

```bash
python test_automation.py \
  --excel "Assignment 1 - Test cases.xlsx" \
  --url "https://www.pixelssuite.com/chat-translator" \
  --wait-ms 5000 \
  --type-delay-ms 80 \
  --slow-mo-ms 200 \
  --save-every 1 \
  --keep-open
```

> **Note:** Ensure the Excel file name matches exactly with the file in your directory.

## Project Structure

| File | Description |
|------|-------------|
| `test_automation.py` | The Playwright script used for automation |
| `Assignment 1 - Test cases.xlsx` | Excel sheet containing test scenarios; records *Actual Output* and *Status* |
| `README.md` | Project documentation and setup guide |

## Author

**Chandrarathna A.A.U.M** — Student ID: `IT23603936`  
SLIIT · IT3040-ITPM Assignment 1
