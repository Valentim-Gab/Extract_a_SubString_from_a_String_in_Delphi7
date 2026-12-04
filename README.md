<div align="center">

# Extract a SubString from a String (Delphi 7)

Português | [English](README.en.md)

Função em Delphi 7 que **extrai o trecho de um texto entre dois caracteres**, com opção de pular ocorrências do caractere inicial e do final.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)

</div>

## Sobre

Utilitário de estudo para um problema comum em sistemas legados: pegar um valor de dentro de uma string de configuração ou de um retorno de texto sem estrutura.

## Como funciona

- `jumpChar` usa `PosEx` para achar a posição do caractere, avançando o número de ocorrências pedido.
- `receiveSubString` copia o trecho entre as duas posições encontradas.

Exemplos:

| Texto | Início | Fim | Pular início | Pular fim | Resultado |
|---|---|---|---|---|---|
| `NAME='TESTE';` | `=` | `;` | 0 | 0 | `'TESTE'` |
| `SENSATO` | `S` | `O` | 0 | 0 | `ENSAT` |
| `SENSATO` | `S` | `O` | 1 | 0 | `AT` |
| `GOOGLE TRADUTOR` | `G` | `T` | 0 | 0 | `OOGLE ` |
| `GOOGLE TRADUTOR` | `G` | `T` | 1 | 1 | `LE TRADU` |

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Delphi 7 / Object Pascal | Formulário VCL para testar a função |
| StrUtils (`PosEx`) | Busca de caracteres a partir de uma posição |
| `Copy` | Extração do trecho entre as posições |

## Como executar

Abra `prjSubString.dpr` no Delphi 7, compile e execute.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
