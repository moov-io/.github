# Contributing

Wow, we really appreciate that you even looked at this section! We are trying to make the world's best atomic building blocks for financial services that accelerate innovation in banking and we need your help!

You only have a fresh set of eyes once! The easiest way to contribute is to give feedback on the documentation that you are reading right now. This can be as simple as sending a message on our [Slack channel](https://slack.moov.io/) with your feedback or updating the markdown and opening a pull request.

Stability is the hallmark of any good software. If you find an edge case that isn't handled, please open a GitHub issue with the example data so that we can make our software more robust for everyone. We also welcome pull requests if you want to get your hands dirty.

Have a use case that we don't handle, or handle well? Start the discussion on our [Slack channel](https://slack.moov.io/) or open a GitHub issue. We want to make the project meet the needs of the community and keep you using our code.

Please review our [Code of Conduct](CODE_OF_CONDUCT.md) to ensure you agree with the values of this project.

If the repository you are contributing to has its own `CONTRIBUTING.md`, follow that guide. This file is the organization default.

## Security reports

Do not open a public issue for a security vulnerability. Report it as described in the [security policy](SECURITY.md).

## Pull requests

We use GitHub to manage reviews of pull requests.

- If you have a trivial fix or improvement, go ahead and create a pull request with a description of the change.
- If you plan to do something more involved, first propose your ideas in a GitHub issue. This will avoid unnecessary work and surely give you and us a good deal of inspiration.
- Include tests when you change code, and say how you tested the change.
- For Go projects, relevant style guides are the [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) and the _Formatting and style_ section of Peter Bourgon's [Go: Best Practices for Production Environments](https://peter.bourgon.org/go-in-production/#formatting-and-style). When in doubt, follow the [Go Proverbs](https://go-proverbs.github.io/).

A good quality PR will have the following characteristics:

- It will be a complete piece of work that adds value in some way.
- It will have a title that reflects the work within, and a summary that helps to understand the context of the change.
- There will be well written commit messages, with well crafted commits that tell the story of the development of this work.
- Ideally it will be small and easy to understand. Single commit PRs are usually easy to submit, review, and merge.
- The code contained within will meet the best practices set by the team wherever possible.
- The code is able to be merged.

Our build pipeline uses GitHub Actions to enforce checks that should pass before we merge a pull request.
