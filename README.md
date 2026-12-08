# Introduction to Object-Oriented C++

A collection of standalone C++ examples covering object-oriented programming, from classes and constructors to inheritance and polymorphism. Each `.cpp` file is an independent program; compile and run one example at a time.

## Repository map

The existing examples are kept in the repository root so their original filenames and links remain unchanged. Browse them by topic:

| Topic | Example files |
| --- | --- |
| Classes and objects | `ClssAndObj.cpp`, `multipleObjOneClass.cpp`, `MethodDefineInsidetheClass.cpp`, `MethodDefinedOutsideTheClass.cpp` |
| Constructors and destructors | `defaultConstructor.cpp`, `ParamiterizedConstructor.cpp`, `CopyConstructor.cpp`, `Desctructor.cpp` |
| Encapsulation and abstraction | `Encapsulation.cpp`, `encapsulation1.cpp`, `encapsulation2.cpp`, `abstraction.cpp` |
| Inheritance | `syntaxOfInheritance.cpp`, `typesOfInheritance.cpp`, `InheritanceEX_01.cpp`, `MultipleInheritance.cpp`, `multipleInheritace1.cpp` |
| Polymorphism and friends | `polymorphism.cpp`, `friendFunction.cpp` |
| Other examples | `BankAccount.cpp`, `creatingABankAccount.cpp`, `StudentIDCArd.cpp`, `dynamicObj.cpp`, `using this keyword.cpp`, `into.cpp` |
| Exercises | `problem_01.cpp`–`problem_10.cpp` |
| File handling | [`fileHandling/`](fileHandling/) |
| Advanced topic notes | [`topics/`](topics/) |

Some filenames retain their original spelling for compatibility with existing links.

## Build and run an example

From the repository root, compile one source file with a C++ compiler. For example:

```bash
g++ -std=c++20 -Wall -Wextra -pedantic Encapsulation.cpp -o Encapsulation
./Encapsulation
```

On Windows, run the generated program as `Encapsulation.exe`. Replace the source and output names with the example you want to run. Build outputs belong in your local build directory and should not be committed.

## Notes

- The numbered files under `topics/` are supplementary notes and may cover topics beyond the current code examples.
- Executables and object files already present in the repository are historical tracked files. `.gitignore` prevents newly generated build artifacts from being added, but does not remove those existing files.
