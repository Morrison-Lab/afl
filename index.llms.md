# Automata and Formal Languages

Code

Published

Last modified: 2026-12-17 17:23:35 (PST)

# Welcome

*Automata and Formal Languages* starts where the finite automata of CSCI 201 stop: nondeterminism, nonregular languages, grammars and pushdown automata. Deterministic finite automata are defined in the [Discrete Structures for Computing](https://morrison-lab.github.io/dsc/chapters/dfa.html) notes, and sets and functions in the [Math for Computer Science](https://morrison-lab.github.io/mcs/) notes; the pages here link to both rather than repeat them. Turing machines, computability and complexity are on the [Algorithmic Computability and Complexity](https://morrison-lab.github.io/acc/) site.

They serve WWU’s CSCI 401 and CSCI 510 (Automata and Formal Language Theory) at [Western Washington University](https://www.wwu.edu/).

## Scope

Every page is still a stub that lists its planned topics. The stub pages are:

- **Regular languages**:
  - the [Regular languages and regular expressions](chapters/regular-languages.llms.md) page
  - the [Nondeterministic finite automata](chapters/nfa.llms.md) page
  - the [Nonregular languages](chapters/nonregular-languages.llms.md) page
- **Context-free languages**:
  - the [Context-free grammars](chapters/context-free-grammars.llms.md) page
  - the [Pushdown automata](chapters/pushdown-automata.llms.md) page
  - the [Chomsky hierarchy](chapters/chomsky-hierarchy.llms.md) page

The notes are available in multiple formats:

- **HTML Website**: Navigate using the navbar for easy access to all pages
- **RevealJS Slides**: Each page can generate a presentation format with `-slides.html` suffix
- **PDF Handouts**: Each page can generate a PDF handout with `-handout.pdf` suffix
- **DOCX Documents**: Each page can generate a Microsoft Word document with `.docx` extension

## Further reading

Anil Maheshwari and Michiel Smid’s [*Introduction to Theory of Computation*](https://cglab.ca/~michiel/TheoryOfComputation/) is a free textbook that covers the topics of these notes:

- Chapter 2 covers nondeterministic finite automata, regular expressions, and the pumping lemma for nonregular languages.
- Chapter 3 covers context-free grammars, Chomsky normal form, pushdown automata, and the pumping lemma for context-free languages.

Both chapters end with exercises. The book’s Chapters 4 to 6 go on to Turing machines, decidability and complexity.

Marco Morazán’s [*Programming-Based Formal Languages and Automata Theory: Design, Implement, Validate, and Prove*](https://doi.org/10.1007/978-3-031-43973-5) (Springer, 2024) teaches the same theory by programming: readers build and test automata in FSM, a language embedded in [Racket](https://racket-lang.org/), the language of [CSCI 201](https://morrison-lab.github.io/csci201/)’s labs. It is a commercial book, not free. The Racket website lists it among its [books](https://racket-lang.org/books.html).

## License

The notes are released under the [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) license (CC BY-SA 4.0), and their code under the MIT License. The `LICENSE.md` file in the [repository](https://github.com/Morrison-Lab/afl) says which covers what.

Back to top
