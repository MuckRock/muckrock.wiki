I'd like to do a bit more thinking/speccing on this feature before implementing anything.

It would make sense for a mixin to be some kind of lightweight datatype—a wrapper for all the stuff you'd want to include—but what kind of data does it need to contain? The bare minimum is obvious:
* A title/description field
* A help text field (answering 'why does this mixin exist?')
* The text that the mixin should substitute into the communication.
* An attached file

But just here there's some complexity, like:
* Can the text include HTML? Markdown? Just plain text?
* Multiple files, or just one file per mixin?
* Do you define the file at the time you create the mixin, or at the time you include it in the request?

