<div align="center">

# Extract a SubString from a String (Delphi 7)

[Português](README.md) | English

A Delphi 7 function that **extracts the text between two characters**, with the option to skip occurrences of the start and end characters.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)

</div>

## About

A study utility for a common problem in legacy systems: pulling a value out of a configuration string or an unstructured text response.

## How it works

- `jumpChar` uses `PosEx` to find the character position, moving forward by the requested number of occurrences.
- `receiveSubString` copies the text between the two positions.

Examples:

| Text | Start | End | Skip start | Skip end | Result |
|---|---|---|---|---|---|
| `NAME='TESTE';` | `=` | `;` | 0 | 0 | `'TESTE'` |
| `SENSATO` | `S` | `O` | 0 | 0 | `ENSAT` |
| `SENSATO` | `S` | `O` | 1 | 0 | `AT` |
| `GOOGLE TRADUTOR` | `G` | `T` | 0 | 0 | `OOGLE ` |
| `GOOGLE TRADUTOR` | `G` | `T` | 1 | 1 | `LE TRADU` |

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Delphi 7 / Object Pascal | VCL form to test the function |
| StrUtils (`PosEx`) | Finding characters from a given position |
| `Copy` | Extracting the text between positions |

## Getting started

Open `prjSubString.dpr` in Delphi 7, build and run.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
