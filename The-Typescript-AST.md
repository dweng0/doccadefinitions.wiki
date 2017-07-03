So we've had a look at the tokens created from parsing javascript files, lets take a look at how the AST is generated from it.

## An organised mess

As we loop through we kind of want to do a couple of things. Any found namespaces need to be added to a namespaces array.
The namespace tag is anything from:
    
    @namespace
    @module
    @lends
    @memberof
    @augments
    @augment
    @extends

## A dream within a dream

if we find a namespace whilst in a namespace, we add the namespace we found to an array of namespaces for the name space we are in.

Otherwise, we add it to the root AST.

Because this is turning into inception, we borrow from the super tiny compiler. we create a visitor object to keep track of where the hell we are on our deep code voyage.

we also add classes to the AST in a similar fashion, whereby a class can be added to the root, or to a namespace. classes are found using inference from the codeline and from the jsdoc comment. the following will create a class for the AST:

    @class
    @constructor

Once we create a class branch, if the constructs is used, we can also strongly type the class constructor.

More higher level stuff, like returns, static and param can be used on the 'thing' they are describing.


