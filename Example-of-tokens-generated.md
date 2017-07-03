As the compiler goes through each file it looks for opening comments and builds up a set of tokens for for each opening comment found. Lets take a look at that.

Lets say we have a file that has following in it:

    /**
    * Represents a book.
    * @constructor
    * @param {string} title - The title of the book.
    * @param {string} author - The author of the book.
    */
    function Book(title, author) {
    var test = true;
    }

## Syntactic breakdown

The first thing the parser does is look for opening tags `/**`
then it looks for two things, and the code will fork based on this. if it finds non-special text characters (letters and numbers). It will infer that that is a comment and store it as.

If the parser finds the @ symbol it will store it as an 'atValue'. If an at value is found, then until a new line is found '/r/n/' it will associate any other findings with that at value.

## The result

So the function above would result in:

    {
            "cursor": 29,
            "comment": "Represents a book.\r\n ",
            "codeLine": [],
            "commentLineToken": [{
                  "atValue": "constructor",
                  "curlyValue": "",
                  "name": "",
                  "comment": "\r"
            }, {
                  "atValue": "param",
                  "curlyValue": "string",
                  "name": "title",
                  "comment": "  - The title of the book.\r"
            }, {
                  "atValue": "param",
                  "curlyValue": "string",
                  "name": "author",
                  "comment": "  - The author of the book.\r"
            }]
    }

## There's more

You need more then just the comment information, though. You need the 'thing' the comments are associated with, alas we have `"codeLine": [],`.

## What is codeline?

Codeline is used to read the first line of the 'thing' the comment is associated with, it tokenizes it and stores it with the comment tokens. So now, our tokenized file looks like this:

      {
            "file": "doctest.js",
            "blockTokens": [{
                  "cursor": 29,
                  "comment": "Represents a book.\r\n ",
                  "codeLine": [{
                        "type": "name",
                        "value": "function"
                  }, {
                        "type": "name",
                        "value": "Book"
                  }, {
                        "type": "paren",
                        "value": "("
                  }, {
                        "type": "name",
                        "value": "title"
                  }, {
                        "type": "name",
                        "value": "author"
                  }, {
                        "type": "paren",
                        "value": ")"
                  }],
                  "commentLineToken": [{
                        "atValue": "constructor",
                        "curlyValue": "",
                        "name": "",
                        "comment": "\r"
                  }, {
                        "atValue": "param",
                        "curlyValue": "string",
                        "name": "title",
                        "comment": "  - The title of the book.\r"
                  }, {
                        "atValue": "param",
                        "curlyValue": "string",
                        "name": "author",
                        "comment": "  - The author of the book.\r"
                  }]
            }]
      }

You can see, we've stored codeline information that is pretty useful.

We the information we have we could infer:
* We have a class `@constructs`
* called books `codeline.name`
* that takes two parameters
    * `title: string`
    * `author: string`
* that doesn't return anything `@returns`
* and is not public `@public`
