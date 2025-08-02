
 🧠 Markov Chain Text Composer

A Python-based text generation tool that uses **Markov Chains** to generate realistic and coherent text. The program learns word patterns from input text and creates new sequences based on statistical relationships. Perfect for creative writing, simulation, and learning the basics of Natural Language Processing (NLP).

---

 📌 Features

- 🔁 **Markov Chain Modeling** (Customizable order)
- ✍️ **Text Generation** with controlled length
- 🧪 **Randomized & Probabilistic Output**
- 🖥️ **Command-Line Interface** for user interaction
- 🛠️ Simple and easy to understand Python implementation

---

 ⚙️ How It Works

1. User inputs a text corpus.
2. Program builds a Markov chain model with user-defined order (e.g., unigram, bigram).
3. The model analyzes word sequences and stores prefix-suffix relationships.
4. Text is generated starting from a random prefix, following the learned transitions.
5. Output is displayed in the terminal.

---

 🚀 Getting Started

 🔧 Requirements

- Python 3.x

 ▶️ Run the Program

```
bash
python Markov_Chain_Text_Composer.py
```

You’ll be prompted to:
- Enter input text
- Choose the order of the Markov chain
- Choose the length of generated text

---

 📂 Project Structure

```
📁 Markov_Chain_Text_Composer
├── Markov_Chain_Text_Composer.py   # Main Python script
├── Project_Report.pdf              # Detailed documentation/report
└── Project_Presentation.pptx       # PowerPoint presentation of the project
```

---

 🧪 Example

> Input: “Artificial intelligence is the future of technology.”  
> Order: 2 (bigram)  
> Length: 20  

> Output (example):  
> *“Artificial intelligence is the future of technology. The future of technology is the...”*

---

 📚 Libraries Used

- `random`: For random starting point and suffix selection.
- `collections.defaultdict`: For efficient prefix-suffix mapping.

---

 💡 Future Enhancements

- Integrate neural network-based text generation
- Add GUI or web interface for ease of use
- Optimize for large text datasets
- Add style customization options (e.g., tone, mood)

---

 🙋‍♂️ Author

HARIHAR R
B.E. Computer Science  
K.Ramakrishnan College of Technology, Trichy  
📅 Project Date: June 2024  

---

 📜 License

This project is for academic and educational purposes. You are free to modify or extend it for learning or personal use.

---

> “Simple ideas like Markov chains can power surprisingly creative tools.”
