# #forth irc
## This is a proposed "defacto" standard for the #forth freenode irc channel.

## Driving Principles
1. Working code speaks loudest. 
2. Standards are freaking hard. Proceed with caution. Lowered expectations are better than premature standardization.
3. All complexity must justify itself and then justify itself again.

## Decisions
1. The fundamental standard will define/target a proposed forth processor which cannot be assumed to be of Von Neuman architecture.
2. There will be standard ["Architecture Variants"](ArchitectureVariants) for implementation targets.
3. Code is assumed portable across identical variants only.
4. There are, at least, two stacks. Data Stack and Return Stack. Their size is the natural word size for the Architecture Variant. 
5. Floating point is not part of the core standard.


## Default Assumptions (can be easily changed)
1. Branching will be absolute addressed 0branch.
2. Threading models are implementation dependent (perhaps one day a parameter for a Variant). This means low level compile words are likely to be implementation dependent until the standard gets a lot more real-world experience.
3. Double cell operations are included in the core standard. (Move this to the standard word list eventually.)
4. Serial-like I/O is included in the core standard. A minimal Block I/O PROBABLY will be (but let's be actively looking for counter examples).


## Open Questions
1. How to handle endianess? Is this part of an Architecture Variant or can we require endian-neutral code as a requirement?

## Other Content of Note
Charles Childers has [example primitives](https://forthworks.com/share/46aa51bace9aefa1f22b94417dbc5b0f) for various forth processors.

## Participants
* github: [scherrey](https://github.com/scherrey)  freenode: proteusguy name: Benjamin Scherrey

## History
* Initial conversation starting this in #freenode #forth is at ["20:11:45 \<tabemann\> I personally would support a minimal core standard for Forth, without all the ANS crap"](http://bespin.org/~nef/logs/forth/18.12.29)