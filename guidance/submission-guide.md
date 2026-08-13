# Submit a use case by fork and pull request

Do not include passwords, tokens, personal data, confidential business information, customer information or production credentials in a submission. Repository content and pull-request discussion are public.

## Before you start

You need a GitHub account. Sign in and open the [VM2 SGD Playground repository](https://github.com/jacky-chan-0123/vm2-sgd-playground-public).

## 1. Fork the repository

1. Select **Fork** in the upper-right corner.
2. Choose your GitHub account as the owner.
3. Keep the suggested repository name.
4. Select **Create fork**.

A copy of the repository will be created under your account.

## 2. Create a branch

In your fork:

1. Open the branch selector, which initially shows `master`.
2. Enter a short branch name such as `submission-use-case-name`.
3. Select **Create branch**.

Use one branch for each submission.

## 3. Add your submission

1. Open the `use-case-submissions` folder in your fork.
2. Select **Add file** → **Create new file**. You may instead choose **Upload files** if your submission already exists.
3. Name the file using a clear, unique Markdown filename, for example:

   ```text
   team-or-owner-use-case-name.md
   ```

4. Describe the proposed use case clearly. Include its objective, intended users, expected benefit, required data or integrations, key risks and a contact method suitable for public sharing.
5. Check again that the submission contains no secrets, personal data or confidential information.

## 4. Commit the submission

1. Select **Commit changes**.
2. Enter a concise commit message, for example:

   ```text
   Submit customer-service knowledge assistant use case
   ```

3. Confirm that the commit is being made to your submission branch.
4. Select **Commit changes**.

## 5. Open a pull request

1. In your fork, select **Contribute** → **Open pull request**. If GitHub displays **Compare & pull request**, you can use that instead.
2. Confirm the target is:
   - Base repository: `jacky-chan-0123/vm2-sgd-playground-public`
   - Base branch: `master`
3. Confirm the source is your fork and submission branch.
4. Add a short title and summary.
5. Review the **Files changed** tab to ensure only your intended submission is included.
6. Select **Create pull request**.

## 6. Respond to review

Maintainers may ask questions or request changes in the pull request. Make corrections on the same branch and commit them; the pull request updates automatically. The submission is accepted only after a maintainer merges it.

## Optional: use Git locally

If you prefer the command line, fork the repository on GitHub first, then run:

```bash
git clone https://github.com/YOUR-USERNAME/vm2-sgd-playground-public.git
cd vm2-sgd-playground-public
git switch -c submission-use-case-name
# Add your Markdown file under use-case-submissions/
git add use-case-submissions/team-or-owner-use-case-name.md
git commit -m "Submit use case name"
git push -u origin submission-use-case-name
```

Then open the pull request from your fork on GitHub using the steps above.
