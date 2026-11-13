Lexer (Text to tokens)\
↓\
Parser (Tokens to Abstract Syntax Tree)\
↓\
Compiler (AST to bytecode stored in chunks)\
↓\
Virtual Machine (Executes chunks of bytecode)

# Lexer
The lexer analyzes the code byte by byte. It maintains a "current" token and modifies its type on the fly. Upon reaching a breakpoint, the lexer pushes the current token to the list of tokens.

# Parser
The parser is implemented as a Recursive Descent Parser. It attempts to match the list of tokens against patterns defined as EBNF grammars.
More information at [https://en.wikipedia.org/wiki/Recursive_descent_parser](https://en.wikipedia.org/wiki/Recursive_descent_parser)