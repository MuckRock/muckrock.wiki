We use [Markdown](http://daringfireball.net/projects/markdown/) for most of our writing on MuckRock. It's nice.

# Composing Markdown

The simplest way to write Markdown is in plain-text. Admin inputs are all plain-text.

For a fancier way of inputting Markdown, we support an live-preview input that uses the [ProseMirror](http://prosemirror.net) library to enhance a basic `textarea`. ProseMirror is automatically rendered on top of any `textarea` with a `prose-editor` class. The ProseMirror editor uses the text inside the textarea and, when the ProseMirror editor is updated, it copies its contents back into the textarea with Markdown formatting. That way, we can declare inputs directly in Django forms without futzing with the template.

For example, here is the entire form for our FOIANote model:

```python
from django import forms
from muckrock.foia.models import FOIANote

class FOIANoteForm(forms.ModelForm):
    """A form for a FOIA Note"""
    class Meta:
        model = FOIANote
        fields = ['note']
        widgets = {'note': forms.Textarea(attrs={'class': 'prose-editor'})}
```

Or, you could create an element in a template on your own, like this:

```html
<textarea class="prose-editor">Hello, world!</textarea>
```

# Rendering Markdown

We render Markdown using our [`markdown`](https://github.com/MuckRock/muckrock/blob/master/muckrock/templatetags/templatetags/tags.py#L230-L263) template filter. Here is a basic example:

```django
{% load tags %}
{{text|markdown}}
```

This filter will parse the text, transforming it into HTML, with quotes that are formatted to be curly and auto-linking of plain-text urls. The resulting HTML is then sanitized using [`bleach`](https://github.com/mozilla/bleach), which allows only a white-listed group of elements to be rendered. This is for security reasons, so that `<script>` tags cannot be rendered onto pages. The sanitizing process can be bypassed by providing a `safe` argument to the filter, like this:

```django
{% load tags %}
{{safe_text|markdown:"safe"}}
```

The only place that text is currently rendered as "safe" is in news article, since staff are the only users who can submit that text.

## Whitelisted elements

* `h1`
* `h2`
* `h3`
* `h4`
* `h5`
* `h6`
* `p`
* `img`
* `iframe`
* `a`
* `abbr`
* `acronym`
* `b`
* `blockquote`
* `code`
* `em`
* `i`
* `li`
* `ol`
* `strong`
* `ul`