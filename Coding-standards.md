# Coding Standards: (PHP)

Some parts of the WordPress code structure for PHP markup are inconsistent in their style. WordPress is working to gradually improve this by helping users maintain a consistent style so the code can become clean and easy to read at a glance.

PHP

### Single and Double Quotes:

Single and double quotes are using when it is appropriate. Evaluating anything in the string, using single quotes.
### Indentation

Indentation should always reflect the logical structure.
### Brace Style

Braces shall be used for all blocks.

### Closures (Anonymous Functions)

Where appropriate, closures may be used as an alternative to creating new functions to pass as callbacks.

### Multiline Function Calls

When splitting a function call over multiple lines, each parameter must be on a separate line. Single line inline comments can take up their own line.

### Opening and Closing PHP Tags

When embedding multi-line PHP snippets within an HTML block, the PHP open and close tags must be on a line by themselves

### Naming Conventions

variable name should in lower case.
Files should be named descriptively using lowercase letters. Hyphens should separate words.

# Coding standard (CSS)
### Formatting

All CSS documents must use two spaces for indentation and files should have no trailing whitespace. Other formatting rules:

Use soft-tabs with a two space indent.
Use double quotes.
Use shorthand notation where possible.
Put spaces after : in property declarations.
Put spaces before { in rule declarations.
Use hex color codes #000 unless using rgba().
Always provide fallback properties for older browsers.
Use one line per property declaration.
Always follow a rule with one line of whitespace.
Always quote url() and @import() contents.
Do not indent blocks.

### Naming

All ids, classes and attributes must be lowercase with hyphens used for separation.

### Modularity and specificity

Try keep all selectors loosely grouped into modules where possible and avoid having too many selectors in one declaration to make them easy to override.
Instead here we would create a dataset “module” and styling the item outside of the container allows you to use it on it’s own e.g. on a dataset page.In the same vein use classes make the styles more robust, especially where the HTML may change.
we may use pseudo selectors to keep the HTML clean.However this will break any time the HTML changes for example if an item is added or removed. Instead we can use class names to ensure the icons always match the elements.
Also ids should not be used in selectors as it makes it far too difficult to override later in the cascade.

### HTML
### Validation

All HTML pages should be verified against the W3C validator to ensure that the markup is well formed. This in and of itself is not directly indicative of good code, but it helps to weed out problems that are able to be tested via automation. It is no substitute for manual code review. (For other validators, see HTML Validation in the Codex.)

### Self-closing Elements #Self-closing Elements

All tags must be properly closed. For tags that can wrap nodes such as text or other elements, termination is a trivial enough task. For tags that are self-closing, the forward slash should have exactly one space preceding it.

### Attributes and Tags

All tags and attributes must be written in lowercase. Additionally, attribute values should be lowercase when the purpose of the text therein is only to be interpreted by machines. For instances in which the data needs to be human readable, proper title capitalization should be followed.

### Quotes

According to the W3C specifications for XHTML, all attributes must have a value, and must use double- or single-quotes (source).In HTML, attributes do not all have to have values, and attribute values do not always have to be quoted. While all of the examples above are valid HTML, failing to quote attributes can lead to security vulnerabilities. Always quote attributes.

### Indentation

As with PHP, HTML indentation should always reflect logical structure. Use tabs and not spaces.

When mixing PHP and HTML together, indent PHP blocks to match the surrounding HTML code. Closing PHP blocks should match the same indentation level as the opening block.