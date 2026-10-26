# Docente virtual — a RAG tutor for an Operating Systems course

[![tests](https://github.com/Josejucollado/rag-virtual-assistant/actions/workflows/tests.yml/badge.svg)](https://github.com/Josejucollado/rag-virtual-assistant/actions/workflows/tests.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

A question-answering assistant for the *Sistemas Operativos* course at the
Universidad de Jaén, built as my Bachelor's thesis (TFG). It answers **only**
from the course material (lecture notes, lab guides and exercise sheets), cites
the fragment behind every claim with `[n]`, and **says so when the answer is not
in the documents** instead of making one up.

The part I'm proudest of is not the chatbot but the **evaluation**: every design
decision (reranker, number of chunks, stemming, prompt style, free vs paid
generator) was measured on a hand-reviewed bank of 94 questions, with paired
statistical tests and a *noise band* that tells a real improvement apart from
the non-determinism of the LLMs themselves.

> The code, comments and UI are in Spanish, the language of the course and the thesis.

<!-- Screenshots: add docs/img/chat.png and docs/img/documentos.png and uncomment.
![Chat with cited sources](docs/img/chat.png)
-->


## License

Code under the [MIT License](LICENSE). The course material in `data/` belongs to
its authors at the Universidad de Jaén and is not covered by that license.
