We use Markdown for most of our writing on MuckRock.

# Rendering Markdown

We render Markdown using a template filter: `markdown`. Here is a basic example:

```
{% load tags %}
{{text|markdown}}
```

This filter will parse the text, transforming it into HTML, with quotes that are formatted to be curly and auto-linking of plain-text urls. The resulting HTML is then sanitized, which allows only a white-listed group of elements to be rendered. This is for security reasons, so that `<script>` tags cannot be rendered onto pages. The sanitizing process can be bypassed by providing a `safe` argument to the filter, like this:

```
{% load tags %}
{{safe_text|markdown:"safe"}}
```

The only place that text is currently rendered as "safe" is in news article, since staff are the only users who can submit that text.

# Composing Markdown

The simplest way to write Markdown is in plain-text. Admin inputs are all plain-text.

For a fancier way of inputting Markdown, we support an live-preview input that uses the ProseMirror library to enhance a basic `textarea`. ProseMirror is automatically rendered on top of any `textarea` with a `prose-editor` class. The ProseMirror editor uses the text inside the textarea and, when the ProseMirror editor is updated, it copies its contents back into the textarea with Markdown formatting. That way, we can declare inputs directly in Django forms without futzing with the template.