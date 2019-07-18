## Branch Naming

Feature or fix branch names should use the pattern `issue/ISSUEID-description` where the `ISSUEID` is the Github issue number. For example, if the issue number is 1000 and the issue is related to an error with the order list, an appropriate branch name would be `issue/1000-order-list-error`.

If there is no Github issue, you can use prefixes like `feature/` or `fix/`.

> NOTE: Features are typically large PRs (pull requests) that contain smaller PRs that build a feature and are labeled as an `epic`.

## Commits

As you commit code to these branches, don’t tag the issue number in the individual commit messages as it pollutes the pull request and makes it messier, just attach the issue number to the final pull request. Before you submit your final pull request, make sure all your branches are up to date with `develop`.

## Anatomy of a Good Pull Request

When you are ready, please, spend time crafting a good Pull Request, since it will have a huge impact on the work of reviewers, release managers and testers.

### Title

A good descriptive title.

### Description

**Issue**: At the top of the description, link this PR with the original issue by referencing it directly with `#[ticket-no]`, example: Issue 1000 would be `#1000`. If this PR fixes the referenced issue be sure to prepend the link with `fixes`. Example: `Fixes #1000`. This allows automation to kick in and once the PR is approved and merged the referenced ticket will be closed.

**Summary**: Take the time to write a good summary. Why is it needed? What does it do? When fixing bugs try to avoid just writing “See original issue” – clarify what the problem was and how you’ve fixed it. This is also a great place to include notes on any decisions made during the code changes that the reviewer should be made aware of, as well as to serve as a record for the future.

**Images and Gif**: If the PR includes UI/UX changes, include before and after images or gifs to visually document the change.

**Testing instructions**: Step by step testing instructions. When necessary break out individual scenarios that need testing, consider including a checklist for the reviewer to go through.

### Labels

We have labels for different types of PRs as well as different application areas, use them accordingly. A minimum of one label should be assigned to the PR, but strongly encourage finding labels from two or more label categories.

Labels break down into the following main categories:

* **Type**: Crash, Bug, Question, Task, Enhancement, Tech Debt, Tooling, etc.
* **Topic**: Localization, Accessibility, Architecture, etc.
* **Priority**: Low, High
* **Effort**: Size S,Size M, Size L, etc.
* **Status**: Not ready for merge, not ready for review, needs design review, on hold, Blocked, etc.
* **Feature**: Basic Fulfillment, Refunds, Notifications
* **App area**: App Settings, Login, Order Details, Product Details, etc.
* **Flag**: duplicate, wontfix, Hack Week, Epic, Low Hanging Fruit, etc.

---

_Thank you very much for contributing to WordPress for Android!_
