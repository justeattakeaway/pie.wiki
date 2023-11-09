## DangerJS

[DangerJS](http://danger.systems/js/) is a tool that we use to automate certain aspects of our code review process.

Checks that we automate using DangerJS include:

- Ensuring Changeset entries added to PRs are consistent.

We automate Danger.js checks through Github Actions and comments are added to PRs via our [pie-design-system-bot](https://github.com/pie-design-system-bot) Github bot.


### Configuring DangerJS

All of the checks that DangerJS performs are configured inside a `dangerfile.js` file, [which is located at the root of the mono-repo](https://github.com/justeattakeaway/pie/blob/main/dangerfile.js).

If you want to add, edit or remove any of the checks that DangerJS performs, you will need to edit this file. For information on the API that Danger exposes for developers to hook onto, check out their [reference guide](https://danger.systems/js/reference.html).


### Testing Danger.js locally

To test changes that you've made to a `dangerfile.js` locally against an existing PR, simply run:

```bash
danger pr {URL_TO_PR}
```

Replacing `{URL_TO_PR}` with the relevant PR URL. This will enable you to test changes without having to push them to a branch and waiting for the DangerJS CI process to run (which can be quite a slow way to test script changes like this).