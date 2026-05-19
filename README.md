\# 🔢 Arbitrary Precision Calculator (APC) — C



!\[Language](https://img.shields.io/badge/Language-C-blue?style=flat-square\&logo=c)

!\[Platform](https://img.shields.io/badge/Platform-Linux-orange?style=flat-square\&logo=linux)

!\[Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)



A command-line calculator written in C that performs arithmetic on \*\*numbers of any size\*\* — far beyond the limits of `int` or `long long`. Numbers are stored digit-by-digit in a \*\*doubly linked list\*\* and all operations are implemented manually, just like pen-and-paper arithmetic.



\---



\## 🔍 How It Works



```

./APC.out  99999999999  +  88888888888

&#x20;              │                │

&#x20;         create()          create()       ← each digit → linked list node

&#x20;              │                │

&#x20;        \[9]↔\[9]↔\[9]...   \[8]↔\[8]↔\[8]...

&#x20;                    │

&#x20;              addition()                 ← digit-by-digit with carry

&#x20;                    │

&#x20;             print\_list()                → Result: 188888888887

```



Each digit is stored as a separate node in a doubly linked list. Operations traverse from \*\*tail to head\*\* (least significant to most significant digit), matching how arithmetic works on paper.



\---



\## ✨ Features



\- ➕ \*\*Addition\*\* — with carry propagation

\- ➖ \*\*Subtraction\*\* — with borrow handling and sign logic

\- ✖️ \*\*Multiplication\*\* — digit-by-digit with partial sums

\- ➗ \*\*Division\*\* — repeated subtraction method

\- ➕➖ \*\*Signed numbers\*\* — supports positive and negative operands

\- 🔢 \*\*Unlimited precision\*\* — no integer overflow, ever

\- 🧹 \*\*Leading zero removal\*\* — clean results always

\- ✅ \*\*Input validation\*\* — checks operator and number format



\---



\## 🗂️ Project Structure



```

APC/

├── main.c          # Entry point — argument parsing, sign logic, operation routing

├── functions.c     # Linked list operations — create, insert, delete, compare

├── operations.c    # Arithmetic — addition, subtraction, multiplication, division

├── print.c         # print\_list() — display linked list as a number

├── header.h        # Dlist struct, macros, and all function declarations

└── makefile        # Build automation

```



\---



\## 🚀 Build \& Run



\### Compile using make



```bash

make

```



\### Or compile manually



```bash

gcc main.c functions.c operations.c print.c -o APC.out

```



\### Run



```bash

./APC.out <operand1> <operator> <operand2>

```



\---



\## 📖 Usage Examples



```bash

\# Addition

./APC.out 9898 + 79

Operand1 : 9898

Operand2 : 79

Result: 9977



\# Subtraction with negative number

./APC.out 9898 - -79

Operand1 : 9898

Operand2 : 79

Result: 9977



\# Multiplication (use quotes around \* in terminal)

./APC.out 9898 "\*" -79

Operand1 : 9898

Operand2 : 79

Result: -781942



\# Division

./APC.out 9898 / 79

Operand1 : 9898

Operand2 : 79

Result: 125



\# Very large numbers

./APC.out 999999999999999999 + 1

Result: 1000000000000000000

```



\---



\## ⚠️ Error Handling



| Situation | Message |

|-----------|---------|

| Wrong number of arguments | `INFO : give commands correctly` + usage hint |

| Invalid operator | `Error: Invalid operator` |

| Division by zero | `Error: Division by zero` |



\---



\## 🧠 Key Concepts Used



| Concept | Purpose |

|---------|---------|

| Doubly linked list | Store each digit as a node for unlimited length |

| Tail-to-head traversal | Process least significant digit first (like paper math) |

| Carry / borrow logic | Correct addition and subtraction across digits |

| Sign handling | Support `+` / `-` numbers with correct result sign |

| `makefile` | Automate multi-file compilation with `make` |

| Command-line arguments | Accept operands and operator via `argc` / `argv` |



\---



\## 👤 Author



\*\*Amar C M\*\* — Embedded Systems Engineer



\[!\[LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat\&logo=linkedin)](https://linkedin.com/in/amar-c-m-233375224) · amarcm1502@gmail.com



\---



\## 📜 License



\[MIT License](LICENSE) — free to use and modify with attribution.

