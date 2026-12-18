# programming-fundamentals
A multi-language reference guide covering core programming concepts, data structures, and Object-Oriented Programming (OOP) in Python, JavaScript, TypeScript, and C++.

Each language folder mirrors the exact same topic layout, making it easy to look up syntax or compare how different languages handle the same concept.

## How It's Organized

The repository is split by language, and each language is broken down into numbered topics from basics to Object-Oriented Programming (OOP):

```text
programming-fundamentals/
├── python/
├── javascript/
├── typescript/
└── cpp/
    ├── 01-variables-and-data-types/
    ├── 02-control-flow/
    ├── 03-functions/
    ├── 04-data-structures/
    ├── 05-oop-classes-and-objects/
    ├── 06-oop-inheritance-and-polymorphism/
    ├── 07-oop-encapsulation-and-abstraction/
    └── 08-modules-and-packages/
```

### What's Inside Each Topic?
* **01–04 (The Basics):** Variables, types, loops, conditionals, functions, and built-in collections like lists, maps, and arrays.
* **05–07 (OOP):** Classes, objects, constructors, inheritance, polymorphism, encapsulation, and access modifiers.
* **08 (Modules):** How to split code across multiple files using imports, exports, and headers.

## How to Use This Repository

### 1. Download the Project
Open your terminal (such as PowerShell, Command Prompt, or Bash) and run the following commands to create a folder and clone the repository into it:

```bash
mkdir programming-fundamentals
cd programming-fundamentals
git clone https://github.com/mbuyelomuremela/programming-fundamentals .
```
*(Note: The `.` at the end clones the files directly into your new `programming-fundamentals` folder.)*

---

### 2. Run the Code Examples
Once the files are downloaded, stay inside the `programming-fundamentals` folder and run any example using the command for that language:

#### Python
*Requires [Python 3](https://python.org) installed.*
```bash
python python/01-variables-and-data-types/variable.py
```

#### JavaScript
*Requires [Node.js](https://nodejs.org) installed.*
```bash
node javascript/01-variables-and-data-types/variable.js
```

#### TypeScript
*Requires [Node.js](https://nodejs.org) installed.*
```bash
npx tsx typescript/01-variables-and-data-types/variable.ts
```

#### C++
*Requires a C++ compiler like `g++` installed.*
```bash
# Step 1: Compile the file
g++ cpp/01-variables-and-data-types/variable.cpp -o variable

# Step 2: Run the compiled program (Windows)
.\variable.exe

# Step 2: Run the compiled program (Mac/Linux)
./variable
```

