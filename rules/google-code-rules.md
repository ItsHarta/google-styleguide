## Coding style

Follow the repository's formatter and conventions. Where the repository
doesn't specify a convention, use the [Google style guides][google-code] for
code and [Google engineering practices][google-review] for reviews.

- Write comments that explain why. Document every exported or public symbol
  in the language's documentation-comment format.
- Handle or return every error. Don't discard errors or exceptions silently.
- Prefer the standard library, then a vetted dependency. Avoid dependencies
  for small tasks you can implement and test without one.
- Keep changes small and single-purpose. Start commit and pull request
  descriptions with an imperative summary, then explain why.
- Apply the writing defaults to prose in comments, documentation strings,
  and review replies.

Correctness, security, data handling, and safety take precedence over style.
Consult the `google-code` skill for language and review guidance.

[google-code]: https://google.github.io/styleguide/
[google-review]: https://google.github.io/eng-practices/
