## Pangaea Reusable Workflows

A collection of publicly available [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows).

The reusable workflows themselves can be found in the [.github/workflows](.github/workflows) folder. A collection of template workflows which demonstrate example of how to use these workflows can be found in the [workflow-templates](./workflow-templates) folder.

### 1. [Annotate NPM Dependencies](.github/workflows/annotate-npm-dependencies.yml)

Updates a pull request created by dependabot for an NPM-based dependency to
identify the direct dependencies that are impacted.

#### Example Usage:

```yaml
name: Annotate Dependabot NPM Dependencies
on:
    pull_request:
        types: [opened, synchronize, reopened]
jobs:
    annotate-npm-dependencies:
        if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' }}
        permissions:
            contents: read
            pull-requests: write
        uses: pangaeatech/.github/.github/workflows/annotate-npm-dependencies.yml@v6
        with:
            pr_url: ${{github.event.pull_request.html_url}}
            branch: ${{github.head_ref}}
```

#### Example Output:

![Example Output](images/annotate-npm-dependencies.png)

### 2. [Add to Redmine](.github/workflows/add-to-redmine.yml)

Adds a new issue to your [Redmine](https://redmine.org/) deployment
for the current pull request. Adds a link to the new issue to the pull request.

#### Example Usage:

```yaml
name: Add to Redmine
on:
    pull_request:
        types: [opened]
jobs:
    add-to-redmine:
        if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' }}
        permissions:
            contents: read
            pull-requests: write
        uses: pangaeatech/.github/.github/workflows/add-to-redmine.yml@v6
        with:
            pr_num: ${{github.event.pull_request.number}}
            pr_url: ${{github.event.pull_request.html_url}}
            pr_subject: ${{github.event.pull_request.title}}
            pr_body: ${{github.event.pull_request.body}}
            rm_url: "https://redmine.mycompany.com/"
            rm_project_id: "testproject"
            rm_tracker_id: 13
            rm_version_id: 10
            rm_field_id: 11
            rm_pct_done: 90
            rm_status_id: 1
            rm_priority_id: 3
            labels: "redmine-added"
        secrets:
            rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 3. [Link to Redmine](.github/workflows/link-to-redmine.yml)

Links the pull request to an existing issue in your [Redmine](https://redmine.org/) deployment.

#### Example Usage:

```yaml
name: Link to Redmine
on:
  pull_request:
    types: [opened]
jobs:
  extractnum:
    runs-on: ubuntu-latest
      outputs:
        issue: ${{ steps.extract.outputs.replaced }}
      steps:
        - id: extract
          uses: frabert/replace-string-action@v2
          with:
            pattern: "^(task|issue|bug)(\\d+)-.*$"
            flags: "i"
            string: "${{ github.head_ref }}"
            replace-with: "$2"

  link-to-redmine:
    needs: extractnum
    if: ${{ needs.extractnum.outputs.issue != github.head_ref }}
    permissions:
      contents: read
      pull-requests: write
    uses: pangaeatech/.github/.github/workflows/link-to-redmine.yml@v6
    with:
      pr_num: ${{github.event.pull_request.number}}
      pr_url: ${{github.event.pull_request.html_url}}
      rm_url: "https://redmine.mycompany.com/"
      rm_issue: ${{ needs.extractnum.outputs.issue }}
      rm_field_id: 11
      labels: "redmine-linked"
    secrets:
      rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 4. [Update Redmine](.github/workflows/update-redmine.yml)

Adds a note to any issues in your [Redmine](https://redmine.org/) deployment which are linked to the specified pull request.

#### Example Usage:

```yaml
name: Update Redmine
on:
    pull_request_review:
        types: [submitted]
jobs:
    update-redmine:
        permissions:
            contents: read
        uses: pangaeatech/.github/.github/workflows/update-redmine.yml@v6
        with:
            pr_num: ${{github.event.pull_request.number}}
            cmt_url: ${{github.event.review.html_url}}
            cmt_user: ${{github.event.review.user.login}}
            cmt_body: ${{github.event.review.body}}
            cmt_action: ${{github.event.review.state}}
            rm_url: "https://redmine.mycompany.com/"
            rm_project_id: "testproject"
            rm_field_id: 11
        secrets:
            rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 5. [Edit Redmine](.github/workflows/edit-redmine.yml)

Changes the titles and descriptions of any issues in your [Redmine](https://redmine.org/) deployment which are linked to the specified pull request.

#### Example Usage:

```yaml
name: Edit Redmine
on:
    pull_request_review:
        types: [submitted]
jobs:
    edit-redmine:
        if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' }}
        permissions:
            contents: read
        uses: pangaeatech/.github/.github/workflows/edit-redmine.yml@v6
        with:
            pr_num: ${{github.event.pull_request.number}}
            pr_url: ${{github.event.pull_request.html_url}}
            pr_subject: ${{github.event.pull_request.title}}
            pr_body: ${{github.event.pull_request.body}}
            rm_url: "https://redmine.mycompany.com/"
            rm_project_id: "testproject"
            rm_field_id: 11
        secrets:
            rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 6. [Create Pull Request](.github/workflows/create-pull-request.yml)

Creates a new pull request if one does not already exist or if the existing one was closed or merged.

#### Example Usage:

```yaml
name: Auto PR
concurrency: auto-pr-${{ github.ref }}
on:
    push:
        branches-ignore:
            - main
            - "dependabot/**"
            - "renovate/**"
jobs:
    add-pr:
        permissions:
            contents: read
            pull-requests: write
            checks: read
            statuses: read
        uses: pangaeatech/.github/.github/workflows/create-pull-request.yml@v6
        with:
            base_branch: main
            draft: false
            labels: "auto-pr"
            title: "Auto PR for ${{ github.ref_name }}"
```

### 7. [Push Artifacts](.github/workflows/push-artifacts.yml)

Push named artifacts as individual zip files to the Redmine Files section or to a specific issue

#### Example Usage:

```yaml
name: Build and Push Artifacts
on:
    pull_request:
        branches: [main]
jobs:
    build:
        runs-on: ubuntu-latest
        permissions:
            contents: read
            packages: read
        steps:
            - uses: actions/checkout@v7
            - uses: actions/setup-node@v4
            - run: npm install && npm run build && npm run test
            - uses: actions/upload-artifact@v7
              with:
                  name: dist
                  path: dist
            - uses: actions/upload-artifact@v7
              with:
                  name: coverage
                  path: coverage
            - uses: pangaeatech/.github/.github/workflows/push-artifacts.yml@v6
              with:
                  rm_url: "https://redmine.mycompany.com/"
                  rm_project_id: "myproject"
                  prepend: "PR-${{ github.event.pull_request.number }}-"
              secrets:
                  rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 8. [Update Redmine Wiki](.github/workflows/update-wiki.yml)

Update the Redmine wiki page with the content of a file from an artifact.

#### Example Usage:

```yaml
name: Update Redmine Wiki
on:
  push:
    branches: [main]
jobs:
  update_wiki:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: read
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v4
      - run: npm install && npm run docs
      - uses: actions/upload-artifact@v7
        with:
          name: wiki
          path: docs/wiki.md
      - uses: pangaeatech/.github/.github/workflows/update-wiki.yml@main
        with:
          rm_url: https://redmine.example.com/
          rm_project_id: "myproject"
          artifact: wiki
          file: wiki.md
          page: "Wiki Page Name"
          comment: "Updated via GitHub Actions"
      secrets:
        rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 9. [Update Custom Field](.github/workflows/update-field.yml)

Updates a custom field value in any issues in Redmine linked to the specified pull request.

#### Example Usage:

```yaml
name: Update Custom Field
on:
    pull_request:
        types: [closed, reopened, converted_to_draft, ready_for_review, review_requested]
jobs:
    update-field:
        permissions:
            contents: read
        uses: pangaeatech/.github/.github/workflows/update-field.yml@main
        with:
            field_id: 18
            field_value: ${{github.event.action}}
            pr_num: ${{github.event.pull_request.number}}
            rm_url: "https://redmine.mycompany.com/"
            rm_project_id: "testproject"
            rm_field_id: 11
        secrets:
            rm_key: ${{ secrets.REDMINE_API_KEY }}
```

### 10. [Format Title](.github/workflows/format-title.yml)

Converts a branch name into a pull request title and extracts the Redmine issue number, if any. Branch names such as `task-123: Fix it` become `Task 123: Fix it` (issue `123`), and `dev-fix-it` becomes `[Dev] fix-it`. Any other branch name is used unchanged.

Inputs: `ref_name` (optional, defaults to the current branch name). Outputs: `title` and `issue`.

#### Example Usage:

```yaml
name: Format Title
on:
    push:
jobs:
    format-title:
        uses: pangaeatech/.github/.github/workflows/format-title.yml@v6
    use-title:
        needs: format-title
        runs-on: ubuntu-latest
        steps:
            - run: echo "${{ needs.format-title.outputs.title }} (${{ needs.format-title.outputs.issue }})"
```

### 11. [Determine Vars](.github/workflows/determine-vars.yml)

Determines the Redmine tracker ID and draft prefix for a pull request. All inputs are optional. Dependabot PRs and PRs with `[SECURITY]` in the title use `security_tracker_id`; all others use `default_tracker_id` (`0` if unset). The draft prefix is `WIP ` unless `auto_draft_prs` is `true`, in which case it is empty.

Inputs: `pr_title`, `user_login`, `security_tracker_id`, `default_tracker_id`, `auto_draft_prs`. Outputs: `tracker_id` and `draft_prefix`.

#### Example Usage:

```yaml
jobs:
    determine-vars:
        uses: pangaeatech/.github/.github/workflows/determine-vars.yml@v6
        with:
            pr_title: ${{ github.event.pull_request.title }}
            user_login: ${{ github.event.pull_request.user.login }}
            security_tracker_id: ${{ vars.REDMINE_SECURITY_ID }}
            default_tracker_id: ${{ vars.REDMINE_TRACKER_ID }}
            auto_draft_prs: ${{ vars.AUTO_DRAFT_PRS }}
```
