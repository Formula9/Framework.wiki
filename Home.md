# Formula Nine Development Wiki

This wiki is the only currently available documentation on the components of Formula Nine.

Formula Nine is a set of components written to combine packages and original sources into an opinionated form suitable to the author. It is a laboratory of experimentation, investigation and discovery mainly for the benefit of the author. This wiki, as it grows, serves as a collection of documentation drafts which later will be compiled into formal documentation.

## Why would anyone want to build yet another framework?

> What I cannot create, I do not understand. – Richard Feynman

Why would anyone __not__ want to build a framework? It is a sort of right-of-passage in recent years. It is a learning experience. It is a great way to experience the language (PHP in this case) and to broaden one's understanding and perspective. Not the least is the experience of examining packages, learning the problems of integration, modification and implementation. The best way to learn something is to do it.

Yes, **Formula Nine** is yet another PHP framework.

I have no expectations that this framework will be of use to anyone - considering the plethora of offerings on the market. While I don't put myself in the rarefied company of the likes of Richard Feynman, I do believe in the quote above. Creating a thing requires understanding a large number of aspects and characteristics of the thing, and how and for what it is used. This is my motivation for developing yet another PHP framework.

### Built on the Work of Others.

Formula Nine leverages a large amount of open source code. Many thanks to the package originators and contributors.

The foundation of Formula Nine is a customized branch of [**Silex**](https://github.com/silexphp/Silex/tree/v2.0.2) (called [`formula9/core`](https://github.com/Formula9/Core)) and [**Pimple**](https://github.com/silexphp/Pimple/tree/v3.0.2) (called [`formula9/potion`](https://github.com/Formula9/Potion)). 

The Silex Framework and Pimple Container branch branch splits retain their original namespaces. In general, the only planned alterations to either package are additions or deletions geared solely to the needs of Formula Nine. To this end, any alterations will be issued as patches or pull-requests against the unaltered original source.

I need the option of making changes that I do not wish to turn into pull requests, and I intend on misbehaving with the code in a manner that furthers the interests of the implementation.

### Abridged Directory of Packages

#### Embedded Packages

|Package                                |Version             |License  |
|---------------------------------------|--------------------|---------|
|Silex 2 Microframework|~2.0|[Silex License](https://github.com/silexphp/Silex/blob/master/LICENSE)|
|Pimple DI/SL Container|~3.0|[Pimple License](https://github.com/silexphp/Pimple/blob/v3.0.2/LICENSE)|
|Opulence QueryBuilders|~1.0|MIT|
|Opulence Cache|~1.0|MIT|


#### Main Composer Packages

|Package                                |Version             |License  |
|---------------------------------------|--------------------|---------|
|aura/sql (ExtendedPdo)                 |2.5.0               |BSD-2-Clause  |
|formula9/core (Silex)                  |v1.0.1              |MIT  |
|formula9/potion (Pimple)               |v1.0                |MIT  |
|illuminate/container                   |~5.2                |MIT  |
|illuminate/database                    |~5.2                |MIT  |
|illuminate/events                      |~5.2                |MIT  |
|illuminate/view                        |~5.2                |MIT  |
|symfony/[*]                            |~3.0:~3.1           |MIT  |
|twig/twig                              |~1.24.1             |BSD-3-Clause  |
|vlucas/phpdotenv                       |dev-master          |BSD-3-Clause-Attribution  |

#### Development/Debug Packages
|Package                                |Version             |License  |
|---------------------------------------|--------------------|---------|
|psy/psysh                              |~0.7                |MIT  |
|tracy/tracy                            |dev-master          |BSD-3-Clause, GPL-2.0, GPL-3.0  |
