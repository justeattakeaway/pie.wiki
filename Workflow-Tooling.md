## DangerJS

[DangerJS](http://danger.systems/js/) is a tool that we use to automate certain aspects of our code review process.

Checks that we automate using DangerJS include:

- Ensuring Changeset entries added to PRs are consistent.

We automate Danger.js checks through Github Actions and comments are added to PRs via our [pie-design-system-bot](https://github.com/pie-design-system-bot) Github bot.


### Configuring DangerJS

All of the checks that DangerJS performs are configured inside a `dangerfile.js` file, [which is located at the root of the mono-repo](https://github.com/justeattakeaway/pie/blob/main/dangerfile.js).

If you want to add, edit or remove any of the checks that DangerJS performs, you will need to edit this file. For information on the API that Danger exposes for developers to hook onto, check out their [reference guide](https://danger.systems/js/reference.html).


### Testing Danger.js locally

To test changes that you've made to a `dangerfile.js` locally against an existing PR, follow these steps.


1. Setup a local environment variable to give you access to the Github API. To do this in bash or ZSH (for instance), you would add the following line:
    
    ```bash
    export DANGER_GITHUB_API_TOKEN=xxx
    ```

   > [!NOTE]
   > If you need to set up your own Github API token, [check the DangerJS docs](https://danger.systems/js/guides/getting_started#tokens-for-oss-projects) for the permissions you need to give that token.

    
2. Once you have your environment variable set up, from a command shell, run:
    
    ```bash
    yarn danger pr {PR_URL}
    ```
    
    Replacing `{PR_URL}` with the relevant PR URL. This will enable you to test changes without pushing them to a branch and waiting for the DangerJS CI process to run (which can be quite a slow way to test script changes like this).