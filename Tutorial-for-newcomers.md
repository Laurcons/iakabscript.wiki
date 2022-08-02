Thanks for your interest in IakabScript! This tutorial aims to give you the knowledge you need to begin empowering your applications with the heart, soul and energy of Edward.

**Note:** This tutorial is intended to work with the version of the specification found in the `issi` branch, specifically [this version (01.08.22-2)](https://github.com/Laurcons/iakabscript/blob/4e07ecea06a6996cb373314233dfa30154525ff8/SPEC.md). The official interpreter is not yet ready to execute IS code up to the spec, so there's no way to run the code mentioned here yet. Stay tuned!

## What is IakabScript?
IakabScript (IS) is an interpreted, dynamic, imperative programming language designed to mimic with utmost accuracy the way that our beloved Edward Iakab speaks, and makes use of words. If you aren't having fun while you code in IakabScript, you're doing it wrong.

## Step 1. How do I even start?
_TODO: add interpreter setup instructions here_

## Step 2. Transcending the iakab-realm and saying "Hello!" to the world
To write IakabScript, you need to write sentences. Every sentence must be some sort of statement: declaration, assignment, or function call. Let's take Hello World in IakabScript and analyse it.

```
hoho zic "Buna ziua, lume!" hoh
```

You can see that the code gets right to business, with no useless boilerplate like _other_ languages. Also, it reads naturally. Well, as natural as you can get from Edward.

This is basically just a built-in function call to `zic`, which accepts any number of arguments and prints them in the standard output. Notice the `hoho` and `hoh` keywords, which are part of the function call syntax.

If you are a normal human person who has coded before, you might find it normal that the `Buna ziua, lume!` string is surrounded by double quotes `"`. But if you're Edward, you might find it absolutely disgusting. Well, that's normal. But rest assured that, aside from the period `.` (which is not even required to use), this is the only bit of punctuation that you will ever see in IakabScript. Oh, and if you want to have a double quote in your string, tough luck. That's already crossing the line.

## Step 3. Getting input from The Human
Generally, it is useful to gather information from The Human that sits at the controls and interacts with your program. You can do that with the builtin function `zi`. Consider this code that takes a string from The Human and prints it to the console.
```
nu deci nume ii hohoh zi
nu deci mesaj ii "ce faci ba " plus nume
hoho zi mesaj hoh
```
There's a bit to unpack about this code, but I'm sure you got the gist of it just by how naturally it reads.

Firstly you might have noticed the variable declaration syntax, `nu deci [var] ii [expression]`. Declaring variables in a dynamic language is not something that the cool kids do, but sadly we just have to put up with this nuisance. Every variable must be declared before use, and must always have a value. The values in IS can be numbers, strings, arrays, or the `nui` keyword, which means "nothing".

Then there's that weird function call using the `hohoh` keyword. If the function you're calling doesn't have any parameters, you need to use the `hohoh [function]` syntax to call it. Also, you might have figured out by now that functions in IS have return values. Therefore you can put functions into expressions (just like a normal language, really). In particular, the `zi` builtin function reads a string from the keyboard and returns it.

This is also your first interaction with an operator! You can see that you can join two strings together using the `plus` operator.

## Step 4. Printing "42069 #blazeit" to the console
In this step you will learn about the magic world of numbers in IS. Spoiler alert: THERE'S NO NUMBERS!

That's right, numbers are ew, and Ed would hate the sh*t out of them. That's why IS has a special syntax for numbers: `ezzzz`, `ggggg` and `nbbb` are all valid number representations in IS, and they represent 10000, 5 and 8, respectively.
* A number literal can be formed of only `g`s. In this case, the represented number is the count of `g`s in the string. Eg. `gggggg` is 6.
* A number literal can start with an `e` and be followed by a number of `z`s. In this case, the number is 10 raised to the count of `z`s. Eg. `ezz` is 100.
* A number literal can start with two `e`s and be followed by a number of `z`s. In this case, the number is 10 raised to _minus_ the count of `z`s. Eg. `eezzz` is 0.001.
* A number literal can be composed of only `n`s and `b`s. This is just a binary representation of an unsigned integer, where `n` is 1 and `b` is 0. Eg. `nbbb` is 1000(2) = 8.

This is everything you need to understand the following piece of code.
```
nu deci patrudoizerosasenoua ii stai
  gggg ori ezzzz plus stai     <3 40000
  gg ori ezzz plus stai        <3  2000
  gggggg ori ez plus stai      <3    60
  nbbn                         <3     9
nu deci strUnu ii hoho fatext patrudoizerosasenoua hoh
nu deci strDoi ii " #blazeit"
hoho zic strUnu plus strDoi hoh
```
This code also reads naturally. Well, apart from the number notation, which only Edward can read naturally.

You can see how we've used the keyword `stai` to split a long statement into several lines. This keyword is necessary because normally the end of a line marks the end of a statement. Also notice the `<3` syntax, which is just a line comment that you can place anywhere.

It's important to note that all the text after a `stai` is not relevant to the language syntax. The IS team advises you to get creative with your `stai` statements, and suggests that you harass the reader of your code with them. Please note that your interpreter might get upset too.

Also note the `fatext` function call. That's just a builtin that takes a number and converts it into a string, in Human form.

## Step X?
_TODO: add a tutorial section involving arrays, after ISSI finishes its work on them_

## Done!
You are now a IakabScript guru, and can hack even NASA using the power of Iakab. Have a great journey!

- Bubu