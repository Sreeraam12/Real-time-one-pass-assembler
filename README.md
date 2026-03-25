🔧 Enhanced One Pass Assembler Simulator

An interactive web-based One Pass Assembler that converts assembly language into object code in real-time while visualizing the entire assembly process.

This project was developed as part of the System Programming (SWE4001) course.

📌 Overview

A one-pass assembler translates assembly instructions into machine code in a single scan of the source program.
Unlike traditional two-pass assemblers, this simulator demonstrates how:

Symbol tables are built dynamically

Forward references are resolved

H-T-E object records are generated

Object code is produced in real-time

The simulator provides a visual learning environment for understanding assembler design and system programming concepts.

✨ Features
⚙️ Real-Time One Pass Assembly

Performs assembly in a single pass

Builds symbol table dynamically

Resolves forward references automatically

Generates H-T-E object program records

▶️ Step-by-Step Execution

Manual execution (Step mode)

Automatic execution (Auto mode)

Adjustable speed control

Real-time visualization of instruction execution

🧠 Syntax Validation & Error Detection

Detects:

Missing START/END

Unknown mnemonics

Missing operands

Invalid syntax

Displays user-friendly error messages

📚 Built-in Example Programs

Includes ready-to-run assembly programs:

Basic Arithmetic & Forward References

Loop & Array Processing

Subroutine (JSUB / RSUB)

BYTE & WORD Directives

Complex Programs

📊 Live Statistics Dashboard

Displays real-time metrics:

Metric			Description
Program Length		Hex & Decimal
Instruction Count	Executed instructions
Symbols			Total labels defined
Forward References	Unresolved symbols
Text Records			Generated object records
Memory Usage	Bytes consumed
🎨 Interactive Visualization

Color-coded UI shows:

🟦 Currently executing instruction

🟩 Resolved symbols

🟧 Forward references

🟨 Generated object code

💾 Export Report Feature

Generate a complete assembler report including:

Symbol Table

Object Program (H, T, E Records)

Assembly Listing

Statistics Summary

🖥️ Technologies Used

HTML5 – Structure

CSS3 – UI & Animations

JavaScript (Vanilla) – Assembler logic & simulation

No external libraries required ✅

🧩 Supported Instructions
Machine Instructions

ADD, SUB, MUL, DIV, COMP
J, JEQ, JGT, JLT
LDA, STA, LDX, STX
JSUB, RSUB

Assembler Directives

START, END
WORD, RESW, RESB
BYTE
