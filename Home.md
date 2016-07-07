# Formula Nine Development Wiki

___This exists to document various aspects of the Formula Nine framework. At some point I will link to proper documentation.___

## But Why?

> What I cannot create, I do not understand. – Richard Feynman

**Formula Nine** is yet another PHP framework. Creating frameworks seems to be a right of passage among many developers. Heck, I've been programming for companies and myself for three decades, and even I can't avoid the notion.

Perhaps breaking the mold, I have no expectations that this framework will be used by anyone but me. While I don't put myself in the rarefied company as the likes of Richard Feynman, I do believe in the quote above. Creating a thing requires understanding a large number of aspects and characteristics of the thing, and how and for what it is used. This is my motivation for developing yet another PHP framework.

And let's face it - unless you need an industrial-grade, corporately-vetted framework for your business (and many do, as I have in the past) then what does it matter what you use as long as it passes security muster? I have a simple solution for that: use a well-vetted package for things with which I care not to fool around.

### Never Re-invent the Fiddly Bits
In fact, the very core of Formula Nine is a customization branch of [**Silex 2.0.2**](https://github.com/silexphp/Silex/tree/v2.0.2) ([`formula9/core`](https://github.com/Formula9/Core)) and [**Pimple 3.0.2**](https://github.com/silexphp/Pimple/tree/v3.0.2) ([`formula9/potion`](https://github.com/Formula9/Potion)). Yes, I actually re-branded Silex and Pimple - but not their namespaces. Why? I need to make changes that I do not wish to turn into pull requests. But why not, you ask. Because I intend to misbehave with the code in a manner that helps me but probably no one else.

### Licenses for Silex and Pimple:
* [Pimple License](https://github.com/silexphp/Pimple/blob/v3.0.2/LICENSE)
* [Silex License](https://github.com/silexphp/Silex/blob/master/LICENSE)