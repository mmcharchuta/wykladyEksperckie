# Essays on Expert Lectures in Big Biological Data Analysis

This repository contains essays written for the Expert Lectures series on big biological data analysis at Adam Mickiewicz University. Essays are organized by semester, each in its own subdirectory.

## Author
**Mikołaj Mieszko Charchuta**
Bioinformatician working on: R&D of biopesticide peptide toxins🦠, phage therapy👾, Hi-C metagenomics 🌊 his Borat impression 🇰🇿, apiary🐝 and bikepacking🚲.

## Repository Structure

```
win2526/                  Winter semester 2025/26
├── PL_..._esej_...tex/pdf     Polish essay
├── DE_..._esej_...tex/pdf     German essay
├── lecture_notes/             Lecture notes (PDF)
└── example_esseys/            Reference essays from classmates

sum2526/                  Summer semester 2025/26
├── PL_..._esej_...tex/pdf     Polish essay
├── DE_..._esej_...tex/pdf     German essay
├── EN_..._esej_...tex/pdf     English reference translation
└── lecture_notes/             Lecture notes (PDF)
```

## Winter Semester 2025/26 (`win2526/`)

**Topic**: AI-Assisted Protein Design in the Context of Big Biological Data Analysis

- **Polish**: [`win2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex`](win2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex) / [PDF](win2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.pdf)
- **German**: [`win2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex`](win2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex) / [PDF](win2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.pdf)

The essay centers on prof. Alexandre Paschoal's lecture "When AI meets bioinformatics in biology - Decoding the Dark Genome," placing AI-driven *de novo* protein design (AlphaFold2, RoseTTAFold, diffusion models) in the context of the whole lecture series, including the genome-evolution lecture on environmental change.

Reference material used while writing: [`win2526/lecture_notes/`](win2526/lecture_notes/) and classmates' essays in [`win2526/example_esseys/`](win2526/example_esseys/).

## Summer Semester 2025/26 (`sum2526/`)

**Topic**: Repeats That Matter - Rigour and Relationships from Two Expert Lectures

- **Polish**: [`sum2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex`](sum2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex) / [PDF](sum2526/PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.pdf)
- **German**: [`sum2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex`](sum2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex) / [PDF](sum2526/DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.pdf)
- **English** (personal reference translation, not a graded submission): [`sum2526/EN_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex`](sum2526/EN_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex) / [PDF](sum2526/EN_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.pdf)

The essay covers two lectures, tied together by the theme of genomic/protein repeats:

- **Martin C. Frith** (University of Tokyo), *"Finding relationships between genetic sequences"*: his warning against "cargo cult science," and a discussion of why his repeat-masking tool [tantan](https://gitlab.com/mcfrith/tantan) and the [RepeatModeler+RepeatMasker](https://www.repeatmasker.org/dev/RepeatModeler/) pipeline solve different problems (statistical masking for alignment vs. transposable-element annotation).
- **Maria Anisimova** (ZHAW, Zurich), *"Mutation and selection on tandem repeats promote genetic and phenotype diversity across species"*: tandem repeats as a driver of protein evolution, and a follow-up correspondence about collagen-like fibrils in giant viruses that grew out of a question asked during the lecture.

Reference material used while writing: [`sum2526/lecture_notes/`](sum2526/lecture_notes/).

## Building the PDFs

Each essay is written in LaTeX. To compile one, run `pdflatex` from inside the relevant semester's directory (twice, for correct cross-references/bookmarks):

```bash
cd win2526
pdflatex PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex
pdflatex DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex

cd ../sum2526
pdflatex PL_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex
pdflatex DE_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex
pdflatex EN_Mikołaj_Mieszko_Charchuta_esej_Wykłady_Eksperckie.tex
```

Or use your favorite LaTeX editor (e.g., VS Code with LaTeX Workshop extension). Build artifacts (`.aux`, `.log`, `.out`, ...) are git-ignored.

## Language Note

Each semester's essay is written in two languages required/accepted by the course:
- **Polish**: my native language, and the native language of prof. Wojciech Makałowski
- **German**: to keep practicing a language I use daily with Central European collaborators (the summer semester I split between Vienna and Poznań; the most important bacterium for my research, *Bacillus thuringiensis*, owes its name to Thuringia)

The summer semester also includes an **English** version, kept purely as a personal reference translation.

## License

These essays are academic work submitted for university requirements.

---

*Last updated: July 2026*
