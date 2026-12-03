<div align="center">

# ⌨️ Typing Speed Test

### A simple Python command-line application to measure typing speed and accuracy.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-Command%20Line-4B5563?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-None-2EA44F?style=for-the-badge)

[View Source Code](https://github.com/Sankethks27/Typing-Speed-Test/blob/main/main.py) · [Report an Issue](https://github.com/Sankethks27/Typing-Speed-Test/issues)

</div>

---

## 📖 Overview

**Typing Speed Test** is a lightweight, terminal-based Python project that helps users practice typing and evaluate their performance. The program displays a randomly selected sentence, records how long the user takes to enter their response, and reports the typing speed in **words per minute (WPM)** and **character accuracy**.

It is a beginner-friendly project demonstrating Python fundamentals such as functions, lists, string operations, user input, random selection, and time measurement.

## ✨ Features

- 🎲 **Random sentence selection** from three predefined sentences.
- ⏱️ **Typing timer** that starts when the user begins the test and ends after their input is submitted.
- 🚀 **Words-per-minute calculation** based on the word count of the displayed sentence and elapsed time.
- 🎯 **Character accuracy measurement** by comparing the user's input with the displayed sentence at matching positions.
- 💻 **Simple command-line interface** with no third-party dependencies.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| Python 3 | Application logic and command-line interaction |
| `time` (standard library) | Measuring elapsed typing time |
| `random` (standard library) | Selecting a sentence for each test |

## 📁 Project Structure

```text
Typing-Speed-Test/
├── main.py       # Typing test implementation
└── README.md     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Install **Python 3** on your system. Check your installation with:

```bash
python --version
```

On systems where Python 3 is invoked as `python3`, use `python3` in the commands below.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Sankethks27/Typing-Speed-Test.git
   ```

2. Open the project directory:

   ```bash
   cd Typing-Speed-Test
   ```

3. Run the application:

   ```bash
   python main.py
   ```

No additional package installation is required.

## 🎮 How to Use

1. Launch the application in your terminal.
2. Read the randomly displayed sentence.
3. Press **Enter** when you're ready.
4. Type the sentence and press **Enter** to submit it.
5. Review your elapsed time, reference word count, typing speed, and accuracy.

### Example Output

```text
Type the following sentence as fast as you can:
The quick brown fox jumps over the lazy dog.
Press Enter when you are ready...

Start typing:
The quick brown fox jumps over the lazy dog.
Results:
Time taken: 12.5 seconds
Words typed: 9
Typing speed: 43.20 words per minute
Accuracy: 100.00%
```

*Illustrative output; your sentence, time, speed, and accuracy will vary.*

## 🧮 How It Works

### Typing Speed

The program calculates typing speed using the **number of words in the displayed sentence**, divided by the elapsed time in minutes:

```text
WPM = Reference Sentence Word Count / (Elapsed Time in Seconds / 60)
```

For a 9-word sentence typed in 12.5 seconds:

```text
WPM = 9 / (12.5 / 60) = 43.20
```

> **Note:** The current implementation uses the reference sentence's word count, not the number of words actually entered. As a result, incomplete input can still produce a WPM result based on the full reference sentence.

### Accuracy

The program compares each typed character with the character at the same position in the reference sentence:

```text
Accuracy (%) = (Matching Characters / Reference Sentence Length) × 100
```

Characters that are missing or entered in the wrong position reduce accuracy. Additional characters beyond the reference sentence's length are not penalized by the current calculation.

## 🔮 Future Enhancements

Potential improvements include:

- [ ] Add difficulty levels and a larger sentence collection.
- [ ] Calculate WPM using the user's actual input.
- [ ] Improve accuracy handling for insertions, deletions, and extra characters.
- [ ] Add timed test modes (e.g., 30 and 60 seconds).
- [ ] Display progress and live typing statistics.
- [ ] Track previous scores and improvement over time.
- [ ] Build a graphical or web-based interface.

## 👨‍💻 Author

**Sankethks27**  
GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

<div align="center">

If you find this project useful, consider giving the repository a ⭐!

</div>

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
