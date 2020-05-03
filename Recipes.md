## React to `hashchange` events

There are times when authors will need to activate a component based on hash changes, such as when sharing a URL to a specific FAQ item. _These are untested_, but should be a fine starting point.

### Tablist Example

```javascript
import { Tablist } from 'aria-components';

const tabs = document.querySelector('.tabs');
const panels = document.querySelectorAll('.panel');

const tablist = new Tablist({
  tabs,
  panels,
});

window.addEventListener('load', hashCheck);
window.addEventListener('hashchange', hashCheck);

/**
 * Check for a hash in the URL and activate the corresponding tab.
 */
function hashCheck() {
  const hash = window.location.hash.replace('#', '');
  const el = document.getElementById(hash);

  if (null !== el && el.tablist instanceof Tablist) {
    const index = el.tablist.tabLinks.indexOf(el);

    if (-1 < index) {
      el.tablist.switchTo(index);
    }
  }
}
```

### Disclosure Example

```javascript
import { Disclosure } from 'aria-components';

const controller = document.querySelector('.toggle');
const target = document.querySelector('.collapsed');

const disclosure = new Disclosure({ 
  controller, 
  target,
});

window.addEventListener('load', hashCheck);
window.addEventListener('hashchange', hashCheck);

/**
 * Check for a hash in the URL and open the corresponding disclosure.
 */
function hashCheck() {
  const hash = window.location.hash.replace('#', '');
  const el = document.getElementById(hash);

  if (null !== el && el.disclosure instanceof Disclosure) {
    el.disclosure.open();
  }
}
```