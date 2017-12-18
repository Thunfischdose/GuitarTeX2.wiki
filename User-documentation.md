To use GuitarTeX2 there is no need to have programming skills.
The easiest way to understand it, is checking out the provided house_of_the_rising_sun.gtx and the resulting pdf.
## LaTeX
It is based on LaTeX which is a markup language. E.g. one marks some text blocks as list and specify a design seperatly for all lists. The advantage is, it produces a uniform design, which can be changed easily later on.
Also the user can define makros which are bundled commands or enviornments which are regions in which the text is handled in specific way.
It is often used for documentation or scientific papers.

## Premitives
GuitarTex2 has defined some basic enviornments for writing guitar songbook charts.

{geometry: a4}

{font_size: 8}
..

These should be placed in the .gtb defining a songbook. The most important premitive is:

{include:<full path to a .gtx-file>}

### Song

{title:<Song name>}

{subtitle:<Interpret name>}

{a:<Some bold heading here>}

To seperate chorus from verse and bridge to color enviornments are defined, which feature chord fields above the text.

{chorus}<some text with [bla]bla above>{/chorus}

{bridge}<some text with [C]c-chords above>{/bridge}

One can also abuse this to show syncopated chord changes in a strummming pattern e.g.:

[Em]\downarrow \quad \downarrow [Em6]\uparrow

Next essential feature, which I missed in similar projects is the guitartab.

{guitartab:[1;0]}

This will result in a tab, asking to pick the open low E string.
If you type a lot of these tabs, as I did,  you will end up with typos. Here I recommend using the editor search feature for , instead of ; or [[ or ]] in the tab.
Also i recommend thinking about good short notations. I use:

f for fulltone bend

r for release

hb for halfstep-bend

tb for three-halfstep-bend

db for double bend

v for vibrato

p after a bend for pick 

p otherwise for pull of

h for hammer on

s for slight

Atm one has to control the spacing manually by _ so any 2 digits or longer tab entry need at least __ behind it to be fully readable.
