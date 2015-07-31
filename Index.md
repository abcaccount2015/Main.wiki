# What is this thing?
SuperScript is a dialog system + bot engine for creating human-like conversation chat bots. It exposes an expressive script for crafting dialogue and features text-expansion using WordNet and information retrieval and extraction using ConceptNet.
## What comes in the box
* Dialog Engine
* Multi-User Platform for easy intergration with Group Chat systems
* Message Pipeline with POS Tagging, Sentence Analysys and Question Tagging
* Extensible Plugin Architecture
* A built in Graph database using LevelDB and each user has their own SubLevel DB.
* [ConceptNet](http://conceptnet5.media.mit.edu/) General purpose database for knowledge extraction.
* [WordNet](http://wordnet.princeton.edu/) DB for word and concept expansion.

## How it works
The message pipeline contains many steps, and varies from other implementations. When input comes into the system we convert the input into a message object. The message object contains multiple permutations of the original object and has been analyzed for parts of speech and question classification. The message is first handled by the reasoning system, before being sent to the dialog engine for processing.


## Terminology
**Topic:** the main entry point into your application. All your conversations start within a topic depending on what exactly was said the first topic could vary. SuperScript will continue to search topics until it finds a matching gambit, then replies. A topic includes one or more gambits, and each gambit includes at least one reply.

**Gambit:** a set of rules that tells the bot how to reply to a specific user action. In SuperScript, the gambit includes two parts: the input (the basis of the trigger that we match on) and one or more replies that the bot offers, either randomly or under specific conditions.

**Reply:** a specific reply given by the bot under certain conditions, and is part of a gambit. A reply can also have a series of gambits attached to them thus creating a thread of conversation.

## Triggers
Triggers form the basis of all chat conversation and create a regular expression to match input on. For example:
> + hello bot
> - Hello, human!

Will match input that is **hello bot** and reply with **Hello, human!.**

## Basic rules
Triggers are cleaned and normalized prior to being exposed to the engine. Extra whitespaces and punctuation are removed, as well matches are always case insensitive. The following rules are all identical.
> `+ hello bot`

> `+ HELLO BOT`

> `+ Hello, bot`

> `+ hello     BOT!`

Most inputs are processed by the system: spelling corrections for common spelling errors (or British spelling), idiom conversion, junk word removal, abbreviation expansion and more. This is important to make inputs easy to understand for a bot.

For example, **it’s a nice day** becomes **it is a nice day**. Greetings such as **hi, hello, hola, yo, hey** become **~emohello**.

Also, inputs coming into the system are bursted into separate message objects and handled separately. Multiple phrases are broken based on ending punctuation AND commas following WH words. Therefore, both **My name is John. What is your name?** and **My name is John, what is your name?** are split into two separate inputs: **my name is john** and **what is your name**. The reply of each gambit is concatenated back together to form the final message returned by the bot.
Note: normalization might remove some words from the input (like “really?” or “quite”), which might make rule triggering awkward sometimes.

## Wildcards
We use wildcards to allow for more natural and expressive rules. A wildcard will match one or more characters, words or tokens. Depending on the type of wildcard, the input may or may NOT be captured or saved by the system.
### Generic wildcards
Will match zero to unlimited characters, words or tokens. The input is NOT captured or saved by the system. Example:
> `+ * hello *`

> `- That is crazy.`

The rule above will match The dog said hello to the cat as well as hello world or while hello.

### Variable length wildcards
If you want to only allow a few words though, you might consider using a variable length wildcard. The syntax for variable length wildcards is *~n, where n is the maximum number of words you want to let through. For example, *~5 will match any zero to five words. 
Input
> `+ *~1 hello`

> `- That is crazy.`

The above will now match hello and hello John but fail to match hello John Doe. The input is NOT captured by the system. 
Variable length wildcards are great for capturing input where an adjective might be slipped in before a noun.

### Exact length wildcards
If you know exactly how many words you want to accept, but don't want to list what the words are, then an exact length wildcard might be what you're after. 