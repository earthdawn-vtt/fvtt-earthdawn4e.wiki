# Introduction

this document is a quick overview for externals or as a reminder how workflows are triggered, processed etc.

## Triggering Roll Prompts

### Attribute test

Attribue Tests are triggerd by an HTML listener:

"table.table__attribute .rollable"

### Arbitrary test

Arbitrary tests are triggered, from the dice symbol in the Chat Sidebar.

under hooks.once

`// Listen for dice icon click`

    `const diceIconSelector = '#chat-controls i.fas.fa-dice-d20';`

    `$( document ).on( 'click', diceIconSelector, () => {`

      `rollArbitrary();`

    `} );`

the roll-prompt html file filters out the options for strain and modifier

