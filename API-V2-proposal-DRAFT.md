# Proposal #1: - options-syntax

- reduce usage of addDecorator as much as possible
- Allow setting of list of addons for a storiesOf() and add()
  array syntax is a bit more concise
- Always pass final data to renderFn, have **it** deal with rendering
- No wrapping .add() calls
- No wrapping renderFN
- No custom .addSomething() calls
- verbose settings (like markdown) should be hoisted, but that's up to the user to decide

```js
import React from 'react';

import { storiesOf } from '@storybook/react';

import { action } from '@storybook/addon-actions';
import { linkTo } from '@storybook/addon-links';

import { withInfo } from '@storybook/addon-info';
import { withRedux } from '@storybook/addon-redux';
import { string, number } from '@storybook/addon-knobs';

import MyComponent from './index.js';

const documentation = `
# My component

It's amazing because:
- It has colours
- Can do front-flips
- Eats veggies like a pro
`;

// --- as object

export const example1 = storiesOf('path/of/story', {
  module,
  info: withInfo(documentation),
})
  .add('Connected', props => <MyComponent {...props} />, {
    redux: withRedux(),
  })
  .add('Knobs', props =>
    // notice no decorator needed
    <MyComponent
      {...props}
      onClick={action('owlala')}
      title={string('a title')}
      count={number(22)}
    />
  );

// --- as array

export const example2 = storiesOf('path/of/story', [module, withInfo(documentation)])
  .add('Connected', props => <MyComponent {...props} />, [withRedux()])
  .add(
    'Knobs',
    props =>
      <MyComponent
        {...props}
        onClick={action('owlala')}
        title={string('a title')}
        count={number(22)}
      />,
    [withRedux()]
  );
```