Welcome to the official guide on learning Obino. This single page will go through everything you need to know about the language.

# 1. Installation
Read the [README file](https://github.com/obinolang/obino/blob/main/README.md) for installation information.

# 2. Hello, World!
It is simply tradition that the first program you create in a certain programming language is one that emits "Hello, World!" onto the console. So, we best not reinvent the... it's not a wheel... traditions, I suppose?
***
Create an Obino file titled `hello.obn`, in whatever folder you like. Just make sure the folder is something that you'll remember, like `obino-test`. Input this into your Obino file:
```obn
import "@io"
void main()
    io.println("Hello, World!")
```
And in your terminal at this particular folder, run:
```sh
# If you're on Windows, add .exe to the end of the first command
obino hello.obn -o hello
./hello
```
And hopefully, you should see "Hello, World!" on the output.

We're dragging you into the deep end a bit here, so let's explain everything.
***
Firstly, the `void main()` structure creates a function. A function is a piece of code that can be run ("called") at any point during your code. `main()` is a very special function because the program automatically runs this function whenever your program is run. The code inside of this function - indented - is known as the body.

Secondly, the `import "@io"` segment takes a library called "io" from the standard library. In less nerdy terms, imagine there is a massive book shop called The Standard Library™. To get a book from this shop, you ask for an import, very respectfully and kindly, with a little @ symbol just to make sure you're getting it from this particular fancy shop in particular.

You ask for "io", which stands for "input and output", and you are given a bunch of functions made specially for you. "io" is, oddly and confusingly enough, also called a library. From now on, whenever I say the standard library, I'm referring to the book shop, and when I say library, I'm referring to a book. @io contains a bunch of useful functions for getting input and output, hence its name, from the user.

Thirdly, `io.println()` is a function from our beautiful library of input and output - we can tell because we begin this with `io.` - called `println`. `println`, or "print line" if you want to use proper English, takes in "arguments" (inputs) which are then spat onto the console, or terminal, or shell, or prompt, or Bash, or whatever you want to call it. The quotation marks create what we call a string. A string essentially acts as a sequence of characters smashed together to form any piece of text that can exist, more or less. We also see a string when we steal `"@io"` from The Standard Library™.

Fourth...ly? I don't think that word exists, but I digress, because we have better to do. When you run the Obino "compiler", it gets your file as input, does some magic-ery, and abracadabra, you have your executable file. You then run it by typing `./` and then the name of the executable file and it runs beautifully. Congratulations, you just learnt how to write three lines of code in Obino.