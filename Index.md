# What is this thing?

SuperScript is a dialog system + bot engine for creating human-like conversation chat bots. It exposes an expressive script for crafting dialogue and features text-expansion using WordNet and information retrieval and extraction using ConceptNet.

## What comes in the box

* Dialog engine
* Multi-user platform for easy intergration with group chat systems
* Message pipeline with POS tagging, sentence analysys and question tagging
* Extensible plugin architecture
* A built in graph database using LevelDB and each user has their own SubLevelDB.
* [ConceptNet](http://conceptnet5.media.mit.edu/), a feneral purpose database for knowledge extraction.
* [WordNet](http://wordnet.princeton.edu/), a database for word and concept expansion.

## How it works

The message pipeline contains many steps, and varies from other implementations. When input comes into the system we convert the input into a message object. The message object contains multiple permutations of the original object and has been analyzed for parts of speech and question classification. The message is first handled by the reasoning system, before being sent to the dialog engine for processing.

## Terminology

* **Topic**: the main entry point into your application. All your conversations start within a topic depending on what exactly was said the first topic could vary. SuperScript will continue to search topics until it finds a matching gambit, then replies. A topic includes one or more gambits, and each gambit includes at least one reply.
* **Gambit**: a set of rules that tells the bot how to reply to a specific user action. In SuperScript, the gambit includes two parts: the input (the basis of the trigger that we match on) and one or more replies that the bot offers, either randomly or under specific conditions.
* **Trigger**: a rule that analyzes the user input and tries to match specific conditions.
* **Input**: the message sent by the user to the bot.
* **Reply**: a specific reply given by the bot under certain conditions, and is part of a gambit. A reply can also have a series of gambits attached to them thus creating a thread of conversation.

## Triggers

Triggers form the basis of all chat conversation and create a regular expression to match input on. In SuperScript, triggers are identified by `+ ` in front of them, and replies by `- `. The example below is a simple gambit and includes a trigger and a reply:

```
+ hello bot
- Hello, human!
```

If the user input is **hello bot**, the system will reply with **Hello, human!.**

## Basic rules

Triggers are cleaned and normalized prior to being exposed to the engine. Extra whitespaces and punctuation are removed, as well matches are always case insensitive. The following rules are all identical.

```
+ hello bot
+ HELLO BOT
+ Hello, bot
+ hello     BOT!
```

Inputs are processed by the system to make them easy to understand for a bot:
* cleaning and normalization
* spelling corrections for common spelling errors (or British spelling)
* idiom conversion
* junk word removal
* abbreviation expansion and more.

Examples:

* **It’s a nice day** becomes **it is a nice day**.
* Greetings such as **hi, hello, hola, yo, hey** become **~emohello**.

> **Warning**: normalization might remove some words from the input (like “really?” or “quite”), which might make rule triggering awkward sometimes.

Also, inputs coming into the system are burst into separate message objects and handled separately. Multiple phrases are broken based on ending punctuation AND commas following WH words. The reply of each gambit is concatenated back together to form the final message returned by the bot.

```
+ my name is john
- Hi John!

+ what is your name
- My name is Ava.
```
* An input like **My name is John, what's your name?** is split into two separate inputs and normalized: **my name is john** and **what is your name**. Then the bot looks for matches for both inputs, and then concatenates the replies, before replying to the user with **Hi John! My name is Ava.**


## Wildcards

We use wildcards to allow for more natural and expressive rules. A wildcard will match one or more characters, words or tokens. Depending on the type of wildcard, the input may or may NOT be captured or saved by the system.

### Generic wildcards

Will match zero to unlimited characters, words or tokens. The input is NOT captured or saved by the system.

```
+ * hello *
- That is crazy.
```
* Matches **The dog said hello to the cat**.
* Matches **Hello world**.
* Matches **While hello**.

### Variable length wildcards

If you want to only allow a few words though, you might consider using a variable length wildcard. The syntax for variable length wildcards is `*~n`, where `n` is the maximum number of words you want to let through. 

```
+ hello *~2
- That is crazy!
```

* Matches **Hello!**
* Matches **Hello John!**
* Matches **Hello John Doe**
* Does not match **Hello John George Doe**

Variable length wildcards are great for capturing input where an adjective might be slipped in before a noun.

### Exact length wildcards

If you know exactly how many words you want to accept, but don't want to list what the words are, then an exact length wildcard might be what you're after.

The syntax is ***n **, where **n** is the exact number of words you want to let through.
```
+ hello *2
```
The above will now match Hello John Doe but fail to match hello or hello John. The wildcards will be captured by the system and can be used in replies.

### Min-max wildcards
```
+ hello *(2-4)
```
These are useful if you want to capture, let’s say, at least 2 words but no more than four words. The syntax is ***(min-max)**. The above example will match **hello John Doe, hello John and Mary Doe**, but will fail to match **hello John or hello John, Joe and Mary Doe**.

If you use ***(n)**, this is the equivalent of ***n** (exact length wildcards). The wildcards are captured by the system and can be used in replies.

## Alternates
Alternates are used when you have a range of words that could fit into the rule, but one is required.
```
+ I go by (bus|train|car)
```
The above will match **I go by bus, I go by train** or **I go by car**. The alternate in the input is captured by the system and can be used in replies.

## Optionals
Optionals can be used to add an extra optional word:
```
+ my [big] red balloon [is awesome]
```
The above will match all these inputs:
* my red balloon
* my big red balloon
* my red balloon is awesome
* my big red balloon is awesome

Optionals are not captured by the system.

## Wordnet expansion
WordNet is a database of words and ontology including hypernym, synonyms and lots of other neat relationships between words. SuperScript is using the raw WordNet library, as well it has expanded it to include fact tuples and provide even more relationships, through its scripted fact graph database.
These terms are expanded by using a tilde ~ before the word you want to expand.
```
+ I ~like ~sport
```
This example will match any of these:
* I like hockey
* I love baseball
* I care for soccer
* I prefer lacrosse

## Parts of speech
When input comes into the system, we tag it and analyze it to help make sense of what is being said. SuperScript has a few tagged keywords you can use in triggers. These tags can also have a numeric value attached to them to get even more specific
* <noun>, <nounN>, <nouns>
* <adjective>, <adjectiveN>, <adjectives>
* <verb>, <verbN>, <verbs>
* <adverb>, <adverbN>, <adverbs>
* <pronoun>, <pronounN> <pronouns>
* <name>, <nameN>, <names>
```
+ <name1> is [more|less] <adjectives> than <name2>
```
will match **Tom is taller than Mary** or John is less disciplined than Jack.

Note that pronouns are a subclass of nouns, so “I”, “you”, “her” will match both `<noun>` and `<pronoun>`.

For an input like I’m an engineer, the system will normalize it to I am an engineer then tag it:
```
taggedWords: 
  [ [ 'I', 'NN' ],
    [ 'am', 'VBP' ],
    [ 'an', 'DT' ],
    [ 'engineer', 'NN' ],
```

The <noun> only matches the first noun in the lookup, where <nouns> matches all nouns, therefore
* I am a <noun> will match I am a I 
* I am a <nouns> Will match I am a I or I am an engineer
* I am a <noun2> Will match I am a cow or I am an engineer

## Question types
We can identify questions (with or without the ending question mark) in the input, so you can create specific rules (by using ? to begin your trigger pattern in SuperScript, or selecting from the droplist in the editor.
```
+ Will you do *                        | All question types ▾
- Hmmm, let me get back to you on that.
```
SuperScript can go one step further and disseminate between different question types:
* Question word (who, what, where, when, why).
* Choice questions (this or that)
* Yes/No questions
* Tag questions (He is bald, isn’t he?)

**Examples**
```
+ *store       |   Question word ▾
```

matches **Who went to the store?** and also **Why did you go to the store?** but will fail to match **Is this your store?**

```
+ Is your car *       |   Choice question ▾
```
matches **Is your car green or blue?** but will fail to match **Is your car green?**


## Input types
We can also match based on the type of input. In the future, we may look at other types of classification that follow more linguistic types like speech acts (http://www.wikiwand.com/en/Speech_act) and adjacency pairs.

SuperScript supports 8 broad categories and over 40 sub-categories with 80% accuracy:
**ABBR**		**abbreviation**
  abb		abbreviation
  exp		expression abbreviated
**ENTY**		**entities**
  animal	animals
  body		organs of body
  color		colors
  creative	inventions, books and other creative pieces
  currency	currency names
  event		events
  food		food
  instrument	musical instrument
  lang		languages
  letter		letters like a-z
  other		other entities
  plant		plants
  product	products
  religion	religions
  sport   	sports
  substance	elements and substances
  symbol	symbols and signs
  technique	techniques and methods
  term    	equivalent terms
  vehicle 	vehicles
  word    	words with a special property
**DESC**      	**description and abstract concepts**
  def     	definition of sth.
  desc    	description of sth.
  manner  	manner of an action
  reason  	reasons
**HUM**       	**human beings**
  group   	a group or organization of persons
  ind     	an individual
  title		title of a person
  desc    	description of a person
**LOC**       	**locations**
  city    	cities
  country 	countries
  mountain	mountains
  other   	other locations
  state   	states
**NUM**       	**numeric values**
  code    	postcodes, phone number or other codes
  count   	number of sth.
  expression	numeric mathematical expression
  date    	dates
  distance	linear measures
  money   	prices
  order   	ranks
  other   	other numbers
  period  	the lasting time of sth.
  percent 	fractions
  speed   	speed
  temp    	temperature
  size    	size, area and volume
  weight  	weight

Here are some examples:
```
+ * phone *          |?:NUM:code ▾
```
will match **My phone is 415-315 9862.**

Input types are different from concepts or parts of speech because they are made up of more than one word. LOC, for example, usually starts with “Where” then drills into a region or other complementary word.

## Conversations
For conversation to really flow you need to have more than one exchange. can recall the previous thing said and continue to build off of that:
```
+ *
- What is your favorite color? ```
                                 + *1
                                 - This is my favorite color, too!
                                 ```
```
In SuperScript syntax, it looks like this:
```
+ * 
- What is your favorite color?

  + *1
  % What is your favorite color?
  - This is my favorite color, too!
```

Let's walk though this example. Some input comes into the system and the open wildcard matches and replies with **What is your favorite color?**. When the next input comes into the system, we first check the history and see if the previous reply has more dialogue. This is noted by the **% What is your favorite color?** line in SuperScript. We pull the next trigger, in this case it is ***1** meaning one word. The bot then replies with **This is my favorite color, too!**.
In conversations like this, we always try to match forward, but once there is no more matches we don't walk back up the tree, we reset back to the Random Topic. Also, * in conversation threads have the same weight as topic level * wildcards.


## Replies
We have seen examples of replies in some of the above examples. Replies appear exactly as they are written–grammar, mistakes and all.
### Basic replies
```
+ Hello *
- Hi, good to see you!
```
If you write more replies, the system will choose a random one, deliver it to the user and then discard it, so it is never used again. If the user asks the same question again, he will be delivered one of the remaining answers and that answer is discarded, too, and the process repeats until there are no more answers. So it is a good idea to have a few replies for every trigger. This will also keep your dialogue less robotic and more natural.
```
+ Hello *
- Hi, good to see you!
- Hey, welcome back!
- Hello to you too!
```
If we don’t want an answer to be discarded from a set of replies, we can add **{keep}** in front of it. This is especially useful in conversations, or to make sure the user gets a reply anytime.
```
+ Hello *
- {keep} Hi, good to see you!
- Hey, welcome back!
- Hello to you too!
```
Longer replies can be split on more lines manually, in the SuperScript editor reply text area (or by using \n in SuperScript):
```
+ Hello *
- Hi, good to see you!
- How are you today?
```
You can use alternates in replies, same as in inputs:
```
- Hi, (good|great) to see you!
```
will reply with **Hi, good to see you!** or **Hi, great to see you!**. This allows you to be more diverse in replies, without writing separate replies.

## Capturing data back
Sometimes you want to return the result of what was said back to the user in the reply. This is easily done by using the **<cap> **tag in replies.
```
+ my name is *2
- Nice to meet you, <cap>!
```
In the above example, the input **My name is John Doe** will trigger a reply **Nice to meet you, John Doe!**
If you have more than one thing you want to capture, just add a number to the <cap>:
Input
*1 is taller than *2
Reply
Are you sure that <cap1> is taller than <cap2>?

Generic wildcards and optionals are not captured.
Variable length, precise length, min-max wildcards, alternates, wordnet keywords and parts of speech are captured.