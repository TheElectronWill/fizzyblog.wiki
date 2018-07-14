## Structure
A blog post consists of a Python header followed by a Markdown content.

1. python header
2. separator: `---`
3. markdown content

The header is executed before the content is evaluated. Any variable created or modified in the header is accessible to the content's templates.

## Content
The post's content is written in Markdown, and can use the fizzyblog templates like `${expr}`. See [[Templates]].

### Available variables
- `post`: instance of Post corresponding to the current post
  - `post.lang`: language
  - `post.name`: identifier
  - `post.title`: title
  - `post.datetime`: datetime instance
  - `post.tags`: list of tags (strings)
  - `post.next`: the next post, maybe None
  - `post.prev`: the previous post, maybe None
- `lang`: the current language, as a string
- `root`: relative path to the blog's root
- `static`: relative path to the **static** directory 

### Available functions
#### Markdown generation
- `ul(list)`: creates an unordered list
- `ol(list)`: creates an ordered list
- `img(url, alt_text)`: inserts an image
- `link(url, display_text)`: inserts a link

#### Template functions
- `evaluate(data, locals, globals)`: evaluates all the `${expr}`, `§{iterable:vname:expr}` and `@{iterable:vname:file}` and replaces them by their result
- `render(markdown)`: renders a markdown string to HTML
- `vtemplate_each(list, template_expr, vname, expressions, globals, locals)`: python function for `§{iterable:vname;expr0;expr1:template_expr}`
- `ftemplate_each(list, template_file, vname, expressions, globals, locals)`: python function for `@{iterable:vname;expr0;expr1:template_file}`

### Available classes and modules
- `datetime`: Python datetime class
- `BlogFile`: fizzyblog class for posts and pages
- `Post`: fizzyblog post
- `Page`: fizzyblog page
- `settings`: fizzyblog settings
