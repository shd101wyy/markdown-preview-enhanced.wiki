# Code Block

## Fenced code blocks
You can create fenced code blocks by placing triple backticks <code>\`\`\`</code> before and after the code block.

## Syntax Highlighting  
You can add an optional language identifier to enable syntax highlighting in your fenced code block.

For example, to syntax highlight Ruby code:

    ```ruby
    require 'redcarpet'
    markdown = Redcarpet.new("Hello World!")
    puts markdown.to_html
    ```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

## Code block class
You can set `class` for your code blocks.  

For example, to add `class1 class2` a code block  

    ```javascript class:"class1 class2"
    function add(x, y) {
      return x + y
    }
    ```

### lineNo
You can enable line number for a code block by adding `lineNo` class.  

For example:    

    ```javascript class:"lineNo"
    function add(x, y) {
      return x + y
    }
    ```

![Screen Shot 2017-05-27 at 6.10.10 PM](http://i.imgur.com/5wfq8Uq.png)
