The following workflow tools are documented below:

- [Snapshot Releases](https://github.com/justeattakeaway/pie/wiki/Workflow-Tooling#snapshot-releases)
- [DangerJS](https://github.com/justeattakeaway/pie/wiki/Workflow-Tooling#dangerjs)


---

## Snapshot releases

If you want to test your changes from a PR in another project without having to merge the PR or use a tool like `yalc` (which can be complex if you have nested component dependencies) then you can use our `changeset-snapshot` workflow.

To do this, add a comment to your PR that starts with "/snapit". You should see an acknowledging "👀" reaction from [@pie-design-system-bot](https://github.com/pie-design-system-bot), shortly followed by a comment with a link to the logs.

**For this to work as intended, your PR needs to meet the following requirements:**
- Your PR should have a changeset entry for each package you would like to publish a snapshot.
  - You can generate this by running `yarn changeset` from the root of the project.
  - **Note:** any packages which depend on your package will also have a snapshot published. For example if you update `pie-button` then `pie-modal` will also get a new snapshot version.
- The base branch should be up to date.
  - This is to make sure the changeset files from your PR are correctly detected and isolated.

If successful, another comment will be added to your PR containing the snapshot versions for all of the packages that were published. You can now use these versions to test the packages in your chosen application by following the instructions in the comment.

### Known issues
| Failure | What to do |
| :--- | :--- |
| The build fails on *Get Markdown Changeset Files Difference* | This is likely because the base branch of your PR is not up to date. Please update your PR and resolve any conflicts before trying again. |

---

## DangerJS

[DangerJS](http://danger.systems/js/) is a tool that we use to automate certain aspects of our code review process.

Checks that we automate using DangerJS include:

- Ensuring Changeset entries added to PRs are consistent.

We automate DangerJS checks through Github Actions and comments are added to PRs via our [pie-design-system-bot](https://github.com/pie-design-system-bot) Github bot.


### Configuring DangerJS

All of the checks that DangerJS performs are configured inside a `dangerfile.js` file, [which is located at the root of the mono-repo](https://github.com/justeattakeaway/pie/blob/main/dangerfile.js).

If you want to add, edit or remove any of the checks that DangerJS performs, you will need to edit this file. For information on the API that Danger exposes for developers to hook onto, check out their [reference guide](https://danger.systems/js/reference.html).


### Testing DangerJS locally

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